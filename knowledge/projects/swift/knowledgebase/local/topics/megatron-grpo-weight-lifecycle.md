---
id: engines/swift/topics/megatron-grpo-weight-lifecycle
title: ms-swift Megatron GRPO：权重同步、LoRA 与显存切换
engine: swift
kind: authored
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-reading
runtime_validated: false
reviewed_on: '2026-12-03'
coverage: Selected fixed-source changes and affected consumers; no upstream/HCU runtime
  execution
sources:
- source: modelscope-ms-swift
  path: swift/megatron/trainers/rollout_mixin.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 44fa7807a6938e39636fc0c4d004059495bf7676d011fd7342655ff02b8647be
- source: modelscope-ms-swift
  path: swift/megatron/trainers/grpo_trainer.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: a8c5a75ebfd498ef61e6b6f2cc39408125dd8debe482d404646330f5b14667ce
- source: modelscope-ms-swift
  path: swift/megatron/trainers/base.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 6e13a1c838e9986537c72a09f9e12f434d01d39de91056dfa60b9042a79e16c1
- source: modelscope-ms-swift
  path: swift/megatron/arguments/megatron_args.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 8e9f08c9a8f7d9d072d9fd390b44ba7fe6f8bebfee057e8f591d1da2dc388161
- source: modelscope-ms-swift
  path: docs/source_en/BestPractices/GRPO.md
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: b30430aabc0579c26cabaa79dea9e0be5c5c54898cc28c1eb63ff3a47b2a082d
- source: modelscope-ms-swift
  path: tests/train/test_vllm_weight_sync.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: c2ea7e3e682623d839fc5eb31fee97c659ee984811a5dfaa6777be97c7afd3d2
- source: modelscope-ms-swift
  path: swift/ray/megatron/base_trainer.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: a33beaa54b9eb6c1fb47deab437132a3265d7ae27ecd86138854bd62332ecc78
- source: modelscope-ms-swift
  path: swift/ray/megatron/grpo_trainer.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 3e84e0b897b3b7830b830c670d08e634f3582a66e5084bf66546e0c639a6fbf8
- source: modelscope-ms-swift
  path: swift/ray/megatron/checkpoint_engine/base.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 12cd79a55a765da67a9e35790262eab52de4dfc8236bff4f04968b36d0f764bf
- source: modelscope-ms-swift
  path: swift/ray/megatron/checkpoint_engine/manager.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: d25f1d84ebe9025a6710b1d13216a006be481959955b2cf1008c644acff463df
- source: modelscope-ms-swift
  path: swift/ray/megatron/checkpoint_engine/mixin.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: b58a9c20bd590d67eff342879135076f42245956a893bb5d700eb0704123ff04
- source: modelscope-ms-swift
  path: swift/ray/megatron/checkpoint_engine/nccl.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: 25980a6522cca5445f34611981839e2fa0189f50ad80079b2bf9026e20481163
- source: modelscope-ms-swift
  path: swift/ray/megatron/checkpoint_engine/zmq_auth.py
  commit: 9853e4672d014e35e2b6ba1bfd26d8204100adbb
  sha256: d49460c04ee081526f16cca6d355c0a7de1f5cb9cee0697c3ce40ec0f024a57d
- source: modelscope-ms-swift
  path: swift/megatron/trainers/base.py
  commit: cf627bdd5d7e739a6cefc5829ab5696575615e8b
  sha256: 32df3c9347a88e2f16546d2be16130285a8e089addc9b1256af802d0e8dc75b7
- source: modelscope-ms-swift
  path: swift/megatron/trainers/rollout_mixin.py
  commit: cf627bdd5d7e739a6cefc5829ab5696575615e8b
  sha256: 05b6cb52913ad0116c20f940e9b221f3345a86212f2d9fe935c1e8c9ebe42b4b
- source: modelscope-ms-swift
  path: swift/rlhf_trainers/utils.py
  commit: cf627bdd5d7e739a6cefc5829ab5696575615e8b
  sha256: c9b2baac6e9c6c2ee6bf6d2d44120f192fabdc13c52bb3247c96d6a2eadfbbfb
- source: modelscope-ms-swift
  path: swift/rlhf_trainers/grpo_trainer.py
  commit: 765c84f7e396197fbee7d3be2500bd945f66a07f
  sha256: fdb3ef8d05cdd00c8576ffbbc631ad7012eabc13e078b4fdc986fa6b4917771a
- source: modelscope-ms-swift
  path: tests/train/test_grpo_dynamic_resample.py
  commit: 765c84f7e396197fbee7d3be2500bd945f66a07f
  sha256: 74cac824ca37bfde5acfac61e29ae18f328e1fc2e2884bd4d8ae028359feffd4
retrieved_on: '2026-11-18'
---

# ms-swift Megatron GRPO：权重同步、LoRA 与显存切换

## 问题和适用范围

共卡训练与 rollout 的峰值显存常由切换过程决定：训练 optimizer 尚未卸载时已经唤醒 KV，或更新后仍使用旧 prefix cache，都可能使单独可运行的两边组合失败。分离部署则更关注传输和策略版本。本文主体追非 Ray `MegatronRolloutMixin` 的 vLLM 路径；独立 `swift/ray/megatron/` 的 checkpoint engine 见下述边界。SGLang/其他 backend 的 sleep 语义还需另查。

总览见 [ms-swift](../overview/engineering-guide.md)，源码固定于 `9853e4672d014e35e2b6ba1bfd26d8204100adbb`。相关配置和算法见 [GRPO 官方说明](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/docs/source_en/BestPractices/GRPO.md)。

## 入口、参数与状态

`MegatronGRPOTrainer` 组织生成、reward、advantage、old/ref logprob 和训练 batch，rollout mixin 管生成 backend 和同步；Core 的 model/optimizer 生命周期由 base trainer 管。至少锁定以下组合：

| 输入/状态 | 用途 |
| --- | --- |
| `vllm_mode`、推理 TP/服务布局 | colocate 与 server 的同步/缓存调用不同 |
| `sleep_level`、`offload_model`、`offload_optimizer`、`offload_bridge` | 权重/KV/训练状态/导出缓存的驻留位置 |
| `tuner_type`、`rollout_enable_lora`、`base_sync_done` | 首次全量、adapter-only、merge/unmerge |
| `_step`、`_last_loaded_step` | 当前生成权重是否已经安装 |
| global/generation batch、steps_per_generation、num_generations | prompt-group、训练累计与策略重用边界 |

`megatron_args.py` 对 generation/global batch 和每设备 rollout prompt/microbatch 做整除检查；修改吞吐参数前确认样本组/重用次数没有变成新的算法。policy version、response mask 和训练 old logprob 必须和收到的权重一致。

当前 `_load_teacher_model` 先从 teacher 的 HF 配置/模型目录建立独立参数副本，令 teacher 的 MTP 深度为0、关闭共享/重复，并移除 `megatron_extra_kwargs` 中的 MTP 三项。student 默认 auto 的变化不应让蒸馏 teacher 意外创建额外头。`grpo_trainer.py` 的 RouterReplay 导入已改为必备 API，旧 Core 的 try-import 回退不再存在。

其余 `_generate_completions` 的 weights wake→同步→训练 offload→KV wake→generate→sleep/finally restore 顺序未因这次 teacher 改动而改变；独立 Ray manager、认证 metadata 和 double buffer 文件与此前固定证据逐字一致，保留文末各自的异常与版本边界。

## 一次生成的顺序与显存峰值

[`_generate_completions`](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/megatron/trainers/rollout_mixin.py)先 preprocess samples，计算 `needs_weight_sync = 当前 step 不等于上次装载 step 或 sleep_level==2`，再按以下顺序运行：

1. colocated engine 在 sleep 且需要同步时，先唤醒 weights；有 tags 接口时只恢复 weights，避免过早物化 KV。
2. 通过 `_move_model_to_vllm` 安装当前模型/adapter，成功后更新 `_last_loaded_step`。
3. 进入 `offload_context`，按配置将 wrapped/reference model 与 optimizer 移到 CPU。
4. 在 context 内按 engine 实际状态唤醒 KV，随后执行一次或多轮 rollout；tags API 支持与否由实际函数签名判断。
5. finally 将 vLLM 再 sleep；失败时处理 sleep 错误仍保留原异常，随后 context 的 finally 恢复训练 model/optimizer。

该顺序解释了为什么不能把全部 wake-up 提前、将 offload 当成只有一个 flag，或认为 “生成异常” 后无需检查训练状态。测量要覆盖 weights wake-up、桥接导出、训练卸载、KV 恢复和再次训练，包含 allocator reserve/碎片、host RAM 与 pinned buffer。

## 全量同步与 LoRA 路径

`_move_model_to_vllm` 满足以下任一条件时走全量：tuner 不是纯 `lora`、尚未 base sync、sleep level 2、未启用 rollout LoRA；其余走 adapter-only。

全量路径中，未采用推理 LoRA adapter 的训练会先 merge，导出后在 finally unmerge；开启纯 LoRA 的 rollout adapter 模式先导出 base，完成后继续 adapter 同步。`lora_llm` 仍通过 dense merged 权重，不应误按纯 LoRA adapter-only 推断。后续 adapter sync 的前提是基础权重仍可靠驻留。

同步后 `_reset_vllm_cache` 重置 prefix cache；达到所检版本条件还重置 encoder cache。旧 cache 对应旧权重，发送 tensor 成功不能替代缓存一致性。server 模式的同步与重置由相应主进程/client 发起，colocate 直接调用 engine；单节点成功不能推断其他 TP/DP worker 全部完成。

## 优化判断：瓶颈归因后再改变实现

将整轮墙钟拆为 rollout、reward、old/ref logprob、actor update、weight sync、offload/copy、队列等待。全量导出占大头且基础权重稳定的纯 LoRA 才值得评估 adapter-only；共卡 OOM 才评估更激进 sleep/offload，但必须计入复制和恢复开销。

Rollout TP 和训练 TP/PP/EP 不同会引入 reshape/collective/CPU 导出；进一步追 bridge/export 实际实现和所加载模型，不能通过“权重字节数/网卡峰值”包办同步上限。低精度训练/生成同时存在时核对量化 scale、tied weights、层命名和缓存，不只比较 dtype。

## 验证、诊断和回退

固定输入与策略版本下比较同步前后名称、shape、dtype、logits/logprob；验证首次全量、第二次更新、adapter-only、level2 后再次全量、merge/unmerge、服务端失败与 rollout 抛异常。检查 optimizer 和 reference model 是否重新加载，避免下一轮在已卸载状态上运行。

共卡 OOM 先定位峰值发生的具体切换，再减 concurrency/KV 或启用合适 offload；训练/生成不一致先确认 `_last_loaded_step`、base-sync 状态、缓存与各 rank，同一份固定权重重复验证。卡住时检查 client/server、TP collective、同步导出和待完成 async future，再读实际 vLLM/bridge 依赖版本。

无 sleep/offload、小批量全量同步是诊断对照，不是默认最终方案。未知 tags/sleep API 需要先核对兼容性，不能删除必要同步来提高表面速度。官方权重同步测试见 [test_vllm_weight_sync.py](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/tests/train/test_vllm_weight_sync.py)；本页没有在 HCU 验证这些组合。

## Ray checkpoint engine 的独立边界

`BaseRayTrainer.ckpt_manager` 创建 `CheckpointEngineManager`；Ray GRPO 循环每轮调用它的 `sync_weights`，没有走上述 `_generate_completions` 状态机。当前 Ray colocate 会将 sleep level ≥2 限到1；NCCL 分支按 prepare→topology→并发初始化→并发发送/接收→finalize 组织，`base_sync_done` 在整轮返回后才推进。接收 tensor 是双缓冲 view，消费方需要保留时不能跨复用继续持有该 view。

该 NCCL 控制消息现由 master 生成共享认证信息，随 `MasterMetadata` 传到接收端，`zmq_auth.py` 在反序列化前校验签名。训练端、推理端及 metadata 必须来自匹配实现；旧 metadata 的空认证字段走兼容行为，不能据此确认认证已启用。这里的校验不证明权重安装、cache 重置或所有 rank 完成，也不覆盖未调用这些 helper 的其他传输入口。

Ray NCCL 分支的 unmerge/finalize 位于正常 send/receive 返回之后，当前没有包住该整段的异常 `finally`；发生认证、collective 或接收异常时，不能把非 Ray 主体的异常恢复合同套过来。先核对 merge、buffer/group 与各角色实际状态，再由现有恢复 owner 处理。此处为固定源码静态审查，没有执行 Ray/设备传输验证。

## 更新联动

同步复核 rollout mixin、GRPO trainer、Core/base trainer、参数校验与推理版本；如果某个 sleep、LoRA、encoder cache 或导出 PR 变化，工程总览和本专题一起更新。搜索关键词：`base_sync_done`、`sleep_level weights kv_cache`、`rollout logprob weight sync`、`offload bridge`。保留 merged、released、HCU patch 和任务已测四种状态。


## 本轮补充固定证据


- [swift/ray/megatron/base_trainer.py](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/ray/megatron/base_trainer.py)
- [swift/ray/megatron/grpo_trainer.py](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/ray/megatron/grpo_trainer.py)
- [swift/ray/megatron/checkpoint_engine/base.py](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/ray/megatron/checkpoint_engine/base.py)
- [swift/ray/megatron/checkpoint_engine/manager.py](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/ray/megatron/checkpoint_engine/manager.py)
- [swift/ray/megatron/checkpoint_engine/mixin.py](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/ray/megatron/checkpoint_engine/mixin.py)
- [swift/ray/megatron/checkpoint_engine/nccl.py](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/ray/megatron/checkpoint_engine/nccl.py)
- [swift/ray/megatron/checkpoint_engine/zmq_auth.py](https://github.com/modelscope/ms-swift/blob/9853e4672d014e35e2b6ba1bfd26d8204100adbb/swift/ray/megatron/checkpoint_engine/zmq_auth.py)

## PEFT 层归属与服务端截断漂移

`cf627bdd5d7e739a6cefc5829ab5696575615e8b` 的 merge/unmerge 遍历现在使用 `isinstance(module, LoraLayer)`，不再只识别旧 `mcore_bridge.LoraParallelLinear`。这会影响哪些层参加权重切换；首次 base sync、adapter-only、异常后 unmerge 与服务端实际权重版本仍逐项确认，不从类型扩大推断 Ray 分支 finally 缺口已经修复。

server 模式初始化将 `get_engine_type()` 返回配置交给 `check_rollout_truncation_config`：两侧 max_length/截断策略不同时只告警；旧服务端缺字段则跳过。核对真实 prompt/token、completion 长度及 processor 设置，保留配置漂移为质量缺口。控制面调用成功与相同策略输入分别验收，原权重/KV/sleep 生命周期没有被这项检查替代。

## GRPO 重采样与有效批次

检查动态补样的 sampler 与 iterator 是否重复展开同一 prompt batch。当前修订专门覆盖重采样迭代器，回归保留 prompt group 与 `num_generations` 对应关系。复现时记录实际被替换样本及 reward/advantage 分组，对 rollout 权重版本和有效 loss 分母分别留证。

[grpo_trainer.py](https://github.com/modelscope/ms-swift/blob/765c84f7e396197fbee7d3be2500bd945f66a07f/swift/rlhf_trainers/grpo_trainer.py) · [test_grpo_dynamic_resample.py](https://github.com/modelscope/ms-swift/blob/765c84f7e396197fbee7d3be2500bd945f66a07f/tests/train/test_grpo_dynamic_resample.py)
