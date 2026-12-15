# 从训练瓶颈追到 HCU 底层库

这是工作流方法导航（不进入 Wiki 检索），具体分支和能力结论来自 HCU-Knowledge 保留报告，尚不代表当前环境已安装或通过训练。完整的选库、源码路径、构建与回归步骤统一维护在 [优化 Skill 的依赖联动指南](../../skills/hcu-train-analyze-and-optimize/references/hcu-library-integration.md)。该指南变更时复核本页，避免知识与执行流程各写一套互相矛盾的规则。

| 实际问题 | 查询入口 | 关键边界 |
| --- | --- | --- |
| 融合算子、Grouped GEMM、低精度、专家计算 | HCU Transformer Engine、Flash-Train、Primus Turbo；Primus/Primus-LM patch 的实际调用 | 先复用已有后端；核对 fwd/bwd、cast/累加精度、真实 dispatch、DTK/CK/AICC 与目标 gfx |
| 集合通信、P2P、CPU proxy 或链路利用率 | HCU RCCL、UCCL | UCCL collective、P2P、EP 是不同路径；不能按仓名整体替换 RCCL |
| MoE token dispatch/combine | HCU DeepEP、UCCL EP、MoonEP | 核对节点范围、dtype、路由顺序、空专家、完成事件和反向。UCCL 低延迟 dedup 需要成对调用并保留匹配的 handle。DeepEP 与 MoonEP 分别按运行版本核对接收回调、event 与 buffer 生命周期 |
| 专家复制、负载重路由、权重与梯度归并 | HCU UltraEP 与实际 rocSHMEM provider | 不等同于单纯 dispatch 库；额外显存与训练状态一致性都要验证 |
| 通算融合、设备侧通信与推进 | HCU rocSHMEM、MORI、Flux 及上列库 | 需要实际 provider、可见性/同步、资源争用和消费者调用链证据 |
| GEMM、编译器或 runtime 本身限制 | HCU rocBLAS/hipBLASLt、CK、AICC/DCC、Galaxy | 同 shape 重现、当前实际分支与加载制品；必要时修改重编，隔离候选依赖 |
| 卷积或其他 MIOpen 热点低效 | HCU MIOpen、实际框架消费者 | 按[数学库调优](../../skills/hcu-train-analyze-and-optimize/references/math-library-tuning.md)比较布局、选优/缓存，提原生 Driver/最小复现；方法与 BLAS bench、rocBLAS 自动选优区分 |

遇到 HCU 问题先用大知识库按报错/符号/shape/gfx/DTK/机制检索，再看实际部署源码。既有证据适用时直接复用；普通查阅不更新大库。没有访问权限、版本未知、接口缺失应形成明确缺口，不用 AMD/NVIDIA 同名工程替代 HCU 支持结论。

版本推进时重新核对来源角色与依赖选择：内部开发线可能已超过公开仓，旧发布分支也可能已迁移；不能把历史主源关系写成永久默认。DeepEP/UltraEP 的当前分支、各自 rocSHMEM 固定提交和实际构建/加载路径分别确认，不能互换 provider 或只改 Python 包。Primus Turbo 的直接 `main_grad` 写入还须验证累加精度、buffer 归属、重复 backward 与图回放期间的宿主状态，详见上列联动指南。

底层库改动与引擎改动使用独立开发 checkout 和可回退制品，避免修改知识库源码缓存或共享 DTK。记录编译版本、ABI、产物哈希与实际加载/dispatch；库单测、同形状实测、引擎集成、profiler-off 性能/显存和阶段 loss 分别验收。最后按目标库规范交付 PR。引擎按[稳定发布与快速适配](engine-delivery-tracks.md)选择发布方案或模型 example/patch 出口；约定主仓整合时再遵守[执行基线与交付顺序](execution-baseline.md)。

训练引擎与容错工程的范围不因新增底层候选而扩大。选择由证据和收益决定，不能为了覆盖表中所有名字而增加安装、重编或实验。

## 先判断分支和实际加载的库

通过 `$hcu-knowledge-search` 查项目的登记版本、默认分支与近 30 天活跃记录。跨版本问题分别读目标分支的固定提交、调用方和测试。同名 fork、近期提交和当前容器中的二进制需要各自核实。普通 PR/MR 先找标题、正文和原页，结论依赖争议或补丁前提时再读相应讨论。

| 从现场出发 | 大库项目 | 最小核对 |
| --- | --- | --- |
| 计算或带宽明显低于预期 | `hip-benchmark` | 对齐设备、频率、case、数据类型、测量单位和工作集。微基准上限不能直接当作模型吞吐目标。 |
| rocBLAS 选解异常 | `rocblas`、`tensile` | 先定位真实 GEMM 调用及 solution，再按架构和版本查主维护仓中的生成逻辑。历史备份只解释旧构建。 |
| GEMM 和通信重叠未生效 | `flux`、`primus-turbo` | 先查安装声明和实际导入。Flux 的 develop-dtk 版本使用 `byte_flux`，再核对原生扩展、collective 的调用位置和数值。Primus Turbo 的通用线与专项线分别查证。 |
