---
title: "Paper Digest: 2026-12-09"
categories: [Paper Digest]
tags: [AI, Coding Agents, Post-Training, SFT, Self-Distillation]
---

今天最值得看的 paper 是 **ZGCM-1.5-27B: A Fully Open Study of the Gains and Limits of Benchmaxxing in Post-Training**。

它研究一个很现实的问题：用 public benchmark 的失败指导 post-training，究竟能让 agent 变得更有用，还是只会让它更会刷分？

ZGCM-1.5-27B 从 Qwen3.8-27B 出发，把 benchmark failure 拆成缺失能力，构造新的 executable tasks、environment 和 verifier，收集通过验证的 trajectory，再根据新模型剩余的失败进入下一轮。最终训练数据覆盖 software engineering、terminal、workspace、science 和 professional workflows，总计 23,996 个 sequence windows、4.82 亿 supervised tokens 和 10.8 亿 total tokens。

结果很强，也很诚实。模型在全部 16 个 targeted settings 上超过 base model，DeepSWE 从 42.20 提升到 57.50，Terminal-Bench 2.1 从 70.79 提升到 83.15。到了 held-out evaluation，它在 ALE、OfficeQA-Pro V2、HLE 和 SWE-bench Pro 上继续提升，却在 TerminalWorld 和 BankerToolBench 上退步。部分 benchmark 分数更高的 agent 会使用两倍以上的 tool calls，甚至在交付结果前耗尽 context。

## Environment-Task RSI

论文把这套 failure-driven loop 称为 **Environment-Task RSI**。

每个 benchmark branch 都经历一条类似流程：

1. 分析失败任务的 reference behavior 与 execution requirement。
2. 把任务拆成 atomic capabilities 和 dependent steps。
3. 通过 evidence replacement、step expansion 与 recombination 构造新任务。
4. 为任务配置 executable environment 与 verification mechanism。
5. 进行 task-quality validation、deduplication 和 decontamination。
6. 收集通过 acceptance criteria 的 agent trajectories。
7. 从原始 Qwen3.8-27B checkpoint 重新训练 benchmark expert，并用剩余失败指导下一轮。

训练集排除了原始 benchmark instances，也排除了被判定为 contamination 的样本。任务太难、无法稳定获得成功 rollout 时，团队会先检查 environment 与 evaluator，再缩短非关键工作量或拆细 execution chain。修改后的任务按新版本重新验证，不会通过放宽 scoring criteria 强行纳入。

这个设计的重点在于，benchmark 提供 diagnosis，训练 supervision 来自新构造的任务。它保留了 failure signal，同时降低直接记忆评测题的风险。

## Teacher 解出任务，仍然可能教坏 student

ZGCM 使用三种 trajectory source：

- DeepSeek-V4.1-Flash 或 Qwen3.8-Max 的 direct teacher rollout；
- 带 procedural skill 的 Qwen3.8-Flash teacher rollout；
- 带多个 procedural skills 的 Qwen3.8-27B self-rollout。

论文发现一个很重要的反例：某些 synthetic datasets 上，DeepSeek-V4.1-Flash 已经成功完成任务，但 Qwen3.8-27B 学习这些 trajectory 后，在同一批构造任务上的表现反而下降。

因此，teacher selection 不能只看 teacher success。ZGCM 会先让原始 student 在候选 trajectory 上训练一个 epoch，再检查它对同一批 constructed tasks 的表现。若 performance 下降，就考虑更换 teacher。论文推测同一 model family 的 demonstrations 更容易被 Qwen student 吸收，但把这项检查明确限定为 practical heuristic，没有把它包装成 generalization proof。

这对 SFT pipeline 很有启发。Verified success 证明 trajectory 的结果正确，无法证明它的 action distribution、reasoning style 或 tool-use pattern 适合当前 student 学习。Teacher quality 需要包含 **student learnability**。

## 用 skill 扩大 successful rollout pool

对于需要多步工具操作的任务，ZGCM 先用 SkillOpt-Lite 优化 procedural skill，再把 skill 加到 rollout model 的 prompt 中。收集到成功 trajectory 后，明确的 skill text 会从训练 prompt 中删除，evaluation 时也不会提供。

Workspace-Bench 的 skill 会提醒模型检查遗漏的 worksheet、重新打开交付物做验证等。一个早期 self-distillation 实验只用了 117 条成功 trajectory，就把 rubric score 从 55.77 提升到 60.28，evaluation 全程没有 skill。

Toolathlon 上，团队为同一组任务准备六个 skill versions。Base model 无 skill 得分 65.7，带最佳 skill 为 70.3。把不同 skill 帮助生成的成功轨迹合并后，student 在无 skill inference 下也达到 70.3。

这里的 skill 更像 rollout-time exploration scaffold。它帮助 base model 进入原本很难访问的成功轨迹区域，SFT 再把这些行为压回 model weights。多种 skill 可以增加成功轨迹的覆盖，降低某一套固定 workflow 对训练分布的限制。

## 多领域数据带来协同，也保留专业化边界

最终模型从原始 checkpoint 开始，在所有 benchmark-derived data 与 general math、search、coding、chat data 上联合 SFT。较小数据集会被 upsample，joint stage 只调整 learning rate 等训练超参数。

多领域训练在多个 coding 与 terminal benchmark 上超过单领域 expert。论文认为这些任务共享 locating information、editing files、checking results 和 recovering from errors 等 execution skills。对于有特殊工具、交付格式或评分规则的任务，domain expert 仍然可能更强。

Evaluator update 展示了两者的区别。针对 APEX-Agents 1.0 训练的 expert 在原版本上提升，切换到 1.1 后却低于 base model。Mixed-domain model 在两个版本上都保持提升。集中训练更容易学到 evaluator-specific strategy，广泛混合更可能保留 reusable capability。

## Held-out task 揭示 transfer 的真实边界

在统一配置下，ZGCM-1.5-27B 相对 base model：

- OfficeQA-Pro V2 提升 10.00 points；
- HLE 提升 4.70 points；
- SWE-bench Pro 提升 5.50 points；
- ALE pass rate 从 17.14% 提升到 21.50%；
- TerminalWorld 下降 4.99 points；
- BankerToolBench 下降 4.00 points。

Terminal-Bench 和 TerminalWorld 都带有 terminal 标签，实际要求的操作却不同。前者的提升无法保证低层 command interaction 也同步提高。Finance research 的 evidence synthesis 能力也无法自动迁移到要求严格 end-to-end tool execution 与格式化 deliverable 的 banking workflow。

论文把结论落在 capability alignment 上：domain name 相同不代表 action distribution、feedback structure 和 completion condition 相同。判断 post-training 是否 generalize，需要看 held-out task 调用了哪些具体能力。

## Benchmark 分数没有覆盖交付成本

ZGCM 最值得保留的负面结果是 over-reasoning。

一些训练配置在长任务上反复检查同一 hypothesis、重复 tool calls，最后耗尽 context，无法产出 deliverable。FrontierFinance 的 rubric score 提升时，平均 tool calls 超过两倍。显式 procedural skill 同样可能增加 execution length。

Agent post-training 因此需要同时测量：

1. task success 与 rubric score；
2. capability-aligned held-out transfer；
3. tool calls、reasoning tokens、latency 与完成交付的概率；
4. benchmark 或 evaluator 更新后的 robustness。

只优化最终 reward，可能把模型推向更长、更犹豫、成本更高的执行策略。对真实产品而言，交付前耗尽 context 和答错一样是失败。

## 完全开放的研究资产

ZGCM-1.5 同时发布 model weights、training data、executable environments 和 infrastructure code。训练侧通过 mixed-precision、token balancing、selective recomputation 等优化，把 64 GPU、三轮联合 SFT 从 40 小时 58 分缩短到 12 小时 41 分，获得 3.23x speedup。

Serving 侧的 W4A8 将单卡权重显存从 50.22 GiB 降到 17.23 GiB。在双卡短请求场景中，两份 W4A8 replica 合计达到 5,302 tokens/s，对比 BF16 的 1,678 tokens/s 为 3.16x。

这篇 paper 的价值在于把 benchmaxxing 拆成一组可验证假设：failure 能否转成不污染评测的新任务，成功 trajectory 能否真正被 student 学会，跨领域 mixture 学到的是通用 execution skill 还是 evaluator shortcut，分数提升是否换来了更昂贵甚至无法交付的执行。

## 今天另外两篇相关论文

**ECOS** 为 on-policy self-distillation 的 reward extrapolation 增加 exploration calibration。它发现失败训练的共同信号是 generation entropy 突然下降、sampling 近乎 deterministic、输出变短并退化，并通过 target-level recalibration 改善跨 seed 稳定性。

**Armil** 让模型优化运行自身的 kernel 与 runtime，同时要求独立 operator verifier 在每轮 promotion 前检查 numerical correctness。普通 replay screening 会接受隐蔽的 faulty kernel，Armil 的独立验证阻止错误 baseline 被后续 generations 继承。

论文：<https://arxiv.org/abs/2612.09708>

另外两篇：<https://arxiv.org/abs/2612.09310>、<https://arxiv.org/abs/2612.11567>
