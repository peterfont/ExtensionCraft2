# 07. 逆向工程：Protobuf 解析实战

## 🎯 什么是 Protobuf？

Protocol Buffers（Protobuf）是 Google 开发的数据序列化协议，比 JSON 更小、更快、更强类型。

```mermaid
graph LR
    A[JSON<br/>100KB] -->|压缩| B[Protobuf<br/>30KB]
    C[解析速度<br/>慢] -->|优化| D[解析速度<br/>快10x]
    
    style A fill:#ffc9c9
    style B fill:#51cf66
    style C fill:#ffc9c9
    style D fill:#51cf66
```

## 🔍 Protobuf 数据特征识别

```typescript
// background/protobuf-detector.ts

export class ProtobufDetector {
  /**
   * 检测响应是否为 Protobuf
   */
  static isProtobuf(response: Response): boolean {
    const contentType = response.headers.get('content-type') || ''
    
    // 常见的 Protobuf Content-Type
    const protobufTypes = [
      'application/x-protobuf',
      'application/octet-stream',
      'application/grpc',
      'application/vnd.google.protobuf'
    ]
    
    return protobufTypes.some(type => contentType.includes(type))
  }
  
  /**
   * 从二进制数据中推测 Protobuf 结构
   */
  static analyzeStructure(buffer: ArrayBuffer) {
    const view = new DataView(buffer)
    const fields = new Map<number, any[]>()
    
    let offset = 0
    while (offset < view.byteLength) {
      try {
        // Protobuf 使用 Varint 编码
        const [tag, newOffset] = this.readVarint(view, offset)
        offset = newOffset
        
        const fieldNumber = tag >>> 3
        const wireType = tag & 0x07
        
        let value
        switch (wireType) {
          case 0: // Varint
            [value, offset] = this.readVarint(view, offset)
            break
          case 1: // 64-bit
            value = view.getBigUint64(offset, true)
            offset += 8
            break
          case 2: // Length-delimited
            const [length, newOffset2] = this.readVarint(view, offset)
            offset = newOffset2
            value = new Uint8Array(buffer, offset, length)
            offset += length
            break
          case 5: // 32-bit
            value = view.getUint32(offset, true)
            offset += 4
            break
          default:
            throw new Error(`Unknown wire type: ${wireType}`)
        }
        
        if (!fields.has(fieldNumber)) {
          fields.set(fieldNumber, [])
        }
        fields.get(fieldNumber)!.push({
          wireType,
          value
        })
      } catch (e) {
        break
      }
    }
    
    return fields
  }
  
  /**
   * 读取 Varint 编码的整数
   */
  private static readVarint(view: DataView, offset: number): [number, number] {
    let result = 0
    let shift = 0
    
    while (offset < view.byteLength) {
      const byte = view.getUint8(offset++)
      result |= (byte & 0x7F) << shift
      
      if ((byte & 0x80) === 0) {
        break
      }
      
      shift += 7
    }
    
    return [result, offset]
  }
}
```

## 📦 使用 protobufjs 解析

### 安装依赖

```bash
npm install protobufjs
npm install -D @types/protobufjs
```

### 定义 .proto 文件

```protobuf
// protos/user.proto

syntax = "proto3";

package user;

message UserInfo {
  int64 user_id = 1;
  string username = 2;
  string email = 3;
  int32 age = 4;
  repeated string tags = 5;
  
  message Address {
    string street = 1;
    string city = 2;
    string country = 3;
  }
  
  Address address = 6;
}

message UserListResponse {
  repeated UserInfo users = 1;
  int32 total = 2;
  int32 page = 3;
}
```

### 解析器实现

```typescript
// background/protobuf-parser.ts

import protobuf from 'protobufjs'

export class ProtobufParser {
  private root: protobuf.Root | null = null
  
  /**
   * 加载 .proto 文件
   */
  async loadProto(protoPath: string) {
    this.root = await protobuf.load(protoPath)
    console.log('✅ Proto 文件已加载')
  }
  
  /**
   * 从 JSON 定义加载
   */
  loadFromJSON(jsonDescriptor: any) {
    this.root = protobuf.Root.fromJSON(jsonDescriptor)
  }
  
  /**
   * 解码二进制数据
   */
  decode(messageName: string, buffer: Uint8Array) {
    if (!this.root) {
      throw new Error('Proto 文件未加载')
    }
    
    const MessageType = this.root.lookupType(messageName)
    const message = MessageType.decode(buffer)
    return MessageType.toObject(message, {
      longs: String,
      enums: String,
      bytes: String,
      defaults: true
    })
  }
  
  /**
   * 编码对象为二进制
   */
  encode(messageName: string, data: any) {
    if (!this.root) {
      throw new Error('Proto 文件未加载')
    }
    
    const MessageType = this.root.lookupType(messageName)
    const errMsg = MessageType.verify(data)
    if (errMsg) {
      throw new Error(errMsg)
    }
    
    const message = MessageType.create(data)
    return MessageType.encode(message).finish()
  }
}

// 全局实例
export const protobufParser = new ProtobufParser()
```

## 🎣 自动拦截并解析 Protobuf

```typescript
// background/protobuf-interceptor.ts

import { ProtobufDetector } from './protobuf-detector'
import { protobufParser } from './protobuf-parser'

interface InterceptedProtobuf {
  id: string
  url: string
  method: string
  requestData?: any
  responseData?: any
  timestamp: number
}

class ProtobufInterceptor {
  private intercepted: InterceptedProtobuf[] = []
  
  constructor() {
    this.setupInterceptor()
  }
  
  async setupInterceptor() {
    // 监听所有网络请求
    chrome.webRequest.onBeforeRequest.addListener(
      async (details) => {
        if (details.requestBody) {
          await this.handleRequest(details)
        }
      },
      { urls: ['<all_urls>'] },
      ['requestBody']
    )
    
    chrome.webRequest.onCompleted.addListener(
      async (details) => {
        await this.handleResponse(details)
      },
      { urls: ['<all_urls>'] },
      ['responseHeaders']
    )
  }
  
  async handleRequest(details: chrome.webRequest.WebRequestBodyDetails) {
    try {
      if (!details.requestBody?.raw) return
      
      const buffer = details.requestBody.raw[0].bytes
      if (!buffer) return
      
      // 尝试解析为 Protobuf
      const decoded = protobufParser.decode('YourMessageType', new Uint8Array(buffer))
      
      this.intercepted.push({
        id: details.requestId,
        url: details.url,
        method: details.method,
        requestData: decoded,
        timestamp: details.timeStamp
      })
      
      console.log('📤 拦截到 Protobuf 请求:', decoded)
    } catch (e) {
      // 不是 Protobuf 或解析失败
    }
  }
  
  async handleResponse(details: chrome.webRequest.WebResponseHeadersDetails) {
    const contentType = details.responseHeaders?.find(
      h => h.name.toLowerCase() === 'content-type'
    )?.value || ''
    
    if (!ProtobufDetector.isProtobuf({ headers: { get: () => contentType } } as any)) {
      return
    }
    
    // 获取响应体需要通过 debugger API
    // 这里简化处理
    console.log('📥 检测到 Protobuf 响应:', details.url)
  }
  
  getIntercepted() {
    return this.intercepted
  }
}

export const protobufInterceptor = new ProtobufInterceptor()
```

## 🛠️ 实战案例：B站视频信息解析

B站的很多 API 使用 Protobuf 格式返回数据。

```typescript
// background/bilibili-parser.ts

// B站视频信息 Proto 定义（简化版）
const biliVideoProto = {
  nested: {
    bilibili: {
      nested: {
        VideoInfo: {
          fields: {
            aid: { type: 'int64', id: 1 },
            bvid: { type: 'string', id: 2 },
            title: { type: 'string', id: 3 },
            desc: { type: 'string', id: 4 },
            pic: { type: 'string', id: 5 },
            duration: { type: 'int32', id: 6 },
            owner: { type: 'Owner', id: 7 },
            stat: { type: 'Stat', id: 8 }
          }
        },
        Owner: {
          fields: {
            mid: { type: 'int64', id: 1 },
            name: { type: 'string', id: 2 },
            face: { type: 'string', id: 3 }
          }
        },
        Stat: {
          fields: {
            view: { type: 'int32', id: 1 },
            danmaku: { type: 'int32', id: 2 },
            reply: { type: 'int32', id: 3 },
            favorite: { type: 'int32', id: 4 },
            coin: { type: 'int32', id: 5 },
            share: { type: 'int32', id: 6 },
            like: { type: 'int32', id: 7 }
          }
        }
      }
    }
  }
}

class BilibiliParser {
  private parser: ProtobufParser
  
  constructor() {
    this.parser = new ProtobufParser()
    this.parser.loadFromJSON(biliVideoProto)
  }
  
  /**
   * 解析视频信息
   */
  parseVideoInfo(buffer: Uint8Array) {
    return this.parser.decode('bilibili.VideoInfo', buffer)
  }
  
  /**
   * 拦截并解析 B站 API
   */
  async interceptBiliAPI() {
    chrome.webRequest.onCompleted.addListener(
      async (details) => {
        // 拦截视频信息 API
        if (details.url.includes('api.bilibili.com/x/web-interface/view')) {
          console.log('🎬 拦截到 B站视频 API:', details.url)
          // 解析响应...
        }
      },
      { urls: ['*://api.bilibili.com/*'] }
    )
  }
}

export const bilibiliParser = new BilibiliParser()
```

## 📊 Protobuf 可视化面板

```vue
<!-- popup/components/ProtobufViewer.vue -->
<template>
  <div class="p-4">
    <h2 class="text-xl font-bold mb-4">🔍 Protobuf 解析器</h2>
    
    <div class="mb-4">
      <label class="block text-sm font-medium mb-2">
        上传 .proto 文件
      </label>
      <input 
        type="file" 
        @change="handleFileUpload"
        accept=".proto"
        class="block w-full text-sm"
      />
    </div>
    
    <div class="mb-4">
      <label class="block text-sm font-medium mb-2">
        Message 类型
      </label>
      <select v-model="selectedMessage" class="w-full p-2 border rounded">
        <option v-for="msg in messages" :key="msg" :value="msg">
          {{ msg }}
        </option>
      </select>
    </div>
    
    <div class="mb-4">
      <label class="block text-sm font-medium mb-2">
        二进制数据 (Base64)
      </label>
      <textarea 
        v-model="binaryData"
        class="w-full p-2 border rounded font-mono text-sm"
        rows="4"
        placeholder="粘贴 Base64 编码的二进制数据"
      ></textarea>
    </div>
    
    <button 
      @click="decode"
      class="w-full py-2 bg-blue-500 text-white rounded hover:bg-blue-600"
    >
      解析
    </button>
    
    <div v-if="decodedData" class="mt-4">
      <h3 class="font-semibold mb-2">解析结果：</h3>
      <pre class="bg-gray-100 p-4 rounded overflow-auto text-xs">{{
        JSON.stringify(decodedData, null, 2)
      }}</pre>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const selectedMessage = ref('')
const messages = ref<string[]>([])
const binaryData = ref('')
const decodedData = ref(null)

const handleFileUpload = async (e: Event) => {
  const file = (e.target as HTMLInputElement).files?.[0]
  if (!file) return
  
  const text = await file.text()
  
  // 发送到 background 加载 proto
  await chrome.runtime.sendMessage({
    action: 'loadProto',
    protoContent: text
  })
  
  // 获取 message 列表
  const response = await chrome.runtime.sendMessage({
    action: 'getMessages'
  })
  
  messages.value = response.messages
}

const decode = async () => {
  try {
    const buffer = Uint8Array.from(atob(binaryData.value), c => c.charCodeAt(0))
    
    const response = await chrome.runtime.sendMessage({
      action: 'decodeProtobuf',
      messageName: selectedMessage.value,
      buffer: Array.from(buffer)
    })
    
    decodedData.value = response.data
  } catch (error) {
    console.error('解析失败:', error)
    alert('解析失败: ' + error.message)
  }
}
</script>
```

---

[上一章：06. Hook技术详解](./06-Hook技术详解.md)

[返回本阶段目录](./README.md) | [返回课程导航](../00-课程导航.md)
