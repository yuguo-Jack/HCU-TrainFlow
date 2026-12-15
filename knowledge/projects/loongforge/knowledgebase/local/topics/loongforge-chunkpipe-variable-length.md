---
id: ecosystem/topics/loongforge-chunkpipe-variable-length
title: LoongForge：变量长 ChunkPipe 的位置、缓存与梯度归一化
engine: loongforge
kind: authored
stages:
- adapt
- optimize
visibility: public
review_level: selected-source-reading
runtime_validated: false
reviewed_on: '2026-12-15'
coverage: Selected fixed-source changes and affected consumers; no upstream/HCU runtime
  execution
sources:
- source: baidu-baige-loongforge
  path: .gitmodules
  commit: 66fbd52372de696789aa16fd2178b128cb5dcb26
  sha256: b5aca9eaf884dfde53b152fc6000eff8a8c793339b659411f6e79292bf68b2ed
- source: baidu-loong-megatron
  path: megatron/training/arguments.py
  commit: 9c37dc1b16e3db0ddd59f735aa6c22ee0c679fed
  sha256: f7f7b222799b64613168d51b6eaa97e9944203bb37a32f81fcf45878538c1c6a
- source: baidu-loong-megatron
  path: megatron/core/pipeline_parallel/schedules.py
  commit: 9c37dc1b16e3db0ddd59f735aa6c22ee0c679fed
  sha256: 64eb9f221949921972d7145eda852878645d77ccb6275d4227d6aab41dc745a4
- source: baidu-loong-megatron
  path: megatron/core/pipeline_parallel/schedules.py
  commit: add0f922177e450efcaa411ef880456a09c8022d
  sha256: 832a179323577b635d2b2dc6b84a8a9a2e6fb2ea8644e0da9403d8efcccb6b0d
- source: baidu-baige-loongforge
  path: .gitmodules
  commit: 042a68102395b9f4024d1a61084592c4c618371a
  sha256: b5aca9eaf884dfde53b152fc6000eff8a8c793339b659411f6e79292bf68b2ed
- source: baidu-loong-megatron
  path: megatron/core/transformer/transformer_config.py
  commit: 9d2d6b30f4099ed0e29300f76e19f55b72387ffc
  sha256: 1ddc625ba2d9304b535c88279d2db9a47796eaeb3617bad9a6e6674386a69d74
- source: baidu-loong-megatron
  path: megatron/core/rerun_state_machine.py
  commit: 9d2d6b30f4099ed0e29300f76e19f55b72387ffc
  sha256: 73ad61a5b68cbf84bb329c63d12c95cb229659263824fbed04aa5ef15aa8de88
- source: baidu-loong-megatron
  path: megatron/core/transformer/multi_latent_attention.py
  commit: 9d2d6b30f4099ed0e29300f76e19f55b72387ffc
  sha256: 5673021deda3a5a5d3a58db4899cca9fcf23bfa2347c63500724594f96e2b256
- source: baidu-loong-megatron
  path: megatron/core/transformer/multi_token_prediction.py
  commit: 9d2d6b30f4099ed0e29300f76e19f55b72387ffc
  sha256: c457ee5ba673f226c7eeca6edc99f5250f1a1b33db474a56adb16d960743c28d
- source: baidu-loong-megatron
  path: megatron/training/arguments.py
  commit: 9d2d6b30f4099ed0e29300f76e19f55b72387ffc
  sha256: 8d3fbb2dc5c7a9b27983095682c54a37976b41b4a1c0f323df2b185df4c9a65c
- source: baidu-loong-megatron
  path: megatron/training/training.py
  commit: 9d2d6b30f4099ed0e29300f76e19f55b72387ffc
  sha256: 9c83ff76f873422a85cef327467c4fffe94b9ba88f2a43a94498c27d152f7702
- source: baidu-loong-megatron
  path: megatron/training/utils.py
  commit: 9d2d6b30f4099ed0e29300f76e19f55b72387ffc
  sha256: d4323db501330f50f12951c09dd324060879b676aa299bbd36ef6aad66d9be02
- source: baidu-loong-megatron
  path: megatron/core/transformer/multi_latent_attention.py
  commit: 343efbf4029e81697d32f54c6f924ac82b06677f
  sha256: 10eabc83c8cf2f9d15085ddb87144eebb5ac8b6af06d569d5f3717f426b24a83
retrieved_on: '2026-11-27'
---

# LoongForge：变量长 ChunkPipe 的位置、缓存与梯度归一化

## 9c37dc1b 的等宽传输与真实行数

在 66fbd523 固定的子仓上，不等长分块的 --chunkpipe-variable-p2p 默认值为 padded。只有 PP 大于 1 且使用虚拟流水线时才选择对应的交错调度，其他调度仍走 shapes 协商。padded 分支断言未进入 SFT ChunkPipe。分块长度先除以 CP，开启序列并行再除以 TP，最大行数必须等于流水线槽位首维。接收端只保留本块的真实行，并重新建立反向传播叶张量。

对同一组不等长分块，记录 warmup、稳态和排空时每对 send/recv 的方向、行数、梯度及有效 token 分母。填充省掉形状协商，也增大短块报文。比较整步耗时、峰值显存及 loss，不能只看通信次数。遇到不支持的模式或梯度偏差时显式改回 --chunkpipe-variable-p2p shapes 并按原并行配置复测。

固定依据见 [.gitmodules @ 66fbd523](https://github.com/baidu-baige/LoongForge/blob/66fbd52372de696789aa16fd2178b128cb5dcb26/.gitmodules)、[arguments.py @ 9c37dc1b](https://github.com/baidu-baige/Loong-Megatron/blob/9c37dc1b16e3db0ddd59f735aa6c22ee0c679fed/megatron/training/arguments.py)、[schedules.py @ 9c37dc1b](https://github.com/baidu-baige/Loong-Megatron/blob/9c37dc1b16e3db0ddd59f735aa6c22ee0c679fed/megatron/core/pipeline_parallel/schedules.py)。

## 父锁 add0f922 的 1F1B 配对

历史父树锁定的 `add0f922` 取消对每 stage warmup 的乘二，保留对所有 rank 相同的 `chunk_num_per_seq - 1` 额外 forward。在这条 ChunkPipe 分支的稳态迭代中，backward send 与 forward recv 统一走成对调用。旧 rank-specific 拆开收发只对当时的调度适用。迁移时同时记录各 stage 的 warmup、发送/接收顺序、首尾 chunk、padding 和每 step 的 token/loss，对齐再测气泡与尾部耗时。

## 问题与固定父子版本

ChunkPipe 将一条序列拆成多个 chunk 推进模型计算；它与独立样本的 microbatch 累积、[跨微批 EP overlap](loongforge-ep-offload.md)和激活卸载分别有状态与数值契约。分块长短改变后，固定 `chunk_index * chunksize`、等宽 KV 槽读写和逐 chunk 平均 loss 都可能失真，不能仅改变输入切片就认为模型语义未变。

本文于 2026-11-04 检索并固定 LoongForge 父仓 `042a68102395b9f4024d1a61084592c4c618371a` 的实际 Loong-Megatron gitlink `9d2d6b30f4099ed0e29300f76e19f55b72387ffc`，本轮对照上轮子锁 `cfcdede99642303b1dff0464b77a7df50ef6e4ea`；更早 `64c279afb879229cff12fb293624e3691990403f` 仅作机制起源。参数、iterator、MTP、训练和广播所引原件字节不变，保留变长约束；MLA 缓存和 mask 有实质差异，以下单列。没有以子仓最新 HEAD 替代父锁，也没有 HCU 实测性能数据。

## 配置如何传到实际张量

`training/arguments.py` 在启用 ChunkPipe 后展开两种输入：`--chunksize` 形成等长表；`--chunk-sizes` 显式给每块 token 数。校验生成 `chunk_sizes`、前缀和 `cu_chunks`、`max_chunk_size` 和块数；变长模式的兼容标量 chunksize 取最大值，不能继续把它当每块真实长度。

`training.py` 将长度表交给 `ChunkDataIterator`；后者对序列轴按相邻 prefix-sum 边界切 tokens/labels 等字段，并核对实际序列总长。`training/utils.py` 先广播当前 chunk 的真实宽度，让非 source TP rank 分配匹配接收 buffer；不只改变 rank0 的 view。长度不等时还启用 variable-sequence-length P2P，避免 PP 双方沿用固定 shape。

## 必须同时满足的边界

| 条件 | 当前固定实现的约束及原因 |
| --- | --- |
| 长度与调度 | 显式表非空、正数且总和等于 seq_length；预训练块数需能被 PP 整除。未显式表时保留等长路径。 |
| SFT | 当前拒绝在 SFT 传 `--chunk-sizes`，因为其 collator 仍按标量 chunksize 做等宽 padding，不能用不同元数据声称已产生变量宽度；应按受支持的 uniform SFT 路线。 |
| loss | 不等长块要求 calculate-per-token-loss；按每块自己的 token 数先求平均会让短块 token 获得更大梯度权重。模型主 loss、MTP/辅助项的归一化需在目标配方再核对，正常 loss 外观不足以证明梯度正确。 |
| Graph | 不等长块要求 cuda_graph_impl=none；固定形状捕获不能直接重用到变化的激活宽度。等长路径也仍受其他 Graph 条件限制。 |
| TP/SP | MLA 且 TP>1 要求 sequence parallel；启用 SP 时每块长度需被 TP 整除，否则缓存分片/序列 scatter 不一致。这些检查不证明所有 CP、精度和后端组合均支持。 |

## MLA 缓存、位置与 MTP

`multi_latent_attention.py` 按 `max_chunk_size` 给每个缓存槽保留固定 stride，写入按当前 tensor 实长，读取旧块只取其真实长度；总历史长度与 RoPE offset 改用 `cu_chunks`，causal mask 的对角偏移也来自当前块起点。变长减少尾块计算不自动等于同比节省 KV 槽容量：仍按最大块预留、缓存槽数和 TP 布局计峰值，并检查是否读到尚未写入的 padding。本轮 `init_chunk_key_value_cache_mla` 将共享 RoPE key 缓存的 head 维改为 1，pretrain 为 `[cache_tokens, MB, 1, rope_dim]`、packed SFT 为 `[cache_tokens, 1, rope_dim]`；读取时 `recover_key_value_up_proj_tensors` 才 expand 到 attention heads。构造当前 key 时另用 per-head view，保留原 single-head tensor 给缓存和梯度 hook，不能沿用旧“每 head 重复保存”的容量估算，也不能把这一块的节省写成全部 KV/训练显存同比降低。

`multi_token_prediction.py` 的 bridge-token 预处理会延长输入；embedding 前必须裁到当前块实际长度，而非最大 chunksize，否则短块残留额外 token，可能使 SP reduce-scatter 不整除。这里的 MTP 修复不取消 EP、checkpoint、低精度或模型特定 MTP 的其他约束。

对于 pretrain ChunkPipe，当前 Q 只含本块、KV 含历史及本块，必须用 bottom-right 对齐的 causal 语义。本轮 `forward` 在非 SFT 且非 DSA 时改为 `AttnMaskType.causal_bottom_right`，并显式传给 `_checkpointed_attention_forward`，避免重算时退回 `self.attn_mask_type`。旧 top-left causal 会改变可见历史，也可能令 TE/Flash 回退并物化 score matrix。SFT packed/DSA 走各自路径，不能将此 override 全局化；采用前须确认实际 TE 支持、Q/KV 长度和重算前后 mask 一致。

## 验证、性能与回退

先用原 uniform 路径校验回退，再在相同完整序列/初态下比较不同分块的有效 token、位置/causal mask、logits、输入/参数梯度和一次 optimizer 更新。覆盖首末短块、TP source/接收 rank、PP shape 协商、MLA 缓存循环复用、MTP bridge token、非法总长/整除、SFT/Graph 拒绝路径与保存恢复。这里列的是应执行矩阵，本轮未运行这些设备测试，不把参数校验或源码注释当数值通过。

性能保持相同训练语义，记录实际块宽、padding、缓存峰值、通信形状协商、step wall clock 和有效 token/s；分块改变调度/缓存/计算量，不能只统计最快块或只报减小的张量。回退为已验证等长 ChunkPipe 或完整普通路径，同时恢复其位置表、缓存和 loss 口径，不能只删一个长度参数而保留另一套状态。

更新时同时检查父 gitlink、arguments/config、ChunkDataIterator、MLA/MTP、TP batch broadcast、PP schedule 与对应测试。其他模型/indexer、所有低精度与多并行组合未在本页全面审计；进一步采用仍需实际 HCU 调用、梯度及阶段质量证据。

本轮保留了 prefix-sum、SP/TP 整除、per-token loss、SFT/Graph 拒绝和 MTP bridge-token 约束，因为其实际参数/数据消费者原件未变；新增验证应覆盖 single-head cache 的 forward/backward 与非对称 mask 在重算开关两侧的一致性。源码变化不是数值或吞吐验证结果。

## 固定源码

- [.gitmodules](https://github.com/baidu-baige/LoongForge/blob/042a68102395b9f4024d1a61084592c4c618371a/.gitmodules)
- [megatron/core/transformer/transformer_config.py](https://github.com/baidu-baige/Loong-Megatron/blob/9d2d6b30f4099ed0e29300f76e19f55b72387ffc/megatron/core/transformer/transformer_config.py)
- [megatron/core/rerun_state_machine.py](https://github.com/baidu-baige/Loong-Megatron/blob/9d2d6b30f4099ed0e29300f76e19f55b72387ffc/megatron/core/rerun_state_machine.py)
- [megatron/core/transformer/multi_latent_attention.py](https://github.com/baidu-baige/Loong-Megatron/blob/9d2d6b30f4099ed0e29300f76e19f55b72387ffc/megatron/core/transformer/multi_latent_attention.py)
- [megatron/core/transformer/multi_token_prediction.py](https://github.com/baidu-baige/Loong-Megatron/blob/9d2d6b30f4099ed0e29300f76e19f55b72387ffc/megatron/core/transformer/multi_token_prediction.py)
- [megatron/training/arguments.py](https://github.com/baidu-baige/Loong-Megatron/blob/9d2d6b30f4099ed0e29300f76e19f55b72387ffc/megatron/training/arguments.py)
- [megatron/training/training.py](https://github.com/baidu-baige/Loong-Megatron/blob/9d2d6b30f4099ed0e29300f76e19f55b72387ffc/megatron/training/training.py)
- [megatron/training/utils.py](https://github.com/baidu-baige/Loong-Megatron/blob/9d2d6b30f4099ed0e29300f76e19f55b72387ffc/megatron/training/utils.py)

## Causal bottom-right 的 dense mask 分配

当前父仓选定的子锁 `343efbf4029e81697d32f54c6f924ac82b06677f` 在 `_adjust_key_value_for_chunk` 进一步按实际 attention 路径选择：非 SFT、非 DSA 的 pretrain 使用 kernel 的 `causal_bottom_right`，即便上游传入 attention mask，也跳过重复构造 `[curr_len,total]` dense adjusted mask；SFT/DSA 仍走显式 mask 分支。

这减少的是特定 mask 物化，不改变 KV 固定槽/真实长度、RoPE、MTP 或完整训练显存的其他部分。验证保留非等长Q/KV、短尾块、checkpoint重算及SFT/DSA对照，检查可见历史与loss/梯度，而非只看显存下降。旧父子固定证据继续作为机制起源，本轮没有设备性能实测。
