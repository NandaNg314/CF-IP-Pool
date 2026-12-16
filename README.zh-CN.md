# Cloudflare EdgeTunnel 自维护 IP 池

[English](./README.md) | 简体中文

面向 EdgeTunnel 的低流量 Cloudflare 边缘优选 IP 探针。每 6 小时从广东（广州）
观测点对 Cloudflare 官方 `AS13335` IPv4 网段做两段式 TCP/TLS 探测，按真实
Cloudflare 机房（`CF-Ray` 后缀 colo）分组，并发布到：

- EdgeTunnel KV `ADD.txt`（订阅直接读取）
- 本仓库 [`ips.txt`](./ips.txt)（格式同为 `IP:443#备注`）

## 工作流程

1. 从 `https://api.cloudflare.com/client/v4/ips` 获取官方 IPv4 CIDR
2. 按 `/20` 小块随机抽样（保证前缀多样性）+ 复查上一轮胜出节点
3. 第一阶段：仅 TCP connect（无业务负载，约 0.2 KB/IP）
4. 第二阶段：对入围节点发一次极小 TLS `GET /admin`，校验 302 → `/login`
   并从 `CF-Ray` 提取 colo
5. 按国家/地区保留 Top N 节点并发布

单轮流量通常 < 1 MB（6 小时一次，约 < 5 MB/天）。

## 维护

由 [NandaNg314](https://github.com/NandaNg314) 维护。
