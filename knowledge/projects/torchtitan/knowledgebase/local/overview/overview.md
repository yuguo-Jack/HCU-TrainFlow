---
id: official-torchtitan-wiki/overview
title: TorchTitan 官方工程：定位、能力边界与阅读路线
engine: torchtitan
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-and-tutorial-reading
runtime_validated: false
reviewed_on: '2026-12-15'
retrieved_on: '2026-11-18'
coverage: Curated source chains and official evidence at a fixed main commit; not
  all models, backends or HCU runtime validated.
sources:
- source: pytorch-torchtitan
  path: README.md
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 85a02ce07f786fac33c3d2cda4e9b4fa460b0b68e8308ddfda5ddd2c0f9fdf13
- source: pytorch-torchtitan
  path: RELEASE.md
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 25602fde9bc0d1742bea6e1072b69db8565f4c37168b49b4a65b017f2d6b657b
- source: pytorch-torchtitan
  path: pyproject.toml
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 4c8bd1c4a4c82eaea345ccb97abf671a1e59faf92df2d9fa147ce21c5e7fe780
- source: pytorch-torchtitan
  path: torchtitan/train.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 4c3af6ec7cdef4eb99253ec18b594bceb4486cb0d7da1f4f8f167bf0bed4aef8
- source: pytorch-torchtitan
  path: torchtitan/trainer.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 1e03e753238c07818a9b238b9264001cd3223528e5d18e4316eb88be14175135
- source: pytorch-torchtitan
  path: torchtitan/training_engine.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 2ffe06874d3a03ccc91d407f1bc91d5f2beaa9c746738dd3a3646f1c800a798f
- source: pytorch-torchtitan
  path: torchtitan/rl/README.md
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: c4f1816a03546f6ffd5d800a3008aedfdf24a9fa34161a6cfa3fb5cae6184c72
- source: pytorch-torchtitan
  path: torchtitan/distributed/activation_remat.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 4e935605e29f904ad5c5bef1036e265021f42c334a7a17c6d01083040dffc5a7
- source: pytorch-torchtitan
  path: torchtitan/rl/actors/system.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 7733d646cda32114febac5a669f9beb12be8445c864d8b540bc908f240e1650a
- source: pytorch-torchtitan
  path: torchtitan/config/configs.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 3465866709813651cc91114c4a006a5cc3c05d6069e9f04200e68d10c91c3659
- source: pytorch-torchtitan
  path: torchtitan/distributed/accelerator_graph.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: dec500ca70df82c8c8388b41e49970cd9dbbdd2a1c287217c4783827b576e9d5
- source: pytorch-torchtitan
  path: torchtitan/rl/generator/generator.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: fe3ccd0288aa613d11234607fa24e91e98953015dd75a49657da0b4c7dd56b01
- source: pytorch-torchtitan
  path: torchtitan/training_engine.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: ecbe72af3cdf4eba9d8093eb07c6178b2046063e87e574ed0d43f5861ab982ab
- source: pytorch-torchtitan
  path: torchtitan/config/configs.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: b35c74c3921b51c651f6f20633d2f38293f5b02d1d45af7b155bd285054a7207
- source: pytorch-torchtitan
  path: torchtitan/rl/controller/controller.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: e7111207a551e02c27b80dc4059b354353204dcbfb1d1af6ab54f423212c941b
- source: pytorch-torchtitan
  path: torchtitan/rl/generator/model.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: d0cd8f39610905786265c3b8926e33f23285533d9b1e1dc5013d411e78c7d7df
- source: pytorch-torchtitan
  path: torchtitan_recipes/rl/model_configs.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: fe0da78525a977441c3d762b4cbfef36485de6b9c206dd593e11cd9c3e55ff00
- source: pytorch-torchtitan
  path: torchtitan/config/parallelism.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: 6b5bcc5df19b8c50407cdd21a245861b88179523b7bb14e1f57bf00f1a2c655e
- source: pytorch-torchtitan
  path: torchtitan/training_engine.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: 4095cf0b4124f0080377de966eb324924ebb213be60d5544dc5a2327a1d73b89
- source: pytorch-torchtitan
  path: torchtitan/distributed/activation_remat.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: 61c4aa70ae9cc387d03de82bae093d396314ebe353b9a1b587a3d77ef675b2ac
---
# TorchTitan 官方工程：定位、能力边界与阅读路线


## 分片、激活存储与训推同步的新入口

当前主线将 FSDP 的配置与训练消费统一转入 `storage_sharding` 协议。迁移时核对最终模型布局、稀疏专家 mesh、梯度裁剪和 checkpointer 的消费方，不能只重命名配置字段。激活 remat 可同时控制卸载和量化存储，量化会改变数值；模型与局部编译还需检查确定性条件。

RL 的权重传输新增 prepare/分批读取和可选 delta 路线，保存快照与异步 staging 的缓冲区寿命分别管理。新主线的能力不自动进入 HCU 已部署版本，也不改变旧性能报告的配方。具体用法进入下面各专题。

[torchtitan/config/parallelism.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/config/parallelism.py) [torchtitan/training_engine.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/training_engine.py) [torchtitan/distributed/activation_remat.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/distributed/activation_remat.py)

本节按开发主线 `b7708a62` 的固定字节解释，未执行训练或目标设备验收。既有章节的实现和数据仍以各自固定版本为准。

## 在 TrainFlow 中的定位

TorchTitan 是 PyTorch 原生训练工程，围绕 DTensor、DeviceMesh、FSDP2 及张量/流水线/上下文/专家并行组织训练。当前主线同时包含预训练、SFT、TitanRL，以及图编译、低精度和分布式算子的实验路径。它适合研究 PyTorch 原生训练如何把模型、并行布局、优化器、数据和可恢复训练组织起来；不能把它简单看作另一份 Megatron 启动脚本。

本 Wiki 单独维护官方主线的模型语义和实现机制。HCU 上部署时，仍先通过 HCU-Knowledge 查找适用的 HCU 分支、Torch/DTK/算子库和站点脚本；没有验证的上游 CUDA 特性保留为参考。这里没有声明新增一个已在 HCU 跑通的训练后端。

## 建议阅读顺序

| 任务 | 入口 | 应带走的结果 |
| --- | --- | --- |
| 找代码、确定责任归属 | [目录与调用链](source-map.md) | recipe、引擎、分布式、算子和测试的准确入口 |
| 安装并跑通模型 | [构建运行与测试](../guides/build-run-test.md)、[模型与数据](../topics/models-and-data.md) | 版本锁、有效配置、模型语义、依赖与短跑基线 |
| loss、梯度或优化器异常 | [训练与数值](../topics/training-and-numerics.md) | token 分母、梯度缩放、优化器分组与证据对照 |
| 卡数、显存、吞吐权衡 | [并行与显存](../topics/parallelism-and-memory.md) | mesh、微批、重算、驻留和通信开销 |
| 编译、融合和 overlap | [编译与通信](../topics/compile-fusion-and-communication.md)、[MoE 与低精度](../topics/moe-and-low-precision.md) | 实际执行路径、适用条件及回退 |
| profile 与瓶颈解释 | [性能采集与诊断](../topics/profiling-and-diagnosis.md) | 多 rank 证据、TraceLens 分析与算子优化优先级 |
| 长稳、恢复、扩展 DP | [checkpoint 与稳定性](../topics/checkpoint-and-stability.md) | 完整恢复状态、存储压力和唯一恢复控制方 |
| 强化学习训练 | [TitanRL](../topics/titanrl.md) | rollout、权重版本、trainer/generator 精度与内存边界 |
| 查 PR、判断过时、更新 | [版本、教程与更新](../changes/releases-prs-and-update.md) | release/main/open PR 的区别和增量复核路线 |

## 能力与验证分开看

- **标准训练路径**：`Trainer` 负责数据与监督训练循环，`TrainingEngine` 负责模型、前后向、优化器和状态；RL 复用引擎而不复用整个监督训练循环。
- **配置方式**：当前主线使用 Python recipe；`torchtitan_recipes` 是独立顶层包。旧 TOML、旧 CLI 字段和旧目录必须按提交核对，不能混用。
- **分布式与性能**：FSDP2/HSDP、TP/PP/CP/EP、区域重算、局部编译、MoE dispatcher、低精度模块均有各自约束，并非任意组合都被验证。
- **实验路径**：GraphTrainer、TorchFT、NVFP4、特定 RL 模型和未合入优化分别记录成熟度。功能出现在源码里不代表全部模型、后端、精度和并行组合都可用。
- **硬件边界**：MXFP8/NVFP4、CuTe/Dist-MoE、对称显存、attention 后端和 graph 的要求需逐项核对。当前 `accelerator_graphs_supported()` 显式排除 ROCm；设置开关不代表真实捕获执行。

## 重点优化案例

1. [WGRAD 原地累积](../cases/inplace-wgrad-accumulation.md)：减少显存流量，但必须守住梯度所有权、累积精度和 PP 调度约束。
2. [Kimi Attention Residual 融合](../cases/kimi-attnres-fusion.md)：独立算子显著提速，端到端却不一定胜过局部编译。
3. [RL 权重同步内存](../cases/rl-weight-sync-memory.md)：分别减少训练侧临时权重与生成侧全模型双份驻留。

查不到答案时，通过 Wiki search 的在线 PR 检索追到官方 PR 和固定 head/base 源码；本地只精选部分专题，不意味着未精选的模型、PR 或文件不可检索。

## 当前结构迁移

`activation_checkpoint` 已替换为 `activation_remat`；默认对象为 `DefaultActivationRematConfig`，显式策略用 `ActivationRematConfig`。Linear/MoE 变为 `models/common/linear/`、`models/common/moe/` 包，decoder 统一通过 `attention` 和 `feed_forward` 持有 attention/MoE。旧 override FQN、optimizer pattern、remat pattern 与参数映射要一起迁移，单改 import 不够。

RL 的领域服务与 actor framework 分开：Controller 经 `ActorSystem` provision/spawn/stop，默认实现仍是 Monarch；`Generator.Config.engine` 选择推理 engine。这个抽象允许扩展其他 actor 实现，但本提交没有因此完成其他 framework 或 HCU 后端适配。

## 本固定主线的配置与所有权变化

精度现在由根配置 `precision: PrecisionConfig` 统一传给引擎和 RL 两角色；`dtype`、`param_dtype`、`reduce_dtype` 分别描述基础存储、混合精度计算和归约。局部编译入口为 `model.local_compile: LocalCompileConfig`，Graph 配置/API 改名为 `accelerator_graph*`，源码仍明确拒绝 ROCm/HIP 路径。统一命名不等于新增 HCU 支持。

恢复点与推理导出已分目录；2026-11-04 的 TorchStore 路线中 RL trainer 不再持有整份 pinned CPU 权重镜像；当前默认 transport 及 generator prefetch/gpu_fetch 的边界见本页增量。它们会改变主机峰值、暂停时间和异步所有权，需沿专题中的真实消费者验证，不能直接复用旧容量或耗时结论。

## 固定证据与使用边界

本页保留官方 `485c065cb248863bf2e2c65588becd6d7a8bcf83` 的固定历史证据；2026-11-18 新实现按 `361ae5df6280e578614026b206d801d6ea1baf98` 逐项复核，见本页增量。完成选定调用链与教程阅读；本轮没有安装或运行 TorchTitan，未在 HCU 验证。上游报告的测试与性能不等于本工程实测。

- [README.md](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/README.md)
- [RELEASE.md](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/RELEASE.md)
- [pyproject.toml](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/pyproject.toml)
- [torchtitan/train.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/train.py)
- [torchtitan/trainer.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/trainer.py)
- [torchtitan/training_engine.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/training_engine.py)
- [torchtitan/rl/README.md](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/rl/README.md)

## 本轮机制更新入口

[并行与显存](../topics/parallelism-and-memory.md)更新 `activation_remat` 配置与惰性预处理；[编译与通信](../topics/compile-fusion-and-communication.md)区分共享 Graph pool、eval capture、逐 microbatch group 归约及已修复的 PP capture 四项输入链及剩余设备验证边界；[训练与数值](../topics/training-and-numerics.md)更新 PP loss kwargs/metrics 和首个 WGRAD dtype；[TitanRL](../topics/titanrl.md)更新 ActorSystem、model state dict transfer、FP32 LM head 与关闭 load-balancing 的默认。实际配置、模型 loss 与生成权重版本仍按同一上下文验收。

## 本次补充的实现与测试依据

- [torchtitan/distributed/activation_remat.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/distributed/activation_remat.py)
- [torchtitan/rl/actors/system.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/rl/actors/system.py)

- [torchtitan/config/configs.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/config/configs.py)

- [torchtitan/distributed/accelerator_graph.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/distributed/accelerator_graph.py)

- [torchtitan/rl/generator/generator.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/rl/generator/generator.py)


## 2026-11-18 固定主线复核

按 `361ae5df6280e578614026b206d801d6ea1baf98` 的实际消费者和来源测试设计复核：

当前训练侧的容量与数值契约有三项变化：冻结参数可在 FSDP 前存入较窄 `param_dtype`，同时保留 `preserve_dtype_params`；按原始 CPU microbatch 估计逻辑 FLOPs，不能继续用固定每 token 值；RL 默认只关闭 MoE load balancing，router gate 继续训练。具体边界分别见[数值](../topics/training-and-numerics.md)、[容量](../topics/parallelism-and-memory.md)与[RL](../topics/titanrl.md)。

默认 RL 权重传输改为 `ModelStateDictTransport`（NIXL；可选 Mooncake），重新引入 trainer pinned staging；显式 None 才走 TorchStore，`gpu_fetch` 仍要求这条旧路线。生成模型和逐 FSDP group 的 loader 已抽到 `rl/generator/model.py`。原“trainer 没有自有 CPU mirror”只适用所述 TorchStore 路线，不适合作为当前所有配置的容量结论。

重算新增按原始 block FQN 的 `block_overrides`；FSDP current-stream unshard 是受限且默认关闭的取舍，local compile 则增加保留异步 collective autograd edge 的等待。HF 导出拒绝带冻结参数的模型，DCP 异步 staging 增加 optimizer-stream 依赖。新代码、来源测试设计与现场验证分别看，未运行上游或 HCU 测试。

固定入口：[torchtitan/training_engine.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/training_engine.py)；[torchtitan/config/configs.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/config/configs.py)；[torchtitan/rl/controller/controller.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/rl/controller/controller.py)。本次未安装或运行上游测试/训练，没有 HCU 设备实测结论。
