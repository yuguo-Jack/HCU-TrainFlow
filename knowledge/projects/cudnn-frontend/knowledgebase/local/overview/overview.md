---
id: official-cudnn-frontend-wiki/overview
title: cuDNN Frontend 官方工程：Graph、开放 Kernel 与训练调用链
engine: cudnn-frontend
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-and-tutorial-reading
runtime_validated: false
reviewed_on: '2026-12-15'
retrieved_on: '2026-11-04'
sources:
- source: nvidia-cudnn-frontend
  path: CMakeLists.txt
  commit: 7e5cd4bf1cf3d1a8ee74db74e5dd1a6f86541096
  sha256: f7a79c3a16ae82baca043a640776a539dde3403bd5c45e1ca31d696a1a5d8f8f
- source: nvidia-cudnn-frontend
  path: python/cudnn/sdpa/frost/support/README.md
  commit: 7e5cd4bf1cf3d1a8ee74db74e5dd1a6f86541096
  sha256: 01b71aeb40b50c795e428043dcb94d11fdffd25722668c3a1d08125c4455f7db
- source: nvidia-cudnn-frontend
  path: docs/utilities/python_graph_and_execution_backends.md
  commit: 7e5cd4bf1cf3d1a8ee74db74e5dd1a6f86541096
  sha256: d057f5bf19050a284266f0774fc84a564de38f3d543500b1e000507273410cb3
- source: nvidia-cudnn-frontend
  path: CMakeLists.txt
  commit: cce3d38a59f3a8a0f3e0b7f3c2071d103ccf09dd
  sha256: 231ce3f35e09281c4717a30f40c74b177a74e1eb7d98b46e0ebb83f56526c9c5
- source: nvidia-cudnn-frontend
  path: python/cudnn/_pygraph.py
  commit: cce3d38a59f3a8a0f3e0b7f3c2071d103ccf09dd
  sha256: a5bd2a0ec7efab38d972c4d705b5d775f57ebb454e36ade74fe6e01651c2c378
- source: nvidia-cudnn-frontend
  path: docs/operations/Attention.md
  commit: cce3d38a59f3a8a0f3e0b7f3c2071d103ccf09dd
  sha256: 783a6c894a57e3bf956222b4827465ef8323f7d84a9f5c32fc4165baa229a001
- source: nvidia-cudnn-frontend
  path: python/cudnn/gemm/cutedsl/grouped/swiglu/api.py
  commit: cce3d38a59f3a8a0f3e0b7f3c2071d103ccf09dd
  sha256: a43598722086ec9ccca002003e713eca310c1ad07804642c46e382183a1c0dbf
- source: nvidia-cudnn-frontend
  path: README.md
  commit: f88a1ef2a35bc405967691dd798eb062298fcd9a
  sha256: 13505fbe9dda7756a916f924600a2e7b44e22515129aa4ba16971f02e1c2e790
- source: nvidia-cudnn-frontend
  path: LICENSING.md
  commit: f88a1ef2a35bc405967691dd798eb062298fcd9a
  sha256: b92fa883c22441f4c2d2149035e4ef7b795892eefaa088c81b30f9cc55023dcb
- source: nvidia-cudnn-frontend
  path: include/cudnn_frontend/graph_interface.h
  commit: f88a1ef2a35bc405967691dd798eb062298fcd9a
  sha256: ccbf7ef8e59ad7db33dfde5fb0926e7cbfe768690a4e95ed538b1276835cf9e0
- source: nvidia-cudnn-frontend
  path: python/cudnn/_pygraph.py
  commit: f88a1ef2a35bc405967691dd798eb062298fcd9a
  sha256: 99738780798d18ea38c5870b4a60ab5aa180638e0ef4d875d4920708819e5f5c
- source: nvidia-cudnn-frontend
  path: docs/fe-oss-apis/overview.md
  commit: a7269d7607db343fb099dabf6d8fef47f4a2498c
  sha256: 6c347c2a2eee41824bb24e5461ac8248d54b0787ff23f5556a41796267c09d55
- source: nvidia-cudnn-frontend-docs
  path: index
  commit: 62596f777aca773f340569b88fbd42c5fcd807249e8a188810cd38297d19cab9
  sha256: 66d3319fef1ffcf730d4db46fa2d1463aedb80124c23056d8988176905f5eb94
  url: https://docs.nvidia.com/cudnn/overview
  revision_kind: web-content-fingerprint
- source: nvidia-cudnn-frontend-docs
  path: open-kernels
  commit: 62596f777aca773f340569b88fbd42c5fcd807249e8a188810cd38297d19cab9
  sha256: e29e6fdef3be07b400a22661fd07e0078870bad0b4e09cb3e4df5e373f37888f
  url: https://docs.nvidia.com/cudnn/fe-oss-apis/overview
  revision_kind: web-content-fingerprint
- source: nvidia-cudnn-frontend
  path: python/cudnn/__init__.py
  commit: 623ad8ff498acdaa860fbc8191d2afeaea90e400
  sha256: 4327a86e9640c60e480f6fa56af7b7154096bb9c17dd3b2d00803e1413da4100
- source: nvidia-cudnn-frontend
  path: python/cudnn/sdpa/frost/SUPPORT_MATRIX_TRACKER.md
  commit: 623ad8ff498acdaa860fbc8191d2afeaea90e400
  sha256: 8dfe37611b359603153518bb88df3b58f51f387380211c444888296f11329961
- source: nvidia-cudnn-frontend
  path: docs/utilities/python_graph_and_execution_backends.md
  commit: 623ad8ff498acdaa860fbc8191d2afeaea90e400
  sha256: 71ea0a2933a86945fdafe771e0c37b4f5fbb958722bce80b2868bed0d9e1707b
- source: nvidia-cudnn-frontend
  path: python/cudnn/sdpa/frost/support/README.md
  commit: 623ad8ff498acdaa860fbc8191d2afeaea90e400
  sha256: 548e12955a7a814f66501cd6c29396de323a73db12b7e9ec7cc950aad34b1381
- source: nvidia-cudnn-frontend
  path: python/cudnn/sdpa/frost/support/sm90.md
  commit: 623ad8ff498acdaa860fbc8191d2afeaea90e400
  sha256: 0e31df3d5f748be539204f824b428945d62fd89d18e9b6734b2c477835586647
- source: nvidia-cudnn-frontend
  path: python/cudnn/sdpa/frost/support/sm100.md
  commit: 623ad8ff498acdaa860fbc8191d2afeaea90e400
  sha256: cb932367bf5dcb75b4d2f56dcd7c274438851e6fe7f3d99f8e8da907ad470c51
- source: nvidia-cudnn-frontend
  path: python/cudnn/sdpa/frost/support/sm107.md
  commit: 623ad8ff498acdaa860fbc8191d2afeaea90e400
  sha256: cac8c941e8db72194abb19c99bf527b8ac83b28bf48334be948ef49abc45c321
- source: nvidia-cudnn-frontend
  path: python/cudnn/sdpa/frost/support/sm120.md
  commit: 623ad8ff498acdaa860fbc8191d2afeaea90e400
  sha256: 054e7604b8274fd9c1b4d90bbf865ca15eef456b55413d0d368201717169c7a2
---
# cuDNN Frontend 官方工程：Graph、开放 Kernel 与训练调用链

## 1.36 开发树的执行范围

`7e5cd4bf1cf3` 的 CMake 版本升为 1.36.0。FROST 按设备、dtype、布局和前反向声明支持，THD 的 bound ragged offsets 可能含空隙，计划不能只看 lengths 推定地址布局。

PDL 内核可能在前驱完成前启动，各种 warp role 首次全局读写前须等待依赖。关闭 PDL 的变量在计划构建或模块载入时读取，对照使用新进程并记录计划缓存身份。

依据固定版本的[CMakeLists.txt](https://github.com/NVIDIA/cudnn-frontend/blob/7e5cd4bf1cf3d1a8ee74db74e5dd1a6f86541096/CMakeLists.txt)、[python/cudnn/sdpa/frost/support/README.md](https://github.com/NVIDIA/cudnn-frontend/blob/7e5cd4bf1cf3d1a8ee74db74e5dd1a6f86541096/python/cudnn/sdpa/frost/support/README.md)、[docs/utilities/python_graph_and_execution_backends.md](https://github.com/NVIDIA/cudnn-frontend/blob/7e5cd4bf1cf3d1a8ee74db74e5dd1a6f86541096/docs/utilities/python_graph_and_execution_backends.md)。未执行上游测试或目标硬件验证。下文旧版结论沿用各自固定证据。

## 工程范围

cuDNN Frontend（常被写成 cudnn-fronted）提供 C++/Python 图接口，也维护一批可阅读的开放 kernel。前者描述计算图、筛选计划并调用执行后端；后者覆盖 SDPA、稀疏 attention、MoE GEMM、量化与归一化融合等特定能力。不能把“Frontend 开源”解释成“全部 cuDNN 后端实现开源”，也不能把它理解成只有传统卷积。

训练中可经 TE fused attention、框架集成、自定义 autograd 或图编译路径调用。NV 模型的一个 op 名可能实际选择不同 engine；接口、后端、编译 kernel 与真实 dispatch 必须分别确认。

## 目录地图

| 位置 | 作用与排查入口 |
| --- | --- |
| `include/cudnn_frontend.h`、`include/cudnn_frontend/` | C++ 图、节点、plan、backend helpers；找 validate、build、execute 和 workspace。 |
| `include/cudnn_frontend/node/` | SDPA、matmul、MoE、Norm 等图节点及参数检查。 |
| `python/cudnn/_pygraph.py` | Python 图和执行后端协调；不能假设所有操作都直接走同一个 C++ plan。 |
| `python/cudnn/gemm/cutedsl/` | dense/grouped/discrete grouped 融合的 API 与设备 kernel。 |
| `python/cudnn/gemm/frost/` | 图分析、融合 IR、planning/heuristics、架构特定编译和 kernel 模板。 |
| `python/cudnn/block_sparse_attention/` 等 | 稀疏 attention 的接口与实现；不同稀疏语义须分别阅读。 |
| `samples/python/`、`samples/cpp/`、`samples/frost/` | 可执行教程、完整构图及训练前反向例子。 |
| `test/python/`、`docs/operations/`、`docs/developer/` | 支持面、正确性、格式、stream 与缓存契约。 |
| `CMakeLists.txt`、`setup.py`、`pyproject.toml`、`LICENSING.md` | 构建和依赖；不同目录许可可能不同，应核对具体文件。 |

## HCU 工作流如何采用

先从 NV 真实调用取得形状、布局、dtype、融合操作序列、反向需要的中间状态及 dispatch，再检查 HCU TE/Flash-Train 最新实现。TE 接口归 TE；通用编译融合与 Frontend 同类需求优先复用 Flash-Train。CuTe DSL/SM100 或 cuDNN engine 的实现方式可作参考，不能直接视作 HCU 可执行代码。

详细入口：[安装与单测](../guides/build-run-test.md)、[Graph 与 plan](../topics/graph-and-plans.md)、[训练 attention](../topics/attention.md)、[开放融合与稀疏算子](../topics/open-kernel-fusions.md)、[集成性能案例](../cases/host-dispatch-and-cache.md)、[教程与更新](../changes/tutorials-and-update.md)。

## 当前支持文档的迁移

`python/cudnn/sdpa/frost/SUPPORT_MATRIX_TRACKER.md` 在本固定版本已明确标为历史 tracker，正文可能混有旧快照与开发记录。当前支持入口转到同目录 `support/README.md` 及分架构页；缺少已迁移章节不等于该功能不支持。查某个训练模式时，应读对应固定页、实际 plan admission 和测试，不能沿旧表推导全部架构的最新支持，也不因显式 engine 拆分就认定数学语义或默认选择都变了。

## 现行官网导航与源码边界

开放操作的当前官网入口为 [Operations overview](https://docs.nvidia.com/cudnn/latest/operations/overview)，BSA 为 [Block Sparse Attention](https://docs.nvidia.com/cudnn/latest/operations/sparse_attention/bsa)。旧 `fe-oss-apis` 网页 URL 和哈希保留为当时固定历史，不能继续当作当前导航。本轮新版网页采用官网直读与本地原创说明，不随本仓复制整页；源码固定证据另按对应文件许可处理。

本轮实际变更涉及无显式 handle 时的当前流、按 handle 设备规划/编译、逐实现的 Stats-stride note、ragged 对齐，以及 Grouped GLU 的 gate/up 排列。源码中的1.34.0是所选 develop 树的项目版本，不证明 stable wheel 或 HCU 具备相同能力。完整 SDPA 训练仍需同一 forward/backward 的 Stats、mask、dtype 与真实选定 plan，不能把新增 decode-only 导出当作训练反向支持。

## 来源与版本复核

- [nvidia-cudnn-frontend: README.md](https://github.com/NVIDIA/cudnn-frontend/blob/f88a1ef2a35bc405967691dd798eb062298fcd9a/README.md)
- [nvidia-cudnn-frontend: LICENSING.md](https://github.com/NVIDIA/cudnn-frontend/blob/f88a1ef2a35bc405967691dd798eb062298fcd9a/LICENSING.md)
- [nvidia-cudnn-frontend: include/cudnn_frontend/graph_interface.h](https://github.com/NVIDIA/cudnn-frontend/blob/f88a1ef2a35bc405967691dd798eb062298fcd9a/include/cudnn_frontend/graph_interface.h)
- [nvidia-cudnn-frontend: python/cudnn/_pygraph.py](https://github.com/NVIDIA/cudnn-frontend/blob/f88a1ef2a35bc405967691dd798eb062298fcd9a/python/cudnn/_pygraph.py)
- [nvidia-cudnn-frontend: docs/fe-oss-apis/overview.md](https://github.com/NVIDIA/cudnn-frontend/blob/a7269d7607db343fb099dabf6d8fef47f4a2498c/docs/fe-oss-apis/overview.md)
- [nvidia-cudnn-frontend-docs: index](https://docs.nvidia.com/cudnn/overview)
- [历史官网 open-kernels 固定证据](https://docs.nvidia.com/cudnn/fe-oss-apis/overview)

本文根据列出的固定源码和教程整理。官网内容指纹与 Git 提交分别记录；官网最新、源码分支、已发布 wheel 和实际 HCU 分支不是同一个版本。以上为源码/教程阅读与 HCU 适配建议，未在 HCU 上执行这些 NVIDIA 示例或宣称性能、loss 验证通过。更新时同时复核本页、同库总览、相关案例及 Skill。

## 版本线与当前能力入口

源码专题本次跟踪官方 `develop@cce3d38a59f3a8a0f3e0b7f3c2071d103ccf09dd`，项目版本为1.34.0，选定源码复核日期为2026-11-27；此前 `623ad8ff498a` 的1.33.0及更早固定原件与引用继续保留其历史范围。已发布包、`main` 和官网滚动版本另行确认，不能按分支名字认定它们包含相同机制。运行配方必须固定实际 Frontend、cuDNN backend、CUDA、GPU 和可选 DSL 版本。

[FlexAttention plan 与 autograd](../topics/flex-attention-plans.md) 补足可编译稀疏 mask 的执行生命周期；[开放 Kernel](../topics/open-kernel-fusions.md) 包含 grouped GEMM、BSA/DSA 的缓冲与精度约束。这些源码结论是候选方法，不构成 HCU 库的支持清单。

本次补充执行 recipe 的版本与资格失效、逐 plan 的 Stats-stride 能力声明、caller-owned workspace 容量与设备/stream 上下文，以及 BSA 元数据缓存和 DSA deterministic dKV 模式。原有 Graph retention、direct population、nanobind、地址对齐、plan 排序与 FlashInfer 消费合同继续保留；新接口不扩大 HCU 的部署支持。官方文档位于 `docs.nvidia.com/cudnn/`；高层 `with cudnn.Graph` 与显式入口按版本说明，某些网页仍保留旧 JAX 别名，不将官网与源码拼成一套调用。

## 2026-11-18 固定依据

- [python/cudnn/__init__.py](https://github.com/NVIDIA/cudnn-frontend/blob/623ad8ff498acdaa860fbc8191d2afeaea90e400/python/cudnn/__init__.py)
- [python/cudnn/sdpa/frost/SUPPORT_MATRIX_TRACKER.md](https://github.com/NVIDIA/cudnn-frontend/blob/623ad8ff498acdaa860fbc8191d2afeaea90e400/python/cudnn/sdpa/frost/SUPPORT_MATRIX_TRACKER.md)
- [docs/utilities/python_graph_and_execution_backends.md](https://github.com/NVIDIA/cudnn-frontend/blob/623ad8ff498acdaa860fbc8191d2afeaea90e400/docs/utilities/python_graph_and_execution_backends.md)

新增迁移支持文档的固定入口：

- [python/cudnn/sdpa/frost/support/README.md](https://github.com/NVIDIA/cudnn-frontend/blob/623ad8ff498acdaa860fbc8191d2afeaea90e400/python/cudnn/sdpa/frost/support/README.md)
- [python/cudnn/sdpa/frost/support/sm90.md](https://github.com/NVIDIA/cudnn-frontend/blob/623ad8ff498acdaa860fbc8191d2afeaea90e400/python/cudnn/sdpa/frost/support/sm90.md)
- [python/cudnn/sdpa/frost/support/sm100.md](https://github.com/NVIDIA/cudnn-frontend/blob/623ad8ff498acdaa860fbc8191d2afeaea90e400/python/cudnn/sdpa/frost/support/sm100.md)
- [python/cudnn/sdpa/frost/support/sm107.md](https://github.com/NVIDIA/cudnn-frontend/blob/623ad8ff498acdaa860fbc8191d2afeaea90e400/python/cudnn/sdpa/frost/support/sm107.md)
- [python/cudnn/sdpa/frost/support/sm120.md](https://github.com/NVIDIA/cudnn-frontend/blob/623ad8ff498acdaa860fbc8191d2afeaea90e400/python/cudnn/sdpa/frost/support/sm120.md)
