---
id: tooling/hcu-training-image-discovery
title: HCU 训练镜像构建与历史复现
kind: external-reference
engine: tooling
stages:
- adapt
owner: external
search_skill: hcu-knowledge-search
runtime_validated: false
sources: []
---

# HCU 训练镜像构建与历史复现

通过 `$hcu-knowledge-search` 查 `training-nightly-images`。选择当前训练 nightly 时读 DAS Hub 的产品与 image 构建详情。复现旧实验时按完整镜像 tag 或 digest 去历史飞书记录及该任务的固定证据，保留原来的 DTK、驱动、网络和运行条件。稳定版本查对应 release 说明。

镜像和构建的读回、制品匹配、缺权限时的处理，见 [镜像与工具准备](../../../docs/environment-discovery.md#镜像与工具准备)。使用前按构建验证范围和现场设备验收。
