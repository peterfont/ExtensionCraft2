# 第二阶段：神之眼 - 网络拦截与数据嗅探

> **目标：** 成为网络数据的透视者，拦截、解析、重放一切网络流量。

## 📚 本阶段章节

```mermaid
graph LR
    A[05. 网络请求<br/>偷天换日] --> B[06. Hook技术<br/>详解]
    B --> C[07. Protobuf<br/>逆向实战]
    
    style A fill:#e3f2fd
    style B fill:#f3e5f5
    style C fill:#e8f5e9
```

## 🎯 学习目标

完成本阶段后，你将掌握：

- ✅ **declarativeNetRequest API**：拦截和修改网络请求
- ✅ **完美解决 CORS**：绕过浏览器跨域限制
- ✅ **Hook 技术**：拦截 XHR、Fetch、WebSocket
- ✅ **Protobuf 逆向**：解析二进制协议数据

## 📖 章节列表

### [05. 网络请求的"偷天换日"](./05-网络请求偷天换日.md)

**核心内容**：
- declarativeNetRequest API 完全指南
- 动态规则管理与实时更新
- CORS 跨域问题的终极解决方案
- 实战案例：淘宝商品价格监控

**预计时长**：3-4小时

---

### [06. 数据嗅探与 Hook 技术](./06-Hook技术详解.md)

**核心内容**：
- XHR、Fetch、WebSocket Hook 实现
- 数据流拦截与记录
- 构建网络监控面板
- 与 DevTools 集成

**预计时长**：4-5小时

---

### [07. 逆向工程：Protobuf 解析实战](./07-Protobuf逆向实战.md)

**核心内容**：
- Protobuf 数据格式识别
- 使用 protobufjs 解析二进制数据
- 实战案例：B站 API 数据解析
- 构建 Protobuf 可视化工具

**预计时长**：3-4小时

---

## 💡 实战项目

完成本阶段后，你可以构建：

1. **API 数据采集器**：自动抓取任意网站 API 数据
2. **网络调试助手**：类似 Fiddler 的浏览器内置工具
3. **价格监控插件**：跟踪电商商品价格变化
4. **数据分析面板**：可视化展示网络流量

## 🔗 相关资源

- [Chrome declarativeNetRequest 文档](https://developer.chrome.com/docs/extensions/reference/declarativeNetRequest/)
- [Protobuf 官方文档](https://protobuf.dev/)
- [Network Interception 最佳实践](https://developer.chrome.com/docs/extensions/mv3/network/)

---

[上一阶段：01-筑基篇](../01-筑基篇/README.md) | [下一阶段：03-提线木偶篇 →](../03-提线木偶篇/README.md)

[返回课程导航](../00-课程导航.md)
