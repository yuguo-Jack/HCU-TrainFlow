# 第三方依赖与安装

## 完整安装

本工程的新安装和后续共享知识维护默认使用 lite。首次克隆选择 `git clone --branch lite --single-branch --depth 1 https://github.com/yuguo-Jack/HCU-TrainFlow.git`；已有独立 checkout 先核对分支、绑定和工作区，保留本地改动，不静默切换或覆盖。维护与发布遵循 [日常 lite 维护与发布](wiki.md#日常-lite-维护与发布)；只读使用历史版本不要求切分支。

安装/升级采用[明确的维护写入范围](workspace-boundaries.md#4-必要例外与知识维护)：选定工程、第三方安装目录、实际 Python 与 Skill 目录。普通训练运行则默认写任务工作空间，不借安装绑定修改共享依赖或其他任务。

系统 Python 3.10+、Git、Git LFS 和 HCU-Knowledge 读取权限是基础条件。`thirdparty/manifest.json` 锁定 TraceLens HCU fork、三个 Hygon 算子 Skill 的源仓以及必需的 HCU-Knowledge。第三方依赖本身只登记来源清单，不把完整 checkout 或 HCU-Knowledge 全量复制到本仓。本工程自带 Wiki 则提交实际站点知识、配方、测量及精选证据，见 [知识归属](knowledge-architecture.md)；凭据永不入仓。

在工程根目录执行（PowerShell）：

```powershell
git lfs install
python scripts/setup_trainflow.py --skills-dir "$HOME/.codex/skills"
```

完整安装依次检查/获取三个依赖，校验 Skill 阅读资源，再用当前系统 Python 安装 TrainFlow、TraceLens、HCU-Knowledge 包，获取受管知识 checkout 的 LFS 原件，知识库本机索引未就绪时调用其自身 bootstrap 恢复缓存/索引，doctor 验收后安装 **11 个 Skill**：六个 TrainFlow、三个 Hygon kernel、HCU knowledge search/update。安装脚本不安装 CUDA/DTK、训练 PyTorch、TE、cuDNN 或模型；这些由实际训练环境提供。

失败返回非零，`.work/setup/status.json` 记录已完成阶段与失败阶段；修复后重跑会复用依赖和当前索引。缺私有仓权限、原件、Python 依赖或可用索引时不能声称完整安装通过。仅有 checkout 不等于知识搜索就绪。Git 使用本人已保存凭据；权限需本人获得，安装器不复制其他人的账号或自动提交访问申请。

### HCU-Knowledge 的 GitHub 与内部 GitLab 来源

- [GitHub 主仓](https://github.com/yuguo-Jack/HCU-Knowledge)：默认来源，需要私有仓读取权限。
- [内部 GitLab 镜像](http://42.228.13.241:10068/dcutoolkit/deeplearing/hcu-knowledge)：供有该项目读取权限的内部人员使用，无需 GitHub 私有仓权限；仍需相应网络和 GitLab 身份。

首次安装时选择内部来源：

```powershell
python scripts/setup_trainflow.py --skills-dir "$HOME/.codex/skills" --knowledge-source gitlab
```

两个来源在 `thirdparty/manifest.json` 登记并共用固定提交，Git LFS 从实际 checkout 的 origin 获取。`--knowledge-source` 只决定新建受管知识 checkout 的来源；已有受管或独立 checkout 保留当前 origin，不自动迁移。已经从 GitLab 独立克隆的知识库也可用下面的 `--knowledge-root` 方式复用。依赖身份检查接受这两个登记地址，其他来源仍需人工核对。

只获取知识依赖可用 `python scripts/bootstrap_thirdparty.py --only hcu-knowledge --knowledge-source gitlab`；它不代替完整安装。镜像缺固定提交或 LFS 对象时报告失败，不能放宽版本锁。切换已有 checkout 的来源须核对其本地状态后显式修改 origin；默认不自动尝试另一个站点。

### 可选 KernelWiki

需要为算子优化补充 NVIDIA 实现、PR 和优化机制参考时，可安装 [KernelWiki](https://github.com/mit-han-lab/KernelWiki)。来源与提交锁定在 `thirdparty/manifest.json`，checkout 放 `thirdparty/KernelWiki/`，安装入口保留上游名称 `$KernelWiki`。

完整安装时选择：

```powershell
python scripts/setup_trainflow.py --skills-dir "$HOME/.codex/skills" --with-kernelwiki
```

这样安装 11 个必需 Skill 加 1 个 KernelWiki。已有完整 TrainFlow 时可以单独补装，不重装 Python 包、不访问 HCU-Knowledge：

```powershell
python scripts/bootstrap_thirdparty.py --only kernelwiki
python scripts/install_skills.py --kernelwiki-only --target "$HOME/.codex/skills"
python scripts/install_skills.py --kernelwiki-only --target "$HOME/.codex/skills" --check
python -X utf8 "$HOME/.codex/skills/KernelWiki/scripts/query.py" "warp specialization" --limit 3 --compact
```

选择后获取或安装失败会明确报错，不把缺少的可选组件记为安装成功。不加这些选项时，普通 setup、依赖同步和六个 TrainFlow Skill 的本机同步都不会安装、更新或删除已有 KernelWiki。清单升级后仍需显式选择更新；查询不自动刷新其上游。当前固定版本可使用自带 YAML 回退实现，无需额外 Python 包，安装目录须保留 scripts、data、wiki、sources、queries、references、artifacts 和 LICENSE 等完整资源，排除 `.git` 与缓存。

已有不同副本先核对；非 Git 安装经明确选择可用 `--replace` 替换，验收成功后清理本次备份。已有独立 Git checkout 时保留其历史，通过该 checkout 自身的 Git 流程更新或另选目标目录，不用安装器覆盖。默认 HCU 知识库与三个算子 Skill 仍为必需；KernelWiki 用于比较机制和寻找思路，NVIDIA 专属指令与性能结论不能直接当作 HCU 支持或收益证据。

### 复用已有知识库

```powershell
python scripts/setup_trainflow.py --knowledge-root "D:/my-knowledge/HCU-Knowledge" --skills-dir "$HOME/.codex/skills" --replace
```

本机路径记录在忽略提交的 `thirdparty.local.json`。检查 Git 来源与工程入口，保留该独立知识库的当前提交、配置和内容；不 pull、不重置、不降级到 TrainFlow 清单版本、不复制原件。先由 doctor 检查可用性、index_current 与快照状态；当前外部索引就绪则直接复用，不重复 hash 全部历史原件。缺失、过期或处于 rollback 的索引才调用 bootstrap，后者仅恢复/校验当前 checkout 的本地证据与索引，不更新飞书、链接或源码知识。缺 LFS 原件时先在该知识库按其安装说明恢复，再重跑。

全新机器没有外部绑定时，知识 checkout 默认位于 `thirdparty/HCU-Knowledge`，使用清单中的固定提交。外部绑定的实际提交会出现在依赖状态与本机安装记录中，兼容性由实际 bootstrap/doctor/Skill 安装检查，不冒称与清单提交相同。搬家后重新指定真实路径。需要改回受管目录时，检查并删除自己的 `thirdparty.local.json` 绑定文件，再运行完整安装；不会替用户删除独立知识库。

HCU-Knowledge 贯穿环境适配、性能优化和扩 DP/容错，按问题查询；必需安装不意味着每一步都要重复搜索。安装两个知识库 Skill 不授予自动更新大知识库的权限，普通训练/检索/局部 Wiki 更新均不附带更新它。

### Skills、账号与升级

更新分为内容维护和本机同步，由更新 Skill 衔接完成：

1. **内容维护**：`$hcu-trainflow-wiki-skill-update` 检查官方/相关 HCU 工程变化，修订本仓 Wiki、受影响的 Skill、命令和解析器，完成对应复核与测试。
2. **本机同步**：仓库内容验证后，由 `sync_local_install.py` 刷新本仓 editable Python 包和六个 Skill/reference，再核对包的实际导入位置、版本、文件哈希、目录绑定及阅读资源。docs/Wiki 从绑定工程直接读取。底层安装器的 `--replace` 允许替换已有的不同内容，本身不搜索上游、不修订知识，也不决定依赖升级。
3. **安装验收与清理**：替换期间暂存本次旧内容；全部目标的文件哈希和绑定匹配后，自动清理本次临时备份。复制或校验失败则保留备份和错误，修复后再同步。未确认状态的历史备份不由本次安装自动扫除。

完整安装已就绪，维护本仓 Wiki、docs、Skill、脚本或 CLI 后，由 Agent 在完成复核时执行（无论是不是通过更新 Skill 发起）：

```powershell
python scripts/sync_local_install.py --target "$HOME/.codex/skills"
python scripts/sync_local_install.py --target "$HOME/.codex/skills" --check
```

`--target` 使用当前 Agent 的真实安装目录，不从任务 cwd 猜测。该命令检查既有六个绑定，拒绝静默替换其他 checkout；先隔离检查 editable 来源、真实导入路径与包版本，并比较上次成功探测的打包配置指纹；一致则复用，元数据漂移才用 `--no-index --no-deps --no-build-isolation --no-compile` 离线刷新。Skill 先检查内容哈希，仅变化项通过原安装器替换；不联网获取上游、不升级依赖、不重建 HCU-Knowledge。状态写入忽略提交的 `.work/setup/local-sync.json`，含失败阶段；`--check` 只读检查，不安装或覆盖状态。内容和绑定全部验收成功才报 current；这仅证明本仓本机同步完成，不重新证明外部依赖、账号或现场硬件可用。失败可能留下部分已更新内容，检查失败阶段与保留的备份再重跑，不能声称已自动回滚。

首次安装、安装不完整、工程搬家或实际 Python/构建依赖改变时，用 `setup_trainflow.py --replace`，核对包、依赖和全部 11 个入口。普通手动 pull 之后可执行上述局部同步；实际运行依赖锁改变时定向执行对应安装和回归；仅对齐已独立交付的知识库版本/存储协议时，核对固定提交、doctor、读取契约与受影响 Skill，不重装无关依赖。算子或知识库 Skill 的源版本确有变化时按对应维护范围同步，不因本仓文档变化而升级其他项目。HCU-Knowledge 的内容更新仍需单独授权。

这是 Agent 维护流程的收尾动作，不是后台文件监视器：只运行 Git pull、单独调用 wiki-update CLI 或修改文件不会触发安装。通过更新 Skill 或按本仓 AGENTS.md 维护时，Agent 应执行同步并报告结果。已运行会话不会因此自动重载指令；完成后新开会话，当前仍在工作的 Agent 应重新读取受影响的 Skill/指南。

当前阶段入口是 `hcu-train-check-and-adapt`、`hcu-train-analyze-and-optimize` 和 `hcu-train-scale-and-stability`。安装器只为较早安装保留过时目录的清理兼容，不安装旧名称或旧别名。两个 HCU 知识 Skill 的 `workspace.json` 绑定实际知识 checkout；完整复制其脚本和 references。完成后重新打开 Agent 会话。Linux 使用对应 Skills 路径。

六个 TrainFlow Skill 的安装目录各有 `workspace.json`，其中 `project_root` 指向本次安装使用的工程绝对路径；个人路径只写入安装目录，不写入仓库源文件。新会话从其他工作目录使用 Skill 时，先采用用户明确指定的项目或 `TRAINFLOW_PROJECT`，未指定时读取该绑定。绑定只用于定位项目，不设置或覆盖任务的 `TRAINFLOW_WORKSPACE`。工程搬家后从新位置运行安装器并加 `--replace`，校验新绑定成功后清理本次旧备份；两个 HCU 知识 Skill 的 `root` 继续独立指向知识 checkout。

因此要保留工程 checkout；只复制系统 Skills 目录不足以移植完整 TrainFlow。Skill/reference、共享 docs 和 Wiki 的分工及按模式阅读入口见 [阅读导航](skill-reading-map.md)。`check_skill_resources.py` 检查 Skill 工程路径和 reference 可达性；`check_documentation.py` 补查根目录、通用文档与作者 Wiki 的链接/章节、CLI 示例、版本、退役 Skill 调用和第三方来源。完整安装与本机同步先执行这些检查；通过不代表 Agent 已阅读全文、远程链接有权限或真实实验已通过。

飞书在线检索另外安装/配置 `lark-cli` 并用本人身份授权。DAS Hub、Confluence 与社区的浏览器会话按各自实际配置登录。使用在线来源时检查对应路由的请求状态和页面权限。离线索引验收与 Git、飞书、各站点的在线权限分别记录。详细配置见已绑定知识库的 `docs/installation.md` 与 `docs/online-source-search.md`。

依赖目录有修改或来源不符时，保留现场并报告，禁止 reset/clean。已有受管 checkout 与锁不符时，仅在 Git 能证明当前 HEAD 是目标锁提交的祖先时前进；必要时补取一次历史，不用提交日期判断新旧，也不将现有目标截成 depth=1 的浅根。当前 HEAD 比锁新、历史分叉或补取后仍不能证明前进时，保留 HEAD 和工作内容，返回 `revision-mismatch` 与具体处理建议。依赖升级须先评估、更新锁并回归；普通安装不会擅自追最新分支。只推进三个受管算子 Skill 时，用 `python scripts/bootstrap_thirdparty.py --only cuda-optimized-skill` 校验并更新该 checkout，运行对应测试后再使用 `install_skills.py` 的完整 Skill 安装与 `--check` 入口同步已有安装。外部知识库由其独立维护流程管理。

安装或 `--replace` 前核对受管 checkout、实际已安装 Skill 的来源与内容。已安装副本可能含旧锁之后的增强；先复核差异并推进对应来源锁，再执行安装，不能用旧锁覆盖已确认的新内容。`--replace` 只允许复制替换，不判断已安装非 Git 副本的新旧，也不授予回退依赖的权限；本仓六个 Skill 的局部同步仍按上述范围执行。

## 定向维护命令

```powershell
# 仅检查依赖 checkout 身份；不是完整安装验收
python scripts/bootstrap_thirdparty.py --status
# 只修复选定依赖
python scripts/bootstrap_thirdparty.py --only tracelens
# 完整环境已就绪后，更新 11 个 Skill
python scripts/install_skills.py --target "$HOME/.codex/skills" --replace
```

bootstrap 默认包含 HCU-Knowledge，但只负责 Git checkout；完整初始化用 setup_trainflow。维护者的 `install_skills.py --workflow-only` 仅刷新六个本仓 Skill，供隔离开发使用，不代表完整安装。旧 `--with-kernel-skills` 和 `--include-knowledge` 保留解析兼容，默认已经包含这些必需项。

完整 Skill 安装与 setup 复用外部索引使用相同验收：doctor 的 `local_ready`、`index_current` 均为 true，`snapshot_mode` 为 current。rollback 快照或不完整的 doctor 输出会阻止安装；先完成知识库自身的本机 bootstrap，再重试，不以可读旧索引冒称当前知识就绪。

TraceLens 默认稀疏检出完整运行代码、文档和根文件，减少示例 trace 下载；按需可扩展目录。旧 AMD 上游 checkout 迁移到 HCU fork 使用：

```bash
python scripts/bootstrap_thirdparty.py --only tracelens --migrate-origin
python -m pip install -e thirdparty/TraceLens
```

仅允许来源和基准提交均与清单匹配、工作树干净的迁移；保留 upstream remote。不同来源/提交或本地修改需先人工核对。TraceLens 可选 LLM/联网 extra 不会默认安装。


### lite 知识读取契约

HCU-Knowledge 锁定已独立交付的 lite 提交，直接复用其原 search/read/original/read-code/search-pr/read-pr 入口和实际安装绑定，不要直接拼接旧 derived、压缩包或源码缓存路径。普通 GitHub/GitLab PR 以联搜找到入口为目标；正文、讨论、diff 和固定代码按需读取，不因评论/review 无法被平台搜索而建立完整本地镜像。历史存储重构没有重新验证训练事实；后续真正更新资料时按实际内容推进版本与复核记录，原始实测日期不随维护自动改写。私有知识原件不进入公开 TrainFlow 的 Wiki、索引或证据。

本仓 `knowledge/storage.json` 声明 discovery-first / shared-v1。旧普通 PR 原件可以从固定 Git 历史按需恢复，新克隆若需这些历史原件应保留对应 main/旧标签的提交对象；浅检出缺少固定对象时，按读取器提示定向补取该版本或打开固定原页。当前精选证据保持直接可读。历史解析与查阅缓存属于可重建副本，不要求为普通搜索重新建立全部 PR 正文路径。来源原页不可访问时说明缺口，不把缺口补写为已验证结论。

## TraceLens 的实际集成

第一条命令使用[合成 trace](../examples/README.md)检查报告接口；后两条需换成当前任务的真实 trace 和请求配置，示例报告不构成训练性能证据。

```bash
hcu-trainflow --workspace .work/analysis tracelens-report examples/tracelens-trace.json --project . --rank 0
hcu-trainflow --workspace .work/analysis tracelens-collective '/private/traces/rank*.json' --project . --world-size 8
hcu-trainflow --workspace .work/analysis tracelens-analyze request.json --project .
```

单 rank 支持 PyTorch JSON 与 `.json.gz`，保存 native CSV、stdout/stderr、请求参数及 `report.json`；报告记录输入哈希和锁定的 TraceLens 提交。输出总在 workspace 内的新目录，不覆盖旧结果。`generated` 只表示产生了非空报告，完整训练结论仍需稳态窗口、实际 process groups、shape 与上限模型。

受管的报告和高级分析 worker 将 Python 临时文件、Matplotlib/XDG 缓存及 trace 转换缓存定向到该次输出目录，并关闭 Python 字节码写入；不修改主进程的环境或 `HOME`。其他训练/采集工具的输出仍按[写入边界](workspace-boundaries.md)在实际启动配方中核对，不宣称任意子进程已被沙箱隔离。

集成采用固定 checkout 的上游 Python report API，在独立进程执行。HCU fork 已修复本机复现的 Windows CSV 字段上限导入问题，原生 CLI 也可使用；TrainFlow 继续复用报告 API，不做全局 monkey patch。缺依赖、运行失败、超时或空表均保留失败信息，不降级伪报成功。

未提供匹配的 `--gpu-arch-json` 时不选择内置 AMD/NV 架构峰值。JSON 格式参考锁定 TraceLens 的 PerfModel/arch 定义，参数必须来自实际 HCU 环境；TrainFlow 的非通信热点建模仍单独进行。多 rank 工具要求完整 `0..world_size-1` 文件；“每个并行域至少两个 rank”的采样契约不代表可以自动运行要求全 rank 的报告。

### 完整上游能力的入口

fork 保留原有模块、API 和 19 个上游 console 命令；HCU 扩展通过 Python 模块及 `tracelens-analyze` 调用。统一分析另提供 split（明确训练步）、merge（实际 rank 合并）和 compare（TraceDiff + 表对比），与 Graph、Roofline、Agent、hipprof/pftrace、XProf/XCompute、EventReplay 的具体选择与实测边界见 [HCU 分析契约](tracelens-analysis.md)。其他原生工具仍可直接使用：

| 需求 | 上游入口 |
| --- | --- |
| trace 质量与空闲分解 | 受管 `tracelens-report --detailed-checks --idle-analysis`，按需加 `--augment-idle-trace` |
| YAML 批量训练、推理与对比报告 | `TraceLens_generate_perf_report_from_config --config run.yaml`，HCU job 配置 `gpu_arch_json_path` |
| JAX HLO 差异 | `TraceLens_generate_trace_diff_jax`，需要 `jax` extra 和兼容 XPlane 数据 |
| 模型图与 Roofline 投影 | `TraceLens_visualize_model_in_explorer`（别名 `visualize_model_in_explorer`）、`TraceLens_model_roofline_projection`、`TraceLens_e2e_roofline_plot` |
| 优化前后报告对比 | 受管 `compare`；原生 `TraceLens_compare_perf_reports_pytorch` / `TraceDiff` |
| graph / 推理剖面 | `TraceLens_generate_perf_report_pytorch_inference` |
| trace 分段、多 rank 展示、报告索引 | 受管 `split` / `merge`；原生 `TraceLens_split_trace`、`TraceFuse`、`TraceLens_trace_index` |
| kernel 源码定位 | `TraceLens_resolve_kernel_source` |
| roofline、算子模型与回放 | `PerfModel`、`EventReplay` Python API |
| JAX、rocprofv3、pftrace HIP/HSA、内存拷贝、Genesis | 对应原生 report 命令，参数和格式以该版本文档为准 |
| Agent 分析和扩展 | 上游 Agent 目录及 optional extras，按需要配置 |

受管 checkout 包含 `TraceLens/`、`docs/` 和源码专用 `tracelens_patch/`。后者不随 wheel 分发，使用时从锁定源码树核对补丁与框架版本，保留原件。普通报告不需要 Visualizer 或 JAX。需要图可视化时在兼容环境核对 `Visualizer` extra，沿用站点 HIP Torch/Triton。HCU fork 在生成安装元数据时不查询 CPU wheel 索引。模型投影使用获准的 HCU 架构文件（`--gpu-arch-json-path`），缺少对应精度、带宽或算子映射时保留缺口。静态预测与实测区分记录。

统一入口外的原生工具不自动继承任务权限或归档；执行时使用任务私有目录并保留命令、版本和证据。HCU hipprof 与 XProf/XCompute 使用各自明确的适配器，不伪装成 rocprofv3 输入。已做真实 gfx936 资格测试的能力与尚未覆盖的平台/功能分开记录，不能用 help/import 代替真实分析。详见 fork 的 [能力与维护说明](https://github.com/yuguo-Jack/TraceLens/blob/hcu/docs/hcu-integration.md)。

官方上游与固定 HCU fork 的原生细节可能不同。例如当前上游 compare 的 `--sheets all` 可跳过缺失的 kernel_summary，而现用 HCU fork 的该原生默认仍要求此表；TrainFlow 受管 compare 会先显式生成该表。消费外部报告时按所用版本和实际已有表选择，不把跳过可选表推成完整分析已通过。split 使用回执的实际 output_path；不同版本的范围文件名不同，不能自行拼接。官方微基准的 AMD 架构/低精度上限启发式也不自动成为 HCU 架构资格，仍按实际 ISA、计算精度与有效实测核对。

## 更新与回退

1. TraceLens 同时查看 AMD 上游与 HCU fork 的差异、实际脚本/API；新版本可能修改报告字段、Skill 步骤和依赖。优先复用现有模块及扩展接口；需要核心修改时保留复现证据与回归。
2. 经复核修改 manifest 的固定 commit，同时复核 integration_contracts 中的接口文档并更新 reviewed_commit，然后只同步选定依赖；dirty checkout 会阻止覆盖。该绑定验证工具锁与接口维护状态，不要求采集 HCU fork 的仓库 Wiki。
3. TraceLens 重新安装同一 Python，跑合成报告及目标 trace；算子 Skill 重新校验，再显式安装替换。
4. 涉及 HCU-Knowledge 时按用户授权单独更新，使用它自己的安装/迁移/校验流程。
5. 提交清单、相关用法和验证记录。需要回退时保留当前 checkout，在任务工作空间另建包含已核实旧锁及对应固定源码/制品的隔离副本，按完整安装协议验证包、接口、依赖和 Skill 后再切换选定安装；已有 checkout 的祖先保护继续生效。正在运行的训练任务继续保留原来的源码和环境快照。

网络不稳定可在诊断 Git 网络后重试，必要时使用 Git 的 HTTP/1.1 配置；不要为方便把第三方 checkout 改为不明来源或把认证写进 URL。

## 训练环境中的 HCU 库

TE、Flash-Train、HCU Primus Turbo、RCCL、rocSHMEM、DeepEP、UCCL、UltraEP、MoonEP等按实际模型和瓶颈选择；它们不是本地主控安装时统一替换的依赖。先查HCU大知识库，再核对活动分支与镜像ABI，必要时在任务隔离前缀/容器构建候选，保留旧制品。接口、验证与PR归属见[工程联动](../skills/hcu-train-analyze-and-optimize/references/hcu-library-integration.md)。

## CI 的变更范围

所有 push/PR 都运行范围分类、实际知识/文档/阅读资源检查和最终 CI result 汇总。软件、存储协议、测试、依赖锁或未知路径变化运行 Windows/Ubuntu 与 Python 3.10/3.12 完整矩阵；仅资料/Markdown/Skill 指引变化运行相关知识、路由、文档和安装契约回归。无法取得可靠 Git 差异时保守跑完整矩阵；不以整个 workflow 的 paths 过滤留下待定检查。CI 不访问私有 HCU 原件，也不替代现场硬件验证。
