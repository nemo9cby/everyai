---
title: "Paper Digest: 2026-12-14"
categories: [Paper Digest]
tags: [AI, Code LLM, Post-Training, SFT, Semiconductor]
---

今天最值得看的 paper 是 **SiliconCoder: Learning to Code Professionally across the Semiconductor Design Flow**。

它研究一个很现实的问题：通用 code model 会写 Python，也能做常见 repo task，但进入 semiconductor engineering 后，经常不懂具体 EDA software 的接口、约束和工程惯例。这类知识分散在代码、user guide、development records 和各个工具的行为里，公开训练数据又很少。

SiliconCoder 给出的方案是一套 capability-driven data flywheel。作者先把芯片设计流程拆成六个阶段，再映射到 21 个开源 hardware 和 EDA packages，包括 Amaranth、Verilator、Yosys、OpenROAD、KLayout、ngspice 和 cocotb。每个 package 都有独立的 software knowledge tree，节点对应具体功能，叶子同时保存代码、文档和开发记录。

这个 tree 的作用不只是整理资料。系统围绕节点合成 code completion、debugging、module implementation 和跨节点 full-function implementation 任务，并为每个任务保留 ground-truth answer 与 verifier。模型在 held-out validation tasks 上失败后，失败会被聚合回对应节点，下一轮 data collection 就专门补齐这些薄弱功能。

论文最终构建了 22,770 个 verified tasks，其中 19,354 个用于训练，3,416 个用于 validation。四轮迭代让 Qwen3.8-27B 的十项 benchmark 平均分从 52.47% 依次提高到 62.59%、64.23%、66.38% 和 67.81%。这个单调上升很重要，它说明 failure-driven coverage expansion 在持续提供新的能力增量。

## Teacher distillation 饱和后，训练数据来自学生自己

训练分成两个阶段。

Stage 1 是 verified teacher distillation。Kimi K3 为每个任务生成 reasoning 和答案，verifier 根据 ground truth 检查结果，只有通过验证的 trajectory 才进入 full-parameter SFT。

Stage 2 开始测量 student 自己的 pass rate。每道题采样三次，按通过次数分成 easy、medium、hard 和 unsolved 四层。能做对的任务保留 student 自己的 verified response；三次都失败的任务进入 repair 流程。

Repair 会把 failed trace、ground truth 和任务交给 student，让它先诊断自己的错误，再在隐藏 ground truth 的情况下继续生成 corrected solution。训练时，failed trace 只作为 context，gradient 只覆盖 diagnosis、continuation 和最终答案。这样保留了“犯错到修正”的完整结构，同时避免直接模仿 ground truth。

Stage 2 只使用 9,953 个 curriculum samples，却把平均分继续推到 70.93%。单纯延长 Stage 1 SFT 会下降 0.45 分，replay easy samples 没有增益；self-selection 单独增加 1.16 分，repair 用 164 个样本增加 0.85 分，两者结合增加 3.12 分。

这里最值得借鉴的判断很直接：teacher demonstrations 已经饱和后，继续重复 teacher data 不会自动产生新能力。更有效的 supervision 来自 student 当前的成功边界和失败形态。

## Coverage 的结构比数据量更重要

论文的 task-synthesis ablation 很有信息量：

1. 把 knowledge-tree sampling 换成随机文件采样，平均分下降 9.04。
2. 只保留单节点任务，下降 4.60。
3. 去掉 user guides 和 development records，只用代码，下降 7.25。
4. 不验证 teacher sample，下降 6.90。

影响最大的因素是 capability coverage。随机采更多代码，无法保证每个专业功能都被训练到；只看 source code，也会丢失接口契约、设计意图和工具行为。Knowledge tree 把“模型还不会什么”变成可定位、可补数、可验证的数据工程问题。

最终的 27B SiliconCoder 在十项 semiconductor coding benchmarks 上从 base model 的 52.47% 提高到 70.93%，只比 2.8T-parameter teacher Kimi K3 低 0.04 分，并在五项 benchmark 上超过 teacher。它也超过论文测试的 Gemini 3.0 Flash 和 Claude Sonnet 5.0，同时平均输出 token 减少 37.2%。

## 对 code model post-training 的启发

SiliconCoder 的流程可以抽象成四步：

1. **把领域能力显式化**：用 workflow 和 software knowledge tree 定义 coverage。
2. **让训练任务可验证**：合成任务时同步生成 ground truth，并过滤 teacher trajectory。
3. **让 evaluation 反向路由数据**：失败落到具体 capability node，驱动下一轮 collection 和 synthesis。
4. **让 student 参与数据生成**：保存自己的 verified solutions，并把 hard failures 转成 repair trajectories。

这套方法对 vertical code model 很有价值，也适合 repository agents、tool agents 和内部 API agents。只要领域知识可以组织成 capability graph，任务结果可以执行或验证，就能把“收更多数据”改写成一套可测量的数据闭环。

## 今天另外两篇相关论文

**AnyTool-Agent** 针对 data-scarce API ecosystems，从 API specification 和 sandbox execution 合成 verified SFT data，再用 Execution-Grounded Policy Optimization 做 action-level credit assignment。相比 vanilla GRPO，它在 AppWorld 和 BFCL multi-turn 上分别提高 2.53 到 6.60 分、3.81 到 7.38 分。

**LingSante-3.1-flash** 是一个 560B MoE medical foundation model，包含 2.4T-token medical corpus、agent-oriented mid-training、specialized RL，以及 multi-teacher on-policy distillation。它的 exploratory MOPD 会保留正确但不同于 teacher preference 的 student solutions。

论文：<https://arxiv.org/abs/2612.09384>

另外两篇：<https://arxiv.org/abs/2612.12533>、<https://arxiv.org/abs/2612.16318>
