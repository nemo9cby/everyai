---
title: "Paper Digest: 2026-12-08"
categories: [Paper Digest]
tags: [AI, Foundation Models, Post-Training, Reinforcement Learning, Distributed Systems]
---

今天最值得看的 paper 是 **MiniMax-M4: Scaling Model Intelligence Under Compute Constraints**。

这是一份少见的全栈 technical report。MiniMax-M4 是一个 open-weight、natively multimodal 的 MoE，拥有 2.74T 总参数、每 token 激活 66B 参数，以及 1M-token context window。论文真正值得关注的地方，是它怎样在受限且异构的算力池上同时扩展 model size、long-context inference 和 agentic RL。

M4 的答案可以概括成一条完整链路：用 sparse architecture 降低长上下文成本，用自动化系统持续生成可验证的 RL tasks，把 28 个 domain specialists 分开训练，再通过 multi-teacher on-policy distillation 合回一个通用模型，最后用专门的 rollout-training infrastructure 支撑百万 token、多轮、重尾分布的 agent trajectories。

## Scale out 28 个 RL experts，再 scale in

M4 没有让一个统一 policy 同时在所有 domain 上直接做 RL。团队从同一个 SFT checkpoint 出发，并行训练 28 条 domain-specialized tracks，覆盖 coding、terminal use、computer use、design、cybersecurity、science、finance、legal、consulting 和 circuit engineering 等领域。

这种 scale-out 方式让每条训练线可以使用自己的 harness、reward 和数据分布，也减少跨领域干扰。代价是最后会得到大量能力互补的 specialist policies，无法直接部署成一个统一模型。

M4 用 **Multi-Teacher On-Policy Distillation（MOPD）** 完成 scale-in。Student 自己在 environment 中生成 trajectory，对应 domain expert 在完全相同的 prompt、历史输出、tool response 和 environment observation 上，为 student 已经采样出的 token 计算 log probability。Expert 和 student 的 token-level log-probability gap 形成 dense supervision。

这个设计有两个重要的工程优势：

- experts 不需要各自维护一套 rollout environment fleet；
- 系统不需要传输完整 vocabulary distribution，只需让 frozen expert 通过 batched prefill 给已完成的 student trajectory 打分。

Student 学到的是 expert 在自己真实访问状态上的判断。论文称合并后的模型能匹配多数 specialist ceiling，并在若干 domain 上略微超过单个 expert。

## 先学 trajectory 前缀

Long-horizon distillation 的直接做法很浪费。Student 的动作和 environment outputs 会逐步偏离 expert 熟悉的分布，越靠后的 context 越可能成为 out-of-distribution tail。若从训练开始就处理完整 trajectory，大量昂贵 token 会贡献带偏差的 teacher signal。

M4 使用 **staged horizon expansion**。训练先只覆盖 trajectory prefix，再根据收敛情况逐步延长 horizon。论文给出的三个 benchmark 中，初始 prefix stage 已经弥合至少约 80% 的 expert gap，只消耗 full-length training 约 10% 到 15% 的 GPU hours。后续扩展把 student 推到接近或略高于 expert ceiling，总成本约为 full-length budget 的 40%。直接从完整 trajectory 开始训练，在消耗超过 2.5 倍 staged expansion compute 后，部分任务仍低于 expert ceiling。

这里的核心判断很实用：early trajectory states 更接近 expert 自己会访问的分布，teacher signal 更可靠；先吸收这部分能力，也能避免 rollout、expert prefill 和 optimization 长时间被 noisy tail 占满。

## MSynth：让 RL task supply 跟上 compute

更多 RL compute 只有在 task supply 同步增长时才有意义。M4 的 **MSynth** 把每个 agent task 标准化成 `(Query, World, Verifier)`：

- Query 用自然语言描述目标，不泄露解法；
- World 提供隔离且可复现的 container、workspace、desktop 或 multi-service network；
- Verifier 通过 hidden tests、executable assertions 或 rubrics 检查最终状态。

它同时运行通用 task mining 与三类 targeted pipelines：补充弱项 category，从去标识的线上失败中抽取 task seed，以及从用户授权的内部 workspace snapshot 重建真实失败场景。所有候选任务都会进入 Mill，由彼此隔离的 Author、Solver 和 Reviewer 反复降低 false positive、false negative 与 reward-hacking loophole。

对于 coding tasks，这套系统从真实 repository、pull request 和 coding-agent failure trajectory 构造 environment，并用 deterministic tests 验证结果。对 post-training 团队而言，这部分和 loss function 同样关键：当 28 条 specialist tracks 同时扩展时，低质量 verifier 会把更多 compute 变成更快的 reward hacking。

## Forge：为百万 token rollout 设计的训练系统

M4 的 post-training framework 叫 **Forge**。它需要同时处理 2.74T 参数模型、几十个 experts、外部 agent harness、异构 accelerator pools，以及长度极不均匀的 multi-turn trajectories。

论文列出的关键机制包括：

- predictive rollout scheduling，降低重尾 trajectory 造成的 cluster bubbles；
- prefill/decode instance hot-switching 和 Fast MegaEngine long-tail decoding；
- delta-based expert hot-switching，让多个 domain experts 共享同一批 scoring instances；
- tiered Checkpoint Service，在 shared filesystem、DRAM 和 accelerator HBM 之间转换与传输权重；
- fine-grained online fault tolerance，避免一次 hardware fault 回滚整轮昂贵 RL progress；
- AFlow execution layer，让外部 harness 和 sandbox 不修改自身代码也能接入训练系统。

Forge 还做了 bidirectional rollout-training co-optimization。Rollout 会暴露 branching call tree、MoE routing、speculative decoding trigger 和 visual encoding 等结构信息，trainer 可以复用这些信息；trainer 反过来持续提供对齐后的 draft model 和更合理的 expert placement。RL pipeline 在这里已经是一套动态分布式系统，静态切分 rollout workers 与 trainers 很容易留下大量空泡和重复计算。

## Heterogeneous hardware 是 architecture constraint

M4 在每一层使用 MiniMax Sparse Attention 2（MSA2）。Shared-KV MQA 把每 token 的 KV footprint 相对上一代降低四倍，并通过 128 个 query heads 提高 arithmetic intensity。Fine-grained block selection、compressed indexer 和 lookahead 机制进一步把 indexing 与 KV loading 从 decoding critical path 移开。

MFlashKV 则允许 runtime KV cache 直接 offload 到 SSD，缓解长程 agent serving 中 HBM 被不断增长的 context 占满的问题。模型与系统一起针对不同 accelerator 的 HBM capacity、bandwidth、precision throughput 和 communication topology 设计。

论文报告，M4 在 Huawei Ascend 950DT 上达到每 chip 1,589 tokens/s，同时为单用户提供 100 tokens/s。该硬件只有 GB300 一半的 HBM capacity 和 bandwidth，以及约 13% 的 FP4 peak compute，但 M4 的 throughput 和 latency 仍能超过多种运行在 GB300 上的更小 open-weight models。

## RL compute 仍未出现明显饱和

M4 从 24K sparse-attention pre-training 开始，mid-training 分阶段把 context 扩展到 192K 和 1M，并加入大量 agent trajectories，最后用 trajectory-heavy SFT cold-start policy。Mid-training 和 RL 的 compute 分别相当于 pre-training budget 的 20% 和 21%。

论文称 28 条 expert tracks 与 MOPD consolidation 全程没有 loss spike，核心 agentic benchmark 的能力随 RL compute 持续增长，尚未看到清晰饱和点。报告中的 M4 在 FrontierCode-AA 2.0、Code Arena、Agent Arena、Posttrain Bench、Finance Agent 和 Design Arena 等评测上领先 open-weight peers，并在部分领域接近 proprietary frontier models。

最值得带走的结论，是 post-training scaling 需要三种供给同时增长：可验证任务、有效 teacher signal，以及能让 rollout 与 training 吃满异构算力的系统。缺少其中任何一项，新增 compute 都可能被坏 verifier、OOD trajectory tail 或 cluster bubble 消耗掉。

## 今天另外两篇相关论文

**DejaVuBench** 评估 agents 在每次处理 6M 到 35M 新 tokens 的 ultra-long-horizon streams 中能否真正从经验学习。实验发现 external memory 可以减少 exploration，却不能稳定提高最终成功率；不同 seed 留下的经验会造成长期性能分叉，memory-based retry 也不稳定优于 independent sampling。

**Nanolize Code with Agents** 让 agents 在 frozen behavioral checks 约束下重写成熟 repository。它在九个 repositories 上平均减少 45.3% 的 code tokens 并通过全部 715 个 checks，在另外 14 个跨七种语言的 repositories 上减少 58.8% 并通过全部 603 个 checks；下游 Detectron2 understanding tasks 的 agent token usage 降低 36.5%。

论文：<https://arxiv.org/abs/2612.11484>

另外两篇：<https://arxiv.org/abs/2612.10884>、<https://arxiv.org/abs/2612.10354>
