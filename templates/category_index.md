# 简介

## 什么是{中文全称}（{简称}）

{引用华为云 Supports 文档语义，用两到三段介绍该服务：职责与价值 → 主要能力/模式 → 可选运维要点。禁止压成一句。对齐 docs/zh-cn/best-practices/anti-ddos/index.md。}

Anti-DDoS（Anti-Distributed Denial of Service）是华为云提供的分布式拒绝服务攻击防护服务，能够有效防护针对公网IP的DDoS攻击，保障业务的稳定运行。Anti-DDoS基础防护为华为云用户提供免费的DDoS攻击防护能力，当检测到DDoS攻击时，系统会自动启动流量清洗，将攻击流量过滤后，仅将正常流量转发给源站服务器。

Anti-DDoS基础防护支持对SYN Flood、UDP Flood等常见攻击类型进行防护，并提供攻击告警和防护统计，帮助用户及时了解业务受攻击情况。

## 最佳实践简述

本章节提供了使用Terraform自动化部署和管理华为云Anti-DDoS的最佳实践示例，帮助您了解如何利用Infrastructure as Code（IaC）的方式高效地管理云上的Anti-DDoS防护资源。

通过本章节的最佳实践，您可以学习到主要的Anti-DDoS防护资源的部署流程，这些最佳实践将帮助您快速上手Anti-DDoS的自动化部署，并为后续的Anti-DDoS管理和运维工作奠定坚实基础。

## 最佳实践列表

本章节包含以下最佳实践：

* [部署基础防护](basic.md) - 介绍如何使用Terraform自动化部署基础防护，包括弹性公网IP和防护配置。

（列表标题必须与正文 H1 一致，且以「部署」开头。一句话说明只写产品语义，不要写 `huaweicloud_` 或 `data.`。嵌套实践链接保留中间目录，如 `kafka/instance_configuration.md`。列表顺序跟随英文 index 的实践路径顺序；不要按中文标题或文件名自行重排。`index.md` 简介始终不放在此列表中。有子产品时使用 `###` 分组，分组标题使用子产品名，例如 `### Kafka最佳实践`；已有分组必须保留，并把新条目插入匹配分组。）

## 参考资料

- [华为云Anti-DDoS产品文档](https://support.huaweicloud.com/antiddos/index.html)
- [Terraform官方文档](https://www.terraform.io/docs/index.html)

（参考资料第二条固定为 Terraform 官方文档，不要写成 Provider 文档。）
