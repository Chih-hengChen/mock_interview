---
type: source
title: 计算机网络面试题
date: 2026-05-02
tags: [interview, HTTP, TCP, UDP, HTTPS, DNS, WebSocket]
source_count: 1
---

# 计算机网络面试题

## 来源

[[raw/archive/interview/计算机网络]]

## 核心内容

计算机网络面试高频题，覆盖 HTTP 各版本对比、HTTPS 安全机制、TCP/UDP 协议、三次握手四次挥手、缓存策略等。

## 关键要点

### HTTP 版本演进
- **HTTP/0.9**：纯文本、仅 GET、无请求头
- **HTTP/1.0**：非持久连接、无断点续传
- **HTTP/1.1**：持久连接、管道化、range 头域、host 字段、更多缓存策略
- **HTTP/2**：二进制协议、多路复用、数据流、头信息压缩、服务器推送。仍受 TCP 队头阻塞
- **HTTP/3**：基于 QUIC（UDP），按流独立传输，彻底解决两种队头阻塞

### 队头阻塞
- **HTTP 层**：HTTP/1.1 串行响应，一个慢请求阻塞全部。HTTP/2 多路复用解决
- **TCP 层**：TCP 按序交付，一个丢包阻塞整个连接。HTTP/3（QUIC）解决

### HTTPS 安全机制
- **混合加密**：非对称加密交换会话密钥 → 对称加密传输数据
- **数字证书**：CA 颁发，防止公钥伪造
- **数字签名**：哈希值 + CA 私钥加密，保证内容未被篡改
- **TLS 握手**：四次握手协商密钥

### TCP 协议
- **三次握手**：SYN → SYN+ACK → ACK。确认双方收发能力，防止失效请求
- **四次挥手**：FIN → ACK → FIN → ACK。全双工需双向释放，TIME_WAIT 等 2MSL
- **拥塞控制**：慢启动 → 拥塞避免 → 快速重传 → 快速恢复
- **流量控制**：滑动窗口机制

### TCP vs UDP
- TCP：面向连接、可靠、有序、一对一、拥塞控制
- UDP：无连接、不可靠、支持多播/广播、头部开销小（8 字节 vs 20+）

### 其他高频题
- **GET vs POST**：GET 安全幂等可缓存，POST 不安全不幂等
- **跨域**：简单请求直接发送，复杂请求先 OPTIONS preflight
- **缓存**：强缓存（Expires/Cache-Control）、协商缓存（Etag/Last-Modified）
- **状态码**：2xx 成功、3xx 重定向（301 永久/302 临时/304 缓存）、4xx 客户端错误、5xx 服务端错误
- **WebSocket**：全双工、持久连接、实时通信
- **Cookie 属性**：HttpOnly/Secure/SameSite/Domain/Path/Expires

## 关联

- [[wiki/sources/frontend-eight-topics-guide]] — 八股文合集
- [[wiki/topics/interview-prep]] — 面试准备
