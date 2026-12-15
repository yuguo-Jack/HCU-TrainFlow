---
id: official-torchtitan-wiki/parallelism-and-memory
title: TorchTitan 并行域、容量、重算与显存生命周期
engine: torchtitan
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-and-tutorial-reading
runtime_validated: false
reviewed_on: '2026-12-15'
retrieved_on: '2026-11-27'
coverage: Curated source chains and official evidence at a fixed main commit; not
  all models, backends or HCU runtime validated.
sources:
- source: pytorch-torchtitan
  path: torchtitan/distributed/ACTIVATION_REMAT.md
  commit: f432f8c575d40e7e90da2ff3fabb20dd8e58b5e9
  sha256: 90aa7b865ee9ad87d664ff99f8dba2bff0df73c855e85a1f88aa5c18a94a45ec
- source: pytorch-torchtitan
  path: torchtitan/distributed/activation_remat.py
  commit: f432f8c575d40e7e90da2ff3fabb20dd8e58b5e9
  sha256: 9c58881e62e521ee7c397b6250d04e0418e67559973cad14ea87372dcf1bb0e9
- source: pytorch-torchtitan
  path: torchtitan/distributed/pipeline_parallel.py
  commit: f432f8c575d40e7e90da2ff3fabb20dd8e58b5e9
  sha256: 0bd12c21b5799c529712bc740622da8b766ae6c81907d4fb9bfbde5e850767ee
- source: pytorch-torchtitan
  path: torchtitan/components/data/README.md
  commit: f432f8c575d40e7e90da2ff3fabb20dd8e58b5e9
  sha256: aec2c89772175be4cf30194fd3ffba8c5dcf532bbccdb02454818361a64df70b
- source: pytorch-torchtitan
  path: torchtitan/distributed/PARALLELISM_CONTEXT.md
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 7df6f250d92b8a4bf37557a330a571cd4273062fce08a2f3268abfce7ee58916
- source: pytorch-torchtitan
  path: torchtitan/distributed/parallelism_context.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 36d2ff85f47b79e42d1e69567c9a4466f4573340630a4b5b55479cadb85350f1
- source: pytorch-torchtitan
  path: torchtitan/config/parallelism.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 64e4a9d95288e2de09146dd99dd075760a74265f9e8c2384a36f0995d3546232
- source: pytorch-torchtitan
  path: torchtitan/distributed/fsdp.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: ae80b4bd15521159e1041142726e9717c3d952399b273889e5fca11caa221e81
- source: pytorch-torchtitan
  path: torchtitan/distributed/PIPELINE_PARALLEL.md
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: c7f4d13d05e0c858f586c431c643e8b5478f9145318e7fdc75fe6df79fded44e
- source: pytorch-torchtitan
  path: torchtitan/distributed/pipeline_parallel.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 21f503def70b1cb570be163729cacd4fd6c0ccb27d376c4ed1c15323495cb5bb
- source: pytorch-torchtitan
  path: torchtitan/distributed/REMAT.md
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 6693c808dafbc202f526f366fe25dd60dc03453966230be810f6907f7b84cff0
- source: pytorch-torchtitan
  path: torchtitan/distributed/activation_remat.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 4e935605e29f904ad5c5bef1036e265021f42c334a7a17c6d01083040dffc5a7
- source: pytorch-torchtitan
  path: torchtitan/config/README.md
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: e62e3776a4dd1c2179b3643d9e611f5a6f53fc972ac16de4588ee96a99a06b9b
- source: pytorch-torchtitan
  path: torchtitan/components/optim/ema.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 697ded5d011b65cb87b9a3c88a0fed9a215ddacad37a3a40d1a3c44fa0db95b0
- source: pytorch-torchtitan
  path: torchtitan/config/configs.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 3465866709813651cc91114c4a006a5cc3c05d6069e9f04200e68d10c91c3659
- source: pytorch-torchtitan
  path: tests/unit_tests/cpu/test_trainer.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: b9681edfc274190ede7dcbba70a8bc82b814b51d4facf3618feb3c6961e0891d
- source: pytorch-torchtitan
  path: torchtitan/models/base/module.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 68d6ed42a6b0b95baba44774bb119123ffbe7c63217248b60e5a479ab4ed7e5f
- source: pytorch-torchtitan
  path: torchtitan/distributed/fsdp_lifecycle.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 5b6f66b8bcc49a6a0cfadcaa670618a406580607fd5e15a677a9c50040a609b9
- source: pytorch-torchtitan
  path: torchtitan/models/common/moe/token_dispatcher.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 1565face09bffc7246f1d9ddc1a1304fe814ade500605df2f66517fd8a270dfa
- source: pytorch-torchtitan
  path: torchtitan/config/parallelism.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: ce39315121bbcedd38e584eea1d39d452f07db04a520cfd8c988aa7260329d8d
- source: pytorch-torchtitan
  path: torchtitan/distributed/fsdp.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: a66e3d1d82ed1c792bcfa2b3070f36bcb2f97cb809e1d1c8e5b213768232744d
- source: pytorch-torchtitan
  path: torchtitan/distributed/activation_remat.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 362ef9fe3fe98768aaeeff731bf75735ad85b69fb0a8797dbe211fc2e403421e
- source: pytorch-torchtitan
  path: torchtitan/distributed/ACTIVATION_REMAT.md
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: b885d1cde8dbed2d3d793cf897787ad39fcd1b74359a16e041fcbb626ce15f8d
- source: pytorch-torchtitan
  path: torchtitan/training_engine.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: ecbe72af3cdf4eba9d8093eb07c6178b2046063e87e574ed0d43f5861ab982ab
- source: pytorch-torchtitan
  path: torchtitan/distributed/parallelism_context.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 4d6cf3c45d7efb6d3da131ce1b29644ee6904fa057dc54fbce5823cad84dfac5
- source: pytorch-torchtitan
  path: torchtitan/rl/MODEL_STATE_DICT_TRANSPORT.md
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: c0a9a44177743c4f3acf3cfb803f0944f48b69174078bf777c5cd32171eed92b
- source: pytorch-torchtitan
  path: torchtitan/distributed/fsdp_lifecycle.py
  commit: f663a988b3ad5646d86a4a76db25e73fabb33909
  sha256: d688c5366541799d117ccdc47e3265a213ad5c6b8304d21cb129208e3375a617
- source: pytorch-torchtitan
  path: torchtitan/distributed/fsdp.py
  commit: f663a988b3ad5646d86a4a76db25e73fabb33909
  sha256: dfb15be4db62aebf5463d986be0e2bdd167aab8404da0fdc5b72612d014a7ff9
- source: pytorch-torchtitan
  path: torchtitan/distributed/ACTIVATION_REMAT.md
  commit: f663a988b3ad5646d86a4a76db25e73fabb33909
  sha256: 4ab1d9437f6df658009ff6680b82bba0a12647da391b2e38b373bc6c965d8906
- source: pytorch-torchtitan
  path: torchtitan/training_engine.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: 4095cf0b4124f0080377de966eb324924ebb213be60d5544dc5a2327a1d73b89
- source: pytorch-torchtitan
  path: torchtitan/distributed/activation_remat.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: 61c4aa70ae9cc387d03de82bae093d396314ebe353b9a1b587a3d77ef675b2ac
- source: pytorch-torchtitan
  path: torchtitan/distributed/ACTIVATION_REMAT.md
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: 5774434db23b4e48f4b083039d282fe7e1209b24c662bf8abcdc047cea3879f5
pr_sources:
- pr-pytorch--torchtitan-5101
- pr-pytorch--torchtitan-5280
- pr-pytorch--torchtitan-5266
---
# TorchTitan 并行域、容量、重算与显存生命周期


## storage_sharding 与激活存储的消费边界

CPU offload 与梯度推迟规约从 `parallelism.storage_sharding` 读取。CPU offload 在此版本仍有 TP/CP 约束，最重 rank 的参数、梯度、激活和 staging 一起计入峰值。ActivationStore 取代仅卸载的旧入口，remat 的 block override 可覆盖卸载与量化策略；单个 storage 被选定区域与区域外同时保存时，量化路径会拒绝。保持模型语义，分别验证卸载、量化、重算及其组合。

[torchtitan/training_engine.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/training_engine.py) [torchtitan/distributed/activation_remat.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/distributed/activation_remat.py) [torchtitan/distributed/ACTIVATION_REMAT.md](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/distributed/ACTIVATION_REMAT.md)

本节按开发主线 `b7708a62` 的固定字节解释，未执行训练或目标设备验收。既有章节的实现和数据仍以各自固定版本为准。

## 按模块重算与梯度同步粒度

固定主线 `f432f8c5` 允许按模块名称应用 activation remat policy。PP 分 stage 后每段只看本地模块，未匹配到配置名可能属于其它 stage，需核对实际生效位置。输入或 view 生命周期与各 stage 的 FSDP 挂钩仍需要看 profiler 及 allocated/reserved 峰值。

Local balancing 只重排一个窗口内的 microbatch。默认每 microbatch 同步的 FSDP 可以用它减小等待，PP 或 `defer_fsdp_gradient_reduction` 令同步缩到多 microbatch 的 step 时，决定负载的是每 rank 的 step 总量。GlobalBalancer 按 microbatch 槽位平衡也可能在 PP 中增加空泡。切换配置后按 step 验收 token、loss 与 rank 尾部耗时。

## 正确计算卡数与 EP

标准 dense mesh 满足：

```text
world_size = pp × dp_replicate × dp_shard × cp × tp
dp = dp_replicate × dp_shard
edp_shard = dp_shard × cp × tp / ep
```

EP 是同一组设备上的 sparse mesh 重解释，**不能再额外乘到 dense world_size 上**。EP 必须满足相应可整除约束；`dp_shard=-1` 可由剩余规模推导。dense 与 sparse 参数/梯度走不同 mesh，通信分析要用保存的真实 group 成员，而不是按连续 rank 猜测。

模型布局由构造时的 ParallelismConfig 决定。改 CP/EP 后需要重新调用模型构造器，不能只替换 Trainer 上的并行字段。更换并行还要检查 batch/token 预算、优化器布局、attention 和 expert shard 条件。

## 容量评估与调参顺序

先统计参数/梯度/优化器常驻、激活与保存张量、FSDP gather、MoE/通信 scratch、graph pool、数据与 checkpoint 暂存的峰值，再测最差 rank 的 headroom。不能仅用参数量估显存，也不能把 allocatable HBM 全部占满视作合理方案。

1. 固定模型语义与 global token 预算，用真实短跑校准容量；可放下全参时优先全参，不先习惯性缩维。
2. 用 DP shard/replicate、TP/CP/EP/PP 匹配节点与互联；增加分片通常省常驻内存但增加通信、重算或调度开销。
3. 在不改变有效 batch 语义下调 microbatch 与 accumulation，观察 GEMM 形状、CPU 调度、PP bubble 与显存峰值。
4. 分别试 reshard、预取、AC、offload 等候选；记录峰值发生在哪个阶段，而不是只比稳态平均 memory。
5. 稳定后继续扩 DP 域；记录吞吐缩放、并行负载、阶段 loss 和 checkpoint/recovery，不能把更多卡本身当作优化通过。

## FSDP2 与 HSDP

FSDP2 以 DTensor 管理分片，配合 meta 初始化后物化，保留参数 FQN。`reshard_after_forward=True` 可降低驻留，但 backward 需要重新 gather；False 则可能跨微批复用权重，代价是更高显存。HSDP 分片域和复制域的梯度通信不同，梯度累积时 replica all-reduce 的时机要核对。

CP 并不意味着每个子模块都按 CP 同样处理。视觉等 CP-invariant 参数可能排除 CP shard 轴；把所有子模块统一切分会造成布局、精度或多余通信问题。混合模型应对照当前 `resolve_fsdp_mesh` / sparse mesh 和测试。

PR #5266 的上游实验也提醒：视觉编码器减少 FSDP 通信后，指定 CP2/CP4 测试的整段 step 仍变慢，峰值显存增加，部分 BF16 归约/clip 数值发生变化；作者未验证完整训练收敛。不能把“通信量减少”摘要成“训练更快且精度不变”。

## PP：驻留、提前 unshard 与在途发送

`pp_max_unsharded_active_stages` 控制可同时保持 unsharded 的 stage 数；`pp_num_unshard_lookahead_factor` 控制何时提前准备后续 stage。后者主要改变通信发起时刻，不代表减少 collective 次数。auto/full 或逐 PP rank 的值应结合 schedule、链路和 headroom 测量。

`pipeline_parallel_max_outstanding_sends` 控制多 stage 调度中的在途发送 action 数，单位不是字节或 microbatch。提前 wait 可降低通信暂存峰值，也可能减少 overlap；必须验证依赖顺序和真实 step time。稳定 ModuleDict/FQN 有利于不同 PP 分割的 checkpoint 对齐；seed checkpoint 可用于跨并行基线，但创建它也受真实容量约束。

## 区域重算：省什么、重新算什么

当前 `torch_remat` 路径按带名称的 region 而非旧的逐 op 开关组织：

- `FullActivationRematConfig` 选择全量重算策略，但仍保留模型以 `recompute=False` 标记的区域，不能理解为所有状态都可重复执行。
- `ActivationRematConfig` 用 save/recompute pattern 控制；recompute pattern 优先。它直接 `apply(model)`，不再 `Config.build()`。模型实际标记了哪些 region，应使用 trace 核实，拼错或未匹配 pattern 不能算策略生效。
- `DefaultActivationRematConfig` 当前保存主要region并重算 `*routed_experts.w13.*`，减少大激活保留；默认pattern可随上游测量变化，需要固定策略时显式列出 `ActivationRematConfig` 的pattern。没有声明region的模型仍会全量重算。
- routing 决策、统计状态、dropout RNG、跨 region 的 view/消费者和通信 replay 均有边界。重复执行有副作用的区域可能改变路由或计数；DeepEP 重算还需确定性排序/通信一致性。

重算是显存、额外 FLOPs 与通信的交换。上限建模时包含实际重算和量化开销；比较 loss、吞吐及峰值，保留能回到原 recipe 的开关。

## 新配置与惰性物化的容量边界

`activation_remat=None` 禁用该策略；当前 dataclass的 `preserve_rng_state` 和 `debug` 必须为False，随机状态通过明确的 RecomputeStateHook管理。saved-tensor offload hook 现在由 `config.apply(model, saved_tensors_hooks=...)` 按block/FQN提供，而非继承旧RegionAC。hook看到checkpoint输入与保存region等不同类型，不能在仍需被forward读取时破坏原张量；该hook组合还受torch_remat编译限制。

`preprocess_microbatch_groups_lazily` 避免一步开始就把所有group搬入设备和构造掩码；PP中每组包含本schedule step的所有microbatch。它要求关闭CUDA graphs且无SDC replay；pageable输入和varlen host同步可能增加等待，收益取决于输入和实际重叠，不能把注释中的某个H100百分比写成通用结论。全局token分母保持原步的值。

当前常见 decoder 将 MoE 挂在 `feed_forward`；FSDP 扫描 block 的真实直接子模块并按 MoE/DistMoE 类型判断稀疏路径，避免把固定字段名当作所有模型的契约；symm-mem dense scope、expert参数和prefetch必须核对新模块树。EMA DTensor初始化新增显式global shape/stride，局部分片的empty_like大小不能替代全局元数据。

## FSDP policy 与 partial backward 的状态边界

当前 FSDP policy 在 `fully_shard` 前收集 `named_preserve_dtype_params()` 的参数身份，对这些参数使用自身 dtype 与目标 dtype 的 promote 结果。embedding-only shard unit 可跳过 backward unshard，但必须确实全部由 embedding 参数构成；混入 norm 等需要权重的模块不能沿用该优化。

`fsdp_lifecycle.fsdp_partial_backwards` 保存并恢复各 group 的 post-forward mesh、reshard、reduce 与 HSDP all-reduce policy；有外层 backward 或手工 finalization 时保留未归约梯度和预取状态，不能用一次 public sync setter 覆盖独立 HSDP policy。PP metadata inference 结束还对 FSDP stage 注册 `reset_iter_state` 清理。评估 chunked loss、split backward 与 Graph 组合时同时检查参数驻留、输出 hooks、归约次数和异常后的 finally 恢复。

HybridEP 的 dispatch/combine 仍按其 `ep_communication` policy 与 forward handle 配对；DeepEP 当前只有 dispatch 按该策略重放，combine 强制保留，不再一起重放。DeepEP replay 需要确定性排序，HybridEP 依赖 prefix scans 顺序。保存/重放影响通信次数与生命周期，连同 score、padding、梯度与专家顺序验收；Dist-MoE 的 dtype/硬件门禁另行保留。

## 固定证据与使用边界

本页保留官方 `485c065cb248863bf2e2c65588becd6d7a8bcf83` 的固定历史证据；2026-11-18 新实现按 `361ae5df6280e578614026b206d801d6ea1baf98` 逐项复核，见本页增量。完成选定调用链与教程阅读；本轮没有安装或运行 TorchTitan，未在 HCU 验证。上游报告的测试与性能不等于本工程实测。

- [torchtitan/distributed/PARALLELISM_CONTEXT.md](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/distributed/PARALLELISM_CONTEXT.md)
- [torchtitan/distributed/parallelism_context.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/distributed/parallelism_context.py)
- [torchtitan/config/parallelism.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/config/parallelism.py)
- [torchtitan/distributed/fsdp.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/distributed/fsdp.py)
- [torchtitan/distributed/PIPELINE_PARALLEL.md](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/distributed/PIPELINE_PARALLEL.md)
- [torchtitan/distributed/pipeline_parallel.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/distributed/pipeline_parallel.py)
- [torchtitan/distributed/REMAT.md](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/distributed/REMAT.md)
- [torchtitan/distributed/activation_remat.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/distributed/activation_remat.py)
- [torchtitan/config/README.md](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/config/README.md)

- [PR #5101：描述、review、评论及 diff](../../upstream/prs/pytorch--torchtitan/PR-5101.md)
- [PR #5280：描述、review、评论及 diff](../../upstream/prs/pytorch--torchtitan/PR-5280.md)
- [PR #5266：描述、review、评论及 diff](../../upstream/prs/pytorch--torchtitan/PR-5266.md)

## 当前主线补充：EMA offload 初始化也有峰值

[PR #5282](https://github.com/pytorch/torchtitan/pull/5282) 改变 CPU-offloaded EMA 的创建位置：`_EMAParamOptimizer(..., offload_to_cpu=True)` 直接对 local shard 在 pinned CPU storage 建副本，避免先完整 clone 到 GPU 再搬到 CPU 的初始化峰值。参数与匹配 buffer 都传入同一配置；普通非 offload 路径继续 clone。

`EMA._materialize_dtensor` 在保存/加载时按当前活跃参数的 sharding spec 重建 DTensor，用于 DCP 重分片；不能缓存旧 world size 的 spec。CPU offload 仍有 pinned host 内存、DMA、更新/保存同步和临时 GPU staging 的代价。容量评估需要分别看初始化、稳态 step、EMA更新与保存恢复峰值，而不是只看几个稳定 step 的 allocated。

验证应覆盖 offload 开关、参数和 buffers、多步 EMA 数值、checkpoint round trip 以及并行规模变化；本页仅审查当前源码，没有执行该测试矩阵。不要用这个实现去推断所有 optimizer state 都自动采用同一 offload 策略。

- [torchtitan/components/optim/ema.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/components/optim/ema.py)

## 本次补充的实现与测试依据

- [torchtitan/config/configs.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/config/configs.py)
- [tests/unit_tests/cpu/test_trainer.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/tests/unit_tests/cpu/test_trainer.py)

- [torchtitan/models/base/module.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/models/base/module.py)

- [torchtitan/distributed/fsdp_lifecycle.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/distributed/fsdp_lifecycle.py)

- [torchtitan/models/common/moe/token_dispatcher.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/models/common/moe/token_dispatcher.py)


## 2026-11-18 固定主线复核

按 `361ae5df6280e578614026b206d801d6ea1baf98` 的实际消费者和来源测试设计复核：

`parallelism.fsdp_unshard_in_current_stream=False` 为默认。开启后 pre-forward/pre-backward gather 在计算 stream 的内存池分配，目标是减少跨 stream 碎片；通过显式 prefetch 仍可提前发通信，但 copy-in/dtype cast 不再与计算重叠。支持前提是 `tok_embeddings → layers → norm/lm_head` 的 decoder 链；MTP、多模态 encoder 与 Flux 被明确拒绝。需要比较峰值、copy/cast、prefetch 与整步时间，不将同 stream 推导为无通信或通用更快。

remat 新增 `BlockRematOverride`，按原模型的精确 `layers.<id>` 或 `<encoder>.layers.<id>` 选择，PP 仍保留全局 layer ID。字段 None 继承基策略，设置则替换；recompute pattern 仍优先，重复 block 拒绝，未命中实际模型却可能静默忽略。固定 Full/Default 预设拒绝覆盖，定制须使用 `ActivationRematConfig` 并检查实际 trace，不能只证明配置解析成功。文档已迁到 `ACTIVATION_REMAT.md`。

较窄 dtype 的冻结参数可减少真实驻留，前提是不在 preserve_dtype 集且在 FSDP 前转换；它不能推广为所有参数或 optimizer state 都减少。NUMA binding 上移到 TrainingEngine 设置设备后、FSDP/pinned batch/EMA 分配前。新 RL 默认又引入 trainer pinned staging，与 generator prefetch、KV、逐组临时 storage 分开计量，见[同步案例](../cases/rl-weight-sync-memory.md)。size-1/inactive mesh 现在使用 fake backend，不能把这些无 collective 轴的通过当真实扩展证据。

固定入口：[torchtitan/config/parallelism.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/config/parallelism.py)；[torchtitan/distributed/fsdp.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/distributed/fsdp.py)；[torchtitan/distributed/activation_remat.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/distributed/activation_remat.py)。本次未安装或运行上游测试/训练，没有 HCU 设备实测结论。

## 分段反向与重新分片

部分反向复用已收集的权重时，FSDP 生命周期先保留指定模块的 unsharded 状态，按最后一次 forward/相关 hook 恢复原 reshard 策略。核对 partial backward 顺序、单独的 dense/expert mesh、显存驻留和异常退出后的策略恢复，再用真实梯度与全步时间判断收益。

[fsdp_lifecycle.py](https://github.com/pytorch/torchtitan/blob/f663a988b3ad5646d86a4a76db25e73fabb33909/torchtitan/distributed/fsdp_lifecycle.py) · [fsdp.py](https://github.com/pytorch/torchtitan/blob/f663a988b3ad5646d86a4a76db25e73fabb33909/torchtitan/distributed/fsdp.py) · [ACTIVATION_REMAT.md](https://github.com/pytorch/torchtitan/blob/f663a988b3ad5646d86a4a76db25e73fabb33909/torchtitan/distributed/ACTIVATION_REMAT.md)
