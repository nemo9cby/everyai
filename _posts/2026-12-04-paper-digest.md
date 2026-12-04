---
title: "Paper Digest: 2026-12-04"
categories: [Paper Digest]
tags: [AI, Coding Agents, Multi-Agent Systems, Software Engineering, Code Migration]
---

今天最值得看的 paper 是 **Compose: Orchestrating Coding Agents for Large-Scale Multi-Repository Code Migrations**。

它研究的任务很具体：当一次 SDK、dependency 或 architecture migration 同时影响几百个 repository，coding agent 可以分别修改代码，但谁来维持统一要求、追踪每个仓库的 validation、比较重复改动，并把 review feedback 带入下一轮？

Compose 给出的答案是一套 migration orchestration system。它让 agent 负责适应每个 codebase 的局部差异，同时把 contract、progress、validation evidence 和 review decision 保存成独立于对话的持久状态。

论文用十个开源项目的历史迁移和 Microsoft 内部 350 个 repository 的 parser SDK migration 做了验证。后一个实验中，Compose 在第一轮修改了全部 350 个仓库，其中 285 个通过 build 与 corpus regression tests；经过两轮带 review feedback 的迭代，migration 完成。

## Transform Contract 定义共同目标

Compose 首先把用户的自然语言要求整理成 structured transform contract。Contract 包含六类信息：

1. **Goal**：迁移要实现什么。
2. **Scope**：允许读写哪些 repository 和 file glob。
3. **Requirements**：新代码必须满足的约束与 invariant。
4. **Patterns**：期望出现、需要替换或禁止保留的 code pattern。
5. **Validations**：build、test 或其他检查命令。
6. **Capabilities**：本次任务允许使用的 skills、subagents 与 MCP tools。

Contract 描述 outcome 和 boundary，具体实现留给各仓库里的 coding agent。相同 API migration 在两个项目中可能需要完全不同的 abstraction、dependency update 或 compatibility handling，固定 codemod 很难覆盖这些差异。

每个 transform iteration 启动后，会冻结当时的 contract revision 和 target selection。中途修改 contract 不会重新定义已经运行的工作，新的要求进入下一轮 iteration。这保证了 captured patch、validation result 和 review decision 始终能回到明确的输入版本。

## 每个 repository 保留独立 agent context

Compose 为每个 target repository 分配一个 persistent agent session。Worker 读取共享 contract，检查本地代码，完成修改，并运行适用的 validation。写入范围互不重叠的 targets 可以并行，范围冲突时则顺序执行。

一个 repository 内部可以经历多次 editing pass。每轮结束后，Compose 保存当前 Git patch、agent 执行过的 validation command、输出和结果，再使用 deterministic rules 判断是否继续：

- required check 还没有运行；
- 现有 validation result 对应的是旧代码；
- pattern assessment 发现遗漏；
- build 或 test failure 尚未解决；
- 已触发 pass limit 或连续无进展限制。

LLM-generated finding 可以作为输入，是否继续由 deterministic rule 决定。Worker 意外停止时，任务被记录为 failed，也不会自动从头重复，因为前面的 tool action 可能已经产生副作用。其他 repository 的结果仍然保留，用户之后可以基于保存的状态重试失败 target。

这里有一个很实用的设计原则：execution status、validation status 和 approval status 分开保存。Agent 完成一轮执行，只说明它停止工作；某条 test 通过，只能证明对应 revision 通过了该检查；最终改动是否符合 migration intent，仍需要 review。

## Validation 必须绑定具体代码版本

Compose 通过 agent tool hooks 捕获 validation command 及其输出，并把结果绑定到被检查的代码。Agent 在修改前跑过一次成功 build，不能证明修改后的版本仍然能 build。每个 editing pass 后，系统会补跑缺失的 required checks，以及已经因后续 edit 失效的 checks。

Expected 和 forbidden patterns 提供额外证据。例如 contract 可以要求移除 legacy call，并检查 replacement 是否携带新的 cancellation token。Pattern match 无法证明 behavioral correctness，但可以快速发现迁移要求中的机械性遗漏。

这比依赖 agent 的自然语言总结可靠。Migration-wide view 会显示全部 selected targets，包括没有 patch、execution failed、validation failed 和 timeout 的仓库。用户不需要从数百段 agent conversation 中重新拼出当前状态。

## 把几千处改动压缩成可 review 的结构

逐仓库 review 会重复检查大量相似 diff。Compose 先根据 AST shape、具体 change content 和 pattern result，把 mechanically similar edits 合并为 edit groups；当某种语言没有 parser 时使用 text fallback。随后由 LLM 把相关 edit groups 组织成 semantic clusters。

每个 cluster 和 group 都链接到 exact diff、source context 和 individual occurrence。Reviewer 可以批准整个 group，也可以只对某个 repository 或某一处改动提出 correction。下一轮 iteration 会把相关 feedback 交给对应 worker。

在 350-repository SDK migration 中，第一轮产生 **4,036 个 edit occurrences**。Compose 将它们整理为 **11 个 edit groups**，再归入四个 semantic clusters：parameter renames、state changes、stack setup 和 token handling。

其中七个高频 groups 覆盖 4,020 个 occurrences，占 **99.6%**。剩余四个 groups 只有 16 个 occurrences，正适合单独检查。Review 的注意力因此可以集中到 rare exceptions 和 failed validations，而无需把 350 份相同 parameter rename 逐个读完。

## 实验结果

第一组实验选择十个真实开源 migration，覆盖 Java、TypeScript、Go、C++、C、C#、Rust 和 Python。任务包括 dependency replacement、data representation change、component communication、concurrency 与 error handling。Agent 只能看到 pre-migration code 和从历史 PR description 提炼的 contract，看不到原 patch 或 post-migration code。

十个任务中，六个在第一轮满足全部 core requirements。deck.gl、Kubernetes、Netty 和 Roslyn 的第一轮完成了部分要求。Reviewer 发现的问题包括 test discovery、lockfile、unsupported API reference、buffer release check，以及并发 compiler tasks 可能覆盖同一个 trace file。把这些反馈交给后续 iteration 后，四个 migration 全部完成。

十个第一轮 patch 一共包含 27,766 行增删。Compose 将它们整理为 2,826 个 edit groups 和 428 个 semantic clusters。重复程度取决于任务类型：dependency replacement 的 repetitive changes 比例最高，而 component interaction、concurrency 与 error handling 更依赖局部语义。

第二组实验是 Microsoft 的 parser SDK migration。350 个 repository 各自维护一种 language 或 source format 的 Tree-sitter adapter。Contract 要求更新 typed context construction、ownership reference、extension point 和 lifecycle-state API，同时保持 parser behavior，并禁止修改 grammar 与 corpus fixtures。

第一轮结果如下：

- 350 个 targets 全部产生 source changes；
- 285 个同时通过 build 和 corpus regression tests；
- 65 个存在 validation 问题，其中 64 个 corpus test failure，1 个 timeout；
- 整轮耗时 4 小时 45 分钟，包括 2 小时 50 分钟 migration 和 1 小时 55 分钟 automated review；
- 两轮带人工 feedback 的后续 iteration 完成全部 migration。

## 它没有消除 domain expert

Compose 仍然依赖熟悉 codebase 和 migration domain 的用户。Expert 需要补充 contract 中遗漏的 requirement，判断相似 diff 在特定 context 下是否正确，并解释 rare change 为什么必要。

这套系统的贡献，在于让 expert 的注意力落到真正需要判断的地方。它持续保存每个 target 的执行与验证状态，把重复 edit 聚合起来，并把 uncommon occurrence、failed check 和 contextual exception 暴露出来。

论文也没有证明 350 个 repository 的 first-pass changes 全部正确。第一轮只有 81% targets 通过两类 validation，后续完成依赖 SDK team 的 review feedback。Automated grouping 能减少信息整理成本，无法代替测试覆盖和 domain judgment。

## 对 coding agent 系统的启发

Compose 展示了 coding agent 扩展到 organization-level workflow 时需要的基础设施：

1. 用 contract 固定 goal、scope、invariant 和 validation。
2. 给 worker 保留 repository-local context，同时把 migration state 存到对话之外。
3. 每次 validation 都绑定 exact revision，旧结果在后续 edit 后失效。
4. 用 deterministic control 管理继续、停止、冲突与恢复。
5. 分开记录 execution、validation 和 approval。
6. 先聚合重复 edit，再让人 review exceptions。

对 multi-agent system 来说，中央 coordinator 未必需要持续替所有 worker 做复杂推理。更关键的是 durable state、scoped authorization、exact evidence linkage 和清晰的 human checkpoint。Worker 可以有随机性，migration 的控制面需要可恢复、可审计，也需要明确知道每一条“成功”究竟证明了什么。

## 今天另外两篇相关论文

**Predict the Product, Not the Observation** 提出 PreVision，让 coding agent 预测 official tests 和 rendered behavior 等 product outcome。它在 SWE-MM 上把 trial-level success 提高 10.4 个百分点，在 SWE-rebench V2 与 ScaleSWE 上提高 7.7 个百分点。

**EviPilot** 使用 persistent Python workspace 训练 VLM 获取和组合视觉证据。它先用 verified trajectories 做 SFT，再用 GRPO 和 verifiable answer reward 学习 tool-use trajectory，并把 fixed-input visual QA 中学到的 evidence-use policy 迁移到 closed-loop embodied execution。

论文：<https://arxiv.org/abs/2612.06202>

另外两篇：<https://arxiv.org/abs/2612.04946>、<https://arxiv.org/abs/2612.05163>
