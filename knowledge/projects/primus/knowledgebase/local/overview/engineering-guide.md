---
id: ecosystem/primus
title: AMD Primus：配置、后端补丁、并行与恢复
engine: primus
kind: authored
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-reading
runtime_validated: false
reviewed_on: '2026-12-15'
coverage: frozen source delta and consumer review; unchanged files rechecked; no HCU
  runtime validation
sources:
- source: amd-agi-primus
  path: README.md
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: 2d1bca053a8e10b7fdf55e859aac1c9058a2a7e439be1922ea65486f3c5c404f
- source: amd-agi-primus
  path: .gitmodules
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: b8851f80ca77c6e30434e4beeb3e666dd07f53d08241940d997ef4695aadb53b
- source: amd-agi-primus
  path: pyproject.toml
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: 9210165bd9a0b88af34750e9e9e79a51b79f5857bb49cd169587749fe8b866ea
- source: amd-agi-primus
  path: docs/01-getting-started/release-notes.md
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: 9ec28e457b212b7ae4763ec8b4eb5c27e6c66779c2b9ec3c41e33675e6eacc97
- source: amd-agi-primus
  path: docs/02-user-guide/configuration-system.md
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: 75400ddb115e87b357745d06f73a4e086e6f750dc3db352e5205444fafdc89a9
- source: amd-agi-primus
  path: docs/02-user-guide/megatron-lm-training.md
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: e1c828a5bb9b42ad164a0962034704d60d59ed878a80866a3f7ae284f207bb22
- source: amd-agi-primus
  path: primus/core/runtime/train_runtime.py
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: 63c969944700b1d63d2393a9e96cb79ff373f25541f6f1e1fef060bdeb57de1c
- source: amd-agi-primus
  path: primus/core/patches/patch_runner.py
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: 330529f72986ec1d291222b0c3fbf556863ca03b7e72c986cba1f2ac081a645e
- source: amd-agi-primus
  path: docs/04-technical-guides/fault-tolerance-and-elastic-training.md
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: 95a139372f53910555884c391081d1a6da9cae86901aadd20ca4ce32b174be00
- source: amd-agi-primus
  path: primus/backends/megatron/patches/args/mock_data_patches.py
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: 75a7844f025cc9ab464ed5101d9cab182d0870d216c0d53688d299df12c3d6c5
- source: amd-agi-primus
  path: primus/backends/megatron/patches/args/rocm_arg_validation.py
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: e315df8c624f52567641d42ef2a100cfe687ae6ffd5f469a05e5bc1fe0d8ea28
- source: amd-agi-primus
  path: runner/helpers/hooks/05_check_expandable_segments.py
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: ba3859c90b2840a29b5bd098a63b9ee0fe75b26bb5e492df63dc15d17192e8b0
- source: amd-agi-primus
  path: runner/primus-cli-direct.sh
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: 318b0ec634ca27688f5c716ba7423f18453d7b37d431ebdfe40e8a273ab6d4ed
- source: amd-agi-primus
  path: primus/core/launcher/parser.py
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: 263461f9befd3bc7107c507994589bc313713d2affc9921a3f72734955165fba
- source: amd-agi-primus
  path: tests/unit_tests/backends/megatron/patches/test_mock_data_patches.py
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: 7b75eb1891c43c494e7658237ae4c176fcba81d2f88de6af391a504468a139c2
- source: amd-agi-primus
  path: tests/unit_tests/backends/megatron/test_rocm_arg_validation.py
  commit: bab82720d72cadbdfbedcc050c9fb49de3b353be
  sha256: e3f0d1747f0bcfc4ff8225214d94e59c0700abbf43c956f3117556d3e7341f19
- source: amd-agi-primus
  path: README.md
  commit: 30dd51aa6de152d6fda0076aa34c6367bd917607
  sha256: 11020cad8b2d56f1bf00d840c5c76694b9b528d5ef4e1e7af4bd8af96a288069
- source: amd-agi-primus
  path: .gitmodules
  commit: 30dd51aa6de152d6fda0076aa34c6367bd917607
  sha256: ebd4143c0414f7e0408927980e81d777bccefe5f7e8bd002f093b1a63555d8d2
- source: amd-agi-primus
  path: docs/01-getting-started/release-notes.md
  commit: 30dd51aa6de152d6fda0076aa34c6367bd917607
  sha256: eb9b6d471d75be1be012ac6f573467bfabc04fcaefa6e573860ec1a0f3714e73
- source: amd-agi-primus
  path: docs/02-user-guide/megatron-lm-training.md
  commit: 30dd51aa6de152d6fda0076aa34c6367bd917607
  sha256: 5389a8559631009dd03fe3edb594c1f7f69974bd9b06f9d9bc39811da1495505
- source: amd-agi-primus
  path: primus/backends/megatron/patches/args/rocm_arg_validation.py
  commit: 30dd51aa6de152d6fda0076aa34c6367bd917607
  sha256: 2ee841ebe3eac729edae33373693b5deb0dd1d315f3104a0d72c9f7df762c24e
- source: amd-agi-primus
  path: tests/unit_tests/backends/megatron/test_rocm_arg_validation.py
  commit: 30dd51aa6de152d6fda0076aa34c6367bd917607
  sha256: 0da2e3b96ab8267dabf1c2b02703aa2cf5eb30e8557991d4caa6b528abbc9f06
- source: amd-agi-primus
  path: primus/backends/megatron/core/models/diffusion/common/config.py
  commit: 30dd51aa6de152d6fda0076aa34c6367bd917607
  sha256: 5d8fdf803dbdad9bfb0f6c21bbfe879c5e6ec2c33c8e4926b086dae552df05e0
- source: amd-agi-primus
  path: primus/backends/megatron/core/models/diffusion/flux/config.py
  commit: 30dd51aa6de152d6fda0076aa34c6367bd917607
  sha256: af87aa7758b9af3ad6b540c970c9fe20d6fec1b9da727e03b8c265cdf9ad17f8
- source: amd-agi-primus
  path: primus/backends/megatron/core/models/kimi_k3/kimi_k3_transformer_config.py
  commit: 30dd51aa6de152d6fda0076aa34c6367bd917607
  sha256: 7ce2063cfb3d13d39a88141d9aca7c5c29f8146b76731fbb885df4cad070bbd2
- source: amd-agi-primus
  path: docs/02-user-guide/projection.md
  commit: 30dd51aa6de152d6fda0076aa34c6367bd917607
  sha256: 14c1b277427ccdfc2dd233ce8876918ff1af7987a07dc073aa6997ac9915d22f
- source: amd-agi-primus
  path: primus/backends/megatron/core/models/minimax_m3/minimax_m3_transformer_config.py
  commit: 30dd51aa6de152d6fda0076aa34c6367bd917607
  sha256: a2cbb8b2af0dba10a8d06886ec78785c84e0c8d34ec878e1532a8a27738c39ff
- source: amd-agi-primus
  path: primus/backends/megatron/patches/args/rocm_arg_validation.py
  commit: 388f3b62e6d826f79d400201e248c4bb5dc0046c
  sha256: 966bad83828f5481cd0f7832233ed5a3256abbe3dd9dafb0ce7b9dd0a7fa84d4
- source: amd-agi-primus
  path: primus/backends/megatron/core/models/kimi_k3/kimi_k3_transformer_config.py
  commit: 388f3b62e6d826f79d400201e248c4bb5dc0046c
  sha256: 6af0f6b8b6212ba428e1352198395ea7de9902b5364855febb03f0cdb22a651b
- source: amd-agi-primus
  path: primus/backends/megatron/core/models/minimax_m3/minimax_m3_transformer_config.py
  commit: 388f3b62e6d826f79d400201e248c4bb5dc0046c
  sha256: b80e8a461123d8d03f0f6b7d6fa9d0cfcac6d941e696162843a622070dc890db
- source: amd-agi-primus
  path: primus/backends/megatron/patches/args/rocm_arg_validation.py
  commit: 9a4bd9d9d376643a6d9d772501c30144ce16d764
  sha256: 0f5f3d99970ae1df21fd63feffe224b9f6f5c90225490bdd3bcbc2ce67b01b7b
- source: amd-agi-primus
  path: primus/core/runtime/train_runtime.py
  commit: 9a4bd9d9d376643a6d9d772501c30144ce16d764
  sha256: e7f64633060e9ce591a01ae07a59980a4792bf6f7a35f9d93b2dd4d12711ed77
- source: amd-agi-primus
  path: primus/backends/megatron/core/models/diffusion/flux/config.py
  commit: 9a4bd9d9d376643a6d9d772501c30144ce16d764
  sha256: ac571434cd12606344b4d29f09a4b18cf40cb938ed0a1e03220e59c3c7b03f16
retrieved_on: '2026-11-27'
---

# AMD Primus：配置、后端补丁、并行与恢复


## 运行配置、注意力后端与异构 checkpoint

固定 `9a4bd9d9` 的运行时会先展开 YAML 的 `extends` 再应用 `env`，继承环境也参与最终配置，子文件同名键优先。记录最终生效的环境与参数，避免只检查叶子文件。xAttention 现在由 `turbo_attention_backend=xattention` 选择，并要求 `enable_primus_turbo` 与 `use_turbo_attention`；`enable_turbo_attention_float8` 决定 FP8/BF16。旧 `use_xattention`、`xattention_precision` 被拒绝，混合精度后端字符串中夹带 xattention 也会失败。

Flux 的 joint/single block 必须使用拼写保留为 `hetereogenous_dist_checkpoint=True` 的异构分布式保存，关闭会显式拒绝。不同参数集合和形状不能共享同一个齐次堆叠命名空间。复用旧配方时先核对新开关和保存加载往返，不能只以启动成功验收。

[primus/backends/megatron/patches/args/rocm_arg_validation.py](https://github.com/AMD-AGI/Primus/blob/9a4bd9d9d376643a6d9d772501c30144ce16d764/primus/backends/megatron/patches/args/rocm_arg_validation.py) [primus/core/runtime/train_runtime.py](https://github.com/AMD-AGI/Primus/blob/9a4bd9d9d376643a6d9d772501c30144ce16d764/primus/core/runtime/train_runtime.py) [primus/backends/megatron/core/models/diffusion/flux/config.py](https://github.com/AMD-AGI/Primus/blob/9a4bd9d9d376643a6d9d772501c30144ce16d764/primus/backends/megatron/core/models/diffusion/flux/config.py)

本节依据所列固定源码与文档，未执行目标设备测试。以下既有章节保留各自注明的版本和验证范围。

## 1. 定位与 HCU 参考边界

Primus 为多个训练后端提供统一配置、启动、补丁、测试及性能/运维入口。Megatron-LM、Megatron Bridge、TorchTitan、MaxText 等是它调用的后端；Primus 本身不是这些训练循环的全部实现。SpecForge 的 draft-model 训练另有独立 ROCm 镜像与指南：offline 先 capture hidden states 再 train，online 组织 SGLang、producer/consumer 与 Mooncake，不能当作 Megatron 主训练循环的同一套数据/状态契约。适合借鉴的是启动契约、后端参数传播、编译与通信调度、重算及优化库接入；这些外部后端未在 HCU 全面验证。

当前父仓 `.gitmodules` 的 Megatron 路径指向 **NVIDIA/Megatron-LM**，不存在一个名为 `Primus-LM` 的独立 gitlink。产品或包描述出现 Primus-LM，不能据此指定另一仓 HEAD 作为实际依赖。任务采用的 HCU Primus-LM patch、AMD Primus 父仓和它锁定的官方 Core 应分别记录；通过 HCU-Knowledge 找当前可读 HCU 仓与活跃分支，再对照本页机制。

## 2. 工程目录与问题入口

| 路径 | 职责与继续阅读位置 |
| --- | --- |
| `runner/primus-cli`、`runner/helpers/` | direct/container/Slurm 启动、变量透传、设备和网络选择；多机脚本失效先查这里 |
| `primus/core/launcher/` | Python train/benchmark/projection/preflight 参数及命令组装 |
| `primus/core/config/`、`primus/configs/` | YAML 继承、module/model/platform 配方；查最终值而非只查某个 YAML |
| `primus/core/runtime/train_runtime.py` | `PrimusRuntime` 统一配置、环境、adapter、trainer 生命周期 |
| `primus/core/patches/` | 补丁 registry、上下文、条件、优先级及异常策略 |
| `primus/backends/megatron/` | Megatron trainer、模型及按功能划分的 patches；继续到实际被替换 Core/TE 符号 |
| `primus/backends/transformer_engine/` | Primus 的 TE overlap 对应实现，不是任意 TE 包的通用别名 |
| `tests/unit_tests/`、`tests/runner/` | 配置、补丁、版本契约与 launcher 测试；分布式性能仍需真实设备 |
| `docs/01-getting-started` 至 `06-developer-guide` | 安装、发布、训练、并行、优化、checkpoint 与开发测试 |

## 3. 安装、子模块及版本

`pyproject.toml` 要求 Python >=3.10，提供两个入口：`primus-cli` 是统一 Bash runner，`primus` 是 Python 命令。先按官方 bare-metal 或容器安装指南确认实际 Torch/ROCm/TE/Primus-Turbo，再安装父仓与后端；仅装 Python 壳不能证明后端扩展可用。递归 clone 或 submodule update 应保留父提交及 gitlink，避免“父仓固定、子仓浮动”。

2026-11-18 核对父仓 `0ea805946fb45e12e49e28c7217fa194733ea5dc` 的完整树及以下 gitlink，见[固定父树证据](../../../../../catalog/parent-links-20261118.json)。相对 2026-11-04 的 `bab82720`，下表仅 MaxText 推进，其他四项未变；父仓改动与各后端版本分别判断：

| gitlink | 实际固定提交 |
| --- | --- |
| `third_party/Megatron-LM` | `4b4acac9a1d28ea6829c8d4f566d75698a21249d` |
| `third_party/Megatron-Bridge` | `9577b1280eaadd60b9d7b0ce6df09ac80e87e323` |
| `third_party/torchtitan` | `73a0e6979dd10b6b1904098eb3c8f62c18ab87ce` |
| `third_party/maxtext` | `2fb48f50e8614650639802ec304e2195c27d7598`，URL 为 ROCm/maxtext |
| `third_party/HunyuanWorld-Mirror-rocm` | `c61300e47ce06db2f02c8e2551aae68be7ae3a0b`，URL 为 Tencent-Hunyuan/HunyuanWorld-Mirror；本页只核对依赖身份，未审计完整训练实现 |

2026-11-18 固定 `0ea805946fb45e12e49e28c7217fa194733ea5dc` 的 README 将 wheel/tag 入口改为 `26.9.0`，指南推荐 `rocm/primus:v26.9` 配合 `release/v26.9`；wheel 仍提供 CLI 而不包含全部重型后端，`primus-cli deps sync --dir ...` 首次使用可能下载，不能承诺离线。发布说明区分 PyTorch 镜像的 2.16 pre-release / ROCm 10.2 nightly，与 `rocm/jax-training:maxtext-v26.9` 的 JAX 0.12.0 / ROCm 10.3 nightly；同一 v26.9 标签不表示栈一致，安装时核对容器实际元数据与依赖。上述是官方发布配对，本页精读 main 不是该 release 的自动替身，也未验证镜像或 HCU 适用性。容器可实际执行挂载的 host checkout，仍要核对 `import` 路径、git revision、共享库和 backend 日志，不能只读镜像内烘焙版本。旧 v26.8 的发布配对及数据继续只适用于原记录。

2026-11-27 本轮登记路径固定为 `30dd51aa6de152d6fda0076aa34c6367bd917607`。README/训练指南已推进 `rocm/primus:v26.10`、`release/v26.10` 和 26.10.0 wheel；wheel 仍不包含全部后端。发布说明分别列 PyTorch 2.16 pre-release / ROCm 10.3 nightly（20261111）和 JAX 0.12.0 / ROCm 10.3 nightly（20261109），二者的 Transformer Engine 都有各自的 2.21 dev 来源。镜像烘焙提交、release checkout 与本页 main 固定 SHA 分开核对；相同 v26.10 标签不证明栈相同、全部 main 修复已进入镜像或适用于 HCU。

MaxText 的 branch hint 在 2026-11-18 为 `release/v26.10`，本轮 `.gitmodules` 又改为 `rocm-main`。hint 仅是分支提示，不能替代父树 gitlink；上表保留 11-18 的依赖身份。本轮固定父树 `30dd51aa` 中 MaxText gitlink 为 `57de8f3d`，同表的 Megatron-LM、TorchTitan、Megatron-Bridge 与 MaxDiffusion gitlink 字节未变。[本轮父树证据](../../../../../catalog/parent-links-20261127.json)独立 Megatron-LM main 的新机制也不自动进入 Primus 锁定版本。

## 4. 配置、运行与测试

官方新的训练入口是 `./runner/primus-cli ... -- train pretrain --config ...`，已删除旧的 `examples/run_*` launcher。container、direct、Slurm srun 使用同一 YAML，但容器环境变量并非全部自动透传：例如官方指南明确 `PYTORCH_CUDA_ALLOC_CONF` 需要显式 `--env` 或 container 配置；host export 不能证明容器收到。先读目标提交 CLI help 和实际 HCU 启动方式，不照抄 MI 系列设备/NIC 默认。

`extends` 按相对路径递归合并，后列配置覆盖前列，再应用自身配置。module 与 model 配置有独立冲突检查，experiment overrides 及 CLI override 再形成最终值。`work_group/user_name/exp_name/workspace` 标识工作路径；platform 省略时的默认平台不代表 HCU。top-level `env:` 由 runtime 在 backend import 之前导出；嵌套 module 的同名字段不自动获得该语义。

测试按配置解析→patch 单测→选定后端短训练→多 rank 通信/恢复展开。日志要能证明配置、设备隔离、backend、补丁和实际算子分发；`--dry-run` 只显示启动计划，`--export_config` 的参数存在也不能替代当前 runtime 是否真正写出了文件的检查。成功标准是实际 step 推进、数值基线、预期同步和可恢复 checkpoint，不能以 runner 返回或 import 成功代替。

## 5. 模型、数据与状态契约

模型 YAML 决定结构、dtype、attention/MLP、并行和 optimizer。保留模型真实性：缩层只用于明确的容量目的，不把配方误写成新模型；数据集类型、tokenizer、sequence length、有效 token、GBS/MB/梯度累计、shuffle 与恢复位置随实验保存。distributed optimizer 与 FSDP2 的约束不同，官方 guide 指出 FSDP2 不能照用其 distributed optimizer / parameter gather overlap 组合。

`mock_data_patches.py` 会清除真实数据路径并强制 NullTokenizer。先使用显式 `vocab_size`，缺省时从 tokenizer model 的 HF config 顶层或 text_config 推导词表并减一；随后 `_null_tokenizer_vocab_includes_eod()` 检查当前 Core 的新路径 `megatron.core.tokenizers.text.libraries.null_tokenizer.NullTokenizer.__init__` 是否含 `eod_id`，命中则再加一。旧路径导入失败时保持旧语义。因此显式词表在新 Core 下也可能调整，不能继续断言原样保留；应核对 tokenizer 接口、EOD、有效与 padded vocab、最终 embedding/output 尺寸，防止把模型大小变化计作吞吐改进。

下载、打开文件或 JSON 解析异常会被捕获；正常返回 None 才走默认词表并告警。`config.get(...)` 位于 try 外，非 mapping 配置、没有顶层有效词表且 `text_config:null` 等 schema 问题仍可能抛错，不保证所有配置失败都自动回退。HF ID 可能触发配置下载，本地 config 则直接读取。mock 吞吐比较需核对最终 embedding/output 和 padded vocab，不能把旧的默认大词表与新真实词表差异当作 kernel 加速；它仍不验证真实 token、监督或收敛。

参数 gather、grad reduce、重算、FP8/FP4、TE 缓存及 checkpoint 都影响状态生命周期。patch 被启用不意味着所有 dtype、MTP、VPP、共享参数、graph 和恢复组合都支持，必须按对应代码与单测矩阵选取。

## 6. 从配置到实际实现

`PrimusRuntime` 读取配置→导出 top-level env→初始化环境/分布式→选择 backend adapter→`prepare_backend` / `convert_config`→`build_args` 补丁→trainer 构造→`setup` 补丁与 setup→init→`before_train` 补丁→train→`after_train` 与 cleanup。补丁上下文携带 backend/version/model/module/runtime_state，registry 依条件和优先级选择；`PRIMUS_PATCHES=none` 可关闭，指定 ID 可限制范围。

一个容易忽略的行为：通用 `run_patches` 默认记录导入/执行异常，只有 `stop_on_error` 才传播；本轮 runtime `_run_phase_patches` 没有传这个选项。因此“某 patch 函数会 raise”不能证明整次训练会失败。采用性能特性时应检查成功日志、被替换函数与 trace；避免补丁失败后普通路径继续训练却被记作优化已生效。

当前源码为此增加了独立的入口校验，而不是只依赖 patch 抛错：`deferred_cross_entropy` 和 `use_turbo_cross_entropy` 替换同一 TE CE 符号，二者同时生效会在参数校验中硬拒绝。本轮 Muon 检查在 optimizer 名字含 `muon`，且 Turbo、Turbo grouped GEMM、MoE grouped GEMM、专家数及实际 MoE 层全部有效，并能通过 `find_spec("primus_turbo")` 找到包时拒绝运行；`moe_layer_freq` 为整数时须大于零，为列表时须至少有非零项。只有专家数字段、纯 dense 层或未安装 Turbo 不触发这条拒绝，仍要证明真实 dispatch；堆叠的三维专家权重不满足二维 Muon 正交化，可能静默交给 scalar optimizer，不能将其视为原优化器等价。回退需关闭 Turbo grouped GEMM，并在 sync-free MoE stage≥2 时同时下调 stage；随后复查最终参数组、dispatch、数值和性能，不能把换成 Adam 当作修复原配方。固定校验与对应单测见 [rocm_arg_validation.py](https://github.com/AMD-AGI/Primus/blob/30dd51aa6de152d6fda0076aa34c6367bd917607/primus/backends/megatron/patches/args/rocm_arg_validation.py)；测试定义已读，未在此执行上游训练。

## 7. 两类重点性能机制

- [编译与 DDP/TP overlap](../topics/primus-compile-overlap.md)：为什么参数 gather hook 要避开编译区域，TE1/TE2 路径如何选择，如何验证同步仍正确；关联 [已有案例](../cases/primus-compile-ddp.md)。
- [选择性重算与内存取舍](../topics/primus-recompute-memory.md)：全局层 ID、decoder/MTP、低精度 checkpoint 的正确性边界；关联 [已有案例](../cases/primus-layer-recompute.md)。

这些都应从实际瓶颈进入：减少 CPU graph break 或暴露通信、用少量重算换 HBM 容量，收益与额外 buffer、计算和调度成本一起测。另可追 Primus-Turbo、grouped GEMM、router backward，但不要因特性名称相同就认为 HCU 已支持。

### 投影、校准与当前模型配方

本轮 [projection 指南](https://github.com/AMD-AGI/Primus/blob/30dd51aa6de152d6fda0076aa34c6367bd917607/docs/02-user-guide/projection.md)区分 `simulate` 的 expected 与 `--bound ceiling`；`--headroom` / `--headroom-measured` 拆分 overlap、fusion、launch 等有假设的剩余空间，不能与 `--load-benchmark` 的整项实测替换同时使用。benchmark 的硬件校准按目标精度计时 GEMM、依据模型反解有效时钟（MX 使用 live SCLK），并测 STREAM 带宽，带宽取各模式最佳值再使用来自 MI325X 的 0.72 折减；该系数、理想通信隐藏和零 launch/bubble 假设不成为 HCU 常数或实际可得加速。保存设备、精度、原始实测、折减/覆盖值和模型假设，再用现场完整步配对检验；`--skip-hw-calibration` 或 `--hbm-bandwidth-gbps` 改变输入依据，报告需明示。

v26.10 的同名 GPT-OSS 配方修正不存在的 shared expert 及 RoPE/router 假设，旧新 TFLOPs 不能直接比较；tokens/sec 也须固定真实模型、token 和配方。MaxText 部分 MoE 配方改为 dropless，旧 dropping 配方不能作为相同工作量基线。Kimi K3 新增 `situ_backend="eager"`，MiniMax-M3 的融合、scatter、选路与 shared-tile-staging 开关均有默认关闭或形状/架构条件，部分路径明确限 gfx1250。配置和注释只说明候选入口；在当前 HCU 中须按实际依赖、输入、dispatch、局部数值及训练质量逐项验收，不能从布尔字段推导支持。

## 当前 ROCm 配方的实际分派

新 ROCm 校验在专家预取或流水首层前缀开启时检查前置条件。gfx1250 的 MXFP8 需要支持 E4M3 的 Primus Turbo GEMM，主参数保留 BF16 并拒绝 FP8 param gather。Kimi 的 FLA 选项与目标后端强相关。MiniMax 的部分 gfx1250 MSA 反向以 dS 工作区换掉重复计算，并按工作区预算退回重算。采用任一类似方法时核对选中的 forward/backward、峰值工作区、回退和数值顺序。以上机制来自 AMD 官方源码。

[rocm_arg_validation.py](https://github.com/AMD-AGI/Primus/blob/388f3b62e6d826f79d400201e248c4bb5dc0046c/primus/backends/megatron/patches/args/rocm_arg_validation.py) · [kimi_k3_transformer_config.py](https://github.com/AMD-AGI/Primus/blob/388f3b62e6d826f79d400201e248c4bb5dc0046c/primus/backends/megatron/core/models/kimi_k3/kimi_k3_transformer_config.py) · [minimax_m3_transformer_config.py](https://github.com/AMD-AGI/Primus/blob/388f3b62e6d826f79d400201e248c4bb5dc0046c/primus/backends/megatron/core/models/minimax_m3/minimax_m3_transformer_config.py)

## 8. 数值、诊断与恢复

compile 有效但步时不降时，查 graph breaks、hook 所属 bucket、通信是否已经隐藏；overlap 卡住时检查 rank group、collective 顺序、启停 hook 和共享参数；重算异常时检查全局层 offset、RNG、低精度 context 和 MTP。性能比较保持数据/GBS、热身和稳定窗口一致，阶段验证 loss 与梯度，不频繁以长训替代局部回归。

Turbo grouped GEMM 将一层专家堆成较大参数，optimizer 主梯度/状态的大块分配可能增加碎片和 peak reserved。ROCm 参数校验在未请求 expandable segments 时告警；全局 `05_check_expandable_segments.py` 在检测到请求后读取 Torch allocator snapshot，支持但未生效时退出失败。新版本随后在子进程执行一次 CUDA 设备 allocation / synchronize，60 秒超时退出失败，提示特定 ROCm 10.x 与 amdgpu DRM <3.64 的已知挂起组合；该提示不是 HCU 根因判定。子进程 `CalledProcessError` 当前仅 WARN/SKIP，之后仍会打印 verified 并返回 0，必须检查原始子进程结果，不能只读最后一行。两类检查都不自动证明显存收益或 HCU 可用，也不把某个 allocator 变量升级为通用默认。

这项启动检查有覆盖边界：当前 helper 只识别 `--config`，未识别 launcher 同时接受的 `--exp`；只从 YAML 取三个 allocator 字段，未按声明顺序应用其他环境项；direct runner 的 `direct.env` / `--env` 文件又在 hooks 之后加载。缺 Torch、无可见 GPU 或 snapshot 不暴露设置时会提示 skip 并返回 0。因此采用这些入口时核对最终进程的实际设置和检查日志，不能以 hook 返回 0 断言已验证。相关实现和讨论见 [#1257](../../upstream/prs/AMD-AGI--Primus/PR-1257.md)。

容错文档区分 scheduler + checkpoint 重新拉起、优雅退出、Megatron 进程内重启及 TorchTitan torchft 等；后者还有可选依赖，不是所有 backend 的共同能力。HCU 任务以既有 Cluster Manager 为主要恢复 owner，不能同时让 scheduler、engine 内部重启和 Agent 各自改机器池/重启。恢复验收必须核对模型、optimizer、scheduler、RNG、数据位置及恢复后的持续推进。

## 9. PR、发布与后续更新

官方发布说明、[Releases](https://github.com/AMD-AGI/Primus/releases)、[PR 列表](https://github.com/AMD-AGI/Primus/pulls) 是持续变化入口；main 的某项实现是否进入发布须按目标 tag 核实。当前 README/release notes 已给 v26.10 配对，不把新 main 的门禁自动宣称为所有旧 release 已回移。值得联查的固定 PR：[#1237 保留 HIP_VISIBLE_DEVICES](../../upstream/prs/AMD-AGI--Primus/PR-1237.md) 防止 runner 重置共享设备选择；[#1240 router backward BF16](../../upstream/prs/AMD-AGI--Primus/PR-1240.md) 是默认关闭且保留精度 fallback 的局部机制，需读其 Core/TE 依赖和测试。

新增的 [SpecForge 指南](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/docs/04-technical-guides/specforge/introduction.md) 和 [ZAYA1 验证记录](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/docs/04-technical-guides/zaya1/validation.md)分别提供后端路线和特定配方证据。后者记录的是 MI300X、GSM8K 短序列训练及另一个已发布权重的 forward 对照；MI355X 配方内容相同不代表该设备已跑，更不代表 HCU 训练/收敛通过。mock 词表变化见 [#1249](../../upstream/prs/AMD-AGI--Primus/PR-1249.md)，其多项配方调整的性能不能归为单独源码改动。

[全仓源码导航](../../upstream/source-map/amd-agi-primus.md)、[官方文档原文](../../upstream/docs/amd-agi-primus)用于继续深入。`wiki-search-pr "问题或符号" --engine primus` 可找未写案例的线上 PR，随后追固定代码。更新父仓时必须联查 gitlink、runner 环境契约、runtime/patch API、模型 YAML、两篇专题和案例，不能只刷新 README。

2026-11-04 的保留依据：`PrimusRuntime._run_phase_patches`、`run_patches`、配置继承和 ROCm 参数校验所引文件与上轮字节相同，故保留补丁异常默认记录、配置覆盖顺序和 allocator 告警的既有边界。parser 新增 backend alias 规范化和隐藏 `--backend`（阻止 argparse 将其缩写为 `--backend_path`），不代表仅传该字段就切换 trainer；继续以解析后的 module/framework 与启动器检查为准。重算 patch 已增加 Core 模块级函数路径，见对应专题；编译补丁自身未变也不能替代新 Core 的组合验证。

2026-11-04 的固定 GitHub 最近10条 release 观测包含 [`v26.8.0`](https://github.com/AMD-AGI/Primus/releases/tag/v26.8.0)（2026-10-12）；本页 main 的新补丁/CLI 不据此自动归入该发行版。没有遍历全部发行历史，仍沿目标 tag 与消费者 gitlink 核对。

2026-11-18 对 `0ea805946fb45e12e49e28c7217fa194733ea5dc` 的有界登记路径复核新增 v26.9 文档和上述 CE/Muon 门禁。diffusion 配置还新增 local MXFP4 的前向精度字段，以及 Flux 的 TE sensitive-layer/编译策略/full-recompute 拒绝条件，见[重算专题](../topics/primus-recompute-memory.md)。Kimi mixer 的配置注释新增 `eager_bcast` 及架构说明，不能仅从注释变更推断全部 native 实现或 HCU 已可用。GLM-5.3-Flash 等发布数字仍是来源设备/代理结构的验证报告，不能当全模型或 HCU 通过。未运行镜像、上游单测、设备性能或 loss 实验。

2026-11-27 的有界复核覆盖 48 条登记文件，其中 9 条相对上轮变化；更改集中于 v26.10 文档、投影校准、Muon 路径检测及 Kimi/MiniMax 配置。重算、compile/overlap 专题及已有案例直接引用的实现未变，继续保留其固定证据和边界，没有为本次刷新重复创建摘要。未运行上游测试、镜像或设备实验。

## 固定证据与复核范围

- [README.md](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/README.md)
- [.gitmodules](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/.gitmodules)
- [pyproject.toml](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/pyproject.toml)
- [docs/01-getting-started/release-notes.md](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/docs/01-getting-started/release-notes.md)
- [docs/02-user-guide/configuration-system.md](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/docs/02-user-guide/configuration-system.md)
- [docs/02-user-guide/megatron-lm-training.md](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/docs/02-user-guide/megatron-lm-training.md)
- [primus/core/runtime/train_runtime.py](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/primus/core/runtime/train_runtime.py)
- [primus/core/patches/patch_runner.py](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/primus/core/patches/patch_runner.py)
- [docs/04-technical-guides/fault-tolerance-and-elastic-training.md](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/docs/04-technical-guides/fault-tolerance-and-elastic-training.md)

- [primus/backends/megatron/patches/args/mock_data_patches.py](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/primus/backends/megatron/patches/args/mock_data_patches.py)
- [primus/backends/megatron/patches/args/rocm_arg_validation.py](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/primus/backends/megatron/patches/args/rocm_arg_validation.py)
- [runner/helpers/hooks/05_check_expandable_segments.py](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/runner/helpers/hooks/05_check_expandable_segments.py)
- [runner/primus-cli-direct.sh](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/runner/primus-cli-direct.sh)
- [primus/core/launcher/parser.py](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/primus/core/launcher/parser.py)
- [tests/unit_tests/backends/megatron/patches/test_mock_data_patches.py](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/tests/unit_tests/backends/megatron/patches/test_mock_data_patches.py)
- [tests/unit_tests/backends/megatron/test_rocm_arg_validation.py](https://github.com/AMD-AGI/Primus/blob/bab82720d72cadbdfbedcc050c9fb49de3b353be/tests/unit_tests/backends/megatron/test_rocm_arg_validation.py)

本页说明已阅读的官方源码、文档和机制。没有在 HCU 上执行这些上游测试；上游性能、发布状态与当前部署是否具备该能力应分别确认。更新时同时复核工程总览、相应专题、案例、调用方与依赖版本。
