---
title: "Paper Digest: 2026-12-17"
categories: [Paper Digest]
tags: [AI, Code Agents, Agent Harness, Recursive Self-Improvement, Software Engineering]
---

今天最值得看的 paper 是 **BOXBOX: Recursive Harness Self-Improvement for Long-Running Performance Optimization**。

它研究一个很像真实工程现场的问题：coding agent 连续工作四小时后，眼前的困难往往已经超出初始 harness 的预设。Prompt 可能不再适合当前阶段，工具缺少关键 observability，context 压缩策略开始丢信息，shell 恢复逻辑也可能在长任务里暴露故障。离线优化出来的通用 harness 很难提前覆盖这些 task-specific bottleneck。

BOXBOX 允许 agent 在任务进行中主动喊一次“进站”。它暂停当前执行，回看已经积累的 trajectory，修改自己的完整 executable harness，然后带着原来的 terminal、workspace 和任务上下文继续工作。

## Agent 自己决定什么时候进站

BOXBOX 的名字来自 F1 车队的无线电指令“box, box”。Agent 的工具列表里多了一个 `boxbox()`。当它判断当前障碍值得花预算修改 harness 时，可以主动调用这个工具。

进入 review session 后，agent 会检查当前轨迹，设计对照实验，并决定修改哪些组件。可编辑范围覆盖 prompt rules、skills、tool functionality、execution logic 和 state management。修改完成后，新 harness 会继续负责后续任务执行，也会参与下一次 self-review，于是形成递归改进。

这项选择权很重要。固定每 30 分钟触发一次 review 会打断正在进行的 profiling、实现和验证，还会在没有修改必要时消耗模型调用。论文的 ablation 中，scheduled review 的 Speedup@4h 为 1.508x，低于 agent-controlled 的 1.702x，平均成本也更高。

Agent 在实际运行中调用 review 的中位数是五次，92% 的 run 集中在三到六次。Review 只占总时间的中位数 2.1%，但占模型成本的 13.8%。这意味着系统把大部分 wall-clock budget 留给任务本身，同时允许 agent 在判断回报足够高时购买一次能力升级。

## 可修改 harness 外面还有一层 kernel

让 agent 修改正在执行的代码会带来直接风险。一次错误更新可能让 runtime 无法启动，也可能破坏 terminal state，导致四小时积累的工作一起丢失。

BOXBOX 把 harness 和 kernel 分开。Harness 是 agent 可以编辑的实现，kernel 负责暂停、验证、激活、回滚和上下文迁移。调用 `boxbox()` 后，kernel 保存 accumulated trajectory、terminal session 和 workspace state，再启动 review。新 commit 通过 validation 才会被加载；验证或激活失败时，系统继续使用原来的 runtime。激活成功后，kernel 把旧上下文交给新 runtime，并重新连接已有 terminal。

这条边界让 full-harness editing 变得可操作。Agent 可以修改工具、控制流和状态管理，同时无法接管决定更新是否生效的机制。论文也明确指出 self-modifying agent 会引入安全回归、削弱 safeguard 和扩大能力边界的风险，实验因此运行在隔离环境中，并使用 kernel-managed validation、rollback 和 shadow evaluation。

## PerfRace 用真实软件测试长程优化

论文同时提出 PerfRace。它从真实 GitHub 项目构造 100 个 open-ended performance optimization tasks，覆盖 developer tools、data systems、scientific computing 等 workload。任务没有已知 target patch，agent 需要从 end-to-end workload 出发，自行 profiling、定位瓶颈、修改项目，并向带隐藏 correctness cases 的 Judge 提交结果。

官方测试使用 50 个 held-out tasks，每个方法在每个任务上独立运行三次，每次四小时。指标计算 best-so-far correct speedup，错误提交按零计分，并使用 harmonic mean 降低极端优化结果的影响。

BOXBOX 达到 1.702x Speedup@4h，Frozen Harness 为 1.442x，offline Harness Evolution 为 1.281x，test-time Harness Scaling 为 1.539x。BOXBOX 的平均模型成本是每次 16.41 美元，低于 Frozen Harness 的 23.21 美元；每美元 speedup 达到 0.4890，是四种方法中最高的。

更值得注意的是后半程。Frozen Harness 从两小时的 1.410x 只提高到四小时的 1.442x；BOXBOX 在同一阶段从 1.530x 继续提高到 1.702x。Harness 的在线修改主要解决了长任务后段才出现的局部困难，因此它带来的价值会随执行时间累积。

## 对 agent 系统的启发

BOXBOX 可以抽象成四个工程原则：

1. **把 self-review 做成显式 action**：让执行 agent 根据当前轨迹决定何时分配改进预算。
2. **开放足够大的编辑面**：真实瓶颈可能横跨 prompt、skill、tool、memory 和 runtime control，单一 hook 经常不够。
3. **保留不可修改的 kernel**：验证、激活、回滚和上下文迁移由独立层管理。
4. **在同一个长任务里验证收益**：离线 benchmark gain 无法保证 task-specific harness 在新环境中仍然有效。

这篇论文把 agent self-improvement 写成了一个很具体的 runtime protocol。核心价值来自一条清晰边界：agent 可以重写自己解决问题的方法，系统仍然保有最后的验证权和恢复能力。

## 今天另外两篇相关论文

**NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses** 把 harness 优化写成多目标搜索，同时追踪 task utility、safety、token consumption 和 tool-call cost。它用动态 Pareto frontier 选择下一步优化方向，并通过 NavSkill 保存各目标上的成功与失败经验，避免单一总分掩盖安全或成本回退。

**Evaluating AI Agents on Open-Ended Computer Architecture Design** 提出 ArchEval-Bench，用 15 个任务测试 coding agent 能否设计出优于强基线的计算机体系结构。六种 agent 通常能写出正确实现，也能在最多三分之二的 run 中超过已发表 baseline，但没有一种 agent 能在超过一半的 run 中击败未出现在训练数据里的 improved baseline。结果说明，当前 agent 的 coding 能力明显领先于 architecture design 能力。

论文：<https://arxiv.org/abs/2611.09218>

另外两篇：<https://arxiv.org/abs/2612.25663>、<https://arxiv.org/abs/2612.21142>
