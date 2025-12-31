# 11. Native Messaging：突破沙盒限制

## 🎯 为什么需要 Native Messaging？

浏览器插件运行在沙盒环境中，有诸多限制：

```mermaid
graph TB
    subgraph 插件沙盒
        A[浏览器插件] -->|❌| B[无法访问本地文件]
        A -->|❌| C[无法执行系统命令]
        A -->|❌| D[无法调用系统API]
    end
    
    subgraph Native Messaging
        E[浏览器插件] -->|✅| F[Native Host]
        F --> G[访问本地文件]
        F --> H[执行系统命令]
        F --> I[调用系统API]
    end
    
    style A fill:#ffc9c9
    style E fill:#51cf66
```

## 🔗 Native Messaging 架构

```mermaid
sequenceDiagram
    participant Ext as 浏览器插件
    participant Chrome as Chrome
    participant Host as Native Host<br/>(本地程序)
    participant OS as 操作系统
    
    Ext->>Chrome: chrome.runtime.connectNative()
    Chrome->>Host: 启动进程
    Host-->>Chrome: stdin/stdout 通信
    Chrome-->>Ext: 建立连接
    
    Ext->>Chrome: 发送消息 (JSON)
    Chrome->>Host: 通过 stdin
    Host->>OS: 执行系统操作
    OS-->>Host: 返回结果
    Host-->>Chrome: 通过 stdout
    Chrome-->>Ext: 接收消息
```

## 📋 Manifest 配置

```json
// manifest.json
{
  "name": "Native Messaging Demo",
  "manifest_version": 3,
  "permissions": [
    "nativeMessaging"
  ],
  "background": {
    "service_worker": "background.js"
  }
}
```

## 🖥️ Native Host 开发（Python 示例）

### Host Manifest 配置

```json
// com.example.native_host.json
// macOS: ~/Library/Application Support/Google/Chrome/NativeMessagingHosts/
// Windows: HKEY_CURRENT_USER\Software\Google\Chrome\NativeMessagingHosts\
// Linux: ~/.config/google-chrome/NativeMessagingHosts/

{
  "name": "com.example.native_host",
  "description": "Native Host Example",
  "path": "/path/to/native_host.py",
  "type": "stdio",
  "allowed_origins": [
    "chrome-extension://your-extension-id/"
  ]
}
```

### Python Native Host 实现

```python
#!/usr/bin/env python3
# native_host.py

import sys
import json
import struct
import os
import subprocess

def send_message(message):
    """发送消息到插件"""
    encoded_message = json.dumps(message).encode('utf-8')
    # 消息格式：4字节长度 + JSON内容
    sys.stdout.buffer.write(struct.pack('I', len(encoded_message)))
    sys.stdout.buffer.write(encoded_message)
    sys.stdout.buffer.flush()

def receive_message():
    """接收来自插件的消息"""
    # 读取消息长度（4字节）
    raw_length = sys.stdin.buffer.read(4)
    if len(raw_length) == 0:
        return None
    
    message_length = struct.unpack('I', raw_length)[0]
    
    # 读取消息内容
    message = sys.stdin.buffer.read(message_length).decode('utf-8')
    return json.loads(message)

def handle_message(message):
    """处理消息"""
    action = message.get('action')
    
    if action == 'readFile':
        # 读取文件
        filepath = message.get('path')
        try:
            with open(filepath, 'r', encoding='utf-8') as f:
                content = f.read()
            return {'success': True, 'data': content}
        except Exception as e:
            return {'success': False, 'error': str(e)}
    
    elif action == 'writeFile':
        # 写入文件
        filepath = message.get('path')
        content = message.get('content')
        try:
            with open(filepath, 'w', encoding='utf-8') as f:
                f.write(content)
            return {'success': True}
        except Exception as e:
            return {'success': False, 'error': str(e)}
    
    elif action == 'executeCommand':
        # 执行系统命令
        command = message.get('command')
        try:
            result = subprocess.run(
                command,
                shell=True,
                capture_output=True,
                text=True,
                timeout=30
            )
            return {
                'success': True,
                'stdout': result.stdout,
                'stderr': result.stderr,
                'returncode': result.returncode
            }
        except Exception as e:
            return {'success': False, 'error': str(e)}
    
    elif action == 'getEnv':
        # 获取环境变量
        key = message.get('key')
        value = os.environ.get(key)
        return {'success': True, 'value': value}
    
    else:
        return {'success': False, 'error': 'Unknown action'}

def main():
    """主循环"""
    # 发送初始化消息
    send_message({'type': 'initialized', 'version': '1.0.0'})
    
    while True:
        try:
            message = receive_message()
            if message is None:
                break
            
            response = handle_message(message)
            send_message(response)
            
        except Exception as e:
            send_message({
                'success': False,
                'error': f'Internal error: {str(e)}'
            })

if __name__ == '__main__':
    main()
```

## 🔌 插件端通信

```typescript
// background/native-host.ts

export class NativeHostConnector {
  private port: chrome.runtime.Port | null = null
  private readonly hostName = 'com.example.native_host'
  
  /**
   * 连接到 Native Host
   */
  connect() {
    this.port = chrome.runtime.connectNative(this.hostName)
    
    this.port.onMessage.addListener((message) => {
      console.log('收到 Native Host 消息:', message)
      this.handleMessage(message)
    })
    
    this.port.onDisconnect.addListener(() => {
      console.log('Native Host 已断开')
      if (chrome.runtime.lastError) {
        console.error('错误:', chrome.runtime.lastError.message)
      }
      this.port = null
    })
    
    console.log('✅ 已连接到 Native Host')
  }
  
  /**
   * 发送消息
   */
  async sendMessage(message: any): Promise<any> {
    return new Promise((resolve, reject) => {
      if (!this.port) {
        this.connect()
      }
      
      const messageId = Date.now()
      const listener = (response: any) => {
        if (response.id === messageId) {
          this.port?.onMessage.removeListener(listener)
          resolve(response)
        }
      }
      
      this.port?.onMessage.addListener(listener)
      this.port?.postMessage({ ...message, id: messageId })
      
      // 超时处理
      setTimeout(() => {
        this.port?.onMessage.removeListener(listener)
        reject(new Error('Native Host 响应超时'))
      }, 10000)
    })
  }
  
  /**
   * 读取本地文件
   */
  async readFile(path: string): Promise<string> {
    const response = await this.sendMessage({
      action: 'readFile',
      path
    })
    
    if (!response.success) {
      throw new Error(response.error)
    }
    
    return response.data
  }
  
  /**
   * 写入本地文件
   */
  async writeFile(path: string, content: string): Promise<void> {
    const response = await this.sendMessage({
      action: 'writeFile',
      path,
      content
    })
    
    if (!response.success) {
      throw new Error(response.error)
    }
  }
  
  /**
   * 执行系统命令
   */
  async executeCommand(command: string) {
    const response = await this.sendMessage({
      action: 'executeCommand',
      command
    })
    
    if (!response.success) {
      throw new Error(response.error)
    }
    
    return {
      stdout: response.stdout,
      stderr: response.stderr,
      returncode: response.returncode
    }
  }
  
  /**
   * 获取环境变量
   */
  async getEnv(key: string): Promise<string | null> {
    const response = await this.sendMessage({
      action: 'getEnv',
      key
    })
    
    return response.value
  }
  
  /**
   * 断开连接
   */
  disconnect() {
    this.port?.disconnect()
    this.port = null
  }
  
  private handleMessage(message: any) {
    if (message.type === 'initialized') {
      console.log(`Native Host 已初始化，版本: ${message.version}`)
    }
  }
}

export const nativeHost = new NativeHostConnector()
```

## 📦 安装脚本

```bash
#!/bin/bash
# install_native_host.sh

EXTENSION_ID="your-extension-id"
HOST_NAME="com.example.native_host"

# 根据操作系统设置路径
if [[ "$OSTYPE" == "darwin"* ]]; then
    # macOS
    MANIFEST_DIR="$HOME/Library/Application Support/Google/Chrome/NativeMessagingHosts"
elif [[ "$OSTYPE" == "linux-gnu"* ]]; then
    # Linux
    MANIFEST_DIR="$HOME/.config/google-chrome/NativeMessagingHosts"
elif [[ "$OSTYPE" == "msys" ]] || [[ "$OSTYPE" == "win32" ]]; then
    # Windows (需要设置注册表)
    echo "Windows 需要手动配置注册表"
    exit 1
else
    echo "不支持的操作系统"
    exit 1
fi

# 创建目录
mkdir -p "$MANIFEST_DIR"

# 获取当前脚本目录
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
HOST_PATH="$SCRIPT_DIR/native_host.py"

# 生成 manifest
cat > "$MANIFEST_DIR/$HOST_NAME.json" <<EOF
{
  "name": "$HOST_NAME",
  "description": "Native Host Example",
  "path": "$HOST_PATH",
  "type": "stdio",
  "allowed_origins": [
    "chrome-extension://$EXTENSION_ID/"
  ]
}
EOF

# 设置执行权限
chmod +x "$HOST_PATH"

echo "✅ Native Host 安装完成"
echo "Manifest 路径: $MANIFEST_DIR/$HOST_NAME.json"
echo "Host 路径: $HOST_PATH"
```

## 🎯 实战案例：截图并保存到本地

```typescript
// 截图功能
async function captureAndSave() {
  // 1. 插件截图
  const dataUrl = await chrome.tabs.captureVisibleTab()
  
  // 2. 转换为 base64
  const base64Data = dataUrl.split(',')[1]
  
  // 3. 通过 Native Host 保存到本地
  const savePath = `/Users/username/Desktop/screenshot-${Date.now()}.png`
  
  await nativeHost.writeFile(savePath, base64Data)
  
  console.log(`✅ 截图已保存: ${savePath}`)
}
```

---

[下一章：12. 打包与分发 →](./12-打包与分发.md)

[返回本阶段目录](./README.md) | [返回课程导航](../00-课程导航.md)
