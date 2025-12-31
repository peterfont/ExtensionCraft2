# 第四阶段：破壁者 - 突破浏览器极限

> **目标：** 结合本地能力与 AI，赋予插件操作系统级的权限。

## 📚 章节目录

```mermaid
graph LR
    A[11. Native Messaging] --> B[12. WASM + AI]
    B --> C[13. 浏览器指纹对抗]
    
    style A fill:#e8f5e9
    style B fill:#c8e6c9
    style C fill:#a5d6a7
```

## 11. 降维打击：Native Messaging 原生通信

### 🌉 打通浏览器与操作系统的桥梁

```mermaid
graph TB
    subgraph 浏览器
        A[Extension]
    end
    
    subgraph 本地系统
        B[Native Host<br/>Python/Go/Rust]
        C[文件系统]
        D[系统进程]
        E[硬件设备]
    end
    
    A <-->|JSON消息| B
    B --> C
    B --> D
    B --> E
    
    style A fill:#4ecdc4
    style B fill:#51cf66
```

### 🎯 能力矩阵

| 功能 | 纯浏览器插件 | Native Messaging |
|------|-------------|------------------|
| 读写本地文件 | ❌ | ✅ |
| 调用系统命令 | ❌ | ✅ |
| 操作打印机 | ❌ | ✅ |
| USB设备通信 | ❌ | ✅ |
| 数据库直连 | ❌ | ✅ |
| 性能计算 | 受限 | ✅ 无限制 |

### 🚀 完整实现流程

```mermaid
sequenceDiagram
    participant Ext as Extension
    participant Chrome as Chrome
    participant NH as Native Host
    participant OS as 操作系统
    
    Ext->>Chrome: chrome.runtime.connectNative()
    Chrome->>Chrome: 查找 manifest
    Chrome->>NH: 启动 native host 进程
    activate NH
    NH-->>Chrome: 连接建立
    Chrome-->>Ext: port 对象
    
    loop 持续通信
        Ext->>NH: port.postMessage(request)
        NH->>OS: 执行系统操作
        OS-->>NH: 操作结果
        NH-->>Ext: port.onMessage(response)
    end
    
    Ext->>NH: port.disconnect()
    deactivate NH
```

### 📝 步骤一：配置 Extension

```json
// manifest.json
{
  "name": "Native Messaging Demo",
  "version": "1.0.0",
  "manifest_version": 3,
  "permissions": ["nativeMessaging"],
  "background": {
    "service_worker": "background.js"
  }
}
```

```typescript
// background.ts

let nativePort: chrome.runtime.Port | null = null

/**
 * 连接到 Native Host
 */
function connectNativeHost() {
  nativePort = chrome.runtime.connectNative('com.mycompany.nativehost')
  
  nativePort.onMessage.addListener((message) => {
    console.log('收到 Native Host 消息:', message)
  })
  
  nativePort.onDisconnect.addListener(() => {
    console.log('Native Host 已断开')
    if (chrome.runtime.lastError) {
      console.error('错误:', chrome.runtime.lastError.message)
    }
    nativePort = null
  })
  
  return nativePort
}

/**
 * 发送消息到 Native Host
 */
async function sendToNative(action: string, data: any) {
  if (!nativePort) {
    connectNativeHost()
  }
  
  return new Promise((resolve, reject) => {
    const messageId = Date.now()
    
    const listener = (response: any) => {
      if (response.id === messageId) {
        nativePort?.onMessage.removeListener(listener)
        resolve(response)
      }
    }
    
    nativePort?.onMessage.addListener(listener)
    
    nativePort?.postMessage({
      id: messageId,
      action,
      data
    })
    
    // 超时处理
    setTimeout(() => {
      nativePort?.onMessage.removeListener(listener)
      reject(new Error('Timeout'))
    }, 10000)
  })
}

// 暴露 API
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.action === 'callNative') {
    sendToNative(message.nativeAction, message.data)
      .then(sendResponse)
      .catch(error => sendResponse({ error: error.message }))
    return true
  }
})
```

### 📝 步骤二：创建 Native Host (Python)

```python
#!/usr/bin/env python3
# native-host.py

import sys
import json
import struct
import os
import subprocess
from pathlib import Path

class NativeHost:
    def __init__(self):
        self.running = True
    
    def send_message(self, message):
        """发送消息到 Extension"""
        encoded_message = json.dumps(message).encode('utf-8')
        sys.stdout.buffer.write(struct.pack('I', len(encoded_message)))
        sys.stdout.buffer.write(encoded_message)
        sys.stdout.buffer.flush()
    
    def read_message(self):
        """从 Extension 读取消息"""
        text_length_bytes = sys.stdin.buffer.read(4)
        if len(text_length_bytes) == 0:
            return None
        
        text_length = struct.unpack('I', text_length_bytes)[0]
        text = sys.stdin.buffer.read(text_length).decode('utf-8')
        return json.loads(text)
    
    def handle_message(self, message):
        """处理消息"""
        action = message.get('action')
        data = message.get('data', {})
        message_id = message.get('id')
        
        response = {
            'id': message_id,
            'success': True
        }
        
        try:
            if action == 'readFile':
                # 读取文件
                file_path = data.get('path')
                with open(file_path, 'r', encoding='utf-8') as f:
                    content = f.read()
                response['data'] = {'content': content}
            
            elif action == 'writeFile':
                # 写入文件
                file_path = data.get('path')
                content = data.get('content')
                with open(file_path, 'w', encoding='utf-8') as f:
                    f.write(content)
                response['data'] = {'written': len(content)}
            
            elif action == 'executeCommand':
                # 执行系统命令
                command = data.get('command')
                result = subprocess.run(
                    command,
                    shell=True,
                    capture_output=True,
                    text=True,
                    timeout=10
                )
                response['data'] = {
                    'stdout': result.stdout,
                    'stderr': result.stderr,
                    'returncode': result.returncode
                }
            
            elif action == 'listDirectory':
                # 列出目录
                directory = data.get('path', '.')
                files = []
                for item in Path(directory).iterdir():
                    files.append({
                        'name': item.name,
                        'isDirectory': item.is_dir(),
                        'size': item.stat().st_size if item.is_file() else 0
                    })
                response['data'] = {'files': files}
            
            elif action == 'openExplorer':
                # 打开文件浏览器
                path = data.get('path', '.')
                if sys.platform == 'win32':
                    os.startfile(path)
                elif sys.platform == 'darwin':
                    subprocess.run(['open', path])
                else:
                    subprocess.run(['xdg-open', path])
                response['data'] = {'opened': True}
            
            else:
                response['success'] = False
                response['error'] = f'Unknown action: {action}'
        
        except Exception as e:
            response['success'] = False
            response['error'] = str(e)
        
        return response
    
    def run(self):
        """主循环"""
        while self.running:
            message = self.read_message()
            if message is None:
                break
            
            response = self.handle_message(message)
            self.send_message(response)

if __name__ == '__main__':
    host = NativeHost()
    host.run()
```

### 📝 步骤三：注册 Native Host

**macOS/Linux:**

```json
{
  "name": "com.mycompany.nativehost",
  "description": "Native Host for Extension",
  "path": "/usr/local/bin/native-host.py",
  "type": "stdio",
  "allowed_origins": [
    "chrome-extension://你的插件ID/"
  ]
}
```

保存到：
- macOS: `~/Library/Application Support/Google/Chrome/NativeMessagingHosts/com.mycompany.nativehost.json`
- Linux: `~/.config/google-chrome/NativeMessagingHosts/com.mycompany.nativehost.json`

**Windows:**

```json
{
  "name": "com.mycompany.nativehost",
  "description": "Native Host for Extension",
  "path": "C:\\Program Files\\MyExtension\\native-host.exe",
  "type": "stdio",
  "allowed_origins": [
    "chrome-extension://你的插件ID/"
  ]
}
```

注册表路径：
```
HKEY_CURRENT_USER\Software\Google\Chrome\NativeMessagingHosts\com.mycompany.nativehost
```

### 🎯 实战应用

```vue
<!-- popup/App.vue -->
<template>
  <div class="p-6 w-96">
    <h2 class="text-xl font-bold mb-4">📂 本地文件管理器</h2>
    
    <div class="space-y-3">
      <!-- 读取文件 -->
      <div>
        <input 
          v-model="filePath"
          placeholder="文件路径"
          class="w-full px-3 py-2 border rounded"
        />
        <button 
          @click="readFile"
          class="mt-2 w-full py-2 bg-blue-500 text-white rounded"
        >
          读取文件
        </button>
      </div>
      
      <!-- 写入文件 -->
      <div>
        <textarea
          v-model="fileContent"
          placeholder="文件内容"
          class="w-full px-3 py-2 border rounded h-24"
        ></textarea>
        <button 
          @click="writeFile"
          class="mt-2 w-full py-2 bg-green-500 text-white rounded"
        >
          保存文件
        </button>
      </div>
      
      <!-- 打开文件夹 -->
      <button 
        @click="openExplorer"
        class="w-full py-2 bg-purple-500 text-white rounded"
      >
        打开桌面文件夹
      </button>
      
      <!-- 结果显示 -->
      <div v-if="result" class="p-3 bg-gray-100 rounded text-sm">
        {{ result }}
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const filePath = ref('')
const fileContent = ref('')
const result = ref('')

async function callNative(action: string, data: any) {
  const response = await chrome.runtime.sendMessage({
    action: 'callNative',
    nativeAction: action,
    data
  })
  
  if (response.error) {
    throw new Error(response.error)
  }
  
  return response.data
}

async function readFile() {
  try {
    const data = await callNative('readFile', { path: filePath.value })
    fileContent.value = data.content
    result.value = `✅ 读取成功 (${data.content.length} 字符)`
  } catch (error: any) {
    result.value = `❌ 读取失败: ${error.message}`
  }
}

async function writeFile() {
  try {
    const data = await callNative('writeFile', {
      path: filePath.value,
      content: fileContent.value
    })
    result.value = `✅ 写入成功 (${data.written} 字节)`
  } catch (error: any) {
    result.value = `❌ 写入失败: ${error.message}`
  }
}

async function openExplorer() {
  try {
    await callNative('openExplorer', {
      path: '~/Desktop' // 根据系统调整
    })
    result.value = '✅ 文件夹已打开'
  } catch (error: any) {
    result.value = `❌ 打开失败: ${error.message}`
  }
}
</script>
```

---

## 12. 算力外挂：WASM + 端侧 AI

### 🧠 WebAssembly 性能对比

```mermaid
graph LR
    A[计算密集任务] --> B{选择方案}
    B -->|纯 JavaScript| C[性能: 1x<br/>100ms]
    B -->|WebAssembly| D[性能: 10x<br/>10ms]
    B -->|Native Messaging| E[性能: 50x<br/>2ms<br/>但有通信开销]
    
    style C fill:#ffc9c9
    style D fill:#c8e6c9
    style E fill:#51cf66
```

### 🚀 WASM 在插件中的应用

```typescript
// background/wasm-worker.ts

let wasmModule: any = null

/**
 * 加载 WASM 模块
 */
async function loadWasm() {
  const wasmUrl = chrome.runtime.getURL('wasm/image-processor.wasm')
  const response = await fetch(wasmUrl)
  const buffer = await response.arrayBuffer()
  
  const { instance } = await WebAssembly.instantiate(buffer, {
    env: {
      memory: new WebAssembly.Memory({ initial: 256 }),
      // 导入函数
    }
  })
  
  wasmModule = instance.exports
  console.log('✅ WASM 模块已加载')
}

/**
 * 图像处理示例
 */
function processImage(imageData: ImageData) {
  if (!wasmModule) {
    throw new Error('WASM module not loaded')
  }
  
  // 分配内存
  const ptr = wasmModule.allocate(imageData.data.length)
  
  // 复制数据到 WASM 内存
  const memory = new Uint8Array(wasmModule.memory.buffer)
  memory.set(imageData.data, ptr)
  
  // 调用 WASM 函数处理
  wasmModule.processImage(ptr, imageData.width, imageData.height)
  
  // 读取处理后的数据
  const processed = memory.slice(ptr, ptr + imageData.data.length)
  
  // 释放内存
  wasmModule.deallocate(ptr)
  
  return processed
}

// 初始化
loadWasm()
```

### 🤖 本地 AI：在浏览器中运行大模型

```typescript
// background/local-llm.ts

import { pipeline } from '@xenova/transformers'

let model: any = null

/**
 * 加载本地 AI 模型
 */
async function loadModel() {
  console.log('正在加载模型...')
  
  // 使用 Transformers.js 加载轻量级模型
  model = await pipeline(
    'text-classification',
    'Xenova/distilbert-base-uncased-finetuned-sst-2-english'
  )
  
  console.log('✅ 模型加载完成')
}

/**
 * 情感分析
 */
async function analyzeSentiment(text: string) {
  if (!model) {
    await loadModel()
  }
  
  const result = await model(text)
  return result
}

// 使用示例
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.action === 'analyzeSentiment') {
    analyzeSentiment(message.text)
      .then(sendResponse)
      .catch(error => sendResponse({ error: error.message }))
    return true
  }
})
```

### 📊 性能对比实例

```vue
<template>
  <div class="p-6">
    <h2 class="text-xl font-bold mb-4">⚡ 性能对比测试</h2>
    
    <div class="grid grid-cols-3 gap-4 mb-6">
      <div class="border rounded p-4">
        <h3 class="font-bold mb-2">Pure JS</h3>
        <p class="text-2xl">{{ jsTime }}ms</p>
        <button 
          @click="testJS"
          class="mt-2 w-full py-1 bg-blue-500 text-white rounded"
        >
          测试
        </button>
      </div>
      
      <div class="border rounded p-4">
        <h3 class="font-bold mb-2">WebAssembly</h3>
        <p class="text-2xl text-green-600">{{ wasmTime }}ms</p>
        <button 
          @click="testWasm"
          class="mt-2 w-full py-1 bg-green-500 text-white rounded"
        >
          测试
        </button>
      </div>
      
      <div class="border rounded p-4">
        <h3 class="font-bold mb-2">提升倍数</h3>
        <p class="text-3xl font-bold text-purple-600">
          {{ speedup }}x
        </p>
      </div>
    </div>
    
    <div class="bg-gray-100 p-4 rounded">
      <h3 class="font-bold mb-2">测试任务：计算 100万次斐波那契数列</h3>
      <p class="text-sm text-gray-600">
        WebAssembly 通常能提供 5-20 倍的性能提升
      </p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

const jsTime = ref(0)
const wasmTime = ref(0)

const speedup = computed(() => {
  if (wasmTime.value === 0) return 0
  return (jsTime.value / wasmTime.value).toFixed(2)
})

// Pure JS 实现
function fibonacci(n: number): number {
  if (n <= 1) return n
  return fibonacci(n - 1) + fibonacci(n - 2)
}

async function testJS() {
  const start = performance.now()
  for (let i = 0; i < 1000000; i++) {
    fibonacci(10)
  }
  jsTime.value = Math.round(performance.now() - start)
}

async function testWasm() {
  // 调用 WASM 版本
  const response = await chrome.runtime.sendMessage({
    action: 'wasmFibonacci',
    iterations: 1000000
  })
  wasmTime.value = response.time
}
</script>
```

---

[下一章：13. 浏览器指纹对抗 →](./13-浏览器指纹对抗.md)

[返回课程导航](../00-课程导航.md)
