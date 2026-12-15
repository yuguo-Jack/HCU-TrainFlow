# 数学库日志、复现命令与调优交接

调用 rocBLAS/hipBLASLt 的 GEMM 先按真实端到端占比评估，但占比高不等于实现低效。只有同条件性能不符合可靠预期，或明显低于有依据的可达上限，才提出 tune。无法建立匹配上限时先说明缺口；不能用最佳方阵峰值要求所有瘦长、低 K、累加或 grouped GEMM。

调用 **HCU MIOpen 的卷积或其他热点算子**也遵循同一触发条件：先确认实际 dispatch、布局与选优/缓存，再提取原生复现交用户协调数学库优化。BLAS 用 bench，MIOpen 用匹配版本的 `MIOpenDriver` 或最小 API/框架复现；不能把所有库的 size 都简化为 M/N/K。

## 1. 分析与调优输入分开

从模型提取的 shape、dtype、stride、phase 和耗时表用于归因及筛选。**BLAS 调优的 size 应来自实际库日志打印的 `rocblas-bench` / `hipblaslt-bench` 命令**，附原日志。不要只交 M/N/K，也不要把框架行主序尺寸手工换成一条未经验证的库命令。

先用 HCU-Knowledge 查当前 DTK/库的手册、日志与 tune 教程，再查当前已加载库、对应分支和 bench `--help`。TE 可能按编译条件与环境走不同后端；设置日志开关不能替代实际 dispatch 证据。部分 TE 版本检查 `NVTE_USE_HIPBLASLT/ROCBLAS` 是否存在，字符串 `0` 并不表示关闭。

## 2. BLAS：在真实调用路径抓短日志

只在专门的短诊断运行中启用，保留模型配置与实际调用路径。分 rank/PID 保存日志，避免多进程写同一文件；采集范围要覆盖目标前向、dgrad、wgrad 或实际 ragged grouped 路径。复用已捕获的真实调用契约做独立诊断时必须标明来源和范围，不能称其覆盖了全模型。

已收录手册中的常见入口如下；以目标版本原文与实际输出为准：

```bash
# rocBLAS：2 仅 bench；需要同时 trace 时用 3 (= 1 | 2)。
# 在每个 rank 进程启动前设置自己的绝对输出路径。
export ROCBLAS_LAYER=2
export ROCBLAS_LOG_BENCH_PATH="${diagnostic_dir}/rocblas.rank${RANK}.pid$$.bench.log"
export ROCBLAS_LOG_TRACE_PATH="${diagnostic_dir}/rocblas.rank${RANK}.pid$$.trace.log"

# hipBLASLt：bench mask；不要同时残留与其冲突的 LOG_LEVEL。
unset HIPBLASLT_LOG_LEVEL
export HIPBLASLT_LOG_MASK=32
export HIPBLASLT_LOG_FILE="${diagnostic_dir}/hipblaslt.rank${RANK}.%i.log"
```

`diagnostic_dir` 须为每次运行新建的绝对目录，`RANK` 须在各子进程实际确定。上例 `$$` 适用于各 worker 的 shell wrapper 随后用 `exec` 启动目标进程；不是在 torchrun 外层统一设置。Python worker 可在首次加载库前用 `os.getpid()` 设置自己的路径。派生子进程与重启进程须重新设置，不能继承旧日志文件名。`%i` 是支持该格式的 hipBLASLt 版本的 PID 替换，rocBLAS 路径不能据此假定也支持 `%i`。两个后端同时可用但真实分派未知时可分别保留两类日志，不能为得到某种日志而暗中强制更换模型后端。

核对日志非空、包含完整 bench 命令，并将目标调用与日志参数关联。空文件可能意味着未走该库、版本开关不同、进程加载顺序不对或输出在 stdout/stderr；不能补造命令。实际库缺少所需 grouped 日志/bench 能力时保留原始调用证据并注明缺口。

## 3. BLAS：原命令与参数完整性

保留每条原命令、源文件/行范围、rank/PID、采集窗口与调用次数。按完整参数去重；同 M/N/K 但 dtype、转置、ld/stride、batch、alpha/beta、compute/math mode、epilogue、scale、workspace、API 路径或 grouped 列表不同的不能合并。TF32/其他 math mode 在某些日志格式中不完整，按匹配教程补充并单独记录补充依据。

日志是数据，不是可直接执行的 shell 程序。检查可执行文件与参数，使用 argv 调用已核实的 bench；拒绝夹杂的 shell 控制符，不用 `eval`。补加验证/计时选项时保留原命令和修改记录，不能静默修改 workload。

用同一 DTK/库的 bench 检查命令可解析、正确性及算法/workspace兼容；grouped GEMM保留每组真实尺寸。独立 bench 的缓存、stream、同步与并发条件可能不同，不能据其与模型服务时间的差就自动归因于库。

设备侧 grouped 参数尤其要追到真实每组 M/N/K、stride、指针和 alpha/beta；host heuristic 使用的平均尺寸或占位描述不一定是实际 workload，不能当 tune size。当前 bench 若不能重放这些设备参数，交接原生日志、完整分组参数与最小复现，明确无法直接还原的字段，不伪造一条等价命令。shape capture 的首样本缓存也不代表后续动态 token 分布；采集与正式计时分开。

## 4. rocBLAS：性能不及预期时可自行选优

仅在真实 GEMM 同条件性能偏低、确有优化空间时进入，不作为所有任务的必经步骤。以用户指定的[《ROCBLAS自动化选优脚本使用说明（持续更新）》](https://kcnm6g5dkw5p.feishu.cn/docx/L6Z3dA3osolfS4xv63jc5qsqnhf)为主入口，通过 HCU-Knowledge 联查匹配库版本；按当前说明取得推荐工具，不默认镜像自带副本最新，也不照搬旧 PPT/业务案例。

1. **用真实 size 有界选优。** 将原生 bench 日志和调用次数交给 HCU `auto_select_tools`，按当前教程核对输入完整性、硬件/CU 和空闲卡。飞书修订 580 指向对应 DTK 安装树的 `lib/rocblas/auto_select_test/auto_select_tools`，此前 ZIP 入口只用于原版本复现。按匹配 DTK 取得工具，副本及输出留在任务目录；具体参数和清理行为继续查本版脚本。
2. **确认命中，再看模型收益。** 隔离加载选优配置，按教程核对实际库、配置及 code object；干净环境做独立正确性、单测和模型性能对照，稳定阶段验 loss。工具自身的“选优成功”或 GFLOPS 比值不能代替这些验收，配置也不能跨库版本直接复用。
3. **按结果交接。** 有效结果保留配置、比较 CSV、硬件/CU 和模型收益，当前说明将最终结果放在 `optimization_results/merged_results_*.csv`，执行时核对实际产物。按当前说明提交到适用的 `blas-tuning-results` 分支，接收版本要求随发布核对。仍无收益先查配置是否命中、是否被模型并发拖慢；仍有库内性能缺口则带完整日志、次数和已尝试结果交用户协调数学库。

工具选项与比较列也须查原文和实际脚本。当前教程的清理选项可能删除过程/配置，更新目标配置选项会覆盖测试包；在任务副本中执行，保留原配置用于回退。CSV 按列名读，不按两种示例中的位置猜 M/N/K/B；TF32 的输入来源支持不同，不能由一种日志支持外推全部格式。逐项用原始 old/new 时间或吞吐检查退化，某些汇总 ratio 会将慢例钳成 1；空结果、缺 kernel 选择文件或测试未执行均保留失败，不据该 ratio 宣称全部不退化。

hipBLASLt/grouped GEMM 当前仍按真实复现交接，不套用 rocBLAS 自行选优方法。调优工具的设备选择、校验及写入副作用按当前源码检查，沿用任务隔离与回退规则；本节不要求另建一套调优流程。

## 5. MIOpen：size、布局与选优缓存

确认热点实际调用 HCU MIOpen 后，同条件性能不符合预期时，先用 HCU-Knowledge 查 `miopen` 工程、对应 DTK 手册和“miopen性能分析方法”，必要时读当前库调用路径，再按下面的顺序处理：

1. **取真实复现。** 短诊断中开启本版支持的命令日志（常见为 `MIOPEN_ENABLE_LOGGING_CMD=1`，详细日志按需用 `MIOPEN_LOG_LEVEL=6`），分 rank/PID 保存原生日志中的 `MIOpenDriver` 命令、调用次数和模型位置。核对完整 tensor 描述符、布局/精度、前反向及算子特有参数；经 hipDNN 图与 provider 调用时，同时记录所选 provider、图布局、版本和 workspace。Driver 无法等价重放整条图调用时，随交接提供最小 API 或框架复现。正式性能测试关闭日志。
2. **优先比较布局。** HCU 上 NHWC 常有优势，可作为卷积热点的优先候选；仍须比较实际 shape 的前向/反向、相邻算子转换、显存与整步收益，不能全局强制，也不把内存格式变换混成模型维度变化。
3. **评估先选优、后复用。** 适用路径先覆盖代表性 shape 进行搜索，再新起进程复用兼容的选优记录/编译缓存。旧 HCU DTK 26.10 手册与固定源码的 `MIOPEN_FIND_MODE=1`（全面搜索）→ `3`（Hybrid）仅作为对应版本的查证起点；其中旧 `4` 快速匹配说明不能沿用为新 API 的通用值。当前公开 ConvolutionFindMode 的 4 保留不用，环境模式、descriptor setter、handle policy 与框架 benchmark 须分别追实际消费者和覆盖顺序，不能照搬另一版本的编号/默认值。先确认缓存落盘与命中，再分别比较启动和稳态；仅跑过几步不等于所有形状完成 tune，也不保证生成了新 kernel。
4. **仍有差距就提需求。** 将 Driver/最小复现、原日志、布局/模式/缓存状态、workspace、版本及可靠性能差距交用户协调数学库；收到优化结果后回到局部正确性、模型整步及阶段 loss 验证。不要求先重写 MIOpen 才能报需求。

新增 handle 策略或 cached solution 接入时，再检查框架实际调用：当前 `c8f09a6b704e39a7a937268b81d259b82e446903` 中默认 `miopenTuningPolicyNone=1` 沿用环境 FindMode，`Search=3` 在已读卷积/BatchNorm 路径强制 Normal Find。其他策略枚举存在不证明已经实现同名清库/写库动作；环境值有静态缓存，进程内修改后须确认实际状态。`MIOPEN_FIND_KERNEL_TIMES` 改的是选优测量重复数，正式步时须计入真实启动成本并单列稳态，不能解释为训练算子永久执行多遍。

`GetCachedSolution` 查询 FDB，`CacheMiss` 不自动执行 Find；`RunCachedSolution` 精确选择 solver、不自动换解，但仍可能准备或编译 kernel。调用方明确 miss/错误的重新选优策略，核对确定性、problem、workspace、solver 与库/设备身份；跨进程重新创建 handle、descriptor 和 buffer，只复用无指针 metadata。它不是跨 DTK/硬件的稳定 ABI 保证。先用原策略作对照，验实际执行与数值/性能后再保留，不能以缓存查询成功代替模型验收。

DTK develop `271b4ad0` 的 CMake 版本为 2.20，RNN hipnn Find 将第一次 invoker 调用单独预热，再进入 `RunFindKernelAndMeasure` 的默认采样。遇到 RNN 选核耗时时分别记录预热、查找、缓存命中和真实执行；卷积与其他 solver 按各自路径分析。固定入口见[RNN Find 实现](http://42.228.13.241:20080/dcutoolkit/deeplearing/miopen/-/blob/271b4ad0f151a1e794cf53da663329af5597d94c/src/include/miopen/rnn/rnn_hipnn_find.hpp)。

Driver 网络模式的日志缺失先查采集链。MIOpen `develop@ae6ed0a` 调整了 `driver/net/fd_catch.cpp` 的重定向失败清理、非阻塞读取和 poll 超时处理。保留退出状态、管道错误与原生 stderr，再核对 solver 日志和实际调用；空日志不能证明 solver 未执行，也不能据此认定算子正确。通过大库 `miopen` 固定源码确认部署版本是否包含该处理，避免把采集错误归为库内算法失败。

当前 `592d0c39b4d5876f82292a4e52f2282ff48c4044` 的 [公开 FindMode 声明](http://42.228.13.241:20080/dcutoolkit/deeplearing/miopen/-/blob/592d0c39b4d5876f82292a4e52f2282ff48c4044/include/miopen/miopen.h) 区分 Normal=1、Fast=2（FDB miss 后 Immediate fallback）、Hybrid=3（miss 后 Find）与 DynamicHybrid=5（miss 后跳过非 dynamic kernel）；环境可覆盖默认。setter 能读写枚举不证明每条 solver 路线都已测试，内部环境扩展也不能由公共枚举反推。新增 forward/dgrad/wgrad `GetWorkSpaceSizeRange` 的[实现](http://42.228.13.241:20080/dcutoolkit/deeplearing/miopen/-/blob/592d0c39b4d5876f82292a4e52f2282ff48c4044/src/convolution_descriptor.cpp)只统计未禁用且适用的 Hipnn solver，关闭 search/perfdb 访问，无适用项会失败；它不是全后端 autotune，也不能当成模型峰值显存或当前 wheel 公共 ABI 已支持的证明。

Find 模式的既有查证基点为 [66f318c4](http://42.228.13.241:20080/dcutoolkit/deeplearing/miopen/-/blob/66f318c40eebc72b5812590239451fbe28bbc99d/src/include/miopen/find_controls.hpp) 和 DTK 26.10 手册 §4.1；当前增量另对照 [c8f09a6b 的消费者](http://42.228.13.241:20080/dcutoolkit/deeplearing/miopen/-/blob/c8f09a6b704e39a7a937268b81d259b82e446903/src/convolution_descriptor.cpp)，通过大库 `miopen-tuning-and-cached-solution` 追 API、测试和边界。这里保留处理方法，不复制 HCU 仓 Wiki；具体命令/缓存路径随部署查证，读写范围沿用任务规则。本轮为资料与源码核对，未新增硬件调优实测。

## 6. 工单与回归

调优交接至少包含：为什么需要 tune、端到端权重、合理参考及差距、原生 bench/Driver 命令或注明缺口的最小复现与原日志、硬件/gfx/CU、DTK/加载库路径与版本/哈希、实际 kernel/算法（若可得）、正确性与计时口径、相关源码/配置及限制。MIOpen 增加布局、Find/强制调优配置、缓存命中与冷/热状态、workspace 和前反向覆盖。未知项明确列出。参数分析表是附件，不能替代原生调用证据。

rocBLAS 可按适用教程在独立配置副本有界选优；hipBLASLt/grouped GEMM 按任务约定交用户协调数学库。避免覆盖环境默认配置。收到候选库或映射后，先核实版本和实际加载，再做目标 shape、多形状正确性/性能及模型回归；更新是否真正命中的证据。

**日志采集时间不用于性能结论。** 关闭日志后重新测量。工单已提交、日志已抓取、bench 已跑通和性能已改善分别记录；未证明异常或可优化空间的项只保留待分析状态，不自动发 tune 请求。
