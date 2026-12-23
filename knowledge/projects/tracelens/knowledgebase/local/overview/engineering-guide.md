---
id: tooling/tracelens
title: TraceLens 复用接口与训练补充信息
engine: tooling
stages:
- optimize
visibility: public
review_level: selected-source-reading
runtime_validated: false
reviewed_on: '2026-12-23'
retrieved_on: '2026-12-23'
sources:
- source: amd-agi-tracelens
  path: setup.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: dfb945fa7f3de359e711a05ebcaa6757d814af61963e89126409c227a6320505
- source: amd-agi-tracelens
  path: TraceLens/Reporting/generate_perf_report_pytorch.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: 5811e3b4d77f75c9ebc8d823d8ff5e644fc9837ed687e0a83a0f22a7075a9b74
- source: amd-agi-tracelens
  path: docs/how-to/collective-report.md
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: 5e593b974ec752c8b43b4f5babd2edc86e3eed19cefcbcb63b05ca55de0d36ce
- source: amd-agi-tracelens
  path: TraceLens/PerfModel/benchmarking/fp4fp6_helpers.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: 26853c27b4d3f8f6a79fd28724358e80a7ed1281222adad996220f0865a565f7
- source: amd-agi-tracelens
  path: TraceLens/PerfModel/benchmarking/microbench.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: ba2e720e8741fd96784a9b0c166f000b980b3331605a0ceb719f366bc9ad0c3b
- source: amd-agi-tracelens
  path: TraceLens/PerfModel/benchmarking/microbench_utils.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: d9469794e4fea032d8c72e5cc4d5c5708a8c1bbac3cb3d556149dce4802c808d
- source: amd-agi-tracelens
  path: TraceLens/PerfModel/extensions/moe_perf_model_extensions.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: c9ca3842a2c39f1fabe282b46a65dd652a98696df7fc95b530f77297c5c45240
- source: amd-agi-tracelens
  path: TraceLens/Reporting/compare_perf_reports_pytorch.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: db66408515d249574ececabcc6a219f70f48d77a916d40150228a75ad3827ff6
- source: amd-agi-tracelens
  path: TraceLens/TraceUtils/utils/trace_extraction.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: c6a6d7048e96a43fef58317ca2a1d052e04e87aabc80b875d26abb767c97945b
- source: amd-agi-tracelens
  path: tests/test_compare_perf_reports.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: 91cce7a4a15680a1f3223929fdb09bf503112fdae109b268165076ba90669dc9
- source: amd-agi-tracelens
  path: tests/test_perfmodel_benchmarking.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: 058582281f1086ce14b19918114ecbf3dc1ad6ae08e58b56e191241be0a5f77c
- source: amd-agi-tracelens
  path: tests/test_perfmodel_extensions.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: f6a6b243fe6866a826725d932f08ed323665d65bf5888e029fff28c6e722cd9b
- source: amd-agi-tracelens
  path: README.md
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: 2dc0c8abdfdc4c6bcdff7df203b6000ea4995a1450a5e7539c7152b1e45009f0
- source: amd-agi-tracelens
  path: TraceLens/Agent/Analysis/utils/deterministic_fallback.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: 101c7faccd755c0b5aad5cb50cbf583f3f9ab1e97993e9df0de8d3bf4c8d1143
- source: amd-agi-tracelens
  path: TraceLens/Trace2Tree/trace_capture_merge_experimental.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: 61a0b517c4be6782df98230bca6183b6eee9e948c31ea5f9f31ae4e19a75a777
- source: amd-agi-tracelens
  path: TraceLens/TraceUtils/split_trace/main.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: 835cd090be6ebe29185414e3ece0519137474e0cde1e3bbf6e5509e3ae0eaa7b
- source: amd-agi-tracelens
  path: TraceLens/Trace2Tree/trace_to_tree.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: 2e4553a9c116e5516bf11c4f896b2f1408c46ef2159d8c89918d6e39d01cb245
- source: amd-agi-tracelens
  path: TraceLens/Reporting/generate_multi_rank_collective_report_pytorch.py
  commit: 90f2f6f58210d1828c5eca6949b1dce7d2525fa7
  sha256: 0566e1ecf0606f7f39e22e99d1c264ea104ebee65f8e574b48d98f178338adf3
- source: amd-agi-tracelens
  path: README.md
  commit: 5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973
  sha256: dcde1916e0232c58b0f5e5ab96b6a7efea0f8caa9c99a47667cdb6fae13afd93
- source: amd-agi-tracelens
  path: TraceLens/Agent/Analysis/utils/deterministic_fallback.py
  commit: 5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973
  sha256: d959598ee2aa2440485556e3b0ee6f22bbce80e2f0394ded200beb5fbff5f54e
- source: amd-agi-tracelens
  path: TraceLens/PerfModel/benchmarking/microbench.py
  commit: 5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973
  sha256: 72b6d4bbf84758ef267c5a5f648fbb91a0c08d0a37617d18a5e663b8434855bd
- source: amd-agi-tracelens
  path: TraceLens/PerfModel/benchmarking/microbench_utils.py
  commit: 5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973
  sha256: 5b8394393e2d5fbf956a2366d6b06d37b35aa2d158153c2fb12873118a3016d3
- source: amd-agi-tracelens
  path: TraceLens/PerfModel/extensions/moe_perf_model_extensions.py
  commit: 5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973
  sha256: 16ac3c4b91c394dcc7efb84906ea59fb171e7d1cd17105de6eadd0da52f005dc
- source: amd-agi-tracelens
  path: TraceLens/Reporting/generate_perf_report_pytorch.py
  commit: 5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973
  sha256: 75b82f531f645eb4d22870bb67707bab1c95d15147b22f536ed4097242dff9e1
- source: amd-agi-tracelens
  path: TraceLens/Reporting/reporting_utils.py
  commit: 5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973
  sha256: f91e56b2ee98aded09b0c849f4f59cf90e9b3cf7bee3ff5df7af55bf8597fd0a
- source: amd-agi-tracelens
  path: TraceLens/Trace2Tree/trace_capture_merge_experimental.py
  commit: 5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973
  sha256: ce50e73c4f1f2290a29722e63cef38c7817450340c022e9855ac8bee6d169598
- source: amd-agi-tracelens
  path: TraceLens/Trace2Tree/trace_to_tree.py
  commit: 5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973
  sha256: 847f9a6ed2bf43b704f102c95de923ca0451d7cb0497f416e3060f8b0e1fca0f
- source: amd-agi-tracelens
  path: TraceLens/TraceUtils/split_trace/main.py
  commit: 5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973
  sha256: 0bf0d4473b8167a20f37e71ccfe072f52642e96ff9c2407d6d4028d368d61c42
- source: amd-agi-tracelens
  path: setup.py
  commit: 5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973
  sha256: 268b667c54c9f345c4585e0f30b9be1ed9dce57366d9557b2eb5b21f36d33ddc
- source: amd-agi-tracelens
  path: tests/test_perfmodel_benchmarking.py
  commit: 5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973
  sha256: cb4e93ead722d1b37662072ac19a80c362118e46dbea66a11180cbfc2cb3c7ab
- source: amd-agi-tracelens
  path: tests/test_perfmodel_extensions.py
  commit: 5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973
  sha256: cebacbfe7eb957e48c49b11711d831e23ab5b55d251c75a9280b5c24a643e329
- source: amd-agi-tracelens
  path: TraceLens/Trace2Tree/trace_capture_merge_experimental.py
  commit: e98de7ad1ae39dddc7587fc30965265fa9b306b5
  sha256: 0f89703b38bbf0e56abd8e38a631928e562fc1f0d69da4c250507d13c3ecb307
- source: amd-agi-tracelens
  path: tests/test_perfmodel_extensions.py
  commit: e98de7ad1ae39dddc7587fc30965265fa9b306b5
  sha256: 59633ff104d850f445ba12b55691be845bbedef8501297ff0dff222e36404133
- source: amd-agi-tracelens
  path: setup.py
  commit: ea12c990d9f887b67200c1790786f499f7d3f4da
  sha256: af8fffb51ae001a44a302f341243f11c41c51ba1bd92101502062aa1c59007b6
- source: amd-agi-tracelens
  path: TraceLens/TraceUtils/split_trace/main.py
  commit: ea12c990d9f887b67200c1790786f499f7d3f4da
  sha256: 8ed10d3b79b925e2fb506ce27830b6753806ab14bf7a3736a394ae997bc03c4d
- source: amd-agi-tracelens
  path: TraceLens/Trace2Tree/trace_capture_merge_experimental.py
  commit: ea12c990d9f887b67200c1790786f499f7d3f4da
  sha256: 88a0632720501c83ec4e806cb3251331516b980a09df89d55f86729361a50a68
- source: amd-agi-tracelens
  path: TraceLens/PerfModel/extensions/moe_perf_model_extensions.py
  commit: ea12c990d9f887b67200c1790786f499f7d3f4da
  sha256: ce1808c1afd6f47a62ecf2762b4c655f50b66adb0984247d0b4bbf13116df915
- source: amd-agi-tracelens
  path: TraceLens/Agent/Analysis/skills/analysis-orchestrator/reference.md
  commit: 5b44f45f4d83a9ff7650a98e26f320075a88e9b3
  sha256: 421646c0740190a2357f5e5d02516b1868ef1112af6ffbeb236c36f47feb6662
- source: amd-agi-tracelens
  path: TraceLens/PerfModel/extensions/perf_model_extensions.py
  commit: 5b44f45f4d83a9ff7650a98e26f320075a88e9b3
  sha256: 4a1d4d300483751db93065421ed041595678e1af9df921fe988b9a631e866cde
- source: amd-agi-tracelens
  path: TraceLens/PerfModel/extensions/rmsnorm_perf_model_extensions.py
  commit: 5b44f45f4d83a9ff7650a98e26f320075a88e9b3
  sha256: b36686c5d61fe6ad427c098d105939a04e73e713ee411337cce1ae2dde501af2
- source: amd-agi-tracelens
  path: TraceLens/Reporting/generate_perf_report_from_config.py
  commit: 5b44f45f4d83a9ff7650a98e26f320075a88e9b3
  sha256: 61df4cbc10ea053237a4a124a07dd1bda0ce2b5f2537a9c65eb4cd4a6d01ea7b
- source: amd-agi-tracelens
  path: TraceLens/Reporting/generate_trace_diff_jax.py
  commit: 5b44f45f4d83a9ff7650a98e26f320075a88e9b3
  sha256: 731afe383c26b5c72d512fdd1272f6dea05fb924e4f54dcefab842f82ae4f9cb
- source: amd-agi-tracelens
  path: TraceLens/Trace2Tree/trace_capture_merge_experimental.py
  commit: 5b44f45f4d83a9ff7650a98e26f320075a88e9b3
  sha256: de33e216753ee7fc05b89f4357ceff4a24cae298230935742c86a4a28d4e639a
- source: amd-agi-tracelens
  path: TraceLens/TraceUtils/utils/detect_utils.py
  commit: 5b44f45f4d83a9ff7650a98e26f320075a88e9b3
  sha256: 6329339c5f30418537a58c3aac978ac26845b2255bf36af5eccac25cbbf6499c
- source: amd-agi-tracelens
  path: TraceLens/TraceUtils/utils/trace_check.py
  commit: 5b44f45f4d83a9ff7650a98e26f320075a88e9b3
  sha256: 42520edb8dd3b43294ef8e3ee84a0b7f53abe929b769ab11c76f760129d0e011
- source: amd-agi-tracelens
  path: docs/how-to/analyze-idle-time.md
  commit: 5b44f45f4d83a9ff7650a98e26f320075a88e9b3
  sha256: 50acee091af944aae7b73b4be330d707953c75bf00cf6028a59b3936f13e39a4
- source: amd-agi-tracelens
  path: docs/how-to/compare-traces.md
  commit: 5b44f45f4d83a9ff7650a98e26f320075a88e9b3
  sha256: 06a3e4cc1c54529c02c64feae6414647263caaa42d1c235ba6a5eaa8a42541ff
- source: amd-agi-tracelens
  path: docs/how-to/visualize-model.md
  commit: 5b44f45f4d83a9ff7650a98e26f320075a88e9b3
  sha256: c9d643af609a6e26e8e7cf987f8832d51c49b9b5f99b800c1a1a1ad914f06025
- source: amd-agi-tracelens
  path: setup.py
  commit: 5b44f45f4d83a9ff7650a98e26f320075a88e9b3
  sha256: e1df4d12a9b300d44a12ee36fa6096ab94cbdf76debf58b97aab6b4cfa40977c
- source: amd-agi-tracelens
  path: tests/test_perfmodel_extensions.py
  commit: 5b44f45f4d83a9ff7650a98e26f320075a88e9b3
  sha256: c42d9c8e1262b63d294aa21e65eda28bca3294bbd2af4cf25f9ef7c10f283be5
---

# TraceLens 官方分析机制与阅读路线


## 训练步边界与新增分析路径

2026-12-23 核对 [`5b44f45`](https://github.com/AMD-AGI/TraceLens/commit/5b44f45f4d83a9ff7650a98e26f320075a88e9b3) 的 29 条登记路径。下面说明相对 `ea12c990` 的调用变化及 TrainFlow 使用边界，历史章节保留各自固定版本。

- **切段与图归属。** GPU 时间跨度可能早于该步发射的 kernel 结束。[检测器](https://github.com/AMD-AGI/TraceLens/blob/5b44f45f4d83a9ff7650a98e26f320075a88e9b3/TraceLens/TraceUtils/utils/detect_utils.py)比较按跨度和按发射关联得到的工作量。嵌套标签下，未归入正常 execution root 的 launch 交给[最内层 step 标签](https://github.com/AMD-AGI/TraceLens/blob/5b44f45f4d83a9ff7650a98e26f320075a88e9b3/TraceLens/Trace2Tree/trace_capture_merge_experimental.py)。复核跨界 kernel、单次归属、切段前后调用数与 busy 时间。训练 Graph 仍须提供实际特化及独立 replay 映射。
- **JAX 调用比较。** [JaxTraceDiff](https://github.com/AMD-AGI/TraceLens/blob/5b44f45f4d83a9ff7650a98e26f320075a88e9b3/docs/how-to/compare-traces.md) 比较 XPlane 中的 HLO 程序，利用 op 类型和 scope 对齐。先核对编译图与输入，再看未对齐项和通信。PyTorch 仍用 TraceDiff 和报告对比，不能把 host 调用树规则套给 JAX。
- **Qwen4 n-gram embedding。** [ple_gate](https://github.com/AMD-AGI/TraceLens/blob/5b44f45f4d83a9ff7650a98e26f320075a88e9b3/TraceLens/PerfModel/extensions/rmsnorm_perf_model_extensions.py) 涉及归一化、点积、门控及输出流量。[ple_conv](https://github.com/AMD-AGI/TraceLens/blob/5b44f45f4d83a9ff7650a98e26f320075a88e9b3/TraceLens/PerfModel/extensions/perf_model_extensions.py) 还要核对扩张卷积、滑窗状态及可选残差。decode 在 kernel 内移位，prefill 和推测执行另有状态回写。按实际分派确认归属，避免漏计回写或把同一份流量重复计入。模型覆盖不证明 HCU 已有对应实现或达峰。
- **分析入口。** 从[配置报告](https://github.com/AMD-AGI/TraceLens/blob/5b44f45f4d83a9ff7650a98e26f320075a88e9b3/TraceLens/Reporting/generate_perf_report_from_config.py)逐个绑定 job、输入和架构。用[质量检查](https://github.com/AMD-AGI/TraceLens/blob/5b44f45f4d83a9ff7650a98e26f320075a88e9b3/TraceLens/TraceUtils/utils/trace_check.py)和[空闲分析](https://github.com/AMD-AGI/TraceLens/blob/5b44f45f4d83a9ff7650a98e26f320075a88e9b3/docs/how-to/analyze-idle-time.md)识别缺栈、缺 shape 及发射间隔。[模型可视化](https://github.com/AMD-AGI/TraceLens/blob/5b44f45f4d83a9ff7650a98e26f320075a88e9b3/docs/how-to/visualize-model.md)用于理解结构与条件预测。Agent 的命令与默认值查[当前编排说明](https://github.com/AMD-AGI/TraceLens/blob/5b44f45f4d83a9ff7650a98e26f320075a88e9b3/TraceLens/Agent/Analysis/skills/analysis-orchestrator/reference.md)和各入口帮助，不从旧提示词抄命令。

## split trace 的退出状态与图事件归因

固定 `ea12c990` 的 `TraceLens_split_trace` console entry 改到 `main:cli`，包装器调用 `main()` 后返回 None，避免把业务返回对象传给 `sys.exit`。调用方仍应同时检查退出状态、产物和实际事件覆盖。wheel 不再包含依赖 checkout 旁置文件的 `tracelens_patch`，需要 patch 时核对源码工作树。

图 capture/replay 的名称归一化、Memcpy/Memset 分组、有限向前匹配及嵌套 execution root 的唯一归属已调整，切窗首段没有完整 scheduler root 时可回到 step 标记。重做关联后分别记录匹配率、重复事件和缺失 shape，不能把改进后的关联直接当成性能提升。新的 MoE stage-1 模型覆盖融合 gate/up 与激活，缺可用 shape 时不生成性能数值，backward 仍无定义。

[setup.py](https://github.com/AMD-AGI/TraceLens/blob/ea12c990d9f887b67200c1790786f499f7d3f4da/setup.py) [TraceLens/TraceUtils/split_trace/main.py](https://github.com/AMD-AGI/TraceLens/blob/ea12c990d9f887b67200c1790786f499f7d3f4da/TraceLens/TraceUtils/split_trace/main.py) [TraceLens/Trace2Tree/trace_capture_merge_experimental.py](https://github.com/AMD-AGI/TraceLens/blob/ea12c990d9f887b67200c1790786f499f7d3f4da/TraceLens/Trace2Tree/trace_capture_merge_experimental.py) [TraceLens/PerfModel/extensions/moe_perf_model_extensions.py](https://github.com/AMD-AGI/TraceLens/blob/ea12c990d9f887b67200c1790786f499f7d3f4da/TraceLens/PerfModel/extensions/moe_perf_model_extensions.py)

本节依据所列固定源码与文档，未执行目标设备测试。以下既有章节保留各自注明的版本和验证范围。

## 定位和源码组织

本项目维护 **AMD-AGI/TraceLens 官方上游**，用于理解 profile 的报告、归因、比较与性能模型。`Reporting/` 组织报告入口，`Trace2Tree/` 关联调用与 GPU 事件，`TreePerf/` 汇总算子和 kernel，`PerfModel/` 提供条件性能模型，`EventReplay/` 处理支持的事件回放，`Agent/Analysis/` 提供分析材料与约束。完整文件路径见[固定源码地图](../../upstream/source-map/amd-agi-tracelens.md)，不要把目录存在视为所有硬件都支持。

## 安装、报告和测试入口

从[官方 README](../../upstream/docs/amd-agi-tracelens/README.md.md)和固定 `setup.py` 核对依赖与 entry points；原生 PyTorch 报告入口是 `TraceLens/Reporting/generate_perf_report_pytorch.py`。输入类型、输出选项和当前签名以[PyTorch 报告教程](../../upstream/docs/amd-agi-tracelens/docs/how-to/generate-perf-report-pytorch.md.md)及对应源码为准。先用完整、有限的已知 trace 核对事件数、单位、时间窗口及缺失关联，再使用报告解释训练性能。

多 rank 通信使用[collective 教程](../../upstream/docs/amd-agi-tracelens/docs/how-to/collective-report.md.md)：保留 group/rank、消息量及同步等待，不能把不同通信域直接合并。训练步、optimizer、数据/保存活动是否在窗口内必须明示，GPU 时长之和不能作为端到端墙钟。

## 早期版本的接口变化

当时登记路径固定为官方 `5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973`，日期为 2026-11-27；此前 `7bef443` / `90f2f6f` 的固定接口观察仍保留。PyTorch `generate_perf_report_pytorch` 已移除 `python_path` 与旧 `enable_origami`，改为两个默认 False 的 `enable_origami_gemm` / `enable_origami_sdpa_tile`；CLI 分别为 `--enable-origami-gemm` / `--enable-origami-sdpa-tile`，仍要求合适的 GPU arch。GEMM 预测列和按 tile GEMM 建模的 SDPA 预测不同，不能把预测时间当作实测或混合使用旧参数。

extension loader 新增 `external_op_projection`，以及必须为 dict 的 `op_projections` / `kernel_filters`，逐 label 注册；原有 tree postprocess、perf model 和类别 hook 仍有各自作用。extension 是可执行 Python，固定来源和适用版本，不能把动态注册结果当作所有算子的默认模型。

`setup.py` 引入 config-driven report、Model Explorer、模型 Roofline 投影与 `Visualizer` extra。HCU 已合入这些原生入口。模型依赖、硬件投影及真实采集分别验证，受管命令仅接收已定义的参数。

## 新增 idle 诊断与安装副作用

PyTorch report 新增 `enable_idle_analysis`、`enable_augmented_trace` 和 `idle_launch_latency_us`，前两项默认关闭。启用 idle 后增加 idle overview/groups/intervals；augmented trace 也须在 idle 路径中生成。launch latency 是分析输入的阈值，不是目标 HCU 的实测延迟或端到端瓶颈证明；对输入缺失和跨 rank 等待仍保留未知。`include_call_stack` 对 idle interval 的同步和覆盖调用栈有独立含义，不把一个调用栈直接当作因果归属。

报告调用 `trace_check.run_trace_checks(..., pre_report=False)`，输出层可写累计检查 JSON；无架构参数时 `reporting_utils.resolve_gpu_arch` 发出日志并省略 Roofline，不选择默认 GPU。诊断日志、检查文件、非空表与完成内容复核是不同状态。TrainFlow 的 `tracelens-report` 保存检查回执，可选 `--idle-analysis` 与 `--augment-idle-trace`。仍需核对缺样、覆盖率和训练资格。

官方 `setup.py` 在生成安装元数据时可能为 Visualizer 查询 CPU wheel 索引。HCU fork 已将 Torch 保留为可选依赖，不会在生成元数据时选择 CPU wheel。更新前核对实际包来源与站点的 HIP 构建。

## 机制与性能判读

| 问题 | 官方阅读入口 | 判断边界 |
| --- | --- | --- |
| op 到 GPU kernel 的归因 | [Trace2Tree](../../upstream/docs/amd-agi-tracelens/docs/conceptual/trace2tree.md.md)、[shape metadata](../../upstream/docs/amd-agi-tracelens/docs/conceptual/shape-metadata.md.md) | 缺失关联、shape 或调用栈要保留未知，不能凭 kernel 名填造输入 |
| 候选前后变化 | [TraceDiff](../../upstream/docs/amd-agi-tracelens/docs/how-to/compare-traces.md.md) | 配对相同窗口、配置和 profiler 设置；分布式关键路径需要独立证据 |
| GEMM / 条件上限 | [GEMM 分析](../../upstream/docs/amd-agi-tracelens/docs/conceptual/gemm-analysis.md.md)、[Triton 性能模型](../../upstream/docs/amd-agi-tracelens/docs/conceptual/triton-perf-model-walkthrough.md.md) | dtype、shape、布局、读写流量和硬件峰值决定条件；模型差距不是端到端可得加速 |
| 模型内干扰与孤立执行 | [EventReplay](../../upstream/docs/amd-agi-tracelens/docs/how-to/event-replay.md.md) | 检查参数与状态能否复现；同步单测和异步训练时间需对齐范围 |
| Agent 分析 | [官方 Agent 教程](../../upstream/docs/amd-agi-tracelens/docs/how-to/agent.md.md) | 脚本输出是分析输入；结论仍需查证原件、未知项和数值边界 |

## 当前分析与微基准的细化边界

MoE performance model 必须按具体类确认计算精度：W4A16 GPTQ/AWQ 用激活 dtype，FlyDSL A4W4 与新 OPUS A8W4 stage1 有自身 MXFP4 建模规则，不能把“存储4 bit”或“取两输入较宽者”推广为所有 kernel 的统一上限。microbench 的 MXFP4/6 会在可整除 shape 的有限 tile 中取最佳值，编译/launch 失败的 tile 被跳过，全部适用 tile 失败会报错；保存实际 shape、配置和失败项，不能把最佳 tile 视为任何 shape 的通用吞吐。

原有 CDNA/通用路径的 `NATIVE_MX_GFX_ARCHS` 只列 gfx950，其他非空 gfx 用 FP16/BF16 peak 作为 MX 上限；本轮 gfx11/12 改走下述独立 RDNA 协议，不能再将该 fallback 句子推广到所有设备。HCU 必须核对目标 ISA、实际计算精度和设备实测，不按同名 gfx 字符串或低精度存储宽度自动套用该规则。arch JSON 的峰值、带宽和容量也已保留一位小数，消费者应按有限有效数值读取，不要求整数或把 0.0 哨兵作为有效性能基准。

当前官方 compare 的 `--sheets all` 可跳过未生成的 kernel_summary；显式要求该表仍报错并提示生成时启用。split 输出增加 `busy_ratio=GPU忙区间/所选GPU跨度`，合并范围文件名改用连字符；这不是完整训练墙钟占比，调用者应读取返回的实际 output_path，不能拼旧文件名或据 busy_ratio 推断分布式利用率。对应报告/模型单测是阅读与回归入口，本轮未执行 GPU 微基准。

新增 `moe_opus_stage1_a8w4` 从 packed FP4 权重、scale 与输出形状推导工作量，shape/dtype 不足返回无性能值；活跃专家数仍使用均匀路由的期望估计。`SglangMoeSortingSmall` 区分 compact/distributed 整数排序，`moe_sorting_opus_fwd` 只计实际可能写入的 padded slots、可选 moe buffer/workspace；非 dense 或无法识别的 tensor/布局保留 None。logical batch、捕获 padding、实际 routing 和整数操作不同于 dense GEMM FLOPs，报表比较要固定模型类与这些假设。

MoE 字节模型改用公共 `name2bpe`。当模型已将 K 解包为逻辑值数时，`Float4_e2m1fn_x2` 每逻辑权重取半个字节；仍使用 traced packed-K 的 SGLang 模型保留存储元素宽度，不再额外除二。计算精度与存储宽度继续分别判断；未知 dtype 的处理依具体模型是拒绝、返回空性能值或明确 fallback，不能用一条统一宽度规则覆盖所有类。对应回归中包含 packed dtype/输入别名的检查，本轮未运行这些上游回归。

vector FMA microbench 的 block 改为按 `gcnArchName` 的 gfx target 选择，gfx942/1151/1201 显式登记，未登记目标回落到 2048。这个 launch 配置及按 wave32 推导的注释不是 HCU 最佳配置或架构资格；校准仍保留目标设备、实际计算精度、shape 与测量范围。

### 本轮 RDNA 校准协议

当前 [microbench](https://github.com/AMD-AGI/TraceLens/blob/5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973/TraceLens/PerfModel/benchmarking/microbench.py)按 gfx11/12 分流 RDNA；其原有通用 `do_bench` 计时明确为 mean，并非 median。RDNA 对适用的原生矩阵/向量路径分别测量，对不具原生测量路径的低精度值保留 `derived`、来源键和原因，而非伪装全部实测。原生测量失败会退出且不写 arch JSON；空闲检查无法确认设备状态时拒绝继续，不能把缺遥测当作空闲。

[microbench_utils](https://github.com/AMD-AGI/TraceLens/blob/5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973/TraceLens/PerfModel/benchmarking/microbench_utils.py)及对应回归区分 gfx11 的 FP16/BF16/INT8、gfx12 新增的 FP8 矩阵能力；其他低精度派生值不证明硬件原生支持。RDNA 协议另保存测量窗口、时钟/功耗等遥测与 measured/derived provenance。报告消费者必须沿实际分支解释有效精度和峰值，不能用同名 gfx、派生值或某一协议的热身/取样设置证明 HCU 已校准。本轮只读源码及测试定义，没有执行微基准或更新 HCU fork。

## 多节点降级报告与 split/merge

deterministic fallback 的 Graph coverage gate 现在逐 `node` 计算并采用最差节点，避免一个完整 trace 掩盖另一个节点的缺失。多 trace 报告按 node/op 聚合，门限和 heuristic impact 以各节点时间总和为分母，表内显示本节点占比；Executive Summary 的 Total 是 **node times 的和，非分布式 wall time**。它依赖相邻 `gpu_timeline.csv` 获取每节点时间，对不等长窗口尤其要核对。降级报告只恢复 kernel name/time 等有限项，不能补造 shape、分类或效率，更不能把 heuristic impact 当作实测收益。

官方 split 新增进程内 `split_and_enumerate(...)` / `run(Namespace)`，返回与 execution_details 文件同形的列表，没有提取结果返回空列表；仍会写输出。iteration extraction 同时认可 preferred annotation pattern。HCU fork 保留这两个 API，受管切段经 `cli()` 调用并核对实际范围和事件数。当前 split 与 experimental capture loader 共用 `DataLoader.load_trace_events` 处理事件/元数据，capture loader 传入实际 capture folder 和 framework；不能只检查文件能解析就称捕获恢复完整。

本轮 [experimental capture merge](https://github.com/AMD-AGI/TraceLens/blob/5a5ff7aa1b9b8fea3cc87e9633afb63a4ddae973/TraceLens/Trace2Tree/trace_capture_merge_experimental.py)优先用最内层 `step[EXTEND]` 识别 target root，分开 drafter extend 与普通 draft。target EXTEND 优先 PIECEWISE（token 数），DECODE/VERIFY/TARGET_VERIFY 优先 FULL（padded request 数）；request multiplier 只用于 FULL，两种 batch 单位不能混匹配。同 key 可有多个文件和不同 capture manager；存在目标 mode 时先过滤，再在单源、数量一致时按位置配对，否则按 dispatch count 精确或最近匹配。最近匹配仍是启发式恢复，不能保证 capture 与 replay 真实语义一致；缺 role/batch/源文件、跳过 root、数量差异和 warning/日志必须留作不完整证据。合并后的关联不是原 profiler 已记录的事实，应保存原 trace、capture metadata、匹配方式与失败项。

`trace_to_tree.covering_user_annotation` 现在选择包含整个事件的最紧范围，优先带可解析 sq/sk 的迭代 annotation，并接受事件终点恰好落在 annotation 终点。该选择服务上游事件归属及推理模型的逻辑长度解释，不恢复真实训练状态；TraceLens 训练 Graph 仍须独立满足固定 capture/replay、事件计数和 stream 契约。

## Captured copy 与 replay blit 的配对

官方 merge 会按名称将 capture 里的 Memcpy/Memset 与 replay 里的 Memcpy/copyBuffer 或 Memset/fillBuffer 配对，处理 ROCm 图回放由 blit kernel 展示的情况。检查配对前后的事件顺序、数目与依赖，结合原 trace 复核未映射项。collective 模型新增对 `record_param_comms` 等记录的映射，按原消息类型及字节定义解释估算。TrainFlow 固定的 HCU fork 仍按现行集成契约读取。

[trace_capture_merge_experimental.py](https://github.com/AMD-AGI/TraceLens/blob/e98de7ad1ae39dddc7587fc30965265fa9b306b5/TraceLens/Trace2Tree/trace_capture_merge_experimental.py) · [test_perfmodel_extensions.py](https://github.com/AMD-AGI/TraceLens/blob/e98de7ad1ae39dddc7587fc30965265fa9b306b5/tests/test_perfmodel_extensions.py)

## 未变机制与验证范围

2026-11-27 的 19 条登记文件中有 6 条变化，覆盖 README、两条 microbench 实现、capture merge 和两个性能模型测试；README 的 Python badge 也改为 >=3.10，不能据 badge 代替安装元数据。

本轮复核的 collective report/tutorial、compare report/回归与 FP4/6 microbench helpers 固定对象未变；其 rank/group、缺表显式请求和 tile 失败门禁继续成立。2026-11-18 引入的 deterministic fallback 名称截断及降级比例/阈值显示，本轮内容未变，逐 node 最差 coverage 和 node-time 分母继续有效。报告、MoE 字节模型、annotation 与加载路径分别按各自固定源码解释；没有运行上游测试、GPU replay、微基准或真实多节点训练。普通 PR 继续只做有界发现，不由本页源码阅读宣称历史讨论完整。

## HCU 消费方与更新

上游 rocprof、架构预测、回放或 Graph 能力不自动等于 HCU 可用。HCU fork 的部署、API 适配、真实验证和故障处理统一见[工作流集成契约](../../../../../../docs/tracelens-analysis.md)及[外部入口](../../../../../catalog/external/hcu-tracelens.md)，本页不重复维护该 fork 的代码知识。

上游更新时同时检查调用树语义、报告列与单位、shape 处理、回放约束、性能模型和 Agent 输入。通过固定 PR/head/base 追实现，再在集成层核对是否影响现用 HCU fork；不可直接用 upstream HEAD 替换运行依赖。源码阅读和工具资格测试不构成完整训练精度/收敛通过。

- [README.md](https://github.com/AMD-AGI/TraceLens/blob/90f2f6f58210d1828c5eca6949b1dce7d2525fa7/README.md)

- [TraceLens/Agent/Analysis/utils/deterministic_fallback.py](https://github.com/AMD-AGI/TraceLens/blob/90f2f6f58210d1828c5eca6949b1dce7d2525fa7/TraceLens/Agent/Analysis/utils/deterministic_fallback.py)

- [TraceLens/Trace2Tree/trace_capture_merge_experimental.py](https://github.com/AMD-AGI/TraceLens/blob/90f2f6f58210d1828c5eca6949b1dce7d2525fa7/TraceLens/Trace2Tree/trace_capture_merge_experimental.py)

- [TraceLens/TraceUtils/split_trace/main.py](https://github.com/AMD-AGI/TraceLens/blob/90f2f6f58210d1828c5eca6949b1dce7d2525fa7/TraceLens/TraceUtils/split_trace/main.py)

- [TraceLens/Trace2Tree/trace_to_tree.py](https://github.com/AMD-AGI/TraceLens/blob/90f2f6f58210d1828c5eca6949b1dce7d2525fa7/TraceLens/Trace2Tree/trace_to_tree.py)

- [TraceLens/Reporting/generate_multi_rank_collective_report_pytorch.py](https://github.com/AMD-AGI/TraceLens/blob/90f2f6f58210d1828c5eca6949b1dce7d2525fa7/TraceLens/Reporting/generate_multi_rank_collective_report_pytorch.py)
