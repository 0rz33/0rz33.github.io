---
title: "个人项目编排K8s不必选 Swarm和Nomad对比"
date: 2026-11-30 14:17:33
categories:
  - 运维
tags:
  - architecture
  - auto
  - Docker
---

# 自建 vs 云托管 K8s：选型指南

自建 K8s 在个人/小团队场景下运维成本极高且收益有限；云托管 K8s 单点成本 $73-74/月加节点费，与本地混合编排引入复杂度。对于 Mac Mini + Worker + 3090 的三节点拓扑，两者都不是最优选择。

## 自建 K8s

**优点**
- 完全控制调度策略、存储、网络
- 硬件已有则零月费
- 深度学习容器编排原理

**缺点**
- etcd 备份、证书轮换、版本升级、节点故障全部手工运维
- 16GB Mini 的 control plane（etcd + apiserver + scheduler + controller-manager）占用 2-4GB，剩余内存不足
- 无 HA（单点 etcd）导致全集群故障
- Tailscale + K8s overlay 网络叠层，调试复杂度高

## 云托管 K8s

**优点**
- Control plane 托管（GKE Autopilot 甚至 node 也不用管）
- 自动升级、自愈、监控开箱即用
- 弹性伸缩

**缺点**
- GKE / EKS 最低 $73-74/月（仅 control plane）加 node 费用
- GPU node 费用昂贵，3090 本地工作负载无法统一在云端
- 本地 Tailscale + Colima 拓扑已成熟，云端混合编排增加复杂性

## 推荐方案

三节点规模不需要 K8s。现有 Docker + launchd/systemd + Tailscale 已可满足需求。

| 方案 | 应用场景 |
|---|---|
| **现状（Docker + systemd/launchd）** | 当前规模充分，零额外成本 |
| **Docker Swarm** | 轻量编排，学习成本低 |
| **Nomad** | K8s 和 Swarm 之间的平衡，单二进制部署 |
| **K3s** | 若需要 K8s：轻量发行版，control plane 仅耗 ~512MB |

等规模扩展至 5-10 台以上或需为客户交付标准化环境时，再考虑 K8s。当前重点应在产品本身而非基础设施复杂度。