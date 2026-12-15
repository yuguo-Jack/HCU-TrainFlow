# Torch 原生训练：分析与优化路线

适用于直接用 PyTorch 训练循环、DDP/FSDP 或轻量封装的模型，包括视频生成、VLA、世界模型；也可用于大型训练引擎中的局部模块。它是优化阶段的一条分析路线，不新增阶段或 Skill。模型参数少不代表激活小：长视频、高分辨率、多视角、长时间展开都可能先耗尽显存。

## 1. 入口与共同契约

沿用 adapt 的环境验收、HCU 配方、源码锁和初始数值基线；扩 DP、筛机、checkpoint 和故障接管仍交给 规模长稳 Skill。`analyze` 只分析，不启动编译或训练实验。大模型引擎路线和 Torch 路线可以同时存在，按实际调用边界选择，不按模型名字强制二选一。

记录真实入口：数据读取/解码/增强 → H2D → forward → loss → backward → 梯度累积/同步 → optimizer → EMA（如有）→ scheduler → 保存/评估。确定 train/eval、冻结模块、共享权重、AMP、loss scaler、随机源和自定义 autograd。视频/VLA/世界模型还要固定帧数、分辨率、视角、动作维度、时序展开、padding/mask 和采样分布；不得通过改变任务数据或损失定义制造加速。

先评估单卡/多卡、DDP/分片、微批/累积、重算和 offload 的显存预算。用最紧张 rank 的 allocated/reserved、激活、workspace、通信/graph buffer、optimizer/保存恢复峰值实测修正；不因模型较小而默认需要复杂 TP/PP。保持有效全局 batch、样本/有效 token 数及梯度归一语义可比。

## 2. 分离启动成本与稳态整步

- 单独记录导入、加载、首次编译/autotune、首次 graph capture 与重新编译。稳态窗口覆盖完整训练步及代表性 shape，不把首次慢步混入吞吐，也不把反复发生的编译排除成一次性成本。
- 端到端使用完整窗口墙钟与实际完成工作量，跨设备异步工作在窗口边界正确收敛；GPU event 只用于定义清楚的设备片段，不替代 CPU/数据/通信在内的整步时间。
- 给 step 延迟分布、有效 samples/tokens/frames 每秒、显存峰值及编译摊销成本。不同帧数/分辨率/样本组成不可直接比较。沿用 profiler-off 配对重复测量和波动说明。
- 先区分输入饥饿、host dispatch、隐式同步、编译/重编译、collective 等待、真正设备计算。不要一见 GPU 空泡就归因于 CPU 算力不足。

采集 GPU 活动前核对实际 Torch wheel、Kineto backend 与所加载采集库。内部 PyTorch `main@855c270f` 的 ROCm 后端要求版本至少 7.0 和 rocprofiler-sdk，legacy roctracer 回退已移除，普通活动输出 complete event，旧 `KINETO_USE_BE` 不再控制该写出路径。旧 2.13 配置按其固定构建使用。空 trace 或事件形式变化先检查采集链、活动类型及版本，再判断训练瓶颈。固定入口见[Kineto 配置](http://42.228.13.241:10068/dcutoolkit/deeplearing/pytorch/-/blob/855c270f9319c7477d4ff41bd388c595b2a54234/torch/csrc/profiler/kineto/libkineto/CMakeLists.txt)与[trace writer](http://42.228.13.241:10068/dcutoolkit/deeplearing/pytorch/-/blob/855c270f9319c7477d4ff41bd388c595b2a54234/torch/csrc/profiler/kineto/libkineto/src/output_json.cpp)。

## 3. 按证据选择专项

| 观察 | 源码与实验方向 | 必须验证 |
| --- | --- | --- |
| 数据等候、视频解码或大量小 H2D | DataLoader、采样/解码/增强、worker/线程与预取、pin memory/异步传输、存储带宽；先量各段等待 | 数据顺序/随机性、worker 内存、host 峰值；异步接口存在不代表已重叠 |
| CPU launch/同步密集 | 查 `.item()`、`.cpu()`、日志/指标/回调及每步 barrier；合并必要统计、延后安全的取值 | 日志与异常仍可观测，跨 rank collective 顺序一致，不能删除必要同步 |
| eager 碎算子、重复 block | 先对稳定热点模块试 `torch.compile`，比较 eager / compiled 的前向和反向图及真实 dispatch | 编译时间、fallback、实际 HCU backend，完整训练步收益 |
| graph break / guard / recompiles | 当前版本日志定位到源码；区分不支持操作、Python 副作用、数据依赖控制流、shape/stride/标量值变化 | 代表性动态输入都覆盖，不能只为单个样本消除 graph break |
| 动态时空尺寸导致频繁编译 | 评估动态 shape、有限 bucket、编译边界；保存 shape 分布和各变体成本 | padding/mask/样本权重等价，缓存与显存受控；不偷偷缩短视频或序列 |
| 小 kernel 很多但图较稳定 | 评估 graph capture/replay 或减少 host 调度 | 目标 HCU/PyTorch 支持、地址与生命周期、随机数、动态控制流、图池占用、反向和 optimizer；不盲开 NV 开关 |
| layout 转换/拷贝密集 | 查 permute/contiguous、视图、卷积/attention/GEMM 输入输出；按子图评估 layout | fwd/bwd、alias/in-place 契约与全链路转换成本；不全局强制 channels-last |
| MIOpen conv/其他库算子低效或 Find 反复耗时 | 按[数学库调优](math-library-tuning.md)提取真实 Driver 复现；优先比较适用的 NHWC，核对 Find 模式与缓存复用 | 冷启动与稳态分开，前反向、转换/显存和确定性不变；存在可靠差距再交数学库需求 |
| backward/optimizer/重算显著 | 查 saved tensors、checkpoint、RNG、副作用、融合/foreach optimizer 和 state/offload 路径 | 梯度、参数更新、optimizer state、EMA 和恢复一致性；重算并非无条件省内存且不损吞吐 |
| 编译后通信暴露变多 | 联合检查 DDP bucket/通信触发与编译图边界，FSDP gather/prefetch 的存活区间 | 按通信指引测整步；“更大完整图”不必然更快 |

### 编译问题的定位顺序

先从目标安装包/分支源码与 `--help` 确定接口，再读取匹配版本官方教程。可用当前版本支持的 `TORCH_LOGS` 类别收集 graph breaks/recompiles/guards；不能把某一 DTK/PyTorch 版本的私有开关固定为默认配置。若编译失败或结果不符，可在可复现脚本中逐层隔离 eager → Dynamo 捕获 → AOTAutograd 前后向 → Inductor/Triton，保留原输入、dtype、stride、随机种子和版本；这些诊断 backend 的可用名称由当前版本确认。

当前 HCU 2.13 的日志文件变量是 `TORCH_LOGS_OUT`，结构化 `TORCH_TRACE` 供 tlparse 使用；输出分 rank 放任务目录，先确认类别和实际非空产物。NaN 检查及中间值打印也按版本区分：已读 Python wrapper 的 `TORCHINDUCTOR_NAN_ASSERTS` 检查图输入/返回，并非每个 kernel 前后；AOTI 打印会影响生成代码且有过滤/多 kernel 限制。需要首差时沿 output_code 的签名、wrapper 实参和 buffer producer 补中间值证据，不能把“无检查报错”当全部中间值正确。诊断 backend 通过只缩小范围，图分割/decomposition 也可能同时改变，不能据一次消融认定唯一根因。

Inductor 调试原件的开关也要追消费者：已固定 HCU 2.13/2.16 `torch/_inductor/config.py::trace.enabled` 读取 `TORCH_COMPILE_DEBUG=1`。旧版 Hygon Triton Skill 的 `TORCHINDUCTOR_TRACE=1` 示例不能作为已开启这些原件的证明；按实际安装配置选择开关，确认本次生成的 FX/IR/output_code 目录和非空文件。autotune capture 补丁另依赖私有 CachingAutotuner 接口，导入前读已安装源码并把 cache/capture 放任务目录；不兼容时保留错误、改用最小 repro，关闭诊断开关后独立复测性能，不自动升级或修改共享 Skill/依赖。

`fullgraph` 可用于暴露断图，但不规定全训练循环必须单图；DDP 的通信时机可能依赖图边界。不要默认 suppress errors 后声称编译生效。手改生成缓存只适合定位，正式方案回到模型、图变换、编译器或稳定自定义算子入口，验证清空缓存后的重建。

训练 Graph 按完整优化器步及累积边界核对；一次 graph launch 可能只覆盖 fwd、bwd、重算或更新的一部分。capture 的源码映射与正式 replay 的时间分开，逐图保留准确 shape/stride/phase 特化和调用序列；不能用推理请求的 batch bucket 或相邻 launch 替代训练步语义。参数更新、共享 buffer 地址/存活期、grad 清零/累积、随机操作及动态 MoE 调度必须与原训练契约一致；编译图或 capture 成功后仍验证完整步数值、显存和 profiler-off 收益。

`torch.compile` 可用与 Graph replay 安全分别验收。当前 HCU Primus Turbo 在特定 DTK 的 attention backward 注册中保留编译，却显式标记 `cudagraph_unsafe`；不要为追求整图删除这类门禁。先检查实际 op 注册、fake/meta、mutation/alias、生成代码和 capture 限制，再决定切分边界与回退。自定义流水或 Cython launcher 升级后也要核对当前 device/stream 与参数绑定，不能用旧缓存或一次 eager 通过替代变化输入 replay。

支持范围按具体 op 而非整个库判断。LightOP 当前 [paged KV gather/dequant](https://github.com/HYGON-AI/lightop/blob/646c8808329ce423f9c4a21921a944e7c71d9b24/docs/migration/gather_and_maybe_dequant_cache.md) 仍为原地写 dst、返回 None 的 eager 路线，Dispatcher/FakeTensor 是占位；其他 op 可 compile 不证明它也能捕获。HCU Torch 2.13 新 masked FlashAttention 也需真实选中 flash、匹配 bool mask 形状/连续性、dtype/head_dim 和 Cutlass 接口；additive/broadcast mask 或只允许 flash 的失败不能静默改写为已命中。分别验前反向、变化 mask、dropout replay 和版本门禁，再复用编译结果。

HCU PyTorch 内部 `main@2abcdd28` 已移出内置 LightOp。检查旧配方时先核对当前树和依赖包，确认独立 LightOP 的导入、算子注册和实际 dispatcher；旧版内置入口的存在不能作为当前 Torch 包已包含它的依据。验证当前调用的前后向、精度、编译和回退后再复用。此变化与独立的 2.13 开发线分别核对，按大库 `pytorch` 与 `lightop` 的固定源码查证。

编译期常量和缓存的失效属于正确性检查。TE UB、后端、量化 recipe、布局或工具链变化后，核对当前版本如何 reset/recompile，验证冷/热缓存都命中正确实现。对会写 out、累加梯度或更新状态的编译/autotune 路线，先检查准备阶段是否真的执行 kernel；在独立输出上准备或按实现保证只更新一次，不能把第一次执行当纯编译而遗漏副作用。具体梯度与状态检查见[底层库接入](hcu-library-integration.md#融合梯度与低精度状态的接入检查)。

运行时版本变化后复核 Graph 的 RNG 保留、跨流依赖和释放协议。HCU 2.16 专项已有 capture 前预分配 RNG seed/offset、replay 流跟踪及释放前等待；这不取消 capture 原流到 replay 流的执行依赖，也不能倒推旧 2.13 已有同样实现。虚拟地址快照/IPC 导入与 Graph 原地址恢复分别核验；当前该原地址恢复在 `USE_ROCM` 被拒绝，不能从 CUDA 接口或测试推导 HCU 可用。

DDP 通信调优同时检查 lazy bucket storage、gradient-as-view、comm hook Future、实际 Work 和完成后释放；参数 ready 的局部顺序不能破坏跨 rank bucket 提交顺序。FSDP 的参数 gather/reshard/prefetch 另沿实际版本调用链审查，不能由 DDP 的 buffer 规则或旧 FSDP 教材直接推导。communicator split/finalize 升级后保留 fresh-init、group 提交、逐 comm 完成和错误传播的区别，不将 group end 作为已完成依据；NCCL 兼容版本注释仍须与实际 RCCL ABI 对照。

**AOTInductor/export 不作为默认训练加速方案。** 仅当项目确实使用导出路径，或冻结编码器/评估/rollout 等子模块有明确需求时评估；分别核查 autograd、参数更新与部署支持。AOTAutograd 的训练图处理不能和 AOTI 推理打包混为一谈。需要可训练自定义算子时补正确 backward，以及当前编译路径需要的注册/形状/别名描述，再交给已有 Hygon kernel Skill。

## 4. 收益排序与交付

候选表记录：源码位置、症状、关键路径证据、预计整步可省时间范围、置信度、编译/显存代价、数值风险、依赖、验证及回退。区间来自当前计时与可达参考；不能重复相加互相重叠的收益，不使用固定百分比强迫无限优化。沿用 TrainFlow 的任务拆分、迭代、独立复核、experience 和预算，不另建一套权威 ledger。

系统/编译问题与算子优化可按独立范围并行。累计 ≥90% 端到端热点集合中的非通信 op 仍须按真实 shape 建模；框架优化不能代替该评估。优先复用 HCU TE/Flash-Train 和当前库能力；需要实现再调用 HIP/Triton Skills。

每轮比较初始正确基线的输出、loss 分量、梯度和参数更新，覆盖多 shape/mask、train/eval、累积边界、随机操作和保存恢复。稳定候选再验阶段 loss；视频/动作等任务使用匹配目标的质量与验证集指标，不能只套语言模型 loss。保留最近已验收最佳候选，退化方案记录原因并回退；交付实际采用的代码/配置、编译策略、缓存重建、收益和限制。

PyTorch 版本、RCCL 兼容宏、DTK/HIP 和库版本分别记录。HCU 的 PyTorch 2.13 内网和公开构建需按真实源码/制品区分。分析 gfx946 的分块缩放 GEMM 时，从大库 `pytorch` 的 dispatch 专题核对 scale 布局、ATen 与 Inductor 选路、驱动支持和实际 kernel，复验前后向及回退。日志类别、allocator/snapshot 私有签名与 DDP bucket 生命周期沿当前源码核对；VMM 的虚拟地址预留与物理显存、Graph 池与普通缓存分别计量。异步 checkpoint 以实际 save future/结果确认写盘和错误，不能仅以 close 无异常或后台进程退出判定可恢复。

## 5. 版本查证入口

需要 PyTorch 原生训练的完整实现参考时，读取项目 Wiki 的 `knowledge/projects/torchtitan/knowledgebase/local/overview/overview.md`，通过 Wiki search 继续查配方、并行/重算、局部编译、MoE/低精度、梯度累积和 RL 权重同步案例。先看它的版本与支持限制，再追 PR 和固定源码；这些是机制参考，不自动成为 HCU 部署配方，也不要求当前任务使用 TorchTitan。

- [PyTorch compile 教程](https://docs.pytorch.org/tutorials/intermediate/torch_compile_tutorial)：eager 与编译调用路线。
- [编译问题定位源码文档](https://github.com/pytorch/pytorch/blob/main/docs/source/user_guide/torch_compiler/torch.compiler_troubleshooting.md)：断图、重编译、定位方法。
- [compile profiler 指南](https://docs.pytorch.org/docs/main/user_guide/torch_compiler/torch.compiler_profiling_torch_compile.html)：编译区域和 timeline 证据。
- [DDP 文档](https://docs.pytorch.org/docs/stable/generated/torch.nn.parallel.DistributedDataParallel.html)、[编译与分布式 FAQ](https://docs.pytorch.org/docs/stable/user_guide/torch_compiler/torch.compiler_faq.html)：bucket、累积和图边界。

这些是滚动官方入口，不是 HCU 支持承诺。当前任务将实际读取版本/提交写入私有经验；升级时与 HCU-Knowledge 中的 PyTorch、编译器、runtime、库和教程交叉核对。

2026-11-04 的大库选择将内部 `2.13.0-dev@e8aa84067ef78cfad25f72938084ceea94ecda29`、公开同代参考与内部 `main@c55e238d4b1c03e04d2b37c4642ed10d0117b929` 的 2.16 专项分开。具体从 `pytorch-compile-aoti-debug-contract`、`pytorch-ddp-collective-lifecycle`、`pytorch-memory-stream-graph-lifecycle` 进入；版本配套表、开发测试台账和发行 wheel 不是同一验收对象。上述日志与生命周期结论为固定资料/源码审阅，未新增编译、FSDP、多卡或训练实测。

## 分片布局变动后的回归

先确认参数和优化器的实际存储分片、激活保存或量化路径、裁剪归约组及 CP 权重分母。开启编译或切换低精度 backend 后分别复测前向、梯度、峰值和恢复首步。要求逐位一致时先核查模型和算子是否实现该路径。异步权重发布还需核对 snapshot、delta 基点、读完成和取消后的下一代状态。
