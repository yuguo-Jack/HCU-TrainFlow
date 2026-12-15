---
id: official-torchtitan-wiki/checkpoint-and-stability
title: TorchTitan Checkpoint、恢复语义与长稳训练
engine: torchtitan
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-and-tutorial-reading
runtime_validated: false
reviewed_on: '2026-12-15'
retrieved_on: '2026-11-27'
coverage: Curated source chains and official evidence at a fixed main commit; not
  all models, backends or HCU runtime validated.
sources:
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/README.md
  commit: f432f8c575d40e7e90da2ff3fabb20dd8e58b5e9
  sha256: 7a51d8e30cb85df05def658a2da4b884ef97e7e16a0ee1131223060d6e79f37d
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/base.py
  commit: f432f8c575d40e7e90da2ff3fabb20dd8e58b5e9
  sha256: 4eaab0465831a033443fb036933a5783f8b00cdc3052c89d657c00743284b713
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/torch_checkpointing.py
  commit: f432f8c575d40e7e90da2ff3fabb20dd8e58b5e9
  sha256: 2d5fd175c668204ce5025649864334ed4a93f77e4c622b04338042d85fb96970
- source: pytorch-torchtitan
  path: torchtitan/components/optim/BF16_OPTIMIZER_STATES.md
  commit: f432f8c575d40e7e90da2ff3fabb20dd8e58b5e9
  sha256: 0c2279597dfb6b91e2372c3e29d65f88a80a325feaab50281365b57363f03864
- source: pytorch-torchtitan
  path: torchtitan/components/optim/optimizer.py
  commit: f432f8c575d40e7e90da2ff3fabb20dd8e58b5e9
  sha256: 5f11b767ab59bd787454e683a3d7b20847ae2f2e3bcfda4440a8e93fe3de848d
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/README.md
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: b290cf2357c28c4e927b2fee2b1bd40ae2fc3398ce6ebc726285bf63a29b9100
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/base.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 2bd520490169c93d8c4a3d1a70054a96ffb1082db67cab68f007d21a242ba38d
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/dcp.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: f09e8061f92f72405842d296d98df54fb783bf49d05212d7942e182acea497c1
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/torch_checkpointing.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 0453893cb7f7f98bdcc82f6bef03aec6f422e5565efa127062a58bc903e24675
- source: pytorch-torchtitan
  path: torchtitan/components/optim/ema.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 697ded5d011b65cb87b9a3c88a0fed9a215ddacad37a3a40d1a3c44fa0db95b0
- source: pytorch-torchtitan
  path: torchtitan/experiments/torchft/README.md
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: f14525be1990ddf383f0a313bbca93092ecce5ee6275082a1be969e7f67a8c87
- source: pytorch-torchtitan
  path: torchtitan/trainer.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 1e03e753238c07818a9b238b9264001cd3223528e5d18e4316eb88be14175135
- source: pytorch-torchtitan
  path: torchtitan/models/base/module.py
  commit: 485c065cb248863bf2e2c65588becd6d7a8bcf83
  sha256: 68d6ed42a6b0b95baba44774bb119123ffbe7c63217248b60e5a479ab4ed7e5f
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/base.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 7535af216c3ef95b5dc6c271ad85de68e0355e345e16f8321a8fe218bcb11bba
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/dcp.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: f214cbeee930b80373ac3939af621ed7e499fbc1ea8a21d996fcd77b9f412ada
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/torch_checkpointing.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: c569106baa8c57fee94c01770efebde209089a79e4ce19c7f4b3c8b95bb1c935
- source: pytorch-torchtitan
  path: torchtitan/rl/generator/model.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: d0cd8f39610905786265c3b8926e33f23285533d9b1e1dc5013d411e78c7d7df
- source: pytorch-torchtitan
  path: torchtitan/rl/trainer/trainer.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 4204515230aac8cee7d9cc836b3709b4b66ca461335f72d21146c17cd1cc9ffb
- source: pytorch-torchtitan
  path: torchtitan/rl/model_state_dict_transport.py
  commit: 361ae5df6280e578614026b206d801d6ea1baf98
  sha256: 13f48f0ed2b0a6b422000979b5463895c5e474f621932e5ffe24cf9eef9f5592
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/torch_checkpointing.py
  commit: f663a988b3ad5646d86a4a76db25e73fabb33909
  sha256: 97a2403360daa981ee8506dbc7c05ac0c6415bf1fddd8c9cf8f9f3a579d1e248
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/README.md
  commit: f663a988b3ad5646d86a4a76db25e73fabb33909
  sha256: 388093cd788ab9ec95a97a01164ca37d6750ea9e60393a6845751b1185f373e2
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/base.py
  commit: f663a988b3ad5646d86a4a76db25e73fabb33909
  sha256: 21a5209768a3b5715d26223a6c4c133aaa24190d12359f9be93eb8cd5b762aff
- source: pytorch-torchtitan
  path: torchtitan/components/checkpointer/base.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: 7842881633f5aa845f33451330ede33050f2b29a2d445716c1d78e5dcf16acc1
- source: pytorch-torchtitan
  path: torchtitan/rl/trainer/trainer.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: ab9a5d027af08c116f0d1481ddef61e11e1642eef5ed64b17cbf458a4f3e0f33
- source: pytorch-torchtitan
  path: torchtitan/rl/transport/model_state_dict.py
  commit: b7708a622bcc503276ef98fa04a9ddfa412f4688
  sha256: 19c5ed5fbc025bc8e97cef371195b9edb3867759a83148118f2b41ba0ba6b864
---
# TorchTitan Checkpoint、恢复语义与长稳训练


## RL 快照与异步保存缓冲区

`ModelWrapper.snapshot_state_dict()` 返回新的扁平状态字典，保持异步 checkpoint 正在 staging 的缓存不被覆盖。RL 权重同步与保存并行时，先确认快照、读缓冲和下一次 push 的生存期，再验证相同模型版本的拉取、恢复与取消。状态字典能生成不能替代保存加载往返，也不能把原子返回解释为后台拷贝已完成。

[torchtitan/components/checkpointer/base.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/components/checkpointer/base.py) [torchtitan/rl/trainer/trainer.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/rl/trainer/trainer.py) [torchtitan/rl/transport/model_state_dict.py](https://github.com/pytorch/torchtitan/blob/b7708a622bcc503276ef98fa04a9ddfa412f4688/torchtitan/rl/transport/model_state_dict.py)

本节按开发主线 `b7708a62` 的固定字节解释，未执行训练或目标设备验收。既有章节的实现和数据仍以各自固定版本为准。

## 当前 checkpoint 后端与 BF16 moments 恢复

固定主线 `f432f8c5` 的 DCP manager 支持全部三种 async mode，TorchCheckpointingManager 支持 `disabled` 和 `async_with_pinned_mem`。Hugging Face 的 DCP storage 要使用本地路径。恢复 EMA 时要核对 checkpoint 实际交付的 state 集合，并记录重建或卸载后的 VRAM 与 host 峰值。

开启 BF16 optimizer moments 后，resume 使用同一个 `moment_dtype`。实现先创建对应 dtype 的 moments，再由 DCP 写入，加载 optimizer 状态时使用 `torch.optim.preserve_state_dtype_on_load()`，`step` 仍沿用 PyTorch 自己的 dtype/device 规则。跨 moment dtype 的 save/load 尚无支持。恢复验收同时检查 moment dtype、学习率、数据游标和第一步更新，独立于导出模型可否加载。

## 恢复与导出必须区分

TorchTitan 有 DCP 和其他 Checkpointer 实现；统一接口不意味着异步和存储行为完全一致。恢复应包含模型、optimizer、scheduler、trainer step、数据游标及适用的 RNG/EMA 状态。只导出模型给推理或 HF 转换，不能证明训练可无损续跑。

`last_save_model_only` 当前默认 True，最后一份导出可能不具备完整恢复状态。`export_dtype` 影响模型导出，不等价于训练内部 dtype。接管长训前明确哪一份是完整恢复点，不能根据目录时间最新就自动选择 model-only 文件。

## 当前导出目录、完整性与 dtype

`last_save_model_only=True` 且 step>0 的末次保存写入 `<folder>/exports/step-N`；完整训练恢复点仍为顶层 `step-N`，seed 保留 `step-0`。自动续训忽略 exports，只选择已完成 native metadata 的有效 step；已有完整恢复点会优先于 `initial_load_path`。显式非 HF load 也检查完成标记，目录存在不够。需要从导出 warm start 时明确路径/格式并避免被原 folder 的恢复点覆盖选择。

`export_state_dict` 对普通浮点状态按 export dtype 转换；受 `preserve_dtype_params` 保护的 canonical FQN 使用 dtype promote，不能降精度，非浮点 buffer 保留。DCP 同步保存返回全局 `Metadata`，HF consolidation 据其覆盖所有 PP stage/experts 的 FQN，而非只用本 rank adapter 输出。torch_checkpointing 的 pre-finalize callback 现收 `CallbackArgs.path`；持久化、consolidation 与完成标记仍需一起验收。

## 加载优先级与兼容

存在有效训练 checkpoint 时，续训路径优先于 HF 初始权重；`initial_load_path`、`initial_load_in_hf` 与 `hf_assets_path` 的作用不同。HF 模型转换需要与实际模型 flavor、参数 FQN、切分和 dtype 对齐。`exclude_from_loading` 用于明确的 warm start，不适合作为故障恢复中悄悄忽略状态的办法。

新增 EMA 时可能需要首次冷启动其状态；后续完整恢复必须恢复 EMA，不能永久排除。改变 PP/TP/FSDP 布局应验证 checkpoint reshard 与参数名称，而不仅验证 load 没报错。

## 异步保存也有状态所有权

CPU staging 完成和持久化完成是不同事件。`maybe_wait_for_staging` 防止原始状态修改早于快照完成，`maybe_wait_for_saving` 等待后端保存结果。进程退出、下一次覆盖或清理目录之前必须知道哪个 future 已完成；看到输出目录不代表可恢复。

同时记录保存吞吐、CPU pinned memory、共享文件系统延迟和训练 step 抖动。增加异步 overlap 可能提高 Host 内存峰值，也可能让多个保存排队；应以完整恢复测试和任务墙钟决定设置。

## 恢复验证流程

1. 保留固定源码、依赖、有效配置和一个完整 checkpoint；短跑到确定 step，记录下一批数据标识、LR/optimizer step 和质量指标。
2. 正常停止并恢复，对比参数、optimizer/scheduler、样本游标与后续数值；避免把正常首次初始化与恢复初始化混合。
3. 在隔离资源上再验证进程失败、节点退出或存储异常时，既有容错的检测、隔离、恢复选择与重新拉起。
4. 恢复后检查有效训练进度、吞吐/显存、loss、非有限值和重复/跳过数据；任务“有进程”不是恢复成功。
5. 清理只在阶段/容量节点进行，保留最后可靠完整恢复点和验收证据，不删除 in-flight staging/save 使用的路径。

## TorchFT 的适用范围

官方 TorchFT 集成是持续演进的实验路径，通过 replica groups、Lighthouse/quorum 和状态传递支持部分失败后的继续运行，主要面向复制权重的 DDP/HSDP 语义。它与启动一个普通 HSDP job 的 topology 和故障语义不同；DiLoCo 等模式还改变同步/优化过程，需单独验证训练质量。

HCU 任务仍以已经部署的 Cluster Manager/容错系统为恢复控制方。若引入 TorchFT，先确定故障边界和唯一重启/恢复所有者，避免外层重复杀进程或两个系统同时加载/重启。官方命令中的设备变量、lighthouse 默认、配方字段和通信后端需按现场确认；某些 README 可能保留旧 CLI，源码解析器优先。

长期监控同时覆盖心跳、step/token 进度、loss/grad norm、吞吐与内存趋势、恢复尝试和 checkpoint 新鲜度。本机离线时远端既有监控和容错继续工作，恢复后主控核对原操作状态再接续，见 [运行与容错](../../../../../../docs/operations.md)。

## 本次 backend 与 EMA 恢复变化

“加载了model而未恢复EMA则从新权重reseed”的处理已上移到统一Checkpointer load，DCP与torch_checkpointing都遵守；不是只在DCP实现。完整恢复仍应读取原EMA，而model-only或明确exclude的warm start会重新初始化，不与真正恢复混淆。DCP的HF量化布局转换同时把 `from_quantized` 传给to_hf/from_hf，adapter的布局识别不能省略。

当前torch_checkpointing barrier改用default process-group store，不再自行开启固定43001的第二个TCPStore；旧端口防火墙/占用排查不适用于这条新路径。仍须检查默认store生命周期、barrier与保存future，不能据少一个端口取消存储失败检查。

TorchFT新教程要求超时形成恢复层次：inter-replica故障探测先于普通训练PG watchdog，初始化留足编译/加载余量；Manager恢复期限早于heartbeat终止，quorum等待覆盖资源重新供给。NCCL内部nonblocking期限也须晚于相关Python层超时。按环境核对单位与实际backend，教程示例秒数不固化为HCU/Cluster Manager默认；唯一恢复控制方的要求不变。

## 固定证据与使用边界

本页保留官方 `485c065cb248863bf2e2c65588becd6d7a8bcf83` 的固定历史证据；2026-11-18 新实现按 `361ae5df6280e578614026b206d801d6ea1baf98` 逐项复核，见本页增量。完成选定调用链与教程阅读；本轮没有安装或运行 TorchTitan，未在 HCU 验证。上游报告的测试与性能不等于本工程实测。

- [torchtitan/components/checkpointer/README.md](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/components/checkpointer/README.md)
- [torchtitan/components/checkpointer/base.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/components/checkpointer/base.py)
- [torchtitan/components/checkpointer/dcp.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/components/checkpointer/dcp.py)
- [torchtitan/components/checkpointer/torch_checkpointing.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/components/checkpointer/torch_checkpointing.py)
- [torchtitan/components/optim/ema.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/components/optim/ema.py)
- [torchtitan/experiments/torchft/README.md](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/experiments/torchft/README.md)
- [torchtitan/trainer.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/trainer.py)

## EMA 初始化峰值与恢复

当前 EMA 改为直接在 pinned CPU 存储建立状态，避免先克隆一份 GPU 参数再搬到 CPU；恢复时还要匹配当次 DTensor 分布。详见 [并行与显存](parallelism-and-memory.md)。评估需同时覆盖初始化、稳态和 checkpoint/load 峰值，不能只拿优化后的 step 显存证明可恢复。
- [torchtitan/models/base/module.py](https://github.com/pytorch/torchtitan/blob/485c065cb248863bf2e2c65588becd6d7a8bcf83/torchtitan/models/base/module.py)


## 2026-11-18 固定主线复核

按 `361ae5df6280e578614026b206d801d6ea1baf98` 的实际消费者和来源测试设计复核：

DCP async DefaultStager 使用独立 stream；当前在保存发起前显式让 staging stream 等当前 optimizer stream，避免复制发生在参数/moments 写完之前。它与 staging完成后允许修改原状态、saving完成后可恢复/退出是不同依赖，三个方向都要核对。

DCP 和 torch_checkpointing 都调用共同 HF-export 校验：`last_save_in_hf=True` 且存在任意 frozen parameter 时拒绝，包括 LoRA。当前 adapter 不映射 LoRA adapter，继续导出会丢掉它们；不能以“已有HF文件”宣称完整模型已交付。保留 native 完整恢复点，另选明确支持的导出/转换并验证真实 key 与下一步结果。

RL 权重同步仅发送 trainable parameters 与 buffers，冻结 base 必须由 `generator.checkpointer` 从匹配初始 checkpoint 加载，缺少时硬拒。LoRA base、adapter、buffers 与训练 optimizer/数据状态仍是不同来源；同步后能生成不等于完整恢复。新 transport read 超时仍可能有在途写，来源要求重启任务，不能就地复用未定义 prefetch buffer。具体入口见[RL](titanrl.md)。

固定入口：[torchtitan/components/checkpointer/base.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/components/checkpointer/base.py)；[torchtitan/components/checkpointer/dcp.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/components/checkpointer/dcp.py)；[torchtitan/components/checkpointer/torch_checkpointing.py](https://github.com/pytorch/torchtitan/blob/361ae5df6280e578614026b206d801d6ea1baf98/torchtitan/components/checkpointer/torch_checkpointing.py)。本次未安装或运行上游测试/训练，没有 HCU 设备实测结论。

## 量化 FSDP 的 shard 保存与加载

torch-checkpointing 路径会展开指定量化 FSDP wrapper，按实际 local shard 写回和读回。先核对 wrapper、量化元数据与 planner 使用的对象，覆盖同分片和所需重分片的数值恢复。后台异步路径只接受其支持的 pinned-memory 模式，保存完成和按 step 清理分开核对。原生 backend 和其他格式按各自实现验收。

[torch_checkpointing.py](https://github.com/pytorch/torchtitan/blob/f663a988b3ad5646d86a4a76db25e73fabb33909/torchtitan/components/checkpointer/torch_checkpointing.py) · [README.md](https://github.com/pytorch/torchtitan/blob/f663a988b3ad5646d86a4a76db25e73fabb33909/torchtitan/components/checkpointer/README.md) · [base.py](https://github.com/pytorch/torchtitan/blob/f663a988b3ad5646d86a4a76db25e73fabb33909/torchtitan/components/checkpointer/base.py)
