---
id: official-megatron-wiki/topics/bridge-checkpoint-recovery
title: Bridge：完整恢复、数据位置与容错所有权
engine: bridge
kind: authored
stages:
- fault-tolerance
- optimize
visibility: public
review_level: selected-source-reading
runtime_validated: false
reviewed_on: '2026-12-15'
coverage: fixed source delta and actual consumer review; historical pins retained; no HCU runtime validation
sources:
- source: nvidia-nemo-megatron-bridge
  path: docs/training/checkpointing.md
  commit: f90443a1d163094c20fe8b034b8b0a66a0eb5137
  sha256: 2b4ce4ebf019a54c2d9f5e2bd3dba4b1d8e72fc9612f9a468c815bc2f765f4e5
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/inprocess_restart.py
  commit: f90443a1d163094c20fe8b034b8b0a66a0eb5137
  sha256: 46a0bdcae9b652ed4d2cb12efc6e4f2e525ccbe08d9efec76b92582c8d377570
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/checkpointing.py
  commit: 8dc14a3043e62f6ff3ca8b1f0834059164e4ede8
  sha256: 3edaafa5ba12232f31ebf32c61bb1360fafd3449814b789afe5aac5dba791d4f
- source: nvidia-nemo-megatron-bridge
  path: docs/training/checkpointing.md
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: effe7f073c2edd1ee8340ecc3f16ceba506be520f5f939ffb1c5368dc7eb35b4
- source: nvidia-nemo-megatron-bridge
  path: docs/training/resiliency.md
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: e4a268e65b90e496820da0f75a947cad3ba5ec3f8324235ab156576c9f601eba
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/pretrain.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: d224e0dda091430b0e52bf094fafee119e201e2213755de68f81fc572cbc7714
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/inprocess_restart.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: fd00ef881babc660f4e3a026bb054632ba7b6fd9d263306f7bfc7bd43aa0451d
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/fault_tolerance.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: 93fee2e7048fa582446e64f232c50a7adadc077e2cb67e7a5c463c3dd056c62f
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/models/conversion/auto_bridge.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: 1634f53dfb7f086f73c467d980553a4483663cf61f48738d2103cff5319dd465
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/models/hf_pretrained/state.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: 0729aa811936cc1f6caa02cbe54f3d9d74cd6173464bb03555a6341d54a0c849
- source: nvidia-nemo-megatron-bridge
  path: tests/unit_tests/models/test_hf_pretrained_state.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: 4ca046d0358201e7fdc33bba25477057c4f81f958c724c890d2476e45ced70ff
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/data/datasets/preference.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: 2a65fca150e1e446860ef74cf5dee0d95c8be31f3727b0ae15f4b3a04c6621d0
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/dpo_train.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: 45c7e92be9a7c390efbcbaf800569987dc2e66a7877283e0de1250901ddecfb4
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/config.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: deeafbdcdbb8738f7ca6d2e0190e159b542d6bc6e1fab919eca9d4f740e4bd93
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/checkpointing.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: c05c4cc5d63b37eb28854712bf62b3fb70fc3de3f600a6c9775f7f208050be11
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/utils/optimizer_utils.py
  commit: 41af2dcf0dfd83c8933f588bb871b7f56dbd4368
  sha256: 49210014dbe1df236cfa7b80c368222db033601f209ba0c75a2cf88fa4825da3
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/checkpointing.py
  commit: 11d8b349d2daff3523bb9655b04f4ad33a9e9ea9
  sha256: f51281dda5cccba00e8431fa0e27377988045cb7d07a1257e2feb66bdebb86fe
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/config.py
  commit: 11d8b349d2daff3523bb9655b04f4ad33a9e9ea9
  sha256: fca097a18062d74b23785fe30782d507df32bb1e89816112e377cb70b284a261
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/pretrain.py
  commit: 11d8b349d2daff3523bb9655b04f4ad33a9e9ea9
  sha256: 6534422c772f10bb8927f3c13e981d40a7758c1d63b458cc5b8372cfa1190c3c
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/training/train.py
  commit: 11d8b349d2daff3523bb9655b04f4ad33a9e9ea9
  sha256: a438b252612cbe51cced1193f917333dc08cdae445f3c9497517d34ca7781638
- source: nvidia-nemo-megatron-bridge
  path: src/megatron/bridge/models/hf_pretrained/state.py
  commit: 11d8b349d2daff3523bb9655b04f4ad33a9e9ea9
  sha256: 1f52430a39ee3716d4be960f5be93814c83c5618931e27d280069670b03e352b
- source: nvidia-nemo-megatron-bridge
  path: docs/training/resiliency.md
  commit: 11d8b349d2daff3523bb9655b04f4ad33a9e9ea9
  sha256: 4766c58a941c5027553435d02559f1a0273f9402c216a5e693a037c4723e2567
retrieved_on: '2026-11-27'
---
# Bridge：完整恢复、数据位置与容错所有权

## 旧 Muon 状态与重启边界

MCore #8919 调整 layer-wise optimizer 格式，旧 compact Muon checkpoint 不能恢复 optimizer。`checkpoint.load_optim=False` 只载入模型并新建优化器，须记为新训练状态；需要精确续训时保留原软件配套与 checkpoint，新格式再验证匹配配置的保存恢复。

Bridge 在启用进程内恢复时执行 `_require_inprocess`，新 NVR 依赖已移除旧模块。禁用恢复后的短跑不能证明故障恢复通过。

依据固定版本的[docs/training/checkpointing.md](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/f90443a1d163094c20fe8b034b8b0a66a0eb5137/docs/training/checkpointing.md)、[src/megatron/bridge/training/inprocess_restart.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/f90443a1d163094c20fe8b034b8b0a66a0eb5137/src/megatron/bridge/training/inprocess_restart.py)。未执行上游测试或目标硬件验证。下文旧版结论沿用各自固定证据。

## 分布式装载的临时张量

固定主线 `8dc14a30` 在应用已载入状态后移除临时 `load_kwargs` 对张量的引用，随后清理设备缓存。对比恢复峰值时，把 loader 读盘/reshard 临时占用与长期存活的 optimizer、EMA 或 params 分开。在固定 checkpoint 与相同恢复拓扑下比较实际恢复 step、dataloader 游标和首步 loss。

## 初始化和完整resume是不同入口

`checkpoint.pretrained_checkpoint`用于初始化全模型权重，可指HF或相应nativecheckpoint；它不恢复optimizer/RNG/scheduler/dataloader。`checkpoint.load`用于native完整resume，应指base directory，由tracker/ckpt_step选iteration；HF目录不是完整训练状态。PEFT的frozen base初始化与adapter resume分开，ckpt_step不自动选择pretrained目录下的某次保存。

常见recipe将save/load都指默认路径，旧checkpoint可能让新训练意外resume。新实验应load=None、独立save目录，实际恢复先记录恢复源/step和状态清单。

HF 权重导出又是另一条契约。当前 `save_hf_weights` 先枚举输出目录旧的标准 safetensors/index 及索引引用 shard，写入新产物并获得实际 saved filenames 后，由 rank0 清理未被重写的旧权重文件；否则从分片改成单文件时，遗留 index 可能使加载器仍读旧权重。`StateSource.save_generator` 的索引以本次实际写出的文件/key 构建，并在报告 saver 错误前排空分布式 tensor generator。相关讨论见 [#6408](../../upstream/prs/NVIDIA-NeMo--Megatron-Bridge/PR-6408.md)；以本页固定源码为准，不把讨论中的状态直接当采用情况。

该讨论提供 H200 上一层 BF16 Qwen2 的 load→export→reload，以及只撤销清理的对照：它针对复用目录时从多分片变为单文件的静默旧权重问题，不证明生产频率、多 rank 转换、完整训练恢复或 HCU 数值已通过。

这不是任意目录的清理许可，也不是原子替换/完整训练 resume 保证。只处理实现识别的权重集合、保留无关文件与链接目标；应覆盖分片↔单文件、partial strictness、已有 index、写入失败和重新加载实际参数。不能仅看本次文件生成成功便断言读取的就是新权重。

## 模型reshard不保证数据可任意扩DP

模型和optimizer checkpoint可按所支持format/配置reshard，但Bridge的Energon状态**按DP rank保存**，当前恢复要求相同DP size；model-parallel ranks可共享每DP文件，却在每个rank上restore，因某些模型各rank独立读相同数据。只在writer rank恢复会让其余独立iterator落在不同位置。

数据位置是periodic完整worker状态+消费offset，需要decode→TaskEncoder→packing确定性重放。不能只保存globalstep或认定Energon独立reproducible-scaling条件等于Bridge已实现跨DPstate迁移；详见[Energon专题](../../../../energon/knowledgebase/local/topics/energon-recovery-throughput.md)。缺整个旧generation与缺当前rank文件的处理不同，日志/失败必须说明，不能静默拿新数据称精确resume。

DPO loader 的 consumed_samples、GBS/MBS 用行数表示，在 loader 内除二换成 pair 数；恢复时必须为偶数并满足 DP×microbatch 整除。reference-logprob 产物是额外的输入身份，需保存其内容/评分配置和原样本 pair_id 映射。重新评分或改 tokenizer/template/截断后不能将旧 margin/loss 曲线当作相同目标的恢复；详见 [DPO 数据契约](bridge-provider-conversion.md#dpo配对reference-产物与实际分母)。

## 保存优化、格式和限制

async_save要求torch_dist等受支持format，Megatron FSDP使用自己的fsdp_dtensor格式，不等同TorchFSDP2。fully_parallel save/load、optimizer reshardable、nonpersistent/local保存是不同选项。async减少暴露写盘但需要真实completion/持久化、host容量与带宽，checkpoint key strictness也可能宽松；成功返回不等于完全相同参数集合。

## 当前恢复覆盖与失败退出

固定 `11d8b349` 在 optimizer load **之前**保存各 param group 的 `max_lr/min_lr/default_config`。仅在正常加载 optimizer 且 `override_opt_param_scheduler=True` 时恢复当前配置的边界：默认组用基础 LR，decoupled 组用独立 LR，有 override 的组回到构建时边界，再以 consumed samples 定位 scheduler。若加载后 `default_config` 序列不同，会告警并退回基础边界；这项序列检查不等于完整参数组身份核对。LoRA+/LSQ 等自定义学习率恢复应比较每组实际 LR、scheduler step 和 optimizer state，不能只看一个全局 LR。

`CheckpointConfig` 同时要求 async_save 有 save 路径、persistent checkpoint worker，以及受支持的 `torch_dist/fsdp_dtensor` 格式。异步 worker 的完成/持久化和数据位置仍须验收。HF 导出全 source keys 被忽略时，新的 StateSource 分支先排空所有 rank 的 generator，汇总 unexpected keys 后统一严格失败或返回空集合；空集合不是完整模型导出成功。精确忽略 key 及量化布局见 [Provider 专题](bridge-provider-conversion.md)。

退出链新增 `_release_cuda_graph_references`，递归清除 chained/LayerWise optimizer 的 `_cudagraphed_grad_copy` 以及全迭代/optimizer graph 全局引用。正常训练和失败/NVRx teardown 前都调用；**失败路径不做 CUDA synchronize**，避免等已失败 peer。正常 local runner 清理仍有同步，二者责任不同。释放引用和删除 checkpoint load 临时结果只减少保活/残留风险，不构成保存完成、故障恢复或多 rank 干净退出的运行证据。

## 容错接入与恢复owner

NVRX fault tolerance 要求其 ft_launcher/Slurm 及依赖，普通 torchrun 不自动获得功能。当前官方 resiliency 文档明确：inprocess restart 在 NVRx v0.6.0 弃用，上游 main 于 v0.7.0 后移除，v0.6.0/v0.7.0 release 仍含弃用 API；新部署指向 ft_launcher 的 in-job restart。不能假设装最新 NVRx 就有 `nvidia_resiliency_ext.inprocess`。Bridge 的受限入口仍拒绝用户预先初始化 process group 的组合；straggler 检测、local checkpoint、进程重启分属不同职责。官方 NCCL/CUDA 版本和设备要求不能当作 HCU 已验证。

实际HCU任务由部署已有Cluster Manager等唯一owner重启/隔离，Agent负责证据与建议。先确认engine是否允许外部relaunch和安全checkpoint，再避免两个owner分别替换进程/机器池。

## 验收、排障与回退

连续运行与save→kill→load比较模型、optimizer、scheduler、RNG、data IDs/effective tokens、loss及多个step，覆盖缓慢/失败存储和异步保存完成前后。恢复后继续监测step/loss/内存，清点旧rank、writer与端口，不能看到“load complete”便退出。

参数不匹配从strictness/key/layout/真实模型结构查起，数据漂移从rank所有权/seed/stateless重放，卡住区分通信初始化、某rank提前错误与storagebarrier。回退可信同步globalcheckpoint或已验证resume组合，代价明确。更新格式/版本/数据provider和恢复接口时联动[总览](../overview/bridge.md)、[Energon](../../../../energon/knowledgebase/local/overview/energon.md)及实际HCUparentgitlink。

2026-11-04 的固定提交 `41af2dcf0dfd83c8933f588bb871b7f56dbd4368` 有三处新边界。MFSDP V2 校验已允许 native `save/load` 配合 `fsdp_dtensor`，但仍拒绝 pretrained_checkpoint 初始化入口、TP/PP>1、多 model chunk、loss scale、CPU offload、LayerWise、per-token loss 和 FP4；去掉旧 BF16/FP8 的硬拒绝不能证明所有 dtype/状态组合已通过。`pretrain` 正常完成后先删除 setup_output 与 train/valid/test iterators，再销毁进程组，减少 DataLoader worker 持有资源；这不是 checkpoint completion。HF 导出仍清理本次未重写的旧权重，新量化路径还写入/清理 quantizer sidecars；权重、量化 recipe/状态、config/tokenizer 要作为同一导出身份核对。checkpoint / DPO / Energon 的所引未变原件支持保留原恢复口径，新增分支仍需真实 save→load 与故障验证。

补采实际 checkpoint 消费者确认：LayerWise 的普通 torch 格式另存 rank-local optimizer state，torch_dist / fsdp_dtensor 由 sharded_state_dict 纳入，不能重复或漏写另一份。`_uses_distributed_optimizer` 同时检查规范化配置与构造后的 optimizer 链；仅看旧 bool 会错判。fsdp_dtensor load 的 strict_fsdp_dtensor_load 缺省可允许 partial load；可用的 Core 模型校验 helper 在非 finetune 时补查缺失项，旧 Core 导入不到 helper 时会跳过，故“load完成”仍不能替代实际模型 key/状态完整性检查。

## 2026-11-18 固定消费者

- [src/megatron/bridge/training/checkpointing.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/11d8b349d2daff3523bb9655b04f4ad33a9e9ea9/src/megatron/bridge/training/checkpointing.py)
- [src/megatron/bridge/training/config.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/11d8b349d2daff3523bb9655b04f4ad33a9e9ea9/src/megatron/bridge/training/config.py)
- [src/megatron/bridge/training/pretrain.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/11d8b349d2daff3523bb9655b04f4ad33a9e9ea9/src/megatron/bridge/training/pretrain.py)
- [src/megatron/bridge/training/train.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/11d8b349d2daff3523bb9655b04f4ad33a9e9ea9/src/megatron/bridge/training/train.py)
- [src/megatron/bridge/models/hf_pretrained/state.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/11d8b349d2daff3523bb9655b04f4ad33a9e9ea9/src/megatron/bridge/models/hf_pretrained/state.py)
- [docs/training/resiliency.md](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/11d8b349d2daff3523bb9655b04f4ad33a9e9ea9/docs/training/resiliency.md)

## 固定证据与复核范围

- [docs/training/checkpointing.md](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/41af2dcf0dfd83c8933f588bb871b7f56dbd4368/docs/training/checkpointing.md)
- [docs/training/resiliency.md](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/41af2dcf0dfd83c8933f588bb871b7f56dbd4368/docs/training/resiliency.md)
- [src/megatron/bridge/training/pretrain.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/41af2dcf0dfd83c8933f588bb871b7f56dbd4368/src/megatron/bridge/training/pretrain.py)
- [src/megatron/bridge/training/inprocess_restart.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/41af2dcf0dfd83c8933f588bb871b7f56dbd4368/src/megatron/bridge/training/inprocess_restart.py)
- [src/megatron/bridge/training/fault_tolerance.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/41af2dcf0dfd83c8933f588bb871b7f56dbd4368/src/megatron/bridge/training/fault_tolerance.py)

- [src/megatron/bridge/models/conversion/auto_bridge.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/41af2dcf0dfd83c8933f588bb871b7f56dbd4368/src/megatron/bridge/models/conversion/auto_bridge.py)
- [src/megatron/bridge/models/hf_pretrained/state.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/41af2dcf0dfd83c8933f588bb871b7f56dbd4368/src/megatron/bridge/models/hf_pretrained/state.py)
- [tests/unit_tests/models/test_hf_pretrained_state.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/41af2dcf0dfd83c8933f588bb871b7f56dbd4368/tests/unit_tests/models/test_hf_pretrained_state.py)
- [src/megatron/bridge/data/datasets/preference.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/41af2dcf0dfd83c8933f588bb871b7f56dbd4368/src/megatron/bridge/data/datasets/preference.py)
- [src/megatron/bridge/training/dpo_train.py](https://github.com/NVIDIA-NeMo/Megatron-Bridge/blob/41af2dcf0dfd83c8933f588bb871b7f56dbd4368/src/megatron/bridge/training/dpo_train.py)

本页说明已阅读的官方源码、文档和机制。没有在 HCU 上执行这些上游测试；上游性能、发布状态与当前部署是否具备该能力应分别确认。更新时同时复核工程总览、相应专题、案例、调用方与依赖版本。
