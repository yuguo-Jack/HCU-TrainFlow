---
id: engines/verl/topics/weight-cache-and-checkpoint
title: verl：权重发布、LoRA、KV 显存与持久化恢复
engine: verl
kind: authored
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-reading
runtime_validated: false
reviewed_on: '2026-12-15'
coverage: fixed source delta and current V1/backend/restore consumers; historical
  evidence retained; no HCU runtime validation
sources:
- source: volcengine-verl
  path: verl/workers/rollout/replica.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: 7bae45371b423ff3eb768c0238d58fb2dea0c375f19d17426074ffc316da91d1
- source: volcengine-verl
  path: verl/workers/rollout/vllm_rollout/utils.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: d9424bc18335c7564917f59f383512b5ac1edaec0a221d94c550f495155ed34d
- source: volcengine-verl
  path: verl/workers/rollout/vllm_rollout/vllm_async_server.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: 8c83c869244c3067146b99f750671dd609f69bd0a17c241ef68b5cc8ec818dd9
- source: volcengine-verl
  path: verl/workers/rollout/vllm_rollout/vllm_rollout.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: 0ff5ce9f32e8631e32d050958bd69ba8b77c79411c92124a6ed9cfe00e0a9bb0
- source: volcengine-verl
  path: verl/utils/vllm/vllm_quant_utils.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: 873045c695a8f95ad22321f30a3e483a1f002b4fae96662be61a47cc5957377d
- source: volcengine-verl
  path: verl/workers/config/rollout.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: bbec6567b8c4b09952467e5138faf0c73a4be6ac0de12771253e28e5e21d63c3
- source: volcengine-verl
  path: docs/perf/rollout_kv_offload.md
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: 651128b6fc35b0c75517b83cf9d3ae79c5bbd192833d782b311955e7a3d3a736
- source: volcengine-verl
  path: verl/workers/engine_workers.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: e2a82c6f14219d020837a302d8f9403ee790b86f6e0425a0b22aa46299571bad
- source: volcengine-verl
  path: verl/workers/engine/fsdp/transformer_impl.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: 870582e75c767af7f7dd0379ae345fc086ed7826b559393279695eaf69745fab
- source: volcengine-verl
  path: verl/workers/engine/megatron/transformer_impl.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: 9b3e6c4fcd0434191534ec4900275dcfbab291cf33dde62551d36db7c2905764
- source: volcengine-verl
  path: verl/utils/qat/compressed_tensors.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: 7ff84186bdb011a35a93ab7b6aebf274cb12d3aef48ec346ec1974a2af9721ee
- source: volcengine-verl
  path: verl/workers/rollout/sglang_rollout/sglang_rollout.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: cc8d8fd11179bf4519d78202d8019b7192cc01611f54ae2d074435a025958a9f
- source: volcengine-verl
  path: verl/trainer/ppo/v1/trainer_base.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: dd30c1228fac77e2adbf0866d1cdf6f484eac7b43106fb1d79591a17079a1139
- source: volcengine-verl
  path: verl/workers/engine_workers.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 23c8053c2b3c555de5b37fbe27b7be664cf5b884e6c64ea7be1cd85402b30dfe
- source: volcengine-verl
  path: verl/trainer/ppo/ray_trainer.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: eb41f99ccc66976eab14ebe35aa1aa5b7318e02469240ef1569ac4c884c94312
- source: volcengine-verl
  path: verl/workers/config/rollout.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 6364128a35597a6c84cb2f93bede7d84cb80ad123df5ccf96904fb7f2d111684
- source: volcengine-verl
  path: verl/utils/checkpoint/checkpoint_manager.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: be4fa702f0fab63dfb1d482716d31bc13a3b8f5129adbbd61872a169b07cbbc6
- source: volcengine-verl
  path: verl/workers/rollout/sglang_rollout/sglang_rollout.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: b6facb4d512ce63067014fbb0436eed7398228cd1c4673dbbe4b7e2c4e3612a1
- source: volcengine-verl
  path: docs/perf/rollout_kv_offload.md
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: a48c054870d0ae8c248fe318de42538e7feb146c1ae3c1c08c62f8acbb758949
- source: volcengine-verl
  path: verl/utils/qat/__init__.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 5f9124b85745540537b87520c923eb2b380e31613e9c9ca137477c795a02a1b5
- source: volcengine-verl
  path: verl/utils/qat/compressed_tensors.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: a59fb2be3b8d6d96b9a573e17d073178a58ba67fd17b9587cbac04ec873edc30
- source: volcengine-verl
  path: verl/workers/engine/base.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 58057882c03110cdcf846fd833085e01e3f517a17dd9400f3c0d0e4bdba6500a
- source: volcengine-verl
  path: verl/workers/engine/megatron/transformer_impl.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 405dcf1962348a774efa006a08fe13176199fd5fcae1cf4e98b3cfb507b62cff
- source: volcengine-verl
  path: verl/utils/sglang/sglang_quant_utils.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: c3cecc121e0f4f595e9d9fa4ecc5d8a90cbcd73d3ac0e7d6c03ad942194164ae
- source: volcengine-verl
  path: verl/workers/engine/fsdp/transformer_impl.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 49bac0d824b5af3cd5f43e939a8f042eddeb002ed94cd721fd6f05c8e52c6bce
- source: volcengine-verl
  path: verl/utils/real_nvfp4/megatron.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: d2c51b072bdfdbcdffa6c8cb77e57f97a4de5f7f867832764c6efc8d45825829
- source: volcengine-verl
  path: verl/utils/megatron/low_precision.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: e2dfe5523dd731f2baddc04d5a8bf60560592e41d977e24f51f33bbab361aa08
- source: volcengine-verl
  path: tests/utils/real_nvfp4/test_nvfp4_per_token_on_cpu.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 87e55711ce33938f42798190271a473c6cecab061f709480b9e1fe083853f322
- source: volcengine-verl
  path: tests/utils/real_nvfp4/test_nvfp4_per_token_refit_on_gpu.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 97333af45cede7aa7d3c6db3af084c9a2ca849a60647a55a831b9aa4bdef3d2e
- source: volcengine-verl
  path: tests/utils/real_nvfp4/test_training_guards_on_cpu.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 3154018aec563be362d2a79b8ad76af13fd38e39cdc345bde36e9149eab0f160
- source: volcengine-verl
  path: README.md
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: 11bb568ff2644ddb595580eb18d61df10ecb2d3f9b453ad396dcf59da108d7ab
- source: volcengine-verl
  path: verl/trainer/main_ppo.py
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: b5fa23c8722376520e13784cb211ac14d285dedc3b802ebfb85b6489457966df
- source: volcengine-verl
  path: verl/trainer/ppo/v1/__init__.py
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: 82af7aa18d3d90a46a0f87605d4f7105e0b17659a48380b3e50fb5d878be6032
- source: volcengine-verl
  path: verl/trainer/ppo/v1/trainer_base.py
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: f96ea47392927d1f870b0f382492addafa6d359b8e4ecb9c8395384da8c9e74d
- source: volcengine-verl
  path: verl/trainer/ppo/v1/trainer_sync.py
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: bc805f2990910f29e11b45c43a0687eae645cee375ab6b9a7211650022f00186
- source: volcengine-verl
  path: verl/workers/engine_workers.py
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: eb9d1e40aee0443f85f23b499ee9d34cff15cf39f2d28271b5948fd0952e6175
- source: volcengine-verl
  path: verl/workers/engine/megatron/transformer_impl.py
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: f788e47138b7703c443a38ee935f77a4636a03ead24057f08b6d3fb19eacdfe5
- source: volcengine-verl
  path: verl/workers/rollout/sglang_rollout/sglang_rollout.py
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: b6facb4d512ce63067014fbb0436eed7398228cd1c4673dbbe4b7e2c4e3612a1
- source: volcengine-verl
  path: verl/workers/rollout/sglang_rollout/http_server_engine.py
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: 8407275b86ed89ae8f7068d2e8f407152e62cbd3d633b06b44b1364895ec9703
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
- source: volcengine-verl
  path: verl/workers/rollout/vllm/vllm_async_server.py
  commit: e691cce10c3b4869b8502dd304564e0154bb0d50
  sha256: 2f62d1ef44137615f26a6d341394cfc564c76f91a2c133b1170261de34e5cf2d
- source: volcengine-verl
  path: verl/workers/rollout/sglang/sglang_rollout.py
  commit: e691cce10c3b4869b8502dd304564e0154bb0d50
  sha256: c632b095d43105fc8bcaeab43623d93cc606dd0a5227f7c86d895247f580fc9e
- source: volcengine-verl
  path: verl/workers/qat/low_precision.py
  commit: e691cce10c3b4869b8502dd304564e0154bb0d50
  sha256: c33bda74cfc2777d1187c994b209bda9b295f054d000453cb2f1b28b534e4274
- source: volcengine-verl
  path: verl/workers/engine/megatron/utils/checkpoint_manager.py
  commit: e691cce10c3b4869b8502dd304564e0154bb0d50
  sha256: 21680e706a9fe4e50c5ff831b2998909254217f084ff3552b249fb15582a4ed1
- source: volcengine-verl
  path: verl/workers/rollout/sglang/sglang_rollout.py
  commit: ac82ed0e8b7ec411e99510bea1c3d752ca50467f
  sha256: 926af65ebb9ac9a84dceba40e60fc6086799a3d78976cd16eb2fe4ab0f09690e
- source: volcengine-verl
  path: verl/workers/config/rollout.py
  commit: ac82ed0e8b7ec411e99510bea1c3d752ca50467f
  sha256: 2cef5604fdf76390ae6cde9abb86dc5c926f87fd931811f792af45d9dad43017
- source: sgl-project-sglang
  path: python/sglang/srt/managers/scheduler_components/weight_updater.py
  commit: cb2d3a4be5aa58d599495be943359acd1d437ee8
  sha256: f410d9c129581fa88a83263fbebc03a1ee5230aa09d78e6b3b4b40717c44af53
retrieved_on: '2026-11-18'
---

# verl：权重发布、LoRA、KV 显存与持久化恢复

## ac82ed0e8b7e 的SGLang 更新会话的接入边界

TP leader 在分桶更新前调用 `begin_weight_update`，在 finally 中调用 `end_weight_update`，并核对该实际分支下的失败返回和后续 global-step 发布。finally 完成只说明控制路径收尾，仍需核对 receiver 的参数、后处理、KV 和全部副本版本。score-centering 的采样要求有限有效温度；top-p 或 min-p 截断时要求有限正 top-k，服务的 speculative/disaggregation 设置还受独立校验。升级时按实际接口与相应数值回归决定是否启用。

[verl/workers/rollout/sglang/sglang_rollout.py](https://github.com/verl-project/verl/blob/ac82ed0e8b7ec411e99510bea1c3d752ca50467f/verl/workers/rollout/sglang/sglang_rollout.py) · [verl/workers/config/rollout.py](https://github.com/verl-project/verl/blob/ac82ed0e8b7ec411e99510bea1c3d752ca50467f/verl/workers/config/rollout.py)

服务端固定 cb2d3a4be5aa 的权重更新先逐一核对所选 runner 的 load_rejection，并考虑 draft 自身的拒绝原因。客户端版本、selector、共享缓存状态、响应内容和所有副本完成状态分别匹配后，再核销这次发布。

[python/sglang/srt/managers/scheduler_components/weight_updater.py](https://github.com/sgl-project/sglang/blob/cb2d3a4be5aa58d599495be943359acd1d437ee8/python/sglang/srt/managers/scheduler_components/weight_updater.py)

本节为固定源码审阅，未执行上游或 HCU 训练。既有章节继续按各自固定版本使用。

## 2026-11-27：外部 KV 版本、LoRA base 与量化导出

`f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c` 新增 external_kv_cache_invalidation=reset|salt，默认 reset。官方文档把 salt 定义为运行唯一 namespace 加 global_steps 的原生 cache_salt，保留外部 store、隔离不同权重/运行，旧项由 eviction 回收；GPU-local cache 仍在更新时清。配置拒绝 PD disaggregation，并要求 vLLM connector 按 block hash 索引：MooncakeStoreConnector、OffloadingConnector、LMCacheMPConnector、HF3FSKVConnector，MultiConnector 递归校验；按原 token 查找的 connector 不能据此隔离旧 KV。实际 RolloutReplica 用driver进程级uuid填充namespace；vLLMHttpServer.generate在_park_until_admitted之后才生成cache_salt，所以跨更新停驻的请求跟随被准入时权重。salt模式若旧admission未在gate barrier结束前落地会报错，不继续更新；sleep仅在实际engine支持reset_connector时保留外部store，否则告警退回reset。prefix_cache_salt只断言namespace，不拒绝global_steps=None，ServerAdapter也仅在收到非None时推进该字段；自定义调用必须保证逐次权重版本正确，不能仅凭salt配置接受宣称无旧KV。

当前 IPC refit 的实际 owner 是 ServerAdapter.update_weights→collective_rpc(update_weights_from_ipc)→vLLMColocateWorkerExtension。非adapter-only、非NPU路线先对参与模型start_reload，每bucket调用model.load_weights，收齐后只做一次finish_reload；NPU仍在全部bucket之后调用process_weights_after_loading，adapter-only则先收集并复制完整LoRA tensor再add_lora，不经过base reload。server仅对非NPU、非sharded_rdt、未显式online quantization且非LoRA的条件用setdefault选择VLLM_RELOAD_MODE=direct，既有环境覆盖仍需核对。该worker调用链没有围住整轮的权重回滚协议；中途失败仍可能已经写入，不能将native reload等同于事务提交。

量化startup patches须在engine构建前生效；缺KV cache scheme时将dummy加载的q/k/v/prob scale恢复为1，含明确scheme则保留。refit完成后还会刷新ROCm DeepSeek-V4派生wo_a BF16缓存，并原位保留旧Graph读取的buffer地址；单纯清KV不替代这些派生状态修复。对应GPU测试现走start_reload/load_weights/finish_reload，但本轮只读源码与测试。

model.lora.resync_base 仅对 active、unmerged LoRA 生效，要求 naive 同步；其他 checkpoint backend 不重发 adapter，直接拒绝该组合。SGLang 此时用 sleep_level=2 释放 weights/KV，再同步 base+adapter，普通保留 base 的 adapter 路径才用 level1。FSDP2 的 base export 在可流式导出 DTensor refs 的条件下避免整 shard GPU staging，layered_summon 的限制仍按 exporter 核对。Megatron shared-outer MoE LoRA 导出还根据 vLLM 的 shared/mixed/3D 格式选 metadata/layout，不能混用服务端开关。

FSDP 新接 set_rollout_weight_quantizer：完整 HF 权重导出后才量化，adapter-only 明确拒绝并要求 merge；保存 hf_model 仍取训练精度。它没有恢复旧公开 QATConfig/apply_qat 接口。量化 rollout 当前拒绝 delta_sharded、vllm_sparse_nccl 和 sharded_nixl，因为分片/稳态增量绕过 trainer quantizer；FSDP shard export 也拒绝 LoRA。新增 get_per_tensor_param_hf_shard 是完整本地 shard 的 HF 坐标转换，不能当作已量化增量。

非 naive 传权按 checkpoint engine 的 requires_engine/send_weights_takes_engine 判断 owner，共卡路径在传输和 offload 后同步/清缓存并进行 rank barrier，finally 恢复 allocator 设置。V1 step-end 同步留在 profiler 有效区间内，比较完整 RL 迭代时纳入这个成本；profile 覆盖变化不直接代表执行加速。原 persistent checkpoint、控制面授权缺口与失败后不能盲重放的合同继续成立。

补充调用证据：[verl/workers/rollout/replica.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/verl/workers/rollout/replica.py)、[verl/workers/rollout/vllm_rollout/utils.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/verl/workers/rollout/vllm_rollout/utils.py)、[verl/workers/rollout/vllm_rollout/vllm_async_server.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/verl/workers/rollout/vllm_rollout/vllm_async_server.py)、[verl/workers/rollout/vllm_rollout/vllm_rollout.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/verl/workers/rollout/vllm_rollout/vllm_rollout.py)、[verl/utils/vllm/vllm_quant_utils.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/verl/utils/vllm/vllm_quant_utils.py)。

固定证据：[verl/workers/config/rollout.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/verl/workers/config/rollout.py)、[docs/perf/rollout_kv_offload.md](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/docs/perf/rollout_kv_offload.md)、[verl/workers/engine_workers.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/verl/workers/engine_workers.py)、[verl/workers/engine/fsdp/transformer_impl.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/verl/workers/engine/fsdp/transformer_impl.py)、[verl/workers/engine/megatron/transformer_impl.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/verl/workers/engine/megatron/transformer_impl.py)、[verl/utils/qat/compressed_tensors.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/verl/utils/qat/compressed_tensors.py)、[verl/workers/rollout/sglang_rollout/sglang_rollout.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/verl/workers/rollout/sglang_rollout/sglang_rollout.py)、[verl/trainer/ppo/v1/trainer_base.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/verl/trainer/ppo/v1/trainer_base.py)。本节为源码/文档阅读，未执行上游训练、设备传输或故障注入；下文历史机制保留各自的固定版本。

## 先分清两类 checkpoint

rollout 的 `checkpoint_engine` 用于把训练策略权重送到生成后端；训练持久化checkpoint用于故障后恢复model/optimizer/进度。两者同含checkpoint名称，状态、完成标记和恢复范围却不同。不能用一次成功update_weights证明磁盘恢复可用。

[`ActorRolloutRefWorker.update_weights`](https://github.com/verl-project/verl/blob/31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe/verl/workers/engine_workers.py)通过mode选协议：auto使用rollout配置backend；naive是同步共进程；其他模式交给`send_weights`。delta_sharded把训练engine交给backend，由其管理seed/steady/snapshot，不能将它解释为普通逐tensor发送。

## naive 路径的显存顺序

调用前rollout应sleep，当前固定代码执行：

1. 暂停expandable segments、清理设备cache。
2. 必要时恢复weights。**SGLang sleep level1保留weights，不应再次resume；vLLM level1仍会unmapweights，需要resume**，这是不能泛化的backend差异。
3. 从训练engine导出HF命名权重/peft配置。未mergeLoRA首次需要base，再更新adapter；merge时发送完整权重且peft配置为空。
4. 等待rollout更新完成；若param offload开启，训练model转CPU（optimizer/grad不随这一调用转移）。
5. 设备synchronize/empty_cache；**free_cache_engine时所有训练rank通过barrier之后才恢复KV cache**，避免leader恢复KV时其他rank尚未卸载导致peerOOM。
6. 设置base_sync_done并恢复expandablesegments。

这个barrier是跨rank内存状态的协调，不等于一般通信overlap。仅local synchronize不能保证其他rank腾空；也不能提前wakeKV换表面更短同步时间。设置base_sync_done只记录本地协议状态，参数实际发送和生成端版本仍需确认。

## 分离式、LoRA与性能账本

非naive模式由backend决定参数迭代/reshard、传输、接收、版本发布和错误处理；sender await完成的含义继续到具体backend查，不能以driver global_steps替代全部receiver就绪。该分支发送后同样可能offload训练model。

LoRA至少记录merge/base/adapter、首轮base_sync_done、sleep level、目标模块/参数命名、推理backend支持。缓存flush、旧prefix/KV和参数版本关联需由所用引擎协议核对。首次base传输、稳态adapter传输和全权重传输是不同性能窗口。

计时拆成trainingexport/gather、host staging、wiretransfer、server reload、cache恢复；显存包括训练参数/optimizer、推理weights、KV和临时转换副本，CPU还含snapshot/压缩和pinnedbuffer。[KV offload教程](https://github.com/verl-project/verl/blob/31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe/docs/perf/rollout_kv_offload.md)提供另一套容量/IO权衡，不能把KV与optimizeroffload混作同一功能。

## 结构化 rollout 量化与 trainer 导出

当前 `rollout.quantization` 已是 `RolloutQuantizationConfig`，按 `linear`、`moe`、`ignore` 或完整 `config_file` 描述 compressed-tensors 方案，不能继续把旧字符串 `fp8` 与 `quantization_config_file` 当相同 schema。显式 override 优先，否则保留模型原有 quantization_config；原始参数、量化权重、scale 与推理 loader 要来自同一契约。

`ActorRolloutRefWorker.init_model` 用 `dispatch_rollout_weight_quantizer` 选择 trainer exporter，再调用 engine 的 `set_rollout_weight_quantizer`。Megatron `get_per_tensor_param` 先按 HF 名称导出，过滤训练 quantizer 内部状态，并在非 adapter-only 时按当前scheme量化；旧 `refresh_input_global_scales` 路径已移除，SGLang adapter 旧的临时 BF16→FP8 helper 已移除，不能在两端重复转换。BaseEngine 默认对未实现的 trainer-side 量化明确拒绝，接口登记不等于所有 backend 都支持。

QAT 训练与 rollout 量化是两层设置：启用 QAT 却没有目标 rollout quantization_config 会报错，QAT mode 与导出 scheme 不匹配也拒绝。原生 FP8 与 compressed-tensors 由不同 exporter 处理，特殊模型已打包布局还可能选择保留原导出。验证要同时比较名称/layout、weight/scales、首轮/重复同步及固定输入 logprob，不只看 receiver dtype。LoRA adapter-only、量化base与缓存版本应分别验收。

源代码可说明新职责，但本轮没有执行量化训练、HCU refit 或全模型数值回归；不把配置解析成功写成可部署。

### NVFP4、派生 scale 与部分 refit 失败

当前 `RolloutQuantizationConfig` 新增 `moe_activation`；`moe=NVFP4`默认并强制 `nvfp4_per_token`，只适用vLLM routed experts。trainer导出gate/up共享的weight_global_scale，input_global_scale固定1，实际activation scale由每token运行计算；不再从QAT observer刷新静态input scale。缺gate/up另一半报错，real NVFP4训练的BF16首尾层也必须与export ignore匹配。DeepSeek-V4的原生混合布局禁止用普通override替换。`delta_sharded`稳态会绕过trainer quantizer，因此当前对量化rollout显式拒绝。

在历史固定 `31cfccb4` 中，旧FSDP QAT训练/导出接线及公开 `QATConfig/apply_qat` API已删除；当前恢复的 trainer-side rollout quantizer 接线见上节，旧QAT配方仍不能直接沿用。Megatron ModelOpt QAT与真实TE低精度GEMM不同；QAT+TE FP8拒绝，真实NVFP4的module recipe、BF16 carve-out与runtime attestation也要验证。packed 3D experts的普通FP8_BLOCK/MXFP8/MXFP4导出先整体量化再拆名字，要求高精度CUDA tensor，额外考虑组内padding和FP8 block对齐；源码使用CUDA判定不等于HCU已验。

SGLang的all-MXFP8配置会翻译为native格式并改scale命名；MXFP4/MXFP8 refit需要 `LOADER_FQN`，每个bucket加载后还发送 `FINALIZE_MARKER`，才重建backend布局并在随后flush cache/设置版本。混合MXFP8 dense+MXFP4 experts及 `delta_flush`+自定义量化refit被拒绝。不是每bucket都完成后处理，也不能把第一次RPC返回当整轮就绪。

`load_and_reprocess` 在异常时 `_abandon_sync` 恢复被staging替换的live storage引用，但没有保存并回滚全部已写参数；早期bucket或部分layout后处理仍可能发生。控制端超时也不能证明远端未写。失败后按实际receiver状态重建一致baseline并验固定输入logprob，不能原样重试后直接宣布原子发布。参见[固定loader](https://github.com/verl-project/verl/blob/31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe/verl/utils/sglang/sglang_quant_utils.py)，不要把更晚SGLang/vLLM主干的另一套事务API套到此consumer。

固定CPU测试覆盖NVFP4 per-token scheme、carve-out、缺半对和runtime guard；`test_nvfp4_per_token_refit_on_gpu.py` 是量化对照入口。本页只阅读设计，未运行GPU、HCU或全模型回归。

### SGLang 控制面凭据与版本边界

SGLang 当前固定 `78b8523` 把 pause/continue、memory release/resume、weight update/group/version 等列为独立 admin endpoints：需服务配置 admin key，控制请求携相应 Bearer；普通 api-key 不解锁；auth_levels.json 的 admin_force 在未配置 admin key 时返回403，已配置但缺失/错误 Bearer 返回401，health 成功不验证该权限。这个访问契约只代表该固定官方版本，不是现场 HCU 服务已升级；参见[固定 RL 控制文档](https://github.com/sgl-project/sglang/blob/78b8523f77ea6b930d065c9dd128a97b222a35c9/docs/docs/advanced_features/sglang_for_rl.mdx)。

已读 verl `b0871fd8` 的 SGLangRollout→AsyncHttpServerAdapter：resume/release/refit 通过 `_make_async_request`，其 `_get_session` 和 POST/GET 不设置 Authorization；rollout 构造也不传 admin 参数。启动时 health/flush 检查使用普通 server_args.api_key，并不为异步控制请求补授权。因此对接上述新 SGLang 版本存在 admin 凭据接线缺口，不能将普通 API key 或健康检查成功当控制面成功。实际部署保留其已验证依赖，升级先核对服务版本、路由、响应体和独立控制凭据，再验业务结果与真实权重；403 是权限结果，timeout/断连又不能证明更新未执行，不得盲重放后宣称原子发布。

## 持久化 save/load 与数据进度

当前 `b0871fd8` 主线已删除旧 RayPPOTrainer。实际 V1 `PPOTrainer._save_checkpoint` 保存 global_step_N 下 actor、可选 critic、data.pt；异步 trainer 模式另保存 TransferQueue state/global_steps。同步 actor checkpoint 分支才写 latest_checkpointed_iteration.txt，async_save 分支跳过 tracker 并通知 checkpoint_callback，仍须核对 backend 的真实完成/持久化协议。不能把目录出现、callback 返回或传权完成当作全部训练状态可恢复。

V1 `_load_checkpoint` 以 disable/auto/resume_path 选择本地恢复根，加载 actor/critic 后直接恢复 data.pt；旧 V0 在 epoch 边界刻意跳过耗尽 loader 的描述不再是当前分支。自定义 dataloader 必须有 load_state_dict 且状态为 dict，缺 data.pt 直接报错；内建 loader 缺状态只告警从头读取。自定义 reader 无 state_dict 仍可保存模型，但明确不支持完整训练 resume，不能给它补一个空 data.pt 伪装精确接续。

异步模式的 TransferQueue 保存已取走但尚未训练的 prompts/trajectory。恢复会保留已完成结果，对 pending/running prompt 清掉旧 trajectory、改回 pending 并在 fit 取得 AgentLoopManager 后重发，属于新的 dispatch attempt，不能承诺原生成 exactly-once 或相同随机输出。版本、UID/session、行为 logp、数据游标和实际参数仍需共同验收；该策略与 AReaL 新 backend lease 的“不确定执行禁止自动重放”是不同实现，不能相互套用。

V1 sync 在初始化 load 后和每步结束调用 checkpoint_manager.update_weights，采样结束后 sleep replicas。base fit 在完成 step 后保存，随后执行 mode hook；parameter_sync_step 可包含多次局部更新，数据源在中途耗尽会报错，不能当干净的完整步。自定义数据 EOF 的最终 save/eval 使用最近完成步，finally 关闭 reader/TQ；这些本地状态不证明远端全部旧请求已停止。

HCU父仓如果patchMegatron的asyncpreload，联查父仓和固定MCore依赖确认D2H实际阻塞/异步、后台hosttensor所有权及staging完成边界，不能由外层async_save名称判断实现。本页只解释官方实现，不将私有patch细节复制为上游事实。

Megatron `load_checkpoint` 的新顺序还要求在恢复前onload optimizer：HybridDeviceOptimizer会在load_state_dict内按参数is_cuda重建其子optimizer，若仍停CPU可能缺pinned副本并在第一次step发生设备/KeyError。加载结束再按原配置offload；只确认模型参数读回或save目录存在不足以验收该路径。

## 验收、排障和更新

对共卡/分离、SGLang/vLLM、普通/mergeLoRA/adapter、首次/稳态分别验证。保存→停机→恢复时比较step、数据位置、参数/optimizer与首批rollout概率；模拟部分receiver失败时确认拒绝发布或可重建一致baseline，不能只重试driver整数。

OOM先查每rank的weights/KV恢复时序和peak；版本错查传输backend/缓存而非只调采样；恢复缺状态则标明降级范围，不宣称无损续训。更新engine_workers或后端sleep协议时联动[总览](../overview/engineering-guide.md)、动态批次专题和HCUpatch/依赖。本页未在HCU或NVIDIA执行训练/恢复。


## 本轮补充固定证据

- [verl/utils/qat/__init__.py](https://github.com/verl-project/verl/blob/31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe/verl/utils/qat/__init__.py)
- [verl/utils/qat/compressed_tensors.py](https://github.com/verl-project/verl/blob/31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe/verl/utils/qat/compressed_tensors.py)
- [verl/workers/engine/base.py](https://github.com/verl-project/verl/blob/31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe/verl/workers/engine/base.py)
- [verl/workers/engine/megatron/transformer_impl.py](https://github.com/verl-project/verl/blob/31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe/verl/workers/engine/megatron/transformer_impl.py)


## 2026-11-18 固定消费者

- [README.md](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/README.md)
- [verl/trainer/main_ppo.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/trainer/main_ppo.py)
- [verl/trainer/ppo/v1/__init__.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/trainer/ppo/v1/__init__.py)
- [verl/trainer/ppo/v1/trainer_base.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/trainer/ppo/v1/trainer_base.py)
- [verl/trainer/ppo/v1/trainer_sync.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/trainer/ppo/v1/trainer_sync.py)
- [verl/workers/engine_workers.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/workers/engine_workers.py)
- [verl/workers/engine/megatron/transformer_impl.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/workers/engine/megatron/transformer_impl.py)
- [verl/workers/rollout/sglang_rollout/sglang_rollout.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/workers/rollout/sglang_rollout/sglang_rollout.py)
- [verl/workers/rollout/sglang_rollout/http_server_engine.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/workers/rollout/sglang_rollout/http_server_engine.py)

## 后端请求与低精度状态的新归属

当前 vLLM 和 SGLang rollout 各用 `verl/workers/rollout/<backend>/` 下的入口，real NVFP4 配置工具归 worker QAT。模型回接核对实际 backend、低精度制品/scales、权重传输完成与缓存唤醒，再确认 checkpoint manager 保存的训练状态。恢复和切换版本测试分别保留 rollout 的已加载权重版本与训练 optimizer 进度。

[vllm_async_server.py](https://github.com/verl-project/verl/blob/e691cce10c3b4869b8502dd304564e0154bb0d50/verl/workers/rollout/vllm/vllm_async_server.py) · [sglang_rollout.py](https://github.com/verl-project/verl/blob/e691cce10c3b4869b8502dd304564e0154bb0d50/verl/workers/rollout/sglang/sglang_rollout.py) · [low_precision.py](https://github.com/verl-project/verl/blob/e691cce10c3b4869b8502dd304564e0154bb0d50/verl/workers/qat/low_precision.py) · [checkpoint_manager.py](https://github.com/verl-project/verl/blob/e691cce10c3b4869b8502dd304564e0154bb0d50/verl/workers/engine/megatron/utils/checkpoint_manager.py)
