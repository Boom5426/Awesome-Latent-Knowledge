[综述首页](../README.zh-CN.md) · [参考文献](../references/README.zh-CN.md)　|　[English](03-discovery.md) · **简体中文**

# 3. 潜在知识的发现与验证

探针有时能读出模型没有说出来的信息。这条信息是否参与了模型作答，还可以通过另一组实验检验。本章从行为变化入手，考察候选表征和传递信号的计算路径，进而检验它们对决策的因果影响。

## 本章小节

- [3.1 · 比较不同访问条件下的模型行为](#sec-3-1)
- [3.2 · 探测内部表征编码的概念](#sec-3-2)
- [3.3 · 解释参数与组件的功能](#sec-3-3)
- [3.4 · 追踪跨层信息流](#sec-3-4)
- [3.5 · 检验因果作用与解释的忠实性](#sec-3-5)

## 代表研究

**[利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)** · [§3.2](#sec-3-2)  
探针可以记住给词型随机分配的标签，即便没有读出目标语言属性，也能取得高分。匹配的对照任务能检验探针自身的学习能力。

**[涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>)** · [§3.5](#sec-3-5)  
改变模型内部的棋盘表征后，它更倾向于预测新棋局中的合法走法。黑白棋规则能独立给出这项干预应产生的结果。

<a id="sec-3"></a>

## 本章引言

<details>
<summary>本节引用（6）</summary>

- [010](../references/001-100.zh-CN.md#ref-010) · [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [024](../references/001-100.zh-CN.md#ref-024) · [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>)
- [070](../references/001-100.zh-CN.md#ref-070) · [面向机制可解释性的自动回路发现](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- [109](../references/101-200.zh-CN.md#ref-109) · [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>)
- 135 · [剖析自回归语言模型如何回忆事实关联](../references/101-200.zh-CN.md#ref-135)

</details>

<a id="sec-3-1"></a>

## 3.1 · 比较不同访问条件下的模型行为

改写问题后答案变了，两种问法提供的线索是否同样充分？

<details>
<summary>本节引用（24）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [012](../references/001-100.zh-CN.md#ref-012) · [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>)
- [017](../references/001-100.zh-CN.md#ref-017) · [大语言模型的知识边界：综述](<https://aclanthology.org/2025.acl-long.256/>)
- [039](../references/001-100.zh-CN.md#ref-039) · [用简单的事实性探针检测长篇自然语言生成中的幻觉](<https://aclanthology.org/2025.findings-emnlp.880/>)
- [060](../references/001-100.zh-CN.md#ref-060) · [多语言模型如何记忆？探究多语言事实回忆机制](<https://arxiv.org/abs/2410.14387>)
- [061](../references/001-100.zh-CN.md#ref-061) · [大语言模型的部分推理过程在思维链中不可见](<https://arxiv.org/abs/2607.22925>)
- 073 · [思维链提示能引出大语言模型的推理能力](../references/001-100.zh-CN.md#ref-073)
- 094 · [语言表征投影：能否在多语言模型中跨语言迁移事实知识？](../references/001-100.zh-CN.md#ref-094)
- [109](../references/101-200.zh-CN.md#ref-109) · [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>)
- [112](../references/101-200.zh-CN.md#ref-112) · [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>)
- 125 · [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/101-200.zh-CN.md#ref-125)
- 131 · [预训练、提示与预测：自然语言处理提示方法的系统综述](../references/101-200.zh-CN.md#ref-131)
- 132 · [提升推理能力时，最优地扩展大语言模型的测试时计算量可能比增加参数更有效](../references/101-200.zh-CN.md#ref-132)
- 184 · [BERT：面向语言理解的深层双向 Transformer 预训练](../references/101-200.zh-CN.md#ref-184)
- 190 · [大语言模型是零样本推理器](../references/101-200.zh-CN.md#ref-190)
- 192 · [统一多模态模型中的理解能否指导生成？从分析到未来方向](../references/101-200.zh-CN.md#ref-192)
- 196 · [大语言模型的内部状态知道它何时在说谎](../references/101-200.zh-CN.md#ref-196)
- [216](../references/201-300.zh-CN.md#ref-216) · [读懂点号之间的计算：解码跨填充词元的隐藏计算](<https://arxiv.org/abs/2607.03502>)
- 217 · [穿越迷宫：思维链推理的进展、前沿与未来综述](../references/201-300.zh-CN.md#ref-217)
- 218 · [RS-Reasoning：通过简洁的先推理后回答策略缓解遥感图像理解中的过度思考](../references/201-300.zh-CN.md#ref-218)
- [219](../references/201-300.zh-CN.md#ref-219) · [不同类型的填充词元如何影响大语言模型推理？](<https://github.com/andreach3n/filler-token-facts>)
- 220 · [一致性表象之下：探究大语言模型的跨语言知识表征共享](../references/201-300.zh-CN.md#ref-220)
- 221 · [MC-MKE：强调模态一致性的细粒度多模态知识编辑基准](../references/201-300.zh-CN.md#ref-221)
- [222](../references/201-300.zh-CN.md#ref-222) · [评估并调控多模态大语言模型的模态偏好](<https://proceedings.mlr.press/v306/zhang26ed.html>)

</details>

<a id="sec-3-2"></a>

## 3.2 · 探测内部表征编码的概念

在未见样本上，探针能读出正确城市，还是只能判断模型报错了城市？

<details>
<summary>本节引用（38）</summary>

- [003](../references/001-100.zh-CN.md#ref-003) · [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>)
- [004](../references/001-100.zh-CN.md#ref-004) · [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>)
- [005](../references/001-100.zh-CN.md#ref-005) · [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>)
- [013](../references/001-100.zh-CN.md#ref-013) · [语言模型能够表征空间与时间](<https://arxiv.org/abs/2310.02207>)
- [024](../references/001-100.zh-CN.md#ref-024) · [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>)
- [025](../references/001-100.zh-CN.md#ref-025) · [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>)
- [026](../references/001-100.zh-CN.md#ref-026) · [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)
- [027](../references/001-100.zh-CN.md#ref-027) · [无监督发现大语言模型知识面临的挑战](<https://arxiv.org/abs/2312.10029>)
- [030](../references/001-100.zh-CN.md#ref-030) · [AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>)
- [039](../references/001-100.zh-CN.md#ref-039) · [用简单的事实性探针检测长篇自然语言生成中的幻觉](<https://aclanthology.org/2025.findings-emnlp.880/>)
- [056](../references/001-100.zh-CN.md#ref-056) · [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [057](../references/001-100.zh-CN.md#ref-057) · [表征叠加的简化模型](<https://arxiv.org/abs/2209.10652>)
- [059](../references/001-100.zh-CN.md#ref-059) · [基于最小描述长度的信息论探测](<https://aclanthology.org/2020.emnlp-main.14/>)
- [062](../references/001-100.zh-CN.md#ref-062) · [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>)
- 063 · [超越特征归因的可解释性：使用概念激活向量进行定量检验（TCAV）](../references/001-100.zh-CN.md#ref-063)
- 064 · [Gemma Scope：开放覆盖 Gemma 2 各层的稀疏自编码器](../references/001-100.zh-CN.md#ref-064)
- 125 · [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/101-200.zh-CN.md#ref-125)
- 133 · [用信息论探针研究语言结构](../references/101-200.zh-CN.md#ref-133)
- 134 · [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/101-200.zh-CN.md#ref-134)
- 177 · [迈向单义性：用字典学习分解语言模型](../references/101-200.zh-CN.md#ref-177)
- [185](../references/101-200.zh-CN.md#ref-185) · [Gemma 2：在实用的参数规模下改进开放语言模型](<https://arxiv.org/abs/2408.00118>)
- 193 · [BERT 重新发现了经典的自然语言处理流程](../references/101-200.zh-CN.md#ref-193)
- [194](../references/101-200.zh-CN.md#ref-194) · [解释 GPT：Logit Lens（输出分数透镜）](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>)
- [195](../references/101-200.zh-CN.md#ref-195) · [真值的几何结构：大语言模型对真假陈述数据的表征中涌现的线性结构](<https://arxiv.org/abs/2310.06824>)
- 196 · [大语言模型的内部状态知道它何时在说谎](../references/101-200.zh-CN.md#ref-196)
- [197](../references/101-200.zh-CN.md#ref-197) · [Activation Oracles：训练并评估大语言模型作为通用激活解释器的能力](<https://arxiv.org/abs/2512.15674>)
- [198](../references/101-200.zh-CN.md#ref-198) · [线性表征假说与大语言模型的几何结构](<https://arxiv.org/abs/2311.03658>)
- [199](../references/101-200.zh-CN.md#ref-199) · [真相藏在（生成的词元）中间某处](<https://arxiv.org/abs/2605.09969>)
- 200 · [Transformer 语言模型中关系解码的线性特性](../references/101-200.zh-CN.md#ref-200)
- 201 · [网络剖析：量化深度视觉表征的可解释性](../references/201-300.zh-CN.md#ref-201)
- [202](../references/201-300.zh-CN.md#ref-202) · [在草堆里寻找神经元：稀疏探针案例研究](<https://openreview.net/forum?id=JYs1R9IMJr>)
- [203](../references/201-300.zh-CN.md#ref-203) · [稀疏自编码器能识别语言模型中的推理特征吗？](<https://arxiv.org/abs/2601.05679>)
- [204](../references/201-300.zh-CN.md#ref-204) · [你的 logits 知道什么？（答案可能出乎意料！）](<https://arxiv.org/abs/2604.09885>)
- 206 · [在嵌入空间中分析 Transformer](../references/201-300.zh-CN.md#ref-206)
- 213 · [遗忘式探测：通过遗忘式反事实解释模型行为](../references/201-300.zh-CN.md#ref-213)
- [223](../references/201-300.zh-CN.md#ref-223) · [单个向量究竟能装下什么？探测句子嵌入中的语言属性](<https://aclanthology.org/P18-1198/>)
- [224](../references/201-300.zh-CN.md#ref-224) · [规模化探索单义性：从 Claude 3 Sonnet 中提取可解释特征](<https://arxiv.org/abs/2605.29358>)
- 225 · [利用预训练 Transformer 对面向查询的生成式文本摘要进行领域适应](../references/201-300.zh-CN.md#ref-225)

</details>

<a id="sec-3-3"></a>

## 3.3 · 解释参数与组件的功能

一个组件的作用只针对某项事实关联，还是会普遍抬高一类相关答案的分数？

<details>
<summary>本节引用（27）</summary>

- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [040](../references/001-100.zh-CN.md#ref-040) · [DV-Lens：揭示语言模型参数的功能组织](<https://arxiv.org/abs/2610.04489>)
- [058](../references/001-100.zh-CN.md#ref-058) · [Transformer 的前馈层是键值记忆](<https://aclanthology.org/2021.emnlp-main.446/>)
- [065](../references/001-100.zh-CN.md#ref-065) · [预训练 Transformer 中的知识神经元](<https://aclanthology.org/2022.acl-long.581/>)
- [066](../references/001-100.zh-CN.md#ref-066) · [上下文学习与归纳头](<https://arxiv.org/abs/2209.11895>)
- 067 · [深度网络的公理化归因](../references/001-100.zh-CN.md#ref-067)
- 072 · [RAVEL：评估可解释性方法解耦语言模型表征的能力](../references/001-100.zh-CN.md#ref-072)
- [087](../references/001-100.zh-CN.md#ref-087) · [大规模快速模型编辑](<https://arxiv.org/abs/2110.11309>)
- [088](../references/001-100.zh-CN.md#ref-088) · [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>)
- 108 · [刻画语言模型的事实回忆机制](../references/101-200.zh-CN.md#ref-108)
- 135 · [剖析自回归语言模型如何回忆事实关联](../references/101-200.zh-CN.md#ref-135)
- 165 · [标签词是锚点：从信息流角度理解上下文学习](../references/101-200.zh-CN.md#ref-165)
- 175 · [定位能够指导编辑吗？语言模型中基于因果关系的定位与知识编辑之间的意外差异](../references/101-200.zh-CN.md#ref-175)
- 178 · [Transformer 回路的数学框架](../references/101-200.zh-CN.md#ref-178)
- 206 · [在嵌入空间中分析 Transformer](../references/201-300.zh-CN.md#ref-206)
- 207 · [Transformer 权重矩阵的奇异值分解具有很强的可解释性](../references/201-300.zh-CN.md#ref-207)
- [215](../references/201-300.zh-CN.md#ref-215) · [用于解释神经自然语言处理模型的因果中介分析：以性别偏见为例](<https://arxiv.org/abs/2004.12265>)
- 226 · [寻找基于预训练 Transformer 的语言模型中的技能神经元](../references/201-300.zh-CN.md#ref-226)
- 227 · [语言特异性神经元：大语言模型多语言能力的关键](../references/201-300.zh-CN.md#ref-227)
- 228 · [论大语言模型中的关系特异性神经元](../references/201-300.zh-CN.md#ref-228)
- 229 · [理解安全对齐：来自安全神经元的机制视角](../references/201-300.zh-CN.md#ref-229)
- [230](../references/201-300.zh-CN.md#ref-230) · [H-Neurons：论大语言模型中幻觉相关神经元的存在、影响与起源](<https://arxiv.org/abs/2512.01797>)
- [231](../references/201-300.zh-CN.md#ref-231) · [Llama 3 模型家族](<https://arxiv.org/abs/2407.21783>)
- [232](../references/201-300.zh-CN.md#ref-232) · [回归神经元基底以理解模型（第一部分）：回应三项质疑](<https://alignment.anthropic.com/2026/neuron-basis-theory/>)
- 233 · [编辑语言模型中的事实性知识](../references/201-300.zh-CN.md#ref-233)
- [234](../references/201-300.zh-CN.md#ref-234) · [GPT-J-6B：一个拥有 60 亿参数的自回归语言模型](<https://github.com/kingoflolz/mesh-transformer-jax>)
- 235 · [识别并干预大语言模型中的安全关键参数](../references/201-300.zh-CN.md#ref-235)

</details>

<a id="sec-3-4"></a>

## 3.4 · 追踪跨层信息流

一条信号经由哪些层传到输出，其他路径也能传递它吗？

<details>
<summary>本节引用（32）</summary>

- [011](../references/001-100.zh-CN.md#ref-011) · [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>)
- [029](../references/001-100.zh-CN.md#ref-029) · [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>)
- [055](../references/001-100.zh-CN.md#ref-055) · [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [056](../references/001-100.zh-CN.md#ref-056) · [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [060](../references/001-100.zh-CN.md#ref-060) · [多语言模型如何记忆？探究多语言事实回忆机制](<https://arxiv.org/abs/2410.14387>)
- 068 · [转码器能发现大语言模型中可解释的特征回路](../references/001-100.zh-CN.md#ref-068)
- [069](../references/001-100.zh-CN.md#ref-069) · [真实模型中的可解释性：GPT-2 Small 识别间接宾语的回路](<https://arxiv.org/abs/2211.00593>)
- [070](../references/001-100.zh-CN.md#ref-070) · [面向机制可解释性的自动回路发现](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- 071 · [归因修补优于自动回路发现](../references/001-100.zh-CN.md#ref-071)
- [123](../references/101-200.zh-CN.md#ref-123) · [MIB：机制可解释性基准](<https://proceedings.mlr.press/v267/mueller25a.html>)
- 135 · [剖析自回归语言模型如何回忆事实关联](../references/101-200.zh-CN.md#ref-135)
- 178 · [Transformer 回路的数学框架](../references/101-200.zh-CN.md#ref-178)
- 180 · [Llama 是用英语工作的吗？论多语言 Transformer 的潜在语言](../references/101-200.zh-CN.md#ref-180)
- [181](../references/101-200.zh-CN.md#ref-181) · [没有单一的神经元故障点：以分布式安全对齐应对白盒攻击](<https://arxiv.org/abs/2608.01414>)
- 182 · [预训练 Transformer 中的知识回路](../references/101-200.zh-CN.md#ref-182)
- [189](../references/101-200.zh-CN.md#ref-189) · [回路追踪：揭示语言模型中的计算图](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>)
- 191 · [每种语言都重要：论大语言模型的多语言安全性](../references/101-200.zh-CN.md#ref-191)
- [205](../references/201-300.zh-CN.md#ref-205) · [论一个大语言模型的“生物学”](<https://transformer-circuits.pub/2025/attribution-graphs/biology.html>)
- 208 · [GPT-2 如何判断“大于”？解释预训练语言模型的数学能力](../references/201-300.zh-CN.md#ref-208)
- 209 · [利用因果中介分析从机制上解释语言模型的算术推理](../references/201-300.zh-CN.md#ref-209)
- [210](../references/201-300.zh-CN.md#ref-210) · [用于跨层特征分析和模型差异比较的稀疏交叉编码器](<https://transformer-circuits.pub/2024/crosscoders/index.html>)
- [211](../references/201-300.zh-CN.md#ref-211) · [谁在架起安全之桥？识别并定向干预跨语言共享的安全通路](<https://arxiv.org/abs/2608.09095>)
- 220 · [一致性表象之下：探究大语言模型的跨语言知识表征共享](../references/201-300.zh-CN.md#ref-220)
- 236 · [迈向可解释的序列续写：分析大语言模型中的共享回路](../references/201-300.zh-CN.md#ref-236)
- 237 · [语言模型中的推理回路：三段论推理的机制解释](../references/201-300.zh-CN.md#ref-237)
- 238 · [Transformer 语言模型中回路组件的跨任务复用](../references/201-300.zh-CN.md#ref-238)
- 239 · [语言模型是无监督多任务学习器](../references/201-300.zh-CN.md#ref-239)
- 240 · [解耦大语言模型中的数学推理：对内部机制的方法论研究](../references/201-300.zh-CN.md#ref-240)
- 241 · [区分语言与思维：激活修补揭示 Transformer 中语言无关的概念表征](../references/201-300.zh-CN.md#ref-241)
- [242](../references/201-300.zh-CN.md#ref-242) · [谁在传递安全能力？识别并定向干预跨语言共享的安全神经元](<https://arxiv.org/abs/2602.01283>)
- [243](../references/201-300.zh-CN.md#ref-243) · [九头蛇效应：语言模型计算中涌现的自我修复](<https://arxiv.org/abs/2307.15771>)
- [244](../references/201-300.zh-CN.md#ref-244) · [探索语言模型的自我修复](<https://arxiv.org/abs/2402.15390>)

</details>

<a id="sec-3-5"></a>

## 3.5 · 检验因果作用与解释的忠实性

在新样本上，提出的机制能否预测移除、恢复或替换内部状态会怎样改变答案？

<details>
<summary>本节引用（30）</summary>

- 009 · [使事情发生：因果解释理论](../references/001-100.zh-CN.md#ref-009)
- [010](../references/001-100.zh-CN.md#ref-010) · [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [029](../references/001-100.zh-CN.md#ref-029) · [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>)
- [048](../references/001-100.zh-CN.md#ref-048) · [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>)
- [069](../references/001-100.zh-CN.md#ref-069) · [真实模型中的可解释性：GPT-2 Small 识别间接宾语的回路](<https://arxiv.org/abs/2211.00593>)
- [070](../references/001-100.zh-CN.md#ref-070) · [面向机制可解释性的自动回路发现](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- 072 · [RAVEL：评估可解释性方法解耦语言模型表征的能力](../references/001-100.zh-CN.md#ref-072)
- [080](../references/001-100.zh-CN.md#ref-080) · [通过激活工程引导语言模型](<https://arxiv.org/abs/2308.10248>)
- 082 · [通过对比式激活加法引导 Llama 2](../references/001-100.zh-CN.md#ref-082)
- 083 · [推理时干预：引出语言模型的真实答案](../references/001-100.zh-CN.md#ref-083)
- [088](../references/001-100.zh-CN.md#ref-088) · [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>)
- [112](../references/101-200.zh-CN.md#ref-112) · [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>)
- 142 · [语言模型并非总会说出其所想：思维链提示中不忠实的解释](../references/101-200.zh-CN.md#ref-142)
- 160 · [语言模型的拒答行为由单一方向介导](../references/101-200.zh-CN.md#ref-160)
- 174 · [这是你在寻找的子空间吗？子空间激活修补中的可解释性错觉](../references/101-200.zh-CN.md#ref-174)
- 175 · [定位能够指导编辑吗？语言模型中基于因果关系的定位与知识编辑之间的意外差异](../references/101-200.zh-CN.md#ref-175)
- 179 · [探索语言模型激活修补的最佳实践：指标与方法](../references/101-200.zh-CN.md#ref-179)
- [189](../references/101-200.zh-CN.md#ref-189) · [回路追踪：揭示语言模型中的计算图](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>)
- [205](../references/201-300.zh-CN.md#ref-205) · [论一个大语言模型的“生物学”](<https://transformer-circuits.pub/2025/attribution-graphs/biology.html>)
- 213 · [遗忘式探测：通过遗忘式反事实解释模型行为](../references/201-300.zh-CN.md#ref-213)
- [214](../references/201-300.zh-CN.md#ref-214) · [可用语言表达的表征在语言模型中构成全局工作空间](<https://arxiv.org/abs/2607.15495>)
- [215](../references/201-300.zh-CN.md#ref-215) · [用于解释神经自然语言处理模型的因果中介分析：以性别偏见为例](<https://arxiv.org/abs/2004.12265>)
- 233 · [编辑语言模型中的事实性知识](../references/201-300.zh-CN.md#ref-233)
- 241 · [区分语言与思维：激活修补揭示 Transformer 中语言无关的概念表征](../references/201-300.zh-CN.md#ref-241)
- [245](../references/201-300.zh-CN.md#ref-245) · [统计学中的因果推断概览](<https://doi.org/10.1214/09-ss057>)
- 246 · [Transformer 回路评估指标缺乏稳健性](../references/201-300.zh-CN.md#ref-246)
- 247 · [当引导偏离方向：语言模型引导的可靠性挑战](../references/201-300.zh-CN.md#ref-247)
- 248 · [分析引导向量的安全隐患](../references/201-300.zh-CN.md#ref-248)
- 249 · [用假设检验审视大语言模型的回路假说](../references/201-300.zh-CN.md#ref-249)

</details>

## 论文中的图表

<a id="fig4"></a>

### 图 4 · 知识的发现与验证

<details>
<summary>本节引用（4）</summary>

- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [024](../references/001-100.zh-CN.md#ref-024) · [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>)
- 071 · [归因修补优于自动回路发现](../references/001-100.zh-CN.md#ref-071)
- [189](../references/101-200.zh-CN.md#ref-189) · [回路追踪：揭示语言模型中的计算图](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>)

</details>

<a id="table4"></a>

### 表 4 · 行为与表征层面的检验

<details>
<summary>本节引用（36）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [003](../references/001-100.zh-CN.md#ref-003) · [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>)
- [004](../references/001-100.zh-CN.md#ref-004) · [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>)
- [005](../references/001-100.zh-CN.md#ref-005) · [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>)
- [012](../references/001-100.zh-CN.md#ref-012) · [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>)
- [013](../references/001-100.zh-CN.md#ref-013) · [语言模型能够表征空间与时间](<https://arxiv.org/abs/2310.02207>)
- [024](../references/001-100.zh-CN.md#ref-024) · [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>)
- [025](../references/001-100.zh-CN.md#ref-025) · [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>)
- [026](../references/001-100.zh-CN.md#ref-026) · [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)
- [027](../references/001-100.zh-CN.md#ref-027) · [无监督发现大语言模型知识面临的挑战](<https://arxiv.org/abs/2312.10029>)
- [030](../references/001-100.zh-CN.md#ref-030) · [AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>)
- [056](../references/001-100.zh-CN.md#ref-056) · [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [059](../references/001-100.zh-CN.md#ref-059) · [基于最小描述长度的信息论探测](<https://aclanthology.org/2020.emnlp-main.14/>)
- [060](../references/001-100.zh-CN.md#ref-060) · [多语言模型如何记忆？探究多语言事实回忆机制](<https://arxiv.org/abs/2410.14387>)
- [061](../references/001-100.zh-CN.md#ref-061) · [大语言模型的部分推理过程在思维链中不可见](<https://arxiv.org/abs/2607.22925>)
- [062](../references/001-100.zh-CN.md#ref-062) · [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>)
- 063 · [超越特征归因的可解释性：使用概念激活向量进行定量检验（TCAV）](../references/001-100.zh-CN.md#ref-063)
- 064 · [Gemma Scope：开放覆盖 Gemma 2 各层的稀疏自编码器](../references/001-100.zh-CN.md#ref-064)
- 073 · [思维链提示能引出大语言模型的推理能力](../references/001-100.zh-CN.md#ref-073)
- 125 · [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/101-200.zh-CN.md#ref-125)
- 142 · [语言模型并非总会说出其所想：思维链提示中不忠实的解释](../references/101-200.zh-CN.md#ref-142)
- 190 · [大语言模型是零样本推理器](../references/101-200.zh-CN.md#ref-190)
- 191 · [每种语言都重要：论大语言模型的多语言安全性](../references/101-200.zh-CN.md#ref-191)
- 192 · [统一多模态模型中的理解能否指导生成？从分析到未来方向](../references/101-200.zh-CN.md#ref-192)
- 193 · [BERT 重新发现了经典的自然语言处理流程](../references/101-200.zh-CN.md#ref-193)
- [194](../references/101-200.zh-CN.md#ref-194) · [解释 GPT：Logit Lens（输出分数透镜）](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>)
- [195](../references/101-200.zh-CN.md#ref-195) · [真值的几何结构：大语言模型对真假陈述数据的表征中涌现的线性结构](<https://arxiv.org/abs/2310.06824>)
- 196 · [大语言模型的内部状态知道它何时在说谎](../references/101-200.zh-CN.md#ref-196)
- [197](../references/101-200.zh-CN.md#ref-197) · [Activation Oracles：训练并评估大语言模型作为通用激活解释器的能力](<https://arxiv.org/abs/2512.15674>)
- [198](../references/101-200.zh-CN.md#ref-198) · [线性表征假说与大语言模型的几何结构](<https://arxiv.org/abs/2311.03658>)
- [199](../references/101-200.zh-CN.md#ref-199) · [真相藏在（生成的词元）中间某处](<https://arxiv.org/abs/2605.09969>)
- 200 · [Transformer 语言模型中关系解码的线性特性](../references/101-200.zh-CN.md#ref-200)
- 201 · [网络剖析：量化深度视觉表征的可解释性](../references/201-300.zh-CN.md#ref-201)
- [202](../references/201-300.zh-CN.md#ref-202) · [在草堆里寻找神经元：稀疏探针案例研究](<https://openreview.net/forum?id=JYs1R9IMJr>)
- [203](../references/201-300.zh-CN.md#ref-203) · [稀疏自编码器能识别语言模型中的推理特征吗？](<https://arxiv.org/abs/2601.05679>)
- [204](../references/201-300.zh-CN.md#ref-204) · [你的 logits 知道什么？（答案可能出乎意料！）](<https://arxiv.org/abs/2604.09885>)

</details>

<a id="table5"></a>

### 表 5 · 组件与回路层面的检验

<details>
<summary>本节引用（35）</summary>

- [011](../references/001-100.zh-CN.md#ref-011) · [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>)
- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [029](../references/001-100.zh-CN.md#ref-029) · [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>)
- [040](../references/001-100.zh-CN.md#ref-040) · [DV-Lens：揭示语言模型参数的功能组织](<https://arxiv.org/abs/2610.04489>)
- [048](../references/001-100.zh-CN.md#ref-048) · [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>)
- [055](../references/001-100.zh-CN.md#ref-055) · [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [058](../references/001-100.zh-CN.md#ref-058) · [Transformer 的前馈层是键值记忆](<https://aclanthology.org/2021.emnlp-main.446/>)
- [065](../references/001-100.zh-CN.md#ref-065) · [预训练 Transformer 中的知识神经元](<https://aclanthology.org/2022.acl-long.581/>)
- [066](../references/001-100.zh-CN.md#ref-066) · [上下文学习与归纳头](<https://arxiv.org/abs/2209.11895>)
- 068 · [转码器能发现大语言模型中可解释的特征回路](../references/001-100.zh-CN.md#ref-068)
- [069](../references/001-100.zh-CN.md#ref-069) · [真实模型中的可解释性：GPT-2 Small 识别间接宾语的回路](<https://arxiv.org/abs/2211.00593>)
- [070](../references/001-100.zh-CN.md#ref-070) · [面向机制可解释性的自动回路发现](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- 071 · [归因修补优于自动回路发现](../references/001-100.zh-CN.md#ref-071)
- 072 · [RAVEL：评估可解释性方法解耦语言模型表征的能力](../references/001-100.zh-CN.md#ref-072)
- 083 · [推理时干预：引出语言模型的真实答案](../references/001-100.zh-CN.md#ref-083)
- [112](../references/101-200.zh-CN.md#ref-112) · [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>)
- 135 · [剖析自回归语言模型如何回忆事实关联](../references/101-200.zh-CN.md#ref-135)
- 160 · [语言模型的拒答行为由单一方向介导](../references/101-200.zh-CN.md#ref-160)
- 174 · [这是你在寻找的子空间吗？子空间激活修补中的可解释性错觉](../references/101-200.zh-CN.md#ref-174)
- 175 · [定位能够指导编辑吗？语言模型中基于因果关系的定位与知识编辑之间的意外差异](../references/101-200.zh-CN.md#ref-175)
- 179 · [探索语言模型激活修补的最佳实践：指标与方法](../references/101-200.zh-CN.md#ref-179)
- 182 · [预训练 Transformer 中的知识回路](../references/101-200.zh-CN.md#ref-182)
- [189](../references/101-200.zh-CN.md#ref-189) · [回路追踪：揭示语言模型中的计算图](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>)
- [205](../references/201-300.zh-CN.md#ref-205) · [论一个大语言模型的“生物学”](<https://transformer-circuits.pub/2025/attribution-graphs/biology.html>)
- 206 · [在嵌入空间中分析 Transformer](../references/201-300.zh-CN.md#ref-206)
- 207 · [Transformer 权重矩阵的奇异值分解具有很强的可解释性](../references/201-300.zh-CN.md#ref-207)
- 208 · [GPT-2 如何判断“大于”？解释预训练语言模型的数学能力](../references/201-300.zh-CN.md#ref-208)
- 209 · [利用因果中介分析从机制上解释语言模型的算术推理](../references/201-300.zh-CN.md#ref-209)
- [210](../references/201-300.zh-CN.md#ref-210) · [用于跨层特征分析和模型差异比较的稀疏交叉编码器](<https://transformer-circuits.pub/2024/crosscoders/index.html>)
- [211](../references/201-300.zh-CN.md#ref-211) · [谁在架起安全之桥？识别并定向干预跨语言共享的安全通路](<https://arxiv.org/abs/2608.09095>)
- [212](../references/201-300.zh-CN.md#ref-212) · [机制性数据归因：追溯大语言模型可解释单元的训练来源](<https://arxiv.org/abs/2601.21996>)
- 213 · [遗忘式探测：通过遗忘式反事实解释模型行为](../references/201-300.zh-CN.md#ref-213)
- [214](../references/201-300.zh-CN.md#ref-214) · [可用语言表达的表征在语言模型中构成全局工作空间](<https://arxiv.org/abs/2607.15495>)
- [215](../references/201-300.zh-CN.md#ref-215) · [用于解释神经自然语言处理模型的因果中介分析：以性别偏见为例](<https://arxiv.org/abs/2004.12265>)
- [216](../references/201-300.zh-CN.md#ref-216) · [读懂点号之间的计算：解码跨填充词元的隐藏计算](<https://arxiv.org/abs/2607.03502>)

</details>

<a id="fig5"></a>

### 图 5 · 表征中编码的概念

<details>
<summary>本节引用（8）</summary>

- [003](../references/001-100.zh-CN.md#ref-003) · [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>)
- [027](../references/001-100.zh-CN.md#ref-027) · [无监督发现大语言模型知识面临的挑战](<https://arxiv.org/abs/2312.10029>)
- [048](../references/001-100.zh-CN.md#ref-048) · [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>)
- [062](../references/001-100.zh-CN.md#ref-062) · [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>)
- 063 · [超越特征归因的可解释性：使用概念激活向量进行定量检验（TCAV）](../references/001-100.zh-CN.md#ref-063)
- [150](../references/101-200.zh-CN.md#ref-150) · [自监督序列模型所学世界模型中的涌现线性表征](<https://aclanthology.org/2023.blackboxnlp-1.2/>)
- 177 · [迈向单义性：用字典学习分解语言模型](../references/101-200.zh-CN.md#ref-177)
- [194](../references/101-200.zh-CN.md#ref-194) · [解释 GPT：Logit Lens（输出分数透镜）](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>)

</details>

<a id="fig6"></a>

### 图 6 · 事实回忆的因果追踪

<details>
<summary>本节引用（1）</summary>

- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)

</details>

---

[← 基础与组织](02-foundations.zh-CN.md) · [激发与调控 →](04-elicitation.zh-CN.md)
