---
title: "Paper Digest: 2026-12-16"
categories: [Paper Digest]
tags: [AI, Post-Training, Evaluation, Agents, Skills]
---

今天最值得看的 paper 是 **Sage Evolve: A Self-Evolving Framework Driven by Blackbox Dynamic Observation**。

它讨论的是 self-evolving post-training 最容易被忽略的一层：训练系统如何持续知道模型真正缺什么。

模型可以自动生成数据、做 SFT 或 RL、根据结果继续迭代。但如果能力诊断始终依赖一组固定且暴露的 benchmark，系统很快会学会适应评分表。分数继续上涨，新增能力、测试泄漏和 rubric gaming 却越来越难区分。

Sage Evolve 把这件事拆成两个相互配合的循环：一个负责 model optimization，另一个负责 dynamic capability observation。后者持续发现能力缺口并调整训练优先级，同时保留独立的演化机制，避免 evaluator 被训练反馈直接塑形。

## 让 evaluator 独立演化

评估组件 Sage Atlas 采用四组设计。

第一，使用 dynamic item banks。测试题会持续更新，降低固定题集饱和和被记住的风险。

第二，用 capability matrix 组织评估。系统追踪更细的能力维度，训练优先级由具体缺口决定，单一总分不再承担全部决策。

第三，评估在 black-box isolation 下运行。训练循环无法直接读取测试表面，减少数据生成器针对 rubric 优化的机会。

第四，系统保留 causal-consistency checks、fixed anchors 和 versioned archives。动态题库负责发现新问题，固定锚点负责维持跨版本可比性，版本归档则让分数变化能够回溯。

这个组合解决了动态评估中的一个关键矛盾：测试必须更新，长期测量尺度仍要保持稳定。只刷新题目会让不同轮次的分数失去共同基准；只保留固定题目又会把训练引向一个越来越熟悉的测试面。

## 诊断结果如何进入下一轮训练

Observation loop 找到能力缺口后，optimization loop 通过 experiment-tree memory、严格的数据门控和 cross-round skill distillation 把诊断转成模型更新。

Experiment tree 记录每轮实验的假设、数据、训练方式和结果。下一轮可以利用已有分支做判断，减少重复试错，也避免只记住最后一次成功配置。

Data gates 控制候选训练数据进入主流程。自生成数据如果缺少质量门槛，评估噪声会迅速被放大成训练分布。把 gate 放在迭代链路里，相当于为 evaluator 到 trainer 的反馈通道设置一个验证边界。

Cross-round skill distillation 则把多轮实验中稳定出现的有效方法沉淀下来，让优化过程本身积累程序性记忆。系统由此能够记住哪些改动解决过哪类能力缺口，以及这些结论经过了多少轮验证。

## 结果与真正值得借鉴的部分

论文在一个 35B 参数、3B active 的 MoE 模型上验证框架。Sage-Evolve-35B-A3B 在公开 benchmark 上达到 RULER 128K 97.8、MRCR v2 256K 95.8 和 IFBench 84.2，并超过多个不同代际的基线。

这些成绩说明动态诊断产生的更新可以迁移到公开测试。不过，论文更重要的贡献仍是 post-training control plane：训练、数据生成和评估需要清晰的边界，长期实验需要可回溯的状态，动态 evaluator 需要固定锚点维持测量尺度。

对持续运行 SFT/RL 的团队，可以先抽取四个工程原则：

1. **把 capability observation 做成独立服务**：训练循环消费诊断结果，但无法直接控制测试内容。
2. **动态测试与固定锚点并存**：前者发现新缺口，后者保持跨轮次可比性。
3. **保存完整 experiment lineage**：记录假设、数据版本、训练配置和评估结果，支持因果回溯。
4. **在反馈进入训练前设置 data gates**：防止 evaluator 噪声和生成数据缺陷被自举放大。

Self-evolving post-training 的难点不只在于能否自动执行下一轮训练，还在于系统能否持续提出可信的下一步。Sage Evolve 给出的答案，是把“观察能力”建设成与 optimizer 同等重要的基础设施。

## 今天另外两篇相关论文

**InnovatorVL-v2** 展示了一条完整的多模态 post-training 流程：递归数据评分、failure-guided SFT synthesis、rank-based mixture optimization，以及 Visual Evidence-Calibrated RL。它的 Outcome-Conditioned Visual Credit 会根据视觉证据重新分配 sequence-level advantage。相对 Qwen3.5-9B，科学理解平均分提高 17.70 分，并在 22 个 benchmark 中赢下 21 个。

**SkillRefiner** 用历史 agent traces 离线改进已经部署的 skills。系统先压缩长轨迹并聚类成功行为和失败模式，再把成功簇写成强化步骤，把失败簇写成经过证据核验的 guardrails。它无需为每个候选 skill 重新 rollout，在 spreadsheet、数学推理和生产 PR review 上超过人写与模型写的 skills，refinement token 消耗减少 1.4 到 42 倍。

论文：<https://arxiv.org/abs/2612.24800>

另外两篇：<https://arxiv.org/abs/2612.21257>、<https://arxiv.org/abs/2612.22969>
