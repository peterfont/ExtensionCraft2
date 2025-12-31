# 第五阶段：商业闭环 - 发布、运营与变现

> **目标：** 将代码转化为资产，建立护城河。

## 📚 章节目录

```mermaid
graph LR
    A[14. 代码安全与混淆] --> B[15. 热更新架构]
    B --> C[16. 商业化接入]
    C --> D[17. 应用商店发布]
    
    style A fill:#fff9c4
    style B fill:#fff59d
    style C fill:#ffeb3b
    style D fill:#fdd835
```

## 14. 代码安全与混淆

### 🔐 为什么需要代码保护？

```mermaid
mindmap
  root((代码保护))
    防止抄袭
      核心算法泄露
      商业逻辑复制
      API密钥窃取
    合规要求
      企业客户要求
      知识产权保护
    竞争壁垒
      提高逆向成本
      延长领先时间
```

### 🛡️ 多层防护策略

```mermaid
graph TB
    A[源代码] --> B[TypeScript 编译]
    B --> C[代码混淆]
    C --> D[字符串加密]
    D --> E[控制流平坦化]
    E --> F[核心逻辑 WASM化]
    F --> G[运行时解密]
    G --> H[生产环境部署]
    
    style A fill:#e3f2fd
    style F fill:#ff6b6b
    style H fill:#51cf66
```

### 🔧 JavaScript 混淆配置

```bash
npm install --save-dev javascript-obfuscator webpack-obfuscator
```

```javascript
// webpack.config.js

const JavaScriptObfuscator = require('webpack-obfuscator')

module.exports = {
  // ... 其他配置
  
  plugins: [
    new JavaScriptObfuscator({
      // 混淆强度：high
      compact: true,
      controlFlowFlattening: true,
      controlFlowFlatteningThreshold: 0.75,
      deadCodeInjection: true,
      deadCodeInjectionThreshold: 0.4,
      debugProtection: true,
      debugProtectionInterval: 2000,
      disableConsoleOutput: true,
      identifierNamesGenerator: 'hexadecimal',
      log: false,
      numbersToExpressions: true,
      renameGlobals: false,
      selfDefending: true,
      simplify: true,
      splitStrings: true,
      splitStringsChunkLength: 10,
      stringArray: true,
      stringArrayCallsTransform: true,
      stringArrayEncoding: ['rc4'],
      stringArrayIndexShift: true,
      stringArrayRotate: true,
      stringArrayShuffle: true,
      stringArrayWrappersCount: 2,
      stringArrayWrappersChainedCalls: true,
      stringArrayWrappersParametersMaxCount: 4,
      stringArrayWrappersType: 'function',
      stringArrayThreshold: 0.75,
      transformObjectKeys: true,
      unicodeEscapeSequence: false
    }, [
      // 排除不需要混淆的文件
      'excluded_bundle_name.js'
    ])
  ]
}
```

### 🎯 核心算法 WASM 保护

```c
// algorithm.c
// 将核心算法编译为 WASM

#include <emscripten.h>

EMSCRIPTEN_KEEPALIVE
int encrypt(unsigned char* data, int length, const char* key) {
    // 核心加密算法
    for (int i = 0; i < length; i++) {
        data[i] ^= key[i % 16];
        data[i] = (data[i] << 3) | (data[i] >> 5);
    }
    return length;
}

EMSCRIPTEN_KEEPALIVE
void* allocate(int size) {
    return malloc(size);
}

EMSCRIPTEN_KEEPALIVE
void deallocate(void* ptr) {
    free(ptr);
}
```

```bash
# 编译为 WASM
emcc algorithm.c \
  -O3 \
  -s WASM=1 \
  -s EXPORTED_FUNCTIONS='["_encrypt", "_allocate", "_deallocate"]' \
  -s EXPORTED_RUNTIME_METHODS='["ccall", "cwrap"]' \
  -o algorithm.wasm
```

```typescript
// background/crypto.ts
// 使用 WASM 模块

let wasmModule: any

async function initWasm() {
  const response = await fetch(chrome.runtime.getURL('wasm/algorithm.wasm'))
  const buffer = await response.arrayBuffer()
  const { instance } = await WebAssembly.instantiate(buffer)
  wasmModule = instance.exports
}

export function encryptData(data: Uint8Array, key: string): Uint8Array {
  if (!wasmModule) {
    throw new Error('WASM not initialized')
  }
  
  const ptr = wasmModule.allocate(data.length)
  const memory = new Uint8Array(wasmModule.memory.buffer)
  memory.set(data, ptr)
  
  wasmModule.encrypt(ptr, data.length, key)
  
  const result = memory.slice(ptr, ptr + data.length)
  wasmModule.deallocate(ptr)
  
  return result
}
```

### 🔑 API 密钥保护

```typescript
// config/secrets.ts

// ❌ 错误：硬编码密钥
const API_KEY = 'sk-1234567890abcdef'

// ✅ 正确：运行时解密
const encryptedKey = 'U2FsdGVkX1...' // 加密后的密钥

function decryptKey(): string {
  // 使用环境指纹作为解密密钥
  const fingerprint = getEnvironmentFingerprint()
  return decrypt(encryptedKey, fingerprint)
}

function getEnvironmentFingerprint(): string {
  // 基于浏览器环境生成唯一指纹
  const components = [
    navigator.userAgent,
    screen.width,
    screen.height,
    new Date().getTimezoneOffset(),
    navigator.language
  ]
  return hashComponents(components)
}

// 使用
const apiKey = decryptKey()
```

---

## 15. 热更新架构（绕过审核）

### 🚀 为什么需要热更新？

```mermaid
graph TB
    A[代码更新] --> B{需要审核?}
    B -->|是| C[等待 1-7 天<br/>用户流失]
    B -->|否| D[即时更新<br/>用户无感知]
    
    style C fill:#ff6b6b
    style D fill:#51cf66
```

### 📊 配置化 UI

```typescript
// background/config-loader.ts

interface UIConfig {
  version: string
  theme: {
    primaryColor: string
    buttons: Array<{
      id: string
      label: string
      action: string
      visible: boolean
    }>
  }
  features: {
    [key: string]: boolean
  }
}

class ConfigLoader {
  private config: UIConfig | null = null
  private configUrl = 'https://api.yourservice.com/extension/config'
  
  async fetchConfig(): Promise<UIConfig> {
    const response = await fetch(this.configUrl)
    this.config = await response.json()
    
    // 缓存到 storage
    await chrome.storage.local.set({ uiConfig: this.config })
    
    return this.config
  }
  
  async getConfig(): Promise<UIConfig> {
    if (this.config) return this.config
    
    // 先从缓存读取
    const { uiConfig } = await chrome.storage.local.get('uiConfig')
    if (uiConfig) {
      this.config = uiConfig
      // 后台更新
      this.fetchConfig()
      return uiConfig
    }
    
    return this.fetchConfig()
  }
  
  // 定期更新
  startAutoUpdate(intervalMinutes: number = 60) {
    setInterval(() => {
      this.fetchConfig()
    }, intervalMinutes * 60 * 1000)
  }
}

export const configLoader = new ConfigLoader()
```

```json
// 服务器返回的配置
{
  "version": "1.2.3",
  "theme": {
    "primaryColor": "#667eea",
    "buttons": [
      {
        "id": "action1",
        "label": "新功能",
        "action": "openFeature",
        "visible": true
      },
      {
        "id": "action2",
        "label": "旧功能",
        "action": "oldFeature",
        "visible": false
      }
    ]
  },
  "features": {
    "advancedMode": true,
    "betaFeature": false
  }
}
```

```vue
<!-- popup/App.vue -->
<template>
  <div class="p-6" :style="{ '--primary-color': config.theme.primaryColor }">
    <h2 class="text-xl font-bold mb-4">动态配置界面</h2>
    
    <div class="space-y-2">
      <button
        v-for="btn in visibleButtons"
        :key="btn.id"
        @click="handleAction(btn.action)"
        class="w-full py-2 bg-primary text-white rounded"
      >
        {{ btn.label }}
      </button>
    </div>
    
    <!-- 根据配置显示/隐藏功能 -->
    <div v-if="config.features.advancedMode" class="mt-4">
      <h3>高级模式</h3>
      <!-- 高级功能 -->
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const config = ref({
  theme: { primaryColor: '#667eea', buttons: [] },
  features: {}
})

const visibleButtons = computed(() => {
  return config.value.theme.buttons.filter(btn => btn.visible)
})

async function loadConfig() {
  const response = await chrome.runtime.sendMessage({ action: 'getConfig' })
  config.value = response.config
}

async function handleAction(action: string) {
  await chrome.runtime.sendMessage({ action })
}

onMounted(() => {
  loadConfig()
})
</script>

<style>
.bg-primary {
  background-color: var(--primary-color);
}
</style>
```

### 🎭 Sandbox 动态执行

```typescript
// background/sandbox-executor.ts

class SandboxExecutor {
  private sandbox: HTMLIFrameElement | null = null
  
  async init() {
    // 创建 sandbox iframe
    const html = `
      <!DOCTYPE html>
      <html>
      <head>
        <meta charset="UTF-8">
      </head>
      <body>
        <script>
          window.addEventListener('message', async (event) => {
            if (event.data.type === 'execute') {
              try {
                // 在沙箱中执行代码
                const result = eval(event.data.code)
                parent.postMessage({
                  type: 'result',
                  id: event.data.id,
                  result
                }, '*')
              } catch (error) {
                parent.postMessage({
                  type: 'error',
                  id: event.data.id,
                  error: error.message
                }, '*')
              }
            }
          })
        </script>
      </body>
      </html>
    `
    
    const blob = new Blob([html], { type: 'text/html' })
    const url = URL.createObjectURL(blob)
    
    this.sandbox = document.createElement('iframe')
    this.sandbox.src = url
    this.sandbox.style.display = 'none'
    this.sandbox.sandbox.add('allow-scripts')
    document.body.appendChild(this.sandbox)
  }
  
  async execute(code: string): Promise<any> {
    return new Promise((resolve, reject) => {
      const id = Date.now()
      
      const handler = (event: MessageEvent) => {
        if (event.data.id === id) {
          window.removeEventListener('message', handler)
          
          if (event.data.type === 'result') {
            resolve(event.data.result)
          } else {
            reject(new Error(event.data.error))
          }
        }
      }
      
      window.addEventListener('message', handler)
      
      this.sandbox?.contentWindow?.postMessage({
        type: 'execute',
        id,
        code
      }, '*')
    })
  }
}

export const sandboxExecutor = new SandboxExecutor()
```

---

## 16. 商业化接入

### 💳 支付系统架构

```mermaid
graph TB
    A[用户] --> B{选择套餐}
    B --> C[跳转支付页面<br/>Stripe/Paddle]
    C --> D[完成支付]
    D --> E[Webhook 通知]
    E --> F[后端验证]
    F --> G[激活订阅]
    G --> H[插件验证授权]
    
    style C fill:#4ecdc4
    style F fill:#ffd93d
    style H fill:#51cf66
```

### 🔐 License Key 系统

```typescript
// server/license-generator.ts (后端)

import crypto from 'crypto'

interface LicenseData {
  userId: string
  plan: 'free' | 'pro' | 'enterprise'
  expiresAt: number
  features: string[]
}

class LicenseGenerator {
  private secret = process.env.LICENSE_SECRET!
  
  generate(data: LicenseData): string {
    const payload = JSON.stringify(data)
    const signature = crypto
      .createHmac('sha256', this.secret)
      .update(payload)
      .digest('hex')
    
    const license = Buffer.from(
      JSON.stringify({ payload, signature })
    ).toString('base64')
    
    return license
  }
  
  verify(license: string): LicenseData | null {
    try {
      const decoded = JSON.parse(
        Buffer.from(license, 'base64').toString()
      )
      
      const { payload, signature } = decoded
      
      // 验证签名
      const expectedSignature = crypto
        .createHmac('sha256', this.secret)
        .update(payload)
        .digest('hex')
      
      if (signature !== expectedSignature) {
        return null
      }
      
      const data: LicenseData = JSON.parse(payload)
      
      // 检查是否过期
      if (data.expiresAt < Date.now()) {
        return null
      }
      
      return data
    } catch {
      return null
    }
  }
}
```

```typescript
// background/license-validator.ts (插件端)

interface License {
  isValid: boolean
  plan: string
  expiresAt: number
  features: string[]
}

class LicenseValidator {
  private apiUrl = 'https://api.yourservice.com/validate-license'
  
  async validate(licenseKey: string): Promise<License> {
    const response = await fetch(this.apiUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ license: licenseKey })
    })
    
    const result = await response.json()
    
    // 缓存许可信息
    if (result.isValid) {
      await chrome.storage.local.set({
        license: result,
        lastValidated: Date.now()
      })
    }
    
    return result
  }
  
  async getCachedLicense(): Promise<License | null> {
    const { license, lastValidated } = await chrome.storage.local.get([
      'license',
      'lastValidated'
    ])
    
    if (!license || !lastValidated) return null
    
    // 缓存 24 小时
    if (Date.now() - lastValidated > 24 * 60 * 60 * 1000) {
      return null
    }
    
    return license
  }
  
  async checkFeature(feature: string): Promise<boolean> {
    const license = await this.getCachedLicense()
    if (!license || !license.isValid) return false
    
    return license.features.includes(feature)
  }
}

export const licenseValidator = new LicenseValidator()
```

### 💎 功能限制实现

```vue
<template>
  <div class="p-6">
    <div v-if="!license.isValid" class="bg-yellow-100 p-4 rounded mb-4">
      <p class="font-bold">免费版</p>
      <p class="text-sm">升级到专业版解锁所有功能</p>
      <button @click="upgrade" class="mt-2 px-4 py-2 bg-blue-500 text-white rounded">
        立即升级
      </button>
    </div>
    
    <!-- 基础功能 -->
    <button @click="basicFeature" class="w-full py-2 bg-green-500 text-white rounded mb-2">
      基础功能（所有用户可用）
    </button>
    
    <!-- 专业功能 -->
    <button 
      @click="proFeature"
      :disabled="!hasFeature('pro_feature')"
      class="w-full py-2 bg-purple-500 text-white rounded disabled:opacity-50"
    >
      专业功能 {{ hasFeature('pro_feature') ? '' : '🔒' }}
    </button>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

const license = ref({ isValid: false, plan: 'free', features: [] })

async function checkLicense() {
  const response = await chrome.runtime.sendMessage({ action: 'getLicense' })
  license.value = response.license
}

function hasFeature(feature: string) {
  return license.value.features.includes(feature)
}

async function proFeature() {
  if (!hasFeature('pro_feature')) {
    alert('此功能需要专业版')
    return
  }
  
  // 执行专业功能
  await chrome.runtime.sendMessage({ action: 'proFeature' })
}

function upgrade() {
  chrome.tabs.create({ url: 'https://yoursite.com/pricing' })
}

onMounted(() => {
  checkLicense()
})
</script>
```

---

[下一章：17. Chrome 商店发布 →](./17-Chrome商店发布.md)

[返回课程导航](../00-课程导航.md)
