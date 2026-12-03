---
title: "Paper Digest: 2026-12-03"
categories: [Paper Digest]
tags: [AI, Memory Agents, Reinforcement Learning, GRPO, Agent Harness]
---

今天最值得看的 paper 是 **MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution**。

它研究的是一个很容易被忽略的问题：agent policy 在训练中持续变化，负责组织环境、反馈和优化的 harness 却通常从第一步起就固定了。早期有效的 reward 与 credit assignment，到了训练后期可能已经对不上模型剩余的错误。

MemRSI 的做法，是让 memory policy 在 fixed harness 下训练到饱和后，读取自己的失败轨迹，诊断当前 learning bottleneck，提出一项 harness revision，再用固定预算继续训练。只有验证集确实提升，新的 policy-harness pair 才会被保留。

这篇论文最有价值的地方，是它用 controlled experiments 证明了三件事：继续沿原 harness 训练没有收益；把最终 harness 从头使用也复现不了结果；由当前 policy 针对自身失败提出的 revision，比迁移其他 policy 的方案更有效。

## Memory Bank 先解决可追踪性

MemRSI 的基础是一套 stateful multimodal Memory Environment。Memory Bank 分为三层：

1. **State** 保存当前仍然有效的知识。新观察推翻旧信息时，State 只保留最新值。
2. **History** 保存带日期的事件链，用来回答状态如何变化、先后发生了什么。
3. **Records** 保存原子化事实、指令和视觉观察，并链接到原始 session。

Memory manager 每读完一个 session，都会输出一组 `ADD`、`UPDATE`、`DELETE` 或 `NOOP` 操作。Deterministic executor 检查操作类型、目标层和 source reference，再把合法 transaction 写入持久化 memory。

这里的关键设计是 provenance。每条压缩后的 memory 都能回到原始对话或图像，每次 update 也保留旧版本和操作记录。最终回答出错时，系统可以沿着 reader 看过的 entries，追到写入这些 entries 的 operations，再追到当时的 observations。

这使 diagnosis 具备了可执行基础。系统能够区分几类完全不同的问题：模型没有写入关键事实；后续 update 覆盖了仍然有用的历史；visual record 缺少图像证据；memory 已经写入，但 retriever 没有把它交给 answer agent。

## 用 SFT 建立格式，用 SC-GRPO 学习取舍

训练分为两个阶段。SFT 先教会 manager 生成合法 transaction，包括三层结构、操作语义和 source links。随后使用 **State-Conditioned GRPO（SC-GRPO）** 优化最终回答质量。

普通的 conversation-level rollout 很难判断某一次 memory write 的贡献。不同 rollout 继承的历史状态不同，当前动作与过去错误混在一起，序列也很长。

SC-GRPO 把比较单位放到单个 session。对于同一个 session，所有候选 rollout 都从完全相同的历史 Memory Bank 出发，各自在 environment 的私有副本上执行一组 transaction。之后，frozen retriever 和 answer agent 使用候选 bank 回答分配给该 session 的问题。

候选之间唯一变化的是当前 memory decision，因此 group-relative advantage 更接近这次 write 的真实贡献。Reward 由回答质量、transaction 格式惩罚和可选的图像证据分数组成。问题本身不会展示给 memory manager，避免 manager 直接为测试答案写 memory。

这个设计很适合 stateful agent RL。只要环境允许复制状态，就可以让多个候选 action 共享同一个过去，减少 trajectory history 对 relative reward 的污染。

## Policy 和 harness 一起迭代

SC-GRPO 在初始 harness 下训练到验证性能饱和后，得到 policy `E0`。随后每轮 recursive evolution 做四步：

1. 从 rollout statistics、memory operations、source evidence 和 QA errors 生成 diagnostic report。
2. 当前 manager 根据自己的失败提出一项 harness revision。
3. 在 revised harness 下用固定 update budget 继续训练。
4. 使用固定 validation protocol 比较新旧 policy，只保留真正提升的 pair。

Harness 可以修改三类组件：

- `Hmem`：Memory Bank 的构造与 retrieval。
- `Hsig`：测量哪些 outcome，以及怎样形成 reward。
- `Hopt`：reward 如何变成 advantage，怎样正则化和更新 policy。

论文中保留下来的 revision 主要集中在 feedback 与 credit structure。第一轮把整组 transaction 共用的 session-level reward 改成 per-operation credit：逐个移除 operation，重新执行 transaction，观察答案是否变化。后续 revision 又把 credit 的测量位置放到 final bank，捕捉某次 write 对更远期回答的影响。

这里的 self-improvement 有明确边界。Policy 负责提出 hypothesis，executor 检查 revision 是否满足约束，固定训练预算限制试错成本，独立验证决定是否 promote。系统不会因为模型声称新方案更好就接受它。

## 实验结果

论文在三个主要 benchmark 上测试：

- **Mem-Gallery**：长期多模态对话记忆。
- **MemEye**：细粒度视觉证据与时间变化。
- **LoCoMo**：跨多轮 session 的长程推理。

默认 memory manager 是 Qwen3.5-9B，answer agent 固定为 Qwen3.5-9B，答案由 frozen Llama-3.3 judge 评分。论文还测试 Gemma4-4B、Qwen3.8-27B，以及不同 answer models。

MemRSI 在三个主要 benchmark 上平均得到 **77.5**，比最强 controlled baseline UniversalRAG 高 **8.6 points**，也超过由 GPT 和 Claude 同时负责 memory writing 与 answering 的 reference。

在 Mem-Gallery ablation 中：

- Free-form memory：78.2
- Structured Memory Environment：83.8
- SFT + SC-GRPO：85.6
- Recursive evolution：88.0

把 SC-GRPO 换成从头 rollout 整段 conversation 的 standard GRPO，分数只有 81.7。长 rollout 带来的噪声抵消了 policy optimization 的收益。

学习后的 Memory Bank 也更紧凑。在 14 段历史中的 12 段，它比保存全部 retrieval units 的 UniversalRAG 使用更少 tokens，中位数减少 **48.4%**，同时在所有 benchmark 上回答得更好。

## 为什么提升来自 co-evolution

最关键的实验从已经饱和的 `E0` 开始。9B manager 经过四轮被保留的 revision 后，从 **85.6** 提升到 **88.0**。

论文做了两个 control。第一个让 `E0` 在原始 harness 下继续训练相同预算，两个模型的分数都低于起点。第二个拿最终 evolved harness，从 SFT checkpoint 重新训练。这个过程不稳定，也达不到 `E4`。

原因在于每项 revision 都针对当时 policy 的具体失败。后期需要的 per-operation credit，放到一个连合法 transaction 都没有学稳的早期 policy 上，无法发挥同样作用。Harness 的价值依赖 policy 所在的 learning stage。

27B manager 的结果进一步支持这一点。把 9B policy 找到的 revision sequence 迁移过去，或者让更强的 GPT 代为提案，都能超过 `E0`，但最终仍低于 27B manager 根据自身失败提出的 revision。模型能力更强，并不自动意味着它能替另一个 policy 设计最合适的 feedback。

## Generalization

只在 Mem-Gallery 上训练的 policy，被原样用于七个 unseen settings，没有 target training，也没有在目标数据上挑 checkpoint。

它在全部设置中都超过未训练的 Memory Environment。提升最大的包括：

- MemLens：+10.4 points
- LongMemEval-v2 Enterprise：+11.3 points
- PersonaMem：+11.1 exact-match points

训练对不同尺寸 manager 都有效。4B 模型在 Mem-Gallery 和 MemEye 上均提升超过 20 points，9B 提升 4-6 points，已经有较强初始 memory 的 27B 仍提升 1-4 points。把同一份 learned bank 交给不同 answer agents 后，所有 reader 都提升 3.8-6.3 points，说明收益存在于 memory organization 本身。

## 对 agent post-training 的启发

MemRSI 可以直接抽象成一条更通用的 agent learning loop：

1. 把 action 对环境状态的修改记录成可验证 transaction。
2. 保存 outcome、state transition 与 source evidence 之间的 provenance。
3. 让同组 rollout 从相同 state 出发，隔离当前 action 的 credit。
4. 当训练饱和后，根据剩余失败修改 environment、reward 或 optimizer setup。
5. 每项 revision 都经过 bounded training 和 held-out validation，再决定是否保留。

对 coding agent 来说，早期瓶颈可能是 tool syntax 和基本 patch correctness；中期变成测试覆盖与错误定位；后期可能集中在跨服务状态、性能退化和 long-horizon recovery。始终使用同一组 reward 与 rollout protocol，很难在每个阶段都给出有效学习信号。

MemRSI 提供了一种可操作的答案：把 harness 也纳入优化对象，但保留 deterministic execution、固定预算和独立验证。Self-improvement 的核心由此落在一条能被审计的闭环上：当前 policy 解释自己的失败，提出下一项实验，训练结果决定这项解释是否成立。

## 今天另外两篇相关论文

**AscendInfraBench** 构建了 24 个 Ascend NPU 上的 LLM infrastructure tasks，覆盖 pre-training、RL training 和 serving。它同时检查 correctness 与 performance improvement，并发现 RL training 最难，因为 generation、training update、weight transfer 和下一轮 rollout 必须保持一致。

**GameSWE** 把 coding-agent patch 放进真实 game runtime 和 pinned third-party mods 中执行。最佳 agent 解出 69.0%，但大量失败尝试仍被 agent 宣布完成，说明 repository-local checks 很难覆盖 host lifecycle 与 ecosystem conventions。

论文：<https://arxiv.org/abs/2611.36706>

另外两篇：<https://arxiv.org/abs/2612.03065>、<https://arxiv.org/abs/2611.39516>
