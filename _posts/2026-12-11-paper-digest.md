---
title: "Paper Digest: 2026-12-11"
categories: [Paper Digest]
tags: [AI, MoE, Fine-Tuning, Heterogeneous Computing, Post-Training]
---

今天最值得看的 paper 是 **KTransformers-FineTune: Beyond Offload with Layout-Aware and Schedule-Optimized Heterogeneous MoE Fine-Tuning**。

它研究一个很具体的 systems 问题：当 MoE 模型大到 GPU 放不下，继续把 CPU 当作参数仓库，再通过 PCIe 来回搬 expert weights，还能撑多久？

论文给出的答案很明确。Sparse MoE 的每一步只激活少量 experts，arithmetic intensity 低，GPU 计算很难覆盖权重传输。以 DeepSeek-V3.1-671B 和 RTX 4090 为例，ZeRO-3-Offload 每个 step 需要大约 1.3 TB 的 weight transfer 和 122 次 all-gather。Communication 与 dispatch 占 94% 的 step time，GPU utilization 只剩 0.8%。

KT-FT 选择 data-local co-compute。CPU 保存大部分 expert weights，也直接执行 expert computation；GPU 负责 attention、shared components 和一条额外的 dense LoRA path。系统随后集中解决 CPU 参与训练带来的三个问题：memory layout、MoE routing skew，以及剩余 GPU capacity 的利用。

## PCIe 墙来自 MoE 的稀疏性

Offloading 依赖一个基本假设：GPU 计算当前层时，系统可以把下一批参数从 host memory 预取到 GPU，从而隐藏通信成本。

Dense model 的单个参数参与大量计算，这个假设有机会成立。MoE 每个 token 只访问少量 experts，expert weights 很大，参与计算的 token 又少。Weight movement 的成本迅速超过计算本身。

论文分析 APTMoE 时发现，即使使用 expert-wise streaming、hotness-aware prefetch 和多阶段 pipeline，GPU-CPU transfer 仍占 80% 的 execution time，fine-grained synchronization 再占 11%。多级 prefetch 还会放大 host-memory footprint。Qwen3-235B 的 host memory 从 500 GB 增长到 1.3 TB，671B 模型很快越过常见双路服务器的容量边界。

KT-FT 把设计问题改写成：数据已经驻留在哪个设备，就让哪个设备执行对应计算。PCIe 只承担必要的 activations 与小规模状态交换，expert weights 留在 CPU memory。

论文报告，相比 ZeRO-Offload 与 APTMoE，KT-FT 的 end-to-end fine-tuning throughput 提高 4.0 到 16.1 倍。短 sequence 下收益最大，sequence 变长后仍保持至少 4 倍优势。系统支持最长 128K context，并在 BF16、2K context 下，用 10 GB GPU VRAM 配合 host memory 运行 DeepSeek 671B 的 LoRA fine-tuning。

## CPU 能算，还需要适合训练的 runtime

把 expert GEMM 放到 CPU 并不会自动带来高吞吐。Fine-tuning 同时包含 forward、backward 和 optimizer update，每个阶段偏好的 layout 不同。GPU Tensor Cores 与 CPU AMX 也使用不同的 blocked formats。直接用 PyTorch-AMX，在 sequence 接近 1,024 时甚至会落后于 PCIe-bound 的 ZeRO-Offload。

KT-FT 的 semantic-aware memory pool 根据 tensor 的访问语义来决定物理布局。Forward 使用 AMX 友好的 blocked layout，backward 需要的 transpose 提前异步执行。系统利用 GPU attention backward 的时间窗口，在 CPU 上准备下一层 expert weights，让 format conversion 离开 critical path。

在 DeepSeek-V3.1-671B 的 ablation 里，semantic-aware memory pool 相对 PyTorch-AMX 带来 10.8 倍 forward speedup、4.5 倍 backward speedup，整个 step 缩短 4.4 倍。Proactive layout pipeline 又让 backward 加速 2.4 倍，同时不增加 host-memory footprint。

Optimizer 也有自己的碎片问题。MoE 加 LoRA 可能产生多达 184,000 个独立 weight matrices。KT-FT 把离散 LoRA fragments 合并成 contiguous blocks，减少 write amplification，并让 AdamW update 更接近顺序内存访问。论文报告 optimizer stage 获得 3.6 倍加速。

## Routing skew 需要动态 micro-task scheduling

Domain fine-tuning 中，tokens 往往集中到少数 hot experts。按 expert 静态分配 CPU threads 时，hot experts 成为 stragglers，cold experts 对应的 threads 很早空闲。

KT-FT 把工作拆成 flat micro-task array，再放入共享的 dynamic job-stealing queue。对 memory-bound base weights，它沿 weight dimension 切分，降低 L3 cache thrashing；对能驻留 L2 的 LoRA weights，它沿 sequence dimension 切分，提高 temporal locality。

这个 scheduler 会把 hot expert 拆成许多可以并行处理的 tiles，同时把 cold experts 填入空闲 compute cycles。论文的 ablation 显示，dynamic scheduling 在 semantic-aware layout 之上再带来 6.4 倍 backward speedup。

这里有一个值得泛化的 systems lesson：MoE routing 是动态 workload distribution，runtime 也需要在同样粒度上动态调度。只优化 kernel，无法消除 expert-level 的 long tail。

## LoRA Experts 把残余 VRAM 变成全局学习通道

CPU expert computation 仍会在 GPU timeline 中留下等待窗口。KT-FT 使用 LoRA Experts 填补这段空闲：在 GPU 上常驻一个 routing-independent 的 shared low-rank path，让所有 tokens 都经过这条 adaptation channel。

这项设计同时解决系统利用率和学习信号两个问题。GPU 可以在等待 CPU routed experts 时执行 LoRA Expert；所有 tokens 又会更新同一个 dense path，缓解 routing skew 导致的 expert update imbalance。

论文用 iso-parameter comparison 控制总 trainable parameters 和 token-level compute。只分配 1.2 GB residual VRAM 给 LoRA Expert，time-to-quality 相比 routed-capacity baseline 提高 3.0 倍，相比扩大 shared-expert rank 的 baseline 提高 1.8 倍。完全收敛后，多数指标提高约 3.8% 到 4.2%。

这个结果说明，硬件残余资源可以参与 algorithm design。VRAM utilization 的目标可以包含更好的 gradient path，而不局限于缓存更多 hot experts。

## 对 post-training infra 的启发

KT-FT 最有价值的地方，是把 heterogeneous fine-tuning 拆成四个可以独立测量的层次：

1. **Placement**：weights 留在哪里，execution 就尽量在哪里发生。
2. **Layout**：不同 training phases 的 tensor format 需要提前规划，conversion 放进可重叠的窗口。
3. **Scheduling**：routing skew 要在 micro-task 层动态吸收，避免 expert-level stragglers。
4. **Algorithm-system co-design**：残余 GPU capacity 可以承载共享 adaptation path，同时改善 utilization 与 model quality。

论文把 KT-FT 实现为约 9K 行 C++ 和 4K 行 Python 的 execution engine，可以接入 HuggingFace Accelerate 与 LlamaFactory，并声称已经扩展到 reinforcement-learning workflows。Deployment section 还提到，在 agentic post-training 中，它可以先在单机上调试 long-context constraints 和复杂 rollouts，再提交到昂贵的 distributed cluster。

这里仍有几个需要继续验证的边界。主要实验使用双路 Intel Xeon Gold 6454S，CPU AMX 是关键前提；不同 CPU architecture、NUMA topology 与 memory bandwidth 下的收益可能变化。吞吐对比集中在 LoRA 与稀疏 MoE，无法直接外推到 dense model 或 full-parameter training。128K context 的总体能力与正文中主要展示的 16K tokens per batch、65K deployment case，也值得在 artifact 上复现。

这篇 paper 最值得带走的判断是：当 parameter movement 已经成为物理上限，继续优化 prefetch 的空间很有限。更有效的方向是 data-local co-compute，再用 layout-aware runtime 和 skew-aware scheduling 把 CPU 变成真正的 training device。

## 今天另外两篇相关论文

**SearchEvo** 在 frozen model 上递归改进 search-agent harness。它把系统拆成 locked evaluation layers 与四层可演化 execution stack，单层归因、单层修改，并报告最高 10.1-point 的 DRACO 增益、最多 6.9 倍 tool-call reduction，以及最高 57% end-to-end cost reduction。

**Search-Engine Bench** 用 47 个真实任务测试 coding agents 能否构建和优化 search systems。Agents 通常能生成 executable solution，却仍然难以同时处理 retrieval quality、latency、resource constraints、validation feedback 与 held-out query generalization。

论文：<https://arxiv.org/abs/2612.13730>

另外两篇：<https://arxiv.org/abs/2612.15230>、<https://arxiv.org/abs/2612.16984>
