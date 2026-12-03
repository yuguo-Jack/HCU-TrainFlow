# lite 日常维护闭环复核（2026-11-05 至 2026-11-06）

独立完成 HCU-Knowledge 0.6.2 / fb5d29e 的 lite 发布后，本仓修正 lite 长期维护契约：新来源继承发现优先、应用后复用完整已应用基线、固定树删除证明、稳定查询缓存、导航条件刷新，以及弱命中/最新 PR 联搜。共享 CLI 写入先验证实际工程和配置分支；应用暂存前检查来源登记仍匹配。六项 Skill、文档和依赖锁一起复核，未刷新上游事实或新增训练/硬件验证。

本地完整测试 1427 passed / 4 平台条件 skipped；最后集成边界 151 项通过，知识/覆盖/文档/阅读资源检查通过。既有包与六项 Skill 已同步，11 项必需 Skill 和三个受管依赖检查通过。实际提交、远端 CI 与分支状态见本轮私有发布回执 `.work/lite-review-20261105/publication.json`。下列内容保留历史日期和证据身份，不用旧阶段状态代替该回执。

# Implementation progress

> 本文件是按任务保留的历史记录；每段计数、版本、完成状态和限制仅对应当时的检查。现行用法见 README、AGENTS.md 与对应 Skill/docs，当前任务见 task_plan.md；不将旧安装或发布计划当作当前要求。

## 2026-11-05：两阶段维护的 TrainFlow 集成检查点

前置HCU-Knowledge v0.5.7 / c08470f7已独立交付，当前阶段没有再次更新大库。98篇作者页、54份工作流关联目标、三个阶段HCU方法、官方来源及许可已集成；24份当前正文/工作流回执通过原生review/apply，旧未决目录项完整继承，未深读17,003项仍保留。直接引用46项PR完成语义复核和当前公共原件的原生绑定。

新增TraceLens高级告警传播、受管依赖防回退保护及文档symlink跨固定commit重读target修复，均有独立review和真实回归。当前全仓1,343通过/4平台跳过；受影响工作流回执与选定本机安装已原生更新，11项必需Skill验证和同步/check为current，可选KernelWiki定制与独立知识库绑定保留。版本元数据准备为0.7.4，最终独立发布审阅、提交/main CI/tag/push及远端核验继续收尾。未新增训练或硬件验证。

最终无截断全24来源审计已实际结束：22Git/2web、870份登记Git源码、1,251份文档、20,780条PR，未知错误和输入漂移均0。可访问范围完成，精确19条SG/vLLM真实原生404仍保留快照及pending；原10,493项队列减少唯一10,474项，不改窗口或强造零缺口。四份完整固定Git路径补证已发布，原3000条API上限、null SHA、缺patch与diff_complete=false事实保留。所有历史失败/恢复及采集后的doc-only源码修复分别留证，不回填历史runtime指纹。

最终目录已原生生成。终检发现PR标题中的链接语法会形成嵌套链接，已仅修复catalog标签的方括号转义并保留原标题；旧实现精确回放失败，72项相关回归通过，维护回执与本机安装已原生更新。修复前f65索引/20次成功查询保留原件，修复后最终索引efa92f2b67444fbddb688b5256885d2fec8bcfda85229685e06878784d19b475共22,185页。20组真实问题默认混合检索全部命中并读取同generation完整当前正文，目标正文SHA与当前文件逐一相符；最终完整提交由GitHub Actions矩阵验证。

发布前最终独立review已完成，零阻断发现；后续仅提交、提交后安装检查、main实际CI与tag/远端验收。附带下载任务已取消，不执行桌面或下载操作。

## 2026-10-20：两阶段维护的 TrainFlow 阶段

前置 HCU-Knowledge v0.5.6 已提交推送并核验两远端；本阶段不再更新大库。24项官方来源的固定树、登记源码/官网正文、98页作者内容和受影响工作流已集成并独立复核。全树路径分类、46项直接引用PR内容回执及现存上游缺口均已保留，未读机制继续待审。

本阶段已通过1,312项CPU测试（4项平台跳过）和知识/文档/阅读路线/覆盖检查；完整安装、本机六项同步及11个必需Skill/绑定核对成功。最终10,736页、24来源知识校验无错误；新索引 f07ae184a6c1 的12组真实问题均读取完整当前正文，其中11组默认检索直达，1组按已文档化的作者页kind细化后直达。未执行训练或硬件实验，可选KernelWiki原有定制验证脚本保留。

PR原窗口发现及全部可访问条目/周期讨论采集已完成。达到GitHub REST配额时保存队列，按服务重置时间续接；已用当前状态样本比较GraphQL完整讨论/REST文件路线，分页不完整回到原采集器。配额等待期间的严格零REST首轮留存340条，原窗口和公共游标不变。最终22项Git来源的798份登记源码、1,218份选定文档与9,359条PR记录通过来源验收，46项已引用PR的当前原件/作者页哈希绑定通过；其他原件仍为source-reported，未读机制继续待审。

Swift历史PR #10260与vLLM历史PR #48358的认证PR/Issue两入口均返回404，最终又由原生采集器各实际重试一次。仅增加availability注释，保留原来源日期、正文、JSON与失败pending，未推进这两个来源的公共游标，不推断删除或制造新鲜内容。20项其余Git队列为空；所有来源的原发现分页均已结束。目录、新索引及最终证据检查已完成，交付版本为0.6.10；提交main与annotated v0.6.10的发布结果以远端refs核验为准。

## 2026-10-12: Check/adapt rename and optional KernelWiki verification

- Renamed stage Skill and updated runtime/UI/docs/maintenance routes; exercised migration from the previous entry, verified old installation removal only after replacement succeeded.
- Focused installation/routing regressions: 100 passed. Full CPU suite: 1234 passed, 4 platform skips. Wiki validator: 489 pages/25 sources, zero errors. Reading resources: 59 pages/78 reachable, zero issues. New Skill metadata validation passed.
- Actual pinned KernelWiki checkout, isolated installation, read-only installation check and warp-specialization query passed. Existing customized system KernelWiki was not overwritten. Built source distribution contains the renamed Skill and excludes the optional checkout.
- Full local setup succeeded with the existing HCU-Knowledge binding/current index reused: 11 required Skills verified, renamed entry installed and old name removed. No online knowledge update or live HCU training performed. Final local sync/check passed for the package, six workflow Skills and all 11 required Skills; reviewed tree is ready for Git publication.


- Preserved original approved planning privately before preparing public documentation.
- Resolved 10 public upstreams to immutable commits and acquired 145 selected files; acquisition is distinct from content review.
- Implemented transactional tasks/evidence/fencing, explicit command plans, immutable selected-source snapshots, health coverage, overlap-aware operator assessment, stage loss gates, durable watcher and replayable inbox, staged Wiki refresh/PR reviews and workflow impact checks.
- First local regression run: 39 passed, one Windows SQLite rename failure. Fixed by explicitly closing connections before immutable-index publication.
- Corrected crash boundary: watcher cursor, observations and incidents commit in one transaction; heartbeat is derived.
- Public Wiki, five Skills, packaging/docs and end-to-end publication review remain in progress.

- Public Wiki now contains 31 topical pages plus index, with 20 upstream repositories and 178 acquired fixed-source files. Deepest coverage is Megatron plus representative ecosystem mechanisms; other engines explicitly retain entry-guide scope.
- Five Skills validated with the Skill creator validator.
- 51 local regression tests passed; installed CLI demo and separate wheel-import demo passed.
- Live GitHub refresh verified TraceLens registered paths. Live PR collector retrieved Megatron-LM #7942 including five independent reviews and both changed files; its fusion/precision lesson is now an authored case.
- Public file and local Markdown link scan found no internal address, credential pattern or broken local link.

- Final pre-publication local validation: 52 tests passed; 32 Wiki pages (31 topics + index), source/maintenance integrity passed, five Skill validations passed. Source bundle integrity and resource ownership under unresolved execution are covered.
- Repository relocation now creates a new Wiki index generation so search results cannot retain obsolete absolute paths.

## v0.1.0 release verification

- Final local suite: 55 tests passed. Added stale-event dispatch rejection and cross-task resource serialization checks during release review.
- Public GitHub repository created under yuguo-Jack; initial Windows/Linux × Python 3.10/3.12 matrix completed successfully. Final release commit is validated by the same workflow.
- CLI editable install, wheel build/import demo, source locks, five Skills, local Markdown links and public file boundary reviewed.
- Source/field limitations and the next real HCU pilot are documented in docs/capabilities.md. No real HCU benchmark, training deployment or notification service was claimed or performed.

## HCU launch recipe guidance correction

- Updated prepare to prefer applicable HCU model scripts and the actual deployment, preserve user patches, trace sourced configuration and launch wrappers, and compare official model/training semantics.
- Aligned project instructions, general workflow, three Megatron pages, profiling guidance and workflow maintenance; recorded launch source/version, effective configuration and adjustment rationale as adaptation evidence.
- Validation passed: 32 Wiki pages / 20 sources with no integrity errors; all three changed Skills passed the Skill validator; Git whitespace review passed. This is a guidance change, without new runtime behavior or HCU execution claims.

## v0.2.0 training libraries and integrations

- Authored 14 independent TE/cuDNN Frontend pages with source maps, build/run/test guidance, numerical and storage contracts, attention, fusion cases, tutorials and update routes. Wiki totals: 46 pages, 21 Git sources and 2 website groups.
- Read selected pinned source and repository tutorials; acquired all 16 registered official HTML pages. Code and website fingerprints remain distinct; no NVIDIA tutorial or model loss was executed on HCU.
- Integrated TraceLens report APIs with private tables/logs and pinned provenance. Real local tool invocation produced 10 tables from the compressed single-rank synthetic fixture and 5 tables from synthetic two-rank collectives. No hardware/throughput claim follows from these fixtures.
- Verified a fresh checkout of both public dependencies using the bootstrap implementation; TraceLens uses sparse acquisition. Verified optional private repository Git access without copying its materials into this project.
- Verified full eight-Skill installation into a temporary directory and protection of modified existing Skills. Five workflow Skills pass schema validation; real questions find the intended new Wiki pages and all local Markdown links resolve.
- Built wheel and source distribution with system Python; archive inspection confirms private workspaces and thirdparty checkout contents are absent. Public manifest and installation scripts are included in the source distribution.
- Final local validation: 72 tests passed, 46 Wiki pages / 23 sources have no integrity errors, public file scan and Git whitespace review passed. Package metadata and documentation now declare 0.2.0.

## v0.2.1 TraceLens fork integration

- Published public fork commit e4e891de60d3ac3cff3046a58e5852d0814b3dc6 on `hcu`, based on AMD upstream c5da90ee7d59e49bf75e8602f0211da1f6dcd8b3. All upstream analysis modules and native entrypoints remain available.
- Locally passed 15 portability tests covering all 13 native CLI help entrypoints and two CSV integer-bound cases, 41 existing deterministic report tests, and 7 existing architecture-resolution tests. The same selected tests pass on Windows/Linux with Python 3.10/3.12 in fork CI.
- Migrated this machine's clean upstream dependency checkout using the explicit migration command, preserved the upstream remote, reinstalled the pinned fork and generated 10 single-rank tables plus 5 two-rank collective tables from synthetic fixtures.
- TrainFlow validation: 77 tests passed, including preservation of dirty/unknown/conflicting migration states; 46 Wiki pages and 24 registered sources have no integrity errors. Both upstream and fork now participate in workflow maintenance.
- Real HCU graph attribution, custom collective classification, hardware performance models and replay remain deployment-validation work; no full upstream GPU/JAX/Origami suite or real training result is claimed.

## 2026-10-09 collaborative workflow follow-up

Inspected clean local checkout, project rules and current interfaces; read planning-with-files and skill-creator. Work is development-only: no release/tag. Planned names: hcu-trainflow entry, hcu-train-adapt, hcu-train-optimize, hcu-train-fault-tolerance, plus existing Wiki search/update. Reference-only source checkouts stay under ignored .private.

Reference retrieval note: older .private/sources directories are source snapshots, not independent Git checkouts; attempted git -C fetch resolved the TrainFlow root (read-only fetch only). Created explicit ignored .private/reference Git checkouts for current comparison instead. A referenced rlar.py path was a package; corrected inspection to rlar/__init__.py.


- Implemented durable goal/candidate/reviewer rounds, explicit correction/blocked decisions, current evidence checks, stage and iteration gates, bounded failures/plateaus, and manual-transition protection. Independent reviewer identity remains a runtime responsibility; no actual second model or GPU result is claimed by the synthetic fixture.
- Added generated BOARD.md, preserved GUIDANCE.md, revision events and responses, blocking/advisory questions, polling and existing inbox integration. No persistent monitor service was deployed by this task.
- Added hcu-trainflow and renamed stage Skills to adapt/optimize/fault-tolerance. Installer migrates old names with preserved backups outside Skill discovery; six workflow Skills are installed locally, matching checkout bytes. Existing Hygon kernel Skill installations were not replaced.
- Updated workflow-first README, architecture/contracts/operations, source-maintenance links, CLI, unreleased changelog and package metadata to 0.3.0.dev0. Local editable installation reports the same version.
- Validation: 100 full-suite tests passed; 22 focused flow tests passed again after final contract/error-handling review. All six Skills validate; all 46 Wiki pages and 24 source registrations validate; authored local Markdown links resolve. CLI collaboration demonstration completed with explicitly scripted CPU-only evidence and a retained board. Existing real-site/multi-Agent/notification validation gaps remain explicit. No release or new tag was created.


Started the approved project-description/five-minute guidance/multi-Agent coordination follow-up. No real training environment or background service is being deployed. Using the existing planning-with-files and skill-creator workflow; prior checkout is clean.

## Agent coordination and five-minute guidance follow-up

- Applied the agreed agentic workflow description to README, package metadata and GitHub About (authenticated account verified as yuguo-Jack). Version remains 0.3.0.dev0; no release/tag requested or created.
- Implemented DAG work plans, atomic bounded claims, actual session mapping, immutable accepted-input hashes, result review, quiescent yield/cancel and durable peer messages with explicit receipts. Integrated incomplete-team gates and stale-candidate invalidation with the existing flow loop.
- Enabled independent assignment command execution while preserving task/assignment budgets and uncertainty checks. Shared GPU measurement remains fenced; operation-scoped resources let different operator Agents continue development concurrently without reserving GPU for their whole task.
- Guidance collection defaults to 300 seconds; normal flow operations share the collection timestamp, and explicit refresh remains immediate. Task board includes assignments, dependencies, sessions, results and peer exchanges.
- Updated coordinator/three stage Skills with concrete parallelization, direct peer interaction and operator optimization guidance. Reviewed Multica alongside the prior Hyperloom/Humanize/BBuf evidence. The local protocol demo now includes two scripted lanes, question/answer/acknowledgement and result acceptance before the full review loop.
- Validation: 127 tests passed, including 26 team/parallel/message/resource tests; 46 Wiki pages and 24 sources validate; six Skills validate and installed copies match repository bytes; local Markdown links and Git whitespace pass. Private/cache paths remain excluded from candidate tracked files. System Python editable metadata remains 0.3.0.dev0.
- Real model-provider launch, native runtime message delivery and HCU hardware behavior remain deployment validation work. Only the synthetic protocol was executed; no background watcher, production training, release or tag was started.

- Follow-up clarification: operator Agent names/counts are generated from actual model/profile evidence, with no fixed roster. Updated coordinator/optimization Skills, README, project rules and the diagram to permit independent per-operator analysis-to-optimization progress while other operators are still being analyzed. The generic scheduler already supports arbitrary assignment identities and per-task dependencies; no operator enumeration or new runtime restriction was introduced.

## 2026-10-09 Wiki completion

Implemented scoped PR search, pinned code reading, public PR source pages, complete tree inventory, bounded resumable PR refresh and content/workflow review separation. Added private experience storage/search/replay, metric/loss and cookbook provenance contracts and automatic report/flow milestones. Existing 127 tests and 9 new focused tests pass so far; broader review pending. Official source inventory acquisition in progress.

- Completed public upstream acquisition: 22 full inventories, 388 repository documents and 24 selected PR source pages with all discussion types. Expanded eight engine guides plus Bridge/Energon and Megatron engineering map; added paged-stash launch and DeepSpeed offload lifecycle cases. These are selected-source readings, not hardware validation. Canonical names and license notices retained.
- Functional review fixed mixed upstream newline hashes, persistent untriaged tree changes, same-repository page review, changed PR discussion review, missing document regeneration, source-type ranking and private milestone idempotency. Real PR search reached unretained PRs and fork-head source; an Energon raw-host failure was exposed and recovered through the fixed-SHA content API. Local tests currently 142 passed; final regression includes additional PR-impact tests.

- Final pre-publication checks: 144 tests passed; 484 Wiki pages / 24 registered sources validated with no errors; authored relative links and changed-file secret patterns passed. Live query returned unretained Megatron PR #7992 with correct open state and pagination; #7897 discussions and exact fork-head source read successfully. Source partial failures remain visible and pinned API fallback recovers raw-host failures. Six local Skills and development package metadata are being synchronized before push; no release or tag for TrainFlow.

- Final extensions: automatic source catalog, explicit historical/pending document state, PR discussion-to-author-page review receipts, and inventory failure dependency handling. Full regression 145 tests passed; 485 pages / 24 sources validate. Installed all six Skills, confirmed source and installed package version 0.4.0.dev0. Public-source corpus ~30 MiB; no task data, private workspace or credentials staged.

- Commit 844f791 contains the reviewed Wiki/experience work. A final whitespace pass normalized generated directory-page endings without changing content hashes. Authenticated GitHub account verified as yuguo-Jack; origin was up to date before commit. Publication uses main only, with no TrainFlow tag/release.


## 2026-10-09: overall review before real HCU integration

- Reproduced and fixed monitoring retention/rotation, execution reconciliation budgets, global assignment reservations, context reset/late dependency evidence, false PASS coverage, stale Wiki review/index scope and concurrent experience persistence. Cross-review additionally caught source-citation removal and full-page read generation binding.
- Final system Python regression: **206 passed in 22.49 s**; validator **485 pages / 24 sources / no errors**. Both synthetic workflow demos run through regression tests.
- Authored documentation/Skill relative links and Python syntax checks passed; tracked private/cache paths absent; git diff whitespace check passed.
- Fixed TraceLens and kernel-Skill checkouts are clean and ready. System installed version remains **0.4.0.dev0**; all six installed workflow/Wiki Skills byte-match their repository copies.
- No live training, remote recovery, external notification or HCU-Knowledge update performed. Public repository has no site data. Real environment onboarding can now validate command adapters, HCU traces/numerics, distributed recovery and Agent wake-up.
- Commit/push development fixes using yuguo-Jack; retain no new tag/release. Remote publication/CI status is checked after committing.


## 2026-10-09: parallel mapping before kernel optimization

- Added an early parallel-layout/memory-budget assessment to optimize and coordinator Skills; linked the workflow to the Megatron parallelism topic and retained official parallelism, Bridge performance and memory-estimator tutorials.
- Compare actual HCU topology, TP/PP/DP/CP/EP/SP, microbatch/accumulation, recomputation and state sharding against worst-rank peak/headroom and measured throughput. Preserve model/global-batch/token/precision/optimizer semantics; refresh process groups and shapes after layout changes; stage loss cadence is unchanged.
- Documentation-only change: knowledge validator passed 485 pages/24 sources; changed links, Skill metadata, numbered flow and whitespace checked. Changed Skills installed with backups. No training or HCU-Knowledge update.

## 2026-10-09: detailed workflow diagrams

- Added docs/workflow-map.md: ten editable Mermaid diagrams covering the overall task, adaptation, parallel-layout/memory tuning, fusion and hotspot bounds, local/stage validation, review, dynamic Agent collaboration, remote execution, long-training recovery and the knowledge lifecycle. Added exact full-mode gate/source mapping and linked from README/architecture.
- Rendered all ten diagrams with Mermaid 11.12.0 and inspected overview/optimization/monitoring views using Playwright. A local offline HTML preview with embedded SVGs and original-size controls is retained under ignored .work/workflow-map; diagrams remain editable in the tracked Markdown.
- Verified local links and all seven core.GATES report sets; knowledge validation passed 485 pages/24 sources. No runtime logic or Skill changes, so no additional training/runtime tests. Version remains 0.4.0.dev0; no HCU-Knowledge update, tag or release.

## 2026-10-09: homepage alignment

- Gave the README overview its own section; made the failed stage-validation loop, full-model minimum-DP validation and completion/handoff condition explicit. Summarized parallel-layout/memory tradeoffs and linked the ten detailed diagrams.
- Added concise official/private/HCU knowledge roles, online PR-to-source fallback, local Wiki maintenance and private experience boundaries. Kept the development version and site-validation status unchanged; no runtime or Skill changes.

## 2026-10-09: illustrated README overview

- Used built-in imagegen to create a navy/cyan technical workflow illustration. Refined parallel-task presentation, the separate pass/retry branches and text readability; selected the final shorter-copy image after visual inspection.
- Stored the PNG and final generation prompt under docs/assets; README links to the full-size image. The editable ten-diagram workflow map remains the detailed technical source. No runtime, Skill, version, release or HCU-Knowledge changes.
- Verified the 1536×1024 PNG, README/prompt links and Git whitespace; knowledge validation passed 485 pages/24 sources with no errors. Only the selected final image is included in Git.

## 2026-10-09: white overview and workflow comparison

- Restyled the README overview with built-in imagegen using the supplied picture only for white/pastel/line-art appearance. Preserved TrainFlow's own stages and wording; refined the continuous quality-pass connector into scaling. Replaced the asset and updated its prompt and README reading links; the dark version remains in Git history.
- Compared visible reference-flow capabilities with current TrainFlow Skills/source and recorded the evidence limits and concrete gaps in findings.md. No capabilities from the reference diagram were silently added or claimed implemented; no private reference image was added to the repository.
- Validation: final PNG decoded successfully, README/prompt links and whitespace passed, knowledge validator passed 485 pages/24 sources. Version remains 0.4.0.dev0; no runtime/Skill changes or release/tag.

## Torch training / communication / installation follow-up

Confirmed access to the supplied reference repository; read framework and communication workflows. Added training-specific conditional references and started full installation changes. Full HCU-Knowledge setup must include local index readiness and workspace-bound search/update Skills. No source refresh of the domain KB is authorized as a side effect.

Validation: full dependency/Python/index/11-Skill setup succeeded against the existing independent HCU-Knowledge checkout, with all 77,358 evidence objects and 32,269 derivatives checked. A second run exercised the current-index reuse path and synchronized the system Skills without rehashing historical data. Knowledge repository tracked files remain clean; no source update or extra clone. Six TrainFlow Skills validated; relative links resolve; all 12 Mermaid diagrams render without parser errors. README image regenerated and visually checked. Public/private files and Git diff reviewed; no release/tag.

Final regression: 218 tests passed; knowledge validator checked 485 pages / 24 sources with no errors. Current-index reuse and installed Skill bindings verified; generated browser artifacts are ignored.

## Real environment integration in progress

Implemented and locally tested occupancy admission, SSH hop contracts, dimensional-proxy authorization, HIP trace attribution, batching/source-link integrity and training log/lifecycle observation. Actual fixed source transfer and bounded device/component diagnostics have run; full environment, model baseline, multi-rank optimization and long-run recovery remain open. Parser/tool issues and model initialization defects are retained with private evidence. No public site data, domain-knowledge update, release or completed-training claim.

## Real-environment workflow qualification checkpoint

- Generalized fresh device/process admission, nested SSH execution, immutable source transfer including nested Git modes, multi-node command receipts and uncertain-execution reconciliation. A dangling child Git marker and Windows path-case ambiguity are rejected before incorrect source metadata can propagate.
- Added real training-log adapters, scoped observer lifecycles, all-member health aggregation, context handoff, versioned file Q&A, reusable private reference data, conservative cache maintenance and offline training curves with original-byte provenance.
- TraceLens fork changes were independently reviewed and pinned after processing actual compressed, multi-rank HCU traces. Shape attribution, denominator coverage, missing groups and conditional operator bounds remain explicit.
- Actual bounded training, optimization and stage-loss records are retained privately; collector pause/recovery demonstrates monitoring behavior, not recovery of a failed training job. Main-branch model integration has separate qualification and a retained checkpoint failure; full numerical/production gates are not marked passed.
- Final local regression: **844 passed in 85.74 s** using system Python; knowledge validation: **485 pages / 24 sources / no errors**. Independent source-transfer checks passed; new chart tests include extreme finite numbers, missing values and raw-log byte verification. Public changed/new files were checked for private site identifiers and credentials; no matches. Final independent review and publication verification follow.

- Clean GitHub CI exposed fixture assumptions hidden by the development machine: workflow-only replacement tests were invoking full installation with local thirdparty dependencies, and Linux observer mocks omitted the unlock constant. Scoped the lifecycle tests to explicit workflow refresh and completed the lock mock; full required-dependency setup remains covered separately and unchanged. Local success and CI success are recorded separately.

## Checkpoint IPC and concurrent evidence follow-up

- Replaced CAS overwrite publication with atomic no-clobber publication and verified-content reuse; bounded only Windows sharing conflicts. Added deterministic racing writers/readers, corrupt object, fsync/I/O and unsupported-filesystem regression cases. Mutable file publication remains separate.
- Added explicit Linux checkpoint TMPDIR preflight with actual AF_UNIX and spawn Manager queue roundtrips, exact-path evidence and bounded own-process cleanup. Actual target-container short/oversized path tests succeeded/failed as expected without fallback; platform limitations remain explicit.
- Local full regression: **875 passed, 4 Linux-specific tests skipped on Windows**, 58.74 seconds. Knowledge validator: **485 pages / 24 sources / no errors**. Cross-platform CI remains a separate result; matrix now completes all combinations even if one fails.

## Performance discrepancy workflow review

- Added explicit unresolved performance discrepancies, typed/evidence-linked validation, follow-up classification and a common reference-to-controlled-trial procedure. Synchronized the coordinator and all three phase Skills with that procedure; analysis-only and occupied-resource boundaries remain explicit.
- Independent root review and full local regression: **905 passed, 4 platform-specific skips**, 59.03 seconds. Knowledge validator: **485 pages / 24 sources / no errors**. Private hardware experiments and publication are recorded separately; no site measurements or identifiers are included here.

- Root reviewed the complete public diff and synced the four changed managed Skills (the two Wiki Skills were already current). The private A/B/A executed with native correctness and per-rank shutdown evidence; reference comparability and shared-network uncertainty remain explicit. Further site analysis stays in the private workspace.


## 2026-10-10：跨任务站点知识归属修正

- 按用户明确要求将真实站点配置、通信配方、三轮测量和关键证据放入 knowledge/sites，随本仓提交；不建独立共享私有 Store，不沿用外部 Cookbook 的无数据限制。
- 新增通用 practices、知识归属说明；六个 Skill、README、贡献/安装文档同步，已安装到本机 Skill 目录。
- 新任务 Store 实测4条跨引擎查询均能找到站点，读取正文无需原任务。62份声明证据、491页/24来源校验通过。
- 独立 reviewer 找到并已复核关闭旧发布规则、站点目录/相对路径符号链接漏检、源码机制依据仅在旧workspace三项问题。
- 全套本地961通过/4平台跳过；之后新增符号链接回归并单独9通过。硬件实测与本地协议测试范围分别保留，整体训练与真实自动恢复仍未完成，不发布release。


## 2026-10-10：全参容量预估与多实例优化

用户补充：先用 HCU Train Sim 等判断完整模型可行性，卡足优先全参，卡不足才缩 layer；资源富余时独立完整模型实例并行优化，明确分工和及时交流。已核对公开模拟器 b7d8e6f3（CLI/adapter/模板），并修正 proxy/adapt 的旧“优先缩层”措辞；协同协议沿用现有 team/lease/inbox，新增实践、更新阶段 Skill 和可编辑流程图。预测不作为硬件或全模型验证，当前 Kimi K3 模拟覆盖仍需核实，实际实验继续。


## 2026-10-10：HCU底层工程联动

按用户要求将HCU Primus Turbo、UCCL、UltraEP、MoonEP纳入按瓶颈选择/复用/修改重编/分层验证/目标PR的链路。已检索HCU-Knowledge保留报告，明确通用与专项分支和接口边界；HCU问题先查询大知识库，同问题已取回证据可复用，不触发大库更新。训练引擎与容错项目不扩名单。

- 本轮容量/联动/模型案例独立只读复核完成：源锁10文件与24份案例原件及解压哈希吻合；修正一处启动审计字段的原件指针。495页/25来源校验零错误；9项证据校验测试通过；12张Mermaid图实际渲染零错误。新Store三类查询均找到正确实践/模型入口。Skills已同步本机，实际训练与恢复资格另行验收。


## 2026-10-10：知识筛选、通用方法与 Skill 改名

按最新要求移出未定模型试验与中间报告，72份材料逐字节校验后保留任务档案；共享站点配方及原件保留。方法文档移 docs/practices，修复关联路径和维护表。六个 Skill 的入库边界统一，更新入口改 hcu-engine-wiki-skill-update，本机同步并备份旧入口。独立复核发现并修正两组旧入库/搜索指引；实际新旧 Store 检索均保留站点命中、移出模型中间页。完整本地套件963通过/4跳过；改名后针对安装/迁移/集成/知识检查46通过，489页/25来源校验零错误。真实模型算子验证及后续阶段质量保留任务状态，不宣称全部工作流已验收。


## 2026-10-10 硬件建模交接与算子阶段复核

- 两节点16卡只读属性与管理工具复核，统一硬件基线；产品标签冲突、旧测量执行映射缺口明确保留。
- 非Adam高贡献模型8项CPU检查通过，主控接受分析阶段；每项工作量、条件效率、余量与下一动作已更新看板。完整优化没有据此关闭。
- baseline初版→HIP优化、现有Triton→Triton优化的交接与负责人验收已写通用Skill；本机三项变更Skill已同步。
- 真实CM恢复密封日志经现有解析/绘图得到3张图、9步记录，历史离线视图不进入实时监控。
- 站点硬件知识及精选6原件随公共工程；全新Store可搜读；独立review唯一来源过度断言已修正。72项相关测试和490页/25来源校验通过，无release。
# Integrated review, 2026-10-10

- Final integrated acceptance: **1054 passed, 4 platform-specific skips**, 68.69 seconds with system Python. Wiki: **490 pages / 25 sources / zero errors**; 50 README/docs/Skill Markdown files have no missing local file links. Both synthetic demos complete within their stated CPU-only scope. Actual 0.4.0.dev1 sdist retains **68/68** declared originals, workflow image, knowledge notices and source licenses; extracted knowledge validation passes.
- Independent integrated reviewer reproduced then verified fixes for legacy quality advancement and dispatch context/epoch races; no remaining reproduced blockers. Retained-input numerical gate has direct Store and full flow-review/advance regression coverage, including historical evidence compatibility. No further real-environment tuning was performed.
- Refreshed system editable metadata to **0.4.0.dev1**, synchronized all six workflow/Wiki Skills with backups and project bindings, and verified a second installation is unchanged. All six Skills pass validation. Existing kernel/knowledge Skills and the large knowledge repository were preserved; their dependency readiness was checked earlier.
- Publication target: main plus annotated **v0.4.0-dev.1**, explicitly requested by the user; no GitHub Release. Commit/tag refs provide the final publication receipt after local verification.

- All six revised Skills pass skill-creator validation with system Python UTF-8 mode (the external validator's default Windows GBK decoding failed; no skill content was changed to work around it). Fresh temporary Skill install carries project bindings. Fresh Store Wiki search resolves GPU_MAX_HW_QUEUES with official and site context; dependency status confirms all three pinned/external checkouts are ready and clean. No HCU-Knowledge update, live training or remote mutations were performed.
- Origin fetch succeeded; no upstream commits beyond the starting HEAD. Selected 0.4.0.dev1 / v0.4.0-dev.1 as an explicitly requested development milestone, without a GitHub Release. Installed editable-package metadata will be refreshed together with managed Skills after final validation.

- Added the common takeover/phase/evidence-reuse playbook and connected it to coordinator and docs. Clarified standalone environment/diagnose/optimize scope, stage A/B initial-state and recipe contracts, installation binding discovery, and existing physical qualification limits. Focused numerical/flow/proxy regressions: 90 passed before the additional identity checks; full validation follows integration.

- Read current project instructions, coordinator Skill, skill-creator and file-planning instructions; session catchup reported no additional context. Inventoried source, docs, tests and six Skills. Started independent workflow and runtime audits without remote execution.

## 2026-10-10：0.5.0 文档与版本发布准备

- 完成工程介绍、README 入口、白底科技风主页图以及 12 张 Mermaid 的衔接更新；独立复核发现的范围和部署表述已修正。
- 系统 Python 全量回归：1054 passed、4 platform-specific skips（71.54s）。Wiki：490 pages / 25 sources / zero errors。
- Playwright + Mermaid 11.12.0 实际渲染 12 图，零解析错误，并检查优化及验收图截图；文档检查覆盖 33 份 Markdown、199 个本地链接，零失效文件链接。
- 实际构建 0.5.0 sdist，确认新增介绍、流程图、PNG、提示文件逐字节保留；68/68 声明原件哈希一致，私有 workspace 和第三方 checkout 未入包。检查脚本兼容 Windows PKG-INFO 的 CRLF。
- 源码版本、CLI 与本机 editable-package metadata 均为 0.5.0。远端 origin/main 没有新增提交，v0.5.0 tag 尚不存在；待本轮提交后推送并核对 main/tag refs。不创建 GitHub Release。
- 没有运行新的硬件实验、更新 HCU-Knowledge 或修改其他任务的运行现场。

## 2026-10-10：README 与升级同步验收

完成 README、集成说明、安装器和更新 Skill 的对应修订。安装/重命名/绑定/依赖相关 60 项测试通过；新增覆盖复制失败、校验失败保留原件、成功仅清理本次备份、拒绝目录外清理。Wiki 校验 490 页/25 来源/0错误。更新 Skill 源文件及已安装副本通过 quick_validate；实际同步六个工作流入口后，本次临时备份已清理，再次安装全部 already current，历史备份文件数仍为87，本机无旧名称入口。没有执行知识刷新、远端任务或其他依赖升级。

## 2026-10-10：阶段命名与故障诊断补强

- 两个阶段入口改为 hcu-train-check-and-adapt、hcu-train-scale-and-stability；六 Skill 总体分工、CLI mode/state 和历史任务格式不变。
- 新增按症状诊断、知识/源码查证、适配失败分流和优化异常交接四份引用指南；主控、更新 Skill、README、介绍/流程图和 maintenance targets 同步。
- 62 项安装/完整配置/集成相关测试通过；6 个 Skill quick_validate 通过；490 页/25 来源 Wiki 校验无错误；228 个本地 Markdown 引用无断链。
- 独立前向复核完成：通信超时/主机OOM/旧观察身份、显存增长/动态输入/空报告两组模拟场景均能形成正确的有界下一行动，没有发现误导或断链；不构成真实故障验证。
- 本机六个 Skill 同步完成，目录绑定与逐文件哈希核对一致；旧 adapt/fault-tolerance 入口已清理，本次临时备份验证后清理，历史备份未动。
- 提交目标 main，沿用 0.5.0 版本和既有 tag；推送回执在会话中核对，不发布新 tag。


## 2026-10-10 — 0.5.1 方法复核与验证

- 完成参考工程源码、HCU知识及现有三个阶段对照，已落地通用决策方法、诊断与维护入口；无实际训练、GPU采集、故障注入和HCU大库更新。
- Python全套测试：1081 passed, 4 skipped（70.07s）；本地平台受限用例继续保留skip。上限/归因定向回归80 passed。
- Wiki校验490页/25来源/0错误；六项Skill UTF-8 quick_validate通过；本地Markdown链接检查357条无失效（新增最终导航在发布前再检查）；新方法Mermaid语法通过。
- 初次Skill验证受Windows默认GBK影响失败，显式python -X utf8重验通过；没有修改系统验证器。
- 独立场景检验完成，无新增可行动问题；旧安装Skill与HEAD归一换行比对无独立修改，已通过仓内安装器更新六项工作流Skill，三个算子和两个大库Skill保留原绑定。
- 版本统一0.5.1；准备提交main及annotated v0.5.1，不创建GitHub Release。现场能力声明保持原验证范围。

- 发布前最终核对：359条本地链接无失效；六项已安装Skill内容/绑定一致；系统Python包与源码均0.5.1；HCU-Knowledge工作树干净；origin/main无外部新增提交，v0.5.1尚不存在。四项skip为Linux专用AF_UNIX/spawn现场测试。本轮发布目标为main与annotated v0.5.1，实际远端以Git回执为准。


## 2026-10-11：阅读导航与本机维护同步

- 完成分析与优化 Skill 更名、各文档/维护关联/元数据引用和安装迁移。
- 新增分层与模式阅读导航、资源可达性检查；更新主控和五个独立入口及其工作区说明。
- 新增本机包/六 Skill 同步及只读校验，安装失败保留明确阶段；完整安装/CI 检查本地阅读资源。
- 全量回归 1094 passed / 4 skipped（Windows 不支持的 Linux 路径）；之后新增完整安装资源阻断用例，定向 39 passed。490 页/25 来源 Wiki 与六 Skill 结构校验通过。
- 本机已实际同步包和六 Skill，旧优化目录清理；同步后只读校验通过。最后文档细化后再次同步并提交推送。

## 2026-10-11：入口、独立交付与整体契约复核

- 复现旧 Skill 动态路由，添加真实 CLI/临时安装场景后修复；交付-only 复用三阶段交付职责和共用文档，独立只读走查通过。
- 1 个独立审查任务复现监控时钟与完整安装相对路径两处边界，主控修复并加回归；旧监控状态迁移纳入检查。
- 定向回归 155 passed；知识校验 490 页/25 源无错误；阅读资源 58 个检查页/75 个可达页无问题。
- PowerShell 下 rg 不展开传入的路径通配符，个别初查命令失败；改用目录与 --glob/明确文件继续，未改数据。
- 全量回归 1109 passed / 4 skipped（Windows 不支持的 Linux 专用场景）；两套 CLI 合成演示完成；六 Skill 格式和阅读资源校验通过。
- 系统 Python 可编辑包及六个本机 Skill 已同步到当前工程，再以独立 --check 核验版本、内容和绑定，全部 current；独立监控复现重跑已转为 completion-unverified，不再派生 slowdown。
- 最终差异审查完成，提交推送为最后操作，实际结果以 Git 回执为准。本轮不打新 tag；未执行远端训练或更新 HCU 大知识库，知识库工作树仍干净。


## 2026-10-11 TraceLens 全能力维护

已完成独立fork开发、实际HCU采集及有界回放、XProf/XCompute实采、原生Agent推理复核和通用入口实现。复核修复跨shape模型复用、缺失数据当0、PF源文件覆盖、转换子进程超时残留及XCompute状态接口。正在收尾来源升级、全量回归与本机安装，再发布fork和TrainFlow。未更新HCU大库、未启动新的长训或发布tag。

### 收尾验收

- TraceLens HCU fork 已发布 `30f5dcd539dd4e588678e34168c7fcf726dd987e`；GitHub HCU portability 五个作业（Linux/Windows、Python3.10/3.12 与 CPU replay）全部 success。215 项定向通过；最后 Agent/Roofline 60 项通过，兼容组585项通过/3跳过/1缺大trace fixture排除，组间有重叠不相加。
- TrainFlow 全量1146通过/4个Linux专用场景在Windows跳过；Wiki刷新后的定向68项通过。真实原件在干净锁定依赖上重跑六个请求：JSON/PF/Graph/counters生成，Roofline保留7个unknown，Agent准备返回needs-agent-review及退出码2；同源JSON/PF六张表一致。
- 当前活跃 Agent 已完成真实六类别推理、显式review及聚合：metrics_complete/findings complete/report complete，failures为空；旧输入和旧推理不能自动沿用。
- 来源目录67项变化（含目录），保留5份HCU原始指南、37个固定源码文件证据；工具总览与Megatron profiling共同更新，22个维护目标逐项留回执，无待办。495页/25来源校验通过，代表性检索命中当前工具/专题/原文。
- 本机TraceLens包已安装到新固定提交，TrainFlow 0.5.1 editable及六个Skill同步并核验。59个阅读页/76个可达资源无缺失。原始trace/张量/站点采集日志及中间结果留忽略目录或私有workspace；未改HCU-Knowledge。
- 实测覆盖为gfx936/DTK26.10有界工具资格；其他硬件/版本、并发Graph、复杂有状态回放、GUI和完整训练loss仍按各自实际任务验证。TrainFlow本次提交后推送main；不新增tag/release。
- 首次推送的Linux CI发现既有DeepSpeed案例PR目录链接大小写错误，Windows存在性检查未发现。已修正真实Git路径，并在Windows也逐层校验链接大小写；增加跨平台回归，定向33项及495页校验通过。此为新增检查暴露的文档可移植性问题，源码内容结论未改变；修复后再次同步并推送，远端最终检查以最新提交为准。

## 2026-10-11：局部 Wiki 内容筛选

- 清理站点总览/通信正文中的会话决定、临时设施过程及无实际调度的复核排期；保留现场条件、指标、版本、限制和全部已登记原件。
- 审查并移出六份低相关官方入门/前端文档，登记 document_exclusions 理由；文档 ledger、来源导航与索引同步。完整源码树与线上按问题查 PR/代码保留。
- 同步实现排除优先于目录匹配，避免下次恢复已删页；既有页冲突显式要求整理，不自动删历史。离线校验同时拒绝仍保留的排除页（包括无 ledger 的孤立页）。
- 更新 Skill 和知识归属文档要求每次新增/修订检查复用价值，正文与过程记录分开；程序不冒充内容价值判断。
- 定向90项通过，489页/25来源知识校验无错误，59个阅读页/76个可达资源无缺失。新索引验证六页已移出，RCCL、ZeRO offload、Paged Stash 仍正常命中；回归覆盖旧索引切换、新上游排除文件与同步冲突。
- 系统Python包及六个已安装Skill同步并独立--check通过，更新Skill格式验证通过。本轮未刷新上游/大知识库，未变更运行依赖或执行远端任务，不新增tag。

## 2026-10-11：README、介绍与流程图更新

- 内置 imagegen 生成新版白底总览，保留准确阶段名、动态 Agent、热点优先级、并行单测/建模、阶段 A/B、扩 DP/长稳、精选 Wiki 与独立模式；提示词随图提交。
- 同步首页、工程介绍、架构/细图、快速开始、阶段说明、能力边界，以及 knowledge/thirdparty/practices README。
- 14 个 Mermaid 全部解析和渲染成功，人工检查总览图、新增 TraceLens 图与架构图；最终 237 个本地链接/章节检查无错误。489 页/25 来源知识校验无错误，59 个阅读页/77 个可达页无缺失。
- 更新本机 Wiki 索引；系统 Python 0.5.1 editable 与六个 Skill 同步成功，独立 --check 确认 current。六个 Skill 内容本身未变，继续通过绑定读取新 docs。差异与空白校验通过，推送结果以 Git 回执为准。
- 本轮为文档/图片变更，未重跑无关 GPU 实验或全量程序测试；没有新增实测资格、版本 tag 或上游依赖更新。

## 2026-10-11：全工程衔接审查与 0.6.0

- 主控检查执行/监测、热点与 TraceLens 证据、安装及知识维护入口；一名独立成员检查阶段协议、多 Agent 消息和结果依赖，修复后再次只读复核。
- 修复截断通信完整性、晚到阻塞返工、首次启动中断重入、上下文往返旧消息四项问题；新增13个参数化后的回归用例，相关132项通过，全量1167通过、4项Linux专用测试在Windows跳过。
- 流程图不标工程版本，修订分析/独立优化/全流程质量分流、TraceLens入口、监测时钟、状态交接与恢复资格。README、包元数据和changelog统一0.6.0；历史版本记录保留。
- 两套全新目录的合成演示完成；16张工程Mermaid成功渲染，PNG无版本，390个链接/锚点、489页/25来源Wiki及59阅读页/78可达页均通过。
- 系统Python editable升级0.6.0，六个系统Skill及绑定校验current；优化Skill已替换，其余保持当前。独立 --check 及 hcu-trainflow --version 确认一致。临时备份自动清理，新会话载入新版。
- sdist隔离与资产覆盖已包含在全量测试中。发布前origin/main为e8d7a43，v0.6.0不存在；提交、main推送与annotated tag的结果以Git远端回执为准。本轮未刷新外部来源或HCU大知识库、未运行远端训练、不新增硬件资格声明。


## 2026-10-11：减少重复审核与低效实验

- 完成两项程序修复与三个阶段/两个 Wiki Skill/主控的执行粒度修订；共享规则在 docs/collaboration.md，其余入口按职责引用。README、介绍与可编辑流程图同步，不新增阶段/状态机/依赖。
- 全量 CPU/本地协议回归 1175 passed、4 skipped（Windows 不具备的 Linux AF_UNIX/spawn）；之后新增团队范围变化的复用失效场景，最新定向 flow/Skill路由/团队审核61项全部通过，包含该新增用例。没有重跑无关硬件实验，也不新增 HCU 资格声明。
- 489页/25来源知识校验、59阅读页/78可达页检查通过；63份Markdown的394个链接/锚点和16张Mermaid解析/渲染通过。
- 系统Python editable 0.6.0与六个Codex Skill均完成替换，临时备份由安装器验证后清理；只读同步复核另行执行。无大知识库/上游来源更新，不改既有v0.6.0 tag；本轮改动记Unreleased。最终提交/推送以Git回执为准。

- 收尾统一文本换行后，安装哈希检查发现四个Skill副本需刷新；仅重装变化的Skill，独立sync --check确认包、六个Skill和资源绑定全部current。提交前差异无空白错误，既有v0.6.0保持不动。

## 2026-10-11：临时大文件维护与 0.6.1

- 已核对维护模块、CLI、测试和阶段引用；开始扩展临时产物生命周期与容量检查。没有操作真实训练数据。

- 扩展 register-temporary/retire/capacity 与阶段/低频 tick，复用 pin、活动保护、计划、隔离及部分失败回执。metadata-only 只用于关闭且退役的临时大文件，不宣称内容完整性。
- 根据用户补充将清理与五分钟交互彻底分开，持久6小时周期/1小时节点冷却；接回主控和三个阶段，明确本地/远端/CFS唯一责任人与无自动后台调度的边界。
- 全量回归最新一次1217 passed、4 skipped（Windows不具备的Linux专用测试）；随后补充原owner重新退役和明确零宽限收尾两项场景，最终定向结果另记。Wiki489页/25来源、阅读资源59页/78可达、395个Markdown链接/章节检查通过。没有改动模型执行/性能分析算法、没有删除真实任务数据或运行远端试验。

- 最终清理/生命周期/调度回归86项通过，涵盖复核后重新退役、零宽限收尾、不重读大文件、低空间与六小时去重；旧缓存兼容测试全部保留。README、包元数据、__version__和CHANGELOG统一0.6.1，包含此前未打tag的工作流效率改进。
- 系统Python editable升级0.6.1；主控和三个阶段Skill已替换，两个Wiki Skill仍current。六个绑定校验通过，临时备份由安装器验证后清理；独立--check和CLI版本检查通过。未升级外部依赖、未刷新大知识库，未添加新的常驻调度服务。
- 本地检查和远端main基线核对完成，准备推送main并在GitHub检查后发布annotated v0.6.1；远端回执由最终交付确认。

## 2026-10-11：Skill 名称、Wiki 生命周期与 0.6.2

- 已读现有元数据、两个 Wiki Skill、安装迁移/绑定校验和知识归属；准备保持六个工作流入口数量不变进行改名及衔接。

- 0.6.2：六个菜单名称与英文 ID 对齐，两个 Wiki 目录/引用/维护关联与旧名迁移完成。范围明确包含官方资料、通用站点经验、最终模型总结与受影响用法。新增非阻塞 knowledge_followup 提示及恢复去重记录规范，不改变训练 gates 或自动采集。
- README 增加九个详细任务/知识入口示例；知识验证 489 页/25 来源无错误，63 份文档的 403 个链接/锚点有效，16 张 Mermaid 渲染通过。正在执行全量回归和安装同步。

- 0.6.2 本地验收：1225 passed / 4 平台跳过；本机 editable 包 0.6.2 与六个 Skill 同步并 --check 为 current，旧 Wiki 名称迁移后无残留，临时备份按安装器验证规则清理。计划按 main 提交推送、远端 CI、annotated tag 顺序发布。未刷新官方上游/大知识库，未进行远端训练实验。

## 2026-10-12：能力说明补充

补齐 capabilities、Wiki 查询指南、两个 Wiki Skill：官方发布/规划和 SFT/RL 模型资料本地不足时按需查询官网/仓库页面，再追特性 PR、实际模型配置和底层源码。只完善查询与维护规则，未扩充知识正文或刷新大知识库。59 个资源页、489 份知识/25 个来源及 405 个文档链接检查通过。按现有安装同步协议提交 main，原版本标签不变。

## 2026-10-12：HCU-Knowledge 内部镜像安装入口

- thirdparty 清单与说明登记内部 GitLab 同步仓，GitHub 保持默认主来源；完整安装和定向 bootstrap 新增 `--knowledge-source gitlab`，仅影响新建 checkout。
- 修复来源校验只接受 GitHub 的限制：受管 checkout 和独立知识库绑定均接受两处登记来源，保留已有 origin、固定提交与本地修改，不自动降级或切换。
- 两边远端 main 均为 `bd33cae44563b80c75615f6f6de7f047c0298d83`，锁定提交 `80da7cef` 为其祖先。72 项依赖/安装回归通过，含本地 Git 实际检出、镜像绑定与来源保护；知识验证 489 页/25 来源、阅读资源 59 页/78 可达均无错误。
- 本机包与六个 TrainFlow Skill 同步并独立 `--check` 通过；未刷新知识库、未重下载 LFS、未重跑完整新机安装。版本保持 0.6.2，本轮不新增 tag。

## 2026-10-12：精度诊断补强

开始复核三阶段精度分支、质量契约、图表与安装路线；已读 HCU Probe 工程报告和 hook/首差专题。当前没有新现场精度实验，后续报告区分源码/方法/离线回归和硬件验证。

- 完成共用精度方法：实际初态/输入/并行语义、有 NV 分层对照、无 NV 独立参考、Probe 采集与首差判读、输出/梯度/更新、SFT/RL/视频及扩并行/保存恢复。主控、三阶段、更新 Skill、阅读图与维护关系均已衔接。
- 自查质量/阶段报告、训练日志、监控、资源与安装边界；沿用原运行门槛。新增方法不意味着 Probe 自动安装执行或全模型/后端实测通过，保留局部回归和阶段 loss 的节奏。
- 本地全量回归：1243 passed / 4 skipped；489 页知识与 25 来源、60 资源页/79 可达页均无错误；64 份文档的 421 处本地链接/锚点有效；17 张 Mermaid 渲染通过。demo 与 collaboration-demo 合成场景完成，不冒充 HCU 实验。
- 本机 editable 包 0.6.3 与六个 Skill 已同步；替换备份经安装器验证后清理。准备提交 main、核对远端 CI 后发布 annotated v0.6.3，结果以 Git 远端回执确认。不刷新大知识库、不启动现场训练。

## 2026-10-12：总览图轻量化与说明同步

- 更新首页位图及完整生成提示词，简化库列表，明确规模/长稳精度检查与训练引擎等改动的 PR 交付；README、介绍、工作流和详细图同步。
- 知识验证 489 页/25 来源无错误；阅读资源 60 页/79 可达页通过；64 份 Markdown 的 423 处本地链接/锚点有效；17 张 Mermaid 渲染成功。人工核对新图文字与阶段箭头。
- 本轮为图文调整，不改执行代码、不启动训练、不刷新知识库，不新增 tag；同步本机安装后提交推送 main。

- 本机 editable 包 0.6.3、六个 Skill 和资源绑定同步完成，独立 `--check` 返回 current；本地差异检查通过，远端 main 基线未变化。

- 文档范围检查发现递归 glob 会纳入上游 .claude 提示词，已逐文件移除本轮生成副本并登记永久排除，保留源码路径导航。首次 PowerShell 批量清理被自动策略阻止，改用明确文件路径的补丁删除成功，未修改上游参考 checkout。最终保留 64 份官方文档。

### TorchTitan 补充与发布检查

- 新增 15 页作者专题（含 WGRAD 累积、Attention Residual 融合、RL 权重同步三个案例）；保留 64 份官方教程、59 份 PR 原文/review/评论/diff、完整 1187 路径清单及官方 release 快照，登记 76 个监测文件。精读 PR 回执覆盖 12 项相关变更；其他 PR 保持 source-reported，未读源码路径没有标成全面复核。
- 核对了当前 recipe 目录、CLI、EP mesh、token 归一化、DistMuon、重算/graph 与 RL 状态；补充实际测试路径，并修正初稿中 RL wrapper 路径及两个暂存 helper 的旧名称。案例保留上游报告的退化、数值与未验证范围，不只摘取提速。
- 增量文档重跑：64 份发现/保留，0 新处理、0 pending、0 errors；同来源总览/专题/案例与五个维护入口完成联动复核。删除本轮重复采集且未被引用的 7 份公共 PR 中间副本，当前原件及私有采集证据保留。
- 102 项相关回归通过；628 页知识/26 来源、60 阅读资源页/81 可达页无错误，64 份描述/Skill Markdown 的 442 处链接/锚点有效。新 Wiki 作者页本地链接另由知识校验覆盖。
- 六类检索问题的预期页排在前两位；线上查到未收录 DistributedMuon PR #4105，读取完整 PR 到私有缓存并验证固定源码读取。首次搜索限定五项产生真实分页 partial，扩大到十项覆盖七个结果后完成，不将 partial 当作失败或全量结果。
- 系统 Python editable 包升级至 0.6.4，六个 Skill/引用绑定同步，独立 --check 为 current。未安装 TorchTitan、未执行其 CPU/GPU 测试或训练、未更新 HCU-Knowledge；本轮上游测试内容核对和 TrainFlow 工具回归分别记录。远端 main 基线为 2967a9a，准备提交推送并打 v0.6.4。
- Git 暂存检查发现上游 PR 评论自带行尾空格；保留原文和正文 hash，在 `.gitattributes` 仅对生成的 PR/官方文档页沿用原始证据的 whitespace 例外，作者文档仍照常检查。


## 2026-10-12：工作空间范围与 0.6.5

- 新增共用 workspace-boundaries 指南并贯穿六个入口、独立模式、成员交接、同步/输出、维护和交付；记录已有授权，不重复询问。版本准备升至 0.6.5。
- 源码传输增加真实路径预检；145 项传输/执行/清理回归通过，含 Windows 真 junction、悬空目标、暂存链接、父路径和普通嵌套目标。
- TraceLens 受管 worker 统一临时/绘图/转换缓存；46 项相关回归通过，真实 Python 子进程验证 tempfile 落点与 HOME/父环境保持不变。没有执行 GPU/远端训练。
- 阅读资源 61 页/82 可达、知识 628 页/26 来源验证通过；65 份文档/Skill 的 460 个本地链接/锚点有效。
- 初次追加计划补丁锚点未匹配，改用文件尾确切内容后成功；PowerShell 下 rg 路径通配不展开，后续使用目录与 -g 过滤。均未导致文件变更或证据丢失。

- 全量回归：1255 passed、4 skipped（保留平台限制，不冒充远端硬件验证）；文档增加契约边界说明后 65 页/461 处链接校验通过。此前 v0.6.4 的 Linux/Windows 3.10/3.12 CI 也已全部成功。
- 本机系统 Python editable 包已升级 0.6.5；六个工作流/Wiki Skill、引用与工程绑定同步完成，独立 --check 为 current。安装器只清理本次校验完成的临时备份，第三方依赖和 HCU 大知识库没有更新。
- 发布审查覆盖六入口、阶段/独立模式、协作交接、命令和源码传输、数值/性能判定的既有回归、长训观察及清理、Wiki 与安装同步；未新增状态门槛、不要求重验已匹配实验。本轮最终 Git 推送/tag 以远端回执确认。

2026-10-12：已建立均衡内容标准与检查器、跨引擎参考路由和最新 HCU 库归属。采集进程在新输入切换后退出，已确认无原进程，沿落盘的文档/PR游标续接；不将中断批次记为完成。

### 本轮进行中：统一内容粒度与来源刷新

- 新增九维作者内容规范、跨引擎参考/修改归属表、覆盖检查器及3项回归；README和搜索/更新Skill已接入。
- TE补RMSNorm→MXFP8和grouped低精度MLP案例；cuDNN补FlexAttention计划、Graph/NORM与稀疏API生命周期；TorchTitan复核EMA、MoE aux loss与RL请求故障。
- Cluster Manager实读当前hcu-cluster-run入口；补Train Simulator、Hyperloom和BBuf方法页。
- cuDNN main停在1.31.0 RC，develop为1.32.0开发且包含既有专题机制；已记录选线依据，改跟踪develop，部署版本仍需单独确认。
- 26个登记来源正进行全范围增量采集，未完成前不声明已全量刷新；采集原文不等于内容精读或硬件验证。
# 2026-10-12 前置影响检查补齐

按用户澄清先完成 HCU 大库更新影响检查：本机 11 个 Skill 的原安装无漂移，两个知识 Skill 与大库新版本一致；TrainFlow 大库锁滞后已修正。三个阶段的工具、依赖和能力变化已落实到环境、适配、通信/库调优、精度及恢复指南。后续继续合并作者 Wiki 深化和全源采集，最后统一验证、安装、提交及 tag；本轮没有硬件实测或大库写入。

## HCU alignment and balanced Wiki completion (2026-10-12)

- Completed read-only comparison with HCU-Knowledge 4596fd4 and installed Skill/dependency bindings. Updated only affected environment checks, adaptation, numerical contracts, math-library/communication integration and recovery guidance.
- Expanded every registered engine/library/ecosystem to the shared authoring dimensions and concrete mechanisms; 22 coverage groups / 27 sources. Added 37 authored/navigation pages and jointly reviewed 99 authored pages with 27 workflow targets. Fixed parent/child gitlink coverage, current branch labels, reference navigation and exact HCU RCCL ownership.
- Updated all registered source/document stages and completed all 25 PR queues after rate-limit recovery. Final public navigation has 3835 PR pages, 1211 document pages and 5179 total Markdown pages. These are retained sources, not counts of independently reviewed cases. Twenty-one directly cited PR conclusions were reviewed with 244 related-page bindings; uncurated files and discussions remain explicitly unreviewed.
- Full suite: 1262 passed / 4 platform skips; final data/integrity subset: 22 passed. Knowledge validation reports zero errors. Twenty-two representative engine/tool searches, cross-engine queries and six default-ranking checks find the intended explanations and source evidence. No new GPU/site qualification.
- Full setup preserved the external HCU-Knowledge checkout and current index, installed TrainFlow 0.6.6 and verified 11 required Skills. Local synchronization/check passed for the six TrainFlow Skills and package. Raw download caches, interim scripts and maintenance receipts remain ignored. Source/license notices accompany retained public documents.
- Ready to publish reviewed main and annotated v0.6.6; verify remote refs after push.
# Wiki layout migration (2026-10-12)

- Started ownership/path audit and persistent migration plan. No knowledge/source files moved yet; no HCU-Knowledge update or runtime dependency change requested.
- Completed project-first migration, consistent project navigation, ownership delegation, source/PR/doc path generators and persisted-path compatibility. Updated authored links, coverage, ledgers, source locks, README/docs and Skills. Removed only empty legacy directories after content migration; original official documents and PR JSON pass byte-level audit.
- Offline knowledge validation: 5,185 pages / 24 sources, zero errors. Coverage and Skill reading-route checks pass. Full initial suite: 1,268 passed, 4 platform skips; added review checks then passed 69 focused tests, with final whole-suite rerun underway. No new hardware qualification or broad online source acquisition.
- System Python package and six installed TrainFlow Skills synchronized to 0.6.7; bindings/resource checks pass. Official source ownership and external use contracts are separate; HCU-Knowledge checkout and source data are unchanged by this task. Publication of main and annotated v0.6.7 remains the final operation.
- Final review repaired relative `.` project handling in PR/document/catalog operations; real `wiki-catalog .` succeeds and remains idempotent. Final full suite after all fixes: 1,272 passed, 4 platform skips; knowledge validation 5,185 pages / 24 sources, coverage and Skill resource checks clear. System package/six Skills synchronized and checked again. Ready to push the reviewed commit and annotated v0.6.7, then verify remote refs.

## 2026-10-13: TraceLens parity task started
Read remote workflow, Wiki/Skill maintenance, repository instructions and existing qualification records. No active training dependency has been changed. Remote identity, occupancy and mounts will be rechecked before experiments.

Merged published HCU 30f5dcd then upstream 493f750 in development checkout, merge fda36c8 authored yuguo-Jack. Initial local collection failed because sparse checkout omitted scripts/examples; expanded required paths. SSH through jump-host nested SSH reuses existing internal host trust. HCU-Knowledge queried read-only; command entry is kb.py, not hcu-knowledge.

- TraceLens upstream merge and HCU fixes published as 22786b16d429783927981bd592a47ad0f79db3ba on the hcu branch with yuguo-Jack identity. Added standalone HCU README and reproducible qualification probes; native commands preserved.
- TrainFlow adds three managed native modes, source/shape/refresh handoffs, verified Hyperloom/GEAK references and expanded dependency maintenance paths. Pinned checkout and actual Python import now point to the published fork; six installed Skills/bindings verified at 0.6.8. No HCU-Knowledge source update occurred.
- Initial full TrainFlow run: 1,284 passed/4 skips with one packaging failure; corrected setuptools/metadata compatibility. Final rerun and publication checks follow.

- Final TrainFlow regression: 1,287 passed, 4 platform skips. All three new managed modes ran with real HCU traces against the published pin. Skill reading resources, six installed bindings and actual editable imports are current at 0.6.8. Dedicated remote validation containers stopped with no experiment processes remaining. Ready for main/v0.6.8 publication.

## 2026-10-13: Current Markdown consistency review

- Reviewed current root/docs/Skills/navigation against local code, installation and dependency contracts; repaired installation guidance, checker discovery, board interaction, navigation and ambiguous historical wording. Historical plans are explicitly separated from current instructions. No obsolete standalone page needed deletion after checking its purpose and incoming routes; retained upstream evidence and stable Wiki IDs keep their original identity.
- Added offline documentation checks to CI, full setup and local synchronization, with regressions for stale paths/anchors, examples, versions/names, attribution and stopping installation before package/Skill replacement. The checker also runs with `python -S`, confirming it needs no installed third-party Python package for first setup.
- Validation: 200 current authored Markdown pages, 68 CLI examples and 38 JSON examples pass; 5,185 knowledge pages / 24 sources pass validation; Wiki coverage and Skill reading routes pass. Full CPU suite: 1,298 passed, 4 platform skips. No new hardware or upstream-source qualification is implied.
- System Python package and six TrainFlow Skills synchronized and checked at 0.6.8; the Wiki/Skill update Skill now includes the documentation maintenance rules. Source docs are read from the bound checkout. The reviewed changes are ready for main publication under yuguo-Jack; this maintenance does not create another release tag.


## 2026-10-20 独立阶段二开始

HCU-Knowledge阶段已提交3829ef06、tag v0.5.6，两远端核对current且工作区干净；本阶段仅维护TrainFlow/Wiki及其选定安装。按AGENTS约定拆分适配/容量/精度和优化/通信/诊断两个互斥审查范围，主控负责官方来源与最终集成。写入映射和允许路径见task_plan，KB只读。


## 2026-11-18 镜像与工具准备流程

已补主控/检查适配入口、共用环境指南、阅读导航和 Mermaid 阶段图；复核仅环境、指定镜像、裸机/Conda、完整适配、任务接续及环境变化场景，澄清镜像准备时的路线选择与后续基线核对。完整软件检查 1477 passed、4 平台条件项 skipped；知识校验、覆盖组织、Skill 阅读资源、现行文档四项检查通过。六个本机 Skill 及同根包元数据已同步至 0.8.5，独立 --check 返回 current。准备发布 lite/v0.8.5；最终远端 refs 与提交 CI 回执留在 .work/comprehensive-review-20261118/environment-preparation。本次未获取镜像或新增硬件验证。

## 2026-11-27 lite 维护验收

复核 24 个登记来源，更新 53 篇作者页。按文件读取和关联流程复核后应用 23 个来源锁，cuDNN 官网迁移用当前链接及指纹留证。1,477 项本机测试通过，4 项为平台条件跳过。7 组检索命中所需作者页并读到正文，3 个迁移后的固定原件及一次实时 PR 搜索通过。32 个历史网页表示和 29 份许可副本校验通过。本机 TrainFlow 包 `0.8.6` 和六项受管 Skill 已同步并通过独立检查。详细结果见 [本轮维护回执](knowledge/catalog/review-20261127.json)。

## 2026-12-03 TrainFlow v0.8.7

24 个登记来源、996 个固定路径完成更新核验。23 项来源应用基线，一项 cuDNN 官网变更保留原页链接与指纹。维护 28 篇受影响的作者页。1,474 项 TrainFlow 测试通过、8 项跳过，三个 Hygon 算子 Skill 的隔离 CPU 测试通过 133 项。固定原件、工作流 demo 和 1,459 页 Wiki 的冷检索读回已核对。
本机 Python 包已更新到 0.8.7，并同步六个 TrainFlow 和三个 Hygon 算子 Skill。完整安装检查覆盖 11 个入口及原有绑定。
