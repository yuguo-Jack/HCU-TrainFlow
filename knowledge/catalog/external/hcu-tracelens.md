---
id: tooling/hcu-tracelens
title: HCU TraceLens 集成与使用边界
kind: external-reference
engine: tooling
stages:
- adapt
- optimize
- fault-tolerance
owner: external
hcu_project: null
search_skill: hcu-knowledge-search
runtime_validated: false
sources: []
---

# HCU TraceLens 集成与使用边界

[官方 AMD TraceLens Wiki](../../projects/tracelens/README.md)维护上游分析机制。HCU 定制工具的使用契约、命令、适用范围与已验证边界由 [TrainFlow 分析接口](../../../docs/tracelens-analysis.md)和[依赖安装](../../../docs/integrations.md)维护，固定实现见 `thirdparty/manifest.json` 指向的 fork。

HCU 硬件、profiler 和底层库问题交给 `$hcu-knowledge-search`。目前不假定大库已有该定制 fork 的完整仓库 Wiki；必要时直接阅读实际锁定的工具源码和 fork 文档，不在这里再采集一套 HCU 源码/PR 知识库。

按需使用受管 split/merge/compare、Graph/Roofline/Agent、hipprof/counters 和原生源码定位、索引、回放；具体请求与状态见上述分析接口。合并不自动校时，自动模型与报告不替代数值或端到端验收。

单 rank 用 `tracelens-report` 查 `trace_checks.json`、栈和 shape 缺口。诊断 GPU 空泡时启用 `--idle-analysis`，结合 `--detailed-checks` 和可选 Perfetto 标注核对主机提交与同步。批量 YAML、JAX HLO 差异、Model Explorer、模型 Roofline 投影有独立原生入口，需核对输入格式、可选依赖与 HCU 标定。当前锁离线复验与历史真机资格分别见[实测覆盖与边界](../../../docs/tracelens-analysis.md#实测覆盖与边界)。

## 后续维护

更新时读取[外部知识与用法关联](../external-knowledge.json)，核对大库结论和实际依赖；接口、输出、单位或副作用变化时复核其 `targets` 对应文档、Skill 和解析器。普通查询仅留任务缓存，TrainFlow 更新不自动更新 HCU-Knowledge，也不将 HCU 仓加入本地官方来源。
