# 全参数容量预估与多实例并行优化

先判断**完整模型能否在实际可用资源上训练**，再决定是否缩减。显存估算与短跑能容纳完整参数时，直接开展全参适配和优化；仅在资源不足时优先缩 layer，其他维度缩减仍遵循用户授权。这里的全参表示完整模型配置，不能把“所有代理参数都参与训练”称为原模型全参。

## 1. 容量预估进入适配起点

1. 固定官方模型配置、实际 HCU 执行分支、精度、优化器、序列长和数据/训练语义，核对层数、混合层型、专家总数、词表、视觉/MTP 等组成。MoE 容量按全部常驻专家参数计算，不能用每 token 激活参数数目替代。
2. 确认可使用的健康卡数、单卡显存、机内/机间拓扑及其他用户占用。集群总卡数不是当前可用卡数；所有模拟和后续测量注明这个时间点的资源条件。
3. 优先参考适用 HCU 配方和 HCU Train Simulator 的当前匹配分支，核对模型 adapter、估算公式、命令帮助和已校准 profile。工具不覆盖当前模型时，可以补显式参数/状态估算和短跑校准；**工具缺能力不等于硬件容量不足**。
4. 比较可实现的 TP/PP/CP/EP/ETP、状态分片、重算、微批/梯度累积；先看最吃紧 rank/stage 的峰值。计入参数、梯度、优化器/主权重、保留激活、临时/通信 buffer、allocator/图缓存、保存恢复峰值和必要余量。记录哪些部分尚未建模。
5. 输出候选布局及判断依据：模型结构覆盖、所需卡数、每 stage 估算和余量、实际可用卡数、推测瓶颈、短跑计划。模拟可行的完整配置先短跑校准；实测显存或实际分支不支持时修正布局/模型假设，然后才判断是否确需缩模。不为省事直接从缩层开始。
6. 留存全配置、模拟输入/输出与版本、采用/拒绝理由和短跑实测。看板 configuration 列出“全参 / 缩层 / 授权缩维”，区分 predicted 与 measured；中间输入、结果、误差和候选保存在任务档案；只有可跨项目复用的环境经验或最终模型优化总结按知识架构筛选入 Wiki。

不要求每个任务先运行一个完整网格搜索，也不把模拟器作为不可替代的硬依赖。已有同版本、同结构的可靠实测可复用，并复核本次差异。

优化器容量按实际参数组、精度和分片方式估算；矩阵算法可能需要完整矩阵聚合、正交化中间量和流水通信 buffer，不能套用另一优化器的每参数字节数或默认沿 DP 均分。先核对当前实现是否支持所选状态分片，再计入最重 rank 的峰值。算法/分组变化后的容量和短跑基线要求见[配方核对](../../skills/hcu-train-check-and-adapt/references/workflow.md#优化器和参数分组属于模型训练配方)。

卸载、分页、量化缓存或输出 buffer 复用要对照实际消费者与存储生命周期后再计收益：保留在页池的激活、恢复缓冲区、pinned host 页、量化布局副本及图捕获地址可能同时存活。确认是否共享存储、何时释放和机制间的互斥条件，不能把各自宣称的节省量直接相加；未覆盖这些路径的模拟结果需增加明确假设并用对应配置校准。历史 swap-attention 与当前 fine-grained offload/paged stash 不是可互换的开关，不以旧配方的显存数推定新路径容量。

## 2. HCU Train Simulator 的实际入口与限制

已核对公开仓 [HYGON-AI/hcu-train-simulator](https://github.com/HYGON-AI/hcu-train-simulator)，基础 CLI、并行与估算方法的固定基点为 `baa611c6cb555b07c8727efcc975f8b39b1fec41`，2026-11-18 又对照大库保留的 `fd2334cf8f37f207ad19ca1ee75b2be943d927b8` README、配置和 Profile 清单修订模型/读表范围。以下命令沿用原固定入口；实际执行仍依所选 checkout 的 `--help` 和源码核对，不保证未来命令不变，也不只凭包版本判断旧预测是否可复用。

```bash
# 在独立参考 checkout 安装，用任务自己的模拟目录保存输入/输出。
python -m pip install /path/to/hcu-train-simulator
hcu-train-sim --help
hcu-train-sim init
# 修改 config.yaml：完整 model_path、现场硬件和候选并行设置；
# 离线预估明确 profile_config.mode: theoretical，避免 auto 触发 GPU benchmark。
hcu-train-sim analyze memory config.yaml
hcu-train-sim search config.yaml
hcu-train-sim solve config.yaml --memory-margin-gib 5
hcu-train-sim run config.yaml --no-report
```

这些是按需选择的入口，不是每个模型必须全部执行的串行清单。`5 GiB` 是该版本 `solve` 的示例/默认余量，不是所有环境的安全线；`search` 读取自己的 `search.memory_margin_gib`，缺省为 0，不能把求解器默认值当作搜索已留余量。任务按未建模 buffer、动态 shape、恢复峰值和实测误差显式决定余量。

| 核对项 | 固定源码行为与工作流处理 |
| --- | --- |
| 模型覆盖 | `models/registry.py` 与具体 adapter、ModuleSpec 决定估算结构。新 V4/V4.1 嵌套配置已计入 CSA/HCA、共享 KV、mHC/Engram、视觉等部分，但不含独立 DSpark 训练，Muon/Sinkhorn 更新、Engram FP8 常驻与重叠预取等仍有未完整建模项。缺少专用 adapter 或输出降级 generic 时逐项核对，不能当完整结构已覆盖。 |
| 容量 | 原固定 `estimators/memory.py` 按 PP/VP stage、BF16 混合精度 Adam 与激活 2 字节假设估算；新模型与计算 dtype 路由须另查实际实现。`use_fp8_training` 不证明全部权重、优化器/辅助状态和瞬时 buffer 已按 FP8 建模；不能将新 Profile 的 FP8 GEMM 命中解释成容量也同步减少。总显存除参数数目不能代替峰值判断。 |
| 并行域 | dense 的 `DP=world/(TP×CP×PP)`，专家域的 `EDP=world/(EP×ETP×PP)` 独立构造；dense 分布式优化器按 DP×CP 分片，专家按 EDP 分片。核对实际引擎的组与整除条件，不能把 EP 再乘到 dense world 或共用一个 DP 分母。ETP 未指定时 MoE 默认取 TP；保存最终解析值。 |
| 拓扑配置 | 普通节点与超节点通过 `use_supernode` 选择，分别填写 `intra_node_*` 或 `scale_up_1_*`/`scale_up_2_*`；后者的卡数是各域总卡数。解析器拒绝混入非活动模式字段，共同的 Scale Out/P2P 参数及整除条件在表驱动模式也须合法。旧普通节点别名能读取，不代表旧配置无需复核。 |
| 自动求解 | `commands/solve.py` 的 GBS 输入是偏好下限，可能为气泡限制增大 GBS；不能直接把输出作为保留原训练语义的配方。重新核对样本/token、累积和学习率契约。 |
| 搜索 | `commands/search.py` 可能随 VP 开启 overlap；逐项展开实际输出配置，不能把多个变量变化归因于单一切分。该提交的搜索直接调用估算器，不经过 `run` 的全部 Profile 命中/测量流程；排名不能当作已应用现场校准。无结果先查非法候选/错误，不直接宣称全参不可能。 |
| Profile | 理论、读表缩放估计和当前训练实测分别标记。新 manifest 增加 SHB2000/SHB4000，只需硬件 selector；BW1000/BW1100 仍精确匹配硬件/Torch/DTK，不能跨设备或近似 shape 回退。attention 键的 `kv_seq` 与旧等长兼容条件仍须核对。`auto` 对缺失 shape 可能运行 GPU benchmark，仍需资源准入；仅离线分析明确用 theoretical 或匹配 builtin。 |
| 理论效率 | GEMM shape 与通信 flow 大小分层默认开启；理论通信按物理链路层级与单条 flow 大小计效率，表驱动有效带宽和已命中的实测耗时不重复乘这些系数。保存模板效率、两个分层开关和来源，旧/新预测差异可能来自公式修正，不能当硬件变化或实测收益。 |
| 精度与吞吐 | 预测不证明实际实现被调用、loss 等价、峰值安全或性能收益；最终依据目标镜像和源码短跑及正常阶段验证。 |

MoE 的每 token active parameters 是计算参与量，不能替代全部常驻专家参数。当前 ETP 成本修正同时调整 token 聚集、中间维切分与通信 payload；SP 关闭时也不再按 TP 分摊 sequence 所有的部分。比较预测时保留实际 ETP/SP、完整参数量、adapter/ModuleSpec 和输出明细；新增公式测试只证明模型断言，不证明相同拓扑在训练引擎可用或实机误差已校准。

新 SHB 读表的 standalone GEMM 前向与 DSA generation 被按 query 数、执行次数及模型反向/前向比例折算训练时间。DSA 数据覆盖含投影/indexer 的整个 attention 模块，已计入后相关子项标为 covered，不能再次相加；它也不替代 grouped GEMM 或独立 norm。报告即使显示 `builtin profile hit`，仍是声明范围内的缩放估计，不能记作训练前反向实测。V4 新算子的解析项和缺匹配后保留的理论项均需列出，并在实际引擎短跑中校准。依据见当前固定 [模型范围](https://github.com/HYGON-AI/hcu-train-simulator/blob/fd2334cf8f37f207ad19ca1ee75b2be943d927b8/README.md)与 [Profile 清单](https://github.com/HYGON-AI/hcu-train-simulator/blob/fd2334cf8f37f207ad19ca1ee75b2be943d927b8/src/hcu_train_simulator/profiles/builtin/manifest.yaml)；本轮未运行模拟器 auto、上游测试或 GPU。

固定证据：[CLI](https://github.com/HYGON-AI/hcu-train-simulator/blob/baa611c6cb555b07c8727efcc975f8b39b1fec41/src/hcu_train_simulator/cli.py)、[模型注册](https://github.com/HYGON-AI/hcu-train-simulator/blob/baa611c6cb555b07c8727efcc975f8b39b1fec41/src/hcu_train_simulator/models/registry.py)、[显存估算](https://github.com/HYGON-AI/hcu-train-simulator/blob/baa611c6cb555b07c8727efcc975f8b39b1fec41/src/hcu_train_simulator/estimators/memory.py)、[配置与默认值](https://github.com/HYGON-AI/hcu-train-simulator/blob/baa611c6cb555b07c8727efcc975f8b39b1fec41/src/hcu_train_simulator/config/models.py)、[校验](https://github.com/HYGON-AI/hcu-train-simulator/blob/baa611c6cb555b07c8727efcc975f8b39b1fec41/src/hcu_train_simulator/config/loader.py)、[搜索](https://github.com/HYGON-AI/hcu-train-simulator/blob/baa611c6cb555b07c8727efcc975f8b39b1fec41/src/hcu_train_simulator/commands/search.py)、[求解](https://github.com/HYGON-AI/hcu-train-simulator/blob/baa611c6cb555b07c8727efcc975f8b39b1fec41/src/hcu_train_simulator/commands/solve.py)、[Profile 清单](https://github.com/HYGON-AI/hcu-train-simulator/blob/baa611c6cb555b07c8727efcc975f8b39b1fec41/src/hcu_train_simulator/profiles/builtin/manifest.yaml)、[Profile 键](https://github.com/HYGON-AI/hcu-train-simulator/blob/baa611c6cb555b07c8727efcc975f8b39b1fec41/src/hcu_train_simulator/benchmarks/profile.py)、[理论分层与拓扑](https://github.com/HYGON-AI/hcu-train-simulator/blob/baa611c6cb555b07c8727efcc975f8b39b1fec41/docs/tiered_efficiency.md)。普通任务读取这些证据不触发 HCU-Knowledge 更新。本轮只读核对源码和保留证据，未运行模拟器、上游测试或 HCU 短跑；原 `b7d8e6f3` 预测与实测保留其原始条件。

估算记录分别列理论上限、按照实际设备时钟和带宽校准后的预期值、短跑实测。AMD Primus 的投影方法可用于选择补测项。跨到 HCU 后重新量目标卡、通信拓扑和实际数据分布，保留预计和实测的误差，避免把 AMD 配方的经验折减系数套进 HCU 容量或性能结论。[性能方法](performance-methods.md)

## 3. 完整模型的最小可行训练实例

“最小 DP 实例”在这里指**足以运行完整模型、满足引擎与并行约束的一套独立训练作业**，并非所有情况下强制 `DP=1`。MoE 的 EP、expert-DP、dense-DP，状态分片及 TP/ETP/CP/PP 的关系由所选引擎实现决定；不能机械把所有并行度相乘计算卡数。

先选可运行且有显存余量的布局，完成真实前后向/优化器和短跑校准，再优化这个实例。阶段稳定后逐级扩 DP 检查吞吐、通信、质量和容错。若本轮确需缩模，保留代理范围；资源增加后重新评估全参，不把旧的缩模决定永久沿用。

## 4. 资源富余时并行优化多个实例

有更多已准入资源且存在独立、有价值的优化方向时，主控可分配多个完整模型实例。它们是**彼此独立的候选实验**，不是一个训练作业新增的 DP rank；不能共享可写 checkpoint、rendezvous、运行目录或混合梯度。

- **分工前冻结公共基线。** 相同模型、数据/样本规则、初始 checkpoint/RNG、precision、优化器、有效 GBS/token 与质量契约；每个实例用真实独立 checkout、候选快照、节点/GPU 列表、端口、输出目录、监测身份与资源租约。改变布局时仍明确可比/不可比项目。
- **按假设拆分。** 例如两个互不耦合的系统/算子方向；先写每个 owner 的问题、改动范围、受影响机制、预算、期望证据与 peers。主控分析任务收益和资源成本，不按闲卡数量凑 Agent，不启动重复搜索。
- **共享进展与依赖。** 每个有效发现、失败边界、接口变化或新瓶颈，通过既有 `agent-send` 和宿主投递及时告知 peers/主控。成员在新实验和提交前读 inbox，保留引用的源/证据哈希；不等人的五分钟看板周期才交换信息。固定候选跑到一半不偷偷引入别人新代码，采用后生成新候选并明确差异回归。
- **隔离真实测量域。** 不同 GPU 仍可能争用 CPU、NIC、交换机链路、功率和共享 CFS。把共同资源登记为相同 resource；无法证明隔离时性能测量串行，源码分析和准备可以并行。记录并发负载；跨节点候选先各自测基线，不能把两台机器差异算作优化收益。
- **统一复验与集成。** 汇总兼容改动与冲突，主控在共同参考实例上配对复验后组合，核对真实性能、显存、dispatch 与局部正确性。稳定候选才做阶段 loss，不让每个 Agent 频繁长时验 loss。多项收益不能简单相加。
- **筛选最终总结。** 公共基线、实例/资源与变量、成对结果、失败条件、组合复验和阶段 loss 先记录在任务档案；当前优化阶段结束后，仅将最终总结与关键数据按知识架构筛选进入 `knowledge/experiments/`。中间候选与完整 trace 不进入共享 Wiki。

协议复用 [多 Agent 协同](../multi-agent.md)、[代理范围](../proxy-contract.md) 和 [优化 Skill](../../skills/hcu-train-analyze-and-optimize/SKILL.md)，不另建调度系统。

## 5. 持续维护

模型 adapter、显存公式、Profile 环境、求解器默认值、引擎并行约束或现场拓扑变化时，联动复核本页与 adapt/optimize/coordinator 的用法。自动更新知识不自动切换活动训练依赖。先核对实际源码和命令，再重新估算受影响布局并补短跑校准；旧预测和实测保留各自版本及误差，不能覆盖成“当前已验证”。
