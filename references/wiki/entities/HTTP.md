---
type: entity
category: technology
title: HTTP
tags: [HTTP, HTTP/2, HTTP/3, HTTPS, network, security]
---

# HTTP

超文本传输协议，Web 通信的基础。从 HTTP/1.0 演进到 HTTP/3。

## 版本演进

### HTTP/1.1
- 持久连接（Connection: keep-alive）
- 管线化（pipelining）：存在队头阻塞
- 缓存机制：强缓存（Cache-Control/Expires）+ 协商缓存（ETag/Last-Modified）

### HTTP/2
- **多路复用**：单连接并行多流，解决应用层队头阻塞
- **头部压缩**：HPACK 静态+动态表
- **服务器推送**：主动推送关联资源
- ⚠️ 2% 丢包率时传输效率反降于 HTTP/1.1（TCP 层队头阻塞未解）

### HTTP/3
- 基于 QUIC（UDP），0-RTT 连接建立
- 流独立性：单流丢包不影响其他流
- ⚠️ 0-RTT 有重放攻击风险，只适合幂等请求

## HTTPS

TLS 加密层：非对称加密交换密钥 → 对称加密传输数据 → 证书链验证身份

## 安全

- **同源策略**：协议+域名+端口
- **CORS**：跨域资源共享，预检请求（OPTIONS）
- **XSS**：存储型/反射型/DOM 型，防御：转义+CSP+HttpOnly
- **CSRF**：伪造请求，防御：Token+SameSite+Referer
- **安全沙箱**：进程级隔离渲染进程

## 关联

- [[wiki/sources/browser-principles-complete-guide]]
- [[wiki/entities/TCP-IP]]
- [[wiki/sources/computer-network-interview]]
- [[wiki/topics/browser-principles]]
