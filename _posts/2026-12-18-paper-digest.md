---
title: "Paper Digest: 2026-12-18"
categories: [Paper Digest]
tags: [AI, Code Agents, RLVR, Reward Models, Software Engineering]
---

今天最值得看的 paper 是 **Generative Verification of Evolving Code States for Early Feedback and RL Rewards**。

代码 agent 的 RL 有一个经常被低估的缺口：最终测试结果很清楚，但 agent 真正需要反馈的时刻通常更早。它可能刚写完一半函数，可能完成了一轮跨文件修改，也可能手里有几十个候选程序需要排序。此时的 code state 往往没有稳定入口，完整测试又太慢，短测试还会让正确和错误候选同时通过。

论文提出的 CodeVerifier，把这个缺口做成了一个 2B、4B、9B 的 generative verifier。它读取任务描述和当前代码状态，直接输出三类信息：一段判断理由、值得修复的代码行区间，以及 AC、WA、TLE、CE 或 PASS、FAIL 这样的 verdict。

## 最终结果只能告诉你“错了”

RLVR 依赖可验证奖励。对代码而言，最自然的 verifier 是编译器和测试套件。但执行反馈有三种明显限制。

第一，短测试覆盖不足。在 LiveCodeBench 中，很多错误程序可以通过前几个测试，与正确程序拿到相同奖励。继续增加测试可以拆开这些 tie，却会把候选池的 latency tail 一起拉长。

第二，中间状态不一定能运行。多轮编辑中的代码可能缺入口、缺依赖，repository patch 还可能卡在环境安装和完整构建之前。Agent 正是在这些状态上决定下一步，却得不到可用的 reward。

第三，单个 scalar reward 信息太少。它能说这个 patch 大概会失败，却无法指出下一次 edit 应该看哪里。

CodeVerifier 用统一接口处理四种输入：完整程序、当前编辑状态、trajectory prefix，以及带 repository view 的 patch。这样同一个 verifier 既能做候选排序，也能在 agent trajectory 中提供早期反馈，还能作为 RL reward 使用。

## 成功修复本身就是 localization label

这篇论文最值得借鉴的想法，是把开发轨迹里的后续修复当作监督信号。

执行结果提供 verdict：当前状态最终成功还是失败。一个失败状态后来被成功修复时，diff 还提供了 repair region：哪些代码行必须发生变化，才能让任务通过。它未必是唯一正确修法，却比 teacher 随口猜出的错误位置更接近真实证据。

训练分成两步。

Stage I 叫 evidence projection。397B teacher 先生成 rationale、regions 和 verdict，系统再用真实执行结果纠正 verdict，把 teacher 的 region 坐标投影到后续成功修复覆盖的区间。直接对 teacher response 做 SFT 时，9B 模型的 region IoU 只有 0.284，甚至低于未训练 base 的 0.304；加入 evidence projection 后升到 0.387。

Stage II 叫 Region-aware Verifier Policy Gradient。它把 verdict reward 和每个 region 的 localization reward 分别路由到对应输出字段的 token。数据中有 18.15% 的样本出现两个信号方向相反：verdict 对了但定位错了，或者定位接近但 verdict 错了。若把它们压成一个 sequence-level scalar advantage，正负信号会互相抵消。Field-wise routing 保留了两项学习信号，也让模型知道究竟哪个字段需要更新。

## 9B verifier 为什么能超过 397B teacher

CodeVerifier-9B 在 1,435 个 held-out code states 上达到 84.87% balanced accuracy，比 AceCodeRM-7B 和 CodeScaler-8B 高 12.41、12.84 个百分点。它的 binary accuracy 是 87.67%，也超过 397B teacher 的 85.37%。

这个结果说明规模并非 verifier 的唯一瓶颈。Teacher 擅长生成像样的解释，却没有直接看到执行 outcome 和真实 repair evidence。小模型经过 grounded supervision 后，可以在窄而明确的判断任务上超过大 teacher。

成本结果同样关键。对于已经通过前八个测试的 LiveCodeBench 错误程序，一次 9B judgment 能找出其中 81.25%，相当于再均匀抽取八个测试。对 TACO 最难、已经通过至少 99% 测试的错误候选，即便假设 64 路理想并行，达到相同 recall 的执行仍然慢 6.5 倍。

把它放回 RLVR loop 后，CodeVerifier reward 在六组 paired seeds 中全部优于五测试执行 reward 和普通 9B model reward，覆盖 OpenR1、LiveCodeBench v6 与 SWE-bench Verified。它提供的价值不止是预测最终 pass/fail，还包括对中间 edit 的区分能力。

## 对 code-agent post-training 的启发

CodeVerifier 给出了一条很实用的数据飞轮：

1. 保存 agent 的中间 code states 与最终执行结果。
2. 将失败状态和后续成功 patch 对齐，得到 repair-grounded localization。
3. 用大模型生成可读 rationale，再用真实证据校正 verdict 与 regions。
4. 分字段训练 structured verifier，避免多个 reward 信号相互抵消。
5. 将同一个 verifier 用于 best-of-N 排序、下一步 edit 指引和 trajectory-level RL。

现有 code-agent run 已经在产生这些数据。昂贵部分通常是完整测试、环境启动和多轮 rollout。若把成功修复留下的结构化证据重新用于训练，小 verifier 可以把一次执行的价值传播到更多不可执行的中间状态。

## 今天另外两篇相关论文

**Self-Induced Livelock in LLM Agent Harnesses** 发现一种纯 harness failure：context compaction 丢掉文件 A，agent 重读 A 后又触发 compaction 丢掉文件 B，于是即使每一步动作都正确，系统仍会无限循环。作者在六个公开 harness 中复现问题，并用“工具调用是否产生新信息”作为 guard，在 48 个 held-out loop 中全部及时停止，同时让 48 个正常 run 全部完成。

**REINFORCE-K: Stable Asynchronous RL with KL-Regularized Importance Sampling** 研究异步 RL 中 rollout engine 与 learner 的概率偏差。它保留 unclipped importance sampling，再用 forward KL 约束 learner 接近 rollout 时记录的分布，同时处理 weight lag 和 kernel mismatch。在真实软件环境的长程 tool-calling agent 上，它让 35B MoE 获得最佳 held-out 结果，也让一个原本会在 masking 下崩溃的 9B dense model 稳定训练。

论文：<https://arxiv.org/abs/2612.29253>

另外两篇：<https://arxiv.org/abs/2612.29384>、<https://arxiv.org/abs/2612.27713>
