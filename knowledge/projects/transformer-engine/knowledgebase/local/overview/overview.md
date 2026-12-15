---
id: official-transformer-engine-wiki/overview
title: Transformer Engine 官方工程：定位、目录与训练调用链
engine: transformer-engine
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
- source: nvidia-transformerengine
  path: docs/installation.rst
  commit: be0c0e43cc3c5b43b6536eda380b8efb7bf0b8fc
  sha256: 9d8408b950298c550a9d0ce27793ed5538da6abd1beae0318f770de2206038b5
- source: nvidia-transformerengine
  path: setup.py
  commit: be0c0e43cc3c5b43b6536eda380b8efb7bf0b8fc
  sha256: e135494966b54808670dc5cf879daefec0fcf57438f4eed9a9a762dd63651715
- source: nvidia-transformerengine
  path: docs/envvars.rst
  commit: be0c0e43cc3c5b43b6536eda380b8efb7bf0b8fc
  sha256: 12cf89c164422b72ff7bc7afc3350cd7524744f9bf300a0e9e93d997c3e6269a
- source: nvidia-transformerengine
  path: README.rst
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: 7ec335c82227680e55c8047d90db0e99a87d0c10d3d6d43d7b54d54e2d5f9e0a
- source: nvidia-transformerengine
  path: .gitmodules
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: f59cb931b9c260f59fdf31beaf800a8df536fa50eec9470b381d3bf7b1e62986
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/module/linear.py
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: e9252b8c18270c17ea700c4417fa0314de19905eac4da63051fa6743765b2781
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/attention/dot_product_attention/dot_product_attention.py
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: a53e5b2a34344a195ce950f1f7556a527bb7932fbc9102efa7cd74af3ef6bcd9
- source: nvidia-transformerengine
  path: transformer_engine/common/recipe/__init__.py
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: 5a310fcc898d08283309d10fc768a7dd1b879a73fab73b342488dfb79131b10f
- source: nvidia-transformerengine-docs
  path: index
  commit: 7d26f4a31e4eae8c11f1eadb6a5deee3f2123b88ac0397752c1fe8d1d2a41878
  sha256: ba77831cd3aa9167b13990ef74473abf53a57d33b604e39bd4f25ebae8b9e2ad
  url: https://docs.nvidia.com/deeplearning/transformer-engine/index.html
  revision_kind: web-content-fingerprint
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/module/grouped_linear.py
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: 81285c46ceb62f2b01fe4331ca6c74de18f0ccc1f81085d5d6509b00b98ac9ce
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/attention/dot_product_attention/utils.py
  commit: 720b25258be3b60f482afff8aef00d4cad88fa16
  sha256: a014f57a3600d9c1156d91d6e426bb4ee8fbe0418b1776dbea89be98fcc73be3
- source: nvidia-transformerengine
  path: docs/installation.rst
  commit: 8e89d3ad8b2ce7adb9a8ad4bd5798197db16de8b
  sha256: 86372814c4a1f14ef7be6bbbfd20c707ccd63a0e0bd707cce645b4bf4263fa0e
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/ops/fused/grouped_mlp.py
  commit: 8e89d3ad8b2ce7adb9a8ad4bd5798197db16de8b
  sha256: 244df5eb49c4c1d4d87e91e677c1b2971dbe73fe4633ba658aa60d5f40b87f7d
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/csrc/extensions/normalization.cpp
  commit: 8e89d3ad8b2ce7adb9a8ad4bd5798197db16de8b
  sha256: 601ff099c756b2dbb8d3a8fed6c719733bc6555a59d5a1668a858f6b8dbf88ef
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/quantization.py
  commit: 8e89d3ad8b2ce7adb9a8ad4bd5798197db16de8b
  sha256: d2cc28ae1002f27ea5d3cd1b2c9ceb542d5f74c335d57857a55962ace8900b52
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/graph.py
  commit: 8e89d3ad8b2ce7adb9a8ad4bd5798197db16de8b
  sha256: fc572e3a4c0531d69e8c99ed9d7e0cdd9c3cbb9e8c12beee07c7d3b88bdee06c
- source: nvidia-transformerengine-docs
  path: index
  commit: 72dfe3c00c835bfb71c36479763bab8eeae6d77778d3365ad380723d9ea62843
  sha256: c563e1c9e35db804f571ee461bac5ec9e318903877452d3be8671e00ea63bb52
- source: nvidia-transformerengine
  path: docs/envvars.rst
  commit: 0c4a13f48b01bf2b06f9bcf4b3b44d2b3f5766b0
  sha256: a600d4fff5e53edfce59eb309657d26a136378ee0bb3af8a8d31f93d8fb519c6
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/ops/fused/grouped_mlp.py
  commit: 0c4a13f48b01bf2b06f9bcf4b3b44d2b3f5766b0
  sha256: 38d6d5aefbfa6ed258bfb5a9f83213cba569c5ed1dfb78f6b1e8fbd675cf7267
- source: nvidia-transformerengine
  path: transformer_engine/pytorch/module/base.py
  commit: 0c4a13f48b01bf2b06f9bcf4b3b44d2b3f5766b0
  sha256: 3be70209e9b0ae7530cc0e738b02c8573d5086d706a9cf96d0df98e4a5adcef6
---
# Transformer Engine 官方工程：定位、目录与训练调用链

## 新的构建与执行条件

`be0c0e43cc3c` 的安装下限为 cuDNN 9.18.1、Frontend 1.35.1、apache-tvm-ffi 0.1.12，另需 Python development headers，setup 加入 nvidia-cutlass-dsl>=4.8.0。JAX 扩展的 Frontend 头文件与包版本需匹配，升级后重建。

CuTeDSL 运行开关改为默认开启。NVFP4 stochastic rounding 在 CuTeDSL 与 CUDA C++ 中使用不同随机 bits，同 seed 不证明相同输出。先确认实际 kernel 路线再比较数值，HCU 仍按自己的分支与 ABI 核对。

依据固定版本的[docs/installation.rst](https://github.com/NVIDIA/TransformerEngine/blob/be0c0e43cc3c5b43b6536eda380b8efb7bf0b8fc/docs/installation.rst)、[setup.py](https://github.com/NVIDIA/TransformerEngine/blob/be0c0e43cc3c5b43b6536eda380b8efb7bf0b8fc/setup.py)、[docs/envvars.rst](https://github.com/NVIDIA/TransformerEngine/blob/be0c0e43cc3c5b43b6536eda380b8efb7bf0b8fc/docs/envvars.rst)。未执行上游测试或目标硬件验证。下文旧版结论沿用各自固定证据。

## 为什么训练工作流要单独维护 TE

TE 不仅是 FP8 开关。训练引擎把 Linear、归一化、MLP、attention、低精度状态和部分并行通信交给它；一次 Python 调用内部可能包含多个 kernel、数据重排与通信。性能变化或 loss 异常应追到实际 module、autograd 状态和底层分发，不能停在 Megatron 配置项。

官方工程以 NVIDIA 软件/硬件为目标，提供 PyTorch、JAX 及公共底层接口。本 Wiki 重点跟踪大模型 PyTorch 训练路径；JAX 入口可从官方文档扩展，未宣称逐接口覆盖。HCU 任务仍优先采用当前 HCU TE 分支已有的安装和运行方式。

## 目录导航

| 目录/文件 | 用途与适合回答的问题 |
| --- | --- |
| `transformer_engine/pytorch/module/` | Linear、LayerNormLinear/MLP、GroupedLinear 等模块；从 forward/backward、参数与梯度所有权看融合边界。 |
| `pytorch/quantization.py`、`common/recipe/`、`pytorch/tensor/` | 量化上下文、amax/scale、格式与存储布局；排查 recipe、缓存和保存恢复。 |
| `pytorch/attention/dot_product_attention/` | attention 入口、后端选择、实际实现及 context parallel；核对 fused/flash/unfused 分发。 |
| `pytorch/ops/` | 可组合算子与 OperationFuser；forward/backward 的融合组合。 |
| `pytorch/graph.py`、`cpu_offload.py`、`distributed.py` | graph 捕获、激活生命周期、分布式包装；与训练调度一起阅读。 |
| `transformer_engine/common/` | GEMM、归一化、量化、fused attention 等底层实现；设备特定路径不能视作 HCU 直接可用。 |
| `docs/`、`examples/pytorch/`、`benchmarks/gemm/`、`tests/pytorch/` | 官方教程、运行配方、独立 shape 测量与数值/后端回归。 |
| `.gitmodules`、`setup.py`、`build_tools/` | 构建入口与依赖锁；CUTLASS、googletest、NCCL 扩展的 gitlink 要随所选提交核对。 |

## 从模型到证据的路径

1. 在 Megatron layer spec/TE wrapper 或其他引擎替换层中确认实际实例化的 TE 类。
2. 从模块 forward 追 quantizer、权重 workspace、布局、process group 和 saved tensors。
3. 查看 backward 的 dgrad/wgrad、主梯度累积、额外通信与量化更新。
4. 对照 trace 中真正发出的 kernel、collective 与实际 shape；类名相同不证明使用同一种融合。
5. 回到固定提交的底层实现和测试解释差异，建立局部正确性、显存与端到端收益证据。

## 阅读入口

- [安装、测试与环境](../guides/build-run-test.md)
- [低精度与缓存](../topics/precision-and-cache.md)
- [attention 与 cuDNN 链路](../topics/attention.md)
- [并行 overlap、graph 与显存](../topics/overlap-and-memory.md)
- [融合与 GEMM 建模](../topics/fusion-and-profiling.md)
- [官方教程与更新](../changes/tutorials-and-update.md)

## 来源与版本复核

本轮机制复核固定官方 main `0c4a13f48b01bf2b06f9bcf4b3b44d2b3f5766b0`，日期为2026-11-27；2026-11-18 的 `8e89d3ad8b2c` 与此前固定来源保留各自适用范围。Grouped MLP 的 block-scaled 路线与 BF16 canonical-layout 路线分别检查 cuDNN Frontend 版本、wrapper 能力、设备 offsets、权重布局和梯度累加。RMSNorm 新增 cuDNN compact-scale→GEMM swizzle 路线；默认 TE column-only 包装的形状缺口仍按具体调用条件保留。Graph RNG 与 recipe 准入也已变化，不能用旧 Python helper、环境变量或模块行号代表当前实现；详见对应专题。

- [nvidia-transformerengine: README.rst](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/README.rst)
- [nvidia-transformerengine: .gitmodules](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/.gitmodules)
- [nvidia-transformerengine: transformer_engine/pytorch/module/linear.py](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/transformer_engine/pytorch/module/linear.py)
- [nvidia-transformerengine: transformer_engine/pytorch/attention/dot_product_attention/dot_product_attention.py](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/transformer_engine/pytorch/attention/dot_product_attention/dot_product_attention.py)
- [nvidia-transformerengine: transformer_engine/common/recipe/__init__.py](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/transformer_engine/common/recipe/__init__.py)
- [nvidia-transformerengine-docs: index](https://docs.nvidia.com/deeplearning/transformer-engine/index.html)

本文根据列出的固定源码和教程整理。官网内容指纹与 Git 提交分别记录；官网最新、源码分支、已发布 wheel 和实际 HCU 分支不是同一个版本。以上为源码/教程阅读与 HCU 适配建议，未在 HCU 上执行这些 NVIDIA 示例或宣称性能、loss 验证通过。更新时同时复核本页、同库总览、相关案例及 Skill。

## 新增精读路线

- [RMSNorm→MXFP8 融合](../cases/rmsnorm-mxfp8-fusion.md)：分发条件、两向量化布局、FP32 reference、workspace、上限估计及当前 Python column-only 入口缺口。
- [Grouped MLP 低精度权重布局](../cases/grouped-mlp-weight-layout.md)：NVFP4 单 group 的物理转置与逻辑形状、MXFP8 独立表示、前后向回归。

二者供发现融合和精度问题时按需联查；现有 HCU TE/Flash-Train 能力仍通过 HCU-Knowledge 与实际依赖分支确认。本轮另核对 grouped MLP 的非融合 GEMM 分发、NVFP4 canonical layout 与单 grouped 参数拒绝、Userbuffers 按层初始化，以及实验 activation table 的舍入边界，见相应专题。

## 本次补充的实现与测试依据

- [nvidia-transformerengine: transformer_engine/pytorch/module/grouped_linear.py](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/transformer_engine/pytorch/module/grouped_linear.py)
- [nvidia-transformerengine: transformer_engine/pytorch/attention/dot_product_attention/utils.py](https://github.com/NVIDIA/TransformerEngine/blob/720b25258be3b60f482afff8aef00d4cad88fa16/transformer_engine/pytorch/attention/dot_product_attention/utils.py)
