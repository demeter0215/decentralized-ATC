# decentralized-ATC

1. 项目标题 TrustATM: Non-Intrusive Blockchain Gateway for Secure SWIM
2. 项目简介 本项目旨在解决空管广域信息管理（SWIM）中的跨域一致性差和中心化风险问题 。通过物理旁路接入，在不改变现有空管核心系统的前提下，实现飞行数据的实时上链与共识 。
3. 核心特性 非侵入式架构 (Non-Intrusive): 采用“物理旁路 + 单向光闸”，规避高昂的适航审定成本 。
   高并发共识 : 在 3000 TPS 压力下，处理延迟低于 0.1ms，满足雷达数据毫秒级同步需求 。
   双重安全防护 : 物理隔离保护内网，数字签名（ECDSA）确保数据不可篡改 。
   存储优化 : 采用 Merkle Tree 聚合，链上账本增量仅为原始数据的 0.1% 。
