---
id: engines/vllm
title: vLLM：RL 权重同步、生成与显存交接的工程地图
engine: vllm
kind: authored
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-reading
runtime_validated: false
reviewed_on: '2026-12-15'
coverage: reviewed implementation chains and official guides; not all models, backends
  or HCU runtime qualification
sources:
- source: vllm-project-vllm
  path: docs/getting_started/installation/gpu.rocm.inc.md
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 558cbbb2f8697337030e7f41f3cc2b0b72ccfd74be624f743454305fe3eae402
- source: vllm-project-vllm
  path: docs/training/weight_updates/README.md
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: a7b75e8b6d88fa70b7b08909c5cec2ec4320bf7f5822ae09948e64fa610fcff7
- source: vllm-project-vllm
  path: docs/training/weight_updates/direct_reload.md
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: ffc05f841f1b4dd05132baa176bfe46ffd7e80f4a2a861096d36a66d1909d15a
- source: vllm-project-vllm
  path: vllm/model_executor/model_loader/reload/direct.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 79e0cc1449976c9298b8934e9e96de6ed883725fce91ab1b27920fac3270ab55
- source: vllm-project-vllm
  path: vllm/v1/worker/gpu_worker.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 24f8db8a5b24a398a3b53bbaa61049c7f6e86cb7ed0e3140796203e23ea84614
- source: vllm-project-vllm
  path: README.md
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 4dc7399323b9660117f8cc1226afb7a81cdbb912dbb4ae74b66d89052417d11c
- source: vllm-project-vllm
  path: pyproject.toml
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 9f3264aa7b7722a024593f452c41eaac7e7c322c71a51081f54fcc88c8647379
- source: vllm-project-vllm
  path: setup.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: d0ee2b591a71c0960c1c6ec12ae5cc820b9ecef7f4d15064f1b1b27f418dbe71
- source: vllm-project-vllm
  path: docs/getting_started/installation/gpu.rocm.inc.md
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: deda6575af9dfa83d5a58b0b1112a859a6fe092ba457e59a3dd5d037d698f7b3
- source: vllm-project-vllm
  path: docs/models/supported_models.md
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 2e0d665b14f0d5385c440f591803c52187b389c44dbbac00914b12b2d67f6910
- source: vllm-project-vllm
  path: docs/training/rlhf.md
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 56d2f446eb98232949176564869840ad8bcc9d182b8ce40959bd4f28f5d22bf8
- source: vllm-project-vllm
  path: docs/training/weight_transfer/README.md
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: f99e82bb5c95f9e3353d8e27d64ee8d2ab48a05f9ecd270e5334bcbb697dbdc7
- source: vllm-project-vllm
  path: docs/features/sleep_mode.md
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 7f8d19a6a7eeea565a9339bae555b6deb36c5f02087342087b4b1de85dfb0342
- source: vllm-project-vllm
  path: vllm/v1/worker/gpu_worker.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: a60f9d8c4935eb8e8949ea706a5922aae5df711c32599236319e6b145ad404da
- source: vllm-project-vllm
  path: vllm/v1/core/sched/scheduler.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 6fa70af3d7c7eeddea72a794a79e96d1de4ae0e1d982b64b0891071dfdc79dee
- source: vllm-project-vllm
  path: examples/rl/rlhf_async_new_apis.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: b422474b8ae8d7d6b5e7fb52fb5e7ba50bbd48c79be76f1b856502cfe0fe1fae
- source: vllm-project-vllm
  path: tests/v1/worker/test_gpu_worker_weight_transfer.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 6207d97b7673c913ab8210b9723c97675058b998e42a6942617742ff797573ff
- source: vllm-project-vllm
  path: setup.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 2ea6cc15d061bba8be1c7ad3f088e3ab6f60cbc6418cf6349ae98c55ae2e9cdc
- source: vllm-project-vllm
  path: docs/getting_started/installation/gpu.rocm.inc.md
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: bede087319578b95c2e9768dae8c70dd13700f5a63446191cbb8c560c40353e8
- source: vllm-project-vllm
  path: vllm/device_allocator/sleep_mode_backend.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 26f86c753a9eef2e2cbb75b228fc3f05aa59e4546260eef28f3c1b61a25d9316
- source: vllm-project-vllm
  path: vllm/v1/worker/gpu_worker.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 75b922226252564f93c4c40c95a59f55ffc799025c63d0901050e3c19663f342
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/nccl_engine.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 86b91366176e91408cef6dfe5c901fc8cb272dbbfbbc3d0dbfc892a028d94575
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/sharded_rdt_engine.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 506a36d957652c4735b02e1741cab38fd6d6005ff9ac31d3ed79c72fc390740b
- source: vllm-project-vllm
  path: docs/features/sleep_mode.md
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 18549509f4dee4fb2eef008541a634c73a0ad8cbc8ab2199de11032425468b74
- source: vllm-project-vllm
  path: docs/features/sleep_mode.md
  commit: 5f0a1dd04d9fcfaaf92803aed72a5d69939610c2
  sha256: a72dae73b615322264af26b7c31495e482577c73c08b4a76d46780941c683994
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/base.py
  commit: 5f0a1dd04d9fcfaaf92803aed72a5d69939610c2
  sha256: b4c99a62495b2801ccd1cdbd09e0c4cb5d7266572010286f19d524b10952d908
retrieved_on: '2026-11-18'
---

# vLLM：RL 权重同步、生成与显存交接的工程地图

## 5f0a1dd04d9f 的sleep 内存与传权接口的新边界

sleep 文档已区分 Graph pool 中的临时 buffer、仍被 live tensor 持有的分配和驱动管理的 executable。传权基础接口将 `layerwise_groups`、`drain_pending` 标为弃用，当前引擎在 `update_weights` 返回前应用更新。接入前核对所选 backend、实际 worker/RPC 与副本版本，旧异步 drain 描述保留其固定版本。

[docs/features/sleep_mode.md](https://github.com/vllm-project/vllm/blob/5f0a1dd04d9fcfaaf92803aed72a5d69939610c2/docs/features/sleep_mode.md) · [vllm/distributed/weight_transfer/base.py](https://github.com/vllm-project/vllm/blob/5f0a1dd04d9fcfaaf92803aed72a5d69939610c2/vllm/distributed/weight_transfer/base.py)

本节为固定源码审阅，未执行上游或 HCU 训练。既有章节继续按各自固定版本使用。

## 训练职责和阅读路线

vLLM在RL中提供高吞吐rollout、eval及训练后的权重安装，负责推理调度/KV/模型执行；训练optimizer、优势估计、loss和checkpoint由consumer负责。每个问题同时查verl/AReaL等adapter与vLLM接口、训练端export和实际HCU fork。

[权重同步专题](../topics/weight-transfer.md)说明 sender、broadcast 物化、M2N 本地分片、RDT 静态 loader 计划和每轮 start/update/finish；[显存与KV专题](../topics/memory-and-scheduling.md)说明sleep、分tag恢复、调度/混合KV及数值。不要把服务吞吐优化与RL策略更新正确性分开验收。

## 工程目录和调用链

| 目录/文件 | 职责 | 问题入口 |
| --- | --- | --- |
| `pyproject.toml`、`setup.py`、`docs/getting_started/installation/` | 构建、平台wheel/扩展和依赖 | Torch ABI、目标平台、包与源码身份 |
| `vllm/config/` | 模型、并行、scheduler、weight-transfer等配置 | 一个参数到底落在哪一层 |
| `vllm/entrypoints/` | Python/HTTP控制和请求入口 | 暂停、权重操作、状态报告 |
| `vllm/v1/core/sched/` | 请求状态与token/KV预算 | 等待、抢占、异步在途、吞吐尾延迟 |
| `vllm/v1/core/kv_cache_manager.py` | KV分配/命中/释放协调 | 长上下文、滑窗、prefix、混合模型 |
| `vllm/v1/worker/gpu_worker.py` | 设备初始化、模型运行、sleep/refit | 内存handoff、候选路径、底层执行 |
| `vllm/distributed/weight_transfer/` | source、client、factory、transport | 训练分片物化、跨副本更新、逐层buffer |
| `vllm/device_allocator/` | sleep backend/allocator | 物理内存恢复、graph/communicator状态 |
| `vllm/model_executor/`、`vllm/attention/`、`csrc/` | 模型、quantization、attention与扩展 | 参数名/分片、kernel分发和算子性能 |
| `examples/rl/`、`tests/distributed/`、`tests/v1/worker/` | RL例子、transport/worker回归 | 同步、IPC/训推分离、失败状态验证 |

一次rollout为consumer→generation入口→engine-core/scheduler→executor/worker/model-runner→模型kernel→outputs；一次policy同步另走training WeightSource→client/transport→worker→load/post-load→版本提交。两个链路在pause、KV和weight-version相交，不能只读其中一个。

## 安装与实际运行

当前固定pyproject声明Python ≥3.11且<3.15，build依赖指定Torch；源码setup依据目标平台构建扩展，ROCm官方指南与HCU镜像配方应分别阅读。遵循实际HCU fork支持的Torch/DTK/编译器/通信版本，记录wheel来源、source SHA、扩展路径和backend日志；`vllm.__version__`不是动态库加载证据。

ROCm wheel 另受 Python 和平台变体约束：本轮 `b7a65380bc03` 的指南将默认 `rocm100` nightly 改为 Python 3.14，表中的旧 `rocm700` / `rocm721` 仍列 Python 3.12，不能把新默认要求推广到所有旧 wheel。解释器或 index 不匹配可能回退到 CUDA wheel。`rocm100`、`rocm721` 与已停止更新的旧 `rocm72` 源不能混用；pip 的 ROCm 10.0/TheRock 路线也不能替代 HCU 镜像配方。按明确 wheel URL/标签、依赖和加载日志验身份，不以安装命令成功作为平台匹配证明。

从HCU消费者既有rollout脚本选择serve或嵌入式LLM/AsyncLLM；固定模型config/tokenizer、TP/PP/DP/EP、attention/quantization、max-model-len、scheduler预算和memory配置。训练main与推理main各自latest并不保证兼容，wire params、loader格式和控制端必须成组锁定。

## 模型、数据和运行验收

当前构建依赖的 Torch pin 已推进到 2.14.0，官方 ROCm 说明也有自己的源码构建配对；不能自动替换 HCU 插件、DTK 或活动训练环境。新的 HTTP trainer 路线可依官方协议对接而不导入 vLLM，这只解除 trainer 的包安装耦合，transport、控制 API 和参数布局仍须兼容。

官方supported-models按实现/任务列入口；新HF架构名称、视觉/SSM/滑窗/MLA、MoE和draft支持需追对应model与平台backend。训练分片参数需转换为模型真正使用的名字、shape/layout、dtype/scales；MoE专家与tied weights特别核对。

验收顺序：导入与候选backend确认→固定tokenprompt生成→两次权重更新→每副本权重/版本与logits验证→pause/sleep/wake→请求恢复→消费者RL小跑。`tests/v1/worker/test_gpu_worker_weight_transfer.py`覆盖worker委派和非法状态，sleep-backend/tensor-ownership测试覆盖部分资源生命周期；有模型、transport、设备的集成测试才能证明真实通信，不能把mock测试覆盖当现场通过。

每批rollout记录policy version、输入token、sampling和stop/mask/logprob定义。推理logprob是否temperature调整或来自哪个distribution需与consumer训练定义对齐；允许随机生成差异，但量化、stale权重/KV和不一致rank不是采样噪声。

## 性能、故障与恢复

以RL迭代计时分账：training gather/export、weight transfer、postprocess、sleep/wake、重新prefill、生成/排队。优先看最慢replica/rank和真实token长度分布；对照独立同shapeattention/GEMM/通信与训练并发时的争用。机制与代价见两专题。

同步卡住先确认所有训练 rank 是否按所选 source 的 metadata 同序 materialize/reshard、所有 rollout worker 是否进入 receive；OOM先看逐层group是否退化、weight/KV恢复是否同时峰值、host backup是否重叠。失败同步不消费新policy样本；明确可信版本、所有worker结果和更新状态后再恢复。服务重启不代替consumer checkpoint/RNG/样本游标恢复。

当前 `WeightSource` 已统一为缓存的 metadata 属性及 `iter_full()` / `iter_local()`，owners 和布局必须在各 rank 一致；旧 source 子类与方法不能混装。dense NCCL 的多 broadcaster、M2N 的全训练 rank ownership 限制、异步 KV-load slots，以及实验 CUDA 进程 checkpoint 各有独立边界，见两专题，不能由单一 factory 登记推出组合可用。

## Release、规划、PR 与维护

当前 HTTP health 在一次 weight update 失败后仍可能返回200，而模型已处于中途 reload 状态。消费者必须检查完整 start/update/finish 结果，重新安装可信完整权重后才恢复生成；只补最后一个 chunk 或只修改 version 标签都不能修复这类状态，见[传权专题](../topics/weight-transfer.md)。

本页于2026-11-18复核官方main `a2915755bf1dcaf80623e36d079713bfb190c1e7`，保留 `25e7c5728d834335288d080e1c36810fa111d4da` 的历史固定证据；2026-11-04 release API 最近记录的名称为 v0.33.0、实际 tag 为 [v0.33.0rc3](https://github.com/vllm-project/vllm/releases/tag/v0.33.0rc3)（2026-11-02 发布，API 标为非 prerelease）。名称、tag 和源码 main 分别保存，不能把 tag 中的 rc 或 API 标志单独当成 HCU 稳定资格。[Releases](https://github.com/vllm-project/vllm/releases)、[官方文档](https://docs.vllm.ai/)、[Issues/RFC](https://github.com/vllm-project/vllm/issues)、[PR](https://github.com/vllm-project/vllm/pulls)共同核对规划、合入和发布。sleep-backend源码引用RFC #34303是扩展动机，不证明所有durable/CRIU backend已实现。

保留[PR #59772](../../upstream/prs/vllm-project--vllm/PR-59772.md)作为可选ModelExpress依赖/CI测试约束的历史入口；它修测试发现与skip，不能称为训练传权性能提升。相关实现PR需按问题继续`wiki-search-pr "weight transfer layerwise" --engine vllm`，再追head/base和真实调用。

`wiki-update PROJECT vllm-project-vllm`同步[全仓目录](../../upstream/source-map/vllm-project-vllm.md)、[原文](../../upstream/docs/vllm-project-vllm)及重要来源；普通 PR 按问题在线读取。source/factory/transport/worker、模型loader、tests和consumer的train-export必须交叉复核。原文同步完成不等于所有模型或HCU后端验证完成。

## HCU 使用前的独立核对

HCU 侧若通过 vLLM 插件接入，基础包、插件及算子扩展是不同版本；先确认实际 entry points、兼容性 gate、doctor/启动日志、worker 与 model-runner 加载链。稳定参考与活跃开发分支分别核对，不能把官方 main 的新 weight-transfer/sleep API 自动视为较早 HCU 包已支持。HCU-Knowledge 提供当前仓/分支、模型与优化案例；据其固定证据和现场基础包版本继续读实际源码，避免用旧整体 fork 的安装/patch 方式覆盖新插件。

## 当前主干的 reload 与文档入口

本轮固定官方 main `b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99`；旧 `a2915755bf1d` 及更早引用保留历史。权重教程现位于 `docs/training/weight_updates/README.md`、`engines/` 及 `direct_reload.md` / `layerwise.md`，旧 `weight_transfer` 固定链接只代表当时版本。新的 `auto` 默认在配置 runtime weight transfer 且准入时选 direct，实际 reload 模式由模型冷启动记录决定；不再只读取一个全局环境变量就能判断运行中的模型。

direct 完整性检查、允许 loader `copy_` cast 的 LoadPlan，以及任何模式 finish 失败后结束会话，均需和 consumer 的完整更新协议一起使用。新文档与固定源码对部分 online quantization 准入有分歧，详见[传权专题](../topics/weight-transfer.md#当前-direct-默认完整性与文档分歧)，不据教程自动切换量化或运行依赖。sleep/wake 还新增实际 loader 的生命周期 hook，level2 醒来只恢复存储不代表权重可读，见[显存专题](../topics/memory-and-scheduling.md)。本轮未执行上游/HCU 训练或设备测试。

## 固定证据与验证范围

- [README.md](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/README.md)
- [pyproject.toml](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/pyproject.toml)
- [setup.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/setup.py)
- [docs/getting_started/installation/gpu.rocm.inc.md](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/docs/getting_started/installation/gpu.rocm.inc.md)
- [docs/models/supported_models.md](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/docs/models/supported_models.md)
- [docs/training/rlhf.md](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/docs/training/rlhf.md)
- [docs/training/weight_transfer/README.md](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/docs/training/weight_transfer/README.md)
- [docs/features/sleep_mode.md](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/docs/features/sleep_mode.md)
- [vllm/v1/worker/gpu_worker.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/v1/worker/gpu_worker.py)
- [vllm/v1/core/sched/scheduler.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/v1/core/sched/scheduler.py)
- [examples/rl/rlhf_async_new_apis.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/examples/rl/rlhf_async_new_apis.py)
- [tests/v1/worker/test_gpu_worker_weight_transfer.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/tests/v1/worker/test_gpu_worker_weight_transfer.py)

本页在 2026-11-04 阅读上述固定源码和教程；官方接口、上游测试内容、HCU 分支支持及现场实测分别判断。本轮没有执行 GPU 测试，也不宣称覆盖全部模型或 transport。更新时复核总览、两个机制专题、训练框架适配器、调用方测试与 Skill；普通查询可继续追在线 PR 和固定源码，不能将查询缓存自动升级为共享结论。


## 2026-11-18 固定主线复核

以下按 `a2915755bf1dcaf80623e36d079713bfb190c1e7` 实际消费者说明，旧固定证据仍保留其版本范围。

当前统一 GPU runner 的构造与调用链已替代旧 V1/V2 条件分支，实验 CUDA process-checkpoint 不再要求设置旧 V2 环境开关，但 Linux/NVIDIA、cumem、标准 worker、单节点 TP 等资格仍独立存在；不因删除一个旧开关推断 HCU 可用。安装侧的 CUDA13 wheel 变体、CV-CUDA可选依赖和 ROCm FlashAttention 编译目标也有变化，仍按实际平台/制品配对，不自动安装训练推理依赖。

sleep backend 的内部 ABI 已改为 `suspend(discardable storage addresses)`，level2 只丢更新会重写的 parameter storage；其余 load 期普通属性、closure tensor、pointer table 同地址保留，derived weight 状态仍须 post-load 刷新。connector cache 可选择保留，但块 hash 不含权重版本，恢复必须守住 policy/KV 身份，见[显存专题](../topics/memory-and-scheduling.md)。

NCCL 新 `use_load_plan=False` 是显式选项，metadata 在 init 固定、首次 target start 后才 trace，失败可能已改变模型状态；它与 RDT 原 FakeRDTTensor bake/no-fallback 机制分开。RDT 新 host staging 与并行 stage streams 增加精确的 receive-pool、注册及 slot generation 生命周期；成功 init、finish、每 worker hook 与可信 policy 发布依次验收，见[传权专题](../topics/weight-transfer.md)。

固定入口：[setup.py](https://github.com/vllm-project/vllm/blob/a2915755bf1dcaf80623e36d079713bfb190c1e7/setup.py)；[docs/getting_started/installation/gpu.rocm.inc.md](https://github.com/vllm-project/vllm/blob/a2915755bf1dcaf80623e36d079713bfb190c1e7/docs/getting_started/installation/gpu.rocm.inc.md)；[vllm/device_allocator/sleep_mode_backend.py](https://github.com/vllm-project/vllm/blob/a2915755bf1dcaf80623e36d079713bfb190c1e7/vllm/device_allocator/sleep_mode_backend.py)。本轮没有安装、运行上游测试或执行 HCU 训推验收。
