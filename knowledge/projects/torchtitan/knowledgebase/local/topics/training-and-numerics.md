---
id: official-torchtitan-wiki/training-and-numerics
title: TorchTitan 训练循环、有效 token、优化器与数值诊断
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
  path: torchtitan/trainer.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 1e03e753238c07818a9b238b9264001cd3223528e5d18e4316eb88be14175135
- source: pytorch-torchtitan
  path: torchtitan/training_engine.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 2ffe06874d3a03ccc91d407f1bc91d5f2beaa9c746738dd3a3646f1c800a798f
- source: pytorch-torchtitan
  path: torchtitan/components/optim/optim.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: b93bb590ff7c7eec2d1bd9c2668ad668bf3bee1e944fbe6b0e0415b2474e154b
- source: pytorch-torchtitan
  path: torchtitan/components/optim/optimizer.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 6c7d17ccb890fca4c6e39df353ea1fff160e04d31a25e909a7e26bc8c29d1b35
- source: pytorch-torchtitan
  path: torchtitan/components/optim/BF16_OPTIMIZER_STATES.md
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 70caaed9c8fe066019fa8404dc2d3827582e865ecc3fb7f6a7459b751d71e4cb
- source: pytorch-torchtitan
  path: torchtitan/distributed/fsdp.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: ae80b4bd15521159e1041142726e9717c3d952399b273889e5fca11caa221e81
- source: pytorch-torchtitan
  path: torchtitan/rl/BITWISE_PARITY.md
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 830da7e6052e07ab5a9cc302436dc1ece1d97955a4fa28b66ec8e9833e2f3ac7
- source: pytorch-torchtitan
  path: torchtitan/config/configs.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 3465866709813651cc91114c4a006a5cc3c05d6069e9f04200e68d10c91c3659
- source: pytorch-torchtitan
  path: tests/unit_tests/cpu/test_trainer.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: b9681edfc274190ede7dcbba70a8bc82b814b51d4facf3618feb3c6961e0891d
- source: pytorch-torchtitan
  path: tests/unit_tests/gpu/models/common/test_linear_inplace_wgrad_accum.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 999896227598f0af578966cb1b968f34a45e8b25dadd16568d26055a1600c35e
- source: pytorch-torchtitan
  path: torchtitan/models/base/module.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 68d6ed42a6b0b95baba44774bb119123ffbe7c63217248b60e5a479ab4ed7e5f
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/base.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 2bd520490169c93d8c4a3d1a70054a96ffb1082db67cab68f007d21a242ba38d
- source: pytorch-torchtitan
  path: torchtitan/rl/trainer/trainer.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: f52d1d78a769b06bc511dc638486626592d0f0bdbd249d14a2f8df4107d0c3b3
- source: pytorch-torchtitan
  path: torchtitan/distributed/utils.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 11910a1dcf3c54cec3896998e21222ae4c3053901fdaf6d89670dd722108da7f
- source: pytorch-torchtitan
  path: torchtitan/config/configs.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: b35c74c3921b51c651f6f20633d2f38293f5b02d1d45af7b155bd285054a7207
- source: pytorch-torchtitan
  path: torchtitan/models/base/module.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 3b275b99acbcfbf8ea2990560d612567fef4b565908a82c4bd177b021e7a7f24
- source: pytorch-torchtitan
  path: torchtitan/distributed/fsdp.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: a66e3d1d82ed1c792bcfa2b3070f36bcb2f97cb809e1d1c8e5b213768232744d
- source: pytorch-torchtitan
  path: torchtitan/models/base/model.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 0ecf77477c71fd9ec70d5726e0e7b3f75bf233518d4fdd3cecf24fcd80dcb016
- source: pytorch-torchtitan
  path: torchtitan/models/common/flops.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 08ea0e0c3fd760f355a1c139b73c1da04f5bc6d3922af233014799f3cdb1192f
- source: pytorch-torchtitan
  path: torchtitan/training_engine.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: ecbe72af3cdf4eba9d8093eb07c6178b2046063e87e574ed0d43f5861ab982ab
- source: pytorch-torchtitan
  path: torchtitan/trainer.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: dea5f4c0c83494e39ca87bfc93b07e125f57b6df31af9802d5fb429cc8d5b011
- source: pytorch-torchtitan
  path: torchtitan/components/validator.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 078a75df30d9eda1ff5bb5ca08b8ce6e1b46235decfaa2f7a04d8a323057a120
- source: pytorch-torchtitan
  path: torchtitan/components/optim/optim.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 30a1535bf4b634d2ed78ed6d57494fcce796322ab15be68e90c3ad22ea5bbf54
- source: pytorch-torchtitan
  path: tests/unit_tests/cpu/test_trainer.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 7321283e603f94e5a9df8788a9f4f11d7ed83904aa2054c816e9cddef60bc9be
- source: pytorch-torchtitan
  path: torchtitan/trainer.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: d0fe3be3b5e7f432dff8752c4ff3d50e5a4a9f0cda31b803dac93d53babf05ab
- source: pytorch-torchtitan
  path: torchtitan/components/optim/optim.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: c84fb4b9ca25885922c27c00d76268a71bce02f07dc9aecd9a8014e5e33b9a1d
pr_sources:
- pr-pytorch--torchtitan-5250
- pr-pytorch--torchtitan-5137
---
# TorchTitan 训练循环、有效 token、优化器与数值诊断


## CP loss 聚合与存储策略的梯度裁剪

`global_max_loss` 先沿 CP 组求和得到 DP-local loss，再按有效 token 归一化并在 DP 组取最大值。读旧报表时确认是否使用同一归约口径，不能直接比较名字相同的列。优化器的 clip 委托实际 `storage_sharding` 策略，并解析稀疏专家的 mesh。改变布局或策略后重新核对 grad norm、更新幅度与阶段 loss，保持同一阈值与有效 batch。

[torchtitan/trainer.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/trainer.py) [torchtitan/components/optim/optim.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/components/optim/optim.py)

本节按开发主线 `b7708a62` 的固定字节解释，未执行训练或目标设备验收。既有章节的实现和数据仍以各自固定版本为准。

## 调用链与职责

`train.main` 加载 Config 并构建 Trainer；监督训练由 `Trainer.train` 进行 checkpoint 加载、逐步训练、保存、验证与 profiler 推进。`Trainer.train_step` 组织 microbatch groups 和有效 token，调用 `TrainingEngine.forward_backward`，然后 `optim_step`，最后计算日志指标。`TrainingEngine` 统一模型/优化器/状态接口，RL 在另一个循环里复用它。

因此 loss 错误可能来自数据与 token 分母，吞吐下降可能来自 checkpoint/validation，梯度丢失可能来自 graph 或原地累积。只比较模型 forward 不足以解释整个训练步骤。

## 精度配置与受保护参数

根 `PrecisionConfig.dtype` 默认 FP32，描述参数/梯度/优化器状态的基础 dtype；`param_dtype` 默认 BF16，供 FSDP mixed precision 或适用的 autocast 使用；`reduce_dtype` 默认 FP32，适用范围由实际 FSDP 路径决定。BF16 optimizer moments 是另一项实现选择，不能由根字段推断每个状态 tensor 的最终 dtype。

`Module.Config.preserve_dtype_params` 指定本模块自己的参数名，构造时拒绝未知名；`named_preserve_dtype_params()` 在使用时查实际参数。FSDP mixed-precision policy、checkpoint export 和 RL transfer 分别消费它，保留比目标更宽的参数精度。不能只在模型初始化保留 FP32，而在导出/同步时又悄悄降精度。

## Token 预算与归一化

令每 DP rank 的 microbatch token 预算为 `Tmicro`，PP microbatch 数为 `Npp`，DP degree 为 `Ddp`，则一个 accumulation 单元对应 `Tmicro × Npp × Ddp` 的配置 token 预算。`num_tokens_per_train_step` 必须与该单位相容，Trainer 由它计算梯度累积次数；实际参与 loss 的 token 还要扣除 mask/padding。

`loss_token_counts` 与 MoE `routing_token_counts` 分开统计。Trainer 汇总有效 loss token，再给引擎计算对应缩放；日志以 token 加权归约，不应变成各 rank 平均 loss 的简单平均。该实现把 FSDP gradient divide factor 设为 1，以配合显式 loss 归一化；移植时再除一次 DP 会改变梯度。

检查顺序：同输入和 mask → 每 rank token 数 → 全局有效分母 → microbatch/累积/CP 分配 → loss reduction → 反向缩放 → optimizer update。SFT、变长或 RL 场景尤其不能仅检查最终一个 loss 标量。

## 优化器步骤与状态

`Optim` 负责 clip grad norm、跨域非有限检查、参数更新与 scheduler。当前更新前要求 loss 和 grad norm 为有限值；遇到 NaN/Inf 应保留第一个异常的层、rank、输入和状态，不能靠把日志中的 NaN 隐去或扩大容差继续。

核对参数 pattern 的归属、foreach/fused 实际分发、Muon 与 AdamW 的职责、step 计数、LR、weight decay、累积和 zero_grad。graph replay、原地 WGRAD 或分离 dInput/dWeight 的 PP schedule 都会影响 `.grad` 的所有权；见 [WGRAD 案例](../cases/inplace-wgrad-accumulation.md)。

BF16 optimizer states 将 Adam/AdamW moment 与模型计算精度解耦：参数/主权重、前向计算、通信归约、moment dtype 分别记录。官方方案要求匹配的 fused optimizer，通过 hook 创建/恢复 BF16 moments；加载时仍可能出现临时 FP32 峰值。它不意味着所有 optimizer 都能直接改成 BF16 状态。

## 优化后的精度验证

1. 固定源码、依赖、配置、初始权重、数据及 RNG，先确认参考本身稳定。
2. 检查局部前向、输入梯度、权重梯度；低精度融合应对照同 dtype 实现，必要时追加高精度 oracle。不要把高精度更近直接当作与原训练相同。
3. 检查一次 optimizer update 后参数与状态，再验证多 microbatch、多个 DP/TP/CP/EP/PP 组合的真实通信。
4. 采用短回归筛查和阶段性 loss/质量验证；不为每次低风险局部修改重复长训，但归约次序、优化器、量化或数据语义改变不能仅用几步无 NaN 放行。
5. 没有 NVIDIA 对照时，使用同 HCU 环境保守实现/关闭融合前的固定基线、逐层 tensor 与状态比较；有对照时还需同模型、同数据、同训练语义，不能把不同引擎默认差异归咎于硬件。

源代码、上游 golden、作者在某 GPU 的测试与本任务 HCU 验证分别记录。修改 golden 必须有机制解释和证据，不为通过测试直接接受更大的误差。

## 常见定位入口

| 现象 | 优先核查 |
| --- | --- |
| DP/packing 一变 loss 就变 | 有效 token 分母、mask、重复缩放、数据顺序 |
| 首步一致，累积后偏离 | WGRAD 舍入位置、zero_grad、累积次数、dropout/recompute RNG |
| loss 正常但参数不动 | `.grad` 是否丢失、optimizer pattern、graph replay、有限检查 |
| checkpoint 恢复后突变 | optimizer/scheduler/step/RNG/数据游标，以及导出是否 model-only |
| RL trainer/generator logprob 不同 | policy 版本、TP/attention/序列布局、计算 dtype、采样与批次不变性 |

工作流中的 HCU Probe、阶段 loss 及上层精度诊断见 [模型精度排查](../../../../../../docs/practices/model-accuracy-diagnosis.md)。

## PP loss 接口与首轮状态

`ForwardBackwardResult.loss_metrics` 当前按 `[microbatch group][microbatch]` 嵌套；PP为每个 microbatch 单独传 loss kwargs（如advantages）与 metrics dict，非最后stage没有有效 loss metrics。pipeline 元数据初始化可能先调用一次 loss，wrapper对目标 metrics执行clear/update，不能把探测调用再累计进正式日志。自定义 loss/监控消费者若仍按每组一个dict读取会混淆统计。

全局 routing-token counts 在 `preprocess_inputs` 中传入模型，不再依赖引擎事后修改特定 kwargs；loss-token 与 routing-token 分母仍分别计算。惰性预处理把每组输入/掩码临近前后向才物化，不能据此重算或改变全局分母。

首个 WGRAD 也有精度变化：有更宽的 `weight.grad_dtype` 时，当前 Linear 直接让 GEMM输出该 dtype，跳过先舍入到 BF16再由autograd转FP32；`test_first_wgrad_is_produced_in_grad_dtype` 单独检查这一点。历史PR的首步bitwise结论不能覆盖这次变化，详见[案例](../cases/inplace-wgrad-accumulation.md)。

当前非 XPU 的新 `Optim` 实例第一次 `step()` 在更新图外通过当前 `device_module` 等待已初始化设备工作，再释放未使用的缓存；CPU 模型不会因此初始化尚未使用的 CUDA/XPU context，为NCCL外部分配让出空间；恢复到非零step也执行。它不释放live tensor/Graph pool、不减小通信buffer，也不能解决此前forward/backward或后续分配失败；性能基线应把这次首轮等待单列。

## Clip 接口与 DistMuon 通信的独立约束

`Optim.Config.gradient_clipper` 可替换 optimizer-owned clip 实现；默认调用 `dist_utils.clip_grad_norm_(foreach=True, pp_mesh=...)`。返回值必须是每 rank 等价的、裁剪前全局 L2 norm 的本地零维 tensor，保留 NaN/Inf，不能被改写为 clip coefficient 或 scratch。有限值检查和参数更新仍消费该返回值；scheduler/EMA 在捕获的 update 之外推进。

`DistMuon.Config.ns_device="accelerator"` 只将 Newton–Schulz 矩阵计算临时搬到当前加速器；host-offload 参数、momentum、梯度和 rank exchange 仍留在原存储位置。`max_nccl_ctas_for_comms<=0` 默认关闭；正值为匹配 bucket 的 shard mesh 建资源独立的 NCCL child communicator，不改变 FSDP 原 communicator，但新增固定 workspace，较少 CTA 也可能降低带宽。非 NCCL 拒绝、fake 仅警告，不能以 fake 检查证明节省真实通信内存；HCU/RCCL 适用性需单独验证。

## 固定证据与使用边界

本页保留官方 `485c065cb248863bf2e2c65588becd6d7a8bcf83` 的固定历史证据；2026-11-18 新实现按 `361ae5df6280e578614026b206d801d6ea1baf98` 逐项复核，见本页增量。完成选定调用链与教程阅读；本轮没有安装或运行 TorchTitan，未在 HCU 验证。上游报告的测试与性能不等于本工程实测。

- [torchtitan/trainer.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/trainer.py)
- [torchtitan/training_engine.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/training_engine.py)
- [torchtitan/components/optim/optim.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/components/optim/optim.py)
- [torchtitan/components/optim/optimizer.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/components/optim/optimizer.py)
- [torchtitan/components/optim/BF16_OPTIMIZER_STATES.md](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/components/optim/BF16_OPTIMIZER_STATES.md)
- [torchtitan/distributed/fsdp.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/distributed/fsdp.py)
- [torchtitan/rl/BITWISE_PARITY.md](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/rl/BITWISE_PARITY.md)

- [PR #5250：描述、review、评论及 diff](../../upstream/prs/pytorch--torchtitan/PR-5250.md)
- [PR #5137：描述、review、评论及 diff](../../upstream/prs/pytorch--torchtitan/PR-5137.md)

## 本次补充的实现与测试依据

- [torchtitan/config/configs.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/config/configs.py)
- [tests/unit_tests/cpu/test_trainer.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/tests/unit_tests/cpu/test_trainer.py)
- [tests/unit_tests/gpu/models/common/test_linear_inplace_wgrad_accum.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/tests/unit_tests/gpu/models/common/test_linear_inplace_wgrad_accum.py)

- [torchtitan/models/base/module.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/models/base/module.py)

- [torchtitan/components/checkpointer/base.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/components/checkpointer/base.py)

- [torchtitan/rl/trainer/trainer.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/rl/trainer/trainer.py)

- [torchtitan/distributed/utils.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/distributed/utils.py)


## 2026-11-18 固定主线复核

按 `361ae5df6280e578614026b206d801d6ea1baf98` 的实际消费者和来源测试设计复核：

根精度现在拒绝基础 `dtype="bfloat16"` 却要求 `param_dtype="float32"` 的组合。meta-built 模型的冻结参数在 FSDP 记录 dtype 前用较窄 param dtype 存储，受保护参数保持自身精度；tied 参数身份和 tensor-subclass 内部存储通过 swap 保留。`Module._apply` 对已物化 buffer 禁止改变 dtype，但失败前的参数/子模块可能已转换，失败后应从固定配置重建，不能假定自动回滚。直接赋值/加载也不获得恢复 canonical dtype 的保证。

模型接口改为 `get_parameter_counts` 与 `build_flops_estimator`。预处理按原始 CPU microbatch 输入计算全逻辑模型 FLOPs，位于 capture/replay 与 SDC 重放之外；graphable 内部函数只返回 `LossAndMetrics`，外层才附加 `ForwardBackwardResult.num_flops`。该值未按 TP/PP/EP 分片，CP rank 相同，Trainer 仅在 DP mesh 平均，不能再用旧静态 `num_flops_per_token` 或乘一次 CP。当前 decoder attention 仍用配置 seq_len 而非 packed document 的逐条长度，估计也不计重算、elementwise 和 causal sparsity；不能替代 profiler 的实际设备工作量。

训练和 validation 现通过 `combine_loss_metrics` 按各 key 的 sum/max 合并 microbatch 和 loss mesh，PP 只由持有末 stage 的 rank 产出。validation 的 sum 类指标再按全局有效 token 归一化，graph 输出 clone 后才累计。核对反传分母、日志归约和指标含义，不能把每个 metric 都解释为微批均值。首次 `Optim.step` 的同步/empty_cache 现在明确跳过 XPU，其余实际设备路径仍按源码执行；旧“每设备一律执行”结论不再适用。

固定入口：[torchtitan/config/configs.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/config/configs.py)；[torchtitan/models/base/module.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/models/base/module.py)；[torchtitan/distributed/fsdp.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/distributed/fsdp.py)。本次未安装或运行上游测试/训练，没有 HCU 设备实测结论。
