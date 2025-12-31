# 06. 数据嗅探与 Hook 技术

## 🕵️ Hook 核心原理

通过重写浏览器原生API，在数据流经时进行拦截和记录。

```mermaid
graph TB
    A[网页调用 fetch/XHR] --> B{被Hook?}
    B -->|是| C[执行我们的代码]
    B -->|否| F[原生API]
    
    C --> D[记录请求信息]
    D --> E[调用原生API]
    E --> G[拦截响应]
    G --> H[记录响应信息]
    H --> I[返回给网页]
    
    style C fill:#ff6b6b
    style D fill:#ffd93d
    style G fill:#ffd93d
```

## 🎣 XHR Hook 实现

```javascript
// content/xhr-hook.js
// 注入到 MAIN World

(function() {
  const originalXHR = window.XMLHttpRequest
  const originalOpen = originalXHR.prototype.open
  const originalSend = originalXHR.prototype.send
  
  // 存储所有请求
  window.__XHR_INTERCEPTED__ = []
  
  // Hook open 方法
  originalXHR.prototype.open = function(method, url, async, user, password) {
    this._method = method
    this._url = url
    this._requestHeaders = {}
    this._startTime = Date.now()
    
    return originalOpen.apply(this, arguments)
  }
  
  // Hook setRequestHeader
  const originalSetRequestHeader = originalXHR.prototype.setRequestHeader
  originalXHR.prototype.setRequestHeader = function(header, value) {
    this._requestHeaders[header] = value
    return originalSetRequestHeader.apply(this, arguments)
  }
  
  // Hook send 方法
  originalXHR.prototype.send = function(body) {
    const xhr = this
    
    // 记录请求信息
    const requestInfo = {
      id: `xhr-${Date.now()}-${Math.random()}`,
      method: xhr._method,
      url: xhr._url,
      headers: xhr._requestHeaders,
      body: body,
      startTime: xhr._startTime
    }
    
    // 监听响应
    const originalOnReadyStateChange = xhr.onreadystatechange
    
    xhr.onreadystatechange = function() {
      if (xhr.readyState === 4) {
        // 记录响应信息
        const responseInfo = {
          ...requestInfo,
          status: xhr.status,
          statusText: xhr.statusText,
          responseHeaders: xhr.getAllResponseHeaders(),
          response: xhr.response,
          responseText: xhr.responseText,
          responseType: xhr.responseType,
          duration: Date.now() - requestInfo.startTime
        }
        
        // 存储拦截的数据
        window.__XHR_INTERCEPTED__.push(responseInfo)
        
        // 触发自定义事件
        window.dispatchEvent(new CustomEvent('xhr-intercepted', {
          detail: responseInfo
        }))
        
        console.log('🎣 XHR 已拦截:', responseInfo)
      }
      
      if (originalOnReadyStateChange) {
        return originalOnReadyStateChange.apply(this, arguments)
      }
    }
    
    return originalSend.apply(this, arguments)
  }
  
  console.log('✅ XHR Hook 已注入')
})()
```

## 🎣 Fetch Hook 实现

```javascript
// content/fetch-hook.js

(function() {
  const originalFetch = window.fetch
  
  window.__FETCH_INTERCEPTED__ = []
  
  window.fetch = async function(...args) {
    const [resource, config] = args
    const url = typeof resource === 'string' ? resource : resource.url
    
    const requestInfo = {
      id: `fetch-${Date.now()}-${Math.random()}`,
      url,
      method: config?.method || 'GET',
      headers: config?.headers || {},
      body: config?.body,
      startTime: Date.now()
    }
    
    try {
      // 调用原生 fetch
      const response = await originalFetch.apply(this, args)
      
      // 克隆响应（因为 body 只能读取一次）
      const clonedResponse = response.clone()
      
      // 读取响应数据
      let responseData
      const contentType = response.headers.get('content-type')
      
      if (contentType?.includes('application/json')) {
        responseData = await clonedResponse.json()
      } else if (contentType?.includes('text')) {
        responseData = await clonedResponse.text()
      } else {
        responseData = await clonedResponse.blob()
      }
      
      const responseInfo = {
        ...requestInfo,
        status: response.status,
        statusText: response.statusText,
        headers: Object.fromEntries(response.headers.entries()),
        data: responseData,
        duration: Date.now() - requestInfo.startTime
      }
      
      window.__FETCH_INTERCEPTED__.push(responseInfo)
      
      window.dispatchEvent(new CustomEvent('fetch-intercepted', {
        detail: responseInfo
      }))
      
      console.log('🎣 Fetch 已拦截:', responseInfo)
      
      return response
    } catch (error) {
      console.error('❌ Fetch 错误:', error)
      throw error
    }
  }
  
  console.log('✅ Fetch Hook 已注入')
})()
```

## 🎣 WebSocket Hook 实现

```javascript
// content/websocket-hook.js

(function() {
  const originalWebSocket = window.WebSocket
  
  window.__WS_INTERCEPTED__ = []
  
  window.WebSocket = function(url, protocols) {
    const ws = new originalWebSocket(url, protocols)
    
    const wsInfo = {
      id: `ws-${Date.now()}-${Math.random()}`,
      url,
      protocols,
      messages: [],
      startTime: Date.now()
    }
    
    window.__WS_INTERCEPTED__.push(wsInfo)
    
    // Hook send
    const originalSend = ws.send
    ws.send = function(data) {
      wsInfo.messages.push({
        type: 'send',
        data,
        timestamp: Date.now()
      })
      
      console.log('📤 WS 发送:', data)
      
      window.dispatchEvent(new CustomEvent('ws-send', {
        detail: { id: wsInfo.id, data }
      }))
      
      return originalSend.apply(this, arguments)
    }
    
    // Hook onmessage
    ws.addEventListener('message', (event) => {
      wsInfo.messages.push({
        type: 'receive',
        data: event.data,
        timestamp: Date.now()
      })
      
      console.log('📥 WS 接收:', event.data)
      
      window.dispatchEvent(new CustomEvent('ws-receive', {
        detail: { id: wsInfo.id, data: event.data }
      }))
    })
    
    console.log('✅ WebSocket Hook 已注入:', url)
    
    return ws
  }
  
  // 复制原型
  window.WebSocket.prototype = originalWebSocket.prototype
  window.WebSocket.CONNECTING = originalWebSocket.CONNECTING
  window.WebSocket.OPEN = originalWebSocket.OPEN
  window.WebSocket.CLOSING = originalWebSocket.CLOSING
  window.WebSocket.CLOSED = originalWebSocket.CLOSED
})()
```

## 📊 Hook 数据收集面板

```vue
<!-- popup/components/NetworkMonitor.vue -->
<template>
  <div class="p-4">
    <h2 class="text-xl font-bold mb-4">🕵️ 网络监控</h2>
    
    <div class="flex gap-2 mb-4">
      <button @click="refreshData" class="px-4 py-2 bg-blue-500 text-white rounded">
        刷新
      </button>
      <button @click="clearData" class="px-4 py-2 bg-red-500 text-white rounded">
        清空
      </button>
      <button @click="exportData" class="px-4 py-2 bg-green-500 text-white rounded">
        导出
      </button>
    </div>
    
    <div class="space-y-2">
      <div 
        v-for="req in requests" 
        :key="req.id"
        class="border rounded p-3 hover:bg-gray-50"
      >
        <div class="flex justify-between items-start">
          <div class="flex-1">
            <div class="font-mono text-sm">
              <span :class="getMethodColor(req.method)">
                {{ req.method }}
              </span>
              {{ req.url }}
            </div>
            <div class="text-xs text-gray-500 mt-1">
              状态: {{ req.status }} | 耗时: {{ req.duration }}ms
            </div>
          </div>
          <button 
            @click="viewDetails(req)"
            class="text-blue-500 text-sm"
          >
            详情
          </button>
        </div>
        
        <details class="mt-2">
          <summary class="cursor-pointer text-sm text-gray-600">
            响应数据
          </summary>
          <pre class="mt-2 text-xs bg-gray-100 p-2 rounded overflow-auto max-h-40">{{ 
            JSON.stringify(req.data, null, 2) 
          }}</pre>
        </details>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

const requests = ref([])

const refreshData = async () => {
  const [tab] = await chrome.tabs.query({ active: true, currentWindow: true })
  
  const result = await chrome.scripting.executeScript({
    target: { tabId: tab.id! },
    func: () => {
      return {
        xhr: window.__XHR_INTERCEPTED__ || [],
        fetch: window.__FETCH_INTERCEPTED__ || [],
        ws: window.__WS_INTERCEPTED__ || []
      }
    }
  })
  
  const data = result[0].result
  requests.value = [
    ...data.xhr,
    ...data.fetch
  ].sort((a, b) => b.startTime - a.startTime)
}

const clearData = async () => {
  const [tab] = await chrome.tabs.query({ active: true, currentWindow: true })
  
  await chrome.scripting.executeScript({
    target: { tabId: tab.id! },
    func: () => {
      window.__XHR_INTERCEPTED__ = []
      window.__FETCH_INTERCEPTED__ = []
      window.__WS_INTERCEPTED__ = []
    }
  })
  
  requests.value = []
}

const exportData = () => {
  const dataStr = JSON.stringify(requests.value, null, 2)
  const blob = new Blob([dataStr], { type: 'application/json' })
  const url = URL.createObjectURL(blob)
  
  const a = document.createElement('a')
  a.href = url
  a.download = `network-data-${Date.now()}.json`
  a.click()
  
  URL.revokeObjectURL(url)
}

const getMethodColor = (method: string) => {
  const colors = {
    GET: 'text-green-600',
    POST: 'text-blue-600',
    PUT: 'text-orange-600',
    DELETE: 'text-red-600'
  }
  return colors[method] || 'text-gray-600'
}

onMounted(() => {
  refreshData()
})
</script>
```

---

[上一章：05. 网络请求偷天换日](./05-网络请求偷天换日.md) | [下一章：07. Protobuf逆向实战 →](./07-Protobuf逆向实战.md)

[返回本阶段目录](./README.md) | [返回课程导航](../00-课程导航.md)
