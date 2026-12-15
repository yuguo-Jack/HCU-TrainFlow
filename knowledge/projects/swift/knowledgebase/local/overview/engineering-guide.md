---
id: engines/swift
title: ms-swift：训练入口、数据契约、Megatron 与 GRPO 工程指南
engine: swift
kind: authored
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-reading
runtime_validated: false
reviewed_on: '2026-12-15'
coverage: Selected fixed-source changes and affected consumers; no upstream/HCU runtime
  execution
sources:
- source: modelscope-ms-swift
  path: swift/cli/main.py
  commit: 8e21a6d26efab35b27e5a6deacc6fc5c742a316e
  sha256: b7fa33c9b4517517aa7c82e0e0b82f84ef7edd1b8fb65c81c844ce5a90d2f6a2
- source: modelscope-ms-swift
  path: swift/cli/_megatron/main.py
  commit: 8e21a6d26efab35b27e5a6deacc6fc5c742a316e
  sha256: 5e548eef80e903f73b7c36a4b88b4b7eddc93746973c811a5d360ef6504b73e4
- source: modelscope-ms-swift
  path: docs/v4/source_en/GetStarted/SWIFT-installation.md
  commit: 8e21a6d26efab35b27e5a6deacc6fc5c742a316e
  sha256: 33067ae58930ce347d509bafe27c0bd6fe4e05d1141a0aaf6c60bd914d3a79f1
- source: modelscope-ms-swift
  path: examples/v4/train/packing/llm.sh
  commit: 8e21a6d26efab35b27e5a6deacc6fc5c742a316e
  sha256: 09c6cca595d4f42e36f92d6c283312903a0eee06d60d8c42c7486b0daef3399e
- source: modelscope-ms-swift
  path: pyproject.toml
  commit: 8e21a6d26efab35b27e5a6deacc6fc5c742a316e
  sha256: 95ae260350fec5eabbefd9b47ce6abdb63ad3ae03833fa4ff6bb5dbb2b9a2959
- source: modelscope-ms-swift
  path: docs/source_en/GetStarted/SWIFT-installation.md
  commit: 8ea87b61288b2642fa9cc38b95e95d10416609e0
  sha256: 33067ae58930ce347d509bafe27c0bd6fe4e05d1141a0aaf6c60bd914d3a79f1
- source: modelscope-ms-swift
  path: swift/template/base.py
  commit: 8ea87b61288b2642fa9cc38b95e95d10416609e0
  sha256: ec65922c39eb751c3d0fb6eee644477e94e2fb07107b71ce1024513cab9d4a94
- source: modelscope-ms-swift
  path: swift/megatron/model/utils.py
  commit: 8ea87b61288b2642fa9cc38b95e95d10416609e0
  sha256: 2ee0574a1112d381eb58081a2650729f6fe93f055ad069663c5493e6463b4c38
- source: modelscope-ms-swift
  path: README.md
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: e2d8821c76df81699ec7ae5df31927f4badc1fe59c920da88354c511214f013b
- source: modelscope-ms-swift
  path: setup.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 1a7fe144134dff38afa385c749c201d88827cea7692ba4007e58f9ccfd379275
- source: modelscope-ms-swift
  path: docs/source_en/GetStarted/SWIFT-installation.md
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 40c6c489095916148b52ca6cf7775dc06902b237495afecf52424ec7a8029fa2
- source: modelscope-ms-swift
  path: swift/cli/main.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: fcc9f982a76102f792139c65de3b211b4af2c633801e7f0807996ac77dfcba88
- source: modelscope-ms-swift
  path: swift/cli/_megatron/main.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: e1a89aee02857b246054b9ae232804b99670fa54545c2d9f22e78153bbc0d55f
- source: modelscope-ms-swift
  path: swift/pipelines/train/sft.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 744ceb388ae51f3f50f95f9ceb208980696ba95eaa1f01aaabb0584bd78515b6
- source: modelscope-ms-swift
  path: swift/template/base.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: a2d14012e37058ad392c1f242e220fd69bb654f29887baffb04aa552f3dfbc16
- source: modelscope-ms-swift
  path: swift/trainers/seq2seq_trainer.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 4bb65c60321cd619dd44a530e1b228ce470c625a9134666758c21d1337f79163
- source: modelscope-ms-swift
  path: swift/megatron/arguments/megatron_args.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 8e9f08c9a8f7d9d072d9fd390b44ba7fe6f8bebfee057e8f591d1da2dc388161
- source: modelscope-ms-swift
  path: swift/megatron/trainers/base.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 6e13a1c838e9986537c72a09f9e12f434d01d39de91056dfa60b9042a79e16c1
- source: modelscope-ms-swift
  path: swift/megatron/trainers/trainer.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: b7efa15ead7a4f049495c4a0639c27edf6b99bddf9795c47c178a555cbcbf6dc
- source: modelscope-ms-swift
  path: swift/megatron/trainers/grpo_trainer.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: a8c5a75ebfd498ef61e6b6f2cc39408125dd8debe482d404646330f5b14667ce
- source: modelscope-ms-swift
  path: swift/megatron/trainers/rollout_mixin.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 44fa7807a6938e39636fc0c4d004059495bf7676d011fd7342655ff02b8647be
- source: modelscope-ms-swift
  path: tests/train/test_packing.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 74ed18c014402f0ce0f2a22f947bf7e406184111a85cea9852765e06942f5c11
- source: modelscope-ms-swift
  path: tests/train/test_chunked_cross_entropy.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: dfca2f2e3787ecbdaa555129d59dc2cb03e70c0f704432fa34f4af86fd8288a5
- source: modelscope-ms-swift
  path: tests/train/test_trainer_partial_accumulation.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: dfeaa1943e3d70e1ffe458b547b11ce8d92d1fab2a08e033cde47f825ceccbe4
- source: modelscope-ms-swift
  path: tests/train/test_vllm_weight_sync.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: c2ea7e3e682623d839fc5eb31fee97c659ee984811a5dfaa6777be97c7afd3d2
- source: modelscope-ms-swift
  path: swift/ray/megatron/checkpoint_engine/manager.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: d25f1d84ebe9025a6710b1d13216a006be481959955b2cf1008c644acff463df
- source: modelscope-ms-swift
  path: swift/ray/megatron/base_trainer.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: a33beaa54b9eb6c1fb47deab437132a3265d7ae27ecd86138854bd62332ecc78
- source: modelscope-ms-swift
  path: docs/source_en/GetStarted/SWIFT-installation.md
  commit: cf627bdd5d7e739a6cefc5829ab5696575615e8b
  sha256: d7f865a3318b63009cf25624e62622f68ad6689cafd840f33b42cd10a0a1d796
- source: modelscope-ms-swift
  path: swift/megatron/trainers/base.py
  commit: cf627bdd5d7e739a6cefc5829ab5696575615e8b
  sha256: 32df3c9347a88e2f16546d2be16130285a8e089addc9b1256af802d0e8dc75b7
- source: modelscope-ms-swift
  path: swift/megatron/trainers/rollout_mixin.py
  commit: cf627bdd5d7e739a6cefc5829ab5696575615e8b
  sha256: 05b6cb52913ad0116c20f940e9b221f3345a86212f2d9fe935c1e8c9ebe42b4b
- source: modelscope-ms-swift
  path: swift/template/base.py
  commit: cf627bdd5d7e739a6cefc5829ab5696575615e8b
  sha256: 4cf23aca75017fd770e5a6ee510fe820ad50f71e182d8aa23fe6f30940ab00b6
- source: modelscope-ms-swift
  path: swift/trainers/mixin.py
  commit: cf627bdd5d7e739a6cefc5829ab5696575615e8b
  sha256: 9327e9deb5d4b8c9f582f3005cfa2eb89fa377274a4daf4a6f512191716bb1f9
- source: modelscope-ms-swift
  path: swift/rlhf_trainers/utils.py
  commit: cf627bdd5d7e739a6cefc5829ab5696575615e8b
  sha256: c9b2baac6e9c6c2ee6bf6d2d44120f192fabdc13c52bb3247c96d6a2eadfbbfb
retrieved_on: '2026-11-18'
---

# ms-swift：训练入口、数据契约、Megatron 与 GRPO 工程指南

## 先区分 v4 和 v5 命令路由

8e21a6d2 的 swift/cli/main.py 默认走 v4，USE_SWIFT_V5=1 显式选择 v5。v5 不提供独立的 megatron 命令。记录变量和实际入口，用当前版本的帮助和解析结果核对参数。旧脚本继续使用 v4 对应教程，不能在保持旧命令行的同时仅开启新版开关。安装元数据核对 pyproject.toml，原 examples/train/packing 入口已转到 examples/v4/train/packing。

固定依据见 [main.py @ 8e21a6d2](https://github.com/modelscope/ms-swift/blob/8e21a6d26efab35b27e5a6deacc6fc5c742a316e/swift/cli/main.py)、[main.py @ 8e21a6d2](https://github.com/modelscope/ms-swift/blob/8e21a6d26efab35b27e5a6deacc6fc5c742a316e/swift/cli/_megatron/main.py)、[SWIFT-installation.md @ 8e21a6d2](https://github.com/modelscope/ms-swift/blob/8e21a6d26efab35b27e5a6deacc6fc5c742a316e/docs/v4/source_en/GetStarted/SWIFT-installation.md)、[llm.sh @ 8e21a6d2](https://github.com/modelscope/ms-swift/blob/8e21a6d26efab35b27e5a6deacc6fc5c742a316e/examples/v4/train/packing/llm.sh)、[pyproject.toml @ 8e21a6d2](https://github.com/modelscope/ms-swift/blob/8e21a6d26efab35b27e5a6deacc6fc5c742a316e/pyproject.toml)。

## 2026-11-27：模板选择与导出配置的当前入口

当前 `8ea87b61288b2642fa9cc38b95e95d10416609e0` 的安装文档推荐 Transformers 5.23.0，PEFT 范围改为>=0.11,<0.23，并撤下原 Torch/vLLM 的具体推荐值。这个文档矩阵不是现场依赖升级指令，仍以目标 commit 的 package 约束、真实模型/插件和 HCU 已验组合确定安装。

Template 的 thinking 默认由 template_meta.default_enable_thinking 决定，force_thinking 模型会覆盖显式 False 并告警；请求 chat_template_kwargs、模板 kwargs 和构造默认值的优先级及工具轮次处理见 SFT 专题。Megatron HF config 导出删除旧 quantization_config 后，若 bridge 提供 patch_export_hf_config 则先调用它，再做本地 FP8 config 回写；检查实际 bridge/model 版本、最终保存配置和可重新加载性，不能把可选 hook 等同于所有模型量化导出已正确。

固定证据：[docs/source_en/GetStarted/SWIFT-installation.md](https://github.com/modelscope/ms-swift/blob/8ea87b61288b2642fa9cc38b95e95d10416609e0/docs/source_en/GetStarted/SWIFT-installation.md)、[swift/template/base.py](https://github.com/modelscope/ms-swift/blob/8ea87b61288b2642fa9cc38b95e95d10416609e0/swift/template/base.py)、[swift/megatron/model/utils.py](https://github.com/modelscope/ms-swift/blob/8ea87b61288b2642fa9cc38b95e95d10416609e0/swift/megatron/model/utils.py)。本节为源码/文档阅读，未执行上游训练、设备传输或故障注入；下文历史机制保留各自的固定版本。

## 定位与阅读路线

ms-swift 连接模型/模板/数据注册、微调方法和多个训练/推理后端。普通 `swift sft` 基于 Transformers trainer，`megatron sft` 基于 Megatron Core，`swift rlhf`/`megatron rlhf` 又引入策略算法和 rollout 引擎。定位性能或精度问题时先写清入口、训练 backend、tuner、attention 实现和生成 backend；“使用 Swift”不足以确定执行链。

2026-11-04 复核官方 main 固定提交 `9853e4672d014e35e2b6ba1bfd26d8204100adbb`。官方安装文档明确 main 对应 4.x、3.x 使用 `release/3.12`；不能把新 trainer 行为套到旧 HCU patch 分支。已有 HCU 配方和实际依赖优先，官方源用于确认机制和模型语义。

深入专题：

- [SFT packing、序列并行与 loss 归一化](../topics/sft-packing-and-loss.md)：数据流、样本边界、分母与 chunked CE。
- [Megatron GRPO 的权重切换与显存生命周期](../topics/megatron-grpo-weight-lifecycle.md)：首次/后续同步、LoRA、sleep/offload、缓存和异常恢复。

## 工程目录与问题入口

| 目录/文件 | 职责 | 从什么问题进入 |
| --- | --- | --- |
| `swift/cli/main.py`、`cli/_megatron/main.py` | 命令到模块分派，YAML/JSON 转参数，torchrun | 启动到错误 backend、环境变量未生效、rank 不符 |
| `swift/arguments/`、`megatron/arguments/` | 普通与 Core 参数、默认值和组合验证 | batch/并行约束、recompute、模型配置差异 |
| `swift/model/`、`swift/template/` | 模型/processor 注册、对话模板、token/mask | 新模型、VLM 输入、loss 异常、padding/packing |
| `swift/dataset/`、`pipelines/train/sft.py` | 载入、缓存、编码、streaming/packing | CPU 等待、样本重复、数据预处理峰值 |
| `swift/trainers/` | HF trainer 扩展、loss、dataloader、checkpoint | 普通 SFT 的 loss/accumulation、生成评估 |
| `swift/megatron/trainers/base.py`、`trainer.py` | Core 生命周期、forward/loss、日志 | TP/PP/CP/EP、梯度归约、Core schedule 对齐 |
| `grpo_trainer.py`、`rollout_mixin.py` | on-policy 批次、reward/logprob、推理同步 | rollout 等待、策略版本错位、共卡 OOM |
| `swift/ray/megatron/checkpoint_engine/` | 独立 Ray driver/actor 的传权与控制消息 | 对照 checkpoint manager、metadata 版本和异常后的角色状态 |
| `examples/train/`、`examples/megatron/`、`tests/` | 模型 recipe、参数示例、契约与集成测试 | 找可复用启动脚本和针对当前机制的回归 |

从 [完整源码目录](../../upstream/source-map/modelscope-ms-swift.md) 查更细路径；目录覆盖代表可定位，不表示所有模型实现已精读。

独立 Ray GRPO 使用 `CheckpointEngineManager`，与本文链接专题主体的非 Ray rollout mixin 是不同消费者；其认证消息、sleep level 限制和异常清理边界见[权重生命周期专题](../topics/megatron-grpo-weight-lifecycle.md#ray-checkpoint-engine-的独立边界)。记录实际 trainer 类，避免从同名 GRPO 推断共用一套同步和回退合同。

## 安装与依赖确认

[官方安装说明](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/docs/source_en/GetStarted/SWIFT-installation.md)提供 `python -m pip install -e .` 和 `.[megatron]` 等 extras。HCU 任务在自身工作 checkout/镜像使用兼容依赖，安装后记录 `ms-swift`、PyTorch、Transformers、PEFT、Core/TE、attention 与 rollout 引擎的实际版本和导入路径；不能因 optional extra 安装成功就认定设备扩展可执行。

`setup.py` 注册 `swift` 与 Megatron CLI；普通入口解析配置中的 `ENV`，已有进程环境优先于配置同名值，并打印最终命令。`NPROC_PER_NODE` 或 `NNODES` 出现会启用 torchrun，继续读取 `MASTER_ADDR`、`MASTER_PORT`、`NODE_RANK`。因此环境核对要保存实际展开命令和有效环境，不能仅阅读 YAML 中写了什么。

Core 和 vLLM/SGLang 的模型覆盖及 API 版本分别验证；同一容器里多个扩展来源时确认实际加载产物。官方 CUDA 镜像和安装片段提供上游依赖参考，HCU 启动仍选择目标 HCU 工程已支持的脚本。

当前[安装表](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/docs/source_en/GetStarted/SWIFT-installation.md)把 DeepSpeed 范围改为 `>=0.19.3,<0.20`、推荐 `0.19.7`；这是上游配套要求，不授权切换现场 HCU 依赖。Megatron trainer 也已移除旧版参数组/RouterReplay 的兼容分支，直接使用当前 `param_group_identifier_keys`、layer-wise optimizer 标记和 Adam/SGD config API。锁定 Core 与 Swift 的实际组合，不能只靠旧版本判断 helper 继续运行。

## 运行、模型与数据契约

先从官方 [Quick start](https://github.com/modelscope/ms-swift/blob/2efb43ffe61294735be6816abca991fb2ca16011/docs/source_en/GetStarted/Quick-start.md)、`examples/train/` 或 Megatron 模型 recipe 找对应架构、训练目标和 tuner。记录模型 revision、tokenizer/processor、模板、冻结/trainable 参数、优化器、精度、长度限制和数据切分；SFT、预训练、GRPO 的数据与目标不能混用。先核对完整模型的容量、健康卡数、最坏 rank 余量与短跑校准，完整配置可行就保留；确认容量受限后才用明确标记的层数缩减定位问题，改变其他架构参数需要独立说明和验证。

普通 SFT 链：`cli_main → SwiftSft.__init__ → _prepare_model_tokenizer/_prepare_template → _prepare_dataset → prepare_model → TrainerFactory → trainer.train`。模板进入 train mode，`_prepare_template` 检查是否支持 packing/padding-free。GRPO/GKD 延后编码；cached dataset 不能和 streaming 组合；预训练的 `truncation_strategy=split` 另有任务类型和 lazy-tokenize 约束。

Megatron 链：Megatron CLI → 参数校验/模型桥接 → `BaseMegatronTrainer` 的 model、optimizer、scheduler 与 schedule → `MegatronTrainer.forward_step → model → loss_func`。并行字段含 TP/PP/CP/EP、sequence parallel、overlap 及 recompute，但实际支持受模型、Core/TE 和 HCU 分支约束。需要同时保留 `micro_batch_size`、`global_batch_size`、DP 域和梯度累积，而不是只记录卡数。

SFT label 中 `-100` 表示不计训练目标；prompt、历史轮次和多模态占位的权重由模板/loss-scale 规则生成。packing 重置 position IDs、合并样本时仍需使 backend 尊重分段，详见 [数据专题](../topics/sft-packing-and-loss.md)。吞吐分别报告实际处理 token 和有效训练 token。

新增 `task_type=decision` 进入独立 encode/collator/decode：模板按问题/选项组织 decision metadata，`target_probs` 进入训练 labels，标准 token labels/loss_scale 被移除。这是选项打分目标，不是 causal-LM SFT 的 `-100` mask 规则；新增 embedding/VL 支持表也不能证明同一模型已具备 Megatron、HCU 或所有 tuner 的后向实现。按实际 task_type 与最终 batch 核对数值目标。

MTP 配置现在区分 `None`、整数与默认 `'auto'`，`mtp_shared_weights` 默认也变为 `None`，另有 `mtp_allow_random_init`。`megatron-bridge` 路径遇到 auto 会警告并禁用，不能把默认 auto 解读为所有模型都训练 MTP。蒸馏 teacher 单独复制参数并清除 MTP 深度、共享和 extra kwargs，避免继承 student 的附加预测头；按构造后的 teacher/student 配置分别验收。

## 性能与内存：该优化什么

| 机制 | 收益来源 | 需要付出的代价/核验 |
| --- | --- | --- |
| packing、padding-free、SP | 减少 padding；分摊长序列激活 | attention 分段、loss mask/分母、跨卡通信；多模态支持单独查 |
| logits/CE 内存优化 | 少物化无用 logits 或分块计算 CE | 模型输出契约、aux loss、反向及 retained graph；chunked CE 不等于消除完整 logits |
| Core 并行、recompute、overlap | 调节单卡驻留/流水线空泡/通信等待 | recompute 增算、通信与显存 buffer；不能改归约语义换吞吐 |
| RL 共卡 sleep/offload | 给 rollout KV/训练激活分时使用显存 | 权重更新、缓存失效、D2H/H2D 和切换峰值，按整轮墙钟判断 |
| 日志 reduce 延后 | 减少每 microbatch 的全局同步 | 所有相应 rank 仍参与 collective；日志窗口与训练梯度分开解释 |

当前 `MegatronTrainer.loss_func` 返回本地 loss sum、有效 token 数及日志 stats；普通 logging loss 的 DP/CP reduce 延后到 `_log_callback`。但 `enable_channel_loss` 的路径仍同步频道键和值，不能把这一结论扩大成“所有日志都没有 microbatch 通信”。

用 profile 判断数据/CPU、Core schedule、计算、通信或 rollout 哪个占主要墙钟；固定 shape 单测、算子上限和融合分析由 TrainFlow 优化阶段承接。显存账本同时包含训练权重/master/optimizer、激活、生成权重/KV、LoRA merge 副本、bridge 导出与通信 buffer，测量切换最高峰值。

## 数值、故障与恢复

| 现象 | 先检查 | 再追源码/对照 |
| --- | --- | --- |
| packing/SP 后 loss 变化 | 输入 token、label shift、样本边界、有效 token 分母 | Template → Seq2SeqTrainer/GatherLoss → backend；固定 batch 对比梯度 |
| 共卡 rollout OOM | weights/KV 的唤醒时刻、训练 offload、导出副本 | `_generate_completions`/`offload_context`，非 offload 小规模对照 |
| GRPO reward/KL 异常 | group、response mask、old/ref/rollout logprob、policy version | GRPO trainer、reward/advantage 与实际推理实现 |
| logging 卡住 | 所有 last-stage DP/CP rank 是否参加同一 reduce | `_log_callback`，全掩码 shard 也须贡献零值 |
| 恢复/保存异常 | checkpoint 完整性、模型/optimizer/data/RNG、并行布局 | 普通 trainer 或 Core 分片链；Flash Checkpoint/Universal 的实际依赖 |

`SwiftSft.train` 的 finally 保存 trainer state；这份日志并不等同已完成持久 checkpoint。Flash Checkpoint 有等待最新完整写入的调用；开启 elastic callback 会检查 Universal checkpoint，否则可能从头开始，不能把“进程重新启动”当成数据进度已恢复。

Megatron FSDP 的 HF/safetensors 保存现在在需要导出时先对各 chunk 执行 `start_param_sync(force_sync=True)` 和 `_replace_param_with_raw_if_needed()`，再交给 bridge。即便跳过 DCP 保存，adapter/full-weight 导出仍可能物化参数；这段同步有保存峰值和等待成本。保存完成、分片训练状态和推理格式导出依旧分别验收，不能为降低峰值跳过必要 materialize。

## 分层验证与官方测试

首次接入：导入与实际扩展 → 模板/编码样本 → 一次 forward/backward/step → 保存恢复 → 相同 policy version 的训练/生成闭环。后续优化使用局部契约回归和阶段 loss。以下是当前官方测试入口，本页没有在 HCU 执行它们：

- [test_packing.py](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/tests/train/test_packing.py)：packing 示例与训练参数组合，实际依赖目标模型环境。
- [test_chunked_cross_entropy.py](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/tests/train/test_chunked_cross_entropy.py)：CE/梯度、共享 logits、重复反向；CPU 数学契约不代表设备实现性能。
- [test_trainer_partial_accumulation.py](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/tests/train/test_trainer_partial_accumulation.py)：实际不足设定梯度累积的窗口与合并 batch 对照。
- [test_vllm_weight_sync.py](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/tests/train/test_vllm_weight_sync.py)：权重同步相关条件；模型、backend 和部署组合另做端到端验收。

## 教程、PR、发布与持续更新

常用官方入口：[文档](https://swift.readthedocs.io/en/latest/)、[Releases](https://github.com/modelscope/ms-swift/releases)、[Issues/功能规划](https://github.com/modelscope/ms-swift/issues)、[PR](https://github.com/modelscope/ms-swift/pulls)。规划、PR 合入、4.x 发布和 HCU 可用分别核对；本页不宣称某 issue 是永久 roadmap。

已收录 PR：[loss weight 说明 #10188](../../upstream/prs/modelscope--ms-swift/PR-10188.md)、[Core checkpoint metadata 修复 #10242](../../upstream/prs/modelscope--ms-swift/PR-10242.md)。解释“为什么改”继续读 review、最终代码和测试；仅阅读描述不能保证对当前源码的判断。

检索用 `wiki-search "packing loss denominator" --engine swift`，不足时 `wiki-search-pr "loss weight" --engine swift`，再追完整固定源码。运行 `wiki-update PROJECT modelscope-ms-swift` 时联动本页、两个专题、CLI、trainer、rollout 和实际依赖；新增模型/模板、chunk-loss、Core/TE/vLLM API 变化都可能改变结论。共享资料只保留官方机制、通用经验和最终里程碑，逐轮任务数据保留工作区。


## 本轮补充固定证据


- [swift/ray/megatron/checkpoint_engine/manager.py](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/ray/megatron/checkpoint_engine/manager.py)
- [swift/ray/megatron/base_trainer.py](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/ray/megatron/base_trainer.py)

## 当前 LoRA、rollout 与模板消费契约

固定 `cf627bdd5d7e739a6cefc5829ab5696575615e8b` 中，Megatron trainer 的 merge/unmerge 判断由单一 `LoraParallelLinear` 改为 PEFT `LoraLayer`，覆盖范围不再限于旧 bridge 类型。每个实际 adapter 类型仍需核对基权重、active adapter、导出及异常后状态；不能凭类检查扩展就认为所有 tuner 已兼容。

外部 vLLM server 初始化增加训练模板与服务端截断配置的漂移检查；`check_rollout_truncation_config` 只发 warning，旧服务端不返回 `max_length`/`truncation_strategy` 时直接跳过。无报错不证明训练重编码与生成 prefill 使用同一 prompt，须保存两端长度/截断及多模态 processor 配置。

模板对 tool 后连续 user follow-up 保持 query/assistant 配对，并用已渲染标记避免再次展开字面 `{{QUERY}}`/`{{RESPONSE}}`。`use_chat_template=False` 时该组合会拒绝。新增 CUDA Swift4.6 镜像是上游配套入口，`qwen4_exp` full-tuner 保存前另有模型专用 state 恢复调用；这些不自动改变 HCU 镜像、数据目标或部署依赖。
