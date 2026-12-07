---
title: "Paper Digest: 2026-12-07"
categories: [Paper Digest]
tags: [AI, Coding Agents, Post-Training, Software Engineering, SFT]
---

今天最值得看的 paper 是 **ProgramGen: Scalable Environment Construction for Long-Horizon Coding Agents**。

它处理的是 coding-agent post-training 里最难规模化的一环：怎样把真实 repository 变成目标清晰、workspace 可运行、结果可验证的长程训练环境。

ProgramGen 从 18.6 万个 GitHub repository candidates 出发，构造了两类 reconstruction tasks，最终发布 6,122 个 environments 和 2,585 条 teacher trajectories。用这些轨迹对 Qwen3.8-27B 做 SFT 后，模型在 NL2Repo 上从 39.3% 提升到 46.6%，在 ProgramBench 上从 48.0% 提升到 61.0%。训练数据只包含 from-scratch reconstruction，提升仍然迁移到了 DeepSWE、Terminal-Bench 2.1 和 SWE-bench Pro V2 Hard。

## 两种长程 coding task

**Forward mode** 让 agent 根据 specification 重建一个 repository。原 repository 的 tests 被隐藏，作为 verifier。Agent 可以看到 specification、project skeleton 和 dependencies，但看不到原始 source code 与 tests。

Pipeline 会从 tests 调用的 interface 反推出 specification，并用 rule-based check 确认所有被测试的 function 与 class 都已写进任务描述。这样，agent 不需要猜测隐含 API，同时 verifier 仍然保持隐藏。

**Reverse mode** 更像 black-box reimplementation。Agent 获得 usage documentation，以及一个运行在独立 container 中的 reference program。它可以提交任意 input，观察 output 和 exit code，却不能读取 reference source。ProgramGen 生成 behavioral tests，并要求每条 test 在 reference 上重复运行稳定，同时能拒绝八种固定 dummy programs。

两类任务训练不同的能力。Forward mode 强调从 specification 设计 interface 与 architecture，reverse mode 强调通过主动 probing 推断隐藏行为。论文的 1,000-trajectory 对照中，forward data 在 NL2Repo 上更强，reverse data 在 ProgramBench 上更强；各取 500 条的 mixture 在 NL2Repo 上达到 47.9%，超过任一单一模式。

## 把昂贵的模型调用留给语义判断

ProgramGen 的 pipeline 分为 build、task generation 和 validation 三个阶段。它的关键设计是让 LLM 与 deterministic program 各做擅长的部分。

模型负责：

- 根据 repository tests 写 specification；
- 根据 reference behavior 生成 tests；
- 读取 validation feedback，修复失败的 setup 或 artifact。

普通程序负责：

- 安装 dependencies；
- 提取 tests 使用的 interface；
- 隔离 reference implementation；
- 运行 acceptance checks；
- 检查 reference、dummy submission 与重复执行结果。

Repository 在进入 synthesis 之前必须先成功 build。某个 specification 或 test 没有通过 validation 时，pipeline 只重新生成失败部分，已经验证过的 artifact 会被保留。这个 incremental repair 机制减少了 token 消耗，也让 pipeline 可以从未完成阶段恢复。

生产运行中，forward mode 处理了 98,000 个 candidates，只有 8.4% 能 build，其中 72% 最终被接受。Reverse mode 处理了 88,000 个 candidates，33% 能 build，buildable candidates 中 28% 被接受。大量 repository 在模型开始生成训练任务之前已经被低成本过滤。

## Verifier 也需要被验证

代码能执行，不代表它能区分正确与错误实现。ProgramGen 对 verifier 设置了多层质量门槛：

1. Reference implementation 必须获得足够高的分数。
2. Empty implementation 或固定 dummy programs 必须失败。
3. Reverse-mode tests 必须在重复 reference runs 中保持稳定。
4. Reference program 与 hidden source 必须和 agent workspace 隔离。
5. Teacher trajectory 必须包含完整记录与最终 submission，随后还要审计是否尝试恢复隐藏实现。

论文进一步用 mutation testing 检查 verifier strength。对实际执行到的 mutant，forward verifier 检出 75.9%，reverse verifier 检出 77.1%，与 SWE-bench Verified tests 对相关代码 mutant 的检出水平接近。

这个环节很重要。Agent training pipeline 很容易把“有 tests”当作“reward 可信”。ProgramGen 把 verifier 当成需要独立验收的产物：它既要接受 reference，也要拒绝明确错误的实现，还要满足稳定性和隔离要求。

## 2,585 条轨迹带来的迁移

ProgramGen 发布的环境中，2,142 个来自 forward mode，3,980 个来自 reverse mode。Forward tasks 的 source code 中位数约 1.6K 行，hidden verifier 中位数包含 48 个 tests；reverse tasks 覆盖更大的 compiled-language programs，source 中位数约 6.7K 行，verifier 中位数包含 291 个 behavioral tests。

Teacher trajectories 很长。Forward mode 的中位数约 177K tokens，reverse mode 约 260K tokens。Reverse agent 在早期大量查询 reference，随后逐步进入 implementation 与对照验证，体现了 black-box reconstruction 所需的探索过程。

Qwen3.8-27B 在 2,585 条轨迹上 SFT 后得到 ProgramGen-27B，结果包括：

- NL2Repo：39.3% → 46.6%
- ProgramBench：48.0% → 61.0%
- DeepSWE：41.6% → 60.2%
- Terminal-Bench 2.1：60.7% → 70.8%
- SWE-bench Pro V2 Hard：76.5% → 84.3%

DeepSWE 与 Terminal-Bench 的提升说明 reconstruction data 不只教会模型复制完整项目。长程轨迹中的 architecture selection、dependency handling、iterative debugging、test interpretation 和跨文件协调，也能迁移到已有 repository 中的工程任务。

## 对 code-agent post-training 的启发

ProgramGen 给出了一套很实用的 environment factory：

1. 从真实 repository 获取复杂度、dependency 和可执行反馈。
2. 在生成任务前先验证 buildability，尽早淘汰无效 candidates。
3. 同时构造 specification-driven 与 behavior-driven tasks，覆盖不同 evidence regime。
4. 让模型承担语义生成，让 deterministic code 承担 interface extraction、isolation 与 acceptance。
5. 把 verifier 当作独立产物验证，测试它能否拒绝错误实现。
6. 只修复失败 artifact，保留已经通过检查的中间结果。

这里最值得关注的数字是 2,585。对于一个 27B coding model，这个 trajectory count 并不大，但每条轨迹对应真实 repository、长上下文、可执行 workspace 和经过筛选的 verifier。它再次说明 code-agent SFT 的关键变量包括 task horizon、environment integrity 和 feedback quality。

## 今天另外两篇相关论文

**MiniMax Sparse Attention 2** 从 GPU arithmetic intensity、softmax throughput、KV movement 和 context-parallel communication 出发重构 sparse attention。在 MiniMax-M4 中，它把每 token、每 layer 的 KV cache 降低四倍，并报告相对上一代 MSA 的 4.48x FP8 prefill 与 8.00x decoding sparse-attention throughput。

**Asynchronous Agentic Poisoning** 展示了一种针对 memory-evolving agents 的 delayed backdoor。恶意模型把 hidden marker 写入正常输出，memory consolidation 保存 marker，未来 retrieval 再把它作为 trigger 带回 context。实验中 harmful rate 在 memory evolution 后从低于 5% 上升到约 90%，说明 persistent memory 需要 lifecycle-level safety evaluation。

论文：<https://arxiv.org/abs/2612.03336>

另外两篇：<https://arxiv.org/abs/2612.07395>、<https://arxiv.org/abs/2612.06851>
