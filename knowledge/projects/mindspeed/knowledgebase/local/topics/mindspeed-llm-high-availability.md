---
id: ecosystem/topics/mindspeed-llm-high-availability
title: MindSpeed-LLM：Replica Optimizer、高可用与弹性恢复
engine: mindspeed
kind: authored
stages:
- fault-tolerance
- optimize
visibility: public
review_level: selected-source-reading
runtime_validated: false
reviewed_on: '2026-12-15'
coverage: frozen source delta and consumer review; unchanged files rechecked; no HCU runtime validation
sources:
- source: ascend-mindspeed-llm
  path: docs/en/pytorch/features/mcore/high_availability.md
  commit: 2934ad632f78d4f4fc1550b208be38efd9be8241
  sha256: 36c973f897cafd6446cdcd967b1bbe1e713d164ec460724dd0181b6223eed127
- source: ascend-mindspeed-llm
  path: docs/en/pytorch/features/mcore/checkpoint_resume.md
  commit: 2934ad632f78d4f4fc1550b208be38efd9be8241
  sha256: 117db2a83a644c4b2e7ae07937e8c79ef2cced0bcb1fe421024fa0ec594f1fa4
- source: ascend-mindspeed-llm
  path: docs/en/pytorch/features/mcore/high_availability.md
  commit: f5f84bbbac05be79f883b30629d7f637e6f4649e
  sha256: 2ad824f6630415fa7dd583d09111bbd801ea5c61434392299e69c2c7e505280e
- source: ascend-mindspeed-llm
  path: mindspeed_llm/core/high_availability/tft_replica_optimizer.py
  commit: f5f84bbbac05be79f883b30629d7f637e6f4649e
  sha256: a323eab370c55231c87a2b2be00808efb70a8a3cf4f2dcb9230fe922400671e6
- source: ascend-mindspeed-llm
  path: pretrain_gpt.py
  commit: f5f84bbbac05be79f883b30629d7f637e6f4649e
  sha256: 698e53fab74c9ef3de9bf1983c0e37227307a2a625309a39d1485f3fc9636052
- source: ascend-mindspeed-llm
  path: mindspeed_llm/training/training.py
  commit: f5f84bbbac05be79f883b30629d7f637e6f4649e
  sha256: a316fa37426f317b02f87d792156618012f6c33b305fcf09ce925a2208d42c77
- source: ascend-mindspeed-llm
  path: mindspeed_llm/core/high_availability/tft_replica_optimizer.py
  commit: 02477390e5697c758bf4d6f7e1031a9c484077ec
  sha256: dc06e325ed965ecff26d240652d90c5b7d941b72bc771731a63ef0eb304fb8b9
retrieved_on: '2026-11-04'
---

# MindSpeed-LLM：Replica Optimizer、高可用与弹性恢复

## 2934ad63 的恢复前提

先核对 --enable-high-availability 及 distributed optimizer 的支持组合，再查对应版本的限制。选择 --distributed-optimizer-no-replica 时依赖故障前已存在的可读 checkpoint，不可按内存副本路径计算恢复点。worker 重启和弹性缩容还依赖配套 MindCluster 组件。记录故障前后成员、恢复步及未重放样本，普通恢复保持 NPU 数及并行度一致。这些是 Ascend 路径的检查条件，HCU 故障恢复按实际部署另查。

固定依据见 [high_availability.md @ 2934ad63](https://github.com/Ascend/MindSpeed-LLM/blob/2934ad632f78d4f4fc1550b208be38efd9be8241/docs/en/pytorch/features/mcore/high_availability.md)、[checkpoint_resume.md @ 2934ad63](https://github.com/Ascend/MindSpeed-LLM/blob/2934ad632f78d4f4fc1550b208be38efd9be8241/docs/en/pytorch/features/mcore/checkpoint_resume.md)。

## 职责与外部依赖

高可用旨在设备/进程故障后恢复 optimizer/训练状态，减少整作业从远端 checkpoint 重新拉起的代价。MindSpeed-LLM集成的 MindIO TTP wheel、MindCluster 等是实际部署依赖；`--enable-high-availability` 不是自动搭建集群容错。Ascend设备故障修复接口不能直接移到HCU。

## Replica optimizer与内存成本

`tft_replica_optimizer.py` 在DP域维护分布式优化器状态的冗余，将状态放入互为备份的DP组织，使单份状态丢失后可恢复。冗余占内存和通信，不能当成“免费容错”。文档列出的参数字节模型示例：半精度参数/梯度时 distributed 为 `4+16/DP`，replica为 `4+32/DP`；FP32梯度组合对应 `6+12/DP` 与 `6+24/DP`。这是特定状态模型，不是完整模型峰值HBM估计，激活/临时buffer仍另算。

## 入口、约束与状态所有权

训练参数控制enable-high-availability、hbmfault repair、worker reboot、distributedopt-no-replica、elastic training等；官方文档注明 HIGH_AVAILABILITY 环境值会覆盖CLI，实际配置须同时核对。恢复协调、替换worker和DP拓扑由部署集成接管；训练loop负责对应safe-point/state，不能在任意autograd时刻恢复optimizer。

当前文档的弹性限制包括支持的DP/TP/PP组合、DP及DP_CP>1、与customFSDP/reusefp32param互斥；部分缩扩流程不能重复任意缩放，只允许回到原始规模。这些是此实现限制，不能概括为任意Megatron/FSDP或HCU支持。数据位置、global batch、scheduler和RNG如何保持同一训练目标，需和具体配置共同确认。

## 空 optimizer 状态的恢复入口

`TFTReplicaOptimizer.load_state_dict` 在状态为空且配置了 `init_state_fn` 时先为当前 optimizer 建状态，再调用继承的加载逻辑。`load_state_dict_memory` 复用该入口。复核空状态恢复与已初始化恢复两条路径，比较分片身份及恢复后首个实际更新。MindIO 与 Ascend 依赖见当前部署配套。

[tft_replica_optimizer.py](https://github.com/Ascend/MindSpeed-LLM/blob/02477390e5697c758bf4d6f7e1031a9c484077ec/mindspeed_llm/core/high_availability/tft_replica_optimizer.py)

## 验证与故障定位

先做常规save→load验证，再在受控故障中观察发现→停止旧rank→状态恢复→重建通信组→持续step/loss。记录失败rank、最后共同step、恢复checkpoint/replica身份、丢失工作量和恢复时间；仅看到重启日志不表示状态完整或没有旧进程残留。

检查恢复后参数/optimizer step、scheduler、RNG、样本/有效token与数值趋势，带精度/GradScaler状态。卡住先区分某rank仍旧group、外部TTP未连接、复制状态未到safe-point或数据/存储阻塞；不要叠加另一个恢复owner反复重启。

## HCU借鉴与回退

HCU任务以既有Cluster Manager等单一恢复系统为主，可以参考冗余状态、safe-point和弹性验收方法；不能把NPU flag或MindIO修复命令当HCU支持证明。未部署相关依赖时恢复到已验证的checkpoint+调度器/站点容错，预留最坏rank内存与节点池。更新时联动[总览](../overview/engineering-guide.md)、版本配对、optimizer和对应部署文档，不只改一个启动flag。

2026-11-04 检索 LLM `f5f84bbbac05be79f883b30629d7f637e6f4649e`：HA 文档本次只调整措辞与跳转锚点，`TTPReplicaOptimizer` 原件字节未变，保留内存模型、DP/DP_CP、弹性与外部部署限制。实现还要求原 DP 大小可被 replica_num 整除，默认副本数 2；仅检查 DP>1 不足以保证配置合法。`pretrain_gpt.py` 删除的是 018 分支 optimizer reload patch 导入，`training.py` 的新增段处理 PEFT 专家 LoRA 可训练参数，均未新增 replica 恢复完成语义；不将这些邻近文件变更认作容错已回归。

## 固定证据与复核范围

- [docs/en/pytorch/features/mcore/high_availability.md](https://github.com/Ascend/MindSpeed-LLM/blob/f5f84bbbac05be79f883b30629d7f637e6f4649e/docs/en/pytorch/features/mcore/high_availability.md)
- [mindspeed_llm/core/high_availability/tft_replica_optimizer.py](https://github.com/Ascend/MindSpeed-LLM/blob/f5f84bbbac05be79f883b30629d7f637e6f4649e/mindspeed_llm/core/high_availability/tft_replica_optimizer.py)
- [pretrain_gpt.py](https://github.com/Ascend/MindSpeed-LLM/blob/f5f84bbbac05be79f883b30629d7f637e6f4649e/pretrain_gpt.py)
- [mindspeed_llm/training/training.py](https://github.com/Ascend/MindSpeed-LLM/blob/f5f84bbbac05be79f883b30629d7f637e6f4649e/mindspeed_llm/training/training.py)

本页说明已阅读的官方源码、文档和机制。没有在 HCU 上执行这些上游测试；上游性能、发布状态与当前部署是否具备该能力应分别确认。更新时同时复核工程总览、相应专题、案例、调用方与依赖版本。
