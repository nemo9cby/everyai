---
title: "Paper Digest: 2026-12-02"
categories: [Paper Digest]
tags: [AI, Coding Agents, Agent Harness, Context Management, Evaluation]
---

今天最值得看的 paper 是 **Freehand: The Bitter Lesson Comes to Agent Harnesses**。

它提出了一个很尖锐的问题：当模型已经足够强，agent harness 里那些精心设计的 workflow、专用工具、固定 timeout 和自动 compaction，是否仍然有帮助？

Freehand 给出的答案很激进。整个 model-facing interface 只有三个核心组件：一个 shell、一份模型可以直接编辑的 memory，以及一个汇报资源消耗的 meter。模型自己决定任务怎么拆、工具怎么造、命令等多久、哪些历史该删。

实验覆盖 5 类任务、3 个 frontier model families、11 个 model-benchmark settings。Freehand 在 11 个设置中都超过各模型的 first-party harness，平均高 **5.1 分**，每任务成本低 **49%**。同机、同 API 的 controlled rerun 里，其他 harness 的运行时间长 **17%-62%**。

## Agent harness 预先决定了什么

论文把每一轮 agent loop 里的决策归纳成三类：

1. **Strategy**：下一步做什么，任务按什么流程推进。
2. **Execution**：怎样操作环境，用什么抽象，命令应该等待多久。
3. **Memory**：哪些证据应该进入下一轮 context，什么时候压缩历史。

主流 harness 会提前回答其中很多问题。长 system prompt 规定工作方式，工具 schema 限定动作词汇，固定 timeout 决定一次命令最多跑多久，context 到阈值后自动 compaction。论文统计的 frontier agent stacks 往往暴露 16-23 个 built-in tools，静态 prefix 约 5.2K-15.1K tokens。

这些机制可以阻止常见错误，也会阻止模型根据当前任务做出更合适的选择。一个固定 30 秒 timeout 对短命令很安全，遇到需要数分钟的编译或实验时，agent 只能反复 polling。一个完整的工具箱容易上手，也可能让模型用多轮碎片化 tool calls 完成一段 shell script 就能做完的事。

## Freehand 的三个组件

Freehand 保留 permissions、sandbox 和 total budget 这些 host boundary。模型面对的 runtime 很小。

### 1. Self-timed shell

Harness 只提供一个 `bash(command, timeout_s?)` primitive。模型可以调用系统工具、安装已有库、编写一次性脚本，并为每条命令选择 timeout。

关键点在于 abstraction granularity 由模型决定。需要批量处理文件时，模型可以现场写脚本；需要等待长实验时，它可以一次等待完成；需要 GUI 或图像能力时，也可以组合环境中的工具完成任务。

### 2. Editable memory

Conversation history 以 provider-native message format 存在 `transcript.json`。模型可以检查、删减、重写或重组历史，把完成的 subtask 压成短摘要，把关键结果保存到文件。

Memory management 因此成为普通 agent action。短任务可以完全不管理，长任务则能在自然的 subtask boundary 主动清理 context。论文发现，在平均约 14 turns 的 AutomationBench 上，99.8% 的任务没有发生 context edit；在多小时的 Terminal-Bench Science 上，自主管理将 cumulative input 从 24.54M tokens 降到 8.92M。

### 3. Meter

每轮结束后，harness 只报告 turn index、active context size、累计 tokens、cost 和 elapsed time。Meter 提供状态，不规定对应动作。

这让模型能够判断继续搜索是否值得、何时该停止、context 是否已经过大。资源约束依然存在，只是模型获得了在约束内调度自己的信息。

## 实验结果

论文使用 GPT-6-astra、Claude Opus 5.5 和 Gemini 4 Carbon，覆盖：

- Terminal-Bench 4：systems 与 security tasks。
- Terminal-Bench Science：scientific computing。
- Agents' Last Exam：research 与 engineering。
- OSWorld 2.1：Ubuntu GUI tasks。
- AutomationBench：enterprise workflows。

在 GPT-6-astra 和 Claude Opus 5.5 的 10 个设置上，Freehand 平均得分 **63.2%**，first-party harness 为 **58.4%**，Pi 为 59.3%，DeepSeek Harness 为 57.4%，OpenCode 为 56.8%。

Freehand 的平均成本是每任务 **$3.23**。First-party harness、Pi、DeepSeek Harness 和 OpenCode 分别是 $6.70、$4.49、$12.76 和 $5.16。相对 first-party harness，Freehand 平均提升 5.1 points，成本从 $7.34 降到 $3.73。

在 OSWorld 2.1 上，只有 shell primitive 的 Freehand 仍然超过配有 GUI tools 的 agent stacks。Astra 达到 76.2%，Opus 达到 80.1%，成本约为对应 first-party harness 的四分之一，时间约为一半。

## Ablation 说明收益来自哪里

把 Freehand 的自主管理 memory 换成 90% threshold auto-compaction，ALE 和 Terminal-Bench 4 的 accuracy 基本不变，成本分别增加 19% 和 7%。这说明 memory self-management 的主要收益集中在长任务的 token efficiency。

把 Codex prompt 和 specialized tools 放回 Freehand loop，影响更明显：

- ALE accuracy 从 67.5% 降到 63.7%，成本增加 68%。
- Terminal-Bench 4 accuracy 从 57.1% 降到 54.6%，成本增加 53%。

另一个对照是 mini-swe-agent。它同样只暴露 bash，但规定六步 SWE checklist 和 30 秒固定 timeout。它在 Terminal-Bench 4 上比 Freehand 低 3.5 points，成本高 35%。因此，工具数量少只是表面特征，workflow 和 execution control 的归属更关键。

## 强模型和弱模型的分界线

这篇论文最值得注意的结果，是相同设计随模型能力出现方向相反的效果。

在 Terminal-Bench 4 上，lower-tier models 使用 first-party harness 时领先 Freehand：GPT-6 Sol 领先 5.7 points，Claude Sonnet 5.5 领先 6.7 points，DeepSeek V4.1 Flash 领先 5.1 points。

到了 frontier models，Freehand 分别领先 GPT-6-astra、Claude Opus 5.5 和 Gemini 4 Carbon 的 first-party harness 2.5、7.0 和 7.6 points。

Harness complexity 因此应该跟随 model capability 调整。弱模型需要更多流程约束和动作抽象；强模型更可能从 task evidence 中生成合适的流程、脚本和 memory policy。固定一套 runtime philosophy 覆盖所有模型，会在某一端付出代价。

## 对 agent 系统的启发

Freehand 给 agent framework 设计提供了几个可直接验证的假设：

1. 把 harness complexity 当成 model-dependent hyperparameter，逐步移除 workflow rules、wrapped tools 和 runtime reminders。
2. 给模型通用 primitive 和资源 telemetry，让它能实际控制 timeout、context 和 abstraction level。
3. 安全边界继续由 host 强制执行，包括 permissions、sandbox、network policy 和 total budget。
4. 单独测量 prompt、tool schema、tool-call fragmentation、compaction 和 polling 带来的 token 与 latency 成本。
5. 在 post-training 中加入 context curation、task-specific tool building 和 cost-aware stopping，使 runtime agency 成为可训练能力。

这篇 paper 的价值并不只是一套更小的 harness。它给出了一个可证伪的判断标准：外部 preset 避免的错误，是否仍然多于它阻止的 task-specific adjustment。模型能力、任务长度和环境风险都会改变答案。

## 今天另外两篇相关论文

**EnvOpt** 研究 agent post-training 的 executable environment flywheel。它用 behavioral map、targeted environment construction 和 accumulated feedback，把模型失败、训练目标、环境实现与学习结果连接起来，适合用来设计可追踪的 synthetic-data curriculum。

**LegoReview** 从 556K merged pull requests 中构建 168K review tasks 和 60K verified trajectories。PR discussions 和后续 code revisions 提供隐式 verifier。使用全部轨迹训练后，review F1 达到 56.1；将 review data 与 coding data 联合训练，还把 SWE-bench Pro V2 Hard 从 62.8 提升到 70.6。

论文：<https://arxiv.org/abs/2612.02442>

另外两篇：<https://arxiv.org/abs/2611.41901>、<https://arxiv.org/abs/2612.00862>
