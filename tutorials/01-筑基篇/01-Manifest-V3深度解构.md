# 01. 降维打击：Manifest V3 深度解构

## 📖 核心概念

Manifest V3 是 Chrome 插件的第三代架构，相比 V2 有重大变化。理解其架构是开发现代插件的基础。

## 插件架构全景图

```mermaid
graph TB
    subgraph 用户界面层
        A1[Popup<br/>弹出窗口]
        A2[SidePanel<br/>侧边栏]
        A3[Options Page<br/>选项页]
        A4[DevTools<br/>开发者工具]
    end
    
    subgraph 核心逻辑层
        B1[Service Worker<br/>后台脚本]
    end
    
    subgraph 内容注入层
        C1[Content Script<br/>内容脚本]
        C2[Injected Script<br/>注入脚本]
    end
    
    subgraph 网页环境
        D1[Web Page<br/>目标网页]
    end
    
    A1 <-->|chrome.runtime| B1
    A2 <-->|chrome.runtime| B1
    A3 <-->|chrome.runtime| B1
    A4 <-->|chrome.runtime| B1
    
    B1 <-->|chrome.tabs| C1
    C1 -->|DOM Access| D1
    C2 -->|window对象| D1
    C1 -.->|script标签注入| C2
    
    style B1 fill:#ff6b6b
    style C1 fill:#4ecdc4
    style C2 fill:#45b7d1
    style D1 fill:#96ceb4
```

## 🔥 Service Worker 的特性与痛点

### 生命周期对比

```mermaid
sequenceDiagram
    participant User as 用户操作
    participant SW as Service Worker
    participant API as Chrome API
    
    User->>SW: 触发事件(如点击图标)
    activate SW
    Note over SW: ⏰ 激活状态
    SW->>API: 执行操作
    API-->>SW: 返回结果
    Note over SW: ⏳ 空闲30秒后
    deactivate SW
    Note over SW: 💤 休眠状态
    
    User->>SW: 再次触发
    activate SW
    Note over SW: 🔄 重新激活<br/>(变量丢失!)
    SW->>API: 执行操作
    deactivate SW
```

### 保活方案代码示例

**方案一：监听长期事件**

```javascript
// background/service-worker.js
// ❌ 错误做法：使用 setInterval（会在休眠后失效）
setInterval(() => {
  console.log('心跳'); // 这个不会持续执行
}, 10000);

// ✅ 正确做法：使用 chrome.alarms API
chrome.alarms.create('keepAlive', {
  periodInMinutes: 0.5 // 每30秒触发一次
});

chrome.alarms.onAlarm.addListener((alarm) => {
  if (alarm.name === 'keepAlive') {
    console.log('Service Worker 保持活跃');
  }
});
```

**方案二：使用长连接**

```javascript
// content-script.js
// 建立长连接，保持 Service Worker 活跃
let port;

function connectToBackground() {
  port = chrome.runtime.connect({ name: 'keepAlive' });
  
  port.onDisconnect.addListener(() => {
    console.log('连接断开，5秒后重连');
    setTimeout(connectToBackground, 5000);
  });
}

connectToBackground();
```

## 🌍 Content Script 的隔离世界

### 三个世界的隔离关系

```mermaid
graph TD
    subgraph "ISOLATED World<br/>(Content Script)"
        A[✅ 可访问 DOM]
        B[✅ 可使用 Chrome API]
        C[❌ 无法访问 window 对象]
        D[❌ 无法访问页面 JS 变量]
    end
    
    subgraph "MAIN World<br/>(网页上下文)"
        E[✅ 可访问 DOM]
        F[✅ 可访问 window 对象]
        G[❌ 无法使用 Chrome API]
    end
    
    subgraph "真实网页"
        H[DOM 树]
    end
    
    A --> H
    E --> H
    
    style A fill:#4ecdc4
    style E fill:#96ceb4
    style H fill:#ffeaa7
```

### 实战代码：跨世界通信

```javascript
// content-script.js (ISOLATED World)
// 方法1：通过 window.postMessage 通信
window.postMessage({
  type: 'FROM_CONTENT_SCRIPT',
  payload: { userId: 123 }
}, '*');

// 监听来自页面的消息
window.addEventListener('message', (event) => {
  if (event.data.type === 'FROM_PAGE') {
    console.log('收到页面消息:', event.data.payload);
  }
});

// 方法2：注入脚本到 MAIN World
const script = document.createElement('script');
script.textContent = `
  // 这段代码运行在 MAIN World，可以访问 window
  console.log('访问网页的全局变量:', window.myGlobalVar);
  
  // 向 Content Script 发送消息
  window.postMessage({
    type: 'FROM_PAGE',
    payload: { data: window.sensitiveData }
  }, '*');
`;
document.documentElement.appendChild(script);
script.remove();
```

## 🖥️ 三大入口全解析

### 入口对比表

| 特性 | Popup | SidePanel | DevTools Page |
|------|-------|-----------|---------------|
| 触发方式 | 点击工具栏图标 | 侧边栏图标 | F12 开发者工具 |
| 生命周期 | 关闭即销毁 | 持久存在 | 跟随 DevTools |
| 适用场景 | 快捷操作 | 持续交互界面 | 调试辅助工具 |
| 窗口大小 | 固定小窗口 | 可调整宽度 | 完整标签页 |
| 性能消耗 | 低 | 中 | 低 |

### Popup 示例

```json
// manifest.json
{
  "manifest_version": 3,
  "name": "我的插件",
  "version": "1.0.0",
  "action": {
    "default_popup": "popup.html",
    "default_icon": {
      "16": "icons/icon16.png",
      "48": "icons/icon48.png",
      "128": "icons/icon128.png"
    }
  }
}
```

```html
<!-- popup.html -->
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <style>
    body {
      width: 300px;
      padding: 20px;
      font-family: Arial, sans-serif;
    }
    button {
      width: 100%;
      padding: 10px;
      background: #4CAF50;
      color: white;
      border: none;
      border-radius: 4px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <h3>快捷操作面板</h3>
  <button id="executeBtn">执行操作</button>
  <script src="popup.js"></script>
</body>
</html>
```

```javascript
// popup.js
document.getElementById('executeBtn').addEventListener('click', async () => {
  // 获取当前标签页
  const [tab] = await chrome.tabs.query({ active: true, currentWindow: true });
  
  // 向 Content Script 发送消息
  chrome.tabs.sendMessage(tab.id, {
    action: 'execute',
    data: { timestamp: Date.now() }
  });
});
```

### SidePanel 示例（Chrome 114+）

```json
// manifest.json
{
  "manifest_version": 3,
  "name": "侧边栏演示",
  "version": "1.0.0",
  "side_panel": {
    "default_path": "sidepanel.html"
  },
  "permissions": ["sidePanel"]
}
```

```mermaid
sequenceDiagram
    participant User as 用户
    participant Icon as 侧边栏图标
    participant Panel as SidePanel页面
    participant BG as Service Worker
    
    User->>Icon: 点击图标
    Icon->>Panel: 打开侧边栏
    activate Panel
    Note over Panel: 持久运行，不会关闭
    Panel->>BG: 发送消息
    BG-->>Panel: 返回数据
    User->>Icon: 再次点击
    Icon->>Panel: 关闭侧边栏
    deactivate Panel
```

---

[下一章：02. 工业级环境搭建 →](./02-工业级环境搭建.md)

[返回本阶段目录](./README.md) | [返回课程导航](../00-课程导航.md)
