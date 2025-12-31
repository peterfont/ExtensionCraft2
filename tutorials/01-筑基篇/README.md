# 第一阶段：筑基 - 现代插件架构与工程化

> **目标：** 抛弃刀耕火种的原生 JS，掌握大厂级的插件开发流水线。

## 📚 本阶段章节

```mermaid
graph LR
    A[01. Manifest V3<br/>深度解构] --> B[02. 工业级<br/>环境搭建]
    B --> C[03. 完美<br/>通信架构]
    C --> D[04. 数据<br/>持久化方案]
    
    style A fill:#e3f2fd
    style B fill:#f3e5f5
    style C fill:#e8f5e9
    style D fill:#fff9c4
```

## 🎯 学习目标

完成本阶段后，你将掌握：

- ✅ **Manifest V3 架构**：深入理解插件的核心组件和生命周期
- ✅ **现代化开发环境**：使用 Vite + Vue3/React + TypeScript
- ✅ **消息通信机制**：构建统一的消息路由系统
- ✅ **数据持久化**：封装类 Pinia/Redux 的状态管理

## 📖 章节列表

### [01. 降维打击：Manifest V3 深度解构](./01-Manifest-V3深度解构.md)

**核心内容**：
- Service Worker 的"短命"特性与保活方案
- Content Script 与页面的隔离墙（World 概念）
- Popup、SidePanel、DevTools Page 三大入口全解析

**预计时长**：2-3小时

---

### [02. 工业级环境搭建：Vite + Vue3/React](./02-工业级环境搭建.md)

**核心内容**：
- 使用 CRXJS 或 Webpack 实现极速 HMR
- TypeScript 强类型支持配置
- TailwindCSS 原子化样式开发

**预计时长**：3-4小时

---

### [03. 完美通信架构：Message Passing 设计模式](./03-完美通信架构.md)

**核心内容**：
- 统一的消息路由器设计
- 长连接 vs 短连接的最佳实践
- 跨域通信：Extension 与网页的数据交换

**预计时长**：3-4小时

---

### [04. 数据持久化方案](./04-数据持久化方案.md)

**核心内容**：
- chrome.storage 封装：类 Pinia/Redux 状态管理
- Local vs Sync vs Session 的区别与配额限制
- Vue3 组合式 API 封装

**预计时长**：2-3小时

---

## 🛠️ 实践项目

完成本阶段后，建议完成以下练习：

### 练习 1：创建个人插件脚手架

搭建一个包含以下功能的基础插件：
- Popup 弹窗界面（Vue3 + TailwindCSS）
- Service Worker 后台脚本
- Content Script 内容脚本
- 完整的消息通信系统

### 练习 2：实现配置管理面板

创建一个设置页面，支持：
- 主题切换（深色/浅色）
- 多语言支持
- 配置数据自动保存和同步

## 📊 知识图谱

```mermaid
mindmap
  root((第一阶段<br/>筑基))
    Manifest V3
      Service Worker
        保活方案
        生命周期
      Content Script
        隔离世界
        DOM访问
      三大入口
        Popup
        SidePanel
        DevTools
    现代工程化
      Vite
        HMR热更新
        快速构建
      Vue3/React
        组件化
        TypeScript
      TailwindCSS
        原子化样式
    消息通信
      短连接
        sendMessage
      长连接
        connect
      路由器
        统一管理
    数据持久化
      chrome.storage
        local
        sync
        session
      状态管理
        封装
        监听

### 📖 核心概念

Manifest V3 是 Chrome 插件的第三代架构，相比 V2 有重大变化。理解其架构是开发现代插件的基础。

#### 插件架构全景图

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

### 🔥 Service Worker 的特性与痛点

#### 生命周期对比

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

#### 保活方案代码示例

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

### 🌍 Content Script 的隔离世界

#### 三个世界的隔离关系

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

#### 实战代码：跨世界通信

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

### 🖥️ 三大入口全解析

#### 入口对比表

| 特性 | Popup | SidePanel | DevTools Page |
|------|-------|-----------|---------------|
| 触发方式 | 点击工具栏图标 | 侧边栏图标 | F12 开发者工具 |
| 生命周期 | 关闭即销毁 | 持久存在 | 跟随 DevTools |
| 适用场景 | 快捷操作 | 持续交互界面 | 调试辅助工具 |
| 窗口大小 | 固定小窗口 | 可调整宽度 | 完整标签页 |
| 性能消耗 | 低 | 中 | 低 |

#### Popup 示例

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

#### SidePanel 示例（Chrome 114+）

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

## 02. 工业级环境搭建：Vite + Vue3/React

### 🏗️ 为什么需要现代化构建工具？

#### 传统 vs 现代开发对比

```mermaid
graph LR
    subgraph "传统开发 ❌"
        A1[原生JS] --> A2[手动刷新]
        A2 --> A3[全局变量污染]
        A3 --> A4[难以维护]
    end
    
    subgraph "现代开发 ✅"
        B1[Vue3/React] --> B2[HMR热更新]
        B2 --> B3[模块化]
        B3 --> B4[TypeScript]
        B4 --> B5[易于维护]
    end
    
    style A4 fill:#ff6b6b
    style B5 fill:#51cf66
```

### 🚀 使用 CRXJS + Vite 快速搭建

#### 项目结构

```
my-extension/
├── public/
│   └── icons/
│       ├── icon16.png
│       ├── icon48.png
│       └── icon128.png
├── src/
│   ├── background/
│   │   └── index.ts          # Service Worker
│   ├── content/
│   │   ├── index.ts          # Content Script
│   │   └── style.css
│   ├── popup/
│   │   ├── App.vue
│   │   ├── main.ts
│   │   └── index.html
│   ├── sidepanel/
│   │   ├── App.vue
│   │   ├── main.ts
│   │   └── index.html
│   └── manifest.json
├── package.json
├── vite.config.ts
├── tsconfig.json
└── tailwind.config.js
```

#### 一键安装脚本

```bash
# 创建项目
npm create vite@latest my-extension -- --template vue-ts

cd my-extension

# 安装 CRXJS
npm install @crxjs/vite-plugin -D

# 安装 TailwindCSS
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# 安装类型定义
npm install -D @types/chrome
```

#### vite.config.ts 配置

```typescript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { crx } from '@crxjs/vite-plugin'
import manifest from './src/manifest.json'

export default defineConfig({
  plugins: [
    vue(),
    crx({ manifest })
  ],
  server: {
    port: 5173,
    strictPort: true,
    hmr: {
      port: 5173
    }
  }
})
```

#### manifest.json 配置

```json
{
  "manifest_version": 3,
  "name": "Modern Extension",
  "version": "1.0.0",
  "description": "基于 Vue3 + Vite 的现代化插件",
  "icons": {
    "16": "icons/icon16.png",
    "48": "icons/icon48.png",
    "128": "icons/icon128.png"
  },
  "action": {
    "default_popup": "src/popup/index.html"
  },
  "background": {
    "service_worker": "src/background/index.ts",
    "type": "module"
  },
  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["src/content/index.ts"],
      "css": ["src/content/style.css"]
    }
  ],
  "permissions": [
    "storage",
    "tabs",
    "activeTab"
  ],
  "host_permissions": [
    "http://*/*",
    "https://*/*"
  ]
}
```

#### TailwindCSS 配置

```javascript
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./src/**/*.{vue,js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

```css
/* src/popup/style.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### 🎨 Vue3 示例：Popup 界面

```vue
<!-- src/popup/App.vue -->
<template>
  <div class="w-96 p-6 bg-gradient-to-br from-blue-50 to-purple-50">
    <h1 class="text-2xl font-bold text-gray-800 mb-4">
      🚀 现代化插件
    </h1>
    
    <div class="space-y-4">
      <!-- 统计卡片 -->
      <div class="bg-white rounded-lg shadow p-4">
        <div class="flex items-center justify-between">
          <span class="text-gray-600">当前标签页</span>
          <span class="text-2xl font-bold text-blue-600">
            {{ tabCount }}
          </span>
        </div>
      </div>
      
      <!-- 操作按钮 -->
      <button
        @click="handleExecute"
        :disabled="loading"
        class="w-full py-3 bg-blue-600 text-white rounded-lg 
               hover:bg-blue-700 transition-colors disabled:opacity-50"
      >
        {{ loading ? '执行中...' : '执行操作' }}
      </button>
      
      <!-- 结果展示 -->
      <div v-if="result" class="bg-green-100 border border-green-400 
                                text-green-700 px-4 py-3 rounded">
        {{ result }}
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

const tabCount = ref(0)
const loading = ref(false)
const result = ref('')

onMounted(async () => {
  // 获取所有标签页数量
  const tabs = await chrome.tabs.query({})
  tabCount.value = tabs.length
})

const handleExecute = async () => {
  loading.value = true
  
  try {
    // 获取当前标签页
    const [tab] = await chrome.tabs.query({ 
      active: true, 
      currentWindow: true 
    })
    
    // 发送消息到 Content Script
    const response = await chrome.tabs.sendMessage(tab.id!, {
      action: 'execute'
    })
    
    result.value = response.message
  } catch (error) {
    result.value = '操作失败: ' + error.message
  } finally {
    loading.value = false
  }
}
</script>
```

### 🔧 TypeScript 类型支持

```typescript
// src/types/chrome.d.ts
// 扩展 Chrome API 类型

declare namespace chrome {
  export namespace runtime {
    export interface Message {
      action: string
      data?: any
    }
    
    export interface Response {
      success: boolean
      message: string
      data?: any
    }
  }
}
```

```typescript
// src/background/index.ts
// Service Worker 示例

chrome.runtime.onInstalled.addListener(() => {
  console.log('插件已安装')
  
  // 初始化存储
  chrome.storage.local.set({
    isEnabled: true,
    config: {
      theme: 'light',
      autoRun: false
    }
  })
})

// 监听消息
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  console.log('收到消息:', message)
  
  if (message.action === 'getData') {
    // 异步操作需要返回 true
    chrome.storage.local.get(['config'], (result) => {
      sendResponse({
        success: true,
        data: result.config
      })
    })
    return true // 保持消息通道开启
  }
})
```

### 🎯 开发调试流程

```mermaid
flowchart TD
    A[编写代码] --> B[npm run dev]
    B --> C[Vite 启动开发服务器]
    C --> D[自动生成 dist/ 目录]
    D --> E[Chrome 扩展页面加载]
    E --> F{代码修改?}
    F -->|是| G[HMR 热更新]
    G --> H[浏览器自动刷新]
    H --> F
    F -->|否| I[继续开发]
    
    style C fill:#4ecdc4
    style G fill:#51cf66
```

**调试步骤：**

1. 运行 `npm run dev`
2. 打开 Chrome，访问 `chrome://extensions/`
3. 开启"开发者模式"
4. 点击"加载已解压的扩展程序"
5. 选择项目的 `dist/` 目录
6. 修改代码，自动热更新 🔥

---

[下一章：03. 完美通信架构 →](./03-完美通信架构.md)

[返回课程导航](../00-课程导航.md)
