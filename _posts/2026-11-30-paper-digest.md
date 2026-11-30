---
title: "Paper Digest: 2026-11-30"
categories: [Paper Digest]
tags: [AI, Reinforcement Learning, Agents, Post-Training, Distributed Systems]
---

今天最值得看的 paper 是 **Maco-RL: Scaling Agent Capabilities with Mixed-Task Reinforcement Learning**。

它研究一个很现实的问题：如果希望同一个 agent policy 同时掌握多个任务域，并且持续加入新任务，RL 训练该怎样组织？单独训练 specialist 再做 distillation 会增加训练阶段和维护成本。把所有任务直接混在一起，又容易遇到 rollout 数量失衡、trajectory 过期、gradient contribution 偏斜，以及算力持续消耗在已经学会的样本上。

Maco-RL 把这些问题归结为两个控制面：跨 domain 的 rollout 调度，以及 domain 内不同 mastery 样本的算力分配。

## Quota-based scheduler：控制异步 rollout 的任务配比

多任务 RL 通常依赖异步 rollout workers。不同 domain 的 episode 长度、环境速度和成功率各不相同。如果 worker 自由地产生数据，吞吐更快的 domain 会占据更多 batch，较慢 domain 的训练信号会被稀释。trajectory 的新旧程度也会分化，进一步增加 off-policy effects。

Maco-RL 为每个 domain 设置 quota。scheduler 按 quota 组织异步 rollout，使进入 policy update 的各域数据保持相对稳定的贡献。这个机制同时处理两个问题：

- 避免高吞吐 domain 主导更新。
- 限制不同 domain 之间 trajectory staleness 的差异。

它很像分布式系统里的 admission control。目标并非让每个 worker 永远满载，而是让最终进入训练的数据分布可控。对于 heterogeneous environments，这个区分尤其重要，因为最慢的环境、最长的 trajectory 和最贵的 reward computation 往往集中在少数任务域。

## Tri-Buffer Sampling：把算力投向能力边界

同一个 domain 内，样本也处于不同 mastery 状态。有些已经稳定解决，有些位于当前能力边界，还有一些暂时过难。均匀采样会反复训练已掌握样本，也可能把大量 rollout 浪费在几乎没有有效 reward 的困难样本上。

Tri-Buffer Sampling 按 mastery 划分样本，并在三个 buffer 之间分配计算预算。它希望同时做到：

- 保留已经获得的能力，降低遗忘。
- 持续训练有学习信号的 frontier samples。
- 给困难样本保留探索机会，避免能力边界停滞。

quota scheduler 决定 domain 之间的数据结构，TBS 决定 domain 内部的 rollout 价值密度。两者分别作用在不同层级，因此可以组合。

## 实验结果

在五个 benchmark 上，Maco-RL 将 Qwen3.5-27B 的综合分数从 **43.6 提升到 54.2**。继续加入新的任务域后，分数达到 **60.1**，同时保持已有能力，达到 Qwen3.8-27B 所代表的 frontier。

同一套方法继续用于更强的 Qwen3.8-27B，又把 frontier 推高 **5.7 分**。论文还报告，Maco-RL 相比 single-task RL 使用更少的 policy-update compute，却取得更好的综合效果。

这些结果支持一个重要判断：多任务 RL 的瓶颈并不只在 loss 或 advantage estimator。哪些 domain 何时 rollout、哪些样本值得继续花计算、旧 trajectory 允许保留多久，这些 orchestration 决策会直接改变训练稳定性和最终能力。

## 对分布式 post-training 的启发

Maco-RL 提供了一套可以落到系统实现的分层设计：

1. 用 domain quota 定义目标训练混合比例。
2. 让异步 workers 继续追求吞吐，但由 scheduler 控制数据进入 update 的节奏。
3. 跟踪样本 mastery，把 rollout budget 优先给 frontier。
4. 每次扩展新 domain 后同时评估新增能力和旧能力 retention。
5. 把 trajectory age、worker throughput 和 gradient contribution 放在同一个监控面板里。

对于异构集群，下一步值得追问的是 quota 如何随 worker 性能动态调整。固定配比保证训练分布，动态配额则可能提高整体利用率。两者之间的约束关系，很可能决定 Maco-RL 在更大规模系统上的表现。

## 今天另外两篇相关论文

**PocketRL** 将 RLVR 的内存门槛压到一张 RTX 5090。它用 activation-fitted QR basis 压缩每层 gradient 和 optimizer state，并额外保存半字节的 rounding error，避免 16-bit weight 丢失微小更新。7B 训练内存减少 84%，一次竞争力训练不到 8 小时，成本为 4.71 美元；27B 模型可以在四张 5090 上训练。

**Agent Learning from Single-Feedback Deployment Experience** 研究 deployed agent 每个真实任务只能得到一次用户反馈的情况。Self-Rewarded Exploration 从隔离的 task snapshot 扩展额外 trajectories，再用真实反馈作为 self-reward 的锚点。它试图把稀缺的人类评价转化为更充分的 exploration，同时控制 reward error。

论文：<https://arxiv.org/abs/2611.34703>

另外两篇：<https://arxiv.org/abs/2611.37942>、<https://arxiv.org/abs/2611.35765>
