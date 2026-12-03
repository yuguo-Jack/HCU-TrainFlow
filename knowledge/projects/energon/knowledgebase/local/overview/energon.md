---
id: official-megatron-wiki/energon
title: Megatron Energon：数据组织、Packing、吞吐与确定性恢复
engine: energon
kind: authored
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-reading
runtime_validated: false
reviewed_on: '2026-12-03'
coverage: Selected fixed-source changes and affected consumers; no upstream/HCU runtime
  execution
sources:
- source: nvidia-megatron-energon
  path: docs/source/basic/save_restore.md
  commit: a3175bc4eb65d9abb4771e45114b3030515c4312
  sha256: 5b28c4ba89f310df017a6fba8b4b8d6d3de04791f40e178908205380a7dcca27
- source: nvidia-megatron-energon
  path: docs/source/advanced/parallelism.md
  commit: a3175bc4eb65d9abb4771e45114b3030515c4312
  sha256: 25f7cf988b4a5862b70555a562daa2c6a9f996b5aeb845adddcf4fd230a4e6e2
- source: nvidia-megatron-energon
  path: README.md
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: 12f1cfd4e11735ca54af34d48fcbd154d8dd08142dd65016308b516060acd6d0
- source: nvidia-megatron-energon
  path: pyproject.toml
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: 12683be4870472ca2dfc4ed7d8852c889d13846ac42e6f63b532695757d44c9c
- source: nvidia-megatron-energon
  path: docs/source/basic/quickstart.md
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: 9008ae07c7bb1736b733e379ffc76a9373b1dc8cdb5838c29e438e0fd4501690
- source: nvidia-megatron-energon
  path: docs/source/basic/task_encoder.md
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: 0f10499347e02b15f04fbcdac053bccb4640ae205b8951c8bcff718443850164
- source: nvidia-megatron-energon
  path: docs/source/basic/save_restore.md
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: b6db5d6072470133817e393d13330d758159c872cc6fcd22299104d8bdf87c61
- source: nvidia-megatron-energon
  path: docs/source/advanced/parallelism.md
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: 427aa86fba6a0bac1a9460255e46a93d7d67ec502a852d26105eccd313484f4e
- source: nvidia-megatron-energon
  path: src/megatron/energon/loader.py
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: 00f4780c39c023c999acead866c3056128d4ff4b8c9678ead1ccb8f5d498d1f0
- source: nvidia-megatron-energon
  path: src/megatron/energon/savable_loader.py
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: 8c1a5e58984cd33e41ec17fdc6a55ef1efd9b3a02e6d7606cfbef9da89f6865a
- source: nvidia-megatron-energon
  path: src/megatron/energon/task_encoder/base.py
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: 12bc1e83104e970b21fc2f4e7327de71b7131c19c3910d204709d111f70b58fc
- source: nvidia-megatron-energon
  path: tests/test_dataset.py
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: 83b947681603f6825a2349c7881e735409b53a6ca0152851a9ee6254eff0fb2b
- source: nvidia-megatron-energon
  path: src/megatron/energon/cli/main.py
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: 0db9ee513636fe85510230547832198505ec658cba1d97a7fd327a72342359a6
- source: nvidia-megatron-energon
  path: src/megatron/energon/recipe/recipe.py
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: f5b43761fca94c1dd4d36e5bc655ecd5beb2974bc002d265f503ca6d3d3ba28c
- source: nvidia-megatron-energon
  path: docs/source/basic/recipe.md
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: 5fed272cbe8dcc57c3767ab8e43214578ad2325c8d5314d32073eb5d84f97f71
- source: nvidia-megatron-energon
  path: src/megatron/energon/recipe/dataset_loader.py
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: e7a4dfafa532bc145253611966a23e3906a760a33140cab7f5eb4e5872d46afd
- source: nvidia-megatron-energon
  path: src/megatron/energon/flavors/common/filter_index.py
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: d2cc184330d0a53be41b1f8c753e2ca06a992a91ab11f7599571050ffbd33aca
- source: nvidia-megatron-energon
  path: tests/test_filter_index.py
  commit: e33bbe768a4f7a629377a365c8af9a7b98b1219e
  sha256: bfa633d01e0fdd6405f738bf1ccebf8d10138c1e229ff59767f28b7b6e25af4a
- source: nvidia-megatron-energon
  path: docs/source/advanced/packing.md
  commit: 8ba04a3aa4200725a136258e00a6facf3bd15acd
  sha256: 807ed86e4cb10264d8f604f7d0bd752c475924bdfbf0e23591d766cfa3857d22
- source: nvidia-megatron-energon
  path: docs/source/basic/recipe.md
  commit: 8ba04a3aa4200725a136258e00a6facf3bd15acd
  sha256: 30f724c7f0a33a4a9ab1810993bdb8ca975fd0ba87443240876471ff85cfaf66
- source: nvidia-megatron-energon
  path: src/megatron/energon/task_encoder/base.py
  commit: 8ba04a3aa4200725a136258e00a6facf3bd15acd
  sha256: 53e8825432d392d36f5308d77dbbbbffb28a8a0ae96d018959e15fde5f641403
- source: nvidia-megatron-energon
  path: src/megatron/energon/rng.py
  commit: 8ba04a3aa4200725a136258e00a6facf3bd15acd
  sha256: 23f5973dc29c5faaa6eb2f996e3e934a29fb6f7ef864310f4fa352e76469391a
- source: nvidia-megatron-energon
  path: src/megatron/energon/flavors/common/dataset_sampler.py
  commit: 8ba04a3aa4200725a136258e00a6facf3bd15acd
  sha256: fe88bf4ed490ef249b253face9960ba55f597ddb604b77b07d56793bdfad7e3f
- source: nvidia-megatron-energon
  path: pyproject.toml
  commit: 8ba04a3aa4200725a136258e00a6facf3bd15acd
  sha256: 3ec4dcaa9a6d5ebeccc35b8f7b9a5076beb4d93af20077e8f86d431b19226b3a
- source: nvidia-megatron-energon
  path: pyproject.toml
  commit: 0eafe9b6deee9c40f102597636f4218642926892
  sha256: 7bf57c1fd4ac1470c31b965bc4bf8799f94593a672ec9e69ffea8c3b4a26e0e2
pr_sources:
- pr-nvidia--megatron-energon-302
retrieved_on: '2026-11-27'
---

# Megatron Energon：数据组织、Packing、吞吐与确定性恢复

## 当前 develop 的拓扑与状态入口

固定 develop `a3175bc4` 把常规每 DP rank 的精确续训、recipe 拓扑迁移和逻辑 worker 伸缩列为不同入口。精确续训仍锁定 Energon 版本与数据拓扑。物理 rank/worker 数确需变化时，先核对版本是否支持 `WorkerConfig.logical_workers` 与按逻辑组保存/恢复的接口，再按 [恢复与吞吐](../topics/energon-recovery-throughput.md) 验证样本进度与预取。旧版构建出的 state 文件应按对应旧版恢复说明读取。

## 1. 定位与训练链路

Energon是可独立使用的多模态数据加载/处理组件，负责数据混合、shard、随机顺序、编码、packing、batch及可恢复加载，不执行GPU模型训练或优化器。Megatron/Bridge等消费者负责mask/position/模型输入、loss与保存关联；GPU空泡可能来自本组件，但不能据此把它当kernel分析库。

本页保留 2026-11-04 的 develop 固定证据 `e33bbe768a4f7a629377a365c8af9a7b98b1219e`，本次新增接口在下方按新固定版本说明。官方README提示研究型API可能变化。实际HCU父仓锁定的Energon与此develop分别核对，不能自动用latest替掉训练依赖。

## 2. 目录与问题路径

| 路径 | 职责/继续阅读 |
| --- | --- |
| `src/megatron/energon/loader.py` | `get_loader`/`get_savable_loader`与默认prefetch/checkpoint/watchdog |
| `savable_loader.py` | worker状态、periodic checkpoint/skip-forward、rank/global save/restore、close |
| `worker.py`、`rng.py` | DP shard、worker身份、seed/group与日志，数据重复/偏移先查这里 |
| `task_encoder/base.py` | encode、pack选择/聚合、batch、stateless与随机augmentation恢复 |
| `flavors/` | WebDataset/JSONL等格式、reader/index/shard和storage接口 |
| `wrappers/` | shuffle/mix/batch/map/watchdog等流水线与状态组合 |
| `recipe/`、`tags.py`及配置模块 | Recipe 树、数据混合/分 split 配置和 tags 元数据；旧 MetadatasetV2/subflavors 仅按兼容接口迁移 |
| `tools/`、CLI模块 | prepare、preview、info 等准备/检查入口；旧 lint 已移除，不代替语义/模型验收 |
| `tests/test_dataset.py`、`test_dataset_det.py`等 | 数据覆盖、生命周期、确定性/恢复；IO/平台条件单列 |
| `docs/source/basic`、`advanced` | 使用、TaskEncoder、恢复、packing、并行、错误处理 |

2026-11-04 的官方 internals 快照已补充架构、格式/存储、Recipe checkpoint、savability、packing/blending 与兼容性文档；继续阅读时仍需沿实际类与测试确认，文档齐全不表示所有路径已执行验证。

## 3. 安装与依赖

2026-11-04 检索的当前包要求 Python>=3.11（已移除 3.10 classifier，Ruff 目标也改为 py311）、hatchling/hatch-vcs构建；torch、WebDataset、storage client、Pillow/PyYAML等构成基本依赖。video/audio decode、torchvision transforms和不同云存储有optional extras，按数据类型安装，不用`all`掩盖不需要的重量依赖。HCU保留已有Torch配对，确认实际`megatron.energon`import路径与版本，避免源码copy或namespace冲突。

官方提供stable PyPI与Git安装开发版，二者有区别；固定版本和数据schema/TaskEncoder code revision一起保存。单机CPU读取可先验，但不能推定共享存储、多机、video decoder和训练集成均通过。

## 4. 准备、运行与测试

WebDataset 先 `energon prepare DATASET_ROOT` 建立索引、split 与配置；单个 JSONL 使用 `energon prepare DATASET.jsonl`。当前 CLI 注册 prepare、prepare-media、preview、info、mount、checkpoint 和 analyze-debug，已移除旧 lint 命令，不能继续照旧运行 `energon lint`。从实际版本的 `energon --help` 进入检查样本、元数据与数据流；prepare/preview 成功不保证 tokenization、mask/label 或混合目标正确。

library从WorkerConfig和TaskEncoder创建train/val dataset，再`get_loader`或`get_savable_loader`迭代。**WorkerConfig属于dataset**，继续传loader的旧worker_config参数已弃用，不会重配dataset，配置不一致会报错。dataset已包含batch/packing组织，不能让普通TorchDataLoader再重复batch。

验证先少量样本/数据类型、ID/encoder输出与batch契约，再正常迭代→保存恢复→提前退出close→异常样本→多rank。相邻单测和确定性测试提供入口；本轮没有执行上游Python/GPU测试。成功标准是实际样本/有效token、复现性、资源释放和消费者数值，不能只看loader持续yield。

当前混合配置主入口为 `Recipe`，旧 `MetadatasetV2` 通过带弃用告警的别名保留，不能据此推定已移除的 v1/joined 数据集支持仍在。样本和 batch 的规范字段是 `__tags__`，dataset/cooker 使用 `tags`/`has_tags`；兼容 `subflavors` 并不允许新旧字段同时传入。迁移配置时同时检查 cooker 选择、样本派生和 batch 元数据，见[编码专题](../topics/energon-encoding-packing.md)。

此前 sampler 已引入常量内存 Feistel permutation，2026-11-04 所引 sampler / sharder / RNG 原件字节不变：保存 seed/offset 而非整个待处理索引列表；`max_samples_per_sequence=1` 使用紧凑 range offsets。收益是降低大数据集 host 索引状态，不能据此声称旧 checkpoint 或旧样本顺序兼容，详见[恢复专题](../topics/energon-recovery-throughput.md)。

## 5. 样本、数值与状态所有权

固定dataset split/blend权重、shards/index、tokenizer/encoder、augmentation、seed、shuffle、packing与MB。global rank不直接等于数据DP rank；同一model-parallel replica可能各rank独立读取相同batch，也可能由一个rank读后广播，按消费者确定。

TaskEncoder保证sample变换与packing/batch语义；training保证causal/segment mask、position、cu-seqlens、labels和loss分母。packing减少padding但不能允许不相关样本互相attention或改归一化。保存loader state包含worker/RNG/wrapper/消费offset，不只是globalstep；模型、optimizer和数据checkpoint要绑定同一训练时刻。

## 6. 调用链

storage reader→dataset factory/shard→shuffle/mix/wrapper→TaskEncoder.encode→packing buffer/select/pack→batch→loader worker/prefetch→训练消费者。SavableLoader周期保存worker状态，主进程记录实际消费位置，恢复回到相应checkpoint并重放偏移；close由loader统一停止workers/iterator并关闭dataset资源。

`get_loader`为BasicDataLoader，`get_savable_loader`为SavableDataLoader；其内部checkpoint与训练持久checkpoint是不同层次。API默认不等于所有数据的最佳值。

## 7. 两项深入机制

- [TaskEncoder、Packing与确定性](../topics/energon-encoding-packing.md)：减少padding的收益、buffer开销、stateless/restore_seeds及模型mask契约。
- [加载吞吐、保存恢复与生命周期](../topics/energon-recovery-throughput.md)：prefetch/worker/IO导致GPU空泡、snapshot+offset、缩扩限制、watchdog与资源关闭。

## 8. 诊断、恢复和训练质量

GPU等待数据先对齐batch-ready时间、worker栈、IO/decode/CPU、queue、hostRSS/FD与H2D，再用mock隔离模型计算；不能一见空泡就改kernel或无条件增加workers。默认普通错误可能log并skip样本，restore默认严格抛错；skip会改变数据分布/有效token，应计数告警，不能当健康训练。

watchdog timeout会打印worker栈，只有相应fail_on_timeout策略才导致失败，均不等于集群容错。结合唯一恢复owner定位IO/损坏样本/队列，保留loader/data身份。连续与中断恢复比较样本ID、batch、随机状态和有效token，按消费者实际model-parallel读法在所有需要rank恢复。

## 9. PR、文档与更新

[官方教程](https://nvidia.github.io/Megatron-Energon/)、[Releases](https://github.com/NVIDIA/Megatron-Energon/releases)、[PR](https://github.com/NVIDIA/Megatron-Energon/pulls)、[全仓导航](../../upstream/source-map/nvidia-megatron-energon.md)、[原文目录](../../upstream/docs/nvidia-megatron-energon)分别补使用/版本/讨论/源码。没有独立本地roadmap则按官方Issue/Discussion继续查证，不从PR标题编造计划。

[#301 close后dataset可复用](../../upstream/prs/NVIDIA--Megatron-Energon/PR-301.md)已合并，提供对象所有权与资源清理讨论，本轮固定测试也覆盖dataset重用；[#302](../../upstream/prs/NVIDIA--Megatron-Energon/PR-302.md)截至2026-10-20已关闭且未合并，iterator finalize提议不能据标题写为已落地。当前源码仍保留loader析构清理，原提议作为历史讨论保留。

`wiki-search-pr "restore packing/loader close" --engine energon`可补未收录问题，随后读固定代码/测试。更新loader/worker/TaskEncoder/wrappers与消费者Bridge的数据checkpoint同时复核本页和两专题；major版本、DP/worker数、encoding变化保留各自恢复范围。

2026-11-04 历史复核固定 develop `e33bbe768a4f7a629377a365c8af9a7b98b1219e`。`DatasetReference` 新增 `filter` 字段，MANIFEST / JSONL / BINIDX 入口将其作为 `DatasetLoader(filter_name=...)` 传递，嵌套 Recipe 则明确拒绝该字段；这只是已读入口的语义，不能由类型识别推导所有格式、索引或训练消费者已验证。过滤会改变可见样本集合、顺序/数量和数据身份，采用前连同 filter/index、来源指纹、split/encoder、恢复状态一起固定。

2026-11-04 / e33 快照的保留依据：README、CLI、loader / savable loader、TaskEncoder、tags、sampler / sharder / RNG 及所引生命周期/确定性测试字节不变，故保留 WorkerConfig 归属、packing/错误策略、snapshot+offset 和 close 的现有边界。Python 最低版本变化与新增 filter 入口不能当作已有 checkpoint 或 HCU 训练集成回归通过。

补采的 filter 实现将原样本整数地址映射为过滤后的地址：manifest sidecar 位于 `.nv-meta/filter_<name>.json/.idx`，单文件数据使用旁置同名后缀，当前索引版本为 2。`FilterView` 验证版本、shard 名/顺序、原样本计数和 primary 文件 byte size，并按选定 split 的 shard 顺序翻译；它不校验 companion 文件或完整内容 hash，同大小改写不由这些检查自动识别。`TranslatedIndexReader` 将 restore key 的整数位置改为 filtered_index，故必须保留对应 filter 原件，不能换 filter 后沿用旧位置。上游 `test_filtered_training_recipe_checkpoint`、stale filter、分 rank/worker、BINIDX passthrough 测试提供特定范围参考，本轮未运行，不扩大为全部格式/分布式恢复兼容。

2026-11-04 固定 GitHub 最近10条 release 观测包含 [`7.4.1`](https://github.com/NVIDIA/Megatron-Energon/releases/tag/7.4.1)（2026-08-03）。本页当前 develop 的 recipe/filter-index 实现与该发行版分开，不由版本号推出功能包含；这不是全部 release 历史审阅。

## 当前 develop 的数据接口边界

2026-11-18 固定 `8ba04a3aa4200725a136258e00a6facf3bd15acd`：TaskEncoder 增加 streaming packing、partial sample/pushback 和分组 packing；Recipe 的 `blend_weight_unit` 默认仍是 `samples`，自定义 token 等单位要登记对应 metric，嵌套 blend 不继承外层单位，单位不一致会拒绝。分组后再次混合需要对 packed 输出定义 encoded-stage metric，不能把样本比例当有效 token 比例。

`SystemRng.seed` 改为仅操作 Torch CPU 默认生成器、NumPy 和 Python RNG；`restore_seeds=True` 不再隐式触碰 CUDA RNG。涉及设备随机变换的 encoder 须自己管理对应随机状态，并比较连续/中断恢复的未来样本与数值。新增可选 `parquet` extra 要求 `pyarrow>=14.0.0`，不随本次 Wiki 维护安装。

支持 `SequentialSampleReader` 的 sampler 现在按 active slice 连续读取，重置/新迭代/关闭会释放旧 iterator，恢复从保存的整数位置重新开流；filter reader 同步翻译 restore key。这里保留的是同版本代码边界，不能由新增 IO 路径推出所有存储吞吐提升或旧 checkpoint 兼容。详见两个专题。

## 当前打包与数据接口

develop 的发布配置将 core metadata 固定为 2.4，以匹配当前 PyPI 发布流程。登记的样本读取、batch packing 和恢复实现字节未变，数据和 checkpoint 契约仍按各自固定证据复用。选择 wheel 时另核实际版本与 recipe。

[pyproject.toml](https://github.com/NVIDIA/Megatron-Energon/blob/0eafe9b6deee9c40f102597636f4218642926892/pyproject.toml)

## 固定证据与复核范围

- [README.md](https://github.com/NVIDIA/Megatron-Energon/blob/e33bbe768a4f7a629377a365c8af9a7b98b1219e/README.md)
- [pyproject.toml](https://github.com/NVIDIA/Megatron-Energon/blob/e33bbe768a4f7a629377a365c8af9a7b98b1219e/pyproject.toml)
- [docs/source/basic/quickstart.md](https://github.com/NVIDIA/Megatron-Energon/blob/e33bbe768a4f7a629377a365c8af9a7b98b1219e/docs/source/basic/quickstart.md)
- [docs/source/basic/task_encoder.md](https://github.com/NVIDIA/Megatron-Energon/blob/e33bbe768a4f7a629377a365c8af9a7b98b1219e/docs/source/basic/task_encoder.md)
- [docs/source/basic/save_restore.md](https://github.com/NVIDIA/Megatron-Energon/blob/e33bbe768a4f7a629377a365c8af9a7b98b1219e/docs/source/basic/save_restore.md)
- [docs/source/advanced/parallelism.md](https://github.com/NVIDIA/Megatron-Energon/blob/e33bbe768a4f7a629377a365c8af9a7b98b1219e/docs/source/advanced/parallelism.md)
- [src/megatron/energon/loader.py](https://github.com/NVIDIA/Megatron-Energon/blob/e33bbe768a4f7a629377a365c8af9a7b98b1219e/src/megatron/energon/loader.py)
- [src/megatron/energon/savable_loader.py](https://github.com/NVIDIA/Megatron-Energon/blob/e33bbe768a4f7a629377a365c8af9a7b98b1219e/src/megatron/energon/savable_loader.py)
- [src/megatron/energon/task_encoder/base.py](https://github.com/NVIDIA/Megatron-Energon/blob/e33bbe768a4f7a629377a365c8af9a7b98b1219e/src/megatron/energon/task_encoder/base.py)
- [tests/test_dataset.py](https://github.com/NVIDIA/Megatron-Energon/blob/e33bbe768a4f7a629377a365c8af9a7b98b1219e/tests/test_dataset.py)

- [src/megatron/energon/cli/main.py](https://github.com/NVIDIA/Megatron-Energon/blob/e33bbe768a4f7a629377a365c8af9a7b98b1219e/src/megatron/energon/cli/main.py)
- [src/megatron/energon/recipe/recipe.py](https://github.com/NVIDIA/Megatron-Energon/blob/e33bbe768a4f7a629377a365c8af9a7b98b1219e/src/megatron/energon/recipe/recipe.py)
- [docs/source/basic/recipe.md](https://github.com/NVIDIA/Megatron-Energon/blob/e33bbe768a4f7a629377a365c8af9a7b98b1219e/docs/source/basic/recipe.md)

本页说明已阅读的官方源码、文档和机制。没有在 HCU 上执行这些上游测试；上游性能、发布状态与当前部署是否具备该能力应分别确认。更新时同时复核工程总览、相应专题、案例、调用方与依赖版本。
