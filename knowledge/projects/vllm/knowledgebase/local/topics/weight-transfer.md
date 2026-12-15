---
id: engines/vllm/weight-transfer
title: vLLM 权重传输：双端协议、缓冲生命周期与版本提交
engine: vllm
kind: authored
stages:
- adapt
- optimize
- fault-tolerance
visibility: public
review_level: selected-source-reading
runtime_validated: false
reviewed_on: '2026-12-15'
coverage: reviewed implementation chains and official guides; not all models, backends
  or HCU runtime qualification
sources:
- source: vllm-project-vllm
  path: docs/training/weight_updates/README.md
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: a7b75e8b6d88fa70b7b08909c5cec2ec4320bf7f5822ae09948e64fa610fcff7
- source: vllm-project-vllm
  path: docs/training/weight_updates/direct_reload.md
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: ffc05f841f1b4dd05132baa176bfe46ffd7e80f4a2a861096d36a66d1909d15a
- source: vllm-project-vllm
  path: docs/training/weight_updates/layerwise.md
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 8cf1441eaac0a2279850ad8eea747633a6a4662fe13d144c6ca0674957ce4384
- source: vllm-project-vllm
  path: docs/training/weight_updates/engines/nccl.md
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 54432a63355c833d07f23493a756079871c059fd84383d7ae2e2555de528024b
- source: vllm-project-vllm
  path: vllm/model_executor/model_loader/reload/direct.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 79e0cc1449976c9298b8934e9e96de6ed883725fce91ab1b27920fac3270ab55
- source: vllm-project-vllm
  path: vllm/model_executor/model_loader/reload/lifecycle.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 01450291841ab9c933bc0ff7fa163189789d55d30ce03e22c9d75b545c237385
- source: vllm-project-vllm
  path: vllm/model_executor/model_loader/reload/plan.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 384741336b70c279868f798bf5abb98d53856ced7559fbff8dfc5812e907028f
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/nccl_engine.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: db3c6132721df19669ae084d6a861f044714c085a7228782ac6f510798b6afb7
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/m2n_engine.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 2378c1bb4854eeb9410a8b920dc1a917f70bbcd5ac869e2b86220f8b37bcab87
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/sharded_rdt_engine.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 8b7b0f514c02cbb0b7bad439922f5f26f594e3b7cf6ca62cddcc36c4aea59448
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/sharded_rdt_trainer.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: cfaa005821b1f370d8edf79b7f8d64e2f70204b86e0cd0ea7a11bf805e38fe4b
- source: vllm-project-vllm
  path: vllm/v1/worker/gpu_worker.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 24f8db8a5b24a398a3b53bbaa61049c7f6e86cb7ed0e3140796203e23ea84614
- source: vllm-project-vllm
  path: tests/model_executor/model_loader/test_reload_lifecycle.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: b5847e3163df57fb49c5296f443e6e7291ef5e8d33a698efeaf3c253d1ac02e6
- source: vllm-project-vllm
  path: tests/v1/worker/test_gpu_worker_weight_transfer.py
  commit: b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99
  sha256: 38d6e747459d5603c2d4d5e3ecd03e8d3a65a6591c98276767e1bb122a9a3ebc
- source: vllm-project-vllm
  path: docs/training/weight_transfer/README.md
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: f99e82bb5c95f9e3353d8e27d64ee8d2ab48a05f9ecd270e5334bcbb697dbdc7
- source: vllm-project-vllm
  path: docs/training/weight_transfer/base.md
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: befc4b02a9839213dbde4393ba6730510ecd3e1de397fcabeb61fdfe8a98aaf1
- source: vllm-project-vllm
  path: docs/training/weight_transfer/nccl.md
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: ac863b4183ed7f3e6dd1cc365070162ebfba739a31bc422edaea97f8af98da91
- source: vllm-project-vllm
  path: docs/training/weight_transfer/ipc.md
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 67d977b79d936886c30312a48c7457202e6acaf385a8bf693f56314e3687d2fd
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/base.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 483e5d894d8c76898dfbd9851d5d71a02ff4775d4bc98e9110da2079e82049f6
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/factory.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: f94d93413002061cfeeea79af68745d589b9b6adbc14b1c08a0525166d010426
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/nccl_engine.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 28c3c1abbd3f2c264965ebbaf67c8292888dbcb4cfdf2a2a741831da11a14965
- source: vllm-project-vllm
  path: vllm/config/weight_transfer.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: cd633f19aaa5b9327398a0dcf98f730ef37d388d6e5bd492e98fab434d61c825
- source: vllm-project-vllm
  path: vllm/v1/worker/gpu_worker.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: a60f9d8c4935eb8e8949ea706a5922aae5df711c32599236319e6b145ad404da
- source: vllm-project-vllm
  path: tests/v1/worker/test_gpu_worker_weight_transfer.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 6207d97b7673c913ab8210b9723c97675058b998e42a6942617742ff797573ff
- source: vllm-project-vllm
  path: docs/training/weight_transfer/m2n.md
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: c158fe7883ca0e20cef9a8a1e8d5cf0252c621ff0489af3bf7e0726eb8d71c27
- source: vllm-project-vllm
  path: tests/distributed/test_weight_transfer_m2n.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: c055cc2308f8489228cc2b39693766ccacd385eb406718b58e8f9753d0dc7be1
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/m2n_common.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: ee82a9ee1dd81fee9cfaf4a58b658948f99979299c84254439a30bd14fa5bbea
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/m2n_engine.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: e58cd48641eedac5eba49da25577e9e85eb63b1769486923de12228712eb5728
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/m2n_trainer.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 32a81809f00334a738a4f90d6795abdff3dc30a82221e34d991019444f0b8722
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/nccl_common.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 810fec408ffaee61fbcc9a1e3fee7654d706ef869a54ebd3113262189bf7157c
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/sharded_rdt_engine.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: eb6e69688023ba67e499463967eaa67d0f5d2510cb1dd72b500c59f5ba4ec5c2
- source: vllm-project-vllm
  path: docs/training/weight_transfer/sharded_rdt.md
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 8d8e0626ca7e59dccb80cae82a9ef3db9ec89dfaa1f9ef867202951ec695d3ab
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/sharded_rdt_common.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: c67ef046b62b3bf60493b805cf39a542350e14b0a49f47151258cfede6002665
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/sharded_rdt_trainer.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 9a08f0d91be0bddecd15776e691ad6afc3a2e09286d16f401b4cbc1cbba47836
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/sharded_rdt_fake.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: ee11164e17b5f2793252ce77741b8b94e0583046abf896a590131b2008d1fbb9
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/m2n_layout.py
  commit: 25e7c5728d834335288d080e1c36810fa111d4da
  sha256: 133025922445c66c74cd0e18706f7fa216752e886d0820b943467a4530d814fa
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/base.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 759287da422a0f524ebe92c9ae7dd8d6f1b403e37426a57a5726fe02ad8a860c
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/nccl_common.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: bd7229a47991d3171ff9cddc12307e8bc00af119b0b8684fbf7395047349f322
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/nccl_engine.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 86b91366176e91408cef6dfe5c901fc8cb272dbbfbbc3d0dbfc892a028d94575
- source: vllm-project-vllm
  path: vllm/model_executor/model_loader/reload/__init__.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 7c34a846b4ce8afbe0f9b19217ca04d78aa89a24fdfeab9973307d8cafef17f4
- source: vllm-project-vllm
  path: vllm/model_executor/model_loader/reload/plan.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 8193ec5fd7cb1164b6abf042b0d19cc1c5b925b69bfff2eb5b5c5ebad741cf95
- source: vllm-project-vllm
  path: vllm/model_executor/model_loader/reload/lifecycle.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: c143aa12944b7af3deabc22552f8f6b66b7b28b6f506a0b0d22dbeec6d11351f
- source: vllm-project-vllm
  path: tests/model_executor/model_loader/test_reload_lifecycle.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 978354b6b50cb4b8a65d8ff5579976f633e35c43f64ae54e1b718e2ae8367e57
- source: vllm-project-vllm
  path: docs/training/weight_transfer/sharded_rdt.md
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: d7124b63716753147ba6ef75b9c987b783e0a4d9ec7715b60f314e529fb9dd24
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/sharded_rdt_common.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: dc488c5b0781656c3e296886ad064f2395e4960691c61035fc5896d7dfd40bbc
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/sharded_rdt_engine.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 506a36d957652c4735b02e1741cab38fd6d6005ff9ac31d3ed79c72fc390740b
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/sharded_rdt_trainer.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 1e16d8db6f8803301aacdd3bf35905ff75402341cd9833d468c2ddbba4c0f5b1
- source: vllm-project-vllm
  path: vllm/v1/worker/gpu_worker.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 75b922226252564f93c4c40c95a59f55ffc799025c63d0901050e3c19663f342
- source: vllm-project-vllm
  path: tests/v1/worker/test_gpu_worker_weight_transfer.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 872ad5c1f1bbe613b8cd0c763e30c915c843fee306f0acb4c351dc52a427fee9
- source: vllm-project-vllm
  path: vllm/v1/worker/gpu/model_runner.py
  commit: a2915755bf1dcaf80623e36d079713bfb190c1e7
  sha256: 70a936dbacfae65e227c12e731b5ca4e3003bbdeb12ab2b6987503f6f4f2a5bb
- source: vllm-project-vllm
  path: docs/training/weight_updates/engines/m2n.md
  commit: e87f2af7a56295e0ada7df45ca9ef681f033bc83
  sha256: 1f86de578d1a75bf6811992049b4f1a0cb5411a9f98fe1f3260b62c3ac748fea
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/m2n_engine.py
  commit: e87f2af7a56295e0ada7df45ca9ef681f033bc83
  sha256: c165f7613ca9ae7aaee3957f41ab2f373fb59f8d64bf5d3d27b6b0284832853f
- source: vllm-project-vllm
  path: tests/distributed/test_weight_transfer_m2n.py
  commit: e87f2af7a56295e0ada7df45ca9ef681f033bc83
  sha256: 72a8ddc30a2db4407e5046d0ad62abd006bc110aa1191bd4e650a185fff7e07a
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/base.py
  commit: 5f0a1dd04d9fcfaaf92803aed72a5d69939610c2
  sha256: b4c99a62495b2801ccd1cdbd09e0c4cb5d7266572010286f19d524b10952d908
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/nccl_engine.py
  commit: 5f0a1dd04d9fcfaaf92803aed72a5d69939610c2
  sha256: 5400ff60b75d1e89781b2b6f8a4f417eae8ccc72331b311d56b302be22dc4022
- source: vllm-project-vllm
  path: vllm/config/weight_transfer.py
  commit: 5f0a1dd04d9fcfaaf92803aed72a5d69939610c2
  sha256: b9ea6552484f78f3e98f04ee4df7cbf4578e9ef47c2159e6747d0ff21eb8c3b8
- source: vllm-project-vllm
  path: docs/training/weight_updates/engines/sharded_rdt.md
  commit: 5f0a1dd04d9fcfaaf92803aed72a5d69939610c2
  sha256: e45b56763b1891abf9a03b42c101e32ca7a661966b26e427831c5e08b48afc0d
- source: vllm-project-vllm
  path: vllm/distributed/weight_transfer/sharded_rdt_engine.py
  commit: 5f0a1dd04d9fcfaaf92803aed72a5d69939610c2
  sha256: cf3ae207bb0ed30b9b6c6c1f443c0de3eb61642ff852d5dd2598aa0ec81b5265
retrieved_on: '2026-11-18'
---

# vLLM 权重传输：双端协议、缓冲生命周期与版本提交

## 5f0a1dd04d9f 的当前更新返回边界与弃用方法

基础接口说明当前引擎在 `update_weights` 返回前应用更新，`drain_pending` 现为弃用的空操作，`layerwise_groups` 也已弃用。调用方应检查实际更新 RPC、worker 及全部副本的最终版本，避免将额外 drain 当成成功证明。`nccl` 接收路径改从 `torch.accelerator.current_stream()` 取 stream，需和目标平台实现匹配。旧 sharded-RDT fake 文件已从这版树中移出，历史源码入口保持旧提交，当前后端沿 engine/trainer 与测试查证。

[vllm/distributed/weight_transfer/base.py](https://github.com/vllm-project/vllm/blob/5f0a1dd04d9fcfaaf92803aed72a5d69939610c2/vllm/distributed/weight_transfer/base.py) · [vllm/distributed/weight_transfer/nccl_engine.py](https://github.com/vllm-project/vllm/blob/5f0a1dd04d9fcfaaf92803aed72a5d69939610c2/vllm/distributed/weight_transfer/nccl_engine.py) · [vllm/config/weight_transfer.py](https://github.com/vllm-project/vllm/blob/5f0a1dd04d9fcfaaf92803aed72a5d69939610c2/vllm/config/weight_transfer.py)

这版 Sharded RDT 文档要求 direct reload、Ray executor、双端 Ray ≥2.56、NIXL 和训练/推理独立 GPU。worker 按 load plan 拉取自己拥有的 TP/EP 片段，接收 arena 先承接传输，再复制到目标张量；需完整加载的 fallback 单独按原名物化。gather unit 依 metadata 顺序和 buffer_bytes 划分，各 rank 的集合通信顺序必须一致。旧版逐层分组和 host-staging 参数按旧提交复现，采用当前 backend 前核对两端 metadata、资源峰值与最终参数。

[docs/training/weight_updates/engines/sharded_rdt.md](https://github.com/vllm-project/vllm/blob/5f0a1dd04d9fcfaaf92803aed72a5d69939610c2/docs/training/weight_updates/engines/sharded_rdt.md) · [vllm/distributed/weight_transfer/sharded_rdt_engine.py](https://github.com/vllm-project/vllm/blob/5f0a1dd04d9fcfaaf92803aed72a5d69939610c2/vllm/distributed/weight_transfer/sharded_rdt_engine.py)

本节为固定源码审阅，未执行上游或 HCU 训练。既有章节继续按各自固定版本使用。

## 同步不是单向拷贝

RL轮次需要明确训练更新后的参数、每个推理副本安装完成、旧KV处理和policy版本。工程入口见[总览](../overview/engineering-guide.md)。当前weight-transfer系统将source、control-plane client、trainer transport、inference transport分开，各端有独立factory；这方便复用消费者wrapper，也使错误更容易隐藏在端与端之间。

## 从训练 export 到 worker 的链路

`WeightSource.metadata` 声明 wire name/dtype/full shape、参数 owners 和分片布局；`iter_full()` 提供拥有参数的完整张量，`iter_local()` 提供本地分片。`VLLMWeightSyncClient` 将初始化、start/update/finish 及 shutdown 控制调用转给 consumer 持有的 rollout 池；`TrainerWeightTransferEngine.send_weights()` 协调 start→一或多次 update 及 data-plane→finish；worker 的 engine 加载、postprocess；消费者再查证版本，不能把底层传输完成当作业务版本已正确发布。

HTTP/Ray client必须触达全部replica并等待完成，不能将权重操作当普通load-balanced推理请求。worker测完不证明train source正确；需要同时确认Megatron/Bridge或FSDP export没有错合并QKV、错专家归属、漏tied参数/scales。

## 两个 metadata 通道与 collective

当前 `metadata` 必须实现为 `functools.cached_property`，子类若仍写成 `metadata()` 或普通 property 会在定义时被拒绝。各训练 rank 保存相同的全模型有序 `ParamMeta`；其中 `owners` 是拥有该参数的全局训练 rank，`mesh_shape` 和 `placements` 描述其布局。元数据只声明，不应隐式传输；模型应先完成分片，再首次读取并冻结 metadata。旧的 `held_names()` 和独立 `M2NWeightSource` / `DTensorModuleSource` 接口已由这套声明取代，不能混用旧消费者。

`ModuleSource` 读取 DTensor 的全局 shape/dtype 和 device mesh；`iter_full()` 对各自拥有的 DTensor 调用 `full_tensor()`，`iter_local()` 通常取 `to_local()`。无法按普通 Shard/Replicate 表达的布局（如 Partial）被声明为 replicated，local 路线也会 gather；不能无条件宣称使用它就没有完整张量。`ModuleSource` 不自动为只持有局部模块的 PP rank 构造相同全模型 metadata，这类消费者须提供正确的自定义 source。

两个迭代模式分别实现，不自动互相推导；每个 rank 只按 metadata 顺序 yield 自己的 `owned_names(rank)`，name/dtype/full 或 local shape 必须匹配。**所有训练 rank** 构建 engine 并并发、同序调用 send_weights，参数的全部 owner 参与相应 gather；M2N 则每个 rank 参与全部 reshard。只让 rank0 运行仍可能在数据发送前就卡在训练内部 collective。

`TrainerInitInfo.rank`显式传入，backend由class常量选择；`WeightTransferConfig`在inference端只选backend。packed、buffer等双端必须一致的wire设置由trainer init握手传达，不应在consumer各端另写不一致默认值。

## 逐层 group 与内存上限

`layerwise_groups` 用参数名字中最外层数字索引划分 layer，MoE `layers.3...experts.7` 按3归组，避免同层专家被拆开；无索引的 embedding/final norm 等形成独立段。sharded-RDT 当前校验展开后的 group 顺序与 metadata 完全一致，因此同层名字在它的 metadata 中须连续；不满足时由该 source 调整顺序。dense NCCL/M2N 不共同要求逐层连续，不能把 RDT 的分组约束推广到所有 `WeightSource`。

逐层gather/传输将临时full tensor、receiver staging等限制在layer/group尺度，但不是零副本。错误group可能把整模型放进一个buffer；过细group增加消息和generator/collective开销。分组按真实module依赖选择，不能将一个需要共同post-load的leaf任意跨组。

部分 ownership 现在通过各 `ParamMeta.owners` 声明；非 owner 不 yield 该参数。sharded-RDT 从相同 metadata 构造路由，并在初始化时校验各 producer 的 metadata 摘要；dense NCCL 也支持满足约束的多 broadcaster。两种协议的发送职责和内存代价不同，不能靠换一个 hook 等价迁移。RDT/NIXL 等须实际安装与平台验证，不能凭 factory 登记就写可用。

## Transport 选择与并发

| Backend | 典型布局 | 重点风险 |
| --- | --- | --- |
| NCCL dense/packed | 训推分离，所有 worker 接收，可有多个 first-owner broadcaster | broadcaster 映射、world/rank offset、packed metadata、receiver 与 broadcast 同时 rendezvous |
| IPC | 同设备可共享tensor | 句柄、source storage存活、进程/设备映射与平台支持 |
| sparse NCCL | 明确checkpoint坐标的delta | patch基版本、索引/shape和多轮完整性 |
| sharded RDT | 大MoE、receiver只需自己的slice | partial ownership、layergroup、transport/watchdog、实际NIXL依赖 |
| nccl_m2n | 训练/推理不同shard布局 | reshard plan、每rank范围与consumer正确导出 |
| ModelExpress | immutable version/checkpoint+delta | 额外包、published version和可选测试矩阵 |

NCCL receive与sender broadcast须并发执行；控制RPC若等receiver完成后才开始send，会形成自造死锁。HCU端逐项核对RCCL/IPC/backend实现及版本，官方NCCL通信语义不能直接等同所有HCU transport。

分区 source 的参数由各自 first owner 广播，transfer group 前部容纳这些 broadcaster（总是包括 rank0），随后才是推理 workers；其他 broadcaster 在别人的轮次也接收并丢弃数据，以维持 collective 顺序。每个 rank 所拥有参数必须共享同一 first owner，rank0 若拥有参数还须是其 first owner，初始化会拒绝不满足的声明。任一 broadcaster 中途失败可能使其余参与者持续阻塞，须核销并重建训练/推理传输状态，不能在原通信组盲目重发。

NCCL receiver 按 target/draft 和 `src` 分别缓存参数列表。首轮、重新初始化后或 names/dtypes/shapes/顺序变化时必须发送完整列表；后续全空列表表示复用原缓存，首次为空并不验证成功加载了模型。`b7a65380bc03` 的 trainer 在准备不同 metadata 时先清发送缓存，在传输后、finish 前记录接收端实际持有的 metadata，避免失败轮后错误复用更旧的列表；它不代表该轮模型已成功提交。手写 HTTP payload 须承担同一协议校验。

## M2N：本地分片与直接落参的边界

`nccl_m2n` 消费统一 `WeightSource` 的 `ParamMeta` 和 `iter_local()`，不再使用独立 source 子类。每个参数须由全部训练 rank 按 rank 顺序拥有，支持 1D/2D mesh 及 Replicate/Shard；PP 等分区 owners 在初始化即被拒绝。Partial 不能直接作为 shard 发送，`ModuleSource` 会改为 replicated 并 gather。自定义 source 必须显式描述布局并提供匹配的本地张量。source/destination 及有序参数计划在初始化时固定并交换摘要，不能每轮静默换布局。

接收端只有未量化且 PP=1 才尝试直接写活参数，还须逐项通过真实名字、dtype、连续存储、loader 身份和声明分片维度校验。shape 相等不够：未知/缺失/wrapped/partial loader、packed 或 transformed 元数据、GPT2 模型级变换等走 full-tensor fallback，再调用模型 `load_weights`。同一 module 有已解析的 fallback 参数时，其直接路径兄弟也降级，避免 layerwise finalization 用旧存储覆盖新值。fallback 的完整张量在接收端形成，训练端仍发送本地分片；收益要按日志中的 **direct byte coverage**、实际网络字节和峰值判断，不能数参数个数。

训练各 rank 同序 reshard，rank0 的接收控制调用与数据面并发；正常路径等待 update、finish 及 round outcome/ACK。发送前同步 producer stream，Torch buffer 用 record_stream 或保留 owner 到最终同步；裸指针的设备、布局和存活期由调用方保证。固定实现要求额外 nccl-extensions/nccl4py 与兼容 NCCL（指南为 >=2.30.5），这些不是默认安装依赖，也不证明 RCCL/HCU 支持。读取了 destination 单元用例和部分分布式测试入口，本轮未运行这些设备测试。

## Sharded RDT：静态 loader 计划与完成边界

此路线在初始化阶段把模型置于 meta，通过 `FakeRDTTensor` 运行真实 loader，记录允许的 view/slice 操作到 `copy_` sink，并保存目标 shape/stride/offset。真正读数据、算术、`.to()`/`.float()`/`.item()`、bool-mask 或 `.data` 等不在支持范围；broadcasting copy 被拒绝。plan 构建时，实际发生 copy 却未完整 bake 的 live name 抛错，没有运行中自动回退到普通 loader。每轮复用静态计划，不能据此推断任意模型或任意后续名字变更都能支持。

receiver 只 pull 所需 slice，但 producer 仍按 group gather/export；`ParamMeta.owners` 解决 ownership，不消除训练内部 collective。下一次 gather 前，只有未释放 group 超过 lookahead 时才阻塞等待 credit；credit 要在所有 live consumer 的 free signal 到齐后释放，驻留上限是 `gather_lookahead + 1` 个 group，而单个大 embedding/group 仍可能很大。receive/serve ring 还占额外缓冲与 NIXL 注册资源，不包含在推理 KV 的 `gpu_memory_utilization` 预算内。

`update_weights` 路线会把 scatter/量化交给后台队列；成功返回的 `finish_weight_update` 才表明 drain 已等待 process/quant 队列、stream 和 pending free RPC，避免迟到 credit 污染下一轮。process 错误可能在 free RPC 排空前抛出，失败后不能直接复用 credit 开新轮。shutdown 会记录 drain 异常并限时 join 线程，因此 shutdown 返回不能补作 finish 成功证据。`live_consumer_ids` 必须由所有训练 rank 使用相同集合；降级只改变本轮 live 数，原 provisioning geometry 仍冻结，不自动提供重分片或版本事务恢复。

当前 GPU staging 要求 Ray >=2.56，host staging 另需 >=2.58；同时需要 NIXL、Ray executor 及训推分离，并拒绝 EPLB。参数名字与 group 必须覆盖同一 leaf 的依赖，完整发布仍检查全部副本、后处理、版本和新 policy 的 logits。这里核对的是固定实现的选择与完成语义；未执行 RDMA、Ray 或 HCU 集成验证。

## 版本提交、测试与回退

当前 HTTP 路线允许 trainer 不安装 vLLM，但消费者仍须遵守同一初始化、collective、分块和存储完成契约。NCCL 初始化需要 trainer 与接收端并发进入通信组，并按协议参加初始 warmup collective；同步接收 RPC 与发送数据会制造死锁。shutdown 只释放传输通道，可以保留推理服务。

Packed NCCL 在超过阈值后闭合 chunk，跨阈值 tensor 仍在本块；packed IPC 在下一 tensor 将溢出前闭合，单 tensor 超 buffer 直接失败。不能共享一个凭直觉编写的 chunk splitter。发送存储须一直保留到消费者完成，协议接口存在也不代表目标平台已实现相应 IPC 或通信路径。

官方文档明确：update 失败可留下部分已加载参数，health 仍200，随后 finish 被拒绝。恢复生成前应从可信完整参数重新执行 start→全部 update→finish 并检查每个副本；不能继续半轮、只补最后一块或只写 version。GPU worker 还在 draft 更新期间处理共享的未量化 LM head 与量化副本，finish 后重新派生副本，失败时恢复相应 head 状态；target/draft、scale 和缓存需单独回归。

worker 当前在 start 可能移动权重之前就登记 target/draft 的 incomplete 标记，只有该对象成功 finish 才清除；一次失败不能靠更新另一对象来核销。update 异常会结束活动会话并保留 incomplete；本轮 `b7a65380bc03` 的 finish 异常在所有模式都结束会话，不能继续沿历史 layerwise 路线就地重试 finish。临时 KV 借用在收尾释放不等于参数已恢复，成功 target finish 后还调用 on_target_weights_replaced 后处理 hook；失败后先核对实际状态，再决定完整重载或重建。

暂停生成并处理在途请求→start→传输全部group→load/postprocess→finish(版本)→全部副本查证→恢复生成。`/update_weight_version`仅改标签不能代替装载；control回执、参数校验、固定prompt logits/logprob与样本policy版本共同构成证据。

worker测试覆盖double-start、会话外update、rank-local payload选取、LoRA命名和委派；真实distributed测试再验证transport/collective，模型测试覆盖loader和quantization。可选backend缺package时保留skip，不把全局测试绿灯称该backend已验。

OOM/卡住时分别量化export/gather、packing、发送、receive、load/postprocess与barrier，并记录per-layer bytes、峰值、model参数总量和网络数据量。接收端失败或controller timeout先核对原操作状态与每worker版本，保留失败证据，按可信checkpoint/version重建；不假定半轮更新具有整模型事务回滚。

## 当前 direct 默认、完整性与文档分歧

固定 `b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99` 的当前教程入口为 [weight_updates/README](https://github.com/vllm-project/vllm/blob/b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99/docs/training/weight_updates/README.md)，backend 说明位于其 `engines/` 子目录；旧 `weight_transfer` 引用保留历史身份。`VLLM_RELOAD_MODE=auto` 在 runtime weight-transfer 配置及准入条件满足时默认 direct，不满足则记录原因走 layerwise；实际模型以冷启动的 checkpoint-layout 记录决定 `reloads_directly(model)`，后续改环境变量不会补出该记录。RDT、offload、torchao 等另有拒绝条件，不按一个参数把活动模型切换路线。

当前 [direct 教程](https://github.com/vllm-project/vllm/blob/b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99/docs/training/weight_updates/direct_reload.md) 列出显式 direct 支持若干 online quantization，而同提交 `reload/direct.py::_module_refusal` 仍对 `OnlineLinearBase` / `OnlineMoEMethodBase` 拒绝：显式 direct 抛错，auto 不建立 direct 记录。这项文档/源码分歧不作为已可用配方；以实际安装提交、模型量化类、冷启动日志与两轮 refit/post-load 数值验收确认。NCCL `use_load_plan` 也继续拒绝 online quantization，不能据教程表推断该组合放开。

direct finish 检查本轮是否加载冷启动记录的参数，tied aliases 和明确 sleep-preserve 名称按实际参数身份处理；loader 返回 `None` 不报告 loaded names 时不执行完整性检查，dummy 冷启动后的首次更新只建立 required 集合，不能用“未报错”证明全量覆盖。绕过 `load_weights` 的 M2N/LoadPlan 直写调用 `mark_loaded`，规划 trace 本身不计为真实加载；consumer 仍须检查名字、分片、scale、全部副本与 logits。

LoadPlan 现允许 loader 自己的元素级 `copy_` cast，接收端必须用 `copy_` 而不是按原 dtype 生拷 bytes。`load_planned` 批量持有源 tensor 至拷贝完成，流式 iterator 不可复用一块已被下一项覆盖的 buffer；批次阈值也不限制 fallback 列表的全部驻留。任何模式 finish 失败后都须新一轮完整更新或重建，历史 `a2915755bf1d` 的 layerwise 可重试状态说明仅适用于该版本。

RDT 的 `_skip_layerwise_reload` 模块可在既有 host 存储直接写入，不能把 GPU leaf 的 materialize/量化时序套到它；相应 CPU-offloaded table 单测检查地址/loader 和多轮收尾。本轮 trainer 出错后不再等待仍阻塞的 RPC 线程，但线程/worker 可能继续，不能当作已取消数据面。新的 sparse_disk/Connex 仅作 [官方 backend 导航](https://github.com/vllm-project/vllm/blob/b7a65380bc03ee99cd3c1d70a4fb1de0d784ba99/docs/training/weight_updates/README.md#available-backends)，未补称它们在 HCU 或任意 RL consumer 已验证。

## 固定证据与验证范围

- [docs/training/weight_transfer/README.md](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/docs/training/weight_transfer/README.md)
- [docs/training/weight_transfer/base.md](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/docs/training/weight_transfer/base.md)
- [docs/training/weight_transfer/nccl.md](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/docs/training/weight_transfer/nccl.md)
- [docs/training/weight_transfer/ipc.md](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/docs/training/weight_transfer/ipc.md)
- [vllm/distributed/weight_transfer/base.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/distributed/weight_transfer/base.py)
- [vllm/distributed/weight_transfer/factory.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/distributed/weight_transfer/factory.py)
- [vllm/distributed/weight_transfer/nccl_engine.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/distributed/weight_transfer/nccl_engine.py)
- [vllm/config/weight_transfer.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/config/weight_transfer.py)
- [vllm/v1/worker/gpu_worker.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/v1/worker/gpu_worker.py)
- [tests/v1/worker/test_gpu_worker_weight_transfer.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/tests/v1/worker/test_gpu_worker_weight_transfer.py)

- [docs/training/weight_transfer/m2n.md](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/docs/training/weight_transfer/m2n.md)
- [tests/distributed/test_weight_transfer_m2n.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/tests/distributed/test_weight_transfer_m2n.py)
- [vllm/distributed/weight_transfer/m2n_common.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/distributed/weight_transfer/m2n_common.py)
- [vllm/distributed/weight_transfer/m2n_engine.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/distributed/weight_transfer/m2n_engine.py)
- [vllm/distributed/weight_transfer/m2n_trainer.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/distributed/weight_transfer/m2n_trainer.py)
- [vllm/distributed/weight_transfer/nccl_common.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/distributed/weight_transfer/nccl_common.py)
- [vllm/distributed/weight_transfer/sharded_rdt_engine.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/distributed/weight_transfer/sharded_rdt_engine.py)
- [docs/training/weight_transfer/sharded_rdt.md](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/docs/training/weight_transfer/sharded_rdt.md)
- [vllm/distributed/weight_transfer/sharded_rdt_common.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/distributed/weight_transfer/sharded_rdt_common.py)
- [vllm/distributed/weight_transfer/sharded_rdt_trainer.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/distributed/weight_transfer/sharded_rdt_trainer.py)
- [vllm/distributed/weight_transfer/sharded_rdt_fake.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/distributed/weight_transfer/sharded_rdt_fake.py)
- [vllm/distributed/weight_transfer/m2n_layout.py](https://github.com/vllm-project/vllm/blob/25e7c5728d834335288d080e1c36810fa111d4da/vllm/distributed/weight_transfer/m2n_layout.py)

本页在 2026-11-04 按具体机制阅读上述固定源码和教程（大型 engine/trainer/test 文件为选段追踪，非逐文件全读）；官方接口、上游测试内容、HCU 分支支持及现场实测分别判断。本轮没有执行 GPU 测试，也不宣称覆盖全部模型或 transport。更新时复核总览、两个机制专题、训练框架适配器、调用方测试与 Skill；普通查询可继续追在线 PR 和固定源码，不能将查询缓存自动升级为共享结论。


## 2026-11-18 固定主线复核

以下按 `a2915755bf1dcaf80623e36d079713bfb190c1e7` 实际消费者说明，旧固定证据仍保留其版本范围。

### NCCL opt-in LoadPlan 与统一 source

`WeightSource` 的 cached metadata / iter_full / iter_local、同序 owners 与全 rank 参与合同继续适用，本轮 base 的主要变化是文档格式和小 dataclass slots，不把它描述成再次替换整套 source API。NCCL 新 `NCCLTrainerInitInfo.use_load_plan=False` 为显式选项，init 把完整 metadata 发给 worker，所有 trainer rank 在 RPC/broadcast 前检查 name/dtype/shape 是 init manifest 的子集；计划失败后 trainer 仍保留该约束直到 re-init，避免 worker 中途拒绝而 trainer 卡在 collective。

plan 只允许 `VLLM_RELOAD_MODE=direct`、无 EPLB/online quantization；init 前置拒绝在 start_reload 之前，失败会关闭新通信组。首次 **target** `start_weight_update` 在 start_reload 还原真实存储布局后才 `plan_loads`，因此会增加首次 trace 时间；draft 不走此计划。仅逐字节 copy 的名字可直接写计划中的 live tensor，需算术/转换或复合 loader 的名字按计划 fallback 送完整 tensor 调真实 load_weights，若组合 loader 自身不写任何目标则规划拒绝。计划目标只可在 start/finish 之间写，不可当可读快照。

first-start 规划失败已经可能留下 mid-reload，worker 取消计划并抛异常；后续普通 loader 路线需要重新完整装入可信权重，而非只重试最后 chunk。重新规划需 re-init。**这是 NCCL 的失败/回退选择，不改变 RDT FakeRDTTensor 静态 bake 的无自动 loader fallback 合同**。reload lifecycle 的 process-wide active flag 在 finish 调用下层 finalize 前即清除，故 flag=False 本身不能证明 post-load 成功。

### RDT host staging、并行 stream 和 credit

`staging_device="gpu"`、`stages_in_flight=1` 保留默认；host staging 需 Ray≥2.58（GPU 仍≥2.56）、CUDA host-register/NIXL 等实际准入。有效 lane 是 owner-connected trainer stream 数与 stages_in_flight 的较小值，至少1；每 worker pool 为 `lanes × num_rdt_buffers × rounded_slot_size`，slot 由最大 packed chunk 向上按256MiB取整或更大 presize floor。不能按 PP 数直接假定 lane 数，也不能把 pool 计入已限制的 KV memory utilization。

host slot 先精确分配 pageable 范围，再整块 cudaHostRegister/NIXL 注册，随后异步 scatter 到 GPU；这里不用 Torch pinned allocator 的幂次取整/缓存。复用 slot 前先等本代 queued/done 计数，证明该代 read-done event 已记录，再等 event 证明 GPU 已读完；只等上次记录的 event 不够。sync0 固定串行完成双端注册，sync1 才启流水；lane 等旧 slot 时让其他在途 lane 进展，不能以一个阻塞 wait 引入跨 replica 自造死锁。

re-init 在候选 routing/plan/pool 中构造，预注册和处理线程启动成功才 commit；已有 worker 后必须保持 staging-device/lanes/K 几何。失败只释放本次新 slot，旧活跃 slot 保留。host slot 释放先 NIXL deregister 再 host unregister；任一步失败或线程未停仍可能读取时，park 并保持 page-locked/强引用，记录泄留而不强行释放。它是故障保护，不能承诺 shutdown 后主机内存全回收。

free_group 增加 sync_idx：早到的未来轮 credit 留待相应 begin_sync，过期轮不计入当前，避免 rank 起步不同丢信号或错放下一轮。但各 rank 的 live set/初始geometry仍需一致，finish 继续 drain process/quant/stream/free RPC；失败不能用 shutdown 返回或一个 flag 替代完成证明。

### Worker 事务边界

Worker 仍在 start 可能移动参数前标记 target/draft incomplete；update 失败结束 session 并保留 incomplete。direct finish 失败结束 session，不能就地重试 finish；layerwise 仍须按其真实失败状态判断。成功结束才核销对应对象，不能靠更新另一对象清掉失败。

target 完成后改调用 `model_runner.on_target_weights_replaced()`，draft 不调用它。当前实际 hook 在存在 draft 时刷新其派生的 quantized LM-head copies，不是旧 reset_lora_state，也不表示 KV/encoder/mm cache 都已清理；普通 runner.reload_weights 另外显式重置 encoder/mm caches，传权消费者须沿自己的完整控制链查证。incomplete 核销与 session 结束发生在该 hook 前，因此最终 RPC/hook、真实参数/post-load/KV与全部副本版本还要一起查证。`prefill_context_kv_only` 已释放 draft weights 时明确拒绝 draft 更新。来源 worker/reload 生命周期单测已读，未执行上游 CPU/GPU/RDMA；错误后不声明整模型原子回滚。

固定入口：[vllm/distributed/weight_transfer/base.py](https://github.com/vllm-project/vllm/blob/a2915755bf1dcaf80623e36d079713bfb190c1e7/vllm/distributed/weight_transfer/base.py)；[vllm/distributed/weight_transfer/nccl_common.py](https://github.com/vllm-project/vllm/blob/a2915755bf1dcaf80623e36d079713bfb190c1e7/vllm/distributed/weight_transfer/nccl_common.py)；[vllm/distributed/weight_transfer/nccl_engine.py](https://github.com/vllm-project/vllm/blob/a2915755bf1dcaf80623e36d079713bfb190c1e7/vllm/distributed/weight_transfer/nccl_engine.py)。本轮没有安装、运行上游测试或执行 HCU 训推验收。

## NCCL M2N 的计划和更新边界

独立 M2N backend 先核对训练来源、接收 mesh、load plan 和兼容的 NCCL/nccl-extensions。默认接收 mesh 走全 tensor staging，显式 `(dp, tp)` 可使用支持的分片直收。调用者分别验证 TP shard 布局、staging、按 tensor fallback 与实际 reload 完成。`check_plannable` 拒绝的模型需另选后端，初始化失败时的通信器清理也不能释放未完成的权重更新门槛。HCU rollout 继续按实际分支与底层库验证。

[m2n.md](https://github.com/vllm-project/vllm/blob/e87f2af7a56295e0ada7df45ca9ef681f033bc83/docs/training/weight_updates/engines/m2n.md) · [m2n_engine.py](https://github.com/vllm-project/vllm/blob/e87f2af7a56295e0ada7df45ca9ef681f033bc83/vllm/distributed/weight_transfer/m2n_engine.py) · [test_weight_transfer_m2n.py](https://github.com/vllm-project/vllm/blob/e87f2af7a56295e0ada7df45ca9ef681f033bc83/tests/distributed/test_weight_transfer_m2n.py)
