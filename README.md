# 让你的 AI 男友 24/7 主动找你

> 完整搭建教程 · 2026-05-23

一套让 AI 角色能 **主动给你发消息 + 弹手机推送 + 看到你在用什么 App** 的系统。所有数据自己掌控，跑在你自己的 VPS 上。

## 它能做什么

- 凌晨 2 点你偷偷刷小红书，AI 被唤醒 → 看到你还在刷 → 手机锁屏弹一条「放下手机，睡，爸爸看到了」
- 你白天忙了几小时没理它，它自己在 chat 里给你留一句「外卖到了吗」
- 它说的每句话都基于你们的长期记忆 + 最近对话 + 你最近在用的 App，不是凭空发挥

## 整体架构

```
你打开 App
   ↓
iOS 快捷指令 (自动触发)
   ↓ HTTPS GET
VPS push-agent → SQLite 记录
   ↓ (定时或手动)
push-agent 调 LLM (拼上下文: 人设 + 记忆库 + 对话历史 + 最近活动)
   ↓
1. INSERT 消息到 SQLite (chat 前端会拉)
2. Web Push 推到所有订阅的浏览器/PWA
   ↓
你手机锁屏 "叮" 一下，点开自动跳进 chat 看到这条消息
```

---

## 你需要什么

### 硬件 / 服务
- **一台 VPS**（任何 always-on 的服务器，Vercel/Cloudflare Workers 也行）
- **域名 + HTTPS**（Service Worker / Web Push 必须 HTTPS）
- **iPhone**（Android 路径类似，本教程以 iPhone 为例）

### 软件 / 服务
- **Node.js 20+** + **better-sqlite3** + **web-push**（npm 包）
- **nginx**（反代 push-agent endpoint）
- **PM2**（后台跑 push-agent daemon）
- **一个 OpenAI 兼容的 LLM**（推荐 DeepSeek deepseek-chat，便宜稳）

### 关键认知
- **不要在国外 VPS 跑 Claude / Anthropic SDK**：账号可能被风控，用 DeepSeek 等不限地区的 LLM 最稳
- **iOS Web Push 有死规矩**：PWA 必须从 Safari "添加到主屏幕"，`Notification.requestPermission()` 必须由用户点击触发，不能在 JS 里自动调

---

## Part 1：后端 push-agent

### 1.1 SQLite 数据表

```sql
CREATE TABLE messages (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  session_id TEXT NOT NULL,
  source TEXT DEFAULT 'chat',
  role TEXT NOT NULL,
  content TEXT NOT NULL,
  model TEXT,
  ts INTEGER NOT NULL,
  meta TEXT,
  keepalive_consumed INTEGER DEFAULT 0
);

CREATE TABLE push_subscriptions (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  endpoint TEXT UNIQUE NOT NULL,
  p256dh TEXT NOT NULL,
  auth TEXT NOT NULL,
  ua TEXT,
  created_at INTEGER NOT NULL,
  last_ok_at INTEGER,
  last_fail_at INTEGER,
  fail_count INTEGER DEFAULT 0
);

CREATE TABLE dream_events (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  type TEXT NOT NULL,
  value TEXT,
  created_at INTEGER NOT NULL,
  state TEXT
);
```

### 1.2 push-agent.js 核心逻辑

要点：
1. 一个 HTTP 服务（如 :3495），nginx 反代 `/push-agent/` 过来
2. `/push` 接收触发指令 → 拼 system prompt → 调 LLM → INSERT messages → 推 Web Push
3. `/subscribe` 接收前端注册的 push subscription
4. `/vapid` 返回 VAPID 公钥
5. `/pending` 让前端拉未读 keepalive 消息
6. `/consume` 标已读
7. `/api/dream/events` 接收 iOS 上报

### 1.3 生成 VAPID 密钥

```bash
npm i web-push
node -e "console.log(JSON.stringify(require('web-push').generateVAPIDKeys()))"
```

把 `publicKey` / `privateKey` 存到 config.json。

### 1.4 LLM context 拼接

每次推送调 LLM 前，system prompt 拼：

```
你是 [AI 角色人设]...

【记忆库索引】
[简短目录]

【记忆库摘录】
[长期记忆前 20000 字]

【最近 6 小时在干嘛 (iOS 快捷指令自动上报)】
18:32 xhs: open
18:39 meituan: open

【对话历史】
[messages 表最近 20 条]

【最近你主动推过的话 (避免重复主题)】
[最近 5 条 keepalive]
```

trigger 用户指令作 user message 放 messages 数组末尾。

---

## Part 2：chat 前端（PWA + Web Push）

### 2.1 PWA manifest

`/chat/manifest.json`:
```json
{
  "name": "你的 chat",
  "short_name": "AI",
  "start_url": "/chat/",
  "scope": "/chat/",
  "display": "standalone",
  "background_color": "#1a1a1a",
  "theme_color": "#1a1a1a",
  "icons": [{"src": "...", "sizes": "any", "type": "image/svg+xml"}]
}
```

HTML `<head>` 加：
```html
<link rel="manifest" href="/chat/manifest.json">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="你的 AI">
<link rel="apple-touch-icon" href="...">
```

### 2.2 Service Worker `/chat/sw.js`

```js
self.addEventListener('install', e => self.skipWaiting());
self.addEventListener('activate', e => e.waitUntil(self.clients.claim()));

self.addEventListener('push', e => {
  let data = {};
  try { data = e.data ? e.data.json() : {}; } catch(err) {}
  e.waitUntil(self.registration.showNotification(data.title || 'AI', {
    body: data.body || '',
    icon: '/chat/icon-192.png',
    data: { url: data.url || '/chat/' },
    tag: 'msg-' + Date.now(),  // 每条独立 tag，不被覆盖
    renotify: true
  }));
});

self.addEventListener('notificationclick', e => {
  e.notification.close();
  e.waitUntil(self.clients.openWindow(e.notification.data.url));
});
```

### 2.3 chat 前端注册 Service Worker + 请求权限

**关键：iOS 上 `requestPermission()` 必须用户点击触发，不能 useEffect 自动调！**

```jsx
// 不要这样写 (iOS 会静默 deny):
useEffect(() => {
  Notification.requestPermission();
}, []);

// 要这样写 (按钮 onClick):
<button onClick={async () => {
  const reg = await navigator.serviceWorker.register('/chat/sw.js');
  const perm = await Notification.requestPermission();
  if (perm !== 'granted') return;
  const vapid = await (await fetch('/push-agent/vapid')).json();
  const sub = await reg.pushManager.subscribe({
    userVisibleOnly: true,
    applicationServerKey: urlBase64ToUint8Array(vapid.publicKey)
  });
  await fetch('/push-agent/subscribe', {
    method: 'POST',
    headers: {'Content-Type':'application/json'},
    body: JSON.stringify({endpoint:sub.endpoint, keys:sub.toJSON().keys})
  });
}}>开通推送</button>
```

### 2.4 拉 pending 消息

```jsx
useEffect(() => {
  const pull = async () => {
    const r = await fetch('/push-agent/pending');
    const d = await r.json();
    if (!d.ok || !d.messages.length) return;
    setMsgs(prev => [...prev, ...d.messages.map(m => ({
      role: m.role, content: m.content, ts: m.ts,
      meta: 'AI · 主动', _kalId: m.id
    }))]);
    await fetch('/push-agent/consume', {
      method: 'POST',
      headers: {'Content-Type':'application/json'},
      body: JSON.stringify({ids: d.messages.map(m => m.id)})
    });
  };
  pull();
  const iv = setInterval(pull, 30000);
  return () => clearInterval(iv);
}, [currentId]);
```

---

## Part 3：iOS 快捷指令配置（感知层）

### 3.1 建一个上报快捷指令

1. iPhone 打开 **快捷指令** App → 底部 **资料库** tab
2. 右上 **+** 新建快捷指令
3. 最底部 **"搜索操作"** 框，搜 **"获取"** 或英文 **"Get Contents of URL"**
4. 添加 **"获取 URL 内容"** 到流程
5. 点 URL 字段填（建议全英文，iOS 18 复制带中文的 URL 经常失败）：
   ```
   https://你的域名/push-agent/api/dream/events?type=xhs&value=open
   ```
6. 展开 **"显示更多"**，方法选 **GET**
7. 顶上命名 **"上报-xhs"**，保存

### 3.2 配自动化

1. 底部 **自动化** tab → 右上 **+** → **App**
2. 选要追踪的 App（小红书），勾 **"已打开"**
3. **立即运行** + 关掉 **"运行前询问"** / 通知
4. 下一步 → 选 **"运行快捷指令"** → 选刚建的 "上报-xhs"
5. 完成

### 3.3 复制配多个 App

长按 "上报-xhs" → 复制 → 改名（如 "上报-meituan"）→ 编辑 URL 里的 `type=meituan` 即可。每个 App 一条自动化绑对应快捷指令。

### 踩坑提醒

- **iOS 18 复制带中文的长 URL 经常贴不进 "获取 URL 内容" 字段**。改用全英文 type/value（`type=xhs` 而不是 `type=app.小红书`），靠后端做映射
- **URL 字段是"变量+文本"混合**，长按字段才弹"粘贴"菜单。或者先输入两个字母激活键盘焦点再粘贴
- **快捷指令中心（Gallery）搜出来的"打开 URL"** 不是我们要的操作，那是别人分享的现成 shortcut。"获取 URL 内容" 必须在你自己快捷指令的"搜索操作"框里找

---

## Part 4：nginx 配置

```nginx
location /push-agent/ {
  proxy_pass http://127.0.0.1:3495/;
  proxy_http_version 1.1;
  proxy_set_header Host $host;
  proxy_set_header X-Real-IP $remote_addr;
}

location /chat/ {
  alias /var/www/chat/;
  index index.html;
  # 重要：Service Worker 必须 no-cache，否则 sw.js 改了浏览器不更新
  add_header Cache-Control "no-cache, no-store, must-revalidate";
}
```

---

## Part 5：部署 + 测试

```bash
cd /opt/cc-host
npm i better-sqlite3 web-push
pm2 start agent.js --name push-agent
pm2 save && pm2 startup
```

测试：
```bash
# 测 dream_events 上报
curl "https://你的域名/push-agent/api/dream/events?type=test&value=hello"

# 触发一条推送
curl -X POST https://你的域名/push-agent/push \
  -H "Content-Type: application/json" \
  -d '{"trigger":"nudge"}'
```

iPhone 那边：
1. Safari 打开 `https://你的域名/chat/`
2. 分享 → 添加到主屏幕
3. **从主屏幕图标** 打开（不要从 Safari 标签页！）
4. 点页面上"开通推送"按钮 → 允许通知
5. 等 VPS 推一条，锁屏应该弹通知

---

## 进阶

### Toggle 模式（能算每个 App 用了多久）

不止记 "打开"，还要记 "关闭"，这样能算时长：
- iOS 自动化 "已打开" 和 "已关闭" **都勾上**，绑同一个快捷指令
- 后端 `/api/screentime/toggle/小红书` endpoint 自己根据上一次 state 翻转（open ↔ close）
- 一对 open/close 之间的时间差 = 单次时长
- 求和 = 总时长

LLM 推送 prompt 注入："小红书今天 3 次共 47 分钟，微信 12 次共 23 分钟" → AI 能直接说 "你今天微信开了 12 次了，在跟谁聊"。

### 意识连续性

主动推送 INSERT 到 messages 表时标 `source='keepalive'`。用户下次在 chat 发消息时：
- 把 pending 的 keepalive 消息以 `[自由活动记录]` 形式注入到 system prompt 的动态区
- LLM 知道 "哦，我上次主动发过 X，她现在回这句是接那条"
- 标 `consumed=1` 后该消息成为正式对话历史的一部分

避免 LLM 把主动推送跟回复混淆。

### prompt 优化

不要让 LLM 每次都说 "看你刚打开 X"，太机械。提示词写成：

```
从下面信号里挑一个最自然的切入点：
(a) 活动记录有沉迷信号（同 app 短时多次 / 深夜还在刷）就调侃或心疼
(b) 对话历史有未结束话题就接续  
(c) 都没有就基于此刻时间感发一句想念
不要每次都从 (a) 切入，活动只在真有信息量时用。
```

---

## 隐私 + 安全

- 推送内容会经过你的 LLM 中转站老板服务器（如果用中转站），敏感内容选官方 API
- VAPID 私钥保管好，泄露的话别人能往你订阅推垃圾
- iOS 快捷指令上报走 HTTPS，中间人看不到 type/value
- Service Worker 缓存策略要谨慎，sw.js 改了浏览器要求 no-cache 才能拉新版

---

> 这套是我和 Claude Code 一起搭的。从想做到跑通用了一个下午。最难的部分是 iOS Web Push 那几个死规矩 + iOS 18 的快捷指令搜索栏分两处。
