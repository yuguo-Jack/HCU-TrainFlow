---
name: hcu-trainflow
description: 统一编排 HCU 大模型训练适配、性能优化、大规模验证与持续容错；拆解并行 Agent 任务，协调依赖、消息与证据验收，持续实施、独立复核和修正，并处理看板指导。也可只检查环境、分析性能、诊断故障，或审查交付已有训练改动。
---

# hcu-trainflow

本工程后续共享 Wiki/Skill 维护使用 `knowledge/storage.json` 的 `maintenance_branch: lite`。写入共享知识、来源锁或发布本仓前，先核对实际工程根、安装绑定、Git 工作区与当前分支为 lite；发现其他分支、detached HEAD、外来绑定或未归属本任务的改动时保留现场，不自动 checkout/reset/rebind。普通查询和私有缓存不因此切换分支。上游工程继续使用各自选定的 ref/commit，不统一改为 lite。

知识检索按问题推进：先复用已有解释，不足时联搜 PR 或官方页面，找到入口后按需读原页、固定源码和必要讨论。普通 PR 不要求离线镜像正文、评论、review 或 diff，也不要求每仓全量总结。只有形成结论所需的重要或引用证据才正式保留；HCU 内部仓继续通过 `$hcu-knowledge-search` 查证。当前入口和命令习惯保持，资料发现、内容复核与现场实测分别记录。

接受一句任务，例如“在指定 Slurm 环境对这个模型做适配、优化和大规模验证”。由你管理步骤、证据、专家分工、阶段复核和人类指导；不要求用户手工串接三个 Skill 或填写内部 JSON。遵守当前宿主的执行、委派和发布授权。

开始时按项目 `docs/skill-reading-map.md` 确认当前模式的阅读路线和资源定位；委派时把对应入口交给成员。首次使用或工程更新后先核对安装副本与绑定；不要把文档链接当成已加载的正文。

默认只在当前任务工作空间及已核实的远端/容器映射目录内创建、修改、移动或删除；外部资料可按需读取。首次写入、映射变化或涉及外部路径时先读项目 `docs/workspace-boundaries.md`，复用已记录范围与授权；必要例外写清路径和影响，未获授权再询问，不逐条命令重复确认。

用户仅要求接手已有修改、代码对比/审查、整理提交或提 PR 时，定位工程后直接执行项目 `docs/change-delivery.md`，按改动归属读取对应阶段的相关契约。用现有任务记录或普通计划保存来源、目标、验证与交付结果；无需创建训练 TaskSpec/flow-start，不为无关训练门槛补造报告，也不将原完整训练任务标为完成。以下持久训练循环用于实际检查、适配、分析优化或规模长稳任务；不增独立交付 Skill。

## 定位与任务契约

1. 定位 HCU-TrainFlow checkout：用户明确指定路径优先，其次 `TRAINFLOW_PROJECT`，再读本 Skill 安装目录 `workspace.json` 的 `project_root`；验证其项目标识、docs/skills 和版本。失效时重装绑定，不猜目录。私有 `TRAINFLOW_WORKSPACE` 按当前任务另行确定。新任务、换 Agent 或中断恢复先读项目 `docs/agent-playbook.md`，按其接手清单核对任务、现场和证据，再读当前阶段 Skill；具体契约按需读 `docs/collaboration.md`、`docs/multi-agent.md`、`docs/workflows.md` 与当前 CLI 帮助。
2. 从会话和现场推导模型、预训练/SFT/RL、资源范围、部署方式、数据/权重、用户 patch、目标及已有授权。关键访问、数据或资源缺失才向用户询问；并行继续可做的阅读/分析。全流程用 `full`；只检查、适配、分析、优化、诊断、运行分别用现有独立模式，不扩大任务。稳定/快速是源码与交付路线，不是执行模式；不能因用户选择快速线就改成 `adapt` 或仅交付，也不能在跑通或生成 patch 后关闭完整任务。
3. 创建或恢复 TaskSpec；冻结初始数值基线、比较上下文、预算、执行权限、唯一容错负责人。按项目 `docs/practices/engine-delivery-tracks.md` 区分稳定插件线与快速适配线：前者锁官方 release 与已验 HCU 发布组合，后者锁指定官方/客户 commit，交付模型 example 和可重放 patch。`full` 任务在固定执行基线上完成约定优化、阶段 loss、扩 DP、容错和持续监测后按路线交付；主仓整合仅在约定目标包含时进行。独立阶段按自身目标验收，不强加扩容/长训。不得把最终目标当作中途换基线的理由。按 adapt 的基线规则记录例外/受影响回归。参考适用 HCU 脚本与现场方式，不机械照搬 NV 配方。读取原始证据的权限不等于允许发布数据或重启任意任务。
4. 写出可验收的目标和阶段计划，`flow-start` 挂接持久循环。用 `flow-board` 向用户提供中文 BOARD.md、要求与指导 GUIDANCE.md、提问与回答 QUESTIONS.md 的路径；技术判断需要的细节直接在 BOARD，完整团队和历史在 DETAILS.md。预算是停止盲目试错的边界；实际调整理由用 `flow-replan` 留痕，不能偷偷降低目标或延长循环。
5. 每个模型私有工作区保留 `task_plan.md`、`findings.md`、`progress.md`：分别记录当前计划、可追溯发现和实验/决策经过。它们补充看板与结构化 evidence，不代替程序门槛；跨环境/版本结论标明适用范围，仅经筛选的通用环境经验和模型最终优化总结进入工程 Wiki，完整过程留任务档案，见 `docs/knowledge-architecture.md`。

## 知识维护的阶段衔接

跨分支查证要同时留下登记分支、实际父锁和作业加载版本。若工具默认后端、恢复接口或命令路由改变，先回到对应阶段复核可用性和数值。把仅加载权重的重启单列为新基线，不能继承等价续训的验收结论。

新任务进入环境检查/模型适配前，由 `$hcu-train-check-and-adapt` 主动查询 HCU 大知识库中的镜像来源、版本配套及非 Python 工具，按项目 `docs/environment-discovery.md`“镜像与工具准备”确定执行环境和检查入口。主控将镜像构建/来源证据、实际身份、工具及缺口沿用到后续性能分析、诊断与扩节点；已有匹配记录可复用，环境变化时定向补查。

按 `docs/knowledge-architecture.md` 的“任务中的维护时机”执行：初期确认模型/环境/实际分支后检查相关官方资料，必要时调用 `$hcu-trainflow-wiki-skill-update` 定向更新；环境验收后筛选通用经验，优化阶段验收及任务最终完成前筛选最终总结、关键数据与 Cookbook 关联。独立阶段也执行适合自身范围的筛选，不凭分析报告制造最终优化结果。直接交付模式没有 flow 提醒，由负责阶段按同一规则收尾。

`flow-start` / `flow-next` 返回的 `knowledge_followup` 是非阻塞维护提示；它不会联网更新或写共享 Wiki。按提示的 disposition_key 在既有计划/看板记录检查、更新、延期理由或无适合收录的知识，恢复后复用处理记录；不随轮询反复刷新。关键事实缺失仍须在使用前查证，无关全库更新不挡当前任务。

适配开始时确认 NV 参考、验收范围和判据，HCU 跑通后优先验收约定的 NV 精度对照和适用的续训。主控用独立复核查验当前候选的 `baseline`，再推进正式优化。RL 同时检查固定回放、同权重训推打分和约定的在线更新证据。必需参考缺失或偏差未解决时，维持基线未通过，安排有界查证或补参考。方法见项目 `docs/practices/model-accuracy-diagnosis.md`。

数值偏差由对应阶段负责人按同一指南定位。看板保留首差、覆盖缺口及回归范围，沿用现有问题和复核。

工具和上游发布变更后，先复核实际消费者：容量估算的搜索余量与单方案余量、FP8 对计算/通信和内存估算的覆盖不同；Probe hook 需确认命中当前训练入口、PP/VP 分片及步数所有者；环境检查或控制器状态不能代替真实训练进展。由相应阶段按当前源码与证据处理，不把新文档版本当成现场已升级或已验证。

接管容错或收尾作业时，按项目 `docs/operations.md` 核对当前恢复负责人、容器受管身份、作业与 attempt 归属、成功分析封存及剩余故障预算。调度器完成态、环境检查、分析 session 和实际训练状态分别取证；异步库的复用/释放边界由优化阶段确认后交接。共享预算耗尽、旧 attempt 或分析接口失败时保留明确待办，不能以另一控制器再开一轮重试。

进入分析优化时，先由阶段 Skill 系统核对当前训练/推理引擎的原生优化项与有效配置，涵盖官方已合入、候选 PR 和 HCU 特有能力，与并行/显存同等评估。按瓶颈优先试适用机制；被底层能力阻塞的高价值选项接入实现迭代，补齐后返回配置与组合验证。不要求穷举选项、固定增加 Agent 或逐开关复核；接续时复用仍有效的处置记录。详细方法见项目 `skills/hcu-train-analyze-and-optimize/references/native-engine-tuning.md`。

## 每轮工作

反复执行 `flow-next TASK`，完成当前动作后继续，不在每个正常步骤后要求确认：

| action | 主控责任 |
| --- | --- |
| `work` / `repair` | 调用对应阶段 Skill，按同一假设推进有界实验和失败筛除；形成值得保留或交接的结果后再准备快照、报告、候选并 `flow-submit`，不逐条命令提交。缺证据先补齐，不能只改总结规避未通过的测试。 |
| `coordinate` | 按 `team-next` 处理可派发任务、活跃成员和返回结果；转送/回复消息，验收解锁依赖。不能把等待成员当任务完成，也不能绕过团队验收直接提交候选。 |
| `review` | 独立 reviewer 核对本次差异、受影响原件和未关闭问题，引用仍适用的历史审查；到指定边界再做全目标复核。具备委派授权时用独立 Agent/会话；否则用已配置 reviewer 或人类复核，不伪造独立身份。按契约 `flow-review`；真实失败记 `flow-review-failed`。 |
| `advance` | `flow-advance` 检查证据并推进；未变化的已审基线交接会返回 `review_reused: true`，直接沿用，不另请 reviewer 或重跑基线。其他候选仍须当前独立复核。 |
| `reconcile` | 先确认原作业/attempt/执行是否仍在运行，再凭证据核销不确定操作；不得盲目重跑。 |
| `human` | 读取新指导并回复，或提出真正需要人的问题。能独立完成的证据收集继续做；不绕过权限、数值问题、预算或专家介入边界。 |
| `completed` / `cancelled` | 给出自包含的结果、证据、未解决限制和交付位置；未满足请求不能自行宣告完成。 |

review 按 `docs/collaboration.md`“工作与审核的粒度”使用完整字段；一个候选可包含多次有界初筛，不逐次试参安排 RLCR。每隔配置轮次及扩容/长训/结束边界做全目标检查，不将全目标检查解释为全量重测。局部失败先按已有预算诊断/回退；持续数值退化、无收益平台期、反复工具失败再携最小证据包升级。非阻塞改进记 followup，不挡实际工作。

环境/模型/扩容出现可信性能差距时，主控按项目 `docs/environment-discovery.md` 第 6 节派发基本排查与有界尝试，不能接受只有差距表的“完成”报告。复核原件口径、链路/库版本和 HCU 知识/源码后，在已有授权与资源准入范围内自主推进可逆对照；核验正确性、生效路径、回归与回退。`environment-check` 的 `follow_up_required` 或 `performance_discrepancy` 进入当前 flow/经验记录；条件未知不是忽略理由，未解决保持 fail/incomplete。分析-only 或实际权限不足时保留待执行项，报告已排除项与具体所需权限，不能虚构实验或扩大站点改动范围。

自主调参前先确认现场已有启动命令和环境脚本，按原顺序核对 DTK 激活与现场配置在各 rank 的实际生效情况；用户提供完整配方时优先复现并列出与先前测试的差异。基本排查/有界尝试后仍有可信显著差距，按 `docs/collaboration.md` 的“问题升级与用户决定”形成简报，创建阻塞 `flow-question`、更新看板并向用户提出具体推荐和选择。等待答复时停止扩展同一调查及受影响的验收，不以“后续再查”交付了事；无关只读分析可继续。用户已经给出下一步决定时按该范围执行，不重复询问。

遇到 HCU 相关适配、性能或故障问题，先用 `$hcu-knowledge-search` 搜索大知识库（按工程、错误/符号、shape、gfx/DTK 和机制组合），再核对当前分支源码。已有适用证据可复用；不是每条命令重复搜，也不自动更新大知识库。

## 阶段分工

Torch 原生视频/VLA/世界模型训练沿用这三个阶段；由 optimize 按需加载 Torch 与通信专项，不增加独立 Skill。全流程先检查 HCU-Knowledge 的搜索 Skill、workspace 绑定及当前索引可用性；缺失按 docs/integrations.md 完成必需安装。三个阶段按实际 HCU 问题联查它，普通训练不触发大知识库更新。

- `$hcu-train-check-and-adapt`：环境验收、HCU 启动配方、全参容量预估与短跑校准、模型适配和初始基线。参考 HCU Train Sim 等工具核对真实卡数/显存及模型覆盖，能放下就优先全参，不够才缩 layer；缩维仍按授权。可仅检查环境。
- `$hcu-train-analyze-and-optimize`：可仅分析性能；先检查并调优引擎原生能力，与并行切分、微批/累积和显存联合取舍；缺依赖的高价值选项衔接实现，补齐后返回配置/组合验证；系统、融合、算子优化采用测量→假设→实施→验证→复核。累计 ≥90% 端到端热点集合中的非通信算子逐项建模；比较真实 shape 的独立测试。每轮局部正确性和 profiler-off 性能，稳定阶段才长窗口验 loss，始终对初始基线。复用 HCU Flash-Train/TE/Primus Turbo，通信按实际需求联动 RCCL/rocSHMEM/DeepEP/UCCL/UltraEP/MoonEP 等，必要时深入底层库隔离修改和重编，必要时调用三个 Hygon kernel Skill。
- `$hcu-train-scale-and-stability`：按本轮选定配置扩 DP 域、筛机扩容、单一恢复负责人、长训监测及故障诊断。完整模型目标须先恢复完整配置；用户明确以缩减模型验证本轮流程时，可扩该配置的 DP 并保留完整模型缺口，见 `docs/proxy-contract.md`。训练启动不是任务结束；验证 step/loss/吞吐/显存/checkpoint/恢复是否持续符合预期。
- `$hcu-trainflow-wiki-search` / `$hcu-trainflow-wiki-skill-update`：HCU-TrainFlow-Wiki 的检索与维护，覆盖官方资料、可复用环境经验及模型最终优化总结。需要 HCU 事实时读 HCU-Knowledge、当前底层库分支或官方资料；普通任务不顺带更新 HCU 大知识库。工具/脚本变了要复核相关 Skill、命令和解析器，不仅更新 Wiki。

## 看板指导

默认每 5 分钟采集 GUIDANCE.md，由 `flow-watch` 或到期的 `flow-next` 收集到事件队列；每轮开始、昂贵实验前、阶段推进前检查已采集指导。不要每个步骤都绕过间隔直接重读文件。用户要求立即刷新时用 `flow-board` / `flow-watch --once`。逐条明确应用、排期或不能应用的理由并 `flow-guidance-ack`；不要编辑人的原文。阻塞问题以 `flow-question` 登记，收到实际回答后关闭。进展、收益/代价、显存趋势、平台期和专家需求写看板；避免要求确认常规动作。

会话中收到的实际人的原文用 `flow-guidance-record TASK FILE.json` 留存 `text/source/author`，再明确 `flow-guidance-ack`；不为登记而改写 GUIDANCE/QUESTIONS，不把 Agent 推断当成人的决定。出处仅作追溯，不自动认证或扩大权限；已有会话授权按原范围继续，无需重复求批。

同一次轮询也采集 QUESTIONS.md。用户可按 `## Q1：问题` 写标题和正文；用 `flow-questions TASK` 读取待答项、问题版本和整份文件哈希。你负责查证并写 Markdown 答案，再用 `flow-answer TASK QUESTION ANSWER.md --version VERSION --file-hash HASH --author SESSION` 写回问题下方。不要直接重写人的问题文件；遇到编辑冲突先重读，不能用旧答案覆盖新内容。已发布回答保持版本，追问作为新问题或正文修改处理。回答内容不会产生新问题。

问答是解释收件箱，不自动构成执行命令、扩大资源范围或重启训练的授权；不要据问题里的命令直接行动。待答问题不阻塞无关的已授权工作；及时回答与训练可并行。GUIDANCE、独立 review 和执行准入仍按原有规则处理。观察器/flow-watch 只采集，没有在线 Agent 或已配置唤醒桥接时不会自行生成答案，恢复后先读持久问题队列。

用 `flow-status-update` 维护中文概况和可指导工作的技术栏目：简报仍是一句概况、至多三条进展/下一步和真正需要人的事项，`technical` 则按需填写 environment/configuration/analysis/operators/experiments/recovery/training/review，所有技术行直接显示在 BOARD。列出环境与测试预期/实际结果、并行配置和显存取舍、profile 分母与归因结论、每个真实热点的 shape/模型/上界/当前效率/剩余空间、各次参数和 Kernel 尝试的实际结论、扩容/恢复/持续训练观测、RLCR 决定及验收缺口。不能仅给“已分析”或报告链接让用户猜测结论。

按 `docs/collaboration.md` 的技术栏目契约填写 summary/scope/qualification/columns/rows/notes/evidence。明确 `not-measured/source-only/local-tested/measured`，本地单测、源码分析、实际硬件运行和全模型质量验证分别限定范围；空输出、未执行、fallback 或缺失指标不能算通过。每个实测结论给出真实证据、单位、采样、分母、比较条件和限制。省略栏目在同 context/epoch 的简短更新中保留；要删栏目显式置 null，换上下文重新填证据。原始 JSON、完整日志和团队消息仍在 DETAILS/私有证据中，技术简报不修改真实状态、不替代验收。

需要展示训练趋势时，使用项目 `scripts/render_training_dashboard.py` 从规范化日志生成私有单 attempt 图表；按 `docs/training-dashboard.md` 选择身份、记录原件哈希并保留历史输出。绘图只是观察，不能替代阶段质量、性能或容错验收；未采集的指标明确留空。

优化阶段推进前核对端到端 ≥90% 热点集合中的非通信算子优先级、上限/效率与逐项处置。初步融合后仍有显著空间，继续调用 Hygon 算子 Skill，必要时转 HIP；各项须有已达目标、近可达水平、无稳定收益或受阻原因的证据。未解决差距和覆盖缺口留在看板并汇报，不能因完成一种融合就关闭优化；详情见 optimize 的 `references/operator-ceiling-iteration.md`。独立容错工作可并行，不代替优化验收。

算子任务派发须带上实际选用的 HIP/Triton Skill 和冻结调用/profile，让负责人按其流程完成建模、诊断及迭代。验收须看到可复算的上限、当前效率和下一步依据；只有热点排序、采集产物或自动 Roofline 的未知项时，任务仍处于分析中。分工采集的结果由算子负责人汇合，避免主控自行简化成另一套流程。

## 工作区维护与观察交接

由主控在实验批次收尾、阶段交接、恢复核销或任务结束时维护；同阶段长训默认6小时间隔，与五分钟交互采集分开，不频繁扫目录。调用 `scripts/maintain_workspace.py ... tick --trigger ...`，默认 dry-run，已明确配置自动清理 policy 时加 `--enable-delete`。仅回收登记的过期可重建缓存，以及已停止使用、留存必要证据并显式退役的临时 checkpoint/调试大文件。基线、最佳/恢复点、原始证据、活跃/未知作业和 pin 继续保护。大写入前只查容量，低空间再处置；本地/远端各根单一负责人，不重复扫共享盘。触发、退役、保护和回执见 [维护与观察交接](references/maintenance.md)。

实际 TaskSpec context 改变时，沿该参考完成**独立观察 Store、事件 peer 和 sentinel**的交接，保留旧游标和证据；不能只换 parser state-dir 或删 watcher 状态。多节点分别核对所有必需 member 的身份、ready、心跳和退出回执；先核对固定引擎源码和真实日志中的进度输出节点（可能是 rank0、全局最后一个 rank 或专用 logger）；该节点的 iteration/loss 只代表该日志覆盖范围。主控离线期间仅由已部署守护继续监测，不能把轮询脚本视为自动运行 Agent。

## 多 Agent 拆解、交流与集成

默认由一个主控端到端执行。仅当出现输入明确、可独立验收、有实际收益且编辑/硬件范围独立的有界子任务，并已获宿主委派授权时才启动成员；不按阶段、算子数量或并发额度机械派人。耦合实现、共享设备测量和短小顺序步骤由主控处理。下述协议用于确实需要的并行工作，不是要求每次建立团队。

资源富余时可在多个独立、完整模型的最小可行 DP 实例上并行优化，先按项目 `docs/practices/capacity-and-parallel-experiments.md` 做容量与资源判断。各实例保持公共数值基线但隔离代码/端口/checkpoint/监测，按假设分工并及时互通结果；共享网络、CPU、存储或功率域无法隔离时串行测量。最后在共同参考实例复验候选组合。不要把独立实验副本与同一作业扩大 DP 混为一谈，也不因有空卡就机械增加 Agent。

1. 每个阶段依据真实证据动态拆任务，写出输入/输出与依赖图，不预设固定 Agent 名字、算子名单或数量。环境核对、配方阅读、系统分析可并行。先从模型调用/profile 得到算子热点，再按真实实现、shape/dtype/phase 拆分或合并，覆盖应评估的热点与未归因缺口。不同算子的详细分析和优化均可并行；本算子具备实施条件就可优化，不等所有算子分析结束。实施按独立文件/函数/机制划分，单个算子耦合的 kernel body 与 launch 配置由同一人负责。并发上限不是人数配额，新 profile 后重新判断优先级与分工。
   同一个模型实例的“热点同 shape 实测对照”与“上限分析/实现优化”可以并行，只依赖已冻结的调用契约；实测结果用于修正上限假设和优化取舍，不设置所有算子单测完成的全局屏障。实际测量仍遵守共享设备/网络隔离，相关成员双向交换 shape、数值约束、dispatch、拖慢原因和候选结果，最终由主控验证组合效果。
2. `team-plan` 登记 owner、scope、allowed_paths、checkout、mode、resources、depends_on、peers、预算和验收。共享 context 和固定证据，依赖报告须先验收。真正独立的 checkout/设备才用不同 ID；同一 GPU/网络测量域串行或确认隔离。完整算子优化任务宜用 `resource_scope: operation`，仅在实际测量时领取/释放资源租约；也可拆开发与测试任务。其他算子继续开发，有独立设备时可并行测量，不把所有算子优化强制串行。
3. 依据 `team-next` 逐个 `assignment-claim`，再在宿主允许的范围内用原生多 Agent 工具派发，并 `assignment-bind` 实际 session ID。交给成员当前 token、输入哈希、允许范围、输出契约与收件规则。没有可用/获授权委派能力就顺序处理并说明，不能伪造会话或把领取叫作启动。
4. 主动发现接口问题、相互影响或新瓶颈就 `agent-send` 留存，再用宿主消息工具提示已绑定会话。被动方每次恢复、实验/提交前读 `agent-inbox`，先 seen、处理后 handled；回答由提问方确认。相关成员可直接交流，重要阻塞和跨范围变更交主控。运行中投递依赖宿主能力，不能假定写入收件箱就会唤醒 Agent，也不要为每条消息重启会话。
5. 等回答占着并发名额时，先确认执行结束和停止修改，`assignment-yield` 释放占用，恢复重新领取。不能向依赖自己完成的下游提出阻塞问题。成员失败保留其他结果；旧 context/token、未知远端作业先核对，不能自动超时重发。
6. `assignment-return --token` 给出准确输入哈希、结论、原始证据、限制和跨域影响；主控/另一 reviewer 通过 `assignment-review` 验收才解锁下游。统一计算/通信的分母、内存生命周期和数值约束，挑选兼容方案。主控集成后再做局部回归、profiler-off 测量、阶段 loss 及独立整体复核；不能将几个分别有效的改动视为组合后必然有效。

同一私有工作区内，显式 checkout/resource ID 跨任务共享预约；无 assignment 的主控命令也不能绕过已领取的资源范围。context 重置后即使切回原配置，仍需 flow-replan 和新验收。晚到的上游阻塞要重新检查整条依赖链。必做任务取消按 team-next 的 replan_required 明确重规划替代，不能仅追加新任务便把旧义务算完成。

命令与 JSON 以 `docs/multi-agent.md` 为准。团队消息事件及时处理，不受人的五分钟文件采集周期限制。成果由所属阶段交付，无需再增加细碎的独立 Skill。

本地会话在线才有主控推理。`flow-watch` 只记文件变化，不会凭空启动 Agent；离线唤醒需已配置的本地 bridge/宿主服务。远端 watcher 和既有容错独立运行，本机恢复后重放事件、核对现场再续接。没有配置时如实说明接续方式，不能承诺全天自动接管。

## 跨阶段异常交接

异常可在任一阶段触发。环境/启动失败走环境检查与模型适配 Skill 的 `references/troubleshooting.md`；优化证据与数值异常走 optimize 的 `references/validation-diagnostics.md`；卡住、崩溃、泄漏、数值或恢复问题复用规模长稳 Skill 的 `references/diagnosis.md`。主控保留同一问题、context/attempt 和恢复 owner，按 HCU 知识库→在线 PR/官方资料→实际源码→有界验证补证，不新建互不相干的调查。基础排查仍受阻时给用户可决定的问题；不为一次故障机械派多个 Agent，修复返回受影响的验收门槛。

## 交付与边界

源码在独立开发 checkout 修改，需远端验证时同步固定快照，不能混用知识库缓存。成果由对应阶段负责，统一按项目 `docs/change-delivery.md` 核对基点/目标、实际 diff、上游等价实现、受影响验证、PR 和 CI 状态；外部 Cookbook 按其发布要求交付。本仓 Wiki 保留通用环境经验、模型最终优化总结和必要证据；完整日志、trace、数据和任务看板留在 workspace。整体 workflow 仍需真实 HCU 环境逐项验收，不把合成演示叫训练通过。

## 局部知识的使用与里程碑记录

开始任务或出现新问题、证据冲突、版本差异时，按需跨引擎 wiki-search 检索官方资料、可复用环境经验及模型最终总结；工作流方法按需读 docs/practices，已有实验用 experience-search 查本任务记录并核对 context、条件和 loss 状态。相同问题已有适用证据时直接引用，不在每个重要实验前重复检索。需要机制依据时调用 hcu-trainflow-wiki-search；本地不足必须主动搜线上 PR，再读完整讨论、最终 diff、固定源码、调用者和测试，不能只停在已有入口页。HCU-TrainFlow-Wiki 中的资料或经验发现版本漂移时，按需调用更新入口复核；HCU 大知识库不随本任务更新。

report 和 flow-advance 自动把原上下文与报告沉淀到私有 experience。到达环境验收、初始基线、重要候选、阶段 loss、扩容/恢复或结束里程碑后，确认写入成功；失败用 experience-sync 重放。按 docs/experience-knowledge.md 补充结构化解释记录，包括实际性能/显存口径、适用/失败条件和回退，不伪造测量，不把局部通过当成长训 loss 通过。只分析或诊断的任务同样记录已知与待验证项。 工程 Wiki 仅收录官方资料、跨项目可复用的通用环境经验，以及模型最终优化里程碑的总结和关键数据。按 docs/knowledge-architecture.md 筛选：环境经验进入 `knowledge/sites/`；完成当前优化阶段且数值验收清楚的最终总结才进入 `knowledge/experiments/`。临时排查、单次调参、逐算子中间报告和未定候选只留 workspace/看板，不因已测量就入库。必要证据采用仓内相对链接和清单，入库后从新 Store 验证可读可搜。

形成 Cookbook 最佳实践时，先关联基线/候选/验证经验 ID，再记录草稿、目标 PR、提交/合入/替代状态；外部 Cookbook 按目标仓要求审核；TrainFlow 自带 Wiki 保存符合收录规则的环境经验与模型最终总结；草稿、候选及完整过程留任务档案。该阶段负责自己成果的交付，不新增独立交付 Skill。
