# 08. 自动化脚本：Puppeteer vs 插件

## 🎯 两种自动化方案对比

```mermaid
graph TB
    subgraph Puppeteer方案
        A1[Node.js进程] --> A2[启动Chrome]
        A2 --> A3[通过CDP协议控制]
        A3 --> A4[脚本化操作]
    end
    
    subgraph 插件方案
        B1[用户浏览器] --> B2[插件运行]
        B2 --> B3[直接操作DOM]
        B3 --> B4[原生API调用]
    end
    
    style A1 fill:#ffc9c9
    style B1 fill:#51cf66
```

| 特性 | Puppeteer | 浏览器插件 |
|------|-----------|-----------|
| 运行环境 | 独立 Chrome 进程 | 用户日常浏览器 |
| 需要安装 | 需要 Node.js | 仅需插件 |
| Cookie/登录态 | 需要重新登录 | 继承用户会话 |
| 反检测 | 容易被识别 | 难以检测 |
| 性能开销 | 启动慢、占内存 | 轻量级 |
| 适用场景 | 服务器端爬虫 | 用户端增强 |

## 🎯 插件自动化核心能力

通过 `chrome.scripting` API 注入脚本，实现：
- 🤖 自动填表、提交
- 📊 批量数据采集
- 🎮 模拟用户操作
- 📸 定时截图、监控

## 🚀 核心 API：chrome.scripting

### 注入脚本

```typescript
// background/automation.ts

export class AutomationEngine {
  /**
   * 在指定页面执行脚本
   */
  async executeScript<T>(
    tabId: number,
    func: () => T,
    args: any[] = []
  ): Promise<T> {
    const results = await chrome.scripting.executeScript({
      target: { tabId },
      func,
      args,
      world: 'MAIN' // 运行在页面的 MAIN world
    })
    
    return results[0].result
  }
  
  /**
   * 注入 CSS
   */
  async injectCSS(tabId: number, css: string) {
    await chrome.scripting.insertCSS({
      target: { tabId },
      css
    })
  }
  
  /**
   * 移除 CSS
   */
  async removeCSS(tabId: number, css: string) {
    await chrome.scripting.removeCSS({
      target: { tabId },
      css
    })
  }
}

export const automation = new AutomationEngine()
```

## 🎮 实战案例：自动化抢购脚本

### 架构设计

```mermaid
sequenceDiagram
    participant User as 用户
    participant BG as Background
    participant CS as Content Script
    participant Page as 目标网页
    
    User->>BG: 点击"开始监控"
    BG->>CS: 注入监控脚本
    
    loop 每秒轮询
        CS->>Page: 检查商品状态
        Page-->>CS: 返回状态
        
        alt 可购买
            CS->>Page: 自动点击购买
            CS->>BG: 通知成功
            BG->>User: 播放提示音
        else 不可购买
            CS->>CS: 继续等待
        end
    end
```

### 完整实现

```typescript
// content/auto-purchase.ts
// 注入到目标网页的脚本

interface PurchaseConfig {
  targetTime: number // 开抢时间戳
  buttonSelector: string // 购买按钮选择器
  statusSelector: string // 状态文本选择器
  interval: number // 检查间隔(ms)
}

class AutoPurchase {
  private config: PurchaseConfig
  private timer: number | null = null
  private running = false
  
  constructor(config: PurchaseConfig) {
    this.config = config
  }
  
  /**
   * 开始监控
   */
  start() {
    if (this.running) return
    
    this.running = true
    console.log('🎯 开始监控商品状态...')
    
    // 立即执行一次
    this.check()
    
    // 设置定时器
    this.timer = window.setInterval(() => {
      this.check()
    }, this.config.interval)
  }
  
  /**
   * 停止监控
   */
  stop() {
    if (this.timer) {
      clearInterval(this.timer)
      this.timer = null
    }
    this.running = false
    console.log('⏹️ 已停止监控')
  }
  
  /**
   * 检查商品状态
   */
  private async check() {
    const now = Date.now()
    
    // 未到开抢时间
    if (now < this.config.targetTime) {
      const remainingMs = this.config.targetTime - now
      console.log(`⏰ 距离开抢还有 ${Math.floor(remainingMs / 1000)} 秒`)
      return
    }
    
    // 查找购买按钮
    const button = document.querySelector(this.config.buttonSelector) as HTMLButtonElement
    if (!button) {
      console.log('❌ 未找到购买按钮')
      return
    }
    
    // 检查按钮状态
    const isDisabled = button.disabled || button.classList.contains('disabled')
    if (isDisabled) {
      console.log('⏳ 按钮未启用，继续等待...')
      return
    }
    
    // 检查状态文本
    const statusEl = document.querySelector(this.config.statusSelector)
    const statusText = statusEl?.textContent || ''
    
    if (statusText.includes('已售罄') || statusText.includes('下架')) {
      console.log('😢 商品已售罄')
      this.stop()
      return
    }
    
    // 可以购买了！
    console.log('🎉 商品可购买！开始操作...')
    await this.purchase(button)
  }
  
  /**
   * 执行购买操作
   */
  private async purchase(button: HTMLButtonElement) {
    try {
      // 模拟真实用户点击
      this.simulateClick(button)
      
      console.log('✅ 已点击购买按钮')
      
      // 通知 background
      window.postMessage({
        type: 'PURCHASE_SUCCESS',
        timestamp: Date.now()
      }, '*')
      
      // 等待页面跳转
      await this.waitForNavigation()
      
      // 如果有确认按钮，继续点击
      await this.sleep(500)
      const confirmBtn = document.querySelector('.confirm-btn')
      if (confirmBtn) {
        this.simulateClick(confirmBtn as HTMLButtonElement)
        console.log('✅ 已点击确认按钮')
      }
      
      this.stop()
    } catch (error) {
      console.error('❌ 购买失败:', error)
    }
  }
  
  /**
   * 模拟真实的用户点击
   */
  private simulateClick(element: HTMLElement) {
    const events = [
      new MouseEvent('mousedown', { bubbles: true, cancelable: true }),
      new MouseEvent('mouseup', { bubbles: true, cancelable: true }),
      new MouseEvent('click', { bubbles: true, cancelable: true })
    ]
    
    events.forEach(event => {
      element.dispatchEvent(event)
    })
  }
  
  /**
   * 等待页面跳转
   */
  private waitForNavigation(timeout = 5000): Promise<void> {
    return new Promise((resolve) => {
      const startUrl = location.href
      const timer = setInterval(() => {
        if (location.href !== startUrl) {
          clearInterval(timer)
          resolve()
        }
      }, 100)
      
      setTimeout(() => {
        clearInterval(timer)
        resolve()
      }, timeout)
    })
  }
  
  private sleep(ms: number) {
    return new Promise(resolve => setTimeout(resolve, ms))
  }
}

// 监听来自 background 的消息
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.action === 'startPurchase') {
    const purchase = new AutoPurchase(message.config)
    purchase.start()
    sendResponse({ success: true })
  }
})
```

### Background 控制器

```typescript
// background/purchase-controller.ts

interface PurchaseTask {
  id: string
  tabId: number
  config: PurchaseConfig
  status: 'waiting' | 'running' | 'success' | 'failed'
  createdAt: number
}

class PurchaseController {
  private tasks: Map<string, PurchaseTask> = new Map()
  
  /**
   * 创建抢购任务
   */
  async createTask(config: PurchaseConfig) {
    // 获取当前标签页
    const [tab] = await chrome.tabs.query({ active: true, currentWindow: true })
    if (!tab.id) throw new Error('无法获取标签页')
    
    const taskId = `task-${Date.now()}`
    
    const task: PurchaseTask = {
      id: taskId,
      tabId: tab.id,
      config,
      status: 'waiting',
      createdAt: Date.now()
    }
    
    this.tasks.set(taskId, task)
    
    // 注入脚本
    await chrome.scripting.executeScript({
      target: { tabId: tab.id },
      files: ['content/auto-purchase.js']
    })
    
    // 发送开始命令
    await chrome.tabs.sendMessage(tab.id, {
      action: 'startPurchase',
      config
    })
    
    task.status = 'running'
    
    console.log('✅ 抢购任务已创建:', taskId)
    return taskId
  }
  
  /**
   * 取消任务
   */
  async cancelTask(taskId: string) {
    const task = this.tasks.get(taskId)
    if (!task) return
    
    await chrome.tabs.sendMessage(task.tabId, {
      action: 'stopPurchase'
    })
    
    this.tasks.delete(taskId)
    console.log('⏹️ 任务已取消:', taskId)
  }
  
  /**
   * 获取所有任务
   */
  getTasks() {
    return Array.from(this.tasks.values())
  }
}

export const purchaseController = new PurchaseController()

// 监听成功消息
chrome.runtime.onMessage.addListener((message) => {
  if (message.type === 'PURCHASE_SUCCESS') {
    // 播放提示音
    chrome.notifications.create({
      type: 'basic',
      iconUrl: 'icons/success.png',
      title: '抢购成功！',
      message: '商品已成功加入购物车',
      priority: 2
    })
    
    // 播放音效
    const audio = new Audio('sounds/success.mp3')
    audio.play()
  }
})
```

### Popup 控制面板

```vue
<!-- popup/views/AutoPurchase.vue -->
<template>
  <div class="p-4">
    <h2 class="text-xl font-bold mb-4">🎯 自动抢购助手</h2>
    
    <div class="space-y-4">
      <div>
        <label class="block text-sm font-medium mb-2">
          开抢时间
        </label>
        <input 
          v-model="targetTime"
          type="datetime-local"
          class="w-full p-2 border rounded"
        />
      </div>
      
      <div>
        <label class="block text-sm font-medium mb-2">
          购买按钮选择器
        </label>
        <input 
          v-model="buttonSelector"
          type="text"
          placeholder=".buy-button"
          class="w-full p-2 border rounded font-mono text-sm"
        />
      </div>
      
      <div>
        <label class="block text-sm font-medium mb-2">
          状态文本选择器
        </label>
        <input 
          v-model="statusSelector"
          type="text"
          placeholder=".status-text"
          class="w-full p-2 border rounded font-mono text-sm"
        />
      </div>
      
      <div>
        <label class="block text-sm font-medium mb-2">
          检查间隔 (毫秒)
        </label>
        <input 
          v-model.number="interval"
          type="number"
          min="100"
          max="5000"
          class="w-full p-2 border rounded"
        />
      </div>
      
      <button 
        @click="startTask"
        :disabled="isRunning"
        class="w-full py-2 bg-green-500 text-white rounded hover:bg-green-600 disabled:bg-gray-300"
      >
        {{ isRunning ? '运行中...' : '开始监控' }}
      </button>
      
      <button 
        v-if="currentTaskId"
        @click="stopTask"
        class="w-full py-2 bg-red-500 text-white rounded hover:bg-red-600"
      >
        停止任务
      </button>
    </div>
    
    <div v-if="tasks.length" class="mt-6">
      <h3 class="font-semibold mb-2">任务列表</h3>
      <div class="space-y-2">
        <div 
          v-for="task in tasks"
          :key="task.id"
          class="border rounded p-3"
        >
          <div class="flex justify-between items-center">
            <span class="text-sm font-mono">{{ task.id }}</span>
            <span :class="getStatusClass(task.status)">
              {{ getStatusText(task.status) }}
            </span>
          </div>
          <div class="text-xs text-gray-500 mt-1">
            创建时间: {{ new Date(task.createdAt).toLocaleString() }}
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

const targetTime = ref('')
const buttonSelector = ref('.buy-button')
const statusSelector = ref('.status-text')
const interval = ref(500)
const isRunning = ref(false)
const currentTaskId = ref<string | null>(null)
const tasks = ref([])

const startTask = async () => {
  const targetTimestamp = new Date(targetTime.value).getTime()
  
  const response = await chrome.runtime.sendMessage({
    action: 'createPurchaseTask',
    config: {
      targetTime: targetTimestamp,
      buttonSelector: buttonSelector.value,
      statusSelector: statusSelector.value,
      interval: interval.value
    }
  })
  
  currentTaskId.value = response.taskId
  isRunning.value = true
  
  await loadTasks()
}

const stopTask = async () => {
  if (!currentTaskId.value) return
  
  await chrome.runtime.sendMessage({
    action: 'cancelPurchaseTask',
    taskId: currentTaskId.value
  })
  
  currentTaskId.value = null
  isRunning.value = false
  
  await loadTasks()
}

const loadTasks = async () => {
  const response = await chrome.runtime.sendMessage({
    action: 'getPurchaseTasks'
  })
  
  tasks.value = response.tasks
}

const getStatusClass = (status: string) => {
  const classes = {
    waiting: 'text-yellow-600',
    running: 'text-blue-600',
    success: 'text-green-600',
    failed: 'text-red-600'
  }
  return classes[status] || 'text-gray-600'
}

const getStatusText = (status: string) => {
  const texts = {
    waiting: '等待中',
    running: '运行中',
    success: '成功',
    failed: '失败'
  }
  return texts[status] || status
}

onMounted(() => {
  loadTasks()
})
</script>
```

## 🎯 反反爬虫技巧

```typescript
// content/anti-detection.ts
// 对抗自动化检测

export class AntiDetection {
  /**
   * 移除 webdriver 标识
   */
  static removeWebdriverFlag() {
    Object.defineProperty(navigator, 'webdriver', {
      get: () => false
    })
  }
  
  /**
   * 模拟真实的鼠标移动
   */
  static simulateMouseMove() {
    let x = Math.random() * window.innerWidth
    let y = Math.random() * window.innerHeight
    
    const interval = setInterval(() => {
      x += (Math.random() - 0.5) * 10
      y += (Math.random() - 0.5) * 10
      
      const event = new MouseEvent('mousemove', {
        clientX: x,
        clientY: y,
        bubbles: true
      })
      
      document.dispatchEvent(event)
    }, 50)
    
    return () => clearInterval(interval)
  }
  
  /**
   * 随机延迟
   */
  static async randomDelay(min = 100, max = 500) {
    const delay = Math.random() * (max - min) + min
    await new Promise(resolve => setTimeout(resolve, delay))
  }
}
```

---

[下一章：09. 表单自动填充 →](./09-表单自动填充.md)

[返回本阶段目录](./README.md) | [返回课程导航](../00-课程导航.md)
