---
title: "Paper Digest: 2026-12-10"
categories: [Paper Digest]
tags: [AI, Coding Agents, Agent Harness, Tool Use, Efficiency]
---

今天最值得看的 paper 是 **MiniMax Code: Harness Engineering for Agent Efficiency**。

它研究一个经常被低估的问题：当 coding model 已经足够强，agent harness 能让同一个 checkpoint 的实际成本相差多少？

MiniMax 把同一个 M4 checkpoint 放进八个主流 coding harness，在 230 个任务上运行。排名靠前的六个系统只相差 1.31 个百分点，平均 token 消耗最高却达到最低的 2.3 倍。MiniMax Code 与 Claude Code 的分数相差 0.59 point，每个 assigned task 使用 20.68M tokens，Claude Code 为 48.23M，减少 57.1%。

这篇报告把 agent efficiency 定义为：在质量不显著下降的约束下，每单位稀缺资源能交付多少 accepted work。它追踪三类资源：machine tokens、human attention，以及可以被团队反复复用的 capability。

## Harness 会重复支付 context 税

Agent 每次请求都会重新读取 system prompt、tool declarations 和历史记录。随着 turn 数量增加，累计 history 的读取成本近似二次增长。连接的工具越多，固定前缀也越昂贵。

MiniMax 的测试环境里，32 个 MCP servers 共提供 162 个 tools。完整 JSON Schema 每次请求约占 46,168 tokens，甚至可能成为整次请求最大的成本项。

MiniMax Code 用 Tool Search 延迟加载 extension tools。高频的 file、search 和 shell tools 继续内联，MCP 与 plugin tools 超过预算后只保留一个约 2,000-token 的 catalog，模型需要时再搜索 schema 并调用。

在 42 个双语 tool-use tasks 上，Tool Search 把平均 input tokens 从 1,016k 降到 545k，estimated weighted cost 下降 43.8%。Pass rate 从 88.5% 到 93.0%，95% confidence interval 通过预先设定的 non-inferiority gate。代价是 first valid tool call 稍晚，平均 request 数也从 13.3 增加到 16.8。Schema 少了，search turn 多了，整体 token bill 仍然显著下降。

## Programmatic tool calling 把中间结果留在 sandbox

Programmatic Tool Calling（PTC）让模型生成一段 async JavaScript，通过 `tools.*` 批量调用工具。大型中间结果可以在 sandbox 内过滤和聚合，conversation 只接收最终需要的内容。

论文给出的例子是收集 25 条产品记录。逐次调用需要 93 个 requests，PTC 用 14 个 requests 完成，其中只有 3 次 program requests。

在 150 个内部 coding tasks 上，PTC 将 tokens per run 降低 23%，model requests 降低 28%，score 从 49.1 升到 51.1。在 63 个 GDPval tasks 上，tokens 降低 44%，requests 降低 36%，score 同时下降 1.7 points。由于这组实验没有预先设定 non-inferiority margin，论文明确拒绝把 GDPval 结果称为有效优化，只把它列为 cost-quality trade-off。

这个负面结果很重要。工具调用更紧凑，可能减少模型在每一步看到反馈后重新规划的机会。Harness optimization 需要同时报告 token、request、失败和 task quality。

## Prefix cache 需要稳定的 prompt layout

Prefix cache 只会复用第一个不同 byte 之前的内容。MCP server、skill catalog 或其它 session-mutable fields 一旦出现在 prompt 前部并发生变化，后面的完整 history 都会重新按 uncached input 计价。

MiniMax Code 以 compaction window 为边界冻结 system prompt、tool declarations 和 catalogs。窗口中途新增或删除的工具通过尾部 user-message notice 通知，不修改前缀。下一个 compaction window 再重新规划工具集合。

在 54 对发生 tool change 的 sessions 上，window freeze 把 byte-identical prefix 的比例从 0% 提升到 100%，uncached input 降低 95.9%。Skill catalog 也采用同一策略，并用 usage-decayed ranking 限制 description budget，所有 skill name 保留，低频 skill 的详细说明按需加载。

## Human attention 也是 agent 系统的成本

论文把 attention efficiency 定义为 accepted work per human attention minute。被动等待不计入 attention，阅读、输入、重新理解任务、轮询进度和跨窗口切换都会计入。

MiniMax Code 用一个 persistent coordinator 管理 task lifecycle、active constraints 和 worker queue。Worker 在隔离 session 中执行任务，coordinator 只接收压缩后的进度与结果。它采用 asynchronous、non-blocking 的方式批量处理 worker updates，让人只在 login、payment 或 final submission 等关键节点介入。

这也带来 heterogeneous model routing 的机会。论文观察到 delegated workflow 里 worker 消耗约 90% tokens，coordinator 约 10%，但 coordinator 决定约束是否被保留、结果是否可以交付。在 111 个任务上，用 M4 coordinator 配合 M3.1-Flash 或 DeepSeek-V4.1-Flash-1017 workers，相比全 M4 组合把 price-weighted cost 降低 55% 到 77%，同时保持较高的 coordinator rubric scores。紧耦合、长 horizon 的单 session 任务仍然交给 M4 solo。

## Skills 和 plugins 要计算 holding cost

第三层是 leverage efficiency：一个 workflow 被封装成 skill、plugin 或 Mini App 后，未来每次复用节省多少 tokens 和 attention，是否足以覆盖首次构建与持续维护成本。

论文给出 break-even reuse count：build cost 加 upkeep cost，再除以每次复用的平均节省。这里还有一个容易忽略的变量，安装后的 capability 如果每个 request 都占用 prompt，它会持续收取 context holding cost。MiniMax Code 因此让 skill 与 plugin 的 metadata 保持极小，完整内容按需加载。

这个框架很适合评估 agent skill。一次成功的 prompt 无法自动成为值得长期安装的 capability。需要测量复用频率、维护成本、每次节省，以及它给所有无关任务增加的固定 context tax。

## 质量门槛让 efficiency 不会奖励逃避难题

如果系统主动放弃高成本任务，平均 token 消耗会下降，efficiency 指标也可能虚假上升。MiniMax Code 使用 suite totals：失败任务贡献零 accepted work，消耗的全部资源仍进入 denominator。

论文还为优化设置质量门槛。默认允许的 margin 是 0.05，并使用 paired task bootstrap 的 95% interval 判断结果。只有质量保持 non-inferior 且资源消耗下降，才算 valid optimization。质量提高但成本增加、成本下降但 interval 穿过 margin，都单独报告为 trade-off 或 inconclusive result。

报告也承认三层证据的成熟度不同。Token layer 的 controlled experiments 最完整，human attention 与 reusable capability 的测量仍需要更多跨团队、跨模型和长期任务流验证。八个 harness 的比较来自同一个 M4 checkpoint，这很好地隔离了 harness effect，同时无法直接证明结论对所有模型和产品环境都保持同样幅度。

这篇 paper 最值得带走的判断是：agent 的真实单位成本应该写成 **accepted work / scarce resource**。模型分数、总 token、cache behavior、人的监督时间和 workflow 的复用价值，都属于同一个 system evaluation。

## 今天另外两篇相关论文

**Spec2Repo** 从 behavioral specification 和空 workspace 开始评测完整 repository generation。最强模型完成 73.2% 的 individual capabilities，却只完整解决 8.7% 的 repositories。很多失败集中在 component hand-off，agent 自己生成的 tests 还会复现 implementation 对 specification 的同一个误读。

**MedSWE-Bench** 检查 biomedical software 的 scientific correctness。359 个 genuine failures 中，86.1% 来自 scientific requirement 识别或实现错误，而这两类错误里超过 80% 的 patch 能通过 agent 自己写的 tests，说明独立 verifier 对高风险代码尤为关键。

论文：<https://arxiv.org/abs/2612.13801>

另外两篇：<https://arxiv.org/abs/2612.13254>、<https://arxiv.org/abs/2612.01540>
