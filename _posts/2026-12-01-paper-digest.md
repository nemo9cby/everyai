---
title: "Paper Digest: 2026-12-01"
categories: [Paper Digest]
tags: [AI, Coding Agents, Reinforcement Learning, SFT, Process Rewards]
---

今天最值得看的 paper 是 **Bowerbird: Evolving and Internalizing Behavioral Strategies for Long-Horizon Visual Coding**。

它研究的是 code agent 训练里一个很容易被最终分数掩盖的问题：一条成功 trajectory，内部可能仍然充满重复编辑、破坏已有功能、无效浏览，以及最后一次修改后没有验证。只按结果筛选 SFT 数据，或者把最终分数作为整条 trajectory 的 RL reward，会把这些坏动作和真正有效的动作一起强化。

Bowerbird 的思路分成三层：先给每一步建立与阶段匹配的 credit，再从轨迹差异中提炼可复用策略，最后通过 SFT 和 RL 把策略内化到模型里。

## 为什么 final outcome 不够

Visual coding 是一个很适合观察 agent 行为的场景。Agent 需要看 reference screenshot 和 assets，编写前端或 full-stack 代码，启动网站，执行功能测试，再根据视觉和功能差异反复修改。一个任务可能持续上百轮。

论文发现，成功与高效在长任务里经常脱钩。静态网页上，执行效率仍能较好地区分成功和失败轨迹；到了 full-stack 任务，这个区分能力几乎跌到随机水平。成功的 full-stack 轨迹中，有 62.8% 包含破坏已经通过检查项的编辑。

同一种操作在不同阶段也可能产生相反效果。整文件重写在初始 coding 阶段经常有用，到了 verification 阶段则更容易引入 regression。论文报告，verification 阶段的 whole-file rewrite 有 31.6% 会破坏已经通过的检查。

模型往往具备有效策略的执行能力，只是很少主动采用。例如，把所有图片资产整理成带标签的 contact sheet 再开始编码，或者在最后一次编辑后重新检查渲染结果，都是有效行为；base model 自发使用这些策略的比例很低。明确提示后，策略使用率会显著上升。

这说明训练需要回答两个问题：某一步有没有推进任务，以及某种策略应该在什么时候被调用。

## Stage-aware step rewards

Bowerbird 将 trajectory 划分为 perception、coding 和 verification 三个阶段，并使用不同证据估计 action contribution：

- perception 阶段关注新动作带来的 information value。
- coding 阶段关注实现进度，以及代码是否接近可运行状态。
- verification 阶段直接比较 functional 和 visual checks 的变化，奖励新通过的检查，惩罚 regression。
- 所有阶段都扣除 interaction turn 和 token cost。

这种 reward 设计可以区分表面上都成功的两条轨迹。它还会把后续进展归因给早期准备动作，让资产检查、环境探测和必要的验证获得 credit，同时压低反复试错和无效重写的价值。

## 从轨迹差异中进化 playbook

有了 step-level feedback，Bowerbird 让 teacher 比较起始状态相近、累计 reward 不同的 trajectory segments，并将差异提炼成带触发条件的行为规则。

Playbook 从空集合开始迭代。每轮只修改少量规则，再让 agent 在完整 validation tasks 上运行。新规则只有在任务质量和执行成本组成的整体 utility 上带来提升，才会被保留。这样得到的 playbook 经过了端到端验证，减少了局部合理、全局无效的经验进入训练数据。

这个过程把 rollout 变成了策略发现器。高分片段提供有效行为，低分片段暴露触发时机和失败模式，validation 则负责筛掉只在个别轨迹中成立的规则。

## 用 SFT + RL 内化策略

Playbook 如果永远放在 prompt 里，会增加 context 成本，也容易让固定规则压制模型对当前状态的判断。Bowerbird 将它作为训练阶段的 privileged information。

在 SFT 阶段，playbook 指导 agent 重新生成 trajectories。系统在原始与 guided trajectories 中选择累计 step reward 更高的示范，让模型看到有效策略怎样在真实工具链中执行。

进入 RL 后，playbook 被移除。模型只能根据任务状态自行判断何时调用已经学过的策略，并通过 dense step rewards 学习正确的触发时机和停止条件。默认 inference 同样不提供 playbook。

一个有意思的结果是，把 playbook 重新加回 inference，整体分数反而从 78.2 降到 77.4。固定规则对 static tasks 略有帮助，却拉低 interactive 和 full-stack tasks。SFT 负责让模型学会策略，RL 负责让模型学会何时使用它们。

## 结果

Bowerbird 在 visual coding benchmark 上达到 **78.2** 的 overall score，比 outcome-based training 高 **12.4 分**，相对提升 **18.8%**。

它同时改善执行效率：

- generated tokens 从 119.4K 降到 81.4K，减少 **31.8%**。
- interaction turns 从 107.6 降到 72.9，减少 **32.2%**。
- static、interactive 和 full-stack 三类任务分别达到 81.6、85.0 和 68.0。

随着训练 trajectories 从 1K 增加到约 7.3K，overall score 从 68.8 持续增长到 78.2，说明这套方法能够利用更多 rollout 数据，而收益并未只来自少量人工规则。

## 对 code-agent post-training 的启发

Bowerbird 给出了一条相当具体的数据与训练闭环：

1. 保存每次工具调用前后的 workspace state 和 evaluator signals。
2. 按任务阶段计算 step reward，显式记录新增通过项、regression、turn 和 token cost。
3. 在相似状态之间比较高低 reward 轨迹，提取带触发条件的策略规则。
4. 用完整任务验证规则，只保留能提升整体 utility 的 revision。
5. 将规则作为 privileged context 生成更好的 SFT demonstrations。
6. 在 RL 阶段撤掉规则，用 dense rewards 训练自主调用和停止。

对于分布式 post-training，真正困难的工程部分会落在 evaluator throughput。长任务需要持续保存 workspace snapshots、运行 visual checks 和 functional tests、计算 regression，并把 reward 对齐到异步 tool trajectories。如何让这套 evaluation pipeline 跟上 rollout workers，很可能决定方法能否扩展。

## 今天另外两篇相关论文

**Sampler Replay** 关注 RLVR 的 train-inference mismatch。它把 rollout sampler 的 hidden states、logits 和 routing decisions 重放到 trainer forward pass 中，以近似 sampler 的真实 gradient。这个方法直接面向 quantized rollout workers、KV cache 量化、参数 staleness 和不同 routing path，非常适合异构 RL 系统。

**SWE-GPU-Bench** 收集了 30 个 GPU repositories 中的 417 个真实任务，覆盖 CUDA kernel、C++ host code、Python bindings、build files 和 tests。超过一半任务横跨两种以上语言，最强 agent configuration 的 resolve rate 约为 58%，说明生产级 GPU engineering 仍有很大空间。

论文：<https://arxiv.org/abs/2611.37943>

另外两篇：<https://arxiv.org/abs/2611.41862>、<https://arxiv.org/abs/2611.41278>
