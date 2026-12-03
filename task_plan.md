# 2026-11-18 已发布 lite 版本全面复核

用户最新要求两仓再全面 review。本仓基点为已发布 15d94d42d9efd42bd790eb20b8e3d867cb00d0eb / v0.8.3，实际七项 CI 与远端 refs 已核验通过；补充 review 已完成，本次不重启获取或旧发布步骤。

本次证据仅写 .work/comprehensive-review-20261118。主 Agent 验收三个独立范围：状态/恢复调用链、Wiki/原件/来源锁/lite更新、跨仓安装/绑定；已核实范围与授权沿用 docs/workspace-boundaries.md。固定上游输入复用，不刷新大库、不改训练依赖、不执行远端/硬件/故障注入、不重试策略拒绝清理。修复可复现问题、补相关回归、同步受管安装后，按既有授权发布 lite；与 HCU-Knowledge 修复保持独立提交和验收。

历史容错命令复核已于 15d94d4 / v0.8.3 完成；原过程记录保留在该提交及 .work/fault-command-review-20261118，不重复其发布步骤。

本轮三项真实遗漏已修复并独审：启动后控制器错误未决保护、网页原件共享与冷读、同SHA/未apply待审一致性。完整软件1477 passed、4平台条件项skipped；32网页表示强读、3组检索/全文及代次复用、四项结构检查和六Skill/现有0.8.4元数据同步通过。大库联动锁为117087444；未升级训练依赖。准备独立发布lite/v0.8.4，最终refs与精确提交CI见本轮回执。


## 2026-11-18 镜像与工具准备流程补充

范围为当前 lite checkout 的通用流程、Skill、说明与受管本机安装。先主动查询 HCU 大知识库确定镜像来源与配套，再盘点非 Python 工具，接到现有环境验收和模型配方。具体镜像与命令继续从大库和当前来源查证。复核独立 environment、adapt/full、接续与换环境场景，执行文档/结构和完整软件检查，安装同步后发布 lite 与 v0.8.5。验证输出在 .work/comprehensive-review-20261118/environment-preparation。

## 2026-11-27 TrainFlow lite 维护

以独立发布的 HCU-Knowledge `v0.6.8` 为输入，更新 TrainFlow 默认分支 `lite`。按精读范围核对官方来源、内部知识联查入口与实际工作流。先复核采集版本及历史固定材料，再验收本机软件、已安装 Skill 和新检出的 Wiki。远端验证限定本次提交及 `v0.8.6`。复核范围见 [本轮维护回执](knowledge/catalog/review-20261127.json)。

## 2026-12-03 TrainFlow lite 维护

以已独立发布的 HCU-Knowledge v0.7.1 为输入。复核独立 Wiki 来源、实际训练工作流、依赖与本机安装。外部源码沿真实项目和固定版本查证，工作流仅写本仓授权范围。范围和验收见 [维护记录](knowledge/catalog/review-20261203.json)。
