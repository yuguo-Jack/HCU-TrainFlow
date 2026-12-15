---
id: official-torchtitan-wiki/cases/kimi-attnres-fusion
title: 案例：Kimi Attention Residual 融合很快，模型却未必更快
engine: torchtitan
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-and-tutorial-reading
runtime_validated: false
reviewed_on: '2026-12-15'
retrieved_on: '2026-11-18'
coverage: Curated source chains and official evidence at a fixed main commit; not
  all models, backends or HCU runtime validated.
sources:
- source: pytorch-torchtitan
  path: torchtitan_recipes/overrides/kimi_attention_residual.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 3782d82d0a72504e572969d3cdf3310dae6b29949910f131d7a9c4cda1a2ea3a
- source: pytorch-torchtitan
  path: torchtitan/models/kimi_k3/model.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 2b08c9a6e05dcc63fd14a5525300f7c63274ee4b08bcee86bd5377d0fa6ecb73
- source: pytorch-torchtitan
  path: torchtitan/models/kimi_k3/flavors.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 1d7238bde8c8868ab66a26cff532adab4600056103167ea9c9ca2362c61e7a77
- source: pytorch-torchtitan
  path: tests/unit_tests/gpu/recipes/test_kimi_attention_residual_override.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 606950a04de407e9aba9fae1f437f3f885976e4effb5f82b0f9610dec29c0ce2
- source: pytorch-torchtitan
  path: tests/unit_tests/gpu/models/kimi_k3/test_kimi_k3_attention_residual.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 8ae33627d41c4de0bb04fdb56e53c15fe979ba1fcd6b49ddb977b2ab5b2c9c41
- source: pytorch-torchtitan
  path: torchtitan/distributed/local_compile.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 258d7980f3a28c310d0fb1a31319c4124677de921de573d6fd22878879a96f93
- source: pytorch-torchtitan
  path: torchtitan_recipes/overrides/kimi_attention_residual.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 8979be57c8330255160a43a95d256d8a447b1d95350f299944cc178803c6936f
- source: pytorch-torchtitan
  path: torchtitan/models/kimi_k3/model.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 193d30294ad0f71c9db8ebd7a1be3e48464622dd0b5a3631e723cd38407b509f
- source: pytorch-torchtitan
  path: torchtitan/models/kimi_k3/flavors.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 0f8966ae361475e48d98e72006ec994fc137ad0a9fe92849f0ee3eb98e7b4bc1
- source: pytorch-torchtitan
  path: torchtitan/distributed/local_compile.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: b58a3f07b2851535630ec46413df47890d4b13922e65c405f65334a4739652eb
- source: pytorch-torchtitan
  path: torchtitan/models/kimi_k3/model.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: dfa21e0543849c12f4a89adba77c0f82eb1f7fb3320deea11f2bcfe2e79e11d1
- source: pytorch-torchtitan
  path: torchtitan/distributed/local_compile.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: c26f2772a7434da873b29538da8405940ac6778684d09a38898375d4cd55d032
pr_sources:
- pr-pytorch--torchtitan-5033
---
# 案例：Kimi Attention Residual 融合很快，模型却未必更快


## 局部编译标记不等于逐位一致

Kimi 的 attention-residual 保留 batch-invariant 标记，但新的 local_compile 接口将它声明为 `is_bitwise=False`。选择 bitwise_only 时这一路走 eager。原融合机制和旧测量继续保留，切换编译模式后按当前模型检查 residual 路径、梯度与阶段 loss，不能以相同函数名沿用逐位一致性结论。

[torchtitan/models/kimi_k3/model.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/models/kimi_k3/model.py) [torchtitan/distributed/local_compile.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/distributed/local_compile.py)

本节按开发主线 `b7708a62` 的固定字节解释，未执行训练或目标设备验收。既有章节的实现和数据仍以各自固定版本为准。

## 瓶颈与实现边界

Kimi K3 Attention Residual 对 residual bank `[T,N,D]` 和可选 partial residual `[T,D]` 做归一化、评分、跨来源 softmax 及加权聚合。eager 路径可能产生多个 kernel 和中间张量。PR #5033 同时提供 local compile 与显式 Triton override，借鉴 FLA AttnRes 算法，并保留其来源/许可说明。

当前入口为 `torchtitan_recipes.overrides.kimi_attention_residual.triton_attention_residual`。源码直接读取模型已有 stride 布局与可选 partial，不先 concat 或大规模转置；kernel 用 FP32 累加/在线 softmax 更新，保存 rstd、logits、logsumexp 等反向所需状态，反向还需正确求输入、projection 和 norm 权重梯度。

这类融合优化的关键不只是少 launch：布局转换、临时张量、稳定 softmax、反向 reduction 与保存张量都在边界内。autotune 参数按维度、来源桶与 partial 条件选择；新 shape/新硬件必须重新确认编译、资源使用和数值。

## 上游独立算子数据

PR 作者报告 H100、BF16、`T_local=2048, N=8, D=7168`、包含 partial 的指定前向+反向测试：

| 实现 | 前向+反向时间 | 增量峰值显存 |
| --- | --- | --- |
| eager | 10.544 ms | 2.980 GiB |
| local compile | 2.470 ms | 1.351 GiB |
| Triton override | 0.723 ms | 0.328 GiB |

上述是作者的特定 shape/NVIDIA 环境数据。本工程未复测，不能直接作为 HCU 上限或预期。

## 为什么仍需端到端验收

同一 PR 的单 H100 debug-model、BF16、2048 tokens、SelectiveAC、关闭 graph 的两组 20-step 实验，按指定稳态窗口报告约：eager 4570 tokens/s、local compile 4795、Triton 4627。虽然独立算子中 Triton 比 local compile 快约 3.41 倍，端到端吞吐却比 local compile 低约 3.5%。

这些数据证明“独立算子最好”不必然是“模型最好”，但仅凭表格不能断言根因就是某种 overlap 或重算。应重采模型 trace，核对调用次数、实际选中的 kernel、保存张量、重算、融合边界、内存压力及测量波动，再决定采用哪条路径。

## 如何复用到 HCU 优化流程

1. 确认目标模型确实调用此模块且占比值得优化；根据真实 T/N/D、partial、dtype、stride、前后向频次建立基线。
2. 先比现有实现、局部编译、已有库融合。需要初始实现时用 baseline Skill，已有 Triton 进入 Triton optimizer；距可达上限仍远且证据支持时再考虑 HIP 实现。
3. 用实际读写量、FP32 reduction/softmax 等工作估计瓶颈；roofline 是有条件的下界/上限，不忽略 reduction、寄存器压力、同步和 launch。
4. 正确性涵盖有/无 partial、不同 N/D、输入及所有权重梯度；对照同 dtype 与高精度 oracle，必要时看误差分布。PR 报告的 FP64/多卡测试作为参考，不冒充本机执行。
5. 回到模型比 step time、峰值、阶段 loss 和正确 backend；保留 local compile/eager 回退。

交付应归到拥有该训练算子/模块的实际工程，并保留参考来源许可。不要为展示融合就自动在所有 recipe 启用 override。

当前测试分别在 `tests/unit_tests/gpu/recipes/test_kimi_attention_residual_override.py` 与 `tests/unit_tests/gpu/models/kimi_k3/test_kimi_k3_attention_residual.py`。前者比较同 dtype 参考与 FP64 golden 的误差、NaN/Inf 分布及梯度，后者检查 local compile 的实际 Triton 生成、前后向与 batch-invariant 性质。测试中的容差公式属于其输入/实现，不能复制为其他模型的通用验收阈值。

## 本轮调用者复核

当前固定提交中，当时 Triton override 及两个直接数值/编译测试的内容指纹未变，保留上述历史实验与算法分析。调用者并未保持原样：Kimi block已继承统一TransformerBlock，KDA/MLA放在同一attention字段，dense/LatentMoE放在feed_forward；MLA类移至attention.py，remat配置也改名。AttentionResidual本身仍在model.py，不能因其他class搬移就宣称该融合删除或自动扩大支持。

Kimi构造器的默认attention backend改为varlen，DistMuon compute layout显式BF16；复现实验须固定这些新条件和重算策略，历史Flex/SelectiveAC窗口与当前默认不再可直接混比。只有确认实际override仍命中、所需residual-bank布局与梯度合同未变，才复用该案例；本次未重复上游性能或训练实验。

## 当前调用者复核

Attention Residual override 的算法/核函数与直接 override 测试内容未变（本轮另删除性能 docstring）；原先独立 kernel 对比端到端的结论保留为历史实验。模型侧 `local_compile` 现在由 `LocalCompileConfig(regions=["attention_residual"]).apply()` 绑定，GPU local-compile 测试也使用该配置对象，清理时以空配置重新绑定。外围 Kimi MLA、CP/loss kwargs 和精度配置已有变化，不能由局部 kernel 未变推断当前整模型性能或 HCU 兼容已验证。

## 固定证据与使用边界

本页保留官方 `485c065cb248863bf2e2c65588becd6d7a8bcf83` 的固定历史证据；2026-11-18 新实现按 `361ae5df6280e578614026b206d801d6ea1baf98` 逐项复核，见本页增量。完成选定调用链与教程阅读；本轮没有安装或运行 TorchTitan，未在 HCU 验证。上游报告的测试与性能不等于本工程实测。

- [torchtitan_recipes/overrides/kimi_attention_residual.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan_recipes/overrides/kimi_attention_residual.py)
- [torchtitan/models/kimi_k3/model.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/models/kimi_k3/model.py)
- [torchtitan/models/kimi_k3/flavors.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/models/kimi_k3/flavors.py)
- [tests/unit_tests/gpu/recipes/test_kimi_attention_residual_override.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/tests/unit_tests/gpu/recipes/test_kimi_attention_residual_override.py)
- [tests/unit_tests/gpu/models/kimi_k3/test_kimi_k3_attention_residual.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/tests/unit_tests/gpu/models/kimi_k3/test_kimi_k3_attention_residual.py)

- [PR #5033：描述、review、评论及 diff](../../upstream/prs/pytorch--torchtitan/PR-5033.md)
- [torchtitan/distributed/local_compile.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/distributed/local_compile.py)


## 2026-11-18 固定主线复核

按 `361ae5df6280e578614026b206d801d6ea1baf98` 的实际消费者和来源测试设计复核：

Triton override 本轮仅删除 docstring 中的历史 benchmark 概述，kernel 与直接 override/模型测试没有改变；保留原 PR 的固定数字与许可来源。模型 eager/reference 的加权聚合则从 matmul 改为逐项乘后按来源求和，浮点归约顺序可能变化，不能把旧 eager/compile 数字或 bitwise 关系自动延续到新比较。

Kimi 现分 text 与 `_mm` 类/flavor，并加入新的 MLA compile region；local compile 对 async collective 输入还通过带 autograd edge 的 wait wrapper。复用融合时重新确认实际模块、residual-bank/partial 布局、当前参考与全部梯度，仍以模型整步和阶段 loss 决定保留。该变化未将历史独立算子收益变成当前整模型/HCU 通过。

固定入口：[torchtitan_recipes/overrides/kimi_attention_residual.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan_recipes/overrides/kimi_attention_residual.py)；[torchtitan/models/kimi_k3/model.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/models/kimi_k3/model.py)；[torchtitan/models/kimi_k3/flavors.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/models/kimi_k3/flavors.py)。本次未安装或运行上游测试/训练，没有 HCU 设备实测结论。
