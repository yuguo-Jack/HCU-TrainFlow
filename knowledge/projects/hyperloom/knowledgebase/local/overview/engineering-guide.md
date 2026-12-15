---
id: tooling/hyperloom
title: Hyperloom：训练工作流可借鉴的迭代与证据机制
engine: hyperloom
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-and-document-reading
runtime_validated: false
reviewed_on: '2026-12-15'
sources:
- source: yuguo-jack-hyperloom
  path: README.md
  commit: 0425bde3f6e76e1588400c37d056dfd3bb75ac11
  sha256: 33b46e91746f3dff5ba197e11e8dec6f709b128d2f8843cdfe8b34a2d83e77c7
- source: yuguo-jack-hyperloom
  path: docs/components/index.md
  commit: 0425bde3f6e76e1588400c37d056dfd3bb75ac11
  sha256: b09b9f503e24391f95f28e1d7cbb076fa8b5b296d461d337bfb4b87cf99c1a47
- source: yuguo-jack-hyperloom
  path: docs/kernelforge/conceptual/architecture.md
  commit: 0425bde3f6e76e1588400c37d056dfd3bb75ac11
  sha256: 60343709a5b4902f24dd51b6d961e78a9a04616b746e51d6df3d9dc57425e839
- source: yuguo-jack-hyperloom
  path: README.md
  commit: 8d91002a0e6a4d117a34c75bf7e24ef520b4b3ce
  sha256: 8da4912cde12df4cf884261074f61a04a1bae6f85415ae2941252ad0b165fcea
- source: yuguo-jack-hyperloom
  path: docs/components/index.md
  commit: 8d91002a0e6a4d117a34c75bf7e24ef520b4b3ce
  sha256: d48adb0bca9621a33d52da69557ce1b0e289c00a7df4dc0686e602c15a19ce7c
- source: yuguo-jack-hyperloom
  path: docs/kernelforge/conceptual/architecture.md
  commit: 8d91002a0e6a4d117a34c75bf7e24ef520b4b3ce
  sha256: deb68d36ebdfcb33ebd4a11a19758f734e32c074894ee8bf5779ef5ffd8e594f
- source: yuguo-jack-hyperloom
  path: pyproject.toml
  commit: 8d91002a0e6a4d117a34c75bf7e24ef520b4b3ce
  sha256: 00b730753661fce39efcfe0fd8d0276c7151204e94737f9afe6ac050b6cf237b
- source: yuguo-jack-hyperloom
  path: docs/conceptual/optimization-loop.md
  commit: 8d91002a0e6a4d117a34c75bf7e24ef520b4b3ce
  sha256: 909e542e836df3c823d5909f8515484be99bf9b38d2d98a57515bbd4f8456078
- source: yuguo-jack-hyperloom
  path: src/kernelforge/workflows/forge_loop/policy/analysis_refresh_policy.py
  commit: 8d91002a0e6a4d117a34c75bf7e24ef520b4b3ce
  sha256: 5056484adc3778fd00717f777864aa8a7419fa5a364d8360c59ee7d0d40c00b8
- source: yuguo-jack-hyperloom
  path: src/kernelforge/workflows/forge_loop/search/search_policy.py
  commit: 8d91002a0e6a4d117a34c75bf7e24ef520b4b3ce
  sha256: 8df3747b1a3e4d2c1069b13611423cf29ffd6f6af28c3becb13a3dff8970b8a9
- source: yuguo-jack-hyperloom
  path: src/hyperloom/orchestrator/trace_analysis/_idle_gate.py
  commit: 8d91002a0e6a4d117a34c75bf7e24ef520b4b3ce
  sha256: 7053a00fc9cbc4e3267df56cc1472cde03259b38db4e3599a057a55c235a3bd9
- source: yuguo-jack-hyperloom
  path: README.md
  commit: b9e4a41786daa19d1b37e951bb31acb270f6ba8e
  sha256: 9b58a57d64d74a07d7550db1ff309f1495c66fee0f60c6fa2ef534f5ebf2a859
- source: yuguo-jack-hyperloom
  path: docs/conceptual/optimization-loop.md
  commit: 10206ee2ce5429a64a45d6e21722ea3769228e7e
  sha256: b40fae467ca670cac9b8bc5afc7fb79a704ba3aa31a6f9ab409c1e071b747c9c
- source: yuguo-jack-hyperloom
  path: src/hyperloom/trace_analysis/hl_trace/digest.py
  commit: 10206ee2ce5429a64a45d6e21722ea3769228e7e
  sha256: c89d62a0c58d9fd7a08d7ea7e73391c57131ee8078c214018acb2b038144b796
- source: yuguo-jack-hyperloom
  path: src/hyperloom/trace_analysis/hl_trace/phase_mix.py
  commit: 10206ee2ce5429a64a45d6e21722ea3769228e7e
  sha256: 0f9a499231def340da46ee2c70269991765290ff629770ce755df46b71a74f0c
- source: yuguo-jack-hyperloom
  path: pyproject.toml
  commit: 10206ee2ce5429a64a45d6e21722ea3769228e7e
  sha256: 9b88986eab9a4f3394ecad26a3f6ccc241fb77b059b7536a16fe2d1012a8b02d
---

# Hyperloom：训练工作流可借鉴的迭代与证据机制


## 官方 1.2.1 的会话与 trace digest

官方 `10206ee2` 的会话按 PRELUDE、EXPLORE、FINAL、CLOSE 推进，由调度器、分支 specialist、judge、rule gate 与 integrator 配合。KernelForge 和 trace digest 在树内维护。原 `_idle_gate.py` 已不在登记路径，本版方法应读 `src/hyperloom/trace_analysis/hl_trace/digest.py` 与 `phase_mix.py`，旧 idle gate 的符号和阈值仅解释原固定版本。

新的 digest 分别记录阶段、kernel 归属、shape/capture 覆盖、警告和原 trace 路径。graded wave 的算子占比由 decode/prefill 的占比按该波次的时间权重合成。它要求明确请求并发、ISL/OSL、阶段 token 与实际 step 时长，并假定 decode 每请求每步一个 token，不能直接套到投机解码。某一窗口无法给出份额时保留降级与覆盖信息，不能把整段 trace 的占比直接当作目标波次的收益上限。

安装声明改用 `llm`、`forge` extras，旧 `runtime`、`kb-service` 不再作为当前入口。Codex Agent 的命令 hook 依赖要求也已变化；TrainFlow 仍只采用方法，未安装或执行该运行时。

[docs/conceptual/optimization-loop.md](https://github.com/AMD-AGI/Hyperloom/blob/10206ee2ce5429a64a45d6e21722ea3769228e7e/docs/conceptual/optimization-loop.md) [src/hyperloom/trace_analysis/hl_trace/digest.py](https://github.com/AMD-AGI/Hyperloom/blob/10206ee2ce5429a64a45d6e21722ea3769228e7e/src/hyperloom/trace_analysis/hl_trace/digest.py) [src/hyperloom/trace_analysis/hl_trace/phase_mix.py](https://github.com/AMD-AGI/Hyperloom/blob/10206ee2ce5429a64a45d6e21722ea3769228e7e/src/hyperloom/trace_analysis/hl_trace/phase_mix.py) [pyproject.toml](https://github.com/AMD-AGI/Hyperloom/blob/10206ee2ce5429a64a45d6e21722ea3769228e7e/pyproject.toml)

本节依据所列固定源码与文档，未执行目标设备测试。以下既有章节保留各自注明的版本和验证范围。

当前按用户指定改用官方 AMD-AGI/Hyperloom，本轮固定 `10206ee2ce5429a64a45d6e21722ea3769228e7e`（1.2.1）。旧 yuguo-Jack fork 已由用户确认删除；`0425bde` 及原来源 ID/证据继续保留历史身份，不改称当前官方实现。TrainFlow 采用方法，不安装或运行该工程。

## 历史版本的定位与目录

Hyperloom 是 AMD-AGI 维护的 agentic 优化工程；它的 inference optimizer、KernelForge 和 framework/critic 等组件有不同职责。`docs/components/` 提供组件关系，`docs/kernelforge/` 解释 kernel campaign，`src/hyperloom/inference_optimizer/` 是推理端调度/分析/恢复入口，`src/hyperloom/agents/` 提供各角色运行实现。这里记录可迁移机制，不将其推理性能门槛当 HCU 训练验收。

## 配置、安装与调用链

从 README、pyproject、相关组件安装页确定 Python/CLI、模型服务与 profiler 依赖；各子组件不保证一次安装即具备全部外部服务。进入具体 campaign 前，查相应 `--help`、任务配置、driver、backend 与源码锁；任务 snapshot→baseline→analysis→lanes→按需 merge→validate→benchmark→acceptance→keep/revert 是当前 KernelForge 的核心链路。

用户的训练任务无需另部署整个 Hyperloom。TrainFlow 复用其方法，实际执行仍按本仓 Skill、HCU 工具和阶段证据；安装 Hyperloom 只适用于明确要运行该组件的独立评估。

## 机制一：保护测量面与双层验收

campaign 固定 kernel、driver、backend、门槛和分支；初始 baseline 要先测，不能无条件接收第一次修改。实现者修改实现，测量 driver 与正确性参考受到保护。完整 correctness 与 canonical benchmark 由 loop/driver 产生；当前额外 task compile/correctness acceptance 专用于 assembly backend，其余 backend 沿 driver 验证与测量。它们均不接受实现者自报摘要，warm start 也不跳过该任务的准入。TrainFlow 的模型回接与阶段 loss 属于自己的训练验收，不能机械复制来源的某一 backend 门槛。

训练中对应为：冻结数据/初态/计时口径和模型语义，候选只能修改授权实现；单算子通过后仍需引擎回接及阶段 loss。不能让优化 Agent 为提高分数更换 shape、减少计算或放宽容差。回滚应指向已验证代码/制品，不只保存“更快”的数字。

## 机制二：有用并行与停滞处理

当前 [KernelForge 架构](https://github.com/AMD-AGI/Hyperloom/blob/8d91002a0e6a4d117a34c75bf7e24ef520b4b3ce/docs/kernelforge/conceptual/architecture.md)由只读 Analysis 测当前 canonical kernel，输出瓶颈 brief、证据和各 lane 的 focus；不再另设 Planning 阶段。每轮按 focus 和 `--lanes` 预算启动实现 lane，只有一个 lane 时直接使用工作区，多个 lane 才使用独立副本，并通过单 GPU 队列串行测量。只有多个 lane 实际改了实现才合并：从最佳 lane 起步，逐项测出额外收益才吸收，空合并保留原最佳候选，不能把多个“局部更快”直接拼成总体收益。Supervisor 在停滞时读完整轨迹后改方向。训练工作流借鉴证据分工、候选隔离和主控组合复验，按任务需要拆分 Agent。

独立算子可以并行，耦合 ABI、shared buffer、通信协议或同卡测量须协调。每轮重新看实际端到端贡献与剩余空间；已经达到合理上限时说明原因，而不是无预算无限重试。故障、中断恢复要求沿同一 baseline/context 接续。

## 当前证据刷新和搜索策略

`analysis_refresh_policy.py` 已迁到 `src/kernelforge/workflows/forge_loop/policy/`，按 canonical commit、evidence commit、测量基点及尝试状态作确定性决定。相同 iteration 不重复尝试，失败可重试，exhausted 不被当成新证据；partial 可在后续 iteration 升级。累计收益与 supervisor 触发属于来源自身策略，返回的 `evidence_stale` 仍须保留；未要求刷新不等于新实现已经有同版本分析。

[当前 search_policy.py](https://github.com/AMD-AGI/Hyperloom/blob/8d91002a0e6a4d117a34c75bf7e24ef520b4b3ce/src/kernelforge/workflows/forge_loop/search/search_policy.py)位于同一 `forge_loop` 的 `search/`，区分 EXPLOIT 与 DIVERSIFY，已移除 mode residence 状态。重复空 diff 优先，其次按无改进轮数和有实测的边际收益判断；默认 1 轮后可 diversify、2 轮后可 supervisor 是这个来源的搜索参数。空 diff、缺测量与已经达到上限继续分开记录。TrainFlow 按实际结构/配方/证据变化刷新及预算停止，不采用来源的统一收益门槛、轮数或固定 Agent 数。

`_idle_gate.py` 将 high-idle、low-compute 和 graph-under-recorded 分开。collective spin-wait 可被计为 GPU busy，却没有对应有效计算；先查实际 group、跨 rank 到达和时间误差，不能直接定性链路瓶颈。Graph 漏采时来源会跳过 idle gate 并基于录到的事件排候选，这仍只是样本，TrainFlow 保留缺口、原件与必要补采，不据此宣布完整训练覆盖。

## 测试、诊断与知识维护

本轮 [宏观闭环](https://github.com/AMD-AGI/Hyperloom/blob/8d91002a0e6a4d117a34c75bf7e24ef520b4b3ce/docs/conceptual/optimization-loop.md)在 Kernel Agent 后增加 `CYCLE_END`，先结算前一轮 stack attempt、pending kernel KEEP，并验证仍待复核的正收益组合，再记录本轮结论；恢复时明确补做一次未完成的入口结算。TrainFlow 对应沿既有候选、主控独立复验和交接证据保证完成状态，不能把候选局部通过或中断前 KEEP 直接当成已验收的完整训练组合。来源的自动安装、服务编排和策略实现不成为本仓执行要求。

查组件自己的 tests 和 CLI 合约；启动失败区分外部服务/凭据、设备工具、backend 编译与任务 driver，不能将 Agent 文本输出当有效 benchmark。知识回写只提炼复用条件与已验证结果，单次失败流水留任务档案。官方代码与组件服务未全部在 HCU 验证；源码/性能方法更新按关联 docs 与 Skill 复核。

TrainFlow 的具体采用位置见 [性能方法来源](../../../../../../docs/practices/performance-methods.md)和[证据驱动迭代](../../../../../../skills/hcu-train-analyze-and-optimize/references/evidence-driven-loop.md)。

## 来源、PR 与更新

2026-11-27 的 8 条登记文件中 5 条变化，集中于 README/架构/宏观闭环、打包元数据及搜索策略；analysis refresh、idle gate 与组件索引内容未变。上文当前机制均按官方 `8d91002a` 阅读；下列 `0425bde` 链接只保留历史方法证据，不指称已删除 fork 仍可访问。

- [README.md](https://github.com/AMD-AGI/Hyperloom/blob/0425bde3f6e76e1588400c37d056dfd3bb75ac11/README.md)
- [docs/components/index.md](https://github.com/AMD-AGI/Hyperloom/blob/0425bde3f6e76e1588400c37d056dfd3bb75ac11/docs/components/index.md)
- [docs/kernelforge/conceptual/architecture.md](https://github.com/AMD-AGI/Hyperloom/blob/0425bde3f6e76e1588400c37d056dfd3bb75ac11/docs/kernelforge/conceptual/architecture.md)

维护按登记路径和实际问题检查官方文档及组件入口；普通 PR 通过 `wiki-search-pr` 发现，再按需读原页、固定实现和必要讨论，不默认遍历全仓正文或全部历史评论。正文保留选定源码/官方文档的版本，未在新现场运行。只有影响实际采用方法的 commit、接口、返回 schema 或依赖变化，才联动修订本页和相关工作流。

2026-11-04 再核对固定树及上述 README、组件索引、KernelForge 架构文档：提交仍为 `0425bde3f6e76e1588400c37d056dfd3bb75ac11`，选定文件内容未变。保护测量 driver、独立验收及停滞时重看轨迹的边界仍适用；这只确认所读方法，没有新增 HCU 执行资格。

## 旧固定主控与收益裁决

本轮固定的公开 README 由 Coordinator 组织 baseline、roofline、候选回接和独立 benchmark，实际校验结果驱动保留与回退。内核 Agent 的预估作为假设记录。TrainFlow 沿用证据和执行权分开、在受控模型窗口复验组合的方法，运行门槛仍按本工程已安装的流程执行。

[README.md](https://github.com/AMD-AGI/Hyperloom/blob/b9e4a41786daa19d1b37e951bb31acb270f6ba8e/README.md)
