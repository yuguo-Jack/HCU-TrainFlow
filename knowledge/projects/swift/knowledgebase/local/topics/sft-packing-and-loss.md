---
id: engines/swift/topics/sft-packing-and-loss
title: ms-swift SFT：packing、序列并行与 loss 归一化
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
  path: swift/megatron/trainers/base.py
  commit: 8e21a6d26efab35b27e5a6deacc6fc5c742a316e
  sha256: c7d70cf565c2077c79ec5829b198eb87a89151fce959cd6bb7706a28affa4e1a
- source: modelscope-ms-swift
  path: swift/megatron/trainers/trainer.py
  commit: 8e21a6d26efab35b27e5a6deacc6fc5c742a316e
  sha256: c652173e93ecf76aa628f4c0c92d0227958b0f8e54396f35a7f994d587471fab
- source: modelscope-ms-swift
  path: swift/template/base.py
  commit: 8ea87b61288b2642fa9cc38b95e95d10416609e0
  sha256: ec65922c39eb751c3d0fb6eee644477e94e2fb07107b71ce1024513cab9d4a94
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
  path: swift/sequence_parallel/utils.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 563dfd316288ae135054d67169f87c8435bd0244199fd8f9e19d417039fc5115
- source: modelscope-ms-swift
  path: swift/megatron/trainers/trainer.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: b7efa15ead7a4f049495c4a0639c27edf6b99bddf9795c47c178a555cbcbf6dc
- source: modelscope-ms-swift
  path: tests/train/test_chunked_cross_entropy.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: dfca2f2e3787ecbdaa555129d59dc2cb03e70c0f704432fa34f4af86fd8288a5
- source: modelscope-ms-swift
  path: tests/train/test_trainer_partial_accumulation.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: dfeaa1943e3d70e1ffe458b547b11ce8d92d1fab2a08e033cde47f825ceccbe4
- source: modelscope-ms-swift
  path: examples/train/packing/llm.sh
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 083d2d8ec9e7a8e6746335040b70b8cb01855f9ff1f72e54935f8039ea6da087
- source: modelscope-ms-swift
  path: swift/trainers/mixin.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 83a76c73a27300aa76861d78be4d7f24ab03120d3105fa16272ff4f7fbf86903
- source: modelscope-ms-swift
  path: swift/template/base.py
  commit: cf627bdd5d7e739a6cefc5829ab5696575615e8b
  sha256: 4cf23aca75017fd770e5a6ee510fe820ad50f71e182d8aa23fe6f30940ab00b6
- source: modelscope-ms-swift
  path: swift/trainers/mixin.py
  commit: cf627bdd5d7e739a6cefc5829ab5696575615e8b
  sha256: 9327e9deb5d4b8c9f582f3005cfa2eb89fa377274a4daf4a6f512191716bb1f9
retrieved_on: '2026-11-18'
---

# ms-swift SFT：packing、序列并行与 loss 归一化

## MTP 的忽略标签与日志缩放

在 8e21a6d2，启用 MTP、有 labels 且调用方未传 loss_mask 时，Megatron trainer 用 labels != -100 补出掩码，防止忽略位置参与辅助损失。单独记录主目标和各 MTP 目标的有效 token 数。按 token 归一化的日志已跨 microbatch 和记录步累计分子、分母，再除以二者的个数会低估辅助损失。用含短样本和填充的相同数据核对梯度及日志，若调用方已有掩码还要检查移位后对齐。

固定依据见 [base.py @ 8e21a6d2](https://github.com/modelscope/ms-swift/blob/8e21a6d26efab35b27e5a6deacc6fc5c742a316e/swift/megatron/trainers/base.py)、[trainer.py @ 8e21a6d2](https://github.com/modelscope/ms-swift/blob/8e21a6d26efab35b27e5a6deacc6fc5c742a316e/swift/megatron/trainers/trainer.py)。

## 2026-11-27：thinking 配置优先级和当前轮边界

`8ea87b61288b2642fa9cc38b95e95d10416609e0` 的 _get_chat_template_arg 先读请求 kwargs，再读 template kwargs（含模型的 Jinja 别名），最后回到构造默认；构造默认来自 template_meta.default_enable_thinking。force_thinking 经统一 normalize 强制 True，显式 False 只产生告警。enable_thinking=None 不再自动插入 response prefix。Jinja 先合并两层 kwargs，再写规范化的 thinking/preserve 设置，因此检查的是最终渲染结果，不能只检查请求里写了一个 False。

当前轮起点由最后 user 或带 _tool_user_followup 的 tool 确定；推理/last_round 的非 thinking prefix 处理从这个边界开始，普通多轮训练可处理全部轮次。旧基类 non_thinking_prefix_only_after_user 已移除，_is_add_non_thinking_round 与 _get_current_round_start 等成为模型可覆盖入口；历史 thinking 清理还可保留紧接 tool 的调用历史。原 tool-follow-up 合并与字面占位保护继续存在，但其 prefix/历史推理结论须按新模型 override 验证。

回归使用相同 messages、构造/模板/请求的组合覆盖、None/False/强制 thinking、tool→user 和 last_round，比较最终 input_ids、labels、有效 target 与 loss，而非仅比打印文本。原 packing/SP 的 sum/count 和 chunked CE 公式没有由这次模板变化自动改写。

固定证据：[swift/template/base.py](https://github.com/modelscope/ms-swift/blob/8ea87b61288b2642fa9cc38b95e95d10416609e0/swift/template/base.py)。本节为源码/文档阅读，未执行上游训练、设备传输或故障注入；下文历史机制保留各自的固定版本。

## 问题与使用条件

短样本 padding 比例大或长序列激活超出单卡容量时，可考虑 packing、padding-free 与 SP。它们改变 tensor 排列、通信和分批方式，目标是保留原有训练 token/权重/样本隔离后减少浪费。本文精读普通 SFT、模板及 Megatron loss 的相关代码；两类 backend 的归一化位置不同。

入口为 [工程总览](../overview/engineering-guide.md)。固定代码 `9853e4672d014e35e2b6ba1bfd26d8204100adbb`；本页是代码契约解释，没有 HCU 性能或阶段 loss 实测。

## 数据到 trainer 的真实调用链

1. `SwiftSft._prepare_template` 取对应 model/template，设置 train mode，检查 `support_padding_free`。未声明时多模态模板与文本模板的默认支持不同，不能给所有 VLM 强开 packing。
2. `_prepare_dataset/_encode_dataset` 载入/编码；GRPO/GKD 延后，cached dataset 禁止 streaming，预训练 split 有独立限制。
3. `_post_process_datasets` 对普通 map-style 使用 `LazyLLMDataset`，packing 选择 `PackingDataset`，streaming packing 选择 `IterablePackingDataset`。`packing_length`、strategy、worker 数和严格编码条件都影响实际 batch。
4. `Template.packing_row` 合并 input IDs、labels、loss_scale 等，缺 position IDs 时按各样本长度分别从零生成；channel 保留为每段列表，多模态额外字段由 `_data_collator_mm_data` 合并。
5. `Template._data_collator` 的 padding-free 路径再合并 batch；Megatron/SP 的非 padding-free 路径要求 right padding。实际 attention 如何接收分段信息继续追模型/template hook 和 backend，position reset 本身不是所有 attention 实现都自动隔离的保证。
6. `Seq2SeqTrainer._prepare_inputs/compute_loss` 或 `MegatronTrainer.forward_step/loss_func` 消费这些字段，形成训练与日志的分子/分母。

源码：[SwiftSft](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/pipelines/train/sft.py)、[Template](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/template/base.py)、[Seq2SeqTrainer](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/trainers/seq2seq_trainer.py)。

### SP 采样的完整覆盖与尾部舍弃

当前 [`SequenceParallelSampler`](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/sequence_parallel/utils.py)要求调用方显式传 keyword-only `round_up`。它按 DP group 分片，样本在 SP group 内复制；`round_up=True` 以 DP 数向上补齐并重复索引，`False` 则把总量向下截到 `DP×SP` 的整数倍，再分给 DP ranks。shuffle 在 False 路径只对这段截断范围置乱，不是每轮从全数据随机挑掉任意尾部。

实际消费者 [`DataLoaderMixin.get_sp_dataloader`](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/trainers/mixin.py) 的 `round_up` 默认 False：当前训练入口在 SP>1 时不覆盖它，eval 入口则明确传 True。这里针对 map-style dataset 构造该 sampler；`drop_last` 仍由 DataLoader 配置控制，恢复 skip 通过 `SkipBatchSampler` 按 `skip_batches×batch_size` 跳过，不能把 sampler 的截断/补齐与 drop-last、恢复偏移混为一层。

因此对照 SP 开关时还要固定实际训练索引、尾部样本与每 step 集合；仅比相同 seed 或数据集长度不能保证同一任务。评价使用补齐策略时要去除重复计数；外部 Trainer 接入仍核对自己的构造参数。`GatherLoss` 与 chunked CE 的数学分支在该固定提交未变，保留下述 sum/count、shift 和 retained-graph 验收。此次只读源码，没有执行 SP 采样或训练回归。

## 普通 SFT 的分母与梯度累积

`Template.compute_sft_loss` 默认调用 model；若给出 `num_items_in_batch`，把模型按本 microbatch 平均的 loss 乘以 `有效 shifted labels 数 / num_items_in_batch`。这使一个累积窗口内不同长度 microbatch 的贡献按 token 归一，避免对每个 microbatch 等权平均。

在自定义 loss、loss_scale、DFT/channel loss 或 SP 路径，trainer 会取走 labels，计算 per-token loss，再处理分母。`loss_scale` 随预测目标 shift 后逐 token 加权；不能把 fractional weight 想当然改成 fractional token 个数。`num_items_in_batch` 的来源和汇总域应与 numerator 对齐。

SP 下 `GatherLoss.forward` 将本 shard 的 loss/labels 收集；backward 再 split，并乘 `sequence_parallel.world_size`，补偿后续梯度语义。当前 trainer 的 fallback 分母在 SP 条件下还有 all-reduce；必须核对实际 process group 与 caller 提供的 num-items，不能通过观察一个 rank 的 loss 标量确认正确。

`average_tokens_across_devices`、model 是否接受 loss kwargs、SP train/eval 的额外比例，以及 MoE router aux loss 都参与最终值。调整 microbatch 或梯度累积后，使用同一完整 batch 比较参数梯度/更新，尤其覆盖最后一个不足设置累积步数的窗口。

## Megatron 的 sum/count 与日志同步

`MegatronTrainer.loss_func` 对 output float 转换，用 `labels != -100` 构造 mask，可选 DFT/`loss_scale` 改分子，然后返回 `(lm_loss_sum, local_num_tokens, metrics)`。Core schedule/配置消费该计数；不要再在 adapter 中任意除一次 batch/token 数。

日志 stats 保存 sum/count，普通 logging loss 的 DP/CP reduce 延后至 `_log_callback`。所有相应 last-stage rank 必须参与；全掩码 rank 用零贡献，而非略过 collective。channel loss 同步 keys/values 的路径仍存在，因此“日志 reduce 减少”需按具体启用项分析。

## Chunked CE 能减少什么、不能减少什么

[ChunkedCrossEntropyLoss](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/sequence_parallel/utils.py)在 token 维分块，forward 逐块执行 CE 后拼 loss，保存实际 `loss_dtype`；backward 现直接使用 softmax−onehot 的闭式梯度并乘外部逐 token grad_output，写入独立 `grad_logits`。它保存完整 logits/labels，**不是** fused linear+CE，也不自动消除 `T×V` logits 张量；收益主要是限制 CE 中间工作空间，代价仍有分块循环、softmax 和额外 launch；当前闭式 backward 已去掉旧版逐块重建 CE autograd 的开销。

当前实现不把梯度写回输入 logits，避免 logits 被 aux loss 或 retained graph 再使用时遭破坏。不能为了减一次分配改成就地覆盖。大 vocabulary、长序列或 SP gather 场景应实际比较工作空间和 kernel 时间，模型融合后可考虑更下层的 linear-CE 实现，但需保留输出/反向契约。

闭式 backward 用 `labels.clamp_min(0)` 选择 scatter 目标，但先把 `labels==-100` 对应的外部梯度置零，使 ignore token 不产生更新；这不是允许任意非法标签。autocast 可能让 CE 在 FP32 计算而保存的 logits 仍为低精度，因此 softmax 以保存的 loss dtype 进行，最后再回写 logits dtype。验证应覆盖 autocast/非 autocast、任意 grad_output、ignore index、非整除 chunk 和重复反向，不能只以 FP32 forward 相等判断低精度训练正确。

模板新增 decision 分支使用选项概率/metadata 与独立 collator，不消费本页的 causal token CE 契约；遇到新 task_type 先确认实际输出/labels，再选择 loss。

## 验证、诊断与回退

| 检查 | 用来排除什么 |
| --- | --- |
| 逐样本/pack 的 token、labels、position 与有效目标计数 | 样本泄漏、跨段预测、模板丢目标、padding 参与 loss |
| packing 开关下固定 batch logits/loss/梯度对照 | attention 分段或 label shift 语义变化 |
| SP=1 与目标 SP 的梯度、sum/count 对照 | gather/backward 比例、分母 group 错位 |
| 完整/部分累积窗口对合并 batch | 尾窗口重复除梯度累积步数 |
| CE forward、加权反向、aux loss 及重复 backward | 别名、输入覆盖、反向只部分正确 |
| step 吞吐、有效 token、峰值显存和通信 | 减 padding 的收益是否超过新同步与 launch |

官方 [chunked CE 测试](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/tests/train/test_chunked_cross_entropy.py)覆盖多 chunk size、FP32/FP64、leaf/non-leaf、ignore index、任意外部权重、共享 logits 的 aux loss 和 retained-graph 二次反向。[部分累积测试](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/tests/train/test_trainer_partial_accumulation.py)针对 trainer/reranker，以窗口 1/2/4 和合并 batch 比较梯度。测试设计是参考证据，本轮未执行这些上游测试。

发现数值差异时保留原样本与配置，先回退 packing/SP/chunk-loss 对照到已验基线，定位分段/分母后再重开。真实 HCU backend 不能执行支持的 varlen attention 时，不仅改 flag，还要确认实际 fallback 和内存/吞吐影响。

## 更新联动

联动 Template、dataset packing、Seq2SeqTrainer、SP autograd、Megatron loss 和对应测试；Transformers 对 num-items/梯度累积的接口变化也属于依赖影响。问题检索关键词：`packing loss denominator`、`partial accumulation`、`chunked CE logits reuse`、`GatherLoss`。版本兼容、官方 PR 与 HCU 运行状态分别核验。

## Tool follow-up 的模板与保存边界

`cf627bdd5d7e739a6cefc5829ab5696575615e8b` 将 tool 结果和随后连续 user 文本合为一个 query，保留 query/assistant 配对；已渲染输入带 `_tool_user_followup`，不再二次展开其中字面模板占位。non-thinking prefix 的 user 条件也接受该标记。禁用 chat template 时 tool→user 组合会抛错，不静默按旧角色序列训练。

这改变实际 prompt/label 的来源，SFT 数据验收应加入已序列化工具调用、ReAct/普通工具、多个 follow-up、字面占位与 truncation，比较有效 target 和 mask；本页原有sum/count与CP/packing数学关系不因此改变。模型保存路径新增的 qwen4_exp 专用处理也要按目标模型验证，不能只检查文件生成便宣称参数完整。
