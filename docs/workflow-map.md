# HCU-TrainFlow 工作流全景

本文与当前主线的实现和 Skill 约定对应。先看[工程介绍](project-overview.md)了解任务如何推进，再按问题进入下方阶段细图；所有图均为可编辑的 Mermaid，GitHub 可直接显示。新任务或中断恢复先读[主控接手与阶段交接](agent-playbook.md)。流程图不标工程版本，发布信息统一见 [README](../README.md) 与[变更记录](../CHANGELOG.md)。

**读图约定：**实线表示推进、反馈或数据传递，虚线表示按需查询、指导或配套能力。方框是工作，菱形是判断，圆柱是持久资料。同一张图中的并行分支表示可拆工作，不表示每次必须启动同样数量的 Agent。

**执行边界：**主控与专家 Agent 负责判断和实施；TrainFlow CLI 负责记录、协调及证据检查；现场负责真实编译、训练、测量和既有容错。图中的训练动作是工作流要求，不能理解为都已在真实 HCU 环境验收。当前实现和现场验证范围见 [能力说明](capabilities.md)。

首页摘要图片的内容与绘制规则见[总览图维护说明](assets/workflow-overview.prompt.md)。维护时同时核对图片、本文和 Skill；图片只概括流程，具体命令与验收条件以当前正文为准。

## 1. 全流程总览

```mermaid
flowchart TD
    U["模型、环境、数据与目标<br/>预训练 / SFT / RL / Torch 原生训练"] --> C["本地主控 hcu-trainflow<br/>明确范围、预算、验收与现场权限"]
    C --> SCOPE{"本轮工作范围"}
    SCOPE -->|完整训练任务| A["① 环境检查与模型适配<br/>hcu-train-check-and-adapt · 详见图 2"]
    SCOPE -->|独立请求| PART["按对应阶段执行并交付<br/>环境检查 / 适配 / 分析 / 优化 / 诊断 / 运行<br/>保留失败、未测项和适用范围"]
    SCOPE -->|仅审查或交付已有修改| DELIVER["直接执行改动审查与交付规范<br/>核对差异 / 目标分支 / 相关验证 / PR<br/>无需训练 TaskSpec 或重走训练阶段"]
    A --> AG{"环境与初始数值基线通过？<br/>含约定的 NV 对照及适用的续训"}
    AG -->|缺失或失败| AR["补证据 / 修环境 / 修适配"]
    AR --> A
    AG -->|通过| O["② 性能分析与优化<br/>原生能力调优 / 并行显存 / 实现迭代 · 详见图 3"]
    O --> Q["稳定候选：阶段 loss 与性能验收<br/>每轮仍做局部正确性及性能回归"]
    Q --> QG{"达到约定目标且数值通过？"}
    QG -->|未达到| OR["定位问题、修正或回退<br/>无新证据 / 达到预算边界时请专家介入"]
    OR --> O
    QG -->|通过| S["③ 规模扩展与长稳运行<br/>验收目标配置 → 扩 DP 域<br/>精度 / loss、扩展效率与恢复质量 · 图 6"]
    S --> SG{"环境、质量与扩容验收通过？"}
    SG -->|失败| SR["按原因回到环境、适配或优化<br/>修复后重新验收受影响证据"]
    SR --> C
    SG -->|通过| T["长训：持续监测、既有容错与诊断<br/>hcu-train-scale-and-stability · 详见图 6"]
    T --> TG{"达到任务约定的完成 / 交接条件？"}
    TG -->|否| T
    TG -->|是| Z["完成复核与交付交接<br/>按路线交付发布配方或模型 example + patch<br/>引擎 / 算子 / 通信 / 工具按归属交付，关联验证与回退"]
    PART --> Z
    DELIVER --> Z
    LOOP["所有阶段共用<br/>实施 → 测量 → 独立复核 → 修正 / 推进<br/>详见图 4"] -.-> C
    H["BOARD.md 详细进展与证据<br/>GUIDANCE.md 指导 / QUESTIONS.md 问答<br/>文件默认每 5 分钟采集，回应有记录"] -.-> C
    K[("必装 HCU-Knowledge 贯穿三个阶段<br/>联查官方 Wiki / 私有经验 / PR / 底层源码<br/>详见图 7")] -.-> C
    C -.-> TEAM["按依赖动态拆解多 Agent 任务<br/>独立工作并行，集成与共享测量协调<br/>详见图 5"]
```

- **全流程入口：**`hcu-trainflow` 协调三个阶段 Skill，保留循环状态、证据和人的指导。
- **独立入口：**`hcu-train-check-and-adapt` 可仅检查环境；`hcu-train-analyze-and-optimize` 可仅分析性能；`hcu-train-scale-and-stability` 可仅诊断故障。独立任务按自己的目标交付，不强行经过后续训练阶段。
- **仅交付入口：**主控直接执行[改动审查与交付](change-delivery.md)，核对已有证据并做受影响验证，不创建训练任务或要求无关阶段报告。
- **初始精度与后续回归**共用图 3.5。适配跑通后优先验收约定的 NV 对照，再交接优化。
- **持续运行：**启动训练不等于完成任务；尚在约定监测范围内就继续观测和处理异常。完成或交接须有明确条件、责任人和证据。

## 2. 环境检查与模型适配

```mermaid
flowchart TD
    I["确认本轮模式、资源、工作区与权限<br/>适配任务另核模型 / 数据 / 用户 patch"] --> PREP["主动查询 HCU 大知识库<br/>核对构建记录、镜像配套与获取方式<br/>适配结合稳定 / 快速路线及指定基点"]
    PREP --> D["盘点宿主 / 容器的非 Python 工具与激活链<br/>编译 / 管理 / 单测 / 性能采集 / 调试<br/>固定实际镜像与工具身份，补齐当前必需项"]
    D --> OCC{"授权资源当前可用？<br/>新鲜占用观测 + 调度 / 预约"}
    OCC -->|有人使用或状态未知| WAIT["等待 / 选择获准空闲资源<br/>继续被动观察，不抢卡"]
    WAIT --> OCC
    OCC -->|可用，启动前复查| E["逐节点与设备采集健康和实测<br/>GEMM、HBM、机内互联、机间网络<br/>集合通信正确性与性能"]
    X["匹配硬件、精度、shape、拓扑、软件的预期<br/>官方资料 / HCU 知识 / 飞书记录"] -.-> E
    E --> HW["归并后续建模所需硬件基线<br/>型号 / gfx / 计算资源 / 显存 / 频率<br/>分精度与指令路径的算力、分层带宽依据"]
    HW --> EG{"必需项齐全且结果符合预期？"}
    EG -->|否| FIX["区分可比失败与证据缺口<br/>核对配方、实际库和链路，有界对照<br/>保留 fail / incomplete，必要时升级专家"]
    FIX --> FURTHER{"当前条件允许继续解决？"}
    FURTHER -->|有授权和新证据| D
    FURTHER -->|缺条件 / 预算边界| FMODE{"是否仅环境检查？"}
    FMODE -->|是| ER
    FMODE -->|否| HOLD["受影响阶段保持阻塞<br/>向用户给出证据、已排除项与推荐决定"]
    HOLD -->|得到所需条件后| D
    EG -->|是| ONLY{"是否仅环境检查？"}
    ONLY -->|是| ER["交付 pass / fail / incomplete 环境报告<br/>预期与实测、命令、硬件基线、缺口<br/>检查完成不等于训练放行"]
    ONLY -->|否| R["复核稳定插件 / 快速适配路线与环境配套<br/>路线或依赖变化则重验受影响环境项<br/>保持客户基点与 patch，避免中途迁移"]
    W["官方引擎 Wiki + 对应依赖源码<br/>核对模型、精度及训练语义"] -.-> R
    R --> TRACK{"选定交付路线"}
    TRACK -->|稳定插件| STABLE["匹配官方 release + HCU 发布组合<br/>仅承诺已验模型 example 与支持范围"]
    TRACK -->|快速适配| FAST["指定官方 / 客户 commit<br/>example + patch 仅为交付形式<br/>沿同一完整流程，不强制迁移稳定主仓"]
    STABLE --> L["本地独立开发 checkout，不用知识库缓存<br/>锁官方 / HCU / 依赖 / submodule 提交"]
    FAST --> L
    L --> SEM["核对实际模型与训练语义<br/>构造参数、辅助模块、优化器与参数分组<br/>tokenizer / mask / 精度 / 有效 batch"]
    SEM --> BACKEND["核对实际 HCU 算子 / 通信路径<br/>快速线对齐指定基点的 NV 融合 / 执行逻辑<br/>TE 接口可沿用，仍需匹配 HCU TE 与实际命中"]
    BACKEND --> RECIPE["优先复用适用 HCU 启动配方<br/>核对现场脚本顺序、各 rank 生效参数和库<br/>固定配置与源码，准备同步 / 编译 / 运行入口"]
    RECIPE --> CAP["全参数容量预估：HCU Train Sim / 当前模型源码<br/>实际可用卡数、最重 rank 显存与余量；核对模型覆盖"]
    CAP --> FIT{"完整配置估算可行？"}
    FIT -->|可行| FULL["直接全参最小可行训练实例<br/>实际短跑校准峰值、布局和前后向"]
    FIT -->|证据不足| CHECK["补结构/公式/现场证据<br/>generic 近似不等于不能运行"]
    CHECK --> CAP
    FIT -->|卡确实不足| SMALL["优先缩 layer；其他维度须授权<br/>固定代理范围及未覆盖项"]
    FULL --> M["冻结选定模型配置与容量判断"]
    SMALL --> M
    M --> TYPE{"任务类型"}
    TYPE -->|预训练| P["输出、梯度、优化器步与 checkpoint"]
    TYPE -->|SFT| F["另核模板、packing、loss mask"]
    TYPE -->|RL| RL["固定回放、同权重训推打分和在线更新<br/>核对 policy 版本、采样与权重同步"]
    TYPE -->|Torch 原生训练| N["视频 / VLA / 世界模型等<br/>数据与时空 shape、mask、autograd、EMA"]
    P --> B["跑通后优先完成约定的 NV 精度对照<br/>核对同平台复跑与适用的续训 · 图 3.5"]
    F --> B
    RL --> B
    N --> B
    B --> BG{"基线与独立复核通过？"}
    BG -->|必需对照未覆盖| NVWAIT["保留 baseline incomplete<br/>补匹配参考，可并行做有界自查"]
    NVWAIT -->|补齐参考或用户调整验收范围| B
    BG -->|可比但未通过| BF["追到当前引擎和底层库源码<br/>修正适配，重跑受影响验证"]
    BF --> R
    BG -->|是| OUT["full：两条线均继续分析、调参、优化与精度验证<br/>仅独立 adapt：按适配范围交付；跑通不结束完整任务"]
```

先按[稳定发布与快速适配](practices/engine-delivery-tracks.md)确认模型和版本范围；两条线可同仓维护，不改变原有数值与阶段验收。快速线 example/patch 重放、Cookbook 更新与稳定接管退役也由该方法统一规定。

平台与 launcher 配方优先复用适用的 HCU 同模型脚本，其次相近模型配方，再结合官方与现场构建。快速线模型配置及训练逻辑始终以指定 commit 为准，不能被旧 HCU 配方覆盖。每一种都要核对实际生效参数，不能直接照搬 NV 的环境变量或旧 HCU 脚本。缩 layer 可用于适配/分析和筛机代理，不证明完整模型的显存、收敛和扩容能力。图中任务分支可组合，例如 Torch 原生 SFT；按实际语义核查，不是互斥类别。

工具发现和预期查证由 Agent 按现场完成；当前工程没有为所有 HCU 型号内置一套恒定验收命令和阈值。仅环境检查也可交付明确的失败或不充分报告，这不等于通过训练准入。详见 [适配 Skill](../skills/hcu-train-check-and-adapt/SKILL.md)。

## 3. 性能分析、优化与验证

图中每轮采集、分流和验证遵循 [证据驱动闭环](../skills/hcu-train-analyze-and-optimize/references/evidence-driven-loop.md)：根据实际结构变化刷新 profile，以热点源码、依赖重叠和融合契约共同决定下一轮；只分析模式交付证据和建议。参考方法的采用范围见 [性能方法](practices/performance-methods.md)。

### 3.1 系统调参与瓶颈定位

```mermaid
flowchart TD
    B["固定比较条件与初始数值基线<br/>模型 / 数据 / 精度 / 有效 batch-token / 版本"] --> P["梳理当前训练与推理引擎的原生能力<br/>官方已合入 / 候选 PR / HCU 特有优化<br/>核对有效配置、实际命中与依赖条件"]
    P --> M["与并行切分和显存联合评估<br/>后端 / 融合 / 编译与图 / 通信调度 / 缓存与状态<br/>容量、最重 rank 余量与必要组合；不穷举参数"]
    M --> RES{"允许优化且有隔离资源<br/>和独立优化假设？"}
    RES -->|是| INST["多个完整模型可行实例并行优化<br/>公共基线、分工/资源独立、及时交换结果<br/>主控在共同实例复验组合"]
    RES -->|否| T
    INST --> T
    T["复用有效 profile 或获准短时采样<br/>覆盖各实际非单例并行组至少 2 个代表 rank<br/>证据缺口保留，不代替执行授权"]
    T --> TL["TraceLens + TrainFlow 窗口分析<br/>shape / dtype / layout / phase + Graph 调用关联<br/>Roofline / 回放 / Agent 证据链见图 3.6"]
    TL --> A["CPU / 数据 / launch 空泡"]
    TL --> C["通信依赖、暴露尾部与 overlap<br/>bucket / chunk / 预取 / 通算融合<br/>慢 rank、拓扑及计算竞争 · 详见图 3.5"]
    TL --> V["显存生命周期与峰值<br/>激活 / 状态 / workspace / 通信 / graph"]
    TL --> O["真实算子调用与热点表<br/>前后向、融合粒度与时间归因"]
    TL --> TORCH["Torch 原生 / 引擎局部模块<br/>输入、断图、重编译、前后向、DDP/FSDP<br/>详见图 3.4"]
    A --> H["主控合并证据与瓶颈优先级<br/>区分系统问题和实现差距"]
    C --> H
    V --> H
    O --> H
    TORCH --> H
    H --> RANK["按端到端贡献和可兑现收益排序<br/>先验证适用的已有机制，保留依赖缺口<br/>计算热点逐项评估；跳过有依据"]
    RANK --> MODE{"是否仅性能分析？"}
    MODE -->|是| REPORT["交付瓶颈、上限、配置建议与依赖缺口<br/>不擅自修改配置或启动优化实验"]
    MODE -->|否| CHOICE{"当前最高价值方向"}
    CHOICE -->|已有可用机制| SYS["有界试验原生选项及必要组合<br/>并行 / 显存 / backend / compile / graph<br/>overlap / 队列 / 输入流水 / 训推协同"]
    CHOICE -->|选项缺依赖或已有实现仍不足| K["追消费者与条件检查，先复用再实现<br/>融合对齐 / 通信 / 高贡献算子 / 底层库<br/>进入图 3.2，不等所有参数试完"]
    SYS --> VERIFY["核对实际命中、局部数值与显存<br/>profiler-off 整步对照，保留最佳或回退"]
    K --> RETURN["补齐能力后返回选项与组合验证<br/>重评受影响配置和资源竞争"]
    RETURN --> SYS
    VERIFY -->|调用 / shape / 调度变化后刷新证据| T
    VERIFY -->|稳定候选| G["按当前模式完成热点处置与阶段质量验收<br/>达到目标可停止，无需强制新写 kernel"]
    P -.-> REF["按问题联查当前版本教程、PR 与源码<br/>Megatron / TorchTitan / DeepSpeed / SFT / RL<br/>Primus、MindSpeed、LoongForge 与 HCU 对应分支"]
```

能力类别、候选状态和依赖反馈的详细方法见[原生能力调优与实现迭代](../skills/hcu-train-analyze-and-optimize/references/native-engine-tuning.md)。清单覆盖相关机制，实验按主要瓶颈排序；原生调优与后续实现可以交替推进，不是必须扫完全部参数的单向阶段。主页概览图的“引擎原生能力与配置调优”包含并行与显存取舍。

并行布局须在显存、通信、流水空泡和吞吐之间权衡，不以“占满显存”为目标。改变微批、累积或并行度时保持训练语义可比；布局变化会改变热点与 shape，需要重新分析。具体指南见 [并行切分与显存调参](../knowledge/projects/megatron/knowledgebase/local/topics/parallelism.md)。

只分析模式仍检查原生能力、布局、显存、热点和上限，但不为了走完图而改配置或启动优化候选；补充采集按已有授权，缺少执行条件时交付具体实验建议。优化模式才执行候选短跑校准与迭代。

TraceLens 的逐 rank 分析可用代表样本；其完整 collective 报告要求全部 `0..N-1` rank 文件及实际通信上下文。时间对齐、RCCL 识别和统计口径要在现场核对。TrainFlow 的重叠时间归因是初步排序方法，不是自动关键路径证明。

### 3.2 融合粒度、非通信热点与优化空间

```mermaid
flowchart TD
    H["来自同一稳态窗口的热点和调用证据"] --> ORDER["按逻辑 op 贡献排序，再拆 phase / shape<br/>高占比上限未知者先补分析<br/>实施前说明选择与跳过理由"]
    ORDER --> C["累计至少 90% 端到端墙钟热点覆盖<br/>重叠不重复累计；空泡与未归因缺口仍保留"]
    C --> TYPE{"热点类型"}
    TYPE -->|纯通信| COMM["按消息量、拓扑、等待和 overlap 评估<br/>同数据量独立通信测试"]
    TYPE -->|非通信或含计算的混合 kernel| CALL["冻结本项真实调用<br/>shape / dtype / stride / phase / dispatch<br/>接口、前后向、累积方式与数值契约"]
    CALL --> MODEL["工作线 A：逐项建模 / TraceLens Roofline<br/>FLOPs、分层流量、必要延迟<br/>匹配硬件与可达参考；未知项继续补证据"]
    CALL --> ISO["工作线 B：同条件独立实测 / EventReplay<br/>复用实际输入与实现，核对数值和 dispatch<br/>比对模型内耗时，定位实现或资源干扰"]
    CALL --> F["对照 NV 融合粒度与数值契约<br/>接口、前后向、保存值、累加和 cast"]
    F --> R{"现有 HCU 算子库 / 通信库能力可复用？"}
    R -->|是| USE["优先复用并验证实际 dispatch<br/>融合后继续评估效率与剩余空间"]
    R -->|否| NEW["按已裁决优先级基于对应库补实现<br/>复用现有接口与基础能力<br/>改动按责任归属提交 PR"]
    MODEL --> EFF["汇合本项证据，互相校正假设<br/>当前效率、实现空间与整步可兑现收益<br/>各项就绪即可推进，无全体算子屏障"]
    ISO --> EFF
    USE --> EFF
    EFF --> WHY{"评估结论"}
    WHY -->|系统并发 / 资源干扰| SYS["返回图 3.1<br/>检查 runtime、overlap、队列和显存"]
    WHY -->|实现差距| TASK["按优先级进入实现迭代<br/>本项依赖与上限依据就绪后派发<br/>融合仍低效时必要转 HIP · 图 3.3"]
    WHY -->|已接近合理上限| KEEP["保留当前实现与评估依据<br/>纳入整体候选验收"]
    WHY -->|模型或测量不足| MORE["补源码、计数器或 shape 证据<br/>修正假设与上限模型"]
    MORE --> MODEL
    NEW --> TASK
    COMM -->|系统调参 / overlap 问题| SYS
    COMM -->|已满足目标| KEEP
    COMM -->|需要通算融合时| SH["先核对现有通信库 / 算子库能力<br/>复用或基于对应库实现<br/>明确同步、生命周期和正确性"]
    SH --> TASK
```

### 3.3 实现、局部回归与阶段验收

```mermaid
flowchart TD
    IN["已就绪的实现优化 / 融合任务<br/>同一轮可有多个独立任务"] --> TASK["动态分配 Agent 与独立 checkout<br/>按各自依赖进入实现和局部验证"]
    TASK -->|自定义实现| IMPL{"当前基线与实现路径"}
    IMPL -->|缺正确可运行 HIP 基线| BASE["hygon-hip-baseline-generator<br/>建立数值 / 布局契约与保守 HIP 基线"]
    BASE --> HIP["hygon-hip-kernel-optimizer<br/>HIP / C++ 实现与迭代"]
    IMPL -->|已有 HIP 基线| HIP
    IMPL -->|已有 Triton / Inductor 实现| TRITON["hygon-triton-kernel-optimizer<br/>优化当前 Triton 实现"]
    HIP --> PROF["优化瓶颈必用实际工具查证<br/>hipprof 与 XProf / XCompute 分别使用<br/>结合计数器、ISA / 编译产物修正模型"]
    TRITON --> PROF
    TASK -->|数学库确有性能缺口| LIB["提取 rocBLAS / hipBLASLt 原生日志<br/>完整 bench 命令及版本、dtype、布局等条件<br/>rocBLAS 有界 tune；hipBLASLt / groupGEMM 交用户协调"]
    PROF --> TEST["逐轮局部验证<br/>实际分发、输出 / 梯度 / 优化器影响、多 shape<br/>profiler-off 配对重复测量与稳定性"]
    LIB -->|获得可测候选后| TEST
    USE["复用已有 HCU 能力"] --> TEST
    TEST --> LOCAL{"局部正确且有收益？"}
    LOCAL -->|否| RETRY["修复、回退或更换假设<br/>重新进入本任务；无新方向时请专家"]
    RETRY --> TASK
    LOCAL -->|是| CEILING{"更新瓶颈与上限后<br/>仍有显著可兑现空间？"}
    CEILING -->|是| TASK
    CEILING -->|否：有证据说明原因| MERGE["集成兼容候选<br/>隔离测量，重抓模型 profile"]
    CEILING -->|受阻或无法判断| BLOCK["记录缺口、已尝试项和最佳版本<br/>补证据或请专家；不当作优化达标"]
    BLOCK --> H
    MERGE --> STABLE{"是否到稳定阶段验收点？"}
    STABLE -->|继续迭代| H["回到图 3.1 / 3.2<br/>更新模型 profile、热点及优化优先级"]
    STABLE -->|是| FROZEN["两组各自从已冻结的同一初始状态开始<br/>模型 / 优化器 / RNG / 数据游标<br/>核对配方、样本、容差与候选身份"]
    FROZEN --> LOSS["稳定阶段 A/B loss / 性能 / 显存<br/>保留完整对照及原始 evidence<br/>以 quality_inputs 注册可重算输入"]
    LOSS --> RECHECK["登记报告与晋级时重新计算质量对照<br/>核对当前 context、候选和已注册原件<br/>历史 pass / 连续窗口接跑不能直接晋级"]
    RECHECK --> OK{"质量与性能目标通过？"}
    OK -->|否| BACK["性能问题重定位 / 回退<br/>精度问题进入图 3.5<br/>必要时给专家证据包"]
    BACK --> H
    OK -->|是| REVIEW["独立复核当前候选与证据<br/>通过后进入扩容准备或交付"]
    KEEP["已接近上限的当前实现<br/>保留原验证与适用依据"] --> MERGE
```

- **覆盖率分母：**每 rank 的整个训练窗口墙钟；若 GPU busy 只有 60%，剩余空泡/等待不能从分母删掉以制造 90% 覆盖。不同 rank 的时长也不相加作全局时间。
- **效率模型：**时间下界为 `max(FLOPs/匹配算力, bytes/匹配带宽, latency_floor)`；下界除以实测耗时是带假设的效率指标，不是硬件利用率。超过 1 要复核模型和测量。Attention 等复杂算子须用实际算法、IO 和重算路径建模。
- **优化节奏：**先按主要占比和真实算子排序，再裁决实施；融合对齐后仍须复评和迭代。高占比上限未知项先补分析，不因容易实现而随意选小项；停止优化给证据，缺口不冒充近峰。独立方向可并行，稳定阶段验 loss。
- **双线并行：**本项调用冻结后，同条件独立实测与上限建模可并行；不同算子按各自依赖分别进入实现。图中两条线汇合表示互相校正，不要求所有热点先完成单测。共享设备、NIC 和存储的实际测量仍须串行或确认隔离。
- **工具与归属：**XProf/XCompute 与 hipprof 按实际环境分别使用；必要时查底层库对应分支，不能用不匹配的软件栈解释现场行为。数学库确有性能缺口时提交原生日志中的完整 bench 命令，框架 shape 表只是附件；hipBLASLt/groupGEMM 当前不承诺自动 tune。
- **数值晋级：**稳定阶段按[阶段 A/B](training-state-validation.md#优化里程碑的阶段-ab-loss)建立同初态、同配方对照，登记[可重算的质量输入](contracts.md#qualitycontract-与记录)。程序核验身份和原件完整性；原件与实际运行是否一致仍由负责 Agent 和独立 reviewer 复核。局部收益或旧报告的 pass 不替代阶段质量。

详细约束见 [性能分析](profiling.md)、[优化 Skill](../skills/hcu-train-analyze-and-optimize/SKILL.md) 与 [三个阶段工作流](workflows.md)。

### 3.4 Torch 原生训练专项（沿用同一优化闭环）

```mermaid
flowchart TD
    IN["适配已建立基线 / 优化采样证据"] --> PATH["识别 eager / compile / 混合路径<br/>视频生成、VLA、世界模型或引擎局部模块"]
    PATH --> CONTRACT["固定数据、时空 shape、mask 和 loss<br/>autograd、optimizer、EMA、随机性与有效 batch"]
    CONTRACT --> TIME["分开启动 / 编译 / 稳态整步<br/>forward + backward + optimizer + 数据与通信"]
    TIME --> DATA["输入 / host / 同步<br/>解码、预取、H2D、日志与隐式等待"]
    TIME --> GRAPH["图与运行时<br/>断图、guard、重编译、动态 shape、capture"]
    TIME --> TRAIN["训练状态与分布式<br/>saved tensors、重算、DDP / FSDP"]
    DATA --> SELECT["按整步收益与代价排序<br/>明确证据缺口与候选实验"]
    GRAPH --> SELECT
    TRAIN --> SELECT
    SELECT --> MODE{"是否仅分析？"}
    MODE -->|是| REPORT["交付分析报告与建议<br/>不启动优化实验或修改实现"]
    MODE -->|否| IMPL["选定模块 / 调度 / layout / 库实现<br/>编译生成 kernel 按需交 Hygon Triton Skill"]
    IMPL --> VERIFY["输出 / 梯度 / 参数更新 / 多 shape 回归<br/>profiler-off 整步性能 + 显存"]
    VERIFY -->|改进保留，失败回退与重定位| TIME
    VERIFY -->|候选稳定| LOSS["回共同阶段 loss / 质量验收<br/>沿用 flow 复核与私有经验"]
```

它补充 PyTorch 路径特有分析，不重复环境验收、热点上限建模、算子实现、扩 DP 和容错。AOTI/export 仅在真实使用该路径且训练/子模块契约明确时评估，不能默认替代训练编译。详见 [Torch 原生训练指引](../skills/hcu-train-analyze-and-optimize/references/torch-native-training.md)。

### 3.5 通信调度、overlap 与通算融合

```mermaid
flowchart TD
    IN["实际 groups / 消息 / 拓扑 / stream / buffer"] --> BASE["同条件测纯通信、纯计算、训练并发窗口<br/>校时，定位最慢 rank 与关键依赖"]
    BASE --> MATCH{"纯通信符合适用参考？"}
    MATCH -->|否或存在可信未解释差距| ENV["环境 / 库 / 网卡 / 协议与口径排查<br/>有界对照、回归和回退，保持缺口<br/>解决不了则带证据请专家介入"]
    ENV -->|获得新证据或修复后| BASE
    MATCH -->|是| WHY{"固有通信为何仍大量暴露？"}
    WHY -->|慢 rank / 专家负载不均| BALANCE["核对各 rank 计算、路由和通信量<br/>调整布局 / 负载均衡或借鉴引擎实现"]
    WHY -->|触发或等待不当| SCHED["bucket / chunk / prefetch / 早发晚等<br/>DP、FSDP、TP、PP、CP、EP 对应调度"]
    WHY -->|资源竞争| RESOURCE["计算退化、SM / HBM / NIC / 队列<br/>GPU_MAX_HW_QUEUES 按当前 runtime 对照"]
    WHY -->|计算通信边界可优化| REUSE["先查 HCU Flux / TE / MORI / rocSHMEM<br/>DeepEP / UCCL / UltraEP / MoonEP 等当前能力<br/>AG-GEMM、GEMM-RS、dispatch-combine"]
    REUSE --> PROTOCOL["定义 chunk ready / 可见性 / progress<br/>buffer 复用、尾块、反向与梯度同步"]
    SCHED --> TEST["多 rank 局部正确性与并发压力<br/>消息 / shape / 空块 / 累积 / 保存恢复"]
    BALANCE --> TEST
    RESOURCE --> TEST
    PROTOCOL --> TEST
    TEST --> E2E["整步对照：暴露时间、吞吐、计算退化<br/>显存峰值与最差 rank / 尾延迟"]
    E2E --> PASS{"净收益成立且数值通过？"}
    PASS -->|否| BACK["回退或调整，重新归因"]
    BACK --> BASE
    PASS -->|是| OUT["纳入共同候选与阶段 loss<br/>混合通算 kernel 仍建计算效率模型"]
```

时间线相交只是观察；不等于通信已隐藏，也不保证训练更快。不同 Agent 共享同一 process-group/协议版本；耦合的同步与 buffer 生命周期由同一 owner 负责，设备/网络测量按资源协调。详见 [通信优化指引](../skills/hcu-train-analyze-and-optimize/references/communication-optimization.md)。

### 3.6 TraceLens 证据怎样进入优化闭环

```mermaid
flowchart TD
    INPUT["冻结来源、依赖版本和训练窗口<br/>rank / phase / dispatch / shape / dtype / layout"] --> SRC{"按问题选择已有证据或获准采集"}
    SRC -->|Torch profile| TL["时间线 / 算子 / 通信报告<br/>代表 rank 与完整 collective 范围分开"]
    SRC -->|训练 Graph| GRAPH["capture 恢复前后向调用关系<br/>replay 提供实际运行时间<br/>保留匹配记录和缺失 shape"]
    SRC -->|hipprof JSON 或 pftrace| HIP["保留 API / kernel / copy / memset<br/>统一时间单位、对齐进程与 dispatch<br/>无 ATen 信息时不补造 shape"]
    TL --> CONTEXT["合并原件与算子上下文<br/>端到端分母、重叠、调用数和未知项"]
    GRAPH --> CONTEXT
    HIP --> CONTEXT
    CONTEXT --> MODEL["Roofline / 效率与条件上限<br/>精度与算法对应的计算量、流量、延迟<br/>硬件标称与现场实测参考分列"]
    CONTEXT --> REPLAY["按需 EventReplay / 专项单测<br/>实际输入、布局、dispatch 与数值核对<br/>有状态 / 随机 / 通信另作专项验证"]
    CONTEXT --> COUNTER["瓶颈查证：XProf counter / SQTT<br/>XCompute 解析并绑定具体 dispatch<br/>保留单位与 N/A，重放时间不作基准"]
    CONTEXT --> AGENT["原生 Agent 指标准备<br/>由实际 Agent 完成分类分析与证据引用<br/>显式复核后汇总；待复核仍未完成"]
    MODEL --> JOIN["主控核对瓶颈、未知项与优先级<br/>上限模型和独立测量互相校正<br/>区分实现空间与整步可兑现收益"]
    REPLAY --> JOIN
    COUNTER --> JOIN
    AGENT --> JOIN
    JOIN --> MODE{"当前委托范围"}
    MODE -->|仅分析| REPORT["分析报告、限制与实验建议<br/>未执行项明确保留"]
    MODE -->|允许优化| ITER["按主要瓶颈进入图 3.1 / 3.2 / 3.3<br/>独立热点可分别进入实现迭代"]
    ITER --> VERIFY["局部正确性与无 profiler 配对测量<br/>集成后核对整步收益和显存<br/>稳定阶段同初态 A/B loss 验收"]
    VERIFY -->|新证据 / 新瓶颈| INPUT
    JOIN -.->|模型缺失或归因不足| GAP["补源码、输入或测量<br/>不能将高占比 unknown 当作已达上限"]
    GAP -.-> INPUT
```

这些是按问题选择的证据路径，不要求每次全跑一遍。`tracelens-analyze` 的模式为 `graph / roofline / agent / hipprof / counters`；EventReplay 走原生 API 和获准远端实验。图中 Graph replay 的时间归因与 EventReplay 的独立算子复测是两种用途。

`generated` 只表示产物生成；Agent 指标齐全仍需实际推理与复核；算子模型的时间下界不等于确定可达的整步速度。高占比未知项、缺 rank 或缺数值验证均保留为缺口。工具的实际 HCU 资格范围见 [TraceLens 分析与验证](tracelens-analysis.md)，不扩大完整模型收敛或生产长稳的结论。

### 3.5 模型精度诊断（跨阶段复用）

适配跑通后从此分支验收 NV 对照。优化回归和长稳质量异常复用比较条件与首差方法，仅环境检查按环境范围验收。RL 按固定回放、同权重训推打分和实际在线链路逐层确认。[模型精度诊断](practices/model-accuracy-diagnosis.md)

```mermaid
flowchart TD
    IN["初始参考 / 输出或梯度偏差 / loss 异常<br/>RL 训推差异 / 扩并行或恢复后偏离"] --> FIX["保全首错前状态、固定样本和候选身份<br/>对齐模型、数据、精度、优化器与逻辑分片"]
    FIX --> NV{"有可比且可核查的 NV 参考？"}
    NV -->|有| CROSS["共同初态和实际输入<br/>对齐语义边界，必要时仅局部模块对照<br/>核对两端自身波动与真实数值路径"]
    NV -->|没有或无法完整对照| SELF["HCU 可信基线 / 独立参考 / 小规模高精度<br/>eager 与融合、输出 / 梯度 / 更新逐层查证<br/>重复一致本身不证明正确"]
    CROSS --> COLLECT["按需 HCU Probe / 引擎 dump / 核实的 hook<br/>先少量统计，再补首差附近实体张量<br/>对齐 rank / step / microbatch / phase"]
    SELF --> COLLECT
    COLLECT --> COVER{"采集完整、映射和条件可比？"}
    COVER -->|缺失或不匹配| GAP["记录 incomplete，修复过滤 / 映射 / flush<br/>补所需相关 rank；不把空报告当通过"]
    GAP --> COLLECT
    GAP -->|缺条件或无新证据| EXPERT["交付已排除项、原件与待验证范围<br/>保留候选阻塞，按任务边界请专家介入"]
    COVER -->|可比| CHECK{"声明契约通过<br/>且无待解释的原异常？"}
    CHECK -->|是| STAGE
    CHECK -->|否| FIRST["定位最早可信分歧或未复现条件<br/>输入 → 前向 → backward → 规约 → 更新<br/>沿通信边回溯生产者，不按最大误差判根因"]
    FIRST --> CODE["误差分布、finite、阈值依据与独立复现<br/>查 HCU 大库 / PR / 当前调用方和底层源码"]
    CODE --> FOUND{"根因或可验证修复成立？"}
    FOUND -->|未知| NEXT["选择最有区分力的有界实验<br/>改变一个因素并保留原配方"]
    NEXT --> FIX
    NEXT -->|证据或预算边界| EXPERT
    FOUND -->|成立| LOCAL["受影响输出 / 梯度 / 更新及状态回归<br/>恢复原 compile、融合、精度与并行配置"]
    LOCAL --> GOOD{"真实路径通过？"}
    GOOD -->|否| FIRST
    GOOD -->|是| STAGE["回所属阶段验收<br/>稳定里程碑同初态 loss；关闭重型采集再测性能<br/>局部正确、跨平台、阶段质量、收敛分开报告"]
```

同一问题沿用 context/attempt、原始证据和 owner；有界诊断不另设重复审批。工具与方法已登记，具体模型/后端在任务需要时验证，不能从图中推断全部已在硬件实测。


## 4. 每阶段共用：实施、独立复核、修正

```mermaid
flowchart TD
    START["新任务：task-create + flow-start<br/>保存目标、上下文、验收与预算"] --> NEXT["flow-next<br/>读取当前事实、工作状态和已采集指导"]
    RESUME["已有任务：恢复当前 Store / Task / context<br/>核对现场作业、Agent、看板和在途操作"] --> NEXT
    NEXT --> ACT{"返回的 action"}
    ACT -->|work / repair| WORK["阶段 Skill：有界初筛、实施与测量<br/>本地修改、远端验证、增量保存证据"]
    ACT -->|coordinate| TEAM["派发 / 消息 / 结果验收<br/>图 5"]
    TEAM --> NEXT
    WORK -->|形成可保留 / 交接候选| SUB["flow-submit<br/>固定候选 manifest、代码、配置和报告哈希"]
    SUB --> PRE{"程序预检证据契约"}
    PRE -->|缺项：先修复，不请求审核| NEXT
    PRE -->|就绪| REV["独立 Agent 复核本次差异与受影响证据<br/>复用已有审查，指定边界全目标复核"]
    ACT -->|review| REV
    REV --> VER{"accept / revise / blocked"}
    VER -->|revise| WORK
    VER -->|blocked 或 reviewer 失败| ISSUE["记录原因和缺口<br/>修复、重试或按预算请专家介入"]
    ISSUE --> NEXT
    VER -->|accept| GATE["程序核对当前复核与报告门槛<br/>未变基线交接可复用原审核<br/>指导、上下文、快照及阶段质量仍检查"]
    ACT -->|advance| GATE
    GATE -->|条件不齐 / 已过期| NEXT
    GATE -->|通过| ADV["flow-advance<br/>下一阶段 / 当前阶段内 iterate / 完成"]
    ADV -->|继续| NEXT
    ADV -->|完成| DONE["完成与交付记录"]
    ACT -->|reconcile| REC["核查原操作、远端进程与产物<br/>包括取消 / 完成任务尚未核销的执行<br/>明确结局后才允许后续执行"]
    REC --> NEXT
    ACT -->|human| HUMAN["回应指导 / 补关键条件 / 专家介入<br/>需要调整目标时显式 replan"]
    HUMAN --> NEXT
    ACT -->|completed / cancelled| ENDSTATE["停止本次流程并保留最终状态"]
    GD["GUIDANCE.md<br/>默认每 300 秒采集，显式刷新可立即读取"] -.-> NEXT
    NEXT -.-> BD["BOARD.md<br/>进展、证据、待决问题、Agent 状态与回复"]
```

`accept` 不是 GPU 测试通过的替代物。`target: iterate` 保持当前优化任务的阶段状态，仍须具备局部正确性、真实 dispatch 和至少三组 profiler-off 配对测量；完整任务进入扩容准备仍须阶段质量与性能报告，独立优化任务按其完成契约验收。

同一假设下的局部初筛不逐次进入审核。基线验收后直接交接 profiling，符合未变条件时沿用原 review，既不新开轮次也不重复训练；变化后重新复核。详见[工作与审核的粒度](collaboration.md#工作与审核的粒度)。

环境、模型、数据或验证契约变化时重置比较上下文，旧报告保留但不可直接过当前门槛；改回旧配置也不能让旧验收自动复活。新的人的指导、依赖阻塞或候选修改会使未推进的旧复核失效。详见 [协作契约](collaboration.md)。

## 5. 本地多 Agent 与远端执行

### 5.1 动态任务拆解与交互

```mermaid
flowchart TD
    C["本地主控<br/>根据实测热点、依赖、修改范围和资源拆任务"] --> PLAN["team-plan → team-next<br/>只派发输入已就绪、范围不冲突的工作"]
    PLAN --> CLAIM["assignment-claim<br/>原子领取 token、范围和预算"]
    CLAIM --> HOST["宿主原生工具启动实际 Agent<br/>assignment-bind 保存真实 session"]
    HOST --> A["任务 A<br/>本项分析 → 实现 → 局部验证"]
    HOST --> B["任务 B<br/>本项分析 → 实现 → 局部验证"]
    HOST --> N["其余任务<br/>按当前热点动态拆分 / 合并"]
    A <--> MSG["定向持久消息 + 宿主转送<br/>问题 / 答案 / 发现 / 阻塞 / 交接<br/>seen 与 handled 分开"]
    B <--> MSG
    N <--> MSG
    MSG <--> C
    A --> RET["分别返回报告与证据<br/>绑定领取时的依赖结果哈希"]
    B --> RET
    N --> RET
    RET --> CHECK{"主控或其他 reviewer 验收本项结果"}
    CHECK -->|返工| PLAN
    CHECK -->|通过| READY["本项下游可领取<br/>不等待无依赖的其他算子"]
    READY -->|存在后续任务| PLAN
    READY -->|本轮必要结果齐全| JOIN["主控处理交叉约束并集成<br/>验证组合后的正确性和实际收益"]
    JOIN --> FULL["整体候选独立复核<br/>回到图 4"]
```

任务 A/B 是示意身份，**没有固定 Attention、GEMM、MoE Agent 名单**。只对真正的依赖建立等待关系。一个算子准备好了即可优化，其他算子继续分析或优化。

共享 GPU/NIC/测量域的实验排队；设备和干扰域确实隔离时才可并行测量。`resource_scope: operation` 允许开发任务持续并行，仅在执行时租用设备；耦合修改和最终集成由主控协调。CLI 只保存调度契约，不自行启动模型，也不是操作系统隔离沙箱。详见 [多 Agent 协同](multi-agent.md)。

### 5.2 本地代码、远程测量与执行不确定性

```mermaid
flowchart LR
    subgraph LOCAL["本地：主控与专家"]
        DEV["独立开发 checkout<br/>不同于知识库源码缓存"] --> SNAP["source-snapshot<br/>固定选定代码和未提交修改"]
        CARD["CommandCard<br/>argv / cwd / env / timeout / 来源"]
        LEASE["权限、预算、资源租约<br/>持久化执行意图"]
        EV[("私有 objects / 报告 / 事件")]
    end
    subgraph REMOTE["远端：按实际部署适配"]
        RECEIVE["传输并校验 bundle<br/>隔离运行目录"] --> RUN["SSH 裸机 / Conda / Docker<br/>Slurm 已有分配 / K8s 既有 Pod<br/>编译、训练、分析工具和单测"]
        LOG["退出状态、日志、trace、测量产物"]
        UNKNOWN["超时 / 断线 / 控制器中断<br/>不能假定远端进程已停止"]
    end
    SNAP --> RECEIVE
    CARD --> LEASE
    LEASE --> RUN
    RUN -->|明确结束| LOG
    LOG --> EV
    RUN -->|结局不明| UNKNOWN
    UNKNOWN --> REC["reconcile 原操作与全部必需成员<br/>查询作业 / 进程 / 输出，保留核查证据"]
    REC --> CLEAR{"结局与运行身份已核清？"}
    CLEAR -->|否：保留阻塞与原租约| UNKNOWN
    CLEAR -->|是：核销后恢复调度| LEASE
    EV --> JUDGE["Agent 解释证据并决定下一轮"]
```

权重和数据集留在站点存储，不加入代码 bundle。未明结局先核查，不重复启动训练。跨工作区的资源互斥还须依赖站点调度器或统一协调者；本地 SQLite 不能隔离其他程序。详见 [远程执行](remote-execution.md)。

## 6. 扩容、长训、故障与离线接续

```mermaid
flowchart TD
    Q["优化阶段质量 / 性能通过"] --> SCOPE{"本轮验证目标"}
    SCOPE -->|完整模型目标| FULL["选定完整配置；此前是代理时先恢复<br/>验收模型并行布局、数值、显存与保存恢复<br/>变化时重置 context 并重验受影响证据"]
    SCOPE -->|用户明确授权代理验证| PROXY["沿选定代理配置扩 DP<br/>保留完整模型未覆盖项<br/>缩 layer 也不代表完整模型验收"]
    FULL --> POOL["Cluster Manager 为主筛机<br/>适用时结合 Primus Safe<br/>动态维护健康节点池"]
    PROXY --> POOL
    POOL --> DP["逐级扩 DP 域<br/>明确强 / 弱扩展与有效全局 batch 策略"]
    DP --> SCALE["每级扩容验收<br/>精度 / loss、吞吐效率、通信尾部、显存<br/>checkpoint / 恢复质量与当前阶段证据"]
    SCALE --> SG{"当前级验收通过？"}
    SG -->|否| FIXS["按问题返回环境 / 适配 / 优化<br/>修复后重新验收当前上下文"]
    FIXS --> SCOPE
    SG -->|是| MORE{"还需继续扩 DP？"}
    MORE -->|是| POOL
    MORE -->|否| START["按部署授权启动长训<br/>明确唯一 recovery_owner、阈值和监测范围"]
    START --> JOB["训练与 checkpoint 持续运行"]
    JOB --> LOG["现场归一化器<br/>全局进展 JSONL：attempt / step / 时间<br/>loss / grad / 显存 / 恢复状态等"]
    LOG --> WATCH["远端 watcher 持久采集<br/>游标、真实推进时钟、incident 与 outbox"]
    JOB --> MEMBERS["观测全部必需 launcher 成员<br/>进度日志源 / 身份 / 新鲜度 / 退出回执<br/>不把一个 rank 的进展当作全组健康"]
    WATCH --> HEALTH{"精度 / loss、进展和指标符合预期？"}
    MEMBERS --> HEALTH
    HEALTH -->|是| CURVE["持续记录与分 attempt 曲线<br/>step / loss / grad / 显存 / 事件<br/>吞吐与 checkpoint 结合原始证据"]
    CURVE --> END{"达到约定的完成 / 交接条件？"}
    END -->|否| JOB
    END -->|是| COMPLETE["完成报告、独立复核和运行交接<br/>按路线交付引擎 example / patch / 发布方案<br/>相关库与工具改动按归属提交 PR"]
    HEALTH -->|异常| OUT[("各观察源的持久异常事件<br/>停滞 / 失联 / 恢复超时 / 非有限值 / 性能下降<br/>独立 Store 与 peer，按实际接口汇接")]
    OUT -->|已配置通知消费者| ALERT["站点通知接口<br/>优先既有容错的飞书告警通道<br/>实际发送与送达另行验收"]
    JOB -->|故障由既有规则处理| FT["现场既有容错负责人<br/>按授权隔离 / 重启 / 恢复"]
    OUT --> LOCAL{"本地 Agent 是否可接续？"}
    LOCAL -->|在线且桥接已配置| IN["本地 inbox / Agent bridge<br/>派发并确认接手"]
    LOCAL -->|离线或未配置| KEEP["远端继续监测、通知和既有容错<br/>事件保留，等待本机恢复"]
    KEEP -->|本机恢复| REPLAY["按 seq 导出 / 导入、去重与缺号检查<br/>核对当前 job / attempt / checkpoint / 节点池"]
    REPLAY --> RECON["先核销 unknown / 部分启动的原操作<br/>迟到事件先核对当前现场<br/>不因旧告警或断线重复启动"]
    RECON -->|结局已确定| IN
    IN --> AGENT["故障分流：固定 attempt 与首次异常<br/>卡住 / 崩溃 / 内存 / 数值 / 性能 / 恢复<br/>日志、栈、全部成员与假设"]
    AGENT --> EVID["HCU 知识库 → 在线 PR / 官方经验<br/>实际加载版本源码 → 有界复现"]
    EVID -->|新证据与反证| AGENT
    EVID --> FIX["准备修复与验证<br/>新代码、参数和重启动作遵守部署授权"]
    FIX --> FT
    FT --> REC{"全组重新拉起、checkpoint 状态正确<br/>且 step 连续真实推进？"}
    REC -->|是且质量与监控均已验收| JOB
    REC -->|否 / 恢复超时| OUT
    SUP["部署的 supervisor 托管采集与观察进程"] -.-> WATCH
    OBS["不同故障域的独立 observer / sentinel<br/>核对 watcher 身份、心跳和结束证据<br/>自己也需外部监管"] -.-> WATCH
    OBS -->|失活 / 源不可读：保持未知原因| OUT
```

本机休眠时远端不临时启动 LLM Agent；继续工作的是 watcher、站点告警和既有容错。通知送达、bridge 返回成功、Agent 接手、故障解决是四种不同状态，不能互相代替。

恢复完整模型或扩 DP 改变比较上下文时，通过 `task-context` 更新并重新规划，取得当前环境/模型对应的基线与质量证据；缩层旧报告不能直接放行完整模型。全参新瓶颈回到适配/优化阶段处理。上图概括推进关系，不绕过 context 重置后的程序门槛。

TrainFlow 提供 watcher、事件重放、inbox、bridge 接口和报告能力；日志归一化、常驻托管、飞书实际通道、宿主接续及站点恢复规则仍要在部署时接好并实测。故障修复不建立第二套抢着重启的控制者。仅诊断任务可直接进入诊断分支，不需要启动训练或取得重启权限。详见 [长训守护](operations.md)。

## 7. 知识检索、更新与成果沉淀

```mermaid
flowchart TD
    PROB["任意阶段的问题<br/>环境 / 适配 / 性能 / 精度 / 故障"] --> EXP["查本任务的 experience / 原始档案<br/>核对实际版本、shape、数据和适用条件"]
    EXP --> LOCAL["TrainFlow 自带 Wiki 统一检索与原文阅读<br/>官方引擎 / 依赖、通用环境经验、最终模型总结<br/>专题、案例、教程、PR、全仓目录"]
    LOCAL --> ANSWER{"已有证据足以回答当前问题？"}
    ANSWER -->|是| USE["应用到当前假设<br/>实施前核对现场条件，之后实际验证"]
    ANSWER -->|否| PR["按问题在线搜 PR / 官方页面入口<br/>按需读正文、固定代码与必要讨论"]
    PR --> CODE["追到固定 head / base 源码<br/>完整函数、调用者、对应底层依赖和测试"]
    CODE --> USE
    CODE -.-> CACHE[("任务 workspace 的 reference / 查询缓存<br/>原始来源与固定提交，按需复用")]
    CACHE -.-> EXP
    PROB -.-> HCU["必装 HCU-Knowledge，三个阶段按问题检索<br/>硬件、工具、patch、配方、优化与故障案例<br/>飞书在线访问另行授权"]
    HCU -.-> USE
    USE --> RESULT["实际里程碑结果<br/>基线、候选、阶段 loss、扩容、异常与恢复"]
    RESULT --> PRIVATE[("私有任务 experience / 档案<br/>自动保留报告 / 阶段事件<br/>Agent 补充解释、指标口径、失败条件和回退")]
    PRIVATE --> EXP
    PRIVATE --> CURATE{"环境 / 优化阶段验收及最终收尾<br/>筛选通用环境经验或最终模型总结"}
    CURATE -->|是，复核必要证据| SHARED["共享 Wiki 的精选经验<br/>sites：通用环境与适用条件<br/>experiments：最终优化里程碑、性能与 loss"]
    CURATE -->|否| PRIVATE
    SHARED --> LOCAL
    PRIVATE --> DELIVERY["所属阶段负责交付<br/>对应工程 PR / Cookbook 最佳实践"]
    DELIVERY --> PUBLIC["公开前按目标仓规则审阅<br/>只交付可公开方法 / 代码 / 获准示例"]
    DELIVERY --> TRACK["经验中记录交付关联<br/>draft / submitted / merged / rejected / superseded"]
    REFRESH["官方资料按相关版本定向更新<br/>任务初期 / 问题驱动 / 版本漂移"] --> SCOPE["先审收录范围、相关性和复用价值<br/>检查带理由的文档排除项<br/>完整源码目录仍可查询"]
    SCOPE --> FETCH["固定版本 / 登记路径与有界 PR 入口发现<br/>必要目录与文档按需检查，精选证据正式保留<br/>失败 / 分页未完成保留待办"]
    FETCH --> IMPACT["联动复核总览、专题、案例<br/>相关 Skill / 命令 / 解析器用法"]
    IMPACT --> APPLY["绑定当前页与来源哈希的回执<br/>apply 版本锁 → 重建检索索引"]
    APPLY --> INSTALL["验证知识、阅读入口与受影响用法<br/>同步本机包和六个 TrainFlow Skill<br/>核验绑定与内容，不更换运行中依赖"]
    INSTALL --> LOCAL
    IMPACT -->|现场暂不能验证| PENDING["用法保持待现场验证<br/>不冒称 Skill 已在 HCU 通过"]
```

- **两个局部 Wiki Skill：**`hcu-trainflow-wiki-search` 负责检索、PR 和源码追查；`hcu-trainflow-wiki-skill-update` 负责官方来源增量维护、通用经验/最终总结提炼及关联用法检查；任务初期和收尾的非阻塞提示由 Agent 执行并记录，重复轮询复用处理结果。普通查询写私有缓存，正式收录才进入公共知识目录。
- **大知识库边界：**HCU-Knowledge 是完整安装的必需组件，可复用独立 checkout，三个阶段按问题查询；普通 TrainFlow 工作不附带更新它，更新走单独明确的维护任务。本地索引恢复不等于刷新上游内容。
- **版本边界：**局部官方 Wiki 更新不会自动替换当前训练任务的依赖或运行源码。采用新实现要形成新候选并重新验证；官方已吸收的功能应复核本地 patch 是否可以退场。
- **经验边界：**性能、loss、环境和事故的完整档案留 workspace；仅可跨项目复用的通用环境经验，以及模型最终优化里程碑总结和关键数据进入随工程提交的 Wiki；中间候选、一次性排查和完整失败过程不入库。公开 Cookbook 的方法与其私有验证记录建立关联，记录交付不等于自动发送 PR。
- **内容筛选：**正式同步遵守来源文档范围及带理由的排除项，保留的旧页与新规则冲突时显式整理，不能静默删除或下次又自动收回。完整源码树和在线 PR 检索保持可用，文档筛选不代替 Agent 对知识价值的复核。

详见 [HCU-TrainFlow-Wiki 检索与维护](wiki.md)、[私有训练经验](experience-knowledge.md) 和 [公开边界](../CONTRIBUTING.md)。

## 8. 图与程序状态的准确对应

以下是 `full` 模式主路径的**报告门槛**，不等于 Agent 阶段内的所有判断。程序还校验报告实际执行、必需覆盖、当前上下文/候选和协作状态。

| 进入状态 | 必需报告 | 对应工作 |
| --- | --- | --- |
| `prepared` | 任务与 flow 计划 | 固定目标、预算、上下文和范围 |
| `environment_checked` | `environment` | 现场环境验收 |
| `baseline_validated` | `baseline` | 初始数值、约定的 NV 对照与适用续训 |
| `profiling` | `baseline` | 未变基线交接复用刚完成的 review，以已验证基线开展采样分析 |
| `optimizing` | `analysis` | 形成瓶颈证据，开始候选迭代 |
| `scale_ready` | `stage-quality`、`performance` | 阶段质量与性能通过 |
| `training` | `environment`、`stage-quality`、`scale` | 当前候选满足训练准入 |
| `completed` | `completion` | 达到约定范围的完成条件 |

独立任务另按模式的交付契约判断，不能照搬全流程门槛。图中原生能力调优、并行/显存取舍及实现反馈属于既有优化循环，不是新增状态；图中“原生 Agent 派发”和“现场告警”也不意味着 CLI 自带模型服务或飞书机器人。

`stage-quality` 的通过报告须引用已注册的 `quality_inputs`，程序在登记和晋级时重新计算同初态、同配方、当前候选的对照。旧报告仅有 pass、旧质量契约缺少初态/配方指纹，或原件属于其他 context/候选，都不能放行新阶段。详见 [质量契约](contracts.md#qualitycontract-与记录)。

| 图中机制 | 实现 / 规则入口 |
| --- | --- |
| 任务状态、报告、证据、资源租约 | [core.py](../src/hcu_trainflow/core.py) |
| 候选、独立复核、指导与阶段推进 | [flow.py](../src/hcu_trainflow/flow.py)、[主控 Skill](../skills/hcu-trainflow/SKILL.md) |
| 任务拆解、领取、依赖、会话与消息 | [team.py](../src/hcu_trainflow/team.py) |
| 代码快照、命令卡、远端执行与核查 | [execution.py](../src/hcu_trainflow/execution.py) |
| 覆盖率、时间模型、数值检查 | [analysis.py](../src/hcu_trainflow/analysis.py)、[quality.py](../src/hcu_trainflow/quality.py) |
| TraceLens 报告与 Graph / Roofline / Agent / profiler 分析 | [tracelens.py](../src/hcu_trainflow/tracelens.py)、[tracelens_features.py](../src/hcu_trainflow/tracelens_features.py)、[分析边界](tracelens-analysis.md) |
| watcher、事件同步与 Agent bridge | [monitor.py](../src/hcu_trainflow/monitor.py)、[coordination.py](../src/hcu_trainflow/coordination.py) |
| 官方知识、源码 / PR、来源更新 | [wiki.py](../src/hcu_trainflow/wiki.py)、[official.py](../src/hcu_trainflow/official.py) |
| 私有经验及交付边界 | [experience.py](../src/hcu_trainflow/experience.py)、[delivery.py](../src/hcu_trainflow/delivery.py) |

修改状态、证据门槛、Skill 顺序、协作协议或监测接管规则时，应同时复核本图及 README 总览；只改图不代表实现已经具备相应能力。
