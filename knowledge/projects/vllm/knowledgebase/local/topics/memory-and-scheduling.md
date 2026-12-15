---
id: engines/vllm/memory-and-scheduling
title: vLLM sleep、KV 与调度：训练共卡的内存和数值交接
engine: vllm
kind: authored
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-reading
runtime_validated: false
reviewed_on: '2026-12-15'
coverage: reviewed implementation chains and official guides; not all models, backends
  or HCU runtime qualification
sources:
- source: vllm-project-vllm
  path: docs/features/sleep_mode.md
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: a1df1758ab6e678083f4d4f5f6f04fcbd05b2bec395b247a3586ef40d8deaa58
- source: vllm-project-vllm
  path: docs/design/hybrid_kv_cache_manager.md
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 050fc242900d2980338072f34c2a8323c52767056cb44b7b879a96ec4f8d9e20
- source: vllm-project-vllm
  path: vllm/model_executor/model_loader/base_loader.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 3139ad5e6e5b0acdc0e0e789fe9a6198af7832d6f165cba6a160fc62f630e394
- source: vllm-project-vllm
  path: vllm/device_allocator/sleep_mode_backend.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: ca17820dd119a60927b8e62a89ade7fb758810356a84b5b752d35d354747bd57
- source: vllm-project-vllm
  path: vllm/v1/worker/gpu_worker.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 24f8db8a5b24a398a3b53bbaa61049c7f6e86cb7ed0e3140796203e23ea84614
- source: vllm-project-vllm
  path: tests/v1/worker/test_sleep_mode_backend.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 4908229b5d2f4e5775b3f47d80df87b2204c471a66acdd25e8fd47ac7a983090
- source: vllm-project-vllm
  path: vllm/config/scheduler.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 02ce9d87637480e58250124dd2a3472fb68823d051c5a5083532926e5f416cd4
- source: vllm-project-vllm
  path: docs/features/sleep_mode.md
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 7f8d19a6a7eeea565a9339bae555b6deb36c5f02087342087b4b1de85dfb0342
- source: vllm-project-vllm
  path: docs/design/hybrid_kv_cache_manager.md
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: f42303bb084b577e899f4165e1bf8f48cb2f464f2ece52f07d362d664b983d2b
- source: vllm-project-vllm
  path: vllm/device_allocator/sleep_mode_backend.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 4c90c6aa44b50dc5bbdd6b09d1e6a91d56d3481a109a8d7f8cc351927401196b
- source: vllm-project-vllm
  path: vllm/v1/worker/gpu_worker.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: a60f9d8c4935eb8e8949ea706a5922aae5df711c32599236319e6b145ad404da
- source: vllm-project-vllm
  path: vllm/v1/core/kv_cache_manager.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 62c24c6c5143c7b1dcd7831180dcd1e0285d258e7ddf4d6c67e071f0a9077d05
- source: vllm-project-vllm
  path: vllm/v1/core/sched/scheduler.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 6fa70af3d7c7eeddea72a794a79e96d1de4ae0e1d982b64b0891071dfdc79dee
- source: vllm-project-vllm
  path: vllm/config/scheduler.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 69aaaef2a78e889b5e1e0e0dd8180455f8c6d368f6663c43d634417b816fea28
- source: vllm-project-vllm
  path: tests/v1/worker/test_sleep_mode_backend.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 65eefb257fd2412f202934fb836f809c1af628f5e8e1622bf005ad78234e8540
- source: vllm-project-vllm
  path: tests/model_executor/test_sleep_mode_tensor_ownership.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: ce09e53cd474b9da712bb3ae602998a140dfbf8938bfef7de2252ff6ffaab509
- source: vllm-project-vllm
  path: examples/rl/rlhf_async_new_apis.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: b422474b8ae8d7d6b5e7fb52fb5e7ba50bbd48c79be76f1b856502cfe0fe1fae
- source: vllm-project-vllm
  path: vllm/v1/executor/cuda_checkpoint_executor.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: f409c6914fe1385e5a832f69a111cd72048ee6a3e195743506b932294e43fc43
- source: vllm-project-vllm
  path: tests/v1/executor/test_cuda_checkpoint_executor.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 84a5e9a1204e182d3943e5890ac55699d5ac71aed0dac7c5e8f6e6b79800eb89
- source: vllm-project-vllm
  path: docs/features/sleep_mode.md
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 18549509f4dee4fb2eef008541a634c73a0ad8cbc8ab2199de11032425468b74
- source: vllm-project-vllm
  path: vllm/device_allocator/sleep_mode_backend.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 26f86c753a9eef2e2cbb75b228fc3f05aa59e4546260eef28f3c1b61a25d9316
- source: vllm-project-vllm
  path: vllm/v1/worker/gpu_worker.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 75b922226252564f93c4c40c95a59f55ffc799025c63d0901050e3c19663f342
- source: vllm-project-vllm
  path: vllm/config/scheduler.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 55df4cbe4465c711c7ce26bbe2c49a641331a6d73487d85538e0010c9c4c47f3
- source: vllm-project-vllm
  path: vllm/v1/core/sched/scheduler.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 0d2cf882259bf60fb7d0d2c4eabe135193b8122050c87b9dad27378cd6269f5d
- source: vllm-project-vllm
  path: vllm/v1/core/kv_cache_manager.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 195df05dbe8b2e9b064ea5e050d28c00d5b25956276f465b8d77893d6208e097
- source: vllm-project-vllm
  path: vllm/v1/executor/cuda_checkpoint_executor.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 1f6ff8c7dcfd4161a6cc77a9957b21605166682a650a0319d55f2a2ed4c2a0f2
- source: vllm-project-vllm
  path: tests/v1/worker/test_sleep_mode_backend.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 97c3a682ddac90ce2c553c8361c7728eae41addb1bcea66ac6ab96fa45d9c968
- source: vllm-project-vllm
  path: tests/model_executor/test_sleep_mode_tensor_ownership.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 655b3ac6b4ac396e37c8f45909d3d905cc2556c4b8dded6cc5c8ce4157a02afd
- source: vllm-project-vllm
  path: docs/features/sleep_mode.md
  commit: 5f0a1dd04d9fcfaaf92803aed72a5d69939610c2
  sha256: a72dae73b615322264af26b7c31495e482577c73c08b4a76d46780941c683994
- source: vllm-project-vllm
  path: vllm/v1/worker/gpu_worker.py
  commit: 5f0a1dd04d9fcfaaf92803aed72a5d69939610c2
  sha256: 20f033b62f2c12d1864d5d6740a0e4a294d9084500262afa0b17190075102de9
retrieved_on: '2026-11-18'
---

# vLLM sleep、KV 与调度：训练共卡的内存和数值交接

## 5f0a1dd04d9f 的Graph scratch 与 live tensor 的 sleep 生命周期

启用对应 Graph-memory 选项时，sleep 释放可重新写入的 pool scratch buffer，wake 在相同地址重新映射；这些 scratch 字节不再全部备份到 CPU。仍有 live tensor 的分配继续备份与恢复，Graph executable 保持驻留。该路径依赖 `cumem`、相应 CUDA/ROCm 能力和 Graph，按实际后端核对。测量 GPU 释放、主机备份量和 wake 后 replay 正确性，旧版本关于全部 pool 备份的成本估计按其原版本使用。

[docs/features/sleep_mode.md](https://github.com/vllm-project/vllm/blob/5f0a1dd04d9fcfaaf92803aed72a5d69939610c2/docs/features/sleep_mode.md) · [vllm/v1/worker/gpu_worker.py](https://github.com/vllm-project/vllm/blob/5f0a1dd04d9fcfaaf92803aed72a5d69939610c2/vllm/v1/worker/gpu_worker.py)

本节为固定源码审阅，未执行上游或 HCU 训练。既有章节继续按各自固定版本使用。

## 资源所有权与端到端目标

共卡RL应同时核对训练参数/optimizer/激活、推理weights/KV、图池、communicator、workspace和权重更新副本。最终目标是RL迭代吞吐及可接受policy staleness，不是单看sleep释放百分比或decode token/s。sleep不会替消费者保存optimizer、数据游标或整个分布式训练。

## Sleep 状态和分 tag 恢复

公共LLM/API→engine/executor→`gpu_worker.sleep/wake_up`→`SleepModeBackendFactory`→实际allocator。当前默认`cumem`封装平台allocator；本轮 `b7a65380bc03` 已移除旧 `state()` 和 communicator/graph/compiled-artifact/durable-storage capability 查询，保留机制、支持检查和独立通信控制。旧扩展须按真实接口适配，不能用已删除 flag 或默认 backend 名证明恢复就绪；源码注释里的CRIU/durable规划不等于已有可用实现。

`sleep_mode_backend` 可选择由插件登记的 backend；未登记名称可能到首次使用（如 sleep）才报错，启动成功不是资格检查。CUDA graph offload 和 KV-only discard 另有能力要求，选择一个 backend 名称不能同时满足这些前提。

| 状态 | weights/KV行为 | 适用与代价 |
| --- | --- | --- |
| level1 | weights备份host、KV丢弃 | 之后运行同版本；必须有host容量与D2H/H2D预算 |
| level2 | 丢弃未保留的parameter storage与KV，备份其余load期状态 | 之后安装新policy或reload；醒来未load前不可生成 |
| 部分wake | 先`tags=["weights"]`，更新后`tags=["kv_cache"]` | 减少接收weights与KV同时驻留的峰值；确认所有组件状态 |
| KV-only discard | completed pause且resident资源满足后释放KV | weights保留，恢复后需要重算KV；backend需支持selective discard |

level2的冻结参数保留选项按运行时parameter-name glob匹配，不按checkpoint名字或requires_grad自动过滤；trainer须同时省略这些updates，loader/postprocess不能换掉其storage。冻结draft/scale等保留是否正确需结合模型owner，不将其作为所有RL默认。

## 图池、通信与平台限制

默认sleep不意味着所有graph/communicator显存都释放。`sleep_mode_offload_cudagraph`按文档要求default cumem、CUDA/ROCm与实际graph池，付出pinned-host备份及copy；池外graph executable仍可能驻留。恢复同地址/comm handles是否有效需真实backend回归。

`enable_nccl_comm_suspend`是实验性选项，官方要求NCCL≥2.29.7，旧库保留buffers并warning。HCU不能仅因提供RCCL就自动启用，必须核对相应API/symbol、fork和运行测试。官方ROCm sleep还受`VLLM_ROCM_SLEEP_MEM_CHUNK_SIZE`影响，大chunk更少操作但可能更易OOM，当前教程默认256MB；HCU取值需匹配DTK和测量，不能照搬AMD结论。

官方新增实验性 `CUDACheckpointExecutor`，在普通 level1 sleep 后保存剩余 CUDA 进程状态；它要求 Linux/NVIDIA、cumem、专用 worker 及受限的单节点 TP，拒绝外部 KV/权重传输等组合，并不提供训练 checkpoint 或模型切换。源码在失败时终止 worker，避免部分 rank 恢复后继续服务；部分 tag wake 也须先恢复整个 CUDA 进程。它与默认 allocator 的 graph-pool offload 是不同机制，不能扩写成 HCU、任意通信库或生产长稳已经支持。

## Token 预算、抢占与异步在途

V1 scheduler按token预算、request状态与KV可用blocks推进。`max_num_batched_tokens`、`max_num_seqs`、model长度与chunked prefill改变每步输入，需同时看prefill/decode、队列和内存；microbenchmark不能代表RL真实长度分布。

新增 `max_num_inflight_kv_loads` 限制异步 KV load 持有的 slots：计算 load 进行中、已完成但等待运行，以及尚未结束的 aborted loads。显式设置后可在 running batch 满时提前发起受支持的异步 load；默认 `None` 保持原来的发起时机。它不扩大实际 running batch 或 graph 容量，也不消除等候请求占用的 KV，需测首 token、尾延迟和驻留峰值，不能只把传输重叠视为净收益。

KV不足时preemption/recompute会增加工作。异步调度包含inflight/stale output与延后block-free，未完成GPU写入前复用block会污染新请求；不能通过去同步“优化等待”而破坏ownership。睡眠/权重更新须与pause完成和request处理对齐，HTTP已响应与所有设备工作结束分别核对。

吞吐曲线应包含最长response/slow replica、preempt次数、recomputed tokens、prefix hit、weight-sync等待、policy staleness与训练步时。训练更快但rollout重算/传权更慢可能没有端到端收益。

## 混合 KV 模型

当前 `prefill_schedule_interval=N` 覆盖所有 prefill，包括已接纳长 prompt 的后续 chunks；间隔步完全留给 decode。长 prompt 完成 prefill 可能需要接近 N 倍调度步，选择该参数时同时看首 token、decode 和 RL 尾延迟，不能仅按 DP 单步均衡判断。

GPU worker 在 sleep/discard KV 前注销 KV-transfer connector 的 cache registration，恢复 KV tag 后再注册；只恢复 weights 不应提前暴露旧 KV 地址。allocator 返回不自动完成外部 connector 的存储所有权，远端 KV transfer 与 sleep 切换需独立验证。初始化也提前创建 matmul/biased-linear handle 再采集基线，避免遗漏底层库直接申请的内存；HCU 分配行为另查。

full attention保存全历史；sliding-window仅需有效窗口，SSM/混合模型还含独立state。官方hybrid-KV设计文档明确它基于历史提交并可能变动，源码当前`KVCacheManager`/coordinator/spec为最终依据。

估算不能一律总层数×序列长度：需按真实KV group、head/dim/dtype、TP分片、window、state和padding/page开销分别算。不同attention类型组的页大小约束会引入padding；文档的group page size与单层`KVCacheSpec.page_size_bytes`不是一个数量。

prefix cache是有效模型版本下的已有计算，不等于任意weight update之后仍有效。refit/wake后清理旧KV及相关connector状态，remote-KV异步失败/转移仍需协调。缓存命中和warmup与冷启动分开测。

## 实际 loader 的 sleep/wake 与缓存驻留

固定 `b7a65380bc03` 在释放显存前调用绑定 loader 的 `on_sleep(level)`，恢复并同步后调用 `on_wake_up(tags)`。未覆盖这两个方法的 loader 默认无动作；自定义 `load_model` 还须 `bind_model_loader`，否则收不到 hook。level1 权重 tag 已恢复时可以重新开放相应外部读取，level2 只重新分配存储，应等完整 reload/post-load 成功后再开放 RDMA 等读者；wake 回调不能当作新 policy 已安装。

无显式 weights 的 `reload_weights()` 可委托 loader 的 `reload_model`；覆盖它的 loader 沿用原实例，以保存 sleep/wake 状态，默认实现保持既有获取/加载路线。模型换代/shutdown 还需解绑，不将 hook 存在推断成自定义 loader、HCU IPC 或任意外部缓存已验证。

混合 Mamba prefix cache 的旧状态回收现分未缓存、deprioritized 和普通 LRU 三层；完成请求的较深 tip 可降级至少两轮之前的状态，紧邻前驱、共享分叉等保留普通 LRU，降级仍保留 hash 直到复用。缓存命中与物理释放分开判断，不能由状态进入较低优先级推断显存已归还。新增 `async_scheduling_depth` 和 PP chunk 下界也改变在途/批次形状；只有实际任务需要时再核对该版本配置和请求尾延迟，不作为 HCU 通用默认调参。

## 数值、诊断与回退

当前混合 Mamba/full-attention 文档已说明 block-boundary Mamba state prefix caching，仍需核对具体模型、block size 和 state；不能推广到任意 token 位置恢复。cascade attention 则已移除，`KVCacheManager.get_num_common_prefix_blocks` 仅为外部 scheduler 保留接口、固定返回各组0；不能从这个0推断整个 prefix cache 没有命中，或继续按旧 cascade 机制解释收益。

固定token输入对比sleep前后、分tag恢复后及两轮weight更新后的logits/logprob；覆盖量化scale、buffers、frozen weights、draft/target和所有replica。生成token随机不同不必然错误，rank间参数/scale不同、旧KV和错误mask必须定位。

OOM看device实际占用、allocator allocated/reserved、host backup、KV预算、图池和receiver/gather临时峰值；卡住看pause/inflight→每worker状态→communicator与collective→allocator恢复→首次推理。单个`is_sleeping`值不证明全部resource恢复就绪。

worker sleep-backend与tensor-ownership测试是状态/接口回归，真实模型、多rank、HCUallocator/通信需现场验证。失败回退到已验证backend、禁用实验comm/graph offload或训推分离，恢复可信policy与KV后再开放生成；不要只重启进程并沿用不一致的样本版本。

## 固定证据与验证范围

- [docs/features/sleep_mode.md](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/docs/features/sleep_mode.md)
- [docs/design/hybrid_kv_cache_manager.md](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/docs/design/hybrid_kv_cache_manager.md)
- [vllm/device_allocator/sleep_mode_backend.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/device_allocator/sleep_mode_backend.py)
- [vllm/v1/worker/gpu_worker.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/v1/worker/gpu_worker.py)
- [vllm/v1/core/kv_cache_manager.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/v1/core/kv_cache_manager.py)
- [vllm/v1/core/sched/scheduler.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/v1/core/sched/scheduler.py)
- [vllm/config/scheduler.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/config/scheduler.py)
- [tests/v1/worker/test_sleep_mode_backend.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/tests/v1/worker/test_sleep_mode_backend.py)
- [tests/model_executor/test_sleep_mode_tensor_ownership.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/tests/model_executor/test_sleep_mode_tensor_ownership.py)
- [examples/rl/rlhf_async_new_apis.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/examples/rl/rlhf_async_new_apis.py)

本页在 2026-11-04 阅读上述固定源码和教程；官方接口、上游测试内容、HCU 分支支持及现场实测分别判断。本轮没有执行 GPU 测试，也不宣称覆盖全部模型或 transport。更新时复核总览、两个机制专题、训练框架适配器、调用方测试与 Skill；普通查询可继续追在线 PR 和固定源码，不能将查询缓存自动升级为共享结论。

- [vllm/v1/executor/cuda_checkpoint_executor.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/v1/executor/cuda_checkpoint_executor.py)

- [tests/v1/executor/test_cuda_checkpoint_executor.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/tests/v1/executor/test_cuda_checkpoint_executor.py)


## 2026-11-18 固定主线复核

以下按 `a2915755bf1dcaf80623e36d079713bfb190c1e7` 实际消费者说明，旧固定证据仍保留其版本范围。

### Level2 的真实保留对象与插件接口

`SleepModeBackend.suspend` 不再接 level，而接更新后会重写的 parameter **storage 地址集合**；level1 传空集合。CuMem backend 对 weights/runtime/cudagraph 分配按这组 discardable 决定备份；旧第三方 backend 若仍解释实参为 level，需要适配真实接口，不能仅登记同名类。

level2 除未保留 parameters 外，还保留模型 load 期分配的非参数状态，包括未注册 buffer 的普通属性、closure tensors 和 pointer tables，并恢复同地址；混合参数/其他 tensor 的 allocation 可能整体备份。derived-from-weights tensor 在醒来时仍是旧值，必须由 post-load processing 重建。KV/workspace scratch 内容未定义。更新须覆盖全部未 preserve 的参数，不能因参数这轮数值没变而省略；例如来源明确 DSV4.1 Engram 除表/scale 外的 wkv 仍需更新。draft 未单独保留时，普通 reload_weights 仅重载 target，不能宣称 draft 已恢复。

### Connector cache、host 内存与调度边界

sleep/释放 KV 默认也 reset connector cache；显式 `reset_connector=False` 保留它，只适用于权重身份仍一致，或请求按 policy version 使用 cache_salt。块 hash 本身不包含 weights。reset cache 不会归还 connector 的进程内 CPU pool；来源 Mooncake standalone-store 可在 sleep 时独立停止/重启同址 pool，但 KV 丢失、各 rank local buffer 仍驻留，不能把缓存清空量当实际内存回收。

`max_async_kv_loads_per_step`（默认 None、实验）限制每调度步**启动**异步 load 的数量，`max_num_inflight_kv_loads` 限制**持有**数量，两者与 running/graph 容量不同；async waiting 独立排队，避免限速挡住普通请求。`encoder_cache_size` 现在可配置，单位为可驻留 encoder-output token，和单步 encoder work budget 不同，并占用从 KV 预算划出的 GPU 内存。

`cache_aware_admission_window=0` 默认关闭；开启仅在 prefix cache+FCFS 和指定 KV usage 阈值下，对窗口内普通、尚未计算的 waiting 请求按缓存前缀排序。blocked/部分已算请求保持位置，窗口外不动；每步探测有成本，顺序变化也有公平性代价，需看完整请求分布和尾延迟。prefix probe 不持有/分配 block，不代表请求已获资源。

扩展 KV 的 sizing warmup 在 enforce_eager 下仍可运行；先释放 warmup garbage blocks、清掉失效 block-table IDs，再测 transient peak，不能将先前暖身分配全计作常驻或把 unmapped ID 留给会读整 tile 的 kernel。部分恢复、connector registration 与异步结果仍按每 rank/请求身份验收。

固定入口：[docs/features/sleep_mode.md](https://github.com/vllm-project/vllm/blob/a2915755bf1dcaf80623e36d079713bfb190c1e7/docs/features/sleep_mode.md)；[vllm/device_allocator/sleep_mode_backend.py](https://github.com/vllm-project/vllm/blob/a2915755bf1dcaf80623e36d079713bfb190c1e7/vllm/device_allocator/sleep_mode_backend.py)；[vllm/v1/worker/gpu_worker.py](https://github.com/vllm-project/vllm/blob/a2915755bf1dcaf80623e36d079713bfb190c1e7/vllm/v1/worker/gpu_worker.py)。本轮没有安装、运行上游测试或执行 HCU 训推验收。
