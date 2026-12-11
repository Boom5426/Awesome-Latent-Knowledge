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

- [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>) · [书目](../references/a-d.zh-CN.md#geiger2025causal)
- [剖析自回归语言模型如何回忆事实关联](../references/a-d.zh-CN.md#geva2023dissecting)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>) · [书目](../references/i-m.zh-CN.md#elazar2021consistency)
- [面向机制可解释性的自动回路发现](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#conmy2023towards)
- [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>) · [书目](../references/s-z.zh-CN.md#alain2016understanding)

</details>

<a id="sec-3-1"></a>

## 3.1 · 比较不同访问条件下的模型行为

改写问题后答案变了，两种问法提供的线索是否同样充分？

<details>
<summary>本节引用（24）</summary>

- [一致性表象之下：探究大语言模型的跨语言知识表征共享](../references/a-d.zh-CN.md#ifergan2025beneath)
- [BERT：面向语言理解的深层双向 Transformer 预训练](../references/a-d.zh-CN.md#devlin2019bert)
- [思维链提示能引出大语言模型的推理能力](../references/a-d.zh-CN.md#wei2022chain)
- [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>) · [书目](../references/a-d.zh-CN.md#shi2026correct)
- [统一多模态模型中的理解能否指导生成？从分析到未来方向](../references/a-d.zh-CN.md#niu2026does)
- [评估并调控多模态大语言模型的模态偏好](<https://proceedings.mlr.press/v306/zhang26ed.html>) · [书目](../references/e-h.zh-CN.md#chen2025modality)
- [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>) · [书目](../references/e-h.zh-CN.md#jiang2020can)
- [不同类型的填充词元如何影响大语言模型推理？](<https://github.com/andreach3n/filler-token-facts>) · [书目](../references/e-h.zh-CN.md#wuchen2026filler)
- [多语言模型如何记忆？探究多语言事实回忆机制](<https://arxiv.org/abs/2410.14387>) · [书目](../references/e-h.zh-CN.md#fierro2024multilingual)
- [大语言模型的知识边界：综述](<https://aclanthology.org/2025.acl-long.256/>) · [书目](../references/i-m.zh-CN.md#li2025knowledge)
- [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>) · [书目](../references/i-m.zh-CN.md#petroni2019language)
- [语言表征投影：能否在多语言模型中跨语言迁移事实知识？](../references/i-m.zh-CN.md#xu2023language)
- [大语言模型是零样本推理器](../references/i-m.zh-CN.md#kojima2022large)
- [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/i-m.zh-CN.md#orgad2025llms)
- [MC-MKE：强调模态一致性的细粒度多模态知识编辑基准](../references/i-m.zh-CN.md#zhang2025mc)
- [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>) · [书目](../references/i-m.zh-CN.md#elazar2021consistency)
- [穿越迷宫：思维链推理的进展、前沿与未来综述](../references/n-r.zh-CN.md#chu2024navigate)
- [大语言模型的部分推理过程在思维链中不可见](<https://arxiv.org/abs/2607.22925>) · [书目](../references/n-r.zh-CN.md#baherwani2026invisible)
- [预训练、提示与预测：自然语言处理提示方法的系统综述](../references/n-r.zh-CN.md#liu2023pre)
- [读懂点号之间的计算：解码跨填充词元的隐藏计算](<https://arxiv.org/abs/2607.03502>) · [书目](../references/n-r.zh-CN.md#brauer2026reading)
- [RS-Reasoning：通过简洁的先推理后回答策略缓解遥感图像理解中的过度思考](../references/n-r.zh-CN.md#xu2026rs)
- [提升推理能力时，最优地扩展大语言模型的测试时计算量可能比增加参数更有效](../references/s-z.zh-CN.md#snell2025compute)
- [用简单的事实性探针检测长篇自然语言生成中的幻觉](<https://aclanthology.org/2025.findings-emnlp.880/>) · [书目](../references/s-z.zh-CN.md#han2025simple)
- [大语言模型的内部状态知道它何时在说谎](../references/s-z.zh-CN.md#azaria2023internal)

</details>

<a id="sec-3-2"></a>

## 3.2 · 探测内部表征编码的概念

在未见样本上，探针能读出正确城市，还是只能判断模型报错了城市？

<details>
<summary>本节引用（37）</summary>

- [Activation Oracles：训练并评估大语言模型作为通用激活解释器的能力](<https://arxiv.org/abs/2512.15674>) · [书目](../references/a-d.zh-CN.md#karvonen2026oracle)
- [遗忘式探测：通过遗忘式反事实解释模型行为](../references/a-d.zh-CN.md#elazar2021amnesic)
- [在嵌入空间中分析 Transformer](../references/a-d.zh-CN.md#dar2023analyzing)
- [AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>) · [书目](../references/a-d.zh-CN.md#wu2025axbench)
- [BERT 重新发现了经典的自然语言处理流程](../references/a-d.zh-CN.md#tenney2019bert)
- [无监督发现大语言模型知识面临的挑战](<https://arxiv.org/abs/2312.10029>) · [书目](../references/a-d.zh-CN.md#farquhar2023challenges)
- [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>) · [书目](../references/a-d.zh-CN.md#liao2026decodable)
- [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>) · [书目](../references/a-d.zh-CN.md#hewitt2019designing)
- [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>) · [书目](../references/a-d.zh-CN.md#burns2022discovering)
- [稀疏自编码器能识别语言模型中的推理特征吗？](<https://arxiv.org/abs/2601.05679>) · [书目](../references/a-d.zh-CN.md#ma2026saereason)
- [利用预训练 Transformer 对面向查询的生成式文本摘要进行领域适应](../references/a-d.zh-CN.md#laskar2022domain)
- [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>) · [书目](../references/e-h.zh-CN.md#mallen2023eliciting)
- [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>) · [书目](../references/e-h.zh-CN.md#belrose2023eliciting)
- [在草堆里寻找神经元：稀疏探针案例研究](<https://openreview.net/forum?id=JYs1R9IMJr>) · [书目](../references/e-h.zh-CN.md#gurnee2023finding)
- [Gemma 2：在实用的参数规模下改进开放语言模型](<https://arxiv.org/abs/2408.00118>) · [书目](../references/e-h.zh-CN.md#team2024gemma)
- [Gemma Scope：开放覆盖 Gemma 2 各层的稀疏自编码器](../references/e-h.zh-CN.md#lieberum2024gemma)
- [用信息论探针研究语言结构](../references/i-m.zh-CN.md#pimentel2020information)
- [基于最小描述长度的信息论探测](<https://aclanthology.org/2020.emnlp-main.14/>) · [书目](../references/i-m.zh-CN.md#voita2020information)
- [超越特征归因的可解释性：使用概念激活向量进行定量检验（TCAV）](../references/i-m.zh-CN.md#kim2018tcav)
- [解释 GPT：Logit Lens（输出分数透镜）](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>) · [书目](../references/i-m.zh-CN.md#nostalgebraist2020logitlens)
- [语言模型能够表征空间与时间](<https://arxiv.org/abs/2310.02207>) · [书目](../references/i-m.zh-CN.md#gurnee2024language)
- [Transformer 语言模型中关系解码的线性特性](../references/i-m.zh-CN.md#hernandez2024linearity)
- [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/i-m.zh-CN.md#orgad2025llms)
- [网络剖析：量化深度视觉表征的可解释性](../references/n-r.zh-CN.md#bau2017dissection)
- [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>) · [书目](../references/n-r.zh-CN.md#ghandeharioun2024patchscopes)
- [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/n-r.zh-CN.md#ravichander2021probing)
- [规模化探索单义性：从 Claude 3 Sonnet 中提取可解释特征](<https://arxiv.org/abs/2605.29358>) · [书目](../references/s-z.zh-CN.md#templeton2026scaling)
- [用简单的事实性探针检测长篇自然语言生成中的幻觉](<https://aclanthology.org/2025.findings-emnlp.880/>) · [书目](../references/s-z.zh-CN.md#han2025simple)
- [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#huben2024sparse)
- [真值的几何结构：大语言模型对真假陈述数据的表征中涌现的线性结构](<https://arxiv.org/abs/2310.06824>) · [书目](../references/s-z.zh-CN.md#marks2023geometry)
- [大语言模型的内部状态知道它何时在说谎](../references/s-z.zh-CN.md#azaria2023internal)
- [线性表征假说与大语言模型的几何结构](<https://arxiv.org/abs/2311.03658>) · [书目](../references/s-z.zh-CN.md#park2023linear)
- [真相藏在（生成的词元）中间某处](<https://arxiv.org/abs/2605.09969>) · [书目](../references/s-z.zh-CN.md#lksurvey1x20)
- [表征叠加的简化模型](<https://arxiv.org/abs/2209.10652>) · [书目](../references/s-z.zh-CN.md#elhage2022toy)
- [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>) · [书目](../references/s-z.zh-CN.md#alain2016understanding)
- [你的 logits 知道什么？（答案可能出乎意料！）](<https://arxiv.org/abs/2604.09885>) · [书目](../references/s-z.zh-CN.md#lksurvey1x6)
- [单个向量究竟能装下什么？探测句子嵌入中的语言属性](<https://aclanthology.org/P18-1198/>) · [书目](../references/s-z.zh-CN.md#conneau2018cramsinglevectorprobing)

</details>

<a id="sec-3-3"></a>

## 3.3 · 解释参数与组件的功能

一个组件的作用只针对某项事实关联，还是会普遍抬高一类相关答案的分数？

<details>
<summary>本节引用（27）</summary>

- [Transformer 回路的数学框架](../references/a-d.zh-CN.md#elhage2021mathematical)
- [在嵌入空间中分析 Transformer](../references/a-d.zh-CN.md#dar2023analyzing)
- [深度网络的公理化归因](../references/a-d.zh-CN.md#sundararajan2017axiomatic)
- [用于解释神经自然语言处理模型的因果中介分析：以性别偏见为例](<https://arxiv.org/abs/2004.12265>) · [书目](../references/a-d.zh-CN.md#vig2020causal)
- [刻画语言模型的事实回忆机制](../references/a-d.zh-CN.md#yu2023factualrecall)
- [剖析自回归语言模型如何回忆事实关联](../references/a-d.zh-CN.md#geva2023dissecting)
- [定位能够指导编辑吗？语言模型中基于因果关系的定位与知识编辑之间的意外差异](../references/a-d.zh-CN.md#hase2023does)
- [DV-Lens：揭示语言模型参数的功能组织](<https://arxiv.org/abs/2610.04489>) · [书目](../references/a-d.zh-CN.md#cui2026dv)
- [编辑语言模型中的事实性知识](../references/e-h.zh-CN.md#de2021editing)
- [大规模快速模型编辑](<https://arxiv.org/abs/2110.11309>) · [书目](../references/e-h.zh-CN.md#mitchell2021fast)
- [寻找基于预训练 Transformer 的语言模型中的技能神经元](../references/e-h.zh-CN.md#wang2022finding)
- [GPT-J-6B：一个拥有 60 亿参数的自回归语言模型](<https://github.com/kingoflolz/mesh-transformer-jax>) · [书目](../references/e-h.zh-CN.md#wang2022gpt)
- [H-Neurons：论大语言模型中幻觉相关神经元的存在、影响与起源](<https://arxiv.org/abs/2512.01797>) · [书目](../references/e-h.zh-CN.md#gao2025h)
- [上下文学习与归纳头](<https://arxiv.org/abs/2209.11895>) · [书目](../references/i-m.zh-CN.md#olsson2022context)
- [预训练 Transformer 中的知识神经元](<https://aclanthology.org/2022.acl-long.581/>) · [书目](../references/i-m.zh-CN.md#dai2022knowledge)
- [标签词是锚点：从信息流角度理解上下文学习](../references/i-m.zh-CN.md#wang2023label)
- [语言特异性神经元：大语言模型多语言能力的关键](../references/i-m.zh-CN.md#tang2024language)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>) · [书目](../references/i-m.zh-CN.md#meng2022mass)
- [论大语言模型中的关系特异性神经元](../references/n-r.zh-CN.md#liu2025relation)
- [RAVEL：评估可解释性方法解耦语言模型表征的能力](../references/n-r.zh-CN.md#huang-etal-2024-ravel)
- [回归神经元基底以理解模型（第一部分）：回应三项质疑](<https://alignment.anthropic.com/2026/neuron-basis-theory/>) · [书目](../references/n-r.zh-CN.md#shone2026neuron)
- [Llama 3 模型家族](<https://arxiv.org/abs/2407.21783>) · [书目](../references/s-z.zh-CN.md#grattafiori2024llama)
- [Transformer 权重矩阵的奇异值分解具有很强的可解释性](../references/s-z.zh-CN.md#millidge2022singular)
- [识别并干预大语言模型中的安全关键参数](../references/s-z.zh-CN.md#qi2026towards)
- [理解安全对齐：来自安全神经元的机制视角](../references/s-z.zh-CN.md#chen2026towards)
- [Transformer 的前馈层是键值记忆](<https://aclanthology.org/2021.emnlp-main.446/>) · [书目](../references/s-z.zh-CN.md#geva2021transformer)

</details>

<a id="sec-3-4"></a>

## 3.4 · 追踪跨层信息流

一条信号经由哪些层传到输出，其他路径也能传递它吗？

<details>
<summary>本节引用（32）</summary>

- [Transformer 回路的数学框架](../references/a-d.zh-CN.md#elhage2021mathematical)
- [利用因果中介分析从机制上解释语言模型的算术推理](../references/a-d.zh-CN.md#stolfo2023mechanistic)
- [每种语言都重要：论大语言模型的多语言安全性](../references/a-d.zh-CN.md#wang2024all)
- [归因修补优于自动回路发现](../references/a-d.zh-CN.md#syed2024attribution)
- [一致性表象之下：探究大语言模型的跨语言知识表征共享](../references/a-d.zh-CN.md#ifergan2025beneath)
- [Transformer 语言模型中回路组件的跨任务复用](../references/a-d.zh-CN.md#merullo2024circuit)
- [回路追踪：揭示语言模型中的计算图](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>) · [书目](../references/a-d.zh-CN.md#ameisen2025tracing)
- [解耦大语言模型中的数学推理：对内部机制的方法论研究](../references/a-d.zh-CN.md#baeumel2025disentangling)
- [剖析自回归语言模型如何回忆事实关联](../references/a-d.zh-CN.md#geva2023dissecting)
- [Llama 是用英语工作的吗？论多语言 Transformer 的潜在语言](../references/a-d.zh-CN.md#wendler2024llamas)
- [探索语言模型的自我修复](<https://arxiv.org/abs/2402.15390>) · [书目](../references/e-h.zh-CN.md#rushing2024explorations)
- [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>) · [书目](../references/e-h.zh-CN.md#geiger2024das)
- [多语言模型如何记忆？探究多语言事实回忆机制](<https://arxiv.org/abs/2410.14387>) · [书目](../references/e-h.zh-CN.md#fierro2024multilingual)
- [GPT-2 如何判断“大于”？解释预训练语言模型的数学能力](../references/e-h.zh-CN.md#hanna2023does)
- [真实模型中的可解释性：GPT-2 Small 识别间接宾语的回路](<https://arxiv.org/abs/2211.00593>) · [书目](../references/i-m.zh-CN.md#wang2022interpretability)
- [预训练 Transformer 中的知识回路](../references/i-m.zh-CN.md#yao2024knowledgecircuits)
- [语言模型是无监督多任务学习器](../references/i-m.zh-CN.md#radford2019language)
- [MIB：机制可解释性基准](<https://proceedings.mlr.press/v267/mueller25a.html>) · [书目](../references/i-m.zh-CN.md#mueller2025mib)
- [没有单一的神经元故障点：以分布式安全对齐应对白盒攻击](<https://arxiv.org/abs/2608.01414>) · [书目](../references/n-r.zh-CN.md#xie2026no)
- [论一个大语言模型的“生物学”](<https://transformer-circuits.pub/2025/attribution-graphs/biology.html>) · [书目](../references/n-r.zh-CN.md#lindsey2025biology)
- [语言模型中的推理回路：三段论推理的机制解释](../references/n-r.zh-CN.md#kim2025reasoning)
- [区分语言与思维：激活修补揭示 Transformer 中语言无关的概念表征](../references/s-z.zh-CN.md#dumas2025separating)
- [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#huben2024sparse)
- [用于跨层特征分析和模型差异比较的稀疏交叉编码器](<https://transformer-circuits.pub/2024/crosscoders/index.html>) · [书目](../references/s-z.zh-CN.md#lindsey2024crosscoders)
- [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#marks2025sparse)
- [九头蛇效应：语言模型计算中涌现的自我修复](<https://arxiv.org/abs/2307.15771>) · [书目](../references/s-z.zh-CN.md#mcgrath2023hydra)
- [面向机制可解释性的自动回路发现](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#conmy2023towards)
- [迈向可解释的序列续写：分析大语言模型中的共享回路](../references/s-z.zh-CN.md#lan2024towards)
- [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>) · [书目](../references/s-z.zh-CN.md#shi2026tracerouter)
- [转码器能发现大语言模型中可解释的特征回路](../references/s-z.zh-CN.md#dunefsky2024transcoders)
- [谁在架起安全之桥？识别并定向干预跨语言共享的安全通路](<https://arxiv.org/abs/2608.09095>) · [书目](../references/s-z.zh-CN.md#miao2026bridges)
- [谁在传递安全能力？识别并定向干预跨语言共享的安全神经元](<https://arxiv.org/abs/2602.01283>) · [书目](../references/s-z.zh-CN.md#zhang2026transfers)

</details>

<a id="sec-3-5"></a>

## 3.5 · 检验因果作用与解释的忠实性

在新样本上，提出的机制能否预测移除、恢复或替换内部状态会怎样改变答案？

<details>
<summary>本节引用（30）</summary>

- [遗忘式探测：通过遗忘式反事实解释模型行为](../references/a-d.zh-CN.md#elazar2021amnesic)
- [分析引导向量的安全隐患](../references/a-d.zh-CN.md#li2026analysing)
- [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>) · [书目](../references/a-d.zh-CN.md#geiger2025causal)
- [统计学中的因果推断概览](<https://doi.org/10.1214/09-ss057>) · [书目](../references/a-d.zh-CN.md#pearl2009causal)
- [用于解释神经自然语言处理模型的因果中介分析：以性别偏见为例](<https://arxiv.org/abs/2004.12265>) · [书目](../references/a-d.zh-CN.md#vig2020causal)
- [回路追踪：揭示语言模型中的计算图](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>) · [书目](../references/a-d.zh-CN.md#ameisen2025tracing)
- [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>) · [书目](../references/a-d.zh-CN.md#shi2026correct)
- [定位能够指导编辑吗？语言模型中基于因果关系的定位与知识编辑之间的意外差异](../references/a-d.zh-CN.md#hase2023does)
- [编辑语言模型中的事实性知识](../references/e-h.zh-CN.md#de2021editing)
- [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>) · [书目](../references/e-h.zh-CN.md#li2022emergent)
- [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>) · [书目](../references/e-h.zh-CN.md#geiger2024das)
- [用假设检验审视大语言模型的回路假说](../references/e-h.zh-CN.md#shi2024hypothesis)
- [推理时干预：引出语言模型的真实答案](../references/i-m.zh-CN.md#li2023inference)
- [真实模型中的可解释性：GPT-2 Small 识别间接宾语的回路](<https://arxiv.org/abs/2211.00593>) · [书目](../references/i-m.zh-CN.md#wang2022interpretability)
- [这是你在寻找的子空间吗？子空间激活修补中的可解释性错觉](../references/i-m.zh-CN.md#makelov2024subspace)
- [语言模型并非总会说出其所想：思维链提示中不忠实的解释](../references/i-m.zh-CN.md#turpin2023language)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [使事情发生：因果解释理论](../references/i-m.zh-CN.md#woodward2003making)
- [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>) · [书目](../references/i-m.zh-CN.md#meng2022mass)
- [论一个大语言模型的“生物学”](<https://transformer-circuits.pub/2025/attribution-graphs/biology.html>) · [书目](../references/n-r.zh-CN.md#lindsey2025biology)
- [RAVEL：评估可解释性方法解耦语言模型表征的能力](../references/n-r.zh-CN.md#huang-etal-2024-ravel)
- [语言模型的拒答行为由单一方向介导](../references/n-r.zh-CN.md#arditi2024refusal)
- [区分语言与思维：激活修补揭示 Transformer 中语言无关的概念表征](../references/s-z.zh-CN.md#dumas2025separating)
- [通过激活工程引导语言模型](<https://arxiv.org/abs/2308.10248>) · [书目](../references/s-z.zh-CN.md#turner2023steering)
- [通过对比式激活加法引导 Llama 2](../references/s-z.zh-CN.md#rimsky2024steering)
- [当引导偏离方向：语言模型引导的可靠性挑战](../references/s-z.zh-CN.md#da2025steering)
- [面向机制可解释性的自动回路发现](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#conmy2023towards)
- [探索语言模型激活修补的最佳实践：指标与方法](../references/s-z.zh-CN.md#zhang2024patching)
- [Transformer 回路评估指标缺乏稳健性](../references/s-z.zh-CN.md#miller2024transformer)
- [可用语言表达的表征在语言模型中构成全局工作空间](<https://arxiv.org/abs/2607.15495>) · [书目](../references/s-z.zh-CN.md#gurnee2026verbalizable)

</details>

## 论文中的图表

<a id="fig4"></a>

### 图 4 · 知识的发现与验证

<details>
<summary>本节引用（4）</summary>

- [归因修补优于自动回路发现](../references/a-d.zh-CN.md#syed2024attribution)
- [回路追踪：揭示语言模型中的计算图](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>) · [书目](../references/a-d.zh-CN.md#ameisen2025tracing)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>) · [书目](../references/s-z.zh-CN.md#alain2016understanding)

</details>

<a id="table4"></a>

### 表 4 · 行为与表征层面的检验

<details>
<summary>本节引用（36）</summary>

- [Activation Oracles：训练并评估大语言模型作为通用激活解释器的能力](<https://arxiv.org/abs/2512.15674>) · [书目](../references/a-d.zh-CN.md#karvonen2026oracle)
- [每种语言都重要：论大语言模型的多语言安全性](../references/a-d.zh-CN.md#wang2024all)
- [AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>) · [书目](../references/a-d.zh-CN.md#wu2025axbench)
- [BERT 重新发现了经典的自然语言处理流程](../references/a-d.zh-CN.md#tenney2019bert)
- [思维链提示能引出大语言模型的推理能力](../references/a-d.zh-CN.md#wei2022chain)
- [无监督发现大语言模型知识面临的挑战](<https://arxiv.org/abs/2312.10029>) · [书目](../references/a-d.zh-CN.md#farquhar2023challenges)
- [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>) · [书目](../references/a-d.zh-CN.md#liao2026decodable)
- [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>) · [书目](../references/a-d.zh-CN.md#hewitt2019designing)
- [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>) · [书目](../references/a-d.zh-CN.md#burns2022discovering)
- [稀疏自编码器能识别语言模型中的推理特征吗？](<https://arxiv.org/abs/2601.05679>) · [书目](../references/a-d.zh-CN.md#ma2026saereason)
- [统一多模态模型中的理解能否指导生成？从分析到未来方向](../references/a-d.zh-CN.md#niu2026does)
- [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>) · [书目](../references/e-h.zh-CN.md#mallen2023eliciting)
- [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>) · [书目](../references/e-h.zh-CN.md#belrose2023eliciting)
- [在草堆里寻找神经元：稀疏探针案例研究](<https://openreview.net/forum?id=JYs1R9IMJr>) · [书目](../references/e-h.zh-CN.md#gurnee2023finding)
- [Gemma Scope：开放覆盖 Gemma 2 各层的稀疏自编码器](../references/e-h.zh-CN.md#lieberum2024gemma)
- [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>) · [书目](../references/e-h.zh-CN.md#jiang2020can)
- [多语言模型如何记忆？探究多语言事实回忆机制](<https://arxiv.org/abs/2410.14387>) · [书目](../references/e-h.zh-CN.md#fierro2024multilingual)
- [基于最小描述长度的信息论探测](<https://aclanthology.org/2020.emnlp-main.14/>) · [书目](../references/i-m.zh-CN.md#voita2020information)
- [超越特征归因的可解释性：使用概念激活向量进行定量检验（TCAV）](../references/i-m.zh-CN.md#kim2018tcav)
- [解释 GPT：Logit Lens（输出分数透镜）](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>) · [书目](../references/i-m.zh-CN.md#nostalgebraist2020logitlens)
- [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>) · [书目](../references/i-m.zh-CN.md#petroni2019language)
- [语言模型并非总会说出其所想：思维链提示中不忠实的解释](../references/i-m.zh-CN.md#turpin2023language)
- [语言模型能够表征空间与时间](<https://arxiv.org/abs/2310.02207>) · [书目](../references/i-m.zh-CN.md#gurnee2024language)
- [大语言模型是零样本推理器](../references/i-m.zh-CN.md#kojima2022large)
- [Transformer 语言模型中关系解码的线性特性](../references/i-m.zh-CN.md#hernandez2024linearity)
- [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/i-m.zh-CN.md#orgad2025llms)
- [网络剖析：量化深度视觉表征的可解释性](../references/n-r.zh-CN.md#bau2017dissection)
- [大语言模型的部分推理过程在思维链中不可见](<https://arxiv.org/abs/2607.22925>) · [书目](../references/n-r.zh-CN.md#baherwani2026invisible)
- [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>) · [书目](../references/n-r.zh-CN.md#ghandeharioun2024patchscopes)
- [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#huben2024sparse)
- [真值的几何结构：大语言模型对真假陈述数据的表征中涌现的线性结构](<https://arxiv.org/abs/2310.06824>) · [书目](../references/s-z.zh-CN.md#marks2023geometry)
- [大语言模型的内部状态知道它何时在说谎](../references/s-z.zh-CN.md#azaria2023internal)
- [线性表征假说与大语言模型的几何结构](<https://arxiv.org/abs/2311.03658>) · [书目](../references/s-z.zh-CN.md#park2023linear)
- [真相藏在（生成的词元）中间某处](<https://arxiv.org/abs/2605.09969>) · [书目](../references/s-z.zh-CN.md#lksurvey1x20)
- [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>) · [书目](../references/s-z.zh-CN.md#alain2016understanding)
- [你的 logits 知道什么？（答案可能出乎意料！）](<https://arxiv.org/abs/2604.09885>) · [书目](../references/s-z.zh-CN.md#lksurvey1x6)

</details>

<a id="table5"></a>

### 表 5 · 组件与回路层面的检验

<details>
<summary>本节引用（35）</summary>

- [利用因果中介分析从机制上解释语言模型的算术推理](../references/a-d.zh-CN.md#stolfo2023mechanistic)
- [遗忘式探测：通过遗忘式反事实解释模型行为](../references/a-d.zh-CN.md#elazar2021amnesic)
- [在嵌入空间中分析 Transformer](../references/a-d.zh-CN.md#dar2023analyzing)
- [归因修补优于自动回路发现](../references/a-d.zh-CN.md#syed2024attribution)
- [用于解释神经自然语言处理模型的因果中介分析：以性别偏见为例](<https://arxiv.org/abs/2004.12265>) · [书目](../references/a-d.zh-CN.md#vig2020causal)
- [回路追踪：揭示语言模型中的计算图](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>) · [书目](../references/a-d.zh-CN.md#ameisen2025tracing)
- [剖析自回归语言模型如何回忆事实关联](../references/a-d.zh-CN.md#geva2023dissecting)
- [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>) · [书目](../references/a-d.zh-CN.md#shi2026correct)
- [定位能够指导编辑吗？语言模型中基于因果关系的定位与知识编辑之间的意外差异](../references/a-d.zh-CN.md#hase2023does)
- [DV-Lens：揭示语言模型参数的功能组织](<https://arxiv.org/abs/2610.04489>) · [书目](../references/a-d.zh-CN.md#cui2026dv)
- [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>) · [书目](../references/e-h.zh-CN.md#li2022emergent)
- [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>) · [书目](../references/e-h.zh-CN.md#geiger2024das)
- [GPT-2 如何判断“大于”？解释预训练语言模型的数学能力](../references/e-h.zh-CN.md#hanna2023does)
- [上下文学习与归纳头](<https://arxiv.org/abs/2209.11895>) · [书目](../references/i-m.zh-CN.md#olsson2022context)
- [推理时干预：引出语言模型的真实答案](../references/i-m.zh-CN.md#li2023inference)
- [真实模型中的可解释性：GPT-2 Small 识别间接宾语的回路](<https://arxiv.org/abs/2211.00593>) · [书目](../references/i-m.zh-CN.md#wang2022interpretability)
- [这是你在寻找的子空间吗？子空间激活修补中的可解释性错觉](../references/i-m.zh-CN.md#makelov2024subspace)
- [预训练 Transformer 中的知识回路](../references/i-m.zh-CN.md#yao2024knowledgecircuits)
- [预训练 Transformer 中的知识神经元](<https://aclanthology.org/2022.acl-long.581/>) · [书目](../references/i-m.zh-CN.md#dai2022knowledge)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [机制性数据归因：追溯大语言模型可解释单元的训练来源](<https://arxiv.org/abs/2601.21996>) · [书目](../references/i-m.zh-CN.md#lksurvey1x23)
- [论一个大语言模型的“生物学”](<https://transformer-circuits.pub/2025/attribution-graphs/biology.html>) · [书目](../references/n-r.zh-CN.md#lindsey2025biology)
- [RAVEL：评估可解释性方法解耦语言模型表征的能力](../references/n-r.zh-CN.md#huang-etal-2024-ravel)
- [读懂点号之间的计算：解码跨填充词元的隐藏计算](<https://arxiv.org/abs/2607.03502>) · [书目](../references/n-r.zh-CN.md#brauer2026reading)
- [语言模型的拒答行为由单一方向介导](../references/n-r.zh-CN.md#arditi2024refusal)
- [用于跨层特征分析和模型差异比较的稀疏交叉编码器](<https://transformer-circuits.pub/2024/crosscoders/index.html>) · [书目](../references/s-z.zh-CN.md#lindsey2024crosscoders)
- [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#marks2025sparse)
- [Transformer 权重矩阵的奇异值分解具有很强的可解释性](../references/s-z.zh-CN.md#millidge2022singular)
- [面向机制可解释性的自动回路发现](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#conmy2023towards)
- [探索语言模型激活修补的最佳实践：指标与方法](../references/s-z.zh-CN.md#zhang2024patching)
- [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>) · [书目](../references/s-z.zh-CN.md#shi2026tracerouter)
- [转码器能发现大语言模型中可解释的特征回路](../references/s-z.zh-CN.md#dunefsky2024transcoders)
- [Transformer 的前馈层是键值记忆](<https://aclanthology.org/2021.emnlp-main.446/>) · [书目](../references/s-z.zh-CN.md#geva2021transformer)
- [可用语言表达的表征在语言模型中构成全局工作空间](<https://arxiv.org/abs/2607.15495>) · [书目](../references/s-z.zh-CN.md#gurnee2026verbalizable)
- [谁在架起安全之桥？识别并定向干预跨语言共享的安全通路](<https://arxiv.org/abs/2608.09095>) · [书目](../references/s-z.zh-CN.md#miao2026bridges)

</details>

<a id="fig5"></a>

### 图 5 · 表征中编码的概念

<details>
<summary>本节引用（8）</summary>

- [无监督发现大语言模型知识面临的挑战](<https://arxiv.org/abs/2312.10029>) · [书目](../references/a-d.zh-CN.md#farquhar2023challenges)
- [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>) · [书目](../references/a-d.zh-CN.md#burns2022discovering)
- [自监督序列模型所学世界模型中的涌现线性表征](<https://aclanthology.org/2023.blackboxnlp-1.2/>) · [书目](../references/e-h.zh-CN.md#nanda-etal-2023-emergent)
- [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>) · [书目](../references/e-h.zh-CN.md#li2022emergent)
- [超越特征归因的可解释性：使用概念激活向量进行定量检验（TCAV）](../references/i-m.zh-CN.md#kim2018tcav)
- [解释 GPT：Logit Lens（输出分数透镜）](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>) · [书目](../references/i-m.zh-CN.md#nostalgebraist2020logitlens)
- [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>) · [书目](../references/n-r.zh-CN.md#ghandeharioun2024patchscopes)
- [迈向单义性：用字典学习分解语言模型](../references/s-z.zh-CN.md#bricken2023towards)

</details>

<a id="fig6"></a>

### 图 6 · 事实回忆的因果追踪

<details>
<summary>本节引用（1）</summary>

- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)

</details>

---

[← 基础与组织](02-foundations.zh-CN.md) · [激发与调控 →](04-elicitation.zh-CN.md)
