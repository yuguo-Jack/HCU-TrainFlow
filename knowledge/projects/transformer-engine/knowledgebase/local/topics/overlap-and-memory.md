---
id: official-transformer-engine-wiki/overlap-and-memory
title: TE 并行与显存：Userbuffers、CP、Graph 和 Offload
engine: transformer-engine
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-and-tutorial-reading
runtime_validated: false
reviewed_on: '2026-11-27'
retrieved_on: '2026-11-04'
sources:
- source: nvidia-transformerengine
  path: examples/pytorch/comm_gemm_overlap/README.md
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: 16d677ac34c025955d7afc08b89aa1d4ca620a888fbb351543fd6b45269dd936
- source: nvidia-transformerengine
  path: examples/pytorch/comm_gemm_overlap/te_layer_with_overlap.py
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: 971222cfc38227dd6d9f2689e751722ea760447373c4058404a6fc536ad7e953
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/attention/dot_product_attention/context_parallel.py
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: 2fc3357a1529fc59d7e1257ace9d669fd611f0e08dcd764d2e2d0a95223dafbd
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/graph.py
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: cd69a8e4f0c0e88bc9607558819cdd15a5faf9f5d6da9978c9b2aa54c9ef40f2
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/cpu_offload.py
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: a6c238518e1d8813bb665f956185b0dea936aee6d0938933b5539095669e26fd
- source: nvidia-transformerengine
  path: docs/features/other_optimizations/cpu_offloading/cpu_offloading.rst
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: b0eb322d9da8de6d1c85f5af54b1b15bb5d0a37c72de5485e3710f5d4c4809bd
- source: nvidia-transformerengine
  path: docs/examples/advanced_optimizations.ipynb
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: 0d5d703679a7d3c16773112e8879879560a945600c168a95b27b22bc44f9a22a
- source: nvidia-transformerengine-docs
  path: advanced-optimizations
  commit: 7d26f4a31e4eae8c11f1eadb6a5deee3f2123b88ac0397752c1fe8d1d2a41878
  sha256: 6d7c1eff4937a379e6a812783e475f8b10971eda810b532c43db35e81bd1a162
  url: https://docs.nvidia.com/deeplearning/transformer-engine/examples/advanced_optimizations.html
  revision_kind: web-content-fingerprint
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/module/base.py
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: 1be555cd755c77e4ce9dd4d4cfdd37d5a88d3f5c3dcd536e0856a1a0ac0a17b7
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/module/linear.py
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: e9252b8c18270c17ea700c4417fa0314de19905eac4da63051fa6743765b2781
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/module/grouped_linear.py
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: 81285c46ceb62f2b01fe4331ca6c74de18f0ccc1f81085d5d6509b00b98ac9ce
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/graph.py
  commit: 8e89d3ad8b2ce7adb9a8ad4bd5798197db16de8b
  sha256: fc572e3a4c0531d69e8c99ed9d7e0cdd9c3cbb9e8c12beee07c7d3b88bdee06c
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/module/base.py
  commit: 8e89d3ad8b2ce7adb9a8ad4bd5798197db16de8b
  sha256: 179b03c50a372173634e598e94066fcc99a9fad248475e5e429c34c743770948
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/module/linear.py
  commit: 8e89d3ad8b2ce7adb9a8ad4bd5798197db16de8b
  sha256: 2a0df591bfde1c3cb5eee4c55bc479f16a09657f975feff603e1e666f9c91c5b
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/module/layernorm_mlp.py
  commit: 8e89d3ad8b2ce7adb9a8ad4bd5798197db16de8b
  sha256: 194663497726c5cd52b0679b3743e3430797460a38e0206c62edffaebad52779
- source: nvidia-transformerengine-docs
  path: advanced-optimizations
  commit: 72dfe3c00c835bfb71c36479763bab8eeae6d77778d3365ad380723d9ea62843
  sha256: c977c8d5cc732d9bb29b43914503a926f139746296f0d390a7b185b128ffe16c
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/module/base.py
  commit: 0c4a13f48b01bf2b06f9bcf4b3b44d2b3f5766b0
  sha256: 3be70209e9b0ae7530cc0e738b02c8573d5086d706a9cf96d0df98e4a5adcef6
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/module/linear.py
  commit: 0c4a13f48b01bf2b06f9bcf4b3b44d2b3f5766b0
  sha256: 0ddf2ca05d70df3d76ad215da35ffde9c5a2cedc9e6288518b7971371f6db489
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/module/layernorm_mlp.py
  commit: 0c4a13f48b01bf2b06f9bcf4b3b44d2b3f5766b0
  sha256: cc49071ef4ba528110a08a5d99293b2c24bb3137a15fc4a3e13cb89775e3a6bf
---

# TE 并行与显存：Userbuffers、CP、Graph 和 Offload

## TP/SP 通信与计算重叠

官方 `examples/pytorch/comm_gemm_overlap` 展示 TE 模块中通信和 GEMM 的重叠。先读 README 的硬件/软件限制，再读 communicator 初始化、模块参数及 forward/backward。示例依赖 NVIDIA 的互联、multicast/IPC 与连接配置，不可把 `CUDA_DEVICE_MAX_CONNECTIONS=1` 或节点拓扑直接移植到 HCU；`GPU_MAX_HW_QUEUES` 是另一项 runtime 配置，需要独立对照实测。

HCU 侧先确认当前 TE 已支持的 overlap 路径、通信实现和 buffer 生命周期，再设计实验。记录 process group、buffer 字节数、dtype、通信分块、GEMM shape、并发 stream 和同步点。收益看端到端关键等待是否减少，同时关注带宽争用、额外显存、单独 GEMM 被拖慢，以及最慢 rank。

当前 NVIDIA 路线的 `get_cublasmp_all_gather_output` 仅在 cuBLASMp≥0.11.0、未量化或 per-tensor FP8 数据且 dtype 匹配时复用 AG+GEMM workspace 开头的数据；下次任一 rank 使用同一 communicator 就会覆盖该视图。延后 wgrad 不复用它，MXFP8/NVFP4 也仍需各自的补充 gather/量化布局。把临时视图保存到晚执行的 wgrad 会破坏生命周期，不能用减少一次 collective 的目标替代消费时序检查。

## CP 不是普通序列切片

`context_parallel.py` 处理 attention 的跨 rank 协作。mask、局部/全局序列位置、packed 长度和通信顺序共同构成语义；诊断必须取每个实际并行组的代表性 rank，并保留 collective 上下文。不能只把任意两个 trace 拼起来解释负载均衡。

## Graph 和低精度状态

`graph.py:make_graphed_callables` 除捕获 kernel 以外，还处理训练相关上下文与 FP8 状态。捕获/重放前后检查输入地址与形状、RNG、参数版本、量化副本及梯度存储是否符合约定。把 warmup/编译/capture 分开计时；graph 可能消除 CPU launch 空泡，但不能说明单 kernel 已达到上限。

当前延后 wgrad 捕获先在 graph pool 中建立独立结果，保留每个 callable 的静态梯度，避免普通 allocator 的 warmup grad 被 `zero_grad` 释放。`backward_dw` replay 后仍由 Python 将贡献 clone/add 到参数梯度，再触发 delayed-grad hooks；单纯重放原始 CUDA Graph 不包含这些 Python 赋值。tied weights、多 microbatch、清零、reset 及 hook 顺序须一起回归，不能只测一次 replay。

固定 `8e89d3ad8b2c` 的 Graph 路线已移除旧 `graph_safe_rng_available()` 兼容分支，按新最低框架要求保存默认及额外 generator 状态，为 forward/backward/delayed-wgrad graph 注册并在 warmup 后恢复。它仍依赖匹配的 RNG tracker 和 capture 语义；删除旧版本判断不意味着 HCU 的 Graph/RNG 能力可省略验证。

## CPU offload 的显存与延迟账本

教程及 `cpu_offload.py` 将中间张量搬离设备并安排取回。分析时至少保存：哪些 tensor 可 offload、写入/读取位置、恢复时限、pinned host 内存、总线带宽、额外 stream/event、重算和 graph 的兼容性。平均 allocated 较低仍可能在 backward、checkpoint 或取回叠加时 OOM。

按无 overlap/no offload 基线、单独开启、组合开启做有针对性的对照，记录 peak allocated/reserved 与吞吐、p95 step、正确性。内存压得过满会削弱运行余量；不要为了短时峰值吞吐接受无法稳定保存/恢复的配置。组合变更稳定后再做阶段 loss 回归。

## 按层初始化 Userbuffers

固定 `0c4a13f48b01` 的 `initialize_ub(..., ub_names=...)` 可仅为 `qkv`、`proj`、`fc1`、`fc2` 的指定子集建 communicator；未指定仍初始化全部。启用 overlap 的 Linear 在构造时检查对应名字，LayerNormMLP 按实际选项分别要求 fc1/fc2，不能只检查全局 UB manager 已初始化。缩小集合可以避免无用 communicator/buffer，但必须覆盖后续真实模块和其 fprop/dgrad/wgrad 配置；缺项应修正初始化或关闭对应 overlap，不忽略错误。这里是 NVIDIA Userbuffers 的接口变化，HCU 是否承接由实际分支核对。

## 来源与版本复核

- [nvidia-transformerengine: examples/pytorch/comm_gemm_overlap/README.md](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/examples/pytorch/comm_gemm_overlap/README.md)
- [nvidia-transformerengine: examples/pytorch/comm_gemm_overlap/te_layer_with_overlap.py](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/examples/pytorch/comm_gemm_overlap/te_layer_with_overlap.py)
- [nvidia-transformerengine: transformer_engine/pytorch/attention/dot_product_attention/context_parallel.py](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/transformer_engine/pytorch/attention/dot_product_attention/context_parallel.py)
- [nvidia-transformerengine: transformer_engine/pytorch/graph.py](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/transformer_engine/pytorch/graph.py)
- [nvidia-transformerengine: transformer_engine/pytorch/cpu_offload.py](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/transformer_engine/pytorch/cpu_offload.py)
- [nvidia-transformerengine: docs/features/other_optimizations/cpu_offloading/cpu_offloading.rst](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/docs/features/other_optimizations/cpu_offloading/cpu_offloading.rst)
- [nvidia-transformerengine: docs/examples/advanced_optimizations.ipynb](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/docs/examples/advanced_optimizations.ipynb)
- [nvidia-transformerengine-docs: advanced-optimizations](https://docs.nvidia.com/deeplearning/transformer-engine/examples/advanced_optimizations.html)

本文根据列出的固定源码和教程整理。官网内容指纹与 Git 提交分别记录；官网最新、源码分支、已发布 wheel 和实际 HCU 分支不是同一个版本。以上为源码/教程阅读与 HCU 适配建议，未在 HCU 上执行这些 NVIDIA 示例或宣称性能、loss 验证通过。更新时同时复核本页、同库总览、相关案例及 Skill。

- [transformer_engine/pytorch/module/base.py](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/transformer_engine/pytorch/module/base.py)

- [transformer_engine/pytorch/module/linear.py](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/transformer_engine/pytorch/module/linear.py)

- [transformer_engine/pytorch/module/grouped_linear.py](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/transformer_engine/pytorch/module/grouped_linear.py)
