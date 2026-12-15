---
title: "Paper Digest: 2026-12-15"
categories: [Paper Digest]
tags: [AI, Agentic RL, Code Agents, Post-Training, Reinforcement Learning]
---

今天最值得看的 paper 是 **ArtRL: Adaptively Rewriting Tasks Online for Agentic RL**。

它抓住了 agentic RL 里一个很具体的矛盾：训练集一旦固定，policy 很快就会把一部分任务做成送分题，另一部分任务则始终太难。前者几乎不给 gradient，后者持续产生 all-zero rollout groups。随着能力提高，真正处在学习前沿、能够提供有效信号的任务越来越少，RL 最终进入平台期。

ArtRL 把 task distribution 放进在线训练循环。每当一个任务失去学习信号，coding agent 会读取 policy 的 rollout，然后改写四个部分：instruction、environment、reference solution 和 verifier。训练任务由此成为会随 policy 能力更新的状态，不再是启动 RL 前一次性准备好的静态数据。

## Rollout 告诉系统该怎么改题

ArtRL 的 task rewriter 直接利用模型当前的失败轨迹。

如果 rollout 卡在某个明确步骤，rewriter 会补充局部 scaffolding，让任务仍然考察原来的能力，同时把难度拉回可学习区间。如果所有 rollout 都通过，它会加入更真实的 domain constraints，提高任务难度。如果任务已经偏离原始 skill，系统也会利用历史记录约束下一次改写，避免反复重写后只剩下表面相似。

这里有两层 memory。第一层保存单个任务的完整 lineage，包括历史版本、rollout 表现和改写结果。第二层汇总其他任务上的能力信号，用来判断当前 policy 已经掌握哪些模式、哪些难度仍然合适。任务难度因此由当前轨迹和全局训练状态共同决定。

这种设计比简单生成更多题更有针对性。训练系统可以知道模型在哪一步失败，也能知道某类要求是否已经普遍掌握。新增数据围绕当前 capability boundary 产生，task budget 被集中投向仍然能产生增量的区域。

## Verifier 必须独立于参考答案

让 agent 同时改 instruction、solution 和 verifier 有明显风险：它可能写出只接受自己参考实现的 grader，甚至无意中降低验证标准。

ArtRL 用 decoupled verification 处理这个问题。第二个 agent 在看不到 reference solution 的情况下，根据改写后的任务独立生成 verifier。这样，verifier 需要检查 instruction 要求的行为，无法针对某一份实现硬编码通过条件。

这一步对 verifiable RL 很关键。任务动态变化后，原有测试通常已经不够；直接让出题 agent 同时定义答案和评分，又会把 reward hacking 写进数据生成链路。Blind verifier generation 在 task evolution 和 grading independence 之间建立了一道工程边界。

Task refresh 还采用异步执行。Policy 继续训练时，后台根据最新 rollout 改写失效任务并完成验证，新版本准备好后再进入训练池。论文报告这部分没有增加 RL 的 wall-clock time。对于分布式训练系统，这个细节决定了 adaptive curriculum 能否真正落地。

## 1,235 个 seed tasks，超过更大的固定任务集

ArtRL 只使用 1,235 个 seed tasks，不加入 SFT。Qwen3.5-9B 在 Terminal-Bench 2.1 上从 22.2% 提高到 40.2%。同样设置下，fixed-task RL 达到 31.0%；一个使用 15,000 个任务训练的 9B 对比模型达到 26.5%。

在更大模型上，35B-A3B 从 31.7% 提高到 46.1%，122B-A10B 从 42.9% 提高到 56.0%。固定任务 RL 分别停在 39.6% 和 50.8%。增益还能迁移到 held-out coding、enterprise tasks、其他 benchmarks 和 unseen harnesses，并在 reward-hacking benchmark 上表现出更少的投机行为。

这些结果说明，agentic RL 的数据效率高度依赖任务和当前 policy 的匹配程度。一个持续更新的小任务池，可以比更大的静态集合提供更密集、更及时的学习信号。

## 对 post-training 系统的启发

ArtRL 可以抽象成四个工程原则：

1. **用 rollout 定位学习边界**：通过通过率、失败位置和轨迹形态判断任务是否仍然有效。
2. **保存 task lineage**：每次改写都保留版本、能力目标和历史结果，防止任务漂移。
3. **把出题与评分解耦**：独立 verifier 只根据 specification 构造测试，降低 reference leakage 和 reward hacking。
4. **异步更新训练分布**：让任务生成和验证与 policy optimization 并行，避免 adaptive curriculum 成为吞吐瓶颈。

对做 GRPO、terminal agents 或 repository agents 的团队，这篇论文最有价值的地方是把“动态课程”写成了完整系统。Policy、rollout、task rewriter、memory 和 verifier 形成闭环，每个组件都有清晰的输入、状态和安全边界。

## 今天另外两篇相关论文

**Stochastic Rounding Enables End-to-End Low-Precision Asynchronous RL** 研究低精度模型做异步 RL 时的 weight synchronization。Round-to-nearest 会让很多小更新在量化时消失，master weights 已经改变，rollout engine 上的 4-bit weights 却保持不动。把同步步骤换成 stochastic rounding 后，26B 模型的低精度 RL 可以匹配 16-bit 训练，同时 rollout 权重内存减少 2.75 倍，decode 速度约提高一倍。

**From Tasks to Projects: Long-Horizon Software Engineering Agents** 研究 coding agent 连续维护自己写出的代码时会发生什么。实验显示，agent 在自己的历史改动上继续工作时成功率明显下降，保留完整对话也无法消除这个差距。论文提出用持续更新的 obligations record 衡量 retained functionality 和 active requirements，为 project-level agent evaluation 提供了一个更接近真实软件维护的协议。

论文：<https://arxiv.org/abs/2612.21970>

另外两篇：<https://arxiv.org/abs/2612.18291>、<https://arxiv.org/abs/2612.21569>
