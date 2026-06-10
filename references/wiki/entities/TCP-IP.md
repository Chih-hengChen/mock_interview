---
type: entity
category: technology
title: TCP/IP
tags: [TCP, IP, network, protocol, HTTP]
---

# TCP/IP

互联网通信的基础协议族，TCP 保证可靠传输，IP 负责寻址路由。

## TCP 可靠性机制

- **三次握手**：SYN → SYN+ACK → ACK，建立连接
- **四次挥手**：FIN → ACK → FIN → ACK，关闭连接
- **滑动窗口**：流量控制，接收方通告窗口大小
- **重传机制**：超时重传 + 快速重传（3 个重复 ACK）

## TCP vs UDP

| 特性 | TCP | UDP |
|------|-----|-----|
| 连接 | 面向连接 | 无连接 |
| 可靠性 | 可靠传输 | 尽力交付 |
| 速度 | 较慢 | 较快 |
| 应用 | HTTP/HTTPS/WebSocket | DNS/QUIC/视频流 |

## HTTP/3 与 QUIC

HTTP/3 基于 QUIC（UDP）替代 TCP，解决队头阻塞：每个流独立，单流丢包不影响其他流。

## 关联

- [[wiki/sources/browser-principles-complete-guide]]
- [[wiki/entities/HTTP]]
- [[wiki/sources/computer-network-interview]]
- [[wiki/topics/browser-principles]]
