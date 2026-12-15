---
id: engines/areal
title: AReaL：异步 RL、目标归一化、资源调度与恢复工程指南
engine: areal
kind: authored
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-reading
runtime_validated: false
reviewed_on: '2026-12-15'
coverage: fixed delta and actual rollout/training/recovery consumer review; no HCU
  runtime validation
sources:
- source: inclusionai-areal
  path: areal/engine/awex/qwen3_5_fp8.py
  commit: d0e216f7a8bc3f794de45ea290325843443cae7e
  sha256: 22fa79c99f2a61e0747608e873cd162811008b47c7841416f7c1fb41d8b0ade6
- source: inclusionai-areal
  path: areal/api/cli_args.py
  commit: d0e216f7a8bc3f794de45ea290325843443cae7e
  sha256: 2811cf37bd82a84cb4fd88776681c9f828ed6e543041c7aa3cdbc207c1969ee6
- source: inclusionai-areal
  path: areal/engine/megatron_engine.py
  commit: d0e216f7a8bc3f794de45ea290325843443cae7e
  sha256: bfecc5c6ff744a2a17f696524167d9591ef16fb7ac6269a841ece18a58064263
- source: inclusionai-areal
  path: areal/engine/awex/adapters/megatron_adapter.py
  commit: d0e216f7a8bc3f794de45ea290325843443cae7e
  sha256: 6edd2bf18ebdd3c66af173e8e25c4ee759d9331fc0427c24763546c7705d0a14
- source: inclusionai-areal
  path: README.md
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 7713e30d63e5dae416c1b870256996d4b5eccf18a4649f9b13d7e664d61228b4
- source: inclusionai-areal
  path: pyproject.toml
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 32e3526d2a32bca470a4efd9e39042f57db65feba15b77242b7146ed3b72c53c
- source: inclusionai-areal
  path: areal/v2/cli/main.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 2ea94d87a08a03165481cb0125b48f0c49ebf9aefafddde38173918fbb8db85b
- source: inclusionai-areal
  path: areal/v2/cli/cli.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: f8e7609425659b31dc39c6d59e45b1fdfacbe6ad2a8d593fdee5f4dfd0a95894
- source: inclusionai-areal
  path: examples/math/gsm8k_rl.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 9fbdf33f0cc289809097f2b270e09b0194750b3ba8d328fed302bb9dd2a98596
- source: inclusionai-areal
  path: examples/math/gsm8k_grpo.yaml
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: b4f13b0307f4dea393fd5400a810e7fa4c6941507b54539eea0c75a27b6cc66a
- source: inclusionai-areal
  path: docs/en/tutorial/quickstart.md
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: f92e909bff175a2589618286cb1bd6b88ddec754ac8f5d4041ad5d696c6a04c0
- source: inclusionai-areal
  path: docs/en/reference/alloc_mode.md
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: e2b4698c64ed6ff1c24e1f96dad2fcc004ddc427c9d14afc514f1749a80e6450
- source: inclusionai-areal
  path: areal/api/cli_args.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: fe0cfdb321273ce0b7a3290288146cfd3ea21e35bebcb8bcfb9bf018fda39e1e
- source: inclusionai-areal
  path: areal/api/engine_api.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: f19ea4759d64415f9fcc071c2fee604def1bfb13ddc2d26736b10ff2804875ce
- source: inclusionai-areal
  path: areal/api/workflow_api.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 1c375889fef9e76751411dd8b978c84d9cbcada033e81c38497bf00926054726
- source: inclusionai-areal
  path: areal/workflow/rlvr.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 5343b6a3dbfd061d2e75c8c99f129a71a596aa1f8b8573bef9f8a8c950cd5fd6
- source: inclusionai-areal
  path: areal/trainer/rl_trainer.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: e6fb96cd7e27c88414219906d1b42252b1bc552a7df3ff0dc0415d94bb956362
- source: inclusionai-areal
  path: areal/trainer/ppo/actor.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 82f9349ac3d0bdcb2f686b451d0fef6b409a35c8a11f2a450ba9071dc027758f
- source: inclusionai-areal
  path: areal/trainer/ppo/loss_reduction.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: ec6332da715249fb9dd985962536578222fd611268044c96ab72668fd16c306f
- source: inclusionai-areal
  path: areal/utils/functional/loss_aggregation.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 030f9089f557d837bac5301f267f9685857b7e29c08a682d45f460e130313ed3
- source: inclusionai-areal
  path: areal/engine/core/train_engine.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: a24f263445ea85ffdc63dfebcbbee7536b3401e93e45cfe6f1a979be6724d66f
- source: inclusionai-areal
  path: areal/engine/megatron_engine.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: ee4159e666efe47efc63547119fe44efdf3289b0c68ee20b94337652bff39b54
- source: inclusionai-areal
  path: areal/infra/staleness_manager.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: ade1bd484e86d666421716159d6a675ca010c5b5acb8fca05f989389c7f4269d
- source: inclusionai-areal
  path: areal/utils/recover.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: d5d8da8aae237f4c20af742b01c1d7d11779f3f760e1a587fa601ff327452f49
- source: inclusionai-areal
  path: docs/en/best_practices/handling_oom.md
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: e34642af9dbfffcc7b66b5c8dff37c3f5fa7074971f3d89e4b27402da38e62fb
- source: inclusionai-areal
  path: docs/en/best_practices/debugging.md
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 2541f86dfa7eff31951c10bad33c6f2285295b0011b3517b43e6218bd1895267
- source: inclusionai-areal
  path: docs/en/best_practices/perf_profiling.md
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 0e7ec8e721be15f9bcbf7927822e32bf2cc9123237b3a038fef07b0c5f37d010
- source: inclusionai-areal
  path: docs/en/version_history.md
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 9b816fd9908f49644253dcd673de79821674d2f6041030ca6f06c8efff058f6d
- source: inclusionai-areal
  path: tests/test_staleness_manager.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 0b6164520fd63f158d122b6f47dd4659a14982e29b02b74aba04acc57c2afeb8
- source: inclusionai-areal
  path: tests/test_prompt_mean_actor.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 0ecb5c5e733dfd7055f012dc49567abd9350b9b63a489dbfc0ff4678f2d62142
- source: inclusionai-areal
  path: tests/test_recover.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 3f7ba10cf826025ea39e28fe2ebb96375089177ab93e2bf4b0ded33d1476932a
- source: inclusionai-areal
  path: tests/test_rollout_version_race.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 7a8cdfaf8694a43b9b19f5dab429d07a91d6390313f72a9d8b2b3c6a3e98631e
- source: inclusionai-areal
  path: areal/v2/weight_update/gateway/app.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 4466ce0e81b39282b470b7c0991546c7db317ce2a0ceaef04ad7f56d5ffa8632
- source: inclusionai-areal
  path: areal/v2/weight_update/controller/controller.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 6a3037239a0ce0528e1f35356b7aba62517ca7705609f106a10afa6a175a6079
- source: inclusionai-areal
  path: areal/v2/training_service/controller/controller.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: dcc52ae17612e969d15e9379949e5645a109bb4a31790667a24b0b8f8204281f
- source: inclusionai-areal
  path: areal/engine/awex/plugins/sglang_plugin.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: d67384ea2a9953c7d74601fb5ce9e1487d266d81721e64e3793fd9afd349ac00
- source: inclusionai-areal
  path: areal/utils/score_centering.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: afa75d5401681598237355b1e97c49ca74809518279ec9f603a0db8642431d46
- source: inclusionai-areal
  path: areal/utils/rollout_metrics.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 3aec41512f5bfbe03f6e1a337f13c7acc2077c7212fa9aa327679f78b36e895e
- source: inclusionai-areal
  path: areal/utils/sglang_image.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 4cf61d0fee6da534496b6ab1e4d022074b8a4c31051e3b4e09cfa8bc1fa7fdff
- source: inclusionai-areal
  path: areal/engine/megatron_utils/activation_storage.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 679125ab902bbcc804f79d2d26a36a61a47601a8b15eeb0192c204d2cdb818d3
- source: inclusionai-areal
  path: areal/engine/megatron_utils/packed_context_parallel.py
  commit: 27879753c7611fee9a0af6e71a4f838db27b72a7
  sha256: 04aca90d0958126880ba225f93b9c51b0ada3b1c38d1f88988b476179810b734
- source: inclusionai-areal
  path: areal/api/cli_args.py
  commit: 7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e
  sha256: 33f21c95db99a9a19d4ce04fe71b8815463ee1f6652e0b1a8669d52e39b190a6
- source: inclusionai-areal
  path: areal/trainer/rl_trainer.py
  commit: 7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e
  sha256: 214492d9b38266926567743f834f1ae74b2bda672fdf1dabf79c5a02d55e7886
- source: inclusionai-areal
  path: areal/utils/recover.py
  commit: 7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e
  sha256: b5ef765dda8477b6b1fc971d0919a772975a29fca5d3a43279e96ed34ecc0524
- source: inclusionai-areal
  path: areal/v2/training_service/controller/controller.py
  commit: 7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e
  sha256: a5769afffb3266a6223eefa3a5cbef67afdf1ca227b2bfa710c36c300a3497cb
- source: inclusionai-areal
  path: areal/engine/megatron_engine.py
  commit: 7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e
  sha256: 07564619f0844ed02627defcb408afbc162f2d9dd4fb8ed5ce72ca0c4d0d3681
- source: inclusionai-areal
  path: areal/engine/fsdp_engine.py
  commit: 7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e
  sha256: 2702eb65b8a930d4cd3a48504f088be69916a9e5f147c839794b82eb8c6f66d5
- source: inclusionai-areal
  path: areal/v2/inference_service/sglang/launch_server.py
  commit: 7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e
  sha256: f1afe94194bf36788308285989982a600b67b315096f68cb3ab8f089906361b5
- source: inclusionai-areal
  path: areal/trainer/ppo/loss_reduction.py
  commit: b6faa9d3d0587b0d043dd9f69b2faddb7b20a587
  sha256: f92f923a32efca73e192df75444ed6f9fec007b4df98d6a28c0418d266028424
- source: inclusionai-areal
  path: areal/api/loss.py
  commit: b6faa9d3d0587b0d043dd9f69b2faddb7b20a587
  sha256: 42dea99dc5da068fb5f443b0184965fc6c43d92899138ff6b1f46df75ca9adb6
- source: inclusionai-areal
  path: areal/infra/utils/http.py
  commit: b6faa9d3d0587b0d043dd9f69b2faddb7b20a587
  sha256: ad5164564371714f8dc9d1fce270fdc030377ab893e664290d9ae3d34e0b7eff
pr_sources:
- pr-areal-project--areal-1546
retrieved_on: '2026-11-18'
---

# AReaL 工程指南

## b6faa9d3d058 的turn 归约与 HTTP 重试身份

actor loss 新增 `turn_mean`，要求 token 对齐的 `turn_ids`，通过 prepared turn weights 接入归约。TokenLossFn 接口返回可微的未归约 token loss，并要求输出和 batch 按只读输入处理。HTTP 重试可通过 `payload_factory` 为每次尝试生成请求体，恢复流程需保留真实请求身份。

[areal/trainer/ppo/loss_reduction.py](https://github.com/areal-project/AReaL/blob/b6faa9d3d0587b0d043dd9f69b2faddb7b20a587/areal/trainer/ppo/loss_reduction.py) · [areal/api/loss.py](https://github.com/areal-project/AReaL/blob/b6faa9d3d0587b0d043dd9f69b2faddb7b20a587/areal/api/loss.py) · [areal/infra/utils/http.py](https://github.com/areal-project/AReaL/blob/b6faa9d3d0587b0d043dd9f69b2faddb7b20a587/areal/infra/utils/http.py)

本节为固定源码审阅，未执行上游或 HCU 训练。既有章节继续按各自固定版本使用。

## 2026-11-27：FP8 计算、存储和传权分开选择

当前 `d0e216f7a8bc3f794de45ea290325843443cae7e` 将 FP8EngineConfig.apply_to 用于配置映射，direct_convert 保留为 AReaL 导出策略。Qwen3.5 使用 Megatron-Bridge 的 FP8 训练要求 BF16 参数存储、fp8_config.param=false、ddp.fp8_param_gather=false，且训练输入为 BF16 checkpoint；FP8 rollout 另由 sglang.model_path 选择。AWEX Qwen3.5 FP8 policy 在已识别配置下禁止 DTE delta，要求全量传权并验证 metadata；不能把 FP8 compute 等同于训练 master/通信/export 全部 FP8。

Qwen35FP8Policy 限定 dynamic E4M3、128×128块和未打包 FP32 wire scales；先经原 converter 得到最终推理布局，再按块量化。融合投影各部分的排除精度必须一致，TP需满足实际Q/KV/GDN分段对齐，PP>1不允许逐层投影排除不一致。metadata逐 rank 核对 weight/scale 的shape、offset与sharding。对应 receiver 对 DeepGEMM packed scale 使用单独 FP32接收buffer，finish_update 转换后原位copy回真实weight/scale并同步，地址/stride/dtype/设备变化会拒绝并要求重建AWEX/图；不能在每次refit重新绑定Graph仍引用的存储。它是明确模型/后端合同，没有扩展到所有FP8模型。

SGLang 配置的 fp8_gemm_runner_backend 在 CLI 构建时转为 fp8_gemm_backend，另增 linear-attention prefill/decode 与 mm_process_config；None 保留后端默认。Ray role spec 新增 ray_runtime_env，显式 env_vars 覆盖其中 env_vars，同角色 specs 的环境与资源应一致，镜像还需匹配实际 Ray/Python 并可导入 AReaL。字段登记只表明官方入口，HCU 的实际 backend、ABI 与模型质量仍按部署版本核对；请求 timeout/lease、回调和 frozen draft 的变化见恢复专题。

补充调用证据：[areal/engine/awex/qwen3_5_fp8.py](https://github.com/areal-project/AReaL/blob/d0e216f7a8bc3f794de45ea290325843443cae7e/areal/engine/awex/qwen3_5_fp8.py)。

固定证据：[areal/api/cli_args.py](https://github.com/areal-project/AReaL/blob/d0e216f7a8bc3f794de45ea290325843443cae7e/areal/api/cli_args.py)、[areal/engine/megatron_engine.py](https://github.com/areal-project/AReaL/blob/d0e216f7a8bc3f794de45ea290325843443cae7e/areal/engine/megatron_engine.py)、[areal/engine/awex/adapters/megatron_adapter.py](https://github.com/areal-project/AReaL/blob/d0e216f7a8bc3f794de45ea290325843443cae7e/areal/engine/awex/adapters/megatron_adapter.py)。本节为源码/文档阅读，未执行上游训练、设备传输或故障注入；下文历史机制保留各自的固定版本。

## 1. 定位与版本边界

AReaL 将 rollout、reward/agent 工作流、PPO/GRPO 更新和资源调度分开，使生成与训练能够异步推进；训练端可用 FSDP 或 Megatron，推理端可用 SGLang/vLLM。主要优化对象除了训练 kernel，还包括生成尾延迟、样本版本、权重交接、共享显存和 reward 等待。

2026-11-18 固定官方 `7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e`，包声明仍为 **2.1.1**；来源 ID `inclusionai-areal` 保留兼容，工程入口为 `areal-project/AReaL`。HCU patch 是另一条版本线，先由 HCU-Knowledge 确认真实父/子提交、推理依赖和模型配方。旧 `27879753` 的依赖、固定测试和机制观察保留原适用范围，不把当前官方内容自动升级成 HCU 部署。

本轮阅读了配置、真实 recipe、训练/rollout 控制和选定测试，**没有执行 HCU 运行、性能或恢复测试**。

## 2. 工程目录与问题入口

| 路径 | 职责 | 从什么问题进入 |
| --- | --- | --- |
| `examples/math/gsm8k_rl.py` / `gsm8k_grpo.yaml` | `PPOTrainer` 入口、资源与角色配方 | 跑通基线、核对训练和采样规模 |
| `areal/api/cli_args.py` | 配置 dataclass、默认值、校验 | 参数是否存在、覆盖是否生效 |
| `areal/trainer/rl_trainer.py` | rollout → update → 权重发布 → save/eval 的时序 | 步时、交接显存峰值、版本未推进 |
| `areal/trainer/ppo/actor.py` / `loss_reduction.py` | 优势处理、优化步划分、policy loss | loss 缩放或 packing 后梯度改变 |
| `areal/engine/` | FSDP/Megatron/推理实现、底层调用 | 单算子、并行、checkpoint 格式 |
| `areal/infra/controller/` / `workflow_executor.py` | worker RPC、任务队列、推理控制 | 排队、代理服务、远端 worker 失联 |
| `areal/infra/staleness_manager.py` | 版本和并发约束下的 admission | rollout 堆积、训练端等待、恢复后突发提交 |
| `areal/workflow/` | RLVR、agent、多轮任务与 reward | 数据构造、行为 logp/版本、奖励异常 |
| `areal/utils/recover.py` / `checkpoint_pointer.py` | 恢复信息、已完成 checkpoint 选择 | 保存未完成、恢复错步或权重未同步 |
| `areal/v2/` | CLI、gateway 和新控制器实现 | v1/v2 功能差异；不能仅看顶层 API |

每个角色可以处于独立进程；只查主控日志不能证明远端加载了同一版本。来源文件导航在[固定源码地图](../../upstream/source-map/inclusionai-areal.md)。

## 3. 安装、依赖与加载确认

固定版本要求 Python `>=3.11,<3.13`、Torch `>=2.9.1,<2.11`，Transformers 的允许范围也已进入 5.x；以[实际 pyproject](https://github.com/areal-project/AReaL/blob/27879753c7611fee9a0af6e71a4f838db27b72a7/pyproject.toml)为准。CUDA/Megatron、SGLang、vLLM extras 带有各自的平台和版本限制，不能把所有 extras 一次装入 HCU 镜像；HCU 已支持的引擎、扩展和 build 配方优先。

在选定的可运行环境中从固定 checkout 安装所需模块，再检查 `areal.__file__`、distribution 版本、Torch HIP 标识、推理服务实际版本和 worker import 路径。`areal` console script 指向 `areal.v2.cli.main:cli`，它转交 v2 CLI；训练 recipe 的 Python 脚本入口与此不是同一个命令层。

配置文件和 CLI override 由 `load_expr_config` 解释，新增字段与修改已有字段需要按实际解析规则处理。跨节点共享 `cluster.fileroot`、name resolve 路径和模型/数据目录，并把目录约束到任务工作空间；官方 `/tmp` 示例不是本集群的可复用共享路径。

## 4. 官方运行入口与分层测试

固定版本的[GSM8K 脚本](https://github.com/areal-project/AReaL/blob/27879753c7611fee9a0af6e71a4f838db27b72a7/examples/math/gsm8k_rl.py)加载 `GRPOConfig`、tokenizer、训练/验证 dataset，再通过 `PPOTrainer.train` 调用 `areal.workflow.openai.math_agent.MathAgent`。旧的 RLVR 直连示例与这个真实入口需要分别核对，不能用文档旧片段推断当前 agent 路由。

```bash
python examples/math/gsm8k_rl.py --config examples/math/gsm8k_grpo.yaml \
  scheduler.type=local experiment_name=baseline trial_name=run0
```

这是官方命令入口示意；现场应替换模型、数据、共享目录及已支持的 HCU backend。原 YAML 采用 8 卡、actor FSDP d4 与 rollout SGLang d4，`scheduler.type` 留空等 CLI 覆盖；它不代表任意环境都可直接运行。先记录角色 placement、卡数、worker 环境、reward 入口和可见数据，再确认生成结果、有效 loss token、训练梯度、版本和 checkpoint 均推进。

| 层级 | 选定测试 | 能验证的边界 |
| --- | --- | --- |
| 目标函数 | `tests/test_prompt_mean_loss.py`、`test_prompt_mean_actor.py` | padded/packed、优化步拆分、固定参数下 loss/梯度等价 |
| 异步状态 | `tests/test_staleness_manager.py`、`test_rollout_version_race.py` | admission 计数与请求实际使用的版本 |
| 恢复协议 | `tests/test_recover.py` | 指针发布时序、失败不开放 colocated 请求、v2 明确拒绝 |
| 现场集成 | 官方短 recipe + 真实训练/推理依赖 | 设备 kernel、通信、服务交接与完整恢复；本页未实测 |

## 5. 模型、数据与数值契约

模型 config/tokenizer、chat template、thinking 规则和 sampling temperature 必须在训练与推理中一致。`train_dataset.batch_size` 的 prompt 数、`gconfig.n_samples` 的每 prompt 回答数、`ppo_n_minibatches` 的 optimizer step 划分和 `mb_spec` 的执行 microbatch 是四个概念，不能混成一个 global batch。资源 backend 字符串 `d/p/t` 是角色并行配置，也不是这些数据计数的替代品。

RLVR 工作流返回 token、attention/loss mask、reward、行为 logp 和 token 版本，prompt 与 padding 不参与 policy loss。当前 recipe 走 MathAgent 的 session 工作流，实际数据转换还要追该入口。检查行为策略、proximal 近似、当前策略的区别；改变 `loss_aggregation` 会改变不同长度回答的权重，属于算法/数值变更，不是纯吞吐开关。

## 6. 主调用链与底层依赖

```text
recipe / load_expr_config → PPOTrainer / RLTrainer
  → rollout controller / agent workflow → reward 与训练 trajectory
  → actor/ref/critic 的 logp、advantage → actor.ppo_update
  → prepare_policy_gradient_batch → optimizer-step split → engine.train_batch
  → rollout.pause → actor.update_weights → 各角色 set_version
  → save/eval/offload → 恢复生成和 admission
```

AWEX v1 colocated 是重要例外：当前先保存训练状态，再转移权重，以免推理恢复后的显存与保存瞬态叠加。`maybe_wait_for_staging` 位于修改 actor 参数之前；它保护异步 checkpoint 的参数快照。底层性能和数值仍应追到 Megatron/TE、FSDP/Torch、SGLang/vLLM 的**实际依赖提交**。

v2 当前先 `rollout.set_version(meta.version)` 再在 finally 中 `continue_generation()`，修正正常发布窗口的 token-version 标记顺序；它仍未检查 weight-update gateway 的业务 `result.status/error`。HTTP200 携 error、版本广播异常与实际权重安装成功是不同状态，finally 恢复生成也不能当成功证据；详见[版本与恢复专题](../topics/async-version-and-recovery.md#2-权重发布与暂停协议)。AWEX colocate 依赖版本 allowlist 和 allocator 约束仍适用，不能直接混用最新 SGLang。

## 7. 性能与显存：机制、代价和选择

1. **Packing + objective-aware normalization**：短回答减少 padding，但 loss 的单位可以是 token、response 或 prompt，必须连同 engine 权重一起改变；[目标与 packing 专题](../topics/loss-aggregation-and-packing.md)解释跨 microbatch/DP 的计数，避免吞吐变快而训练目标被换掉。
2. **Async + staleness admission**：增加并发可能提高推理利用率，却增加版本差和队列驻留；调节 concurrency、consumer batch 与 max head offpolicyness，联合看 accepted/rejected、版本差和 trainer 等待，不能仅看 requests/s。[版本与恢复专题](../topics/async-version-and-recovery.md)给出实际计数公式。
3. **训练/推理显存交接**：记录参数、optimizer、activation、KV/graph 和转移暂存峰值。Megatron 通过 `stage_batch_for_engine` 将完整 batch 放 CPU、只流式搬运当前 microbatch；收益是减小 GPU 同时驻留，代价是 H2D/CPU 开销。不能只把局部变量重绑定，否则 RPC 参数容器仍可能持有整批 GPU tensor。

Profiler 应同时抓 train/rollout/reward/weight-update；官方 `perf_tracer` 的作用域和 `memory_profiler.profile_steps` 可定位时序和显存阶段，再接 Torch profiler、TraceLens 与 HCU 的工具。上游以 CUDA 名称暴露的接口要按安装的 HCU Torch 能力验证。

当前 engine 除原 scalar mean 契约外，还接受具名 loss 分子与独立 normalizer；不能把旧 scalar mean 直接装进 dict，两者缩放公式不同。[目标专题](../topics/loss-aggregation-and-packing.md)补充静态 schema、分数/空 mass 与 transport-only rank 的限制。优势计算现由 `resolve_advantage_fn`/结果校验组织，修改 advantage registry、mask 或 reward plugin 同样属于算法变更。

本轮还引入 Megatron/SGLang 的 R3 router replay：actor 单独接收 rollout 的 `routed_experts` 与 `r3_routing_valid`，reference/critic/teacher 仍应使用自己的路由。它需要实际 MoE 层布局、top-k、PP/VPP/CP 与 router 发现一致，不能由存在 Moonlight 示例推定所有 MoE/HCU 后端可用。SGLang图像传输现由 `sglang_image.image_request_kwargs` 统一处理：使用modality标识记录真实image spans，将同ID的文本token与真实图像分开；普通输入仍可压缩placeholder，歧义Qwen输入传原token IDs和显式span给外部processor，无span且无法区分时拒绝。训练端原token和采样边界必须保留，不能decode/retokenize后认为logp仍对齐。

新增 `rollout.mask_stale_tokens` 默认False，启用后只屏蔽过期actor/MTP目标的分子，保留context、reward/advantage与原loss分母；它不是丢弃整条rollout或重新定义admission。当前mask未排除未来版本，而日志单独报告future_version_fraction，需核对实际权重/版本来源，不能把开启mask当作一致性证明。

`use_score_centering` 选择独立 REINFORCE surrogate，当前从普通 FSDP 扩展到受限 Megatron TP/CP/PP；仍需 native SGLang、temperature=1、未截断随机采样和 sampler head/行为 logp，Megatron 另拒绝 chunked LM head、MTP 和有梯度 entropy。单 teacher 的 pure-KD 与联合 KDRL 公式本轮也改变，不能保留旧 loss 曲线为同一目标，详见[目标专题](../topics/loss-aggregation-and-packing.md)。

观测窗口也变为随结果消费：quality scalars先留在各task，trainer形成batch时才计入ConsumedMetrics，包含已消费的rejected attempts，排队/预取的未来结果不计入当前窗口；episode与group的count不是最终训练行数。PRM/运行指标仍用原wall-clock scope，不能把两种分母混在一个reward曲线解释里。

本轮可选 `rollout.backend_routing` 只允许 v1 single-controller 的 RemoteSGLangEngine；controller、发送方和 backend lease 各有暂停状态。权重发布前先 fence sender、排空执行再暂停 native generation；不确定的执行使 pool 失败而不是自动重放。RecoverHandler 也将失败保持 admission paused 扩大到所有已开始恢复/发布的分离式路径，不能再仅对 colocated 套用；详见[版本专题](../topics/async-version-and-recovery.md)。

多模态 FSDP 新增 video payload，并在 Qwen-VL vision tower 前移除文本 packing kwargs，mRoPE 参数按实际 Transformers 签名传递。AWEX 启动路径新增 ROCm fa3 fallback：只有 torch.version.hip 存在且所选 backend 为 fa3 时，确定性推理选 triton，否则选 aiter；它不证明 HCU 对应 kernel、SGLang allowlist 或视觉配方已经兼容。

## 8. 精度、故障与恢复的排查顺序

先固定输入、采样/随机种子、mask、logp 对齐、目标归一化和参数版本，再比较 loss/梯度/更新。出现 PPO 数值变化时检查 reward normalization、prox_logp_method、importance sampling、rejection mask；不先归因于 HCU kernel。

卡住时沿 **主控 → RPC → 队列/容量 → 推理服务暂停状态 → 更新权重通信** 排查。权重交接 OOM 则检查保存先后、actor/critic offload 与 KV/graph 暂存，不能只压低静态内存比例。恢复要求训练参数/optimizer、数据游标、step 和 rollout 权重版本共同对应；HF 导出不等于可继续训练的恢复 checkpoint。

当前 `RecoverHandler` 对 GatewayTrainController（`_version=v2`）仍明确拒绝恢复；actor/rollout 控制器版本要匹配。既有容错工具负责作业重启，AReaL 的 checkpoint 恢复不会自动修复节点或保证服务自动重建。启用前必须做现场失败注入与恢复质量验证。

FSDP 当前在 `with_optim=True` 的 DCP/HF 训练保存中增加 `lr_scheduler.pt`；旧 checkpoint 缺此文件仍可读，但只告警并保留当前 scheduler，不能声称精确恢复学习率轨迹。模型单独加载不恢复 scheduler。恢复验收需固定 scheduler 配置与总训练步数，详见[恢复专题](../topics/async-version-and-recovery.md)。

Megatron的新activation tracker仅在weight-residency路径启用：正常forward弱引用记录，nested recompute在自己的backward完成后释放，参数/buffer/外层输入和返回梯度的storage必须保护；异常只discard引用。它是受控运行期存储生命周期，不是随意 `resize_(0)` 模型tensor的许可。chunked LM head的多模态门禁现在覆盖Qwen3.5 model-owned THD及Qwen4Exp wrapper-owned THD，仍要求既定hidden/label/mRoPE布局与无MTP条件。

AWEX SGLang plugin在成功flush后还检查视觉embedding cache：未知/未冻结sender每次clear；积极标明冻结的sender也先clear一次建立当前checkpoint，再复用。冻结encoder而projector/merger仍训练不够；缓存key中的图像hash没有视觉权重版本。设备logical base、物理放置与transfer rank也分别核销，见[版本专题](../topics/async-version-and-recovery.md)。

## 9. Release、特性 PR 与更新

查看[官方文档](https://areal-project.github.io/AReaL/)、[release](https://github.com/areal-project/AReaL/releases)、[PR](https://github.com/areal-project/AReaL/pulls)和[版本历史](https://github.com/areal-project/AReaL/blob/27879753c7611fee9a0af6e71a4f838db27b72a7/docs/en/version_history.md)。历史页保留 legacy `realhf` 的里程碑，不能据此推断当前 `areal`/v2 支持范围。本轮尚未确认独立的正式 roadmap 文件，路线以官方发布/讨论中可追溯内容为准。

当前提交合入[可配置 loss aggregation #1546](https://github.com/areal-project/AReaL/pull/1546)；本页读的是最终实现与测试，PR 顶层描述/review 在 PR 来源层查。更新 recipe、loss reduction、staleness、权重传输或恢复时，同步复核两专题、总览、HCU 对应分支和 TrainFlow 的精度/长稳验收；不能只更新时间戳。

已有来源入口保留：[VLM SFT response loss mask #1679](../../upstream/prs/areal-project--AReaL/PR-1679.md)、[VLM CPU 广播与 microbatch 内存 #1697](../../upstream/prs/areal-project--AReaL/PR-1697.md)。它们用于继续联查多模态实现；本页两个新专题聚焦 RL 目标与恢复，没有声称覆盖全部 VLM 模型路径。


## 本轮补充固定证据


- [areal/v2/weight_update/gateway/app.py](https://github.com/areal-project/AReaL/blob/27879753c7611fee9a0af6e71a4f838db27b72a7/areal/v2/weight_update/gateway/app.py)
- [areal/v2/weight_update/controller/controller.py](https://github.com/areal-project/AReaL/blob/27879753c7611fee9a0af6e71a4f838db27b72a7/areal/v2/weight_update/controller/controller.py)
- [areal/v2/training_service/controller/controller.py](https://github.com/areal-project/AReaL/blob/27879753c7611fee9a0af6e71a4f838db27b72a7/areal/v2/training_service/controller/controller.py)
- [areal/engine/awex/plugins/sglang_plugin.py](https://github.com/areal-project/AReaL/blob/27879753c7611fee9a0af6e71a4f838db27b72a7/areal/engine/awex/plugins/sglang_plugin.py)


## 2026-11-18 固定消费者

- [areal/api/cli_args.py](https://github.com/areal-project/AReaL/blob/7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e/areal/api/cli_args.py)
- [areal/trainer/rl_trainer.py](https://github.com/areal-project/AReaL/blob/7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e/areal/trainer/rl_trainer.py)
- [areal/utils/recover.py](https://github.com/areal-project/AReaL/blob/7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e/areal/utils/recover.py)
- [areal/v2/training_service/controller/controller.py](https://github.com/areal-project/AReaL/blob/7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e/areal/v2/training_service/controller/controller.py)
- [areal/engine/megatron_engine.py](https://github.com/areal-project/AReaL/blob/7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e/areal/engine/megatron_engine.py)
- [areal/engine/fsdp_engine.py](https://github.com/areal-project/AReaL/blob/7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e/areal/engine/fsdp_engine.py)
- [areal/v2/inference_service/sglang/launch_server.py](https://github.com/areal-project/AReaL/blob/7fb167a30e04c9cda1c4dcd6eb88276a2c3d935e/areal/v2/inference_service/sglang/launch_server.py)
