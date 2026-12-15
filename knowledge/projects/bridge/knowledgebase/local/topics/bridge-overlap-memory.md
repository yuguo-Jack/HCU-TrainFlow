---
id: official-megatron-wiki/topics/bridge-overlap-memory
title: Bridge：DP/TP/PP/CP/EP 重叠、Graph 与显存取舍
engine: bridge
kind: authored
stages:
- optimize
visibility: public
review_level: selected-source-reading
runtime_validated: false
reviewed_on: '2026-12-15'
coverage: fixed source delta and actual consumer review; historical pins retained; no HCU runtime validation
sources:
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/config.py
  commit: f90443a1d163094c20fe8b034b8b0a66a0eb5137
  sha256: e46a0819bb137f30731e481f664dd10fb2e10e24fd8c43e74ab37966c633c816
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/utils/optimizer_utils.py
  commit: f90443a1d163094c20fe8b034b8b0a66a0eb5137
  sha256: 5dbf9a4e052279345f612ed34303fb794a793615a4fb1ddde37ce4a1c4418621
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/config.py
  commit: 8dc14a3043e62f6ff3ca8b1f0834059164e4ede8
  sha256: 548aab613d803cb003d05b7b61f3ddd09a623ca62a49b56d44200556fa0e2c3c
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/train.py
  commit: 8dc14a3043e62f6ff3ca8b1f0834059164e4ede8
  sha256: 344bcbaf18d7e36f7fbf2ab398bf70e93d83414651ea8b1e3719244e85518f9d
- source: nvidia-nemo-megatron-bridge
  path: docs/training/communication-overlap.md
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: 859943b891cd2eefe537fe433c40e7a7ba0fcca702f6ecf44ccf1f9075e4ddde
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/comm_overlap.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: 820c5164aa255f53ae58e525fcf100001759b375f2d4e5f3f726510ba4a1bcee
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/config.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: deeafbdcdbb8738f7ca6d2e0190e159b542d6bc6e1fab919eca9d4f740e4bd93
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/train.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: 03f09f7ff1da6cc83f04ea9450280bf33adcd873ced83d50e7c35531910adddf
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/utils/optimizer_utils.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: 49210014dbe1df236cfa7b80c368222db033601f209ba0c75a2cf88fa4825da3
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/config.py
  commit: 11d8b349d2daff3523bb9655b04f4ad33a9e9ea9
  sha256: fca097a18062d74b23785fe30782d507df32bb1e89816112e377cb70b284a261
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/train.py
  commit: 11d8b349d2daff3523bb9655b04f4ad33a9e9ea9
  sha256: a438b252612cbe51cced1193f917333dc08cdae445f3c9497517d34ca7781638
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/pretrain.py
  commit: 11d8b349d2daff3523bb9655b04f4ad33a9e9ea9
  sha256: 6534422c772f10bb8927f3c13e981d40a7758c1d63b458cc5b8372cfa1190c3c
- source: nvidia-nemo-megatron-bridge
  path: docs/training/mixed-precision.md
  commit: c9451327102e19cffb8f7702425160e37e78c9d5
  sha256: 32a7625b412e442c85c627b5295c91543c5093a0b968d46026eac8cf35e5cd06
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/config.py
  commit: c9451327102e19cffb8f7702425160e37e78c9d5
  sha256: 3b8a25b41d23ed8dbbf9f8e4e3ffc71a4548088bffa69feadb875abd3e91ad28
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/train.py
  commit: c9451327102e19cffb8f7702425160e37e78c9d5
  sha256: bdcb3f49049629c74f0ad131f148f5658e2716ccfe7bfeb9b8378ab8f16fa9c9
retrieved_on: '2026-11-27'
---
# Bridge：DP/TP/PP/CP/EP 重叠、Graph 与显存取舍

## 布局字段与通信池适配

Bridge 的 `use_layer_wise_param_layout` 在新 MCore 中映射为 `False -> compact`、`True -> padded`，同时规范化 optimizer 配置。核对当前 MCore 字段与 builder/DDP 的实际参数，保留原布局的恢复能力。

`gtp_remat_nccl_ub_collectives` 可选 `ag`/`rs` 的非空子集，`None` 采用 MCore 默认。需要实际 `register_gtp_symm_pool` 接受 `collectives`，旧安装继续原默认路线，不能只凭 Bridge 新字段推定下层接口存在。

依据固定版本的[src/megatron/bridge/training/config.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/f90443a1d163094c20fe8b034b8b0a66a0eb5137/src/megatron/bridge/training/config.py)、[src/megatron/bridge/training/utils/optimizer_utils.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/f90443a1d163094c20fe8b034b8b0a66a0eb5137/src/megatron/bridge/training/utils/optimizer_utils.py)。未执行上游测试或目标硬件验证。下文旧版结论沿用各自固定证据。

## DSv4 fixed-THD 的 packing 入口

固定主线 `8dc14a30` 对 fixed-THD DSv4 单独校验。选择预先离线 pack 的 batch，要求 `enable_offline_packing=True`、`pad_to_max_length=True` 和 `offline_packing_specs.pad_cu_seqlens`，同时关闭在线 `enable_global_batch_packing`。选型时核对已用 provider 模式，验证 batch 形状、cu_seqlens、边界 mask 和有效 token 分母，再对比吞吐及 padding 代价。普通 THD、Energon 与其它在线 packing 仍按各自模式的条件检查。

## 从暴露瓶颈进入

communication overlap隐藏的是关键路径上尚未被计算覆盖的通信。多stream同时存在、通信总耗时大或flag已开都不能证明可获收益。先保留无overlap可信基线，观测真实TP/DP/PP/CP/EP组的代表rank，区分通信固有时长、rank不均和暴露等待。

## 不同并行域的调用与限制

`CommOverlapConfig`经setup传播model/DDP/optimizer字段，再由Core/TE执行。DP 的 grad reduce-scatter/param all-gather 依赖 Megatron DDP 和实际 optimizer 分布；新 `uses_distributed_optimizer` 同时识别普通 DistOpt 与 LayerWise，不能只读 DDP 的同名 bool。FSDP 自己的机制不能直接套。TP要求sequence parallel、TP>=2与受支持TE路径；PP依schedule/VPP的P2P；CP依chosen communication algorithm，不能统一叫“一个开关全开”。

EP的`overlap_moe_expert_parallel_comm`当前早期检查EP>1、experts>1、alltoall/flex、BF16/FP16与Torch>=2.6；PP>1需VPP。不能搭full recompute，相关method/num_layers和moe重算模块有限制；shared-expert overlap互斥，MTP层数也受条件限制。DeepEP/HybridEP走flex还需真实底层安装/版本和容量/同步条件。

`delay_wgrad_compute`依EP overlap，不是通用GEMM加速；graph、gradient reduction/accumulation、bias/shared expert和TE版本又有额外条件。正式开启前读当前`comm_overlap.py`全部validate/setup分支，而非凭参数名推断支持。MindSpeed共享专家策略不同，不能交叉套用。

当前 `11d8b349` 已删除 `dist.use_megatron_fsdp` 兼容字段；Megatron-FSDP 应读取 `cfg.ddp.use_megatron_fsdp`，Torch FSDP2 仍由 `cfg.dist.use_torch_fsdp2` 选择且与其互斥。不能让旧 dist 字段代替实际 DDP 选择。FSDP 梯度精度由 `megatron_fsdp_main_grads_dtype/grad_comm_dtype` 控制：两者未请求允许的 FP32 组合时，Bridge 清除普通 DDP 的 `grad_reduce_in_fp32`，并不把显式 dtype 升为 FP32。需要 FP32 累加就核对 main-grads 字段和真实 buffer；precision recipe 的旧 bool 不足为证。确定性仍交由固定 Core 的 `apply_determinism_to_args` 校验，不能把旧内嵌环境断言写成 HCU 模板。

`ConfigContainer` 在 recipe/runtime 修改后先 finalize optimizer，再为 Bridge 或直接 Core DDP config 应用精度策略并调用 Core.finalize；不再手工调用 Core.__post_init__。MFSDP V2 的普通 overlap/DistOpt 禁用条件仍在，但 Bridge 不再强写其 `data_parallel_sharding_strategy`，须检查选定 Core 的最终结果。该 Bridge 父锁与独立 Core 当前 HEAD 不同，不能跨版本拼接字段和默认值。

flex/ncclep 的 `apply_ncclep_one_gpu_per_rank` 必须在 CUDA 初始化前运行：按 LOCAL_RANK/SLURM_LOCALID 选择原可见列表中的设备，并让 trainer 选设备0；已经单设备可见时只设置 external mapping。非 ncclep、无 local rank、CUDA 已初始化或 rank 越界时不改列表，后两类告警。这是 NCCL EP 特定映射/主机开销路径，不能当 HCU 通用环境变量，也不能把源码中的 Grace/Blackwell 数字当本机实测。

## 精度配置优先级与实际消费

手工配置精度时，`model.fp8_recipe` 优先于 optimizer 的 recipe，优化器的 `reuse_grad_buf_for_mxfp8_param_ag`（含显式 False）覆盖 DDP 侧设置。Megatron FSDP 路径会在两处关闭该复用。保存展开后的配置、所用 FSDP/DistOpt 和模型分派再比较显存、过程 loss 及恢复。dynamic CP 的离线 packing 校验用实际 pack 后长度，训练 skip 的数据消费按有效 forward callable 确认。

[mixed-precision.md](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/c9451327102e19cffb8f7702425160e37e78c9d5/docs/training/mixed-precision.md) · [config.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/c9451327102e19cffb8f7702425160e37e78c9d5/src/megatron/bridge/training/config.py) · [train.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/c9451327102e19cffb8f7702425160e37e78c9d5/src/megatron/bridge/training/train.py)

## 内存与调度收益

更早发起通信/推迟wgrad可能增buffer、活动microbatch或state寿命，争用HBM/SM/网络。kernel稍慢可换来更快step，也可能本来通信已隐藏而只多付开销。重算/offload减少HBM又可能减少overlap窗口，要联看MB、VPP、rank负载和最坏rank的显存余量。

官方文档明确小EP/少microbatch可能持平或更慢；延迟wgrad相对overlap-only也不是保证提升。launch变量针对具体平台/dispatcher，不能把NV连接数或某一次HCU队列参数写成所有组合默认。

## 验证与归因

按通信域一次改可解释的候选，保存final flags、底层dispatcher/backend、模型shape和有效token。先验证输出/grad/optimizer、合法/非法配置，再比较热身后的相同wall-clock窗口、GPU空泡、暴露collective、buffer/显存与稳态step。重叠区域不相加，最快rank不作全局时间。

graph/capture/fallback分别检查；enable但自动禁用、共享buffer不匹配或库接口fallback必须报告。阶段loss放在局部数值可信且形成优化阶段成果后，不用频繁长训替代机制验证。

退出/重启按所有者清 graph。当前正常 `_delete_cuda_graphs` 同时接收 model 和 optimizer：先无同步清 optimizer-held grad-conversion/full graph 引用，再清实际创建的 TE graph、逐 model 的 CudaGraphManager runner 和 Core local graph。正常 local-runner 清理仍先 synchronize；失败/NVRx 路径只先做无同步的引用释放，不应改成等待所有 CUDA 工作，因为 peer 可能已在 collective 中失败。仅清 TE helper 或全局 wrapper 会漏掉 optimizer/model 各自持有的通信 buffer；代码入口存在仍需通过实际退出/重启验收。

## 排障、回退与维护

卡住查所有rank最后共同事件、组和collective顺序、资源不足/异常；内存风险查活动微批/新增buffer，数值偏差查梯度延迟/累加依赖。退回已验证的分域配置，再决定调参、框架调度、通算融合或底层库优化。修改Core/TE、dispatcher、overlap/graph约束时同步[总览](../overview/bridge.md)、provider和checkpoint专题，不以文档刷新替代实际版本检查。

2026-11-04 复核固定 `41af2dcf0dfd83c8933f588bb871b7f56dbd4368`：`OptimizerConfig.finalize` 已改为别名规范化→Core validate→finalize_optimizer_config。emerging optimizers 使用 LayerWise 分布；compact layout 默认不打开普通 DDP DistOpt 布局，shard-aligned layout 是另一个 opt-in。`CommOverlapConfig.setup` 为这类 optimizer 保留现有 bucket_size 与 overlap_grad_reduce，除非用户显式覆盖，DP=1 也可能因 CP 仍需归约。不能照搬 Adam/SGD preset 或由一个 flag 推算通信/显存。补采的 `normalize_optimizer_config` 将 `dist_` 前缀规范化，拒绝 Adam/SGD 走 LayerWise，并对 emerging optimizer 把普通分布请求转为 LayerWise、清除普通 DistOpt bool；另拒绝 overlap_param_gather_with_optimizer_step。LayerWise 要求 num_distributed_optimizer_instances=1，当前拒绝与 Megatron-FSDP / Torch-FSDP2 拼接；MegatronMIMO 另拒绝 overlap_param_gather 加 MXFP8 复用 grad buffer。现有 EP 早期约束与普通通信文档未变，仍由固定 Core 再校验，不构成已运行证明。

## 2026-11-18 固定消费者

- [src/megatron/bridge/training/config.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/11d8b349d2daff3523bb9655b04f4ad33a9e9ea9/src/megatron/bridge/training/config.py)
- [src/megatron/bridge/training/train.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/11d8b349d2daff3523bb9655b04f4ad33a9e9ea9/src/megatron/bridge/training/train.py)
- [src/megatron/bridge/training/pretrain.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/11d8b349d2daff3523bb9655b04f4ad33a9e9ea9/src/megatron/bridge/training/pretrain.py)

## 固定证据与复核范围

- [docs/training/communication-overlap.md](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/41af2dcf0dfd83c8933f588bb871b7f56dbd4368/docs/training/communication-overlap.md)
- [src/megatron/bridge/training/comm_overlap.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/41af2dcf0dfd83c8933f588bb871b7f56dbd4368/src/megatron/bridge/training/comm_overlap.py)
- [src/megatron/bridge/training/config.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/41af2dcf0dfd83c8933f588bb871b7f56dbd4368/src/megatron/bridge/training/config.py)
- [src/megatron/bridge/training/train.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/41af2dcf0dfd83c8933f588bb871b7f56dbd4368/src/megatron/bridge/training/train.py)

本页说明已阅读的官方源码、文档和机制。没有在 HCU 上执行这些上游测试；上游性能、发布状态与当前部署是否具备该能力应分别确认。更新时同时复核工程总览、相应专题、案例、调用方与依赖版本。
