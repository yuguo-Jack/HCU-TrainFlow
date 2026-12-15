# 训练通信：暴露时间、overlap 与通算融合

本指引属于现有 optimize 阶段，适用于训练引擎及 Torch DDP/FSDP。先保证通信正确性与环境带宽验收；按问题检索 HCU-Knowledge 的 RCCL、Galaxy、rocSHMEM、DeepEP、UCCL、UltraEP、MoonEP、MORI、Flux 和引擎案例，再看当前部署分支源码。名称相同不代表接口、异步语义或架构支持相同。

候选后端的作用、HCU 分支与可修改/重编的验证顺序见[工程联动](hcu-library-integration.md)。UCCL 的collective/P2P/EP、UltraEP的副本/梯度生命周期、MoonEP的节点内事务接口分别评估，不能当作同一层可互换的开关。

## 1. 建立边界和基线

先核对消费者锁定的通信依赖和实际 backend/topology。节点内 IPC、特殊互联、普通 RDMA 的能力标志和测试配方不可互换；不能仅凭 `internode` 字段判断物理节点范围，也不把某专项关闭网络的配方用于常规跨机。provider 的编译期 ABI、GPU/HCA 映射和注册内存所属 PD/QP 要与加载制品一致，环境变量不能修复 ABI 不匹配。更换 EP 后端另验同步/异步、Graph、多次并发调用及梯度归并；存在 dispatch/combine API 不等于这些能力均已实现。

按实际 process group 记录 rank→设备/节点/NIC、TP/PP/DP/CP/EP（含组合组）、消息字节、dtype、collective/P2P、调用序列、stream/event、producer→consumer 和 buffer 生命周期。每个非单例组至少两个代表 rank；定位最慢 rank、全组一致性或运行 TraceLens collective 报告时补全所需 ranks。校时后再比较跨 rank 先后。

UCCL `main@55594f24` 的[连接设备选择](http://42.228.13.241:10068/dcutoolkit/deeplearing/uccl/-/blob/55594f24a0d44cc3955f376119b32ad081d6276b/collective/rdma/nccl_plugin.cc)默认不采用 RCCL 指定端口，`UCCL_PEER_NIC=1` 只是请求启用选择检查。设备编号、RC 模式、NUMA/PCI 路径和内存访问能力不匹配时仍回到 preferred 设备。排障同时保存请求端口、最终端口、GPU/NIC 亲和性和传输模式，不能仅凭变量已设就判定绑卡生效；在相同拓扑比较正确性、连接稳定性及步时后决定是否保留。

对相同消息量、成员、dtype、拓扑分别测：纯通信、对应 GEMM/attention 等纯计算、当前训练并发窗口。记录启动/排队、真正传输、等待、整步尾部暴露时间及 overlap 时计算退化。RCCL kernel 持续时间可能含等待/协议轮询，不能全算成链路传输；时间线相交也不能证明通信被有效隐藏。

无依赖且资源独立的理想 overlap 窗口下界可参考 `max(Tcompute, Tcomm)`，真实数据依赖、启动和资源竞争会抬高下界。此式只用于边界清楚的窗口，不作为整个训练步的理论上限。报告整步时间/吞吐、暴露通信、纯计算与并发计算差异、显存峰值和尾延迟；不要把多个 stream 的时间求和当作端到端时间。

### 1.1 数值协议与后端策略必须一起核对

低精度载荷不能只按 dtype 名和通信字节验收。先确定数据含义、参与 rank 的 scale、求和顺序与最终舍入，再选 oracle 和回退；普通 CAR、通信量化 QR、EP dispatch/combine 分别保留契约。

| 接入点 | 需要查证和验证的差异 |
| --- | --- |
| AITER INT8/FP8 AG 与 RS | 当前 AG 保留原始位，RS 则进行数值 SUM：INT8 为 INT32 累加后保留低 8 位；E4M3FN/E5M2 为按源 rank 顺序 FP32 累加后一次非饱和 RNE 转回，不隐含外部 scale。FNUZ 与不满足 custom 准入的 FP8 RS 明确拒绝，原生 RCCL FP8 SUM 不能作为等价兜底。用匹配合同的独立 oracle 覆盖特殊值、溢出、dim、对齐、变化输入及真实 rank 组。 |
| 原地输出与回退 | 先看准入和真实输出所有权。当前 AITER 的低层 RS 成功写 out 仍返回 None，不支持时也可能返回 None；不能按返回值再调用一次 collective。框架封装返回新 tensor 与底层原地接口分别检查，失败须在修改数据前安全回退或明确报错。 |
| rocSHMEM 的 host collective 路由 | 按当前消费者固定版本检查策略。新 develop 分节点内/间和 collective 读取 `ROCSHMEM_RCCL_MIN_SIZE_INTRA` / `_INTER`，旧单一变量不再读取，等于阈值也可进入 RCCL；alltoallv 的 device counts 使 size 阈值不适用。team capability、symbol 和组内配置一致性仍有门禁；不要把一套默认阈值固化到所有拓扑或旧消费者。 |
| EP async、plan 与工作区视图 | MoonEP 历史 `1.0.1@af969425` 的同步 Buffer 仅支持 `zero_copy=True`，返回 `event=None`，其 copy/async 限制只解释该版本。当前候选的制品和异步检查见下文，核对实际 wheel 的返回对象、事件覆盖与存储寿命。UltraEP 专家副本梯度归并会消费并清零源缓冲，异常后直接重跑并非幂等；优化器前的 grad join、新权重消费前的 weight join 及迭代 flush 分别验收。 |
| UCCL EP low-latency dedup | 当前 dedup dispatch 与 combine 消费同一专用 handle，目的 rank 共享发送与专家映射、加权归并相互配套。普通 LL 的 handle/shape 不能直接传入 dedup combine；固定相同 top-k/路由，覆盖重复目的、无效专家及加权结果，确认调用者真实分派。 |
| rocSHMEM 注册内存与 on-stream collective | 新版 VMM 对称注册返回管理的 VA alias，RMA 目标与注销使用返回值；原地址、导出 handle 和 alias 的释放分别核对。不能继续用旧单 heap 偏移解释所有指针。执行依赖与存储寿命分别保证，注销前等待全部相关 stream/context；SDMA NBI 在发起操作的同 context `quiet`，不能以另一 context 的空状态证明完成。同 team 的跨 stream 排序仍要求各 PE 逻辑 collective 顺序一致；独立库的新接口不自动进入旧 DeepEP/UltraEP 父锁。 |

能力依据从大库 `aiter-int8-fp8-collective-contract`、`rocshmem-hcu-engineering`、`moonep-g1-contributor-capacity` 和 `ultraep-replica-gradient-lifecycle` 进入。以上说明对应版本的检查点，不能当成任意已安装库都支持的能力表。微基准含 copy-in、host 直接绑定或 Graph event 的口径须明确；某 dtype/拓扑的局部收益不推导成模型整步收益。

扩 EP 容量时另核对逻辑专家与物理副本的范围。UltraEP 内部 `develop@1400bdfb` 的[HIP quota solver](http://42.228.13.241:10068/dcutoolkit/deeplearing/ultraep/-/blob/1400bdfb6d56aaf0acbdcdaeea4b103472044bed/csrc/kernels/placement.cu)将单个 NVL 域的逻辑专家上限提高到 320，超过 128 时改从全局内存读取域负载以控制 LDS。320 不能解释为副本数或卡数，也不能套到未采用该实现的公开分支。改变专家数或布局后验配额守恒、索引、128/129/320 边界及越界拒绝，再比较路由、梯度与整步性能；已有副本梯度归并和 join/flush 契约继续检查。

状态读取优化也要保留失败协议。MoonEP 历史/内部试验中的 error-only、predicated segment、deferred retire 与 native chain 各有适用范围。部分 launch 已入队后失败时，先核销原操作及写入。历史独立 skip-readback 实验会生成 synthetic 成功状态，已有非零副本偏置的反例，该实验的开关与证据保持原版本限定。升级时按实际 wheel/ABI、全部 rank 的有效配置与故障传播检查状态折叠、跨 rank 退休及 zero-copy 寿命。历史依据见大库 `moonep-release-contract` 及[1.0.1 发行声明](http://42.228.13.241:10068/dcutoolkit/deeplearing/MoonEP/-/blob/af969425074c81a507c93ab750f665943ad28220/RELEASE_COMPATIBILITY.md)。

MoonEP `develop@4f441b06` 的[发行汇总器](http://42.228.13.241:10068/dcutoolkit/deeplearing/MoonEP/-/blob/4f441b067a5a3b797d623fc8a8022b468b8946bc/tests/release/aggregate_smoke.py)始终比较各 rank 的原生 `_C` 制品身份。`--expected-so-sha256` 可进一步绑定预期 SO，值应来自目标发布的原生动态库 SHA，不能填整个 wheel 的哈希。缺 rank、同名不同字节、与预期不符分别排查。只有跨 rank 一致仍不足以证明目标版本匹配，继续核对调用方 ABI、数值与故障传播。

MoonEP `develop@fd8ca4f0` 标注 1.0.4，W1 的 BF16/INT8/UINT8 权重与 G1 的 FP32 梯度分别检查。同一提交的 README 与 root async 测试包含 `async_finish=True` 和 dispatch 五元组，测试检查 route-weight clone、输出生产与 completion event 的先后及输入 `record_stream`。该提交的 RELEASE_COMPATIBILITY 同步章节仍写 async 不在发行范围。此处保留 1.0.4 的固定证据。选择异步候选时先核对实际 wheel 的 facade/返回值、event 所覆盖的全部输出、调用方等待和多次调用准入，再按目标设备验收；保留文档与发行声明的差异。来源见[README](http://42.228.13.241:10068/dcutoolkit/deeplearing/MoonEP/-/blob/fd8ca4f0bf45b057d9e6f11ecd41bc1bd003b99f/README.md)、[输出合同测试](http://42.228.13.241:10068/dcutoolkit/deeplearing/MoonEP/-/blob/fd8ca4f0bf45b057d9e6f11ecd41bc1bd003b99f/tests/internal/contracts/test_root_async_output_contract.py)和[发行声明](http://42.228.13.241:10068/dcutoolkit/deeplearing/MoonEP/-/blob/fd8ca4f0bf45b057d9e6f11ecd41bc1bd003b99f/RELEASE_COMPATIBILITY.md)。

MoonEP 当前 1.0.5 候选从大库 `moonep-release-contract` 核对制品、Python/Torch/HIP/编译器组合与 SHA-256。P3 direct combine 可使用会话持有的 FP32 工作区租约。验证同会话跨次复用、并发时的所有权和销毁边界，fallback 按实际分派检查。已有两 rank 独立测试可作为设计依据，训练往返、异常退出和整步收益由当前任务验收。

Primus Turbo 使用外部 DeepEP 时，图捕获要分别跟踪上游 native event、动态布局缓冲以及 dispatch/combine 的消费点。保留 event 和布局到对应 completion，分别验证正常回放、动态路由和异常释放。eager 的延迟完成与资源租约数据只用于其原测试条件。实现定位见大库 `primus-turbo`。

DeepEP `ci-release@70d2b230` 的低延迟接收回调改由登记的可调用 `_RecvHook` 暴露，替代每次返回 `std::function` 所产生的 pybind 包装。回调触发接收阶段，async 与 return-recv-hook 路线互斥。调用者要保留通信 stream、事件和 buffer 到真实消费完成，比较多步创建/释放时同时观察主机与设备内存。固定实现见[回调与低延迟分派](http://42.228.13.241:10068/dcutoolkit/deeplearing/DeepEP/-/blob/70d2b2301fe2832745870bfd180dc30112652bdf/csrc/deep_ep.cu)。UCCL 的成对 ABI 见[专用 dispatch/combine](http://42.228.13.241:10068/dcutoolkit/deeplearing/uccl/-/blob/81a1cbe227796eb93ec5be77091a7959c31f9eb6/ep/bench/buffer.py)。

新增融合接口优先核对消费者输出。DeepEP `main@1be01550add7583644e9e3150e25ba92ffddc06d` 的 [dispatch_scatter](http://42.228.13.241:10068/dcutoolkit/deeplearing/DeepEP/-/blob/1be01550add7583644e9e3150e25ba92ffddc06d/deep_ep/buffer.py) 已支持 cached 节点内重放：复用 forward 的 index/layout，不能再次传 `scatter_m_indices` 或 `scatter_topk_weights`；index 中的 −1 路由跳过，payload/FP8 scales 配套写入 expert-major 目标。不能由此推导相同融合接口已覆盖跨节点、低延迟或 MNVL。

forward 的 scatter 权重与 `combine_gather` 的 `topk_weights` 不是同一种数据：后者是展开载荷行的**权重梯度**，经 gather index 和贡献 rank 归约回原发送 token 顺序。调用者提供 `out/out_topk_weights` 时保留形状、dtype、device、连续性及共享存储生命周期；写出成功仍需正确完成语义。`drop_on_overflow` 默认关闭，显式开启后以调用者输出容量和 expert alignment 截断，丢弃路由 index=−1、weight=0，**不重新归一化剩余权重**，须按改变路由/数值语义的候选验收，不能静默当显存优化。容量 stats、有效 token、padding、空专家、FP8 scales 和变化输入一起测试后，再比较完整 MoE 时间。`set_num_sms` 的偶数检查与初始化跨 RDMA/LL 分支的三倍数检查分开，不能将旧测试说明当成 setter 的统一限制。

UltraEP 内部 HIP placement 的 final-plan 慢路径会退回当前 domain 的 master-only，早期 fast/precheck 成功仍可使用副本。这是保护性回退，不能继续假定副本负载均衡收益或将未再挂住写成根因已修复。记录实际 placement、fallback 频率、token/概率与 master quota 守恒及最慢 rank 时间；梯度消费/清零和 weight/grad join 继续按原合同验证。上述新增契约均为固定源码审阅，未新增多卡或训练实测。

后续 `develop@6919b0d3` 对 HIP placement 的逻辑 warp32 用 width=32 shuffle 隔开 wave64 两半，LDS 同步保留 wait 与编译器屏障。复核两半参与掩码、placement 与真实路由后，再解释副本负载和性能；这一修正本身不完成专家计算/梯度归并或其他专项 adaptive 路线的验收。固定入口见[子组操作](http://42.228.13.241:10068/dcutoolkit/deeplearing/ultraep/-/blob/6919b0d3cbef4f0aa8f4bd3fbca3a6c53f61cff9/csrc/kernels/subgroup.cuh)。

大专家空间另验计数边界。UltraEP `cea1f4b0808378c4ad1d80eec53c239c0416d6ab` 的 [dense load 计数](http://42.228.13.241:10068/dcutoolkit/deeplearing/ultraep/-/blob/cea1f4b0808378c4ad1d80eec53c239c0416d6ab/csrc/kernels/load_compute.cu) 对 L>1024 使用双维 stride/64 位行偏移，不能把旧线程布局导致的崩溃当固有专家容量上限；同时覆盖 L=0、T=0、各 rank 不同 token 数与精确计数守恒。其独立 load/placement 测试不证明专家计算、梯度归并、动态 placement 或 loss 已通过。UCCL 升级涉及 runtime top-k 或 per-expert batching 时，检查新的独立 grid-sync counter 与 workspace 容量；诊断 proxy gap 时结合 CQE、post、CPU 调度，不能仅凭长 poll 判网络慢。

## 2. 先调调度与粒度，再判断融合

| 层面 | 重点实验 | 约束 |
| --- | --- | --- |
| DP / DDP | 梯度 ready 顺序、bucket 大小/数量、归约触发、梯度累积与最终同步 | 小 bucket 启动多，大 bucket 易形成尾部；累积期间的 `no_sync` 范围和 loss/梯度归一按当前实现确认，最后一次必须正确同步 |
| FSDP / 状态分片 | 参数 all-gather、梯度 reduce-scatter、prefetch、reshard、重算配合 | 预取可缩等待但延长全参存活，提高显存峰值；所有 rank 参数版本与 optimizer state 一致 |
| TP / SP | AG→GEMM、GEMM→RS、反向对偶路径、现有 Flux/TE buffer 调度 | 先复用 HCU 已支持实现；切片依赖、layout、余数、对齐和反向语义共同验证 |
| PP / CP | microbatch 调度、P2P、序列切片交换、早发晚等、慢 stage | 保持模型/有效 batch/梯度累积语义；缓冲与调度改变要重新测空泡和峰值 |
| EP / MoE | dispatch→expert→combine，跨 microbatch overlap、负载与 token 分布 | 空 expert、极不均负载、变 token 数、恢复和 buffer 复用；降低字节量若涉及量化需另验数值 |
| Torch 编译边界 | 编译图与 bucket/prefetch 触发时机 | 图融合可能延后 collective；joint profile，不只看 kernel 数下降 |
| Runtime / 拓扑 | stream/event、队列映射、NIC 绑定和并发资源 | `GPU_MAX_HW_QUEUES` 核对 HCU runtime 实现后做单变量对照；不套 `CUDA_DEVICE_MAX_CONNECTIONS`，也不假定队列越多越好 |

每次分清无 overlap、启动太晚、过早 wait、粒度过粗、尾部不均，还是 SM/HBM/互联/队列竞争。先调整已有正确路径的调度和 chunk/bucket，再决定是否需新 kernel。记录 chunk 大小、启动数、buffer 峰值和最差 rank；只优化平均 rank 可能使训练更慢。

## 3. 通算融合与设备侧通信

只有证据表明计算与通信边界是主要可改善项时，再考虑分块 AG-GEMM、GEMM-RS、dispatch/compute/combine 等融合。先读当前 HCU Flux、MORI、rocSHMEM、TE 或引擎已有实现和测试；区别跨 kernel 的 overlap、批量 collective、真正的通算融合，不能用“合并 launch”代替正确的依赖协议。

设计中明确：生产者何时完成 chunk、谁发布信号、可见性/fence/等待范围、消费者何时读取、谁回收或重用 buffer、跨步/跨 rank sequence/epoch 如何区分、尾块如何处理。若采用设备侧通信，还须证明实际目标支持的 progress 机制与资源预留，避免所有计算资源占满而通信无法前进。精确协议依据库和硬件文档，不从 NV 或 AMD 的同名原语推导 HCU 等价。

按 fwd/bwd/dgrad/wgrad 区分路径，验证累加精度、归约顺序、缩放/量化、layout、alias、in-place、padding、空块及非整除 shape；异步 handle 返回不等于设备数据可用。梯度归约必须在 optimizer 使用前完成，参数同步必须在下一次消费前完成，checkpoint 不得保存仍在异步修改的状态。

先最小单元/多 rank 正确性，再并发压力、多步累积、不同消息/拓扑和保存恢复；超时与故障注入只在部署约定已授权的隔离测试中有界执行。慢 rank、少量 token、空 expert 等测试缺失不能宣称通用。阶段稳定后再验 loss，不能用局部误差容差替代长窗口训练验收。

## 4. 与 Agent 和训练闭环联动

通信分析和各计算算子的实现可并行，但共同 owner 管理相交的接口、buffer 生命周期和同步协议；改变协议前给消费者发消息，集成前核对版本。共享 GPU/网络的性能实验串行或确保真实隔离。融合后的 kernel 必须重新建计算/流量模型，并计入非通信热点覆盖，不能整个划到“通信”而跳过 ≥90% 集合的效率评估。

每个候选保存：旧/新依赖图、process groups、消息/shape、单测与整步对照、计算退化、额外显存、数值结果、支持范围、回退、目标源码提交。预期收益排序以可减少的关键路径为依据；若 overlap 图更满但整步更慢，回退或重调。引擎调度改动交引擎，库机制交其 HCU 主仓；底层实现沿用已有 HIP/Triton Skills，外部目标PR按其发布规范；本仓Wiki保留可复用站点配置、关键实测与证据，完整档案留workspace。
