# HCU 算子、通信与底层依赖联动

遇到 HCU 模型适配、性能异常或故障问题，先通过 `$hcu-knowledge-search` 检索大知识库的工程报告、案例、现场资料，再读当前部署或候选分支的源码。不仅按库名搜，还要按实际 shape、错误、调用符号、gfx、DTK、并行域和机制拆问题；同一问题已取回的适用证据可复用，不需每条命令重复查询。普通任务不触发大知识库更新。

本表是候选实现与问题入口，不是所有任务必须安装、切换或全部测一遍的清单。训练、SFT、RL 与推理后端的 HCU 仓库入口见[引擎联动清单](../../../THIRD_PARTY_NOTICES.md#41-训练强化学习与推理引擎)；先追实际引擎/插件和依赖关系，再按下面的根因层定位实现。

## 1. 从瓶颈定位到对应工程

| 证据指向 | 优先联查与复用 | 集成时核对 |
| --- | --- | --- |
| 训练融合、attention/linear/低精度、权重与梯度生命周期 | HCU Transformer Engine、Flash-Train、Primus Turbo；原引擎已有实现 | 公共接口、fwd/bwd/dgrad/wgrad、cast/累加精度、实际 dispatcher、主梯度标记、saved tensors、graph/动态 shape |
| Primus/Primus-LM patch 使用的 GEMM/GroupedGEMM、MoE、融合后端 | **HCU Primus Turbo**；AMD Primus/Primus-LM 的调用与优化动机 | HCU 分支与对应 patch/子模块版本，CK/hipBLASLt/AICC/DTK依赖、gfx能力、低精度门禁、空专家/偏斜/容量、后端实际命中；AMD安装说明不直接等于HCU构建方法 |
| 通用集合通信及模型同步 | HCU RCCL及实际插件；需要时比较UCCL collective | process group、实际加载so/plugin、网络/RDMA/NUMA与CPU推进、消息量、异步完成、暴露等待；不能把UCCL整个仓当单一RCCL替换库 |
| 节点内 AR/AG/RS、低精度通信或融合接口 | HCU AITER 的普通 CAR、量化 QR 与对应消费者 | AG 位传输与 RS 数值规约分别核对，检查格式/scale、dim、准入、原地输出、Graph copy-in 和安全回退；见[通信专项](communication-optimization.md#11-数值协议与后端策略必须一起核对) |
| MoE dispatch/combine 或 EP 低效 | HCU DeepEP、UCCL EP、MoonEP；按实际能力选择 | 单机/跨机、吞吐/低延迟、sync/async、dtype、handle/plan、token排列、padding/drop与路由权重、前后向、重算、多microbatch、buffer生命周期 |
| 专家负载偏斜、复制与权重/梯度流转 | HCU UltraEP 与引擎专家计算/dispatcher；联查实际rocSHMEM provider | 副本placement/reroute、权重版本、梯度归并与更新归属、异步顺序、拓扑域和额外显存；不能把它当简单dispatch替换后就认为训练语义正确 |
| 设备侧通信、通算融合与推进瓶颈 | HCU rocSHMEM、MORI、Flux及上述库现有路径 | provider/SHCA、symmetric heap、fence/可见性、progress、资源预留与消费者；遵守[通信专项](communication-optimization.md) |
| GEMM或编译/runtime本身成为限制 | HCU rocBLAS/hipBLASLt、CK、AICC/DCC、Galaxy及真实依赖 | 当前分支、编译/链接参数、ABI、实际加载路径、architecture和数值；按证据选择调参、调优请求或局部修复 |
| 量化/grouped GEMM、MoE 本地路由或已有融合可复用 | HCU DeepGEMM、LightOP、AITER 及其实际消费者 | 公开/内部/专项线、真实导出和分派、权重 pack/scale、有效行与容量、返回值和完成信号；本地路由不等于跨卡通信，forward-only 不等于训练反向 |
| 卷积或其他 MIOpen 算子性能异常 | HCU MIOpen 与实际框架调用者 | 先核对 NHWC/NCHW、Find/缓存、workspace 和前反向，按[数学库调优](math-library-tuning.md)提取原生 Driver 复现；有性能差距交用户协调数学库 |

先选择与热点直接相关的一两条候选路径，说明收益假设与排除理由。可以复用实现，也可以移植局部机制；不为“联动”重装全栈。不把某后端 `import` 成功、接口同名、README 上的速度或某个 gfx code object 存在视作目标训练通过。

融合候选还需区分 forward-only 与完整反向、逻辑 shape 与量化/预排布后的物理 shape、写入范围与调用方初始化责任。用非零/非有限哨兵检查未写区域和尾部，核对概率/中间张量的舍入点；不能仅凭 dtype 相同宣称数值等价。新例程或源码中的理论优化不等于生产 dispatcher 已采用，测试默认关闭参考校验或 CI allow-failure 也不构成正确性通过。

编译器升级时核对实际 intrinsic 累加精度、低精度 packing/scale ABI 和最终代码的等待/同步。源码 load 数量可能因向量化而不同于机器事务数；`vmcnt` 非零不能单独证明有效重叠，目标资源上限也不等于实际 VGPR 用量或 occupancy。按当前 HCU 知识和 kernel Skill 继续查 IR/ISA/性能计数器，不复制另一 gfx 的指令门禁或把 no-NaN 假设当通用加速开关。

Triton/TileLang 的前端选项、流水 pass 和后端工具链须作为同一组合核对。BufferLds copy 转换、数据发布和槽位复用可能由不同 pass 负责；不能从某个转换 pass 没有 wait 推断同步缺失，也不能手工重复插入全量等待。当前 HCU Triton `f8cbbee1849806f96337e85685e1ba031b63f096` 的 [pipeline](https://github.com/HYGON-AI/triton-das/blob/f8cbbee1849806f96337e85685e1ba031b63f096/third_party/hcu/backend/compiler.py) 在转换后无条件同步 buffer-LDS copies，再按需做 block-pingpong 调度；旧的具体 pass 顺序不能套用。LLVM pin、Clang 版本与显式寄存器请求也属于缓存身份，区域/launch 请求冲突须解决，不能让自动估算掩盖。TileLang 的 pipeline 注册、布局/scale 同步与 Cython launch ABI 变化后，重新核对实际调用的 pipeline、生成代码和 stream/参数绑定；ordinary LDS 的 `ds_read_vector` 与 MLS 格式不同，Alt2 的 dtype、warp 分解和消费者映射须配套，不能作为通用转置开关。同名 kernel 或 Python 包版本不足以复用旧缓存。DCC 的 memory scope 使用当前头文件宏，不能把旧枚举数值固化到新版本；AICC、DCC 与其实际选择的 LLVM/GCVM 后端分别记录。

同一 grouped GEMM 名称也可能对应不兼容的物理协议。DeepGEMM 的内部通用、公开通用及 MegaMoE 专项分别查证；pair32、W6、N32、pack5 和各自 scale 不能互换，升级后从保留的原权重重新准备。签名中的 config/overlap/signal 可能未被传到底层，也可能在新版才开始生效；核对 native 调用、输出有效前缀、返回 tensor 或完成阈值，再接消费者。LightOP 公开版的分类 API、资源装包和根 `csrc` 与内部旧树不同，不能沿旧 `op_core_miopen` 规则定位当前公开包。开放 PR 继续作为候选，源码/制品/设备验收分别记录。

**新增实现的归属：** 当前 HCU 各库均无适用实现的通用训练 HIP 算子，默认放 HCU Flash-Train；增强 TE 既有算子、接口或优化器实现则交 HCU TE，Primus Turbo 自有模块交其 HCU 仓。引擎保留调用接入、配置和集成测试，不复制通用 kernel。先在独立开发树完成验证，整合/PR 沿用任务的完整工作流交付顺序，不中途切换执行基线。

## 2. HCU 分支与能力边界的检索入口

来源基点以 TrainFlow 清单锁定的 HCU-Knowledge 为准。用 `$hcu-knowledge-search` 查工程报告、主/补充仓及其固定修订，再核对实际制品与调用方依赖。DTK 同名仓先查大库的 `dtk-source-map`，按维护仓理解实现，按父发包锁或实际构建复现。两端源码实质同步时可使用公开仓。DTK 和 DAS 的权限分别检查。下表提供选线起点，实际可用性由目标环境确认。

| HCU 工程 / 源码入口 | 已登记分支与修改归属 |
| --- | --- |
| [RCCL](http://42.228.13.241:20080/dcutoolkit/deeplearing/rccl) | `develop` 为集成线；collective 调度、拓扑、transport、设备侧通信归此仓。directRS/XDP/p2p 专项须单独确认是否合入 |
| [rccl-test](http://42.228.13.241:20080/dcutoolkit/driverruntime/rccl-test) | `dtk-26.04.2` 测试集成线；负责复现与计时/正确性测试，不是通信算法库。AMD RCCL 仅作上游参考 |
| [Transformer Engine 内部](http://42.228.13.241:10068/dcutoolkit/deeplearing/TransformerEngine) / [HCU 2.19](https://github.com/HYGON-AI/TransformerEngine-das/tree/10eab2bd4065bb0b87af83de8d85c171d48c8a57) | 内部 `release_v2.16`、`main` 与独立 `release_v2.19` 分别核对。2.19 的固定 README 要求 DTK≥26.10、PyTorch≥2.11；按实际架构、HIP/GEMM 构建选项及制品验证模块与接口 |
| [Flash-Train](https://github.com/HYGON-AI/flash-train) | `develop` 综合入口；优先复用训练融合算子，没有适用实现的通用 HIP 算子默认交这里 |
| [AITER](http://42.228.13.241:10068/dcutoolkit/deeplearing/aiter) | 内部 `main` 为当前 HCU 综合入口；通信、量化与融合分别核对 Python/native、组状态和消费者，不用 AMD 同名接口替代 |
| [Primus Turbo](http://42.228.13.241:10068/dcutoolkit/deeplearing/Primus-Turbo) | 通用 HCU 开发跟踪已移至 `develop`，原 `wyf-main` 的固定结论按历史版本使用；`perf/hygon-megamoe-asm-final` 是专项。自有算子/backend 归这里，并核对 Primus patch、CK/hipBLASLt/AICC 依赖 |
| [rocSHMEM](https://github.com/HYGON-AI/rocSHMEM-das) | `develop`；设备侧单边通信、heap、provider/SHCA 与内存可见性。消费者实际 gitlink 优先于该分支 HEAD |
| [DeepEP](http://42.228.13.241:10068/dcutoolkit/deeplearing/DeepEP) | 本轮大库登记 `ci-release@70d2b230`；历史 `main@1be01550` 的 cached scatter 与实际部署版本分别核对。[公开仓](https://github.com/HYGON-AI/DeepEP-das)及旧专项各自保留用途。新接收回调与事件、stream/buffer 生命周期见[通信契约](communication-optimization.md#11-数值协议与后端策略必须一起核对) |
| [UCCL](http://42.228.13.241:10068/dcutoolkit/deeplearing/uccl) | `main`；分别确认 `collective/`、`p2p/`、`ep/`。不能把整个仓当单一 RCCL 替换库 |
| [UltraEP 内部](http://42.228.13.241:10068/dcutoolkit/deeplearing/ultraep) / [公开](https://github.com/HYGON-AI/UltraEP-das) | 当前内部 `develop` 有公开 `main` 未含的 HIP placement 保护、MLX5 构建及父锁变化；按实际功能选择，不能继续视作只有许可/CI差异 |
| [MoonEP](http://42.228.13.241:10068/dcutoolkit/deeplearing/MoonEP) | `develop`，`master` 仅历史初始化；按实际版本检查 dispatch/combine、G1、同步和单/多节点支持 |
| [MORI](http://42.228.13.241:10068/dcutoolkit/deeplearing/mori) | `dcu-mori-ep-internodev1ll`；MORI EP、MORI-SHMEM 和独立 morishmem 源不能互相代替 |
| [rocBLAS](http://42.228.13.241:20080/dcutoolkit/mathlibs/rocblas) / [hipBLASLt](http://42.228.13.241:20080/dcutoolkit/mathlibs/hipblaslt) | 前者 `dtk-26.10.1`，后者 `chitu-develop-bw-nmz` 与对应发版线；先分析真实 bench 命令和 tune 需求，再决定算法/dispatch 修复 |
| [MIOpen](http://42.228.13.241:20080/dcutoolkit/deeplearing/miopen) | `develop` 是维护入口，实际加载版本决定算法覆盖；直调卷积与 hipDNN provider 路径分别查。[数学库指南](math-library-tuning.md)保留 Find、缓存及 workspace 验证办法 |
| [DeepGEMM 内部](http://42.228.13.241:10068/dcutoolkit/deeplearing/deepgemm) / [公开](https://github.com/HYGON-AI/deepgemm-das) | 内部 `develop` 当前实质领先；公开 `develop` 与 yuguo-Jack `supernode` 专项独立，不按相同包名混用布局、完成信号或测试证据 |
| [LightOP](https://github.com/HYGON-AI/lightop) | 公开 `master` 为主入口，内部 `lightop-dev` 另有维护范围；按分类 API、实际扩展与运行资源核对，旧目录和公开 open PR 不作为当前安装合同 |
| [DCC](http://42.228.13.241:20080/dcutoolkit/driverruntime/llvm-project) / [AICC](http://42.228.13.241:10068/dcutoolkit/deeplearing/aicc/llvm-project) | DCC `develop-6.0.0` 是 DTK HIP 编译器体系；AICC `dtk-llvm-6.3.3` / `dtk-llvm-7.2.1` 是独立 AI 编译器，不因同名 llvm-project 混用 |
| [Galaxy](http://42.228.13.241:20080/dcutoolkit/driverruntime/galaxy) | `develop-merge-rock714` 为已选集成线；runtime、stream/event、调度/内存问题先做最小复现，再查对应运行版本 |

CK、Flux、PyTorch/Inductor 等未在表中逐一列出的真实依赖也可按根因修改：从大知识库的对应项目取仓库身份，再沿引擎 build/lock/gitlink 和已加载制品确定目标，不能凭包名拼仓库 URL。权限不足保留缺口，不拿 NVIDIA/AMD 同名源码当作 HCU 实现。

包名迁移须沿实际导入与扩展一起核对。HCU Flux 的 `develop-dtk@6b9dcac6` 使用 `byte_flux`，旧 `import flux` 不能直接沿用。先检查所选版本的安装声明、调用方导入和已加载扩展，再验证目标 collective、数值与模型步时；导入成功只证明包可读。固定入口见 [setup.py](http://42.228.13.241:10068/dcutoolkit/deeplearing/flux/-/blob/6b9dcac61b625bb084ab297a0596f9d94c629b32/setup.py)。

分别记录父仓 gitlink、构建脚本显式 checkout、最终加载的依赖制品；三者可能不同。当前 DeepEP 构建脚本会选择特定 rocSHMEM 子提交与 SHCA/provider，独立 rocSHMEM develop 的新策略不自动进入该消费者。AITER 锁定的 CK/MoE 也不能由独立子仓 HEAD 替换；新增 selector、模板参数或量化布局要追到父仓实际采用的版本。显式环境开关仍需检查实际读取与分派，保留兼容名字但已 ignored 的变量不能证明命中，master 关闭也可能改选另一 provider。

历史固定比较中，DeepEP `a755fa7e14631af7e8a6a0d6ead217101d3bfdda` 的 `build.sh` 显式选择 rocSHMEM `b71ac40294bb10c5ffb11b94bed7d7d20529ab02`；UltraEP 内部 `a2a835e4e91653d245f36281e4ffcc120ffdff75` 的父锁为 `f56dda42070f42e9958334bb98b8217e7e09d070`，公开旧父锁不同。这些 pin 仅解释对应旧版本，当前父锁须从所选提交重新读取。多 provider 合包仍须在初始化后确认实际选择及 RDMA atomic 能力；切 provider 的构建 ABI、扩展和运行时配置成套更换，不能只改环境变量。上述是来源与消费者的固定证据，不是当前训练环境已升级的记录。

统一知识入口为 HCU-Knowledge `knowledge/projects/<project>/knowledgebase/local/overview/engineering-guide.md`；搜索结果提供固定源码、PR/MR 与原件。这里仅登记引用与归属，内部实现仍在其受控来源，不复制到公开 Wiki。库调用、架构/ABI、provider、精度与完成语义必须与本次任务相符。

### 融合梯度与低精度状态的接入检查

接入 Primus Turbo 等自定义 autograd 时，追到原 Parameter 的属性、每次 backward 的写入和 DDP hook。MegaMoE 专项固定 `06354e0a5aedeac45c5d67fe9ab84cc86cb4ab25` 的 FP32 路径既可产生独立 dW 后加到 `main_grad`，也可由已准入 native 路径直接写当前 sink；`_finish_wgrad` 核对同一存储后跳过第二次 add，再设置 `grad_added_to_main_grad` 并返回匹配 dummy。`main_grad` 须与权重同 shape/同设备、FP32 且不需梯度；直写另需 contiguous、policy 对齐和形状资格，不满足时保留独立 dW 路径。该标志不能被解释成整次迭代只累加一次。覆盖非零初始梯度、多 microbatch、重复 backward、iteration reset 和 zero-out，证明每次 backward 恰好累计一次；hook、optimizer 和 checkpoint 消费前仍须确认写入完成。不能把某个模型/profile 的资格推广到其他路径。编译或 autotune 可能实际执行带副作用的 kernel，冷/热缓存都要验证，避免首轮额外更新。

prepared Graph 还须按目标库的公开 workspace 协议准备和释放；普通 eager 中的 host 容量计划不会因存在 Graph API 就消失。上述 MegaMoE 专项的受限 prepared 路径要求相同 rank 配置、稳定地址和 source owner，raw whole-step replay 不会重新执行 host DDP hook，须用对应 replay 入口恢复标记。保留源、重入、partial/backward-only capture、main_grad sink 与独立 wgrad stream 分别验收，关闭前确认所有消费者结束。CK 直接实例的完整 CU 要求与通信预留 CU 不能未经核验叠加；不满足时回到已支持 provider。

自适应执行路线还须核对切换边界。Primus Turbo 历史开发线 `wyf-main@32da8f10` 在各 rank 同步模式决定，仍存活的 saved forward 会阻止模式切换；权重快照和 workload key 也参与选择。保留相同模型、路由及权重代次，先确认决策日志和真实 backend，再验梯度、显存和整步收益。固定入口见[自适应控制实现](http://42.228.13.241:10068/dcutoolkit/deeplearing/Primus-Turbo/-/blob/32da8f10566d9307acb25b57ea08b6f62b8bbeaf/primus_turbo/pytorch/hygon/megamoe_adaptive.py)。

通用开发线 `develop@c152ff2d` 的原生 hipBLASLt grouped GEMM 在设备上生成 UserArguments。验收时显式选择 HIPBLASLT，确认 Hygon 原生分支，记录参数区与算法 workspace、当前设备/stream 和缓存计划。分别覆盖 FP16/BF16 前后向、变长 K 的权重梯度、变化路由和预热后的 Graph replay；关闭 autotune 的固定后端测试与真实引擎分派分开核对。不满足当前版本条件时回到已验收的后端。检查点见[原生实现](http://42.228.13.241:10068/dcutoolkit/deeplearing/Primus-Turbo/-/blob/c152ff2d94af6dbbe92f9e6033c5ca4223594729/csrc/kernels/grouped_gemm/hipblaslt_grouped_gemm.cu)与[测试设计](http://42.228.13.241:10068/dcutoolkit/deeplearing/Primus-Turbo/-/blob/c152ff2d94af6dbbe92f9e6033c5ca4223594729/tests/hygon/hipblaslt/test_grouped_gemm.py)。这些源码检查不能作为目标设备已通过的结果。

eager 延迟 source read 与 prepared Graph 分开检查。Primus Turbo `d661bb371b86253d98ed9e1d4bd3613f8c4b9272` 的 [SourceReadFence](http://42.228.13.241:10068/dcutoolkit/deeplearing/Primus-Turbo/-/blob/d661bb371b86253d98ed9e1d4bd3613f8c4b9272/primus_turbo/pytorch/hygon/megamoe_read_fence.py) 只服务 execution profile 准入的 eager Deferred 路线；capture/Graph 仍用 Inline。native enqueue 后立即 commit ticket，保留 IPC 原分配、Tensor 与 planner 状态，直到真正复用 source/state 时在当前 stream join completion；显式回收或切换 owner/模式前先 drain。Python 返回、Tensor 仍在或 allocator 的 stream 跟踪都不能单独证明 raw IPC 可释放。准备失败时尚可走未省略 tail 的原路线；已发起 side barrier 后失败含糊时 poison 并保留 lease，不能补第二个 barrier 或重跑写入。native 错误只有 CPU `unwind_status==1` 证明安全 tail 已建立，取消路径仍须同步 origin stream 后才释放 ticket，并清零已消费信号；无证明则保留资源、停止该 workspace 复用并交诊断。队列上限与最旧项等待也计入稳态成本。上述是固定源码及测试设计审阅，未在此执行上游或设备验收。

TE 的开发 main 与 HCU release 分开查证。按实际 recipe 保留持久 scale/amax 历史，stateless recipe 的空 extra state 与 DelayedScaling 恢复不是同一协议；旧 checkpoint 默认被拒绝时核对格式与来源，不能用丢弃历史或全局启用 unsafe pickle 兼容开关消除报错。Userbuffers、预分配 out/dgrad_out、权重量化缓存重建后，检查 alias、地址寿命和编译常量失效；当前 main 的 `destroy_ub()` 会重置编译缓存，旧编译图不应被当作新 UB 配置的验证。

## 3. 必要时修改和重编底层库

1. **确定根因层。** 用 profile、最小重现和当前调用链区分引擎调度、接口适配、库实现、编译、runtime或环境。保留原装库对照；收益不清晰时先量化，不直接改多层。
2. **独立工作树与锁定依赖。** 从选定 HCU 活跃分支建立本地开发 checkout，保留用户patch；不能修改知识库源码缓存。记录原基点、子模块/gitlink、DTK/Torch/Python/编译器、构建选项及目标gfx。依赖补丁和引擎适配作为可分别回退的变更组。
3. **本地改、远端构建。** 同步不可变源快照，在任务授权容器和任务目录构建。先读实际构建脚本和帮助，固定ABI与arch、限定编译CPU/内存。产物用任务隔离的wheel/so前缀或独立测试容器；不能覆盖共享 `/opt/dtk`、别人的镜像/容器或系统库来做对照。
4. **证明跑到新实现。** 记录wheel/so/code-object哈希、build-id、实际import路径、动态链接/已加载库、dispatch/backend与相关编译日志。清理或另设候选JIT缓存，避免旧二进制/符号冲突掩盖结果；“编译成功”不是实际加载证明。
5. **分层验证。** 库单元和边界 → 同shape/同消息量实测 → 引擎fwd/bwd/optimizer/多步集成 → profiler-off配对性能与显存 → 稳定阶段loss。通信增加多rank排列/归约、重复调用、异步完成、空token/偏斜/拓扑及保存恢复；低精度变更单独审查数值契约。已验证且未受影响部分引用既有证据。
6. **整合与PR。** 证据支持时保留候选，否则回退原制品。按各目标 HCU 仓规范提交集中、通用的修复和测试，写根因、支持范围、精度/性能、依赖顺序及回退；多个库有关系的PR交叉关联，避免仅以本机安装完成作为交付。训练引擎按项目[双线方法](../../../docs/practices/engine-delivery-tracks.md)交付：快速线以指定基点的模型 example/patch 为出口，只有约定主仓整合时才在完整任务验证后迁移；底层库改动仍交其归属仓并记录依赖。

极致优化允许深入底层，修改范围由证据和任务权限决定。独立库可并行开发，ABI/通信协议/共享buffer的耦合改动由共同owner协调；新依赖须通知消费者Agent，集成复验前不自动替换其运行中的版本。

## 4. 知识与维护闭环

选库、构建、dispatch、候选收益/回退和失败过程先写任务 experience/看板。仅可跨项目复用的环境经验或模型最终优化里程碑，按 docs/knowledge-architecture.md 筛选必要结论与证据进入共享 Wiki。通用选库和验证方法留本指南，不写入单项目参数、地址或临时补丁。外部目标PR/Cookbook遵循各自发布规范，与本仓知识归属分开。

HCU-Knowledge、官方Wiki或实际工程发现分支/ABI/脚本/后端能力变化时，同步复核本页、通信专项、adapt/optimize/fault-tolerance与相关命令卡。只更新文档不代表活动镜像已升级，也不自动触发大知识库更新。
