---
id: engines/verl
title: verl：RL 数据流、训练后端、动态批次与权重同步指南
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
  path: pyproject.toml
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: 6bbf8903e5503acfce8a8e99f61f69cc989186a7d8f6e7fe93c1d7609b27f07f
- source: volcengine-verl
  path: setup.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: 1a2e47140d393cd11ac58cdd10cd164c854326297cce274e8b84439ba121ec4d
- source: volcengine-verl
  path: verl/workers/config/rollout.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: bbec6567b8c4b09952467e5138faf0c73a4be6ac0de12771253e28e5e21d63c3
- source: volcengine-verl
  path: verl/trainer/ppo/v1/trainer_base.py
  commit: f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c
  sha256: dd30c1228fac77e2adbf0866d1cdf6f484eac7b43106fb1d79591a17079a1139
- source: volcengine-verl
  path: README.md
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 9979fcb77c09dbeef48325ef3a0506fcbe88b709a0efdceb210e44571856b2ad
- source: volcengine-verl
  path: pyproject.toml
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 232cab4b8129a99253ea61b42f565ce19e7136df8dfe0d0b5db14639d767501b
- source: volcengine-verl
  path: setup.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: d9ac3d954517d6feaf050b931e76717953dac02e52f6bb00522efd9304d4ede5
- source: volcengine-verl
  path: verl/trainer/main_ppo.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 8f5166336c11fc84f0144d93cc9412d446854820c0b4135ab902be6173e40a08
- source: volcengine-verl
  path: verl/trainer/ppo/ray_trainer.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: eb41f99ccc66976eab14ebe35aa1aa5b7318e02469240ef1569ac4c884c94312
- source: volcengine-verl
  path: verl/trainer/ppo/core_algos.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 369b614f239f237a04a38a40b1877cd6fd14aa7bd5f9ff4fe4d7758b682a6948
- source: volcengine-verl
  path: verl/workers/engine_workers.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 23c8053c2b3c555de5b37fbe27b7be664cf5b884e6c64ea7be1cd85402b30dfe
- source: volcengine-verl
  path: verl/workers/config/actor.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: ce9e30df3dd6deb500bdc896b24038ee137ed0770ccce5a876cdcd1b575876c3
- source: volcengine-verl
  path: verl/workers/config/rollout.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 6364128a35597a6c84cb2f93bede7d84cb80ad123df5ccf96904fb7f2d111684
- source: volcengine-verl
  path: verl/workers/engine/base.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 58057882c03110cdcf846fd833085e01e3f517a17dd9400f3c0d0e4bdba6500a
- source: volcengine-verl
  path: verl/workers/engine/megatron/transformer_impl.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 405dcf1962348a774efa006a08fe13176199fd5fcae1cf4e98b3cfb507b62cff
- source: volcengine-verl
  path: verl/workers/engine/fsdp/transformer_impl.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 49bac0d824b5af3cd5f43e939a8f042eddeb002ed94cd721fd6f05c8e52c6bce
- source: volcengine-verl
  path: verl/utils/seqlen_balancing.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: f0536d757a8c8eb1a15d63e7174a8995ebbf180481845576f1817ee6020b4902
- source: volcengine-verl
  path: docs/start/install.rst
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 9a86c39520c84cff4fc46252bf4c65ef1bc323840a149268889cdc5c7c0774ea
- source: volcengine-verl
  path: docs/perf/best_practices.rst
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: ce40babc9a9c45b9a80926509ffacc0697b753aae393e4c8bd00aa5e3f781af3
- source: volcengine-verl
  path: docs/perf/perf_tuning.rst
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: eb81a625cc9c5481ca58a4d77d36e4fa5e29e48103d595e41ee22973a715f020
- source: volcengine-verl
  path: docs/perf/torch_profiling.md
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: c1925e1edfba630c25a048f219365d6aed183eab4eb9befc84baab86a857263f
- source: volcengine-verl
  path: tests/utils/test_seqlen_balancing.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: 658fb094f2edb2fe6914ded167e4b18aba3543d5b5410a93a2816622a7b9c48d
- source: volcengine-verl
  path: tests/trainer/ppo/test_rollout_corr_integration.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: a4b17336744e243baa5b8c9c9d5f0ea55dc4ef10240f44f6213a62eb3c097e5e
- source: volcengine-verl
  path: verl/models/mcore/util.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: e89b4dbb79122d851c46b07247a8c6ab24f2c346b5bc4be2e762112e488302f6
- source: volcengine-verl
  path: verl/utils/qat/compressed_tensors.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: a59fb2be3b8d6d96b9a573e17d073178a58ba67fd17b9587cbac04ec873edc30
- source: volcengine-verl
  path: verl/utils/real_nvfp4/megatron.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: d2c51b072bdfdbcdffa6c8cb77e57f97a4de5f7f867832764c6efc8d45825829
- source: volcengine-verl
  path: verl/utils/megatron/low_precision.py
  commit: 31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe
  sha256: e2dfe5523dd731f2baddc04d5a8bf60560592e41d977e24f51f33bbab361aa08
- source: volcengine-verl
  path: README.md
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: 11bb568ff2644ddb595580eb18d61df10ecb2d3f9b453ad396dcf59da108d7ab
- source: volcengine-verl
  path: pyproject.toml
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: b78d5f691367d158c2c0a3c55f6483979a2cb87b62832359b0d2e4e76f4ffb27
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
  path: verl/workers/engine/base.py
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: d2cc65110b8f380f51f2b90dbd6b36004ddbeb70e59ecde7587fcb9005715770
- source: volcengine-verl
  path: verl/workers/engine_workers.py
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: eb9d1e40aee0443f85f23b499ee9d34cff15cf39f2d28271b5948fd0952e6175
- source: volcengine-verl
  path: verl/workers/engine/fsdp/transformer_impl.py
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: ff7266496cede77ddce70668acdf4c28d6e499a46b996f51fab9e6454a232153
- source: volcengine-verl
  path: verl/workers/engine/megatron/transformer_impl.py
  commit: b0871fd89d19329d8c9ed58e5402b11dcf920b64
  sha256: f788e47138b7703c443a38ee935f77a4636a03ead24057f08b6d3fb19eacdfe5
- source: volcengine-verl
  path: verl/workers/engine/megatron/models/model_forward_fused.py
  commit: e691cce10c3b4869b8502dd304564e0154bb0d50
  sha256: 112ad477e8356ef340034b7011b599b05705a86fea099480e3d97b0c623e148f
- source: volcengine-verl
  path: verl/utils/tensor/seqlen_balancing.py
  commit: e691cce10c3b4869b8502dd304564e0154bb0d50
  sha256: 6f559894e49565c4efab8dc1dbb2ec3bb996bcbbafd7803546cd6156c807eba7
- source: volcengine-verl
  path: verl/workers/engine/megatron/utils/checkpoint_manager.py
  commit: e691cce10c3b4869b8502dd304564e0154bb0d50
  sha256: 21680e706a9fe4e50c5ff831b2998909254217f084ff3552b249fb15582a4ed1
- source: volcengine-verl
  path: verl/utils/tensor/seqlen_balancing.py
  commit: ac82ed0e8b7ec411e99510bea1c3d752ca50467f
  sha256: 439203bcd6793230d67179bffa0f57fdaa0f464cb74c6711d3441cc493beff80
- source: volcengine-verl
  path: verl/trainer/ppo/core_algos.py
  commit: ac82ed0e8b7ec411e99510bea1c3d752ca50467f
  sha256: 6152f0bbf5af8550930cc1944dff108f0f26272f2f16d1644bfefff7f9d69d2d
- source: volcengine-verl
  path: verl/workers/config/rollout.py
  commit: ac82ed0e8b7ec411e99510bea1c3d752ca50467f
  sha256: 2cef5604fdf76390ae6cde9abb86dc5c926f87fd931811f792af45d9dad43017
retrieved_on: '2026-11-18'
---

# verl：RL 数据流、训练后端、动态批次与权重同步指南

## ac82ed0e8b7e 的动态 token 预算与 rollout 数值条件

动态批处理增加样本长度和批次长度的 alignment，token 预算应留足批次取整空间。PPO 聚合在全 mask 时将有效 token 分母夹到至少 1，并集中解析 clip 下界、上界和 dual-clip 参数。SGLang 的 score-centering 增加采样和服务设置校验，按实际配置处理显式拒绝。

[verl/utils/tensor/seqlen_balancing.py](https://github.com/verl-project/verl/blob/ac82ed0e8b7ec411e99510bea1c3d752ca50467f/verl/utils/tensor/seqlen_balancing.py) · [verl/trainer/ppo/core_algos.py](https://github.com/verl-project/verl/blob/ac82ed0e8b7ec411e99510bea1c3d752ca50467f/verl/trainer/ppo/core_algos.py) · [verl/workers/config/rollout.py](https://github.com/verl-project/verl/blob/ac82ed0e8b7ec411e99510bea1c3d752ca50467f/verl/workers/config/rollout.py)

本节为固定源码审阅，未执行上游或 HCU 训练。既有章节继续按各自固定版本使用。

## 2026-11-27：依赖按 rollout ABI 分叉

当前 `f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c` 的 pyproject 把 native ABI 栈交给互斥 rollout extras：vLLM=0.34.0/Torch2.14.0/TorchVision0.29，SGLang=0.5.20/Torch2.13.0/TorchVision0.28；trainer-only 另有 native-cu130torch213。Transformers 的 pyproject 固定值为5.18.0，setup 允许<5.19并排除5.6.0，TransferQueue 下限升0.1.12。历史“所有 backend 同 Torch2.13”只适用于旧基点；不能跨两种 wheelhouse/torch世界混装，也不能将 CUDA extras 作为 HCU 安装配方。

V1 初始化保留 vllm_ipc checkpoint backend，其余仍规范为 naive；sampler poll_interval 必须有限且>0。权重同步、外部 KV 版本 salt、LoRA resync 与 trainer exporter 的新约束见[权重专题](../topics/weight-cache-and-checkpoint.md)，多查询 fused loss 与 score-centering 的静态 padding 见[loss 专题](../topics/dynamic-batch-and-loss.md)。源码入口/软件依赖推进不代表 HCU 对这些新 backend 已验。

固定证据：[pyproject.toml](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/pyproject.toml)、[setup.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/setup.py)、[verl/workers/config/rollout.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/verl/workers/config/rollout.py)、[verl/trainer/ppo/v1/trainer_base.py](https://github.com/verl-project/verl/blob/f4fb2b63fd00af9bf4c9f584c336436e3cdbc72c/verl/trainer/ppo/v1/trainer_base.py)。本节为源码/文档阅读，未执行上游训练、设备传输或故障注入；下文历史机制保留各自的固定版本。

## 1. 定位和版本边界

verl 将 rollout、reward、reference/value、advantage 与 actor 更新表达成分布式数据流，并接入 FSDP/FSDP2、Megatron 等训练和 vLLM/SGLang 等生成后端。优化对象是整个 RL 迭代的关键路径，训练 kernel 高效不代表生成、调度和权重发布同样高效。

2026-11-18 固定官方 `verl-project/verl` main `b0871fd89d19329d8c9ed58e5402b11dcf920b64`；`volcengine` 来源 ID 为兼容保留。旧 `31cfccb4` 的模型/量化/固定测试观察保留原适用范围，当前入口已全面转向 V1。HCU verl-das 的父 patch、third_party/verl gitlink 和注入路径独立核对，不能用本页 main 替换现场主体或套用顶层 pip 安装。本轮没有 HCU 训练、设备或恢复实测。

## 2. 工程地图

| 入口 | 职责、下一层 |
| --- | --- |
| [`verl/trainer/main_ppo.py`](https://github.com/verl-project/verl/blob/31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe/verl/trainer/main_ppo.py) | Hydra 配置、Ray driver、TaskRunner、资源/角色选择 |
| `trainer/ppo/v1/{trainer_base,trainer_sync,...}.py` | 当前 trainer registry、KVBatchMeta/TransferQueue、调度与 save/load；旧 ray_trainer.py 已移除 |
| `trainer/ppo/core_algos.py` | advantage/policy loss 注册、GRPO、聚合分母；从算法名继续到函数 |
| `trainer/config/`、`workers/config/` | YAML 组合与 dataclass 校验；实际解析值比脚本覆盖项更可靠 |
| `workers/engine_workers.py` | TrainingWorker、ActorRolloutRefWorker、训练/推理与权重更新的 RPC |
| `workers/engine/` | BaseEngine、FSDP/Megatron 等模型构建、训练、参数导出与 checkpoint |
| `workers/rollout/` | replica、SGLang/vLLM 生命周期、服务和缓存 |
| `utils/seqlen_balancing.py` | token 上限、工作量估算、微批重排与原位置恢复 |
| `utils/checkpoint/`、`checkpoint_engine/` | 持久化训练状态与分离式传权重；职责不同 |
| `examples/data_preprocess/`、`examples/*_trainer/` | 数据转换与 PPO/GRPO 等可运行 recipe |
| `recipe` 子模块、`verl/experimental/` | recipe 生态和实验功能；其版本/成熟度不等同主线 |
| `tests/trainer/ppo`、`tests/utils`、`tests/workers` | CPU 算法/配置测试与设备/分布式回归 |

## 3. 安装和依赖

[官方安装](https://github.com/verl-project/verl/blob/31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe/docs/start/install.rst)和当前 [`pyproject.toml`](https://github.com/verl-project/verl/blob/31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe/pyproject.toml)一起读。Python 范围为 `>=3.10,<3.13`，构建使用 setuptools；GPU 后端 extras 对 Torch、推理引擎、TE/Apex、FlashAttention 等有各自组合约束。当前 main 的统一依赖方案包含 CUDA 导向的软件包/轮子，不应直接安装来覆盖 HCU 镜像已有栈。

在官方匹配环境中可按所选 backend 安装源码及所需 extra；HCU 中先确认 HCU 仓是否完整 Python 包、是否通过子模块和 patch 注入、镜像里已有的包，以及实际 import 路径。记录 model checkpoint、tokenizer、Torch/DTK、Megatron/Bridge、rollout 引擎、通信库和 gitlink。`requirements` 中的浮动 Git main 仍需记录解析 SHA。

README 说明 `recipe` 已迁到独立 `verl-project/verl-recipe`，需要时 `git submodule update --init --recursive recipe`；不是自动把所有 recipe 安装到 Python 环境。TaskRunner 的 Ray runtime_env 与本地 shell 不必相同，核对 worker 内的最终变量、依赖路径和可见卡。

当前依赖层把 VeOmni 单独列为训练 backend，CI 的 veomni-sft 附加项不是完整的用户环境；Megatron/FSDP 等 Liger pin 也固定到0.8.4。这里是官方 CUDA/Torch 配对和安装元数据，不能自动装入活动 HCU 镜像。顶层脚本、模型 backend、extras 与实际 worker import 继续成组核对。

2026-11-18 固定 `b0871fd8` 的官方统一pin为 vLLM0.32.0、Transformers5.16.1、tokenizers0.23.2、TE2.20.2、ModelOpt0.47.0，Megatron extra新增native DeepEP1.2.1；安装教程要求单独提供NVSHMEM3.4.5及loader配置。wheelhouse仍面向cu130/Torch2.13/CPython3.12，不提供FlashComm import重定向或任意GB200跨节点资格。包存在、import成功和互联/dispatcher实际可用分别核对，不能据此升级HCU依赖。

## 4. 启动、配置和测试

官方从 `examples/ppo_trainer/`、`examples/grpo_trainer/` 的具体模型脚本进入 `python -m verl.trainer.main_ppo`；填齐数据/模型路径、trainer 节点/卡数和 actor/rollout backend。模型、算法、数据与角色并行度组成一套配方，不能从多个示例拼出一个未经验证的组合。

基础参数分别控制：`data.train_batch_size` 的 prompt 数，`rollout.n` 的每 prompt response 数，`actor.ppo_mini_batch_size` 的更新 mini batch，固定 micro batch 或动态 token budget，训练 TP/PP/CP/EP 和 rollout TP。并行组中的卡数不都算独立样本。

分层验证：配置 dataclass/算法测试 → 多 rank 单次 actor 前反向 → rollout/权重同步闭环 → 数步 loss/reward/KL 有限及保存恢复 → 稳态性能。CPU 测试可以确认 mask/分母/配置，不证明 HCU kernel、collective 或 Ray 设备分配通过。

## 5. 模型和训练数据契约

数据预处理生成的 prompt/message、data_source/reward 选择、tokenizer/chat template、长度截断和采样参数都影响 RL 目标。生成后保留 input/response、attention/response mask、reward、UID/group、behavior logprob 与训练重算 logprob。变长重排必须保留这些字段及回原顺序映射。

同一 prompt 的多个 response 用 group index/UID 关联。GRPO outcome advantage 的 group mean/std 与 `n=1` 的特殊路径不同。`loss_agg_mode` 的 token mean、sequence mean、token sum 是不同目标/尺度，不是可以无代价互换的性能参数。teacher/ref/critic 为可选角色，不能假设每个 GRPO 都有 critic。

## 6. 核心调用链

当前 `main_ppo` 无条件进入 `TaskRunnerV1`，由 `get_trainer_cls(config.trainer.v1.trainer_mode)` 选择已登记模式，强制 TransferQueue 并创建 AgentLoopManagerTQ 或显式自定义 manager。`trainer.use_v1=False` 不再恢复旧 `main_ppo_v0/RayPPOTrainer`，已删除的路径不能当下载失败或当前运行入口。V1 base 从 replay buffer 取 KVBatchMeta，沿 reward→balance→old/ref logp→value→advantage→critic/actor update 传递队列字段；sync 模式在加载 checkpoint 后和每步末发布权重，采样后 sleep replicas。其他模式有各自 hook，不套 sync 次序。

训练 driver 通过 `TrainingWorker.train_mini_batch/train_batch` 进入 BaseEngine 对应后端；Megatron 到 MCore forward/backward schedule，FSDP 到其 model/autograd。rollout 的概率是行为策略；重算的 old probability 是固定 proximal anchor；本次 optimizer 更新的当前概率又是另一份。`bypass_mode` 省重算但改变两策略/三策略与校正流程，需要数值验证。

README 将旧 fully-async/one-step-off trainer 的后续入口指向 verl-recipe（其说明固定 verl v0.9.1）；这不等于当前 V1 registry 中的 colocate_async/separate_async 类与旧路径是同一实现。复用旧脚本时先确认实际模式、配置和依赖锁，再决定迁移。TaskRunner 与 fit 的 finally 均关闭 dataloader，随后结束 tracking/TQ；这不是远端生成任务已停止的回执。

worker dispatch 新区分 `is_mp_src_rank()`（接收输入的 rank）与 `is_mp_src_rank_with_outputs()`（收集输出的 rank），默认可相同，backend 可以覆盖。PP、实际数据分发和结果归属分别核对，不能用某个输出 rank 的局部状态冒充全部输入已处理。

## 7. 性能、并行与内存专题

- [动态 micro batch、负载平衡与 loss 分母](../topics/dynamic-batch-and-loss.md)：硬 token budget、DP/VPP 调度、GRPO grouping、统计/梯度一致性。
- [训练到 rollout 的权重、缓存与恢复](../topics/weight-cache-and-checkpoint.md)：naive/分离 backend、LoRA、权重/KV 内存峰值和持久化 checkpoint。

先按[性能教程](https://github.com/verl-project/verl/blob/31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe/docs/perf/perf_tuning.rst)分开测 actor、old/ref logprob、critic、rollout prefill/decode、reward、权重传输和保存。动态批次/去 padding、并行重切、重算/offload、融合实现、推理缓存分别有约束；教程中的 NVIDIA 测量或建议不是 HCU 标称。

[`MegatronEngine`](https://github.com/verl-project/verl/blob/31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe/verl/workers/engine/megatron/transformer_impl.py)的 dynamic CP 目前要求 DP×CP 为至少2的偶数、remove-padding；不支持 pad_to_length、多模态/value model、VPP、FP8/蒸馏等所列组合。fused linear-CE 要 uniform finite temperature。不能为减少显存把这些支持门控跳过。当前 actor schema 也包含 TorchTitan/VeOmni 等后端，不表示本页已读完每个 backend。

本轮新增两项跨阶段契约：rollout 量化采用结构化配置，并把真实 weight/scale 导出统一移到 trainer 端；Megatron Liger output-head 则在最早 consumer 初始化前预留 actor/ref 共用容量，由 Liger 管 native runtime 和 dispatch。[传权专题](../topics/weight-cache-and-checkpoint.md)与[loss 专题](../topics/dynamic-batch-and-loss.md)分别说明精度、容量和资源所有权。它们不是 HCU 已支持的证明，也不允许绕过不兼容 backend 的明确拒绝。

量化路径现已重新划界：旧FSDP `QATConfig/apply_qat` 接入从actor schema、QAT公开导出和FSDP engine移除；Megatron保留ModelOpt QAT，并拒绝它与TE FP8训练同时开启。NVFP4 routed-expert训练则使用独立per-module recipe与runtime attestation，保留BF16参数给Adam/refit；rollout只允许vLLM的per-token NVFP4输入量化，并核对BF16层carve-out一致。原static input scale观察器叙述不再适用，见[权重专题](../topics/weight-cache-and-checkpoint.md)。

THD padding由真实低精度recipe给出 `quant_align_size`，input/labels与蒸馏teacher top-k使用同样CP布局和局部组；旧use_fp8_padding布尔不能表达NVFP4。官方另新增VeOmni同节点低精度reduce-scatter选项，默认关闭且只适用CUDA FSDP2/混精与固定VeOmni版本；临时buffer与小bucket代价要独立测量，不把文档入口当作HCU通信已支持。

本轮 fused head 新接 TileLang top-k 标签，蒸馏/score-centering 必须与 policy target 一起保持 THD/CP/Ulysses padding 和 target shift；普通 Triton/Liger 仍限每 token 一个 label。FSDP batch_invariant 明确拒绝 use_fused_kernels，不能因新 top-k 入口放开就组合所有数值模式。当前 VeOmni SFT extra 只增加 tilelang 安装项，不是 HCU 支持或更新活动环境的授权，详见[loss 专题](../topics/dynamic-batch-and-loss.md)。

## 8. 精度、排障与恢复

| 问题 | 先查证 |
| --- | --- |
| actor loss 在变长批次后改变 | response mask、UID、有效 token/sequence 分母和 DP 缩放；再查后端归约 |
| rollout/prox logprob 不一致 | 同一 tokenizer、temperature、采样/attention、参数版本、是否重算/校正 |
| 共卡同步 OOM | sleep level、SGLang/vLLM 差异、先weights后KV、各 rank offload/同步完成 |
| GPU 空闲但 RL 迭代慢 | Ray RPC、reward、生成长尾、old/ref前向、同步与I/O，按role展开trace |
| HCU patch 未生效 | 父仓/子提交、注入文件、目标对象 identity、worker真实导入模块 |
| 保存目录存在但恢复找不到 | async_save完成协议、latest tracker、actor/critic分片与data.pt |

[Torch profiling](https://github.com/verl-project/verl/blob/31cfccb4dbad8f1f4aa41a34eb589afbe283e8fe/docs/perf/torch_profiling.md)应记录 rank/role/step；当前 TrainingWorker 在 mini batch 内推进 profiler schedule，不能把调度单位无条件当成整个 RL outer iteration。各并行域选择代表 rank，联查真实后端代码和 TraceLens。

Megatron checkpoint加载现在会先把offload optimizer搬回设备，再让HybridDeviceOptimizer的load_state_dict按真实参数设备重建子optimizer，随后按配置卸载；只onload模型会误把master归为CPU参数。权重更新的RLInsight trace装饰只增加观测状态，不替代receiver确认。

## 9. 官方教程、PR 和维护范围

[官方文档](https://verl.readthedocs.io/en/latest/) · [模型/后端能力](https://verl.readthedocs.io/en/latest/models/supported.html) · [Releases](https://github.com/verl-project/verl/releases) · [PR](https://github.com/verl-project/verl/pulls) · [recipe](https://github.com/verl-project/verl-recipe)。README 的 News/Issue 链接提供特性入口，未查证一个固定统一 roadmap 时不虚构发布计划。

本地 [source map](../../upstream/source-map/volcengine-verl.md) 和[官方原文](../../upstream/docs/volcengine-verl)用于继续定位。问题无本地答案时 `wiki-search-pr "dynamic batch max token" --engine verl`，读取正文/review/diff 后查相同 commit 的训练调用者和测试；PR有用不代表已进入当前 HCU gitlink。

更新 main 或 HCU gitlink 后同时复核总览、专题、对应案例、配置 schema、backend 与 patch 签名。当前精读核心 PPO/GRPO、动态批次、Megatron 部分门控、weight sync/checkpoint；SFT/多模态/蒸馏与所有实验算法/推理 backend 尚未全量审阅，亦没有本轮 HCU实测。


## 2026-11-18 固定消费者

- [README.md](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/README.md)
- [pyproject.toml](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/pyproject.toml)
- [verl/trainer/main_ppo.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/trainer/main_ppo.py)
- [verl/trainer/ppo/v1/__init__.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/trainer/ppo/v1/__init__.py)
- [verl/trainer/ppo/v1/trainer_base.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/trainer/ppo/v1/trainer_base.py)
- [verl/trainer/ppo/v1/trainer_sync.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/trainer/ppo/v1/trainer_sync.py)
- [verl/workers/engine/base.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/workers/engine/base.py)
- [verl/workers/engine_workers.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/workers/engine_workers.py)
- [verl/workers/engine/fsdp/transformer_impl.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/workers/engine/fsdp/transformer_impl.py)
- [verl/workers/engine/megatron/transformer_impl.py](https://github.com/verl-project/verl/blob/b0871fd89d19329d8c9ed58e5402b11dcf920b64/verl/workers/engine/megatron/transformer_impl.py)

## 当前训练与状态代码路径

当前 Megatron 路径把融合 forward 与 checkpoint manager 放在各自 engine 子目录，sequence balancing 从 `verl/utils/tensor/` 进入。旧 `models/mcore` 和 `utils/checkpoint` 的固定引用仍用于解释历史配方。维护时按当前 actor、engine、rollout 的真实导入检查脚本及底层库，避免把重组前后的 config/patch 混用。

[model_forward_fused.py](https://github.com/verl-project/verl/blob/e691cce10c3b4869b8502dd304564e0154bb0d50/verl/workers/engine/megatron/models/model_forward_fused.py) · [seqlen_balancing.py](https://github.com/verl-project/verl/blob/e691cce10c3b4869b8502dd304564e0154bb0d50/verl/utils/tensor/seqlen_balancing.py) · [checkpoint_manager.py](https://github.com/verl-project/verl/blob/e691cce10c3b4869b8502dd304564e0154bb0d50/verl/workers/engine/megatron/utils/checkpoint_manager.py)
