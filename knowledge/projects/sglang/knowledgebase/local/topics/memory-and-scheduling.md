---
id: engines/sglang/memory-and-scheduling
title: SGLang 显存与 rollout 调度：睡眠、KV、prefix 与数值边界
engine: sglang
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
- source: sgl-project-sglang
  path: python/sglang/srt/managers/scheduler_components/weight_updater.py
  commit: b7b58a515355e17c1b019c16989f149f260bb3ca
  sha256: ca53f1ea93c2c7695c0d33b9a5d5c221c3677097b1cd339faf79f59e29894097
- source: sgl-project-sglang
  path: python/sglang/srt/distributed/communication_op.py
  commit: b7b58a515355e17c1b019c16989f149f260bb3ca
  sha256: c979f66fec536cba513fe642e1aeb1bc35f35f074c029811eb30a56e449f759e
- source: sgl-project-sglang
  path: python/sglang/srt/weight_cache/ipc_loader.py
  commit: b7b58a515355e17c1b019c16989f149f260bb3ca
  sha256: a464f6a9399dc5e9d3944351e3222a058d5cf3cf1f59ee3b2d9aab08d3502c85
- source: sgl-project-sglang
  path: python/sglang/srt/weight_cache/transport.py
  commit: b7b58a515355e17c1b019c16989f149f260bb3ca
  sha256: 2aec9d5eddfb8271d2e846a389339a70d7a592c3d8fa6f27f0974049df5e7f2e
- source: sgl-project-sglang
  path: docs/docs/advanced_features/hicache_design.mdx
  commit: b7b58a515355e17c1b019c16989f149f260bb3ca
  sha256: 1b3a1d12a4ab443d3392fa8654aa59a66bd3fdfeb0b81b7ee4761e9ff5204ffc
- source: sgl-project-sglang
  path: docs/docs/advanced_features/sglang_for_rl.mdx
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 68ed10e2b44ce57413380df288feb3dc0b1f8a6b650589cf6ba97a340566b20f
- source: sgl-project-sglang
  path: docs/docs/advanced_features/session_radix_cache.mdx
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 0b50a3e5b8b5e97d3ce035801d18183ce1fa06dba9f6644f9c0f75bc0bf748cd
- source: sgl-project-sglang
  path: docs/docs/advanced_features/hicache_design.mdx
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: ae39e8f6086a763f32d34debbf879db58cbae6397514121bbaecf200bae51e8b
- source: sgl-project-sglang
  path: docs/docs/basic_usage/sampling_params.mdx
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: e3bd51e0d6d8ddcdf805fa275a40dac150cdd16f5fd7fdbb425f9330eb52e84e
- source: sgl-project-sglang
  path: python/sglang/srt/managers/scheduler.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: d6158d7d4271ef93991e69965f101a183b63f33baa041468cf83355a24d474f0
- source: sgl-project-sglang
  path: python/sglang/srt/managers/scheduler_components/weight_updater.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 2e65bb16c08c45f126666e2109d8fdf3139e37fccc9b889a6e4f4692bd8b1032
- source: sgl-project-sglang
  path: python/sglang/srt/utils/torch_memory_saver_adapter.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 139937ef272be19ddc48e0c5024d7860fa74f7321b4479694c234408b4c60f12
- source: sgl-project-sglang
  path: python/sglang/srt/mem_cache/radix_cache.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 7ab514985b18b9a799f5f02190820168080b47bb81d2dd1754448bc8e6c824c5
- source: sgl-project-sglang
  path: python/sglang/srt/mem_cache/memory_pool.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: ea1e9bc0c261fe0b129a33c22d5a2ce9b872762b38647fb3d43bb2c7992e76ef
- source: sgl-project-sglang
  path: test/registered/rl/test_multi_instance_release_memory_occupation.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: af97eca5bb9d28fc5cbe5312054c6f6f90fd3928317e8c06b3bb594849cb4a9d
- source: sgl-project-sglang
  path: python/sglang/srt/model_executor/model_runner_components/load_model_utils.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: b0692d6490bf0cde214a99173320cfc03748a8f53795dc36fce7fe2f053fc238
- source: sgl-project-sglang
  path: python/sglang/srt/weight_cache/ipc_loader.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 36b3e6d1cd3fe4a8ac8f2bc0fe7d796947136a7aee59ad801ca3fcdc3abcc237
- source: sgl-project-sglang
  path: python/sglang/srt/weight_cache/protocol.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: d42733448d27904f0fdfedb37fc190f3739fd77decec22b396738bc516bf38fb
- source: sgl-project-sglang
  path: test/registered/unit/model_loader/test_weight_cache_protocol.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 0c9278784590e6929a01877d1f621d644f5458901a3bcea98162c8c5247a12df
- source: sgl-project-sglang
  path: python/sglang/srt/mem_cache/allocator/base.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 12047207f6112562861e6fa086377714a349e2818817ac9e61c0321aea388ee4
- source: sgl-project-sglang
  path: python/sglang/srt/managers/schedule_policy.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 9918505c8ba291f781a516a9bdc62cc836570fcdfca8e41066591296c97e043e
- source: sgl-project-sglang
  path: python/sglang/srt/managers/schedule_batch.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 38fab79d64ca54870ab2308b525187beeecb74c405ef38359b8f2928123597cd
- source: sgl-project-sglang
  path: python/sglang/srt/mem_cache/kv/state_storage.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: c44140a10cd83422753090d5c1b45628d2a8de5d92fccc2d657de5ae2124b255
- source: sgl-project-sglang
  path: python/sglang/srt/mem_cache/kv/router.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 4ae69633da6f617a676c0d25c53a3d7ead01d77cf697e40ee4379f377ca883b5
- source: sgl-project-sglang
  path: python/sglang/srt/mem_cache/kv/alloc/id_space.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: b1448cb7588ef5c6fdd28dd422808411d5259b00c6efe984dd95b7920fa455a9
- source: sgl-project-sglang
  path: python/sglang/srt/mem_cache/kv/memory/views.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 36d759c15e5046be3e19d5ca1a44db49d2201e2dc753bec7ad8ab46383f53b4e
- source: sgl-project-sglang
  path: python/sglang/srt/mem_cache/hicache_storage.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 8122dcd8c12c9416f7b4329215df735f0d87809fe6065093c213df3df4744f34
- source: sgl-project-sglang
  path: test/registered/unit/mem_cache/test_kv_layer_router.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 48fc3130fbecf6e32f9a442046c8680c7177be8d2d9b1fd14b65d0e7ef312f75
- source: sgl-project-sglang
  path: test/registered/unit/mem_cache/test_kv_layer_router_parts.py
  commit: fd19cfb660f42bd3ceb6df7598bd343572e30d2c
  sha256: 78f882d079b06c35582252dd44f86d6aa3b5d696b1097a77b5b8b049ba2a74ac
- source: sgl-project-sglang
  path: docs/docs/advanced_features/sglang_for_rl.mdx
  commit: 78b8523f77ea6b930d065c9dd128a97b222a35c9
  sha256: 913fc4f4726b9ff0160fe66e2d3bd06fca561c780ddc378c0b29d80fac16c05a
- source: sgl-project-sglang
  path: python/sglang/srt/entrypoints/http_server.py
  commit: 78b8523f77ea6b930d065c9dd128a97b222a35c9
  sha256: 4f12b6f21438c4493a122fc940c14ba275f11e9778bf211731c6a623327e88b9
- source: sgl-project-sglang
  path: python/sglang/srt/utils/auth.py
  commit: 78b8523f77ea6b930d065c9dd128a97b222a35c9
  sha256: 523c96a107548ce1b3871b5fe8191faa797085225030acbb9e3839ff4cac4fcd
- source: sgl-project-sglang
  path: python/sglang/srt/utils/auth_levels.json
  commit: 78b8523f77ea6b930d065c9dd128a97b222a35c9
  sha256: ecb5585cdf47c833231e44daf0355ef20ea7ab2583d171f95569359a99623ce1
- source: sgl-project-sglang
  path: python/sglang/srt/managers/scheduler.py
  commit: 78b8523f77ea6b930d065c9dd128a97b222a35c9
  sha256: 3c2d691b22613a2c036d01105ada28bc39801251c51db5cb44f7cce5170bb653
- source: sgl-project-sglang
  path: python/sglang/srt/managers/scheduler_components/weight_updater.py
  commit: 78b8523f77ea6b930d065c9dd128a97b222a35c9
  sha256: 964e30afb6782e2acdd04579b063f1da73e82081240b97645d84cf42b3cadbea
- source: sgl-project-sglang
  path: python/sglang/srt/managers/tokenizer_control_mixin.py
  commit: 78b8523f77ea6b930d065c9dd128a97b222a35c9
  sha256: 8a0f84925b61487add6ba8332e290992dea017c3c084aeeb2d00d1f8cb8c861e
- source: sgl-project-sglang
  path: python/sglang/srt/mem_cache/kv/router.py
  commit: 78b8523f77ea6b930d065c9dd128a97b222a35c9
  sha256: cb87d056b2e4e43fcf6446de8354b42ace799eaa97f7cf18b824c708f1c01826
- source: sgl-project-sglang
  path: python/sglang/srt/mem_cache/kv/alloc/id_space.py
  commit: 78b8523f77ea6b930d065c9dd128a97b222a35c9
  sha256: de80cddfa18bb2c5232fc187edc3a3e76c8e7034b2e06b0562b0bfa38ad11935
- source: sgl-project-sglang
  path: python/sglang/srt/mem_cache/kv_weight_version_tracker.py
  commit: 303484f3da5789f0a405bc8cfc158dff6d3791b8
  sha256: 0cd0c450a5dfb03b051a1b05a97d0723baf3d21f84f2c7b16233493c5e195c3b
- source: sgl-project-sglang
  path: python/sglang/srt/mem_cache/memory_pool.py
  commit: 303484f3da5789f0a405bc8cfc158dff6d3791b8
  sha256: 4e21fa5fd06be889748476d70d39e94ee4adf2cac8e8bf3907aae635b3ca3c75
- source: sgl-project-sglang
  path: python/sglang/srt/managers/scheduler.py
  commit: 303484f3da5789f0a405bc8cfc158dff6d3791b8
  sha256: 340e0e00f109ee43eff4394381b512fbc9aeeb4d94e9abd7d2258c6db84c3ec1
- source: sgl-project-sglang
  path: python/sglang/srt/managers/scheduler.py
  commit: cb2d3a4be5aa58d599495be943359acd1d437ee8
  sha256: 8a711ae1329b0932cd21e3f2c95cd8db74f0a5a52a2cd9a768b273ed49a2f36d
- source: sgl-project-sglang
  path: python/sglang/srt/mem_cache/radix_cache.py
  commit: cb2d3a4be5aa58d599495be943359acd1d437ee8
  sha256: 82cf08fa087bfe91a9302f5ab63f1c6d3b0925a35105491abcbaaa2bcf0b5d18
- source: sgl-project-sglang
  path: python/sglang/srt/managers/schedule_policies/planner.py
  commit: cb2d3a4be5aa58d599495be943359acd1d437ee8
  sha256: a74b49e088fbbba89ba7bfb55e3a565e06e9f2fbde6250092db54c4ff4dfb0f0
- source: sgl-project-sglang
  path: python/sglang/srt/managers/schedule_policies/rankers/lpm.py
  commit: cb2d3a4be5aa58d599495be943359acd1d437ee8
  sha256: 6ba100fd96c7ad47e489c7a6ed6fccc79f801c876e6489ce3ff7e1f34e50f49e
retrieved_on: '2026-11-18'
---

# SGLang 显存与 rollout 调度：睡眠、KV、prefix 与数值边界

## cb2d3a4be5aa 的按 SchedulePlanner 追调度实现

当前 Scheduler 使用 `schedule_policies.planner` 和 `schedule_policies.rankers.base.prefill_work`。升级时从实际导入链查策略、资源估计和 radix-cache 消费者；旧单文件路径的历史解释需对照所选策略。多实例释放测试和 allocator/radix-cache 的结果分别核对实际 rank 与请求身份，目录拆分本身不证明公平性或峰值显存改进。

[python/sglang/srt/managers/scheduler.py](https://github.com/sgl-project/sglang/blob/cb2d3a4be5aa58d599495be943359acd1d437ee8/python/sglang/srt/managers/scheduler.py) · [python/sglang/srt/mem_cache/radix_cache.py](https://github.com/sgl-project/sglang/blob/cb2d3a4be5aa58d599495be943359acd1d437ee8/python/sglang/srt/mem_cache/radix_cache.py)

LPM ranker 根据配置先比较请求 priority，再处理临时降优先级和匹配前缀长度；未启用 priority 时以匹配长度及临时降级标记排序。评估吞吐与尾延迟时使用同一请求集，并保留请求身份和队列顺序。

[python/sglang/srt/managers/schedule_policies/planner.py](https://github.com/sgl-project/sglang/blob/cb2d3a4be5aa58d599495be943359acd1d437ee8/python/sglang/srt/managers/schedule_policies/planner.py) · [python/sglang/srt/managers/schedule_policies/rankers/lpm.py](https://github.com/sgl-project/sglang/blob/cb2d3a4be5aa58d599495be943359acd1d437ee8/python/sglang/srt/managers/schedule_policies/rankers/lpm.py)

本节为固定源码审阅，未执行上游或 HCU 训练。既有章节继续按各自固定版本使用。

## 共卡训练的资源问题

生成服务峰值由权重、KV、图池、attention/MoE workspace和接收buffer组成。训练optimizer、激活和通信同卡驻留时，两个各自能跑的组件合起来可能OOM。先识别当前consumer是共卡轮换、独立训推设备还是异步重叠；不同布局分别决定release、refit和调度，不能采用同一个内存比例。

## release/resume 的真实调用链

Engine/API控制请求→Scheduler→`SchedulerWeightUpdaterManager.release_memory_occupation`→`TorchMemorySaverAdapter.pause(tag)`；恢复走adapter.resume并恢复模型静态buffer。release 要求 `is_fully_idle`；paused 时可按实现忽略普通 waiting，但持有 KV 的等待请求仍会阻止 idle。还要排空 running/last batch、overlap result queue、PP microbatch、PD receiver、decode offload 以及 HiCache loadback/prefetch/write-back 等实际工作。health-check 的空闲判据与这里不同；健康探针成功或 pause 标志不能证明可释放内存。

源码当前处理`kv_cache`、`weights`和`cuda_graph`等memory tags；教程表格主要列weights/KV，选用tag仍以实际fork和`io_struct`约束为准。manager 当前显式备份/恢复的是 target runner 的 named_buffers，并非所有 target/draft 状态的统一快照。实际控制请求组的 CPU barrier 与 device synchronization 参与交接；“仅参数回来了”仍可能缺scale/RoPE或其他角色的状态。

`TorchMemorySaverAdapter.create(enable=True)`在所需package缺失时抛导入错误；未启用时选择Noop adapter，pause/resume不会节省显存。必须看实际adapter与前后占用，不能看到API返回就写内存验收通过。当前weight-cache共享模式会显式禁止释放/恢复weights，避免IPC peers引用已释放storage；这种场景应选择兼容部署，不绕过断言。

tag 操作不是原子事务。历史 `78b8523f77ea` 在动作前统一记账；本轮 `b7b58a515355` 只对尚未释放的 tag 执行 release、对已释放的 tag 执行 resume，并在该 tag 成功后更新记录，避免重复动作或失败前错误记账。前一 tag 仍可能已完成而后一 tag 遇到 weights 门禁或底层异常，因此应保存每项实际完成点，由既有恢复 owner 对账，不能将重复请求支持理解成任意失败后默认全量重放都安全。在线 refit 还可能因派生权重缓存被拒绝，参见 [加载门禁](weight-update.md#在线更新的门禁与派生权重)；单独 flush 旧 KV 不解除该限制。

## 共享权重与sleep的边界

当 `weight_cache_mode` 非 off 时，加载配置切到 `IPC_CACHE`；成功路径把 daemon 已处理的权重映射给 client，并在模型上保留 tensor 和 transport 引用。加载 helper 在这种模式下关闭 weights CPU backup。它与复制一份参数后各自训练/睡眠的布局不同，不能将共享 storage 计作每个进程可独立回收的权重。

该 loader 在接触 daemon 前检查量化白名单：当前仅未量化和有 block-size 配置的 FP8 分支通过，不包括 per-tensor FP8 或任意其他量化。映射时校验已有参数/buffer 的 shape/dtype，残留 meta tensor 会报错，并避免重复量化 postprocess；这些检查不等同所有模型、并行组合和 HCU 平台的数值验收。

client 仅在 daemon 确实缺席时允许磁盘 fallback；连接拒绝、配置不匹配或传输失败都报错，daemon 模式也不允许缺席后另载一份权重。本轮 `WeightCacheModelLoader` 替代旧 `IpcModelLoader`，torch_ipc 在 daemon 死亡时仍终止 client；vmm_fd 的 client 自有 CUDA VMM 映射保活，因此只告警并继续。缺 PID 时仍跳过 watchdog，不能宣称必有死亡检测。两条路线均不提供模型版本或训练 checkpoint 恢复，不能用进程仍存活证明可继续新一轮 refit。

## 调度、partial rollout 与空泡

Scheduler 组装 prefill/decode batch，CPU 接收、tokenization、模型执行和输出推进组成完整链。当前请求显式登记已启动和已处理的 inflight step；只观察 waiting/running 数量不足以覆盖 overlap。`pause_generation(in_place)` 保留在途状态；retract 路线先处理 overlap、offload 和 PD decode 握手，再将可重启请求交给 continue 的重新 bootstrap。

PD prefill 的未完成 mid-chunk 请求当前仍因 KV sender 生命周期被保留，源码明确留下跨更新旧 prefix 的 TODO。因此 partial rollout 的 tokens/logprob、prompt KV spans 和更新后版本要由 consumer 关联；不能把 retract 当成所有模式都完成了旧 KV 清理。

优化时记录prompt/response长度分布、batch token、每副本waiting/running、prefill/decode占比、首token/末token尾延迟、取消/重算率和policy staleness。大量等待可能来自rollout副本不均、最长response、weight-sync barrier或CPU调度；以同shape kernel和单独生成基准分清实现落后与争用。不同并行域的所有重要rank都要有比较窗口。

## Radix prefix 和层次缓存

`RadixCache`按token前缀组织节点，`RadixKey`还带extra_key/cache_salt等隔离信息。节点`lock_ref`保护活跃使用，evict只针对可回收叶子并更新可用KV。缓存命中减少重复prefill计算，但缓存驻留会挤占新请求空间；显存不随请求结束立即归零可能是设计内的prefix保留。

长上下文和重复prompt可参考HiCache层次缓存：GPU/host/可选外部存储之间移动KV，收益依赖命中和传输时延；不能用冷cache与热cache混合测“kernel提升”。相同token前缀不保证跨权重版本可复用；release或refit后的flush、请求引用和session状态需联动。

传统dense-attention KV估算可用层数×真实KV-head数×head-dim×token容量×K/V×dtypebytes，并结合TP分片；MLA、滑窗、SSM/混合attention和量化KV需要各自布局/状态模型，不能统一乘总attention-head。缓存、图池与workspace不同owner独立计账。

HiCache 的外部 L3 router 现在可从 `/get_hicache_l3_cache_layout` 和 startup/server info 获取实际存储 suffix、pool 和 hit policy。`merge_l3_layouts` 要求同 PP stage 的副本一致，收齐全部 PP stage 后合并且 `pp_rank=null`；缺 stage、缺元数据或回复不一致会返回 `enabled=false` 和原因。外部 router 必须拒绝将显式 disabled 当成可推断布局；只有字段整体缺席才表示旧 engine 可走其兼容协议。当前文档限定可导出布局的模型/池组合，不能根据全模型同一 token hash 推定 MHA、分片 auxiliary 或任意量化格式可复用。

存储插件注册按 anchor pool→所有初始 v2 host pools→一次 `on_host_pools_registered()` 完成；后续动态 sidecar 只走 v2，不能重复完成初始化。该 hook 抛错应让 attach 失败。各辅助池有自己的 all-pages、trailing-pages 或 block-groups 命中语义，不能仅按主 KV 的最大 hit 决定恢复前缀。

## typed pool 描述与请求容量

当前 KV pool 为已迁移的 host/HiCache 消费者提供 `get_device_pool_infos`，声明持久 buffer、model layer IDs、KV layout、scale layout 和真实 dtype。MHA 的 K/V head dimension 可以不同；page-major 与 NHD 的描述转换、MXFP8 interleaved scale 及 hybrid 子池的 model-layer 映射都不能靠原 tensor rank 猜。未实现 provider 会明确拒绝；但只承载 recurrent state、而 token KV 已路由到子池的 wrapper 可以合法返回空描述。消费者应沿 router/声明选择池，不能把空 tuple 一概解释成失败后静默退回旧布局；这不是所有格式已经迁移的承诺。

容量判断经 allocator 的 `create_prefill_budget` / `check_decode_capacity` 和 `memory_budget` 的 state-slot 成本分派；窗口能力通过 `has_window_pool` 表达，不能继续按旧 pool 类名分支。原 `allocator/unified_hybrid_swa.py` 已不在当前固定树，本页不沿用该旧文件为当前共享 byte envelope 实现背书。空闲 KV slot、物理字节、state slot、request row 和 memory-saver tag 是不同资源，独立计数不能直接相加。

请求表当前只保存 ID，recurrent/Mamba、short-conv 和 n-gram 状态由 `StateStorage` 管理。acquire 保留已有 slots，后续分配不足时仅回收本轮新分配的 state/tracking slots；不能顺手释放调用前持有的状态。release 只在有效 ping-pong 选择下保留缓存，clear 还要清 checkpoint slot pool，不能只清 radix 树。

`KVLayerRouter` 把模型 layer ID 映射到 typed view 和本地 `view_layer_id`；token KV、state 与 n-gram part 分开，state 的 loadback wait 只有 host 栈启用分层恢复后才发生。out-of-loop 拷贝等待该 part 的最后本地层，无该 part 的 PP stage 不应等待不存在的层。`IdSpace` 将逻辑 slot 与可搬移的物理 row 分开，DCP 写入还含 owner 与 sink-row 规则；自定义 kernel 不能绕过 write/read 转换或用 raw request ID 当物理地址。

Scheduler 的 admission 同时受 pipeline request budget、空闲 req-to-token rows、已持有 rows 和承诺给 beam members 的 rows 约束。持续 chunk 持有自己的 row，不能再次算成全新请求而阻塞回收；waiting 候选前还要检查本轮 prefill token budget 是否已耗尽。看似“还有 KV”并不表示有可接纳 request slot，也不能把重用 row 的请求算作新增容量。观察慢 batch 时同时保存 held/free rows、beam、chunk、PP 与 token budget，避免只放大 max-running-requests。

本轮 admission 还需预留 host loadback 的 gather scratch 后才能排队 H2D；prefix 改变后要重新核对 reserve，避免发起无可消费 workspace 的 loadback。DCP 的逻辑 page padding、recurrent state 的 chunk 对齐与计算 token 预算分别计数；最终 chunk 和中间 chunk 的对齐要求也不同。`calc_priority` 返回新的排序列表，调用者须使用返回值，不能假定 waiting queue 被原地排序。

普通 MHA 的 K/V 合并分配快路显式排除 HIP 和 torch.compile；typed-view 迁移并不等于 HIP 也使用该 fused storage。2026-11-04 固定 fd19 历史版本对应的 layer-router 单测检查复合池的指针/模型层映射、MLA 写入不改全局 layer ID、window 能力；part-router 测试检查分层等待和无 state 层的 stage。这些是该历史版本已阅读的上游测试合同，未在本机执行；当前固定版本已移除旧 layer-router 测试文件，不能沿用为当前覆盖证明。

## 共享传输的驻留与控制组

固定 `b7b58a515355` 的 daemon `auto` 仍选择 torch_ipc，vmm_fd 须明确选择并具备 CUDA VMM/POSIX fd 条件；显式 client 选择与 daemon 不符会拒绝。vmm_fd 导出会打包/复制存储并产生临时峰值，默认1GiB allocation cap 不是整个权重或额外峰值的上限。成功载入的映射由进程级 transport 引用保活至进程退出，删除 model 或清空 allocator 不会回收它；失败加载才关闭本次映射。不能把 CUDA 实现和注释当作 HCU 已通过的 IPC/虚拟内存支持。

release 的 idle 汇总、完成 barrier 现按 `control_request_*` 的真实组执行：local control broadcast 为 attention TP/CP，其余为 TP。Tokenizer 继续合并业务失败；HTTP 成功、某一 rank 的 tag 记录与全部资源下降分别验收。HiCache 外部 L3 的 unified key scheme 还可用 PP stage 的绝对 layer ranges 构造 suffix，router 应读取返回布局，不自行拼接旧 pp_rank 后缀；缺 stage/disabled 的拒绝合同继续适用。

## 数值与恢复验证

固定sampling参数和prompt token后，对照sleep前后、两轮refit前后logits或logprob，再比较随机生成统计。temperature/top-p/stop/eos/logprob定义与训练teacher-forcing路径不同，不能只用greedy token相等来证明RL loss输入等价。

多实例 release-memory 测试在当前源码中仍将 AMD CI 显式禁用，并注明 torch_memory_saver 的 ROCm 不兼容；不能将 suite 注册或教程视为 HCU sleep 已通过。现场具备所选 adapter 时，核对进程不退出、显存实际下降、重新恢复后的生成与多实例互不污染；覆盖缓存、量化静态buffer和图模式。失败时记录哪个tag、哪个rank、物理/reserved/allocated的真实占用，不将allocator reserved当全部泄漏。

卡住按control request→TP barrier→memory adapter→device event→scheduler重新推进定位；OOM按在途请求、KV、weights/receiver副本、图池、host backup检查。回退保留无sleep、无层次cache或已验证模式，并限定相同policy版本重新建立KV。场景依赖HCU fork、DTK虚拟内存与图支持，官方CUDA/AMD平台测试不代表HCU全部支持。

## 固定证据与验证范围

- [docs/docs/advanced_features/sglang_for_rl.mdx](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/docs/docs/advanced_features/sglang_for_rl.mdx)
- [docs/docs/advanced_features/session_radix_cache.mdx](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/docs/docs/advanced_features/session_radix_cache.mdx)
- [docs/docs/advanced_features/hicache_design.mdx](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/docs/docs/advanced_features/hicache_design.mdx)
- [docs/docs/basic_usage/sampling_params.mdx](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/docs/docs/basic_usage/sampling_params.mdx)
- [python/sglang/srt/managers/scheduler.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/managers/scheduler.py)
- [python/sglang/srt/managers/scheduler_components/weight_updater.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/managers/scheduler_components/weight_updater.py)
- [python/sglang/srt/utils/torch_memory_saver_adapter.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/utils/torch_memory_saver_adapter.py)
- [python/sglang/srt/mem_cache/radix_cache.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/mem_cache/radix_cache.py)
- [python/sglang/srt/mem_cache/memory_pool.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/mem_cache/memory_pool.py)
- [test/registered/rl/test_multi_instance_release_memory_occupation.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/test/registered/rl/test_multi_instance_release_memory_occupation.py)

- [python/sglang/srt/model_executor/model_runner_components/load_model_utils.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/model_executor/model_runner_components/load_model_utils.py)
- [python/sglang/srt/weight_cache/ipc_loader.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/weight_cache/ipc_loader.py)
- [python/sglang/srt/weight_cache/protocol.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/weight_cache/protocol.py)
- [test/registered/unit/model_loader/test_weight_cache_protocol.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/test/registered/unit/model_loader/test_weight_cache_protocol.py)
- [python/sglang/srt/mem_cache/allocator/base.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/mem_cache/allocator/base.py)
- [python/sglang/srt/managers/schedule_policy.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/managers/schedule_policy.py)
- [python/sglang/srt/managers/schedule_batch.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/managers/schedule_batch.py)

- [python/sglang/srt/mem_cache/kv/state_storage.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/mem_cache/kv/state_storage.py)
- [python/sglang/srt/mem_cache/kv/router.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/mem_cache/kv/router.py)
- [python/sglang/srt/mem_cache/kv/alloc/id_space.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/mem_cache/kv/alloc/id_space.py)
- [python/sglang/srt/mem_cache/kv/memory/views.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/mem_cache/kv/memory/views.py)
- [python/sglang/srt/mem_cache/hicache_storage.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/python/sglang/srt/mem_cache/hicache_storage.py)
- [test/registered/unit/mem_cache/test_kv_layer_router.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/test/registered/unit/mem_cache/test_kv_layer_router.py)
- [test/registered/unit/mem_cache/test_kv_layer_router_parts.py](https://github.com/sgl-project/sglang/blob/fd19cfb660f42bd3ceb6df7598bd343572e30d2c/test/registered/unit/mem_cache/test_kv_layer_router_parts.py)


本页在 2026-11-04 复核上述固定源码、教程与两项 router 测试合同；官方接口、上游测试内容、HCU 分支支持及现场实测分别判断。本轮没有执行 GPU 测试，也不宣称覆盖全部模型或 transport。更新时复核总览、两个机制专题、训练框架适配器、调用方测试与 Skill；普通查询可继续追在线 PR 和固定源码，不能将查询缓存自动升级为共享结论。

## 跨 rank 释放确认与新 KV 子池身份

`78b8523f77ea6b930d065c9dd128a97b222a35c9` 在操作tags前先用TP CPU组MAX归并busy；任一rank不idle就共同返回失败，成功路径在设备同步后再做TP barrier，Tokenizer合并回复并传播业务失败。空闲检查使用typed request lists：不持KV的PD_HELD可跨更新保留，paused等待队列中仍持KV的请求会阻止flush；UOCR、PD receiver/offload、HiCache buffer pipeline、LMCache和external-linker预取也按实际启用路线检查。健康探针的idle集合仍不同。

这些检查没有把多tag操作变成事务；中途daemon/weights门禁失败仍可能已变更其它tag，应保存实际完成点。新控制端点要求admin凭据，HTTP状态与业务完成、TP全部释放和真实资源下降分别验收，不盲目重发默认all-tags。涉及权重重写的路径还先等待已launch forward，不能以Python侧pause标志推断旧读已结束。

KV router现在把attention role与实际sub-pool名称映射分开，并携带各window的范围。window层写入必须从按sub-pool命名的 `window_locs` 取自己的IDs，不能继续假设一个统一`swa_loc`。`storage_name`、物理write-loc及draft路由各按当前view映射；自定义backend/HiCache适配需验证混合window、model-layer到view-layer、虚实slot与restore身份，不能因shape或layer编号相同绕过typed路由。

## 按 KV 位置追溯 prefill 权重

`--enable-prefill-weight-versions` 按 KV slot 保存版本，在请求结果构造 token span。当前条件包括 generation 模型、PP=1、非 draft worker，各段必须覆盖实际 prompt。版本跨度可用于复核重放和权重切换后的缓存来历；同时检查 flush、重入与模型实际输出。未记录的 slot 明确保留失败。

[kv_weight_version_tracker.py](https://github.com/sgl-project/sglang/blob/303484f3da5789f0a405bc8cfc158dff6d3791b8/python/sglang/srt/mem_cache/kv_weight_version_tracker.py) · [memory_pool.py](https://github.com/sgl-project/sglang/blob/303484f3da5789f0a405bc8cfc158dff6d3791b8/python/sglang/srt/mem_cache/memory_pool.py) · [scheduler.py](https://github.com/sgl-project/sglang/blob/303484f3da5789f0a405bc8cfc158dff6d3791b8/python/sglang/srt/managers/scheduler.py)
