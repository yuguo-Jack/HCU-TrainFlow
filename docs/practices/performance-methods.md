# 性能方法的来源与训练场景适配

本页说明 TrainFlow 采用哪些参考方法、如何核对、为何保留差异。执行方法见优化 Skill 的 [证据驱动闭环](../../skills/hcu-train-analyze-and-optimize/references/evidence-driven-loop.md) 和 [算子上限迭代](../../skills/hcu-train-analyze-and-optimize/references/operator-ceiling-iteration.md)。这些是工作流方法，不是新 Agent 编排系统或额外必装运行时。

引擎原生优化项的发现、实际生效检查，以及调参与依赖补齐的双向衔接，统一见[原生能力调优](../../skills/hcu-train-analyze-and-optimize/references/native-engine-tuning.md)。这项方法同时覆盖官方已合入、候选 PR 和 HCU 特有配置，与并行/显存取舍共同进入现有证据闭环；不新增参数搜索器或宣称全部选项已实测。

## 固定参考与采用范围

2026-10-10 读取以下公开版本的文档和相关源码。这里只复核列出的性能/诊断方法，未运行它们的 AMD/NV 工作负载，未宣称整个参考仓已更新到本仓 Wiki；Wiki 原有锁定快照继续有效。

| 参考 | 固定版本与原始入口 | 采用与调整 |
|---|---|---|
| Hyperloom | AMD-AGI `880c1672a84cb718e48f640def0bd79e24294d44`：[闭环](https://github.com/AMD-AGI/Hyperloom/blob/880c1672a84cb718e48f640def0bd79e24294d44/docs/conceptual/optimization-loop.md)、[分析刷新策略](https://github.com/AMD-AGI/Hyperloom/blob/880c1672a84cb718e48f640def0bd79e24294d44/src/kernelforge/loop/analysis_refresh_policy.py)、[搜索策略](https://github.com/AMD-AGI/Hyperloom/blob/880c1672a84cb718e48f640def0bd79e24294d44/src/kernelforge/loop/search_policy.py)、[工作占比警告](https://github.com/AMD-AGI/Hyperloom/blob/880c1672a84cb718e48f640def0bd79e24294d44/src/hyperloom/orchestrator/trace_analysis/_idle_gate.py) | 初始/最佳/候选分离，主控复测、近似配方起点、热点刷新、停滞后换机制；训练按实际结构和证据变化刷新，不依赖固定收益百分比。空白先排除缺采集和依赖等待，不直接定性 CPU 瓶颈；保持有价值的独立算子分析并行。 |
| GEAK | AMD-AGI `ba509ef31d416350269266b626ec455e9d9475d1`：[端到端](https://github.com/AMD-AGI/GEAK/blob/ba509ef31d416350269266b626ec455e9d9475d1/perf_knowledge/workflows/optimize_e2e_model.md)、[集成验收](https://github.com/AMD-AGI/GEAK/blob/ba509ef31d416350269266b626ec455e9d9475d1/e2e_workflow/roles/e2e_integrator.md)、[profile 角色](https://github.com/AMD-AGI/GEAK/blob/ba509ef31d416350269266b626ec455e9d9475d1/kernel_workflow/roles/profile_engineer.md)、[wrapper](https://github.com/AMD-AGI/GEAK/blob/ba509ef31d416350269266b626ec455e9d9475d1/kernel_workflow/knowledge/wrapper_optimization.md)、[停滞反思](https://github.com/AMD-AGI/GEAK/blob/ba509ef31d416350269266b626ec455e9d9475d1/kernel_workflow/knowledge/self_monitoring.md) | 先证明命中，逐 shape 建模、资源与等待分析、API 包装成本、组合回归和原始 oracle。单卡 TP=1、固定 0.5% 门槛、推理输出对齐、统一 AMD 峰值/计数器、每轮清编译缓存不作为训练默认。训练保留 autograd、状态更新、显存和阶段 loss；不确定小收益只能待组合验证。 |
| BBuf | `6dc9c66a008daded66f214022919ff88b2186252`：[profiler Skill](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/blob/6dc9c66a008daded66f214022919ff88b2186252/skills/llm-torch-profiler-analysis/SKILL.md)、[归因边界](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/blob/6dc9c66a008daded66f214022919ff88b2186252/skills/llm-torch-profiler-analysis/references/heuristics.md)、[重叠案例](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/blob/6dc9c66a008daded66f214022919ff88b2186252/skills/llm-torch-profiler-analysis/references/overlap-catalog.md)、[故障分流](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/blob/6dc9c66a008daded66f214022919ff88b2186252/skills/sglang-prod-incident-triage/SKILL.md)、[复现/二分](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/blob/6dc9c66a008daded66f214022919ff88b2186252/skills/sglang-prod-incident-triage/references/replay-trace-profile.md) | 调用映射与正式时间分开；热点源码、overlap、fusion 三表；先保存失败条件再复现定位。训练扩展到 fwd/bwd/重算/更新、真实并行组与跨 rank join；区间重叠不等于因果隐藏，推理 HTTP/CUDA 调试命令不移植到 HCU 训练。 |

上述方法按 2026-10-10 的固定源码复核；后文 TraceLens 专项另列参考版本，两者范围不同，不表示已更新或覆盖用户的 Hyperloom fork。

2026-10-20 增量复核中，BBuf [`e51089a`](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/tree/e51089a7b5b25939d5ab6f2216df0ba07be30225) 的 profiler/incident 两个登记方法入口正文未变；新增讲解视频资料不改变训练分析与诊断契约。登记 Hyperloom fork 的固定文档仍为 [`0425bde`](https://github.com/yuguo-Jack/Hyperloom/tree/0425bde3f6e76e1588400c37d056dfd3bb75ac11)，采用规则继续按下文专项解释。GEAK 和 AMD Hyperloom 的通用规则复用上表固定源码，仅重读有关测量、证据刷新和停止策略；这不构成未登记来源或全仓最新实现已同步的声明。原有 dispatch/oracle、重叠归因、组合回归和训练状态门槛继续适用，不引入外部的固定阈值或自动编排器。

2026-11-04 再核对登记来源：Hyperloom 仍为上述 `0425bde`；BBuf 当前观察 [`371dee04ee30ed918b240823b2a12c139d1a67fa`](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/tree/371dee04ee30ed918b240823b2a12c139d1a67fa)。其监测文档仅 README 变化，profiler、incident 和 model-optimization 入口哈希未变；README 新增发行/视频说明，仍要求精确工作负载、原件、实际路径精度和“来源刷新不是 GPU 重测”。这些变化不改变上表三表、oracle、重叠归因与停止方法；GEAK 继续只声明已列固定源码的有界查证，不称已全仓更新。

后续固定 BBuf [`97d0c79da43c4cac6ed417d7f0d5269aeac38010`](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/tree/97d0c79da43c4cac6ed417d7f0d5269aeac38010) 的 profiler/incident 方法已发生实质变化：采集与鉴权按实际服务路由和版本核对，量化 oracle 对照独立公式，融合缓存随 residual/row selection 等状态变化验证失效条件。采用这三项方法，保留各框架采集控制、schedule 与部署差异；不将其 SGLang/TokenSpeed 的具体环境变量或推理门槛变成 HCU 训练默认。具体变化见 [BBuf 方法说明](../../knowledge/projects/bbuf-skills/knowledgebase/local/overview/engineering-guide.md)。

2026-11-18，用户确认原 Hyperloom fork 已删除并要求直接核对官方来源；登记的稳定 source id 保留旧身份别名，当前仓改为 AMD-AGI/Hyperloom，固定 [`d79d7a70384e3ea6be737d296bdfd476965da471`](https://github.com/AMD-AGI/Hyperloom/tree/d79d7a70384e3ea6be737d296bdfd476965da471)。上表 `880c167` 与旧 fork `0425bde` 继续作为历史方法证据，不能代替当前官方源码。现在的[分析刷新策略](https://github.com/AMD-AGI/Hyperloom/blob/d79d7a70384e3ea6be737d296bdfd476965da471/src/kernelforge/workflows/forge_loop/policy/analysis_refresh_policy.py)与[搜索策略](https://github.com/AMD-AGI/Hyperloom/blob/d79d7a70384e3ea6be737d296bdfd476965da471/src/kernelforge/workflows/forge_loop/search/search_policy.py)已移入 `workflows/forge_loop`；[闭环](https://github.com/AMD-AGI/Hyperloom/blob/d79d7a70384e3ea6be737d296bdfd476965da471/docs/conceptual/optimization-loop.md)与[工作占比警告](https://github.com/AMD-AGI/Hyperloom/blob/d79d7a70384e3ea6be737d296bdfd476965da471/src/hyperloom/orchestrator/trace_analysis/_idle_gate.py)也已在该固定提交查证。

当前官方方法仍把分析与源码 commit、迭代和刷新尝试绑定：失败或部分完成保留 stale/partial 状态，达到尝试预算不代表证据变新；重复无代码变化优先触发搜索模式切换。采用这些状态与停止原因，不继承其固定5%收益阈值、窗口长度或 Agent 配额。idle gate 的默认80% idle/10% compute 只是推理参考工程的候选筛选：高 GPU busy 也可能是 collective spin-wait，Graph 少采集时跳过警告不代表覆盖合格。TrainFlow 继续检查完整训练窗口、真实 rank 到达与等待、至少90%覆盖及高占比未知项；assembly-only 的额外编译/正确性分层也不替代模型集成与阶段 loss。具体入口与适用边界见 [Hyperloom 方法说明](../../knowledge/projects/hyperloom/knowledgebase/local/overview/engineering-guide.md)。

TraceLens 原生 Agent 的方法另按当前固定 HCU fork `c7a7b0045452b7c247975d76f5a01d51df407d09` 的[分析步骤](https://github.com/yuguo-Jack/TraceLens/blob/c7a7b0045452b7c247975d76f5a01d51df407d09/TraceLens/Agent/Analysis/skills/analysis-orchestrator/reference.md)及 `hcu_analysis.py` 复核。其 top-10 选项和 idle >15% 的 CPU 分析触发条件是该工具的筛选策略，不是 TrainFlow 的 ≥90% 端到端覆盖标准；未生成某类 finding 也不证明不存在该瓶颈。类别执行、metrics、findings 和最终报告各有状态/输入绑定；`metrics_complete` 或字段/表一致性检查不证明推理正确，实际因果、训练正确性与收益仍按本仓闭环复验。`fusion_flagged` 去重不能作为已近上限或停止算子迭代的理由。

## 真实训练案例的采用边界

2026-10-11 核对以下官方实战或论文主源。案例用于建立候选机制；移植时仍核对阶段、模型规模、硬件、依赖、精度和测量范围，不继承原性能数字或验收状态。

| 主源与实际范围 | 可复用的方法与限制 |
|---|---|
| [PyTorch FSDP](https://pytorch.org/blog/maximizing-training/)：7B、128 A100，完成 2T token 训练 | 联合判断容量、重算和吞吐；不同规模采用不同重算策略。MFU 的有用工作与 HFU 的实际执行/重算 FLOPs 分开，不能把 kernel 效率当完整训练利用率。 |
| [PyTorch FSDP + compile](https://pytorch.org/blog/maximizing-training-throughput/)：RoPE 编译适配、输入流水排障、loss/grad norm 与评估，后续 448 GPU 的 7B 训练 | 减少断图还需验证真实 dispatch、数据处理、完整步收益和训练质量；扩大数据规模可能暴露新的 CPU 瓶颈。 |
| [FlashAttention 论文 v2](https://arxiv.org/html/2205.14135v2)：前后向算法、HBM/SRAM IO 模型与实际训练实验 | 重算可增加 FLOPs 同时减少 IO；按当前算法、tiling 与阶段建模，输入输出最小字节量不能代替实际流量。不同序列长度的质量实验不当作同负载加速。 |
| [AMD/PyTorch FP8 训练](https://pytorch.org/blog/fp8-training-on-amd-gpus-with-torchtitan-and-torchao-upstreaming-performance-improvements/)及 [#3972 固定合入](https://github.com/pytorch/ao/commit/7bb7f061ad4d612b4bb3a23b5dedcafa27da8e49)、[#4311 固定合入](https://github.com/pytorch/ao/commit/41cf132b23ee5ae129f7d60bd47aa42909d3621a) | 必要组合保留消融，逐 shape 保留退化，前向/dgrad/wgrad 的精度分别核对。#4311 的 DeepSeek-V3 收益实际来自四层 all-MoE、EP=8、steps 2–10 的代理，不能证明完整 671B 容量、长期 loss 或当前 HCU 收益。 |
| [NVIDIA MLPerf Training 6.0](https://developer.nvidia.com/blog/nvidia-blackwell-tops-mlperf-training-6-0-with-industry-leading-scale-and-performance/)：大规模 Llama/DeepSeek 训练至 benchmark 质量门槛 | 整步 Graph 联合解决动态 MoE 同步、buffer 生命周期和 CPU 提交；通信优先级、延迟 wgrad 与 PP 均衡通过整步实验验证。CUDA 支持与数字不成为 HCU 支持承诺，benchmark 达标不证明完整预训练收敛。 |

引用案例时同时保留原始实验范围和固定代码来源；新闻标题、摘要或一个代理的吞吐不能扩大为完整模型结论。训练 Graph/算子回放的输入、状态与归因边界见 [profiling](../profiling.md) 和 [模型内外对照](../../skills/hcu-train-analyze-and-optimize/references/operator-comparison.md)。

## 本轮登记方法复核

### 新版本的分段和复测

- [Hyperloom 的阶段统计](https://github.com/AMD-AGI/Hyperloom/blob/10206ee2ce5429a64a45d6e21722ea3769228e7e/src/hyperloom/trace_analysis/hl_trace/phase_mix.py)按实际覆盖的时间窗解释阶段占比。当前入口从 hl_trace 的 digest 和 phase_mix 查起。下文旧版 _idle_gate 的阈值仅供历史回查。推理的单 token 假设不能直接套用训练。BBuf 的采集方法同样要求同次运行、同 rank、同阶段和相符 PID 的设备轨迹。缺 GPU 事件或采样计数无法求增量时标缺证据。
- 对照 [GEAK 集成测量](https://github.com/AMD-AGI/GEAK/blob/f7b34a2d98934e9c16ec12f058bcbd283870b298/interface/run_e2e.py)以及原始数值参考，先在目标 shape 确认 dispatch，再用同一无 profiler 的基线和最终组合重算端到端收益。若包装开销占主导要单独分解。不能把各 kernel 的局部收益直接相加。

2026-11-27 按当前固定 SHA 复核实际改变的登记输入，沿现有作者页维护解释和适用边界，不创建逐 PR/评论副本：

| 来源 | 当前固定版本与实际变化 | TrainFlow 消费规则 |
|---|---|---|
| Primus | [`30dd51aa`](https://github.com/AMD-AGI/Primus/tree/30dd51aa6de152d6fda0076aa34c6367bd917607)，48 条登记路径中 9 条变化；[工程总览](../../knowledge/projects/primus/knowledgebase/local/overview/engineering-guide.md)更新 v26.10、Muon 实际路径检测、投影校准/ceiling/headroom 和模型开关 | 镜像、release checkout、main 与父树 gitlink 分开固定；MI325X 带宽折减和理想上限不作为 HCU 常数；配方改变后重新对齐模型/工作量 |
| TraceLens | [`5a5ff7aa`](https://github.com/AMD-AGI/TraceLens/tree/5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973)，19 条登记路径中 6 条变化；[工程总览](../../knowledge/projects/tracelens/knowledgebase/local/overview/engineering-guide.md)更新 RDNA measured/derived 校准与 FULL/PIECEWISE 匹配单位 | 原生测量失败、未知 idle、派生上限不能当有效校准；capture 关联保留启发式及缺口；现用 HCU fork 固定接口独立验收 |
| Hyperloom | [`8d91002a`](https://github.com/AMD-AGI/Hyperloom/tree/8d91002a0e6a4d117a34c75bf7e24ef520b4b3ce)，8 条登记路径中 5 条变化；[工程总览](../../knowledge/projects/hyperloom/knowledgebase/local/overview/engineering-guide.md)更新 Analysis→lanes→按需 merge、移除 mode residence 及 `CYCLE_END` | 按实际任务分工，同卡测量排队；独立候选组合后重新测量，结算未完成状态；来源轮数、自动服务与安装策略不移植 |
| BBuf | [`6df1927a`](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/tree/6df1927a0c7f6083a1a9b9183fa49ef93cf4f4de)，4 条登记入口与上轮字节相同 | profiler/incident/model-optimization 的既有边界继续适用，无需重复摘要 |

GEAK 只对官方 [`cc68e008`](https://github.com/AMD-AGI/GEAK/tree/cc68e008773d536110dc5422a0411399034267df) 的 [profiler](https://github.com/AMD-AGI/GEAK/blob/cc68e008773d536110dc5422a0411399034267df/e2e_workflow/roles/profiler.md)、[runner 交接/结果检查函数](https://github.com/AMD-AGI/GEAK/blob/cc68e008773d536110dc5422a0411399034267df/interface/run_e2e.py)和[停滞协议](https://github.com/AMD-AGI/GEAK/blob/cc68e008773d536110dc5422a0411399034267df/kernel_workflow/knowledge/self_monitoring.md)做有界复核，没有纳入全仓抓取。profiler 新增 ATOM 多 rank trace 完整 manifest 要求，仍保持相同工作负载、初始轮先验复用和变更后重采；runner 的交接按 handoff 时间边界发现既有材料，结果倍率须与报告中的 baseline/final 配对一致。TrainFlow 保留原始 trace、真实训练 phase/rank 和主控复验，不能用文件存在、推理解析器选出的 rank0 或代理倍率证明完整训练覆盖。停滞协议与旧固定版本字节相同，固定轮数、1% 平台判定和每轮清编译缓存仍不作为训练默认。未运行这些上游工程或更改运行依赖。

## 与 HCU 知识连接

通过 `$hcu-knowledge-search` 定位下列 ID；路径属于独立 HCU-Knowledge，不要求把内部材料复制到本公开工程。先读正文、原件与固定来源，再核对现场版本。

| HCU 页面 ID | 对流程的约束 |
|---|---|
| `xprof-xcompute-workflow` | PMC/SQTT/replay 的作用与副作用；occupancy 理论上限、实际活跃 wave、小网格要分开；通信重放与 UTCL2 扰动需按手册处理 |
| `hipprof-2610-metrics` | MMOP 与 VALU 口径、L2 与 HBM 流量区别、wave 指标和不同架构支持；不能混用 XProf 与 hipprof 参数 |
| `infra-resource-critical-path` | 同资源工作先相加、独立资源可重叠、依赖阶段不能跨越；tile、融合和共驻资源的代价 |
| `runtime-failure-triage`、`rccl-sm-free-p2p` | 数据/通信契约和异步错误；减少占用 CU 的路径是否有利，要看实际调用和模型重叠而非变量存在 |
| `pytorch-memory-stream-graph-lifecycle`、`torchcomms-async-functional-watchdog` | 调用返回、设备完成、消费 stream 依赖和 host 检测不同；buffer/graph/异步通信生命周期 |
| `aiter-int8-fp8-collective-contract`、`rocshmem-hcu-engineering`、`deepep-current-hcu` | 位传输、数值规约与量化的 oracle 分开；真实消费者的固定依赖、provider 和原地输出协议决定安全回退，独立库 HEAD 的新能力不能直接外推 |
| `primus-turbo-current-maintenance-line`、`primus-prepared-graph-ck-contract`、`te-fp8-state-and-recompute`、`te-linear-norm-communication-lifecycle` | 每次 backward 的独立 dW 或直写 main_grad sink 必须恰好累计一次；eager 延迟 source read 的 completion/lease 与 prepared Graph 分别验证，调用返回不证明可复用资源；Graph 重放、编译准备、低精度状态和 UB 缓存随候选复核 |
| `miopen-tuning-and-cached-solution`、`rocshmem-registered-memory-stream-contract`、`moonep-release-contract` | handle 策略与环境/缓存、注册内存与 stream 生命周期、状态折叠与错误传播按消费者及制品查证；减少 host 读取不证明设备完成或错误已检查 |
| `dcc-engineering-handbook`、`galaxy-engineering-handbook`、`triton-hcu-mls-pipeline-contract`、`tilelang-hcu-pass-ownership` | 前端/后端/runtime 与生成代码分别固定；同步所有权、memory scope、capture 限制与 launch ABI 变化会使旧证据失效，静态资源数字不替代计数器或硬件回归 |
| `rocblas-kme-padding-contract` | 孔明e GEMM padding 案例；分析 GEMM 连同额外 copy/workspace，不能只量主矩阵指令 |

以上联查入口各自保留固定范围，后续查阅以清单锁定或实际绑定的 HCU-Knowledge 为准。当前调优按受影响调用面的完成事件、资源归属和出错收敛分别核验。图捕获、低精度制品或恢复控制器发生变化时重新判断原证据可复用的范围。具体步骤见优化 Skill 的[库接入](../../skills/hcu-train-analyze-and-optimize/references/hcu-library-integration.md)和[通信专项](../../skills/hcu-train-analyze-and-optimize/references/communication-optimization.md)。

## 在现有流程中的位置

```mermaid
flowchart TD
    A[固定初始基线与真实 HCU 配方] --> B[完整步和实际并行组采集]
    B --> C[热点源码 / 依赖重叠 / 融合契约]
    C --> D[按主导瓶颈和有依据的整步空间排序]
    D -->|仅分析| O[交付瓶颈报告 / 证据与缺口 / 建议实验]
    D --> E[单变量或必要组合假设 / 资源预算]
    E --> F[系统通信调整或 baseline / HIP / Triton 迭代]
    F --> G[实际命中 / 局部正确性 / 显存 / 无 profiler 配对]
    G --> H{证据与净收益}
    H -->|可信收益| I[主控集成复验 / 保留最佳]
    H -->|不确定| J[补证据 / 有界组合实验]
    H -->|失败或退化| K[回退 / 保存原因]
    I --> L[稳定阶段对初始状态验 loss]
    I -->|结构或瓶颈变化| B
    J --> G
    K -->|新假设| D
    K -->|无进展或受阻| M[说明限制 / 专家介入]
    L --> N{阶段质量验收通过?}
    N -->|未通过| K
    N -->|通过 / 全流程目标| P[扩 DP 与长稳交接]
    N -->|通过 / 独立优化目标| Q[复核交付 / 保留适用范围]
```

已有 TrainFlow 的模式边界、主控独立复核、动态 Agent 分工、同形状对照、数学库 tune 输入、三项算子 Skill 和阶段 loss 继续沿用。参考工程不新增固定 Agent 人数、并行硬件争用或另一套账本。

## 维护与验证边界

### TraceLens 调用链核对

2026-10-13 专项核对的固定源码为旧 Hyperloom fork `0425bde`、GEAK `c0c0e2a`，与前文通用方法的参考版本分别保留。它们并未要求每次执行全部 TraceLens 工具。旧 fork 已删除；该快照中的调用链仍保留历史身份，当前官方 `8d91002a` 的相关模块已移入 `src/hyperloom/orchestrator/trace_analysis/`，不把旧路径当作当前入口。

| 参考实现 | 实际采用的方法 | TrainFlow 的落点 |
|---|---|---|
| Hyperloom [tracelens_skill_runner.py](https://github.com/AMD-AGI/Hyperloom/blob/0425bde3f6e76e1588400c37d056dfd3bb75ac11/src/hyperloom/agents/kernel/tools/tracelens_skill_runner.py) | 给原生分析 orchestrator 传实际 trace、平台、capture 和输出目录，接收报告；分析阶段不直接改 kernel | `agent` 准备指标后由当前 Agent 查证；不自动启动另一套宿主/多 Agent 审核 |
| Hyperloom [tracelens_analysis.py](https://github.com/AMD-AGI/Hyperloom/blob/0425bde3f6e76e1588400c37d056dfd3bb75ac11/src/hyperloom/agents/kernel/tools/tracelens_analysis.py) | 结构化候选、shape/效率线索、源码位置与可修改性；按源码函数归并候选 | 热点→源码→调用契约→实现任务，归并实现但保留各 shape/phase 的证据 |
| GEAK [profiler.md](https://github.com/AMD-AGI/GEAK/blob/c0c0e2aee5e2bec70583253058382523bdf7a3ab/e2e_workflow/roles/profiler.md) | 初始轮可复用 TraceLens 先验；shape/dtype 回查稳态原 trace；变更后重新采集；模型估计仅供建议 | 复用条件写入现有证据刷新规则，保留 ≥90% 覆盖与高占比未知项 |
| GEAK [run_e2e.py](https://github.com/AMD-AGI/GEAK/blob/c0c0e2aee5e2bec70583253058382523bdf7a3ab/interface/run_e2e.py) | 向端到端流程传递可选的既有 TraceLens 报告 | 通过固定任务证据链接交接，不把报告文件存在等同于当前候选已分析 |

切分、合并、TraceDiff 和索引是本仓按训练分析需要补齐的原生入口，不宣称以上两个框架默认调用了每项功能。详细选择与命令见 [TraceLens 分析](../tracelens-analysis.md)。

更新 Wiki/Skill 时一起复核上述固定路径的新版本与本仓采用规则；重点看默认门槛、测量方法、profile 刷新、dispatch、oracle、模式/重放副作用和支持范围。只比较相关差异，不机械合并上游流程或下载整个依赖生态。相关能力变化还应检查 `analysis.py`、质量评估、TraceLens 解析、主控交接和三个阶段的异常路由。

上述实战方法经源码/知识查证和本地回归，未在 HCU 复现这些案例的完整训练或故障注入。TraceLens 工具另在 gfx936 上完成有界真实采集、Graph、回放和校准，范围见 [分析与验证](../tracelens-analysis.md)。现场跨节点因果、模型实际算子效率和生产故障恢复仍以任务验证为准。文档中的 Amdahl、Roofline 是带假设的评估方法，不能自动证明物理瓶颈、实际加速或训练收敛。
