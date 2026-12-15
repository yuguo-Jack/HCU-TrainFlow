---
id: official-torchtitan-wiki/cases/rl-weight-sync-memory
title: 案例：TitanRL 权重同步的训练侧暂存与生成侧峰值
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
  path: torchtitan/rl/trainer/trainer.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: f52d1d78a769b06bc511dc638486626592d0f0bdbd249d14a2f8df4107d0c3b3
- source: pytorch-torchtitan
  path: torchtitan/rl/generator/generator.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: fe3ccd0288aa613d11234607fa24e91e98953015dd75a49657da0b4c7dd56b01
- source: pytorch-torchtitan
  path: torchtitan/rl/generator/vllm/model_wrapper.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: dfd3054a05f24eefa3e7bfaa5ffc24433700ede8579e53d8371277ae9a0f56e8
- source: pytorch-torchtitan
  path: torchtitan/rl/actors/monarch/README.md
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 3b46f79840dec9f3efd25319247fe259c0009daeec74bf381d06c483ddea8b09
- source: pytorch-torchtitan
  path: tests/rl/unit_tests/cpu/test_vllm_wrapper.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 56b1b2822e75fd8eb63441a8937e758ca31e9aefa0bf0a6df8f8288915efa705
- source: pytorch-torchtitan
  path: tests/rl/unit_tests/cpu/test_trainer_loop.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 6787b02e01bfb80565c070eea69f6fbf63494a4dce00cbe4c55ea9e456163a3f
- source: pytorch-torchtitan
  path: torchtitan/rl/actors/monarch/system.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: fe63bfd041a5f03d4f8afc4f80b77f1085c7c808ae2b4a2d3cf4786b938c1bb9
- source: pytorch-torchtitan
  path: torchtitan/rl/generator/engine_loop.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 08690a20311acba28c61b8ca65a2062da4bbfd0ee2cb2168b50543887dd401b0
- source: pytorch-torchtitan
  path: tests/rl/unit_tests/cpu/test_engine_loop.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: b9a5defb95961aad5fab4f6cf65705e2e118f74d5292f1b89e3e785b7cc85c0f
- source: pytorch-torchtitan
  path: torchtitan/rl/MODEL_STATE_DICT_TRANSPORT.md
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: c0a9a44177743c4f3acf3cfb803f0944f48b69174078bf777c5cd32171eed92b
- source: pytorch-torchtitan
  path: torchtitan/rl/model_state_dict_transport.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 13f48f0ed2b0a6b422000979b5463895c5e474f621932e5ffe24cf9eef9f5592
- source: pytorch-torchtitan
  path: torchtitan/rl/generator/model.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: d0cd8f39610905786265c3b8926e33f23285533d9b1e1dc5013d411e78c7d7df
- source: pytorch-torchtitan
  path: torchtitan/rl/trainer/trainer.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 4204515230aac8cee7d9cc836b3709b4b66ca461335f72d21146c17cd1cc9ffb
- source: pytorch-torchtitan
  path: torchtitan/rl/generator/engine_loop.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 026acfe34ddeefe069614ac2a10e2a17501820d0e260a5ed8afe0c2fe89d4c8e
- source: pytorch-torchtitan
  path: tests/rl/unit_tests/cpu/test_model_state_dict_transport.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 545285c0ebd315d40efa3de6bb8be82f0f5a0799b03ca5292530befe74fa04fe
- source: pytorch-torchtitan
  path: tests/rl/unit_tests/cpu/test_vllm_wrapper.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: d254cf2b23d7762dc7574d4bcb74b6b8307f0874b871c7e0f64f581cb7df7918
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/base.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: 7842881633f5aa845f33451330ede33050f2b29a2d445716c1d78e5dcf16acc1
- source: pytorch-torchtitan
  path: torchtitan/rl/transport/model_state_dict.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: 19c5ed5fbc025bc8e97cef371195b9edb3867759a83148118f2b41ba0ba6b864
- source: pytorch-torchtitan
  path: torchtitan/rl/trainer/trainer.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: ab9a5d027af08c116f0d1481ddef61e11e1642eef5ed64b17cbf458a4f3e0f33
pr_sources:
- pr-pytorch--torchtitan-5107
- pr-pytorch--torchtitan-5268
---
# 案例：TitanRL 权重同步的训练侧暂存与生成侧峰值


## 新快照与 delta transport 的验证入口

当前 snapshot_state_dict 与 checkpointer 缓存分离，避免权重同步改写正在异步保存的数据；prepare_transfer 统一 staging 和等待，delta transport 仅在首轮完整传输后发送变化。该机制须连同模型代次、缺 rank、超时取消与正常恢复检查。原案例的显存数据仍属于其原配置，新增 delta 路线的收益和峰值在本页没有实测。

[torchtitan/components/checkpointer/base.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/components/checkpointer/base.py) [torchtitan/rl/transport/model_state_dict.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/rl/transport/model_state_dict.py) [torchtitan/rl/trainer/trainer.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/rl/trainer/trainer.py)

本节按开发主线 `b7708a62` 的固定字节解释，未执行训练或目标设备验收。既有章节的实现和数据仍以各自固定版本为准。

## 案例回看与当前权重同步入口

下文保留 TorchStore 和早期 RDMA weight sync 的固定案例。主线 `f432f8c5` 的原协议和实现分别移到 [MODEL_STATE_DICT_TRANSPORT.md](https://github.com/pytorch/torchtitan/blob/f432f8c575d40e7e90da2ff3fabb20dd8e58b5e9/torchtitan/rl/transport/MODEL_STATE_DICT_TRANSPORT.md) 和 [model_state_dict.py](https://github.com/pytorch/torchtitan/blob/f432f8c575d40e7e90da2ff3fabb20dd8e58b5e9/torchtitan/rl/transport/model_state_dict.py)。输入 microbatch 的 RDMA 注册与权重 staging 分别观测，现行步骤见 [TitanRL 专题](../topics/titanrl.md)。

## 两个不同的瓶颈

RL 权重同步可能同时在 trainer 和 generator 产生大块临时存储。PR #5107 处理 trainer 的 GPU cast/snapshot；PR #5268 处理 generator 加载时的全模型双份驻留。它们不是同一个开关，也不能只测一边的峰值。

## 训练侧：Store 快照与同步所有权

PR #5107 的 pinned CPU mirror 是历史阶段。显式 TorchStore 路线的 `Trainer.push_model_state_dict` → `_put_model_state_dict` 直接发布 live 模型 tensor，移除了 `_setup_staging_model_state_dict` / `_stage_model_state_dict`。SharedMemory transport 可直接把 tensor 复制/转换到 StorageVolume；其他 transport 可能按批临时 GPU cast。容量预算应按实际 transport 测 GPU/Host 和 Store，不能继续固定计入 trainer 自有整模型镜像，也不能据此说没有任何暂存。

独立 push stream 在 optimizer 更新最终完成时捕获依赖；worker 将该 stream 设为 current 并同步，因为 RDMA 读可能在 stream 顺序之外。Controller 在下次 optimizer 修改权重前等待 push，在下次 push 覆盖 Store key 前等待所有 generator pull。forward/backward overlap 依赖其不修改 persistent model state；违反该条件会混合两步权重。

transfer dtype 从根 `precision.param_dtype` 与基础 `precision.dtype` 决定，buffers 与 `preserve_dtype_params` 以自身 dtype 发送。节省一份 Host 镜像也可能把转换或等待移到另一端，按真实有效 rollout/训练时间评价。

## 生成侧：按 FSDP group 加载

生成侧平时保留 unsharded 权重，逐组加载仍控制 sharded 临时峰值。当前逐组加载入口为 `ModelStateDictLoader.load(fetch)`（现位于 `rl/generator/model.py`），取代旧的一次 `load_state_dict` pre/post hooks：按共享 FSDP state 分组，显式 reshard → 分配 sharded storage → fetch 全部该组参数 → unshard → 释放，再处理 buffers。tied embedding/norm/LM-head 同组，不能按单个 module 提前 all-gather；`_reshard` 还处理 FORWARD 状态下 public reshard 会 no-op 的情形，并保持 Graph 使用的 unsharded storage。

`cpu_prefetch` 在生成期间读取应同步 trainable 参数与 buffers 的 pinned CPU 副本，load 再复制；`gpu_fetch` 不建这份副本，暂停 engine 后逐组直接读取 Store，拒绝量化参数，增加同步暴露时间。fetch 在 stream 顺序外写入时，必须先等旧工作及新分配完成，返回前写入完成。

每个本次应同步的 trainable 参数 key 都要填充，缺失报错；gpu_fetch 的 `strict=False` 只允许未发布 buffers 保持原值。某 rank fetch 失败后仍完成剩余组 collective，随后传播错误并让所有 generator ranks 停止 loop，避免其他 rank 卡住或继续使用部分新权重。失败后不能直接重用已污染模型继续 rollout。

## 上游证据

#5268 作者报告 H100 95 GiB、BF16、vLLM memory limit 0.9：Qwen3.5-35B-A3B TP1 的额外同步显存约从 64.6 GiB 降到 1.6 GiB，同步约 1.3 s；Qwen3.5-9B TP1 约 16.7→1.9 GiB。它保留了原本 KV cache 容量，而非单纯降低 memory limit。

PR 包含 CPU FSDP group 生命周期回归、两卡 parity、相同/扰动/恢复权重的 greedy decode，以及较长 RL 运行记录；其中一个运行以 Host OOM 停止。必须保留这些适用边界，不能摘要成“内存和长稳全部通过”。本轮未复测这些结果。

## 可复用验证与回退

分别量 trainer GPU/Host、generator GPU/Host、KV cache、stage/push/pull/wait 和端到端有效 rollout/训练时间；覆盖 tied weights、TP/FSDP、连续多次同步、graph、异步队列、失败重试。每次生成明确记录 policy version，比较更新前后输出和 logprob，确认新权重真的生效。

HCU 接入先查已有 RL/推理工程的同步实现与底层通信库，不机械照搬 CUDA/TorchStore 的硬件假设。无法保证异步 buffer 生命周期时先回到明确同步的可靠基线，再逐项引入 overlap；完整恢复和训练质量优先于隐藏一次等待。

可定位到 CPU `test_vllm_wrapper.py` 的逐 FSDP group 加载、fetch 失败与缺失参数回归：构造 tied embedding group 与三个 block，检查复制前已分配、峰值至多两个 group、结束后释放且全部参数更新。当前 `test_trainer_loop.py` 检查push→pull→release、optimizer前等待上次push、下次push前等待上次pull、最后一次transfer收尾和异常传播；这些控制逻辑检查仍不能替代真实 RDMA/设备/多次训练更新的验证。

## 当前传输 API 与统计范围

显式 TorchStore 路线的 MonarchActorSystem 在 trainer mesh 建立 StorageVolume 并初始化所有角色 client；权重 PUT 仍显式 `direct_rdma=False`。Store 快照、generator 可选 pinned CPU prefetch、逐组 GPU 临时 storage 和 KV cache 是不同容量项；RDMA microbatch 数据不混入权重同步收益。

排队 load 可合并到最高版本；gpu_fetch load 只有全部 ranks 读完才完成。Controller 继续等待所有 generator pull 才释放下一批 rollout groups，早完成者可能等最慢者。指标仍为 `trainer_push_model_state_dict` / `generator_pull_model_state_dict`。历史 #5268 的 H100 数字只证明当时 group-loading 改动，不是当前 transport/load-mode 重构后的基准。

## 固定证据与使用边界

本页保留官方 `485c065cb248863bf2e2c65588becd6d7a8bcf83` 的固定历史证据；2026-11-18 新实现按 `361ae5df6280e578614026b206d801d6ea1baf98` 逐项复核，见本页增量。完成选定调用链与教程阅读；本轮没有安装或运行 TorchTitan，未在 HCU 验证。上游报告的测试与性能不等于本工程实测。

- [torchtitan/rl/trainer/trainer.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/rl/trainer/trainer.py)
- [torchtitan/rl/generator/generator.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/rl/generator/generator.py)
- [torchtitan/rl/generator/vllm/model_wrapper.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/rl/generator/vllm/model_wrapper.py)
- [torchtitan/rl/actors/monarch/README.md](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/rl/actors/monarch/README.md)
- [tests/rl/unit_tests/cpu/test_vllm_wrapper.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/tests/rl/unit_tests/cpu/test_vllm_wrapper.py)
- [tests/rl/unit_tests/cpu/test_trainer_loop.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/tests/rl/unit_tests/cpu/test_trainer_loop.py)

- [PR #5107：描述、review、评论及 diff](../../upstream/prs/pytorch--torchtitan/PR-5107.md)
- [PR #5268：描述、review、评论及 diff](../../upstream/prs/pytorch--torchtitan/PR-5268.md)

## 权重同步之外的生成故障

当前生成器区分单请求 admission/generation 异常与 engine loop 故障，失败返回和 request 清理不能替代权重更新资格。同步测量期间若出现请求失败，记录成功率与失败分布，避免以完成请求减少造成的显存/耗时下降冒充优化。当前请求故障/路由释放细节见 [TitanRL](../topics/titanrl.md)。

## 本次补充的实现与测试依据

- [torchtitan/rl/actors/monarch/system.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/rl/actors/monarch/system.py)
- [torchtitan/rl/generator/engine_loop.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/rl/generator/engine_loop.py)

- [tests/rl/unit_tests/cpu/test_engine_loop.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/tests/rl/unit_tests/cpu/test_engine_loop.py)


## 2026-11-18 固定主线复核

按 `361ae5df6280e578614026b206d801d6ea1baf98` 的实际消费者和来源测试设计复核：

默认同步已从 TorchStore 专用路径改为 `ModelStateDictTransport`（NIXL，可选 Mooncake）：trainer 将可训练参数与 buffers 按 generator rank 的 shard intersection 预先排到注册 pinned CPU staging，generator 各 rank 直接读到 prefetch buffer，再在加载时 unpack。它无 StorageVolume/key，也不保留 trainer 持久 GPU 快照，但 **trainer pinned staging 重新出现**；旧“无自有 CPU mirror”只适用显式 None 的 TorchStore 路线。`gpu_fetch` 当前仍要求 None，不能把两种后端的容量相加/互换。

loader 抽到 `rl/generator/model.py::ModelStateDictLoader.load`，逐 FSDP group 的显存控制仍适用；trainable 参数必须被本次 fetch 填满，frozen 参数来自匹配的初始 checkpoint。LoRA 等混合 group 在重新分配 shard 后先回填 frozen 值，避免 all-gather 未初始化 base；纯 frozen group 可跳过。generator prefetch 因而主要覆盖 trainable 参数与 buffers，不再无条件等于完整模型权重副本。

初始化规划检查完整、不重叠的 shard 覆盖与 dtype，拒 Partial/uneven StridedShard。push 先完成 stage copy，pull 全部完成后下一 push 才能覆写；packed load 的 copy 也必须完成后才能再读到同 buffer。transport read 超时仍有在途写，来源要求重启而非复用污染 buffer。drain=True 现在由 engine loop 自身排空 admission，False 才 hot-swap，接口见[RL专题](../topics/titanrl.md)。

CPU transport 测试覆盖 HSDP→TP、packed/replicated pieces、缺失/重叠 coverage、混合 dtype/不匹配及 layout 拒绝；模型 loader 的相关测试已从 vLLM wrapper 专用层迁到公共生成层。这里只阅读设计，没有运行上游 CPU、RDMA或设备测试，也未复测历史 H100 性能。

固定入口：[torchtitan/rl/MODEL_STATE_DICT_TRANSPORT.md](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/rl/MODEL_STATE_DICT_TRANSPORT.md)；[torchtitan/rl/model_state_dict_transport.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/rl/model_state_dict_transport.py)；[torchtitan/rl/generator/model.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/rl/generator/model.py)。本次未安装或运行上游测试/训练，没有 HCU 设备实测结论。
