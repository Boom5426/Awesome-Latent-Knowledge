[综述首页](../README.zh-CN.md) · [参考文献](../references/README.zh-CN.md)　|　[English](02-foundations.md) · **简体中文**

# 2. 潜在知识的基础与组织方式

一个事实可以说得很清楚，某个模型却未必能顺利回忆；一项技能可能难以描述，执行动作时却能表现出来。本章先界定任务与访问条件，再追问知识怎样形成、包含哪些内容，以及可能由哪些内部结构承载。

[九项实验及其证据边界](evidence.zh-CN.md)

## 本章小节

- [2.1 · 潜在知识的定义与访问条件](#sec-2-1)
- [2.2 · 潜在知识与相近概念的辨析](#sec-2-2)
- [2.3 · 追溯知识的形成与演化](#sec-2-3)
- [2.4 · 按内容区分知识类型](#sec-2-4)
- [2.5 · 刻画知识载体及其组织方式](#sec-2-5)
- [2.6 · 从四个维度比较不同研究](#sec-2-6)

## 代表研究

**[我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)** · [§2.1](#sec-2-1)  
同一个冻结模型换用不同提示，能够回忆出的事实也会变化。要判断增益是否来自更容易回忆，先要比较各提示提供的线索。

**[蒸馏神经网络中的知识](<https://arxiv.org/abs/1503.02531>)** · [§2.2](#sec-2-2)  
教师模型输出的软概率分布表明，它认为哪些备选类别彼此相似。这就是知识蒸馏中“暗知识”的具体含义。

**[基于视频的潜在动作预训练](<https://arxiv.org/abs/2410.11758>)** · [§2.4](#sec-2-4)  
无标注视频提供了状态变化的规律，带标签的机器人示教则将学到的动作编码对应到机器人可执行的动作。

<a id="sec-2"></a>

## 本章引言

<details>
<summary>本节引用（2）</summary>

- [001](../references/001-100.zh-CN.md#ref-001) · [学习与表现：一项整合性综述](<https://doi.org/10.1177/1745691615569000>)
- [017](../references/001-100.zh-CN.md#ref-017) · [大语言模型的知识边界：综述](<https://aclanthology.org/2025.acl-long.256/>)

</details>

<a id="sec-2-1"></a>

## 2.1 · 潜在知识的定义与访问条件

模型在什么访问条件下才能表达它此前已经学到的内容？

<details>
<summary>本节引用（19）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [003](../references/001-100.zh-CN.md#ref-003) · [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>)
- [004](../references/001-100.zh-CN.md#ref-004) · [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>)
- [010](../references/001-100.zh-CN.md#ref-010) · [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [024](../references/001-100.zh-CN.md#ref-024) · [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>)
- [026](../references/001-100.zh-CN.md#ref-026) · [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)
- [059](../references/001-100.zh-CN.md#ref-059) · [基于最小描述长度的信息论探测](<https://aclanthology.org/2020.emnlp-main.14/>)
- [109](../references/101-200.zh-CN.md#ref-109) · [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>)
- 124 · [预训练中的程序性知识驱动大语言模型推理](../references/101-200.zh-CN.md#ref-124)
- 125 · [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/101-200.zh-CN.md#ref-125)
- 126 · [剑桥人工智能手册](../references/101-200.zh-CN.md#ref-126)
- 127 · [在自然语言理解程序中用过程表示数据](../references/101-200.zh-CN.md#ref-127)
- [128](../references/101-200.zh-CN.md#ref-128) · [PaLM 2 技术报告](<https://arxiv.org/abs/2305.10403>)
- [129](../references/101-200.zh-CN.md#ref-129) · [Llama 2：开放的基础模型与经过微调的对话模型](<https://arxiv.org/abs/2307.09288>)
- [130](../references/101-200.zh-CN.md#ref-130) · [语言模型的综合评估](<https://arxiv.org/abs/2211.09110>)
- 131 · [预训练、提示与预测：自然语言处理提示方法的系统综述](../references/101-200.zh-CN.md#ref-131)
- 132 · [提升推理能力时，最优地扩展大语言模型的测试时计算量可能比增加参数更有效](../references/101-200.zh-CN.md#ref-132)
- 133 · [用信息论探针研究语言结构](../references/101-200.zh-CN.md#ref-133)
- 134 · [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/101-200.zh-CN.md#ref-134)

</details>

<a id="sec-2-2"></a>

## 2.2 · 潜在知识与相近概念的辨析

一项研究关注的是知识存在哪里、如何表达，还是学生模型能从输出中学到什么？

<details>
<summary>本节引用（27）</summary>

- [004](../references/001-100.zh-CN.md#ref-004) · [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>)
- 006 · [默会维度](../references/001-100.zh-CN.md#ref-006)
- [007](../references/001-100.zh-CN.md#ref-007) · [知道如何做与知道某事为真：主席演讲](<https://academic.oup.com/aristotelian/article-abstract/46/1/1/1805552>)
- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [017](../references/001-100.zh-CN.md#ref-017) · [大语言模型的知识边界：综述](<https://aclanthology.org/2025.acl-long.256/>)
- [018](../references/001-100.zh-CN.md#ref-018) · [引出潜在知识：如何判断眼见是否为实](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- [043](../references/001-100.zh-CN.md#ref-043) · [世界模型](<https://arxiv.org/abs/1803.10122>)
- [045](../references/001-100.zh-CN.md#ref-045) · [蒸馏神经网络中的知识](<https://arxiv.org/abs/1503.02531>)
- [046](../references/001-100.zh-CN.md#ref-046) · [训练大语言模型在连续潜在空间中推理](<https://arxiv.org/abs/2412.06769>)
- [048](../references/001-100.zh-CN.md#ref-048) · [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>)
- 135 · [剖析自回归语言模型如何回忆事实关联](../references/101-200.zh-CN.md#ref-135)
- 136 · [神经语言模型对意义的隐式表征](../references/101-200.zh-CN.md#ref-136)
- [137](../references/101-200.zh-CN.md#ref-137) · [TEA 研究群体：默会知识与科学网络](<https://doi.org/10.1177/030631277400400203>)
- 138 · [用生成式人工智能识别、捕捉和复用创意领域的默会知识](../references/101-200.zh-CN.md#ref-138)
- 139 · [GenQuery：用生成模型支持更富表现力的视觉搜索](../references/101-200.zh-CN.md#ref-139)
- 140 · [ClearFairy：通过梳理决策、现场提问与推断决策理由来记录创意工作流程](../references/101-200.zh-CN.md#ref-140)
- 141 · [大语言模型知道什么？作为潜在因果解释结构的默会知识](../references/101-200.zh-CN.md#ref-141)
- 142 · [语言模型并非总会说出其所想：思维链提示中不忠实的解释](../references/101-200.zh-CN.md#ref-142)
- 143 · [深蓝（Deep Blue）](../references/101-200.zh-CN.md#ref-143)
- [144](../references/101-200.zh-CN.md#ref-144) · [Stockfish：开源国际象棋引擎](<https://stockfishchess.org/>)
- 145 · [TinyBERT：面向自然语言理解的 BERT 蒸馏](../references/101-200.zh-CN.md#ref-145)
- 146 · [语言模型通过数据中的隐藏信号传递行为特征](../references/101-200.zh-CN.md#ref-146)
- 147 · [暗知识：机器认知如何颠覆商业和社会](../references/101-200.zh-CN.md#ref-147)
- [148](../references/101-200.zh-CN.md#ref-148) · [阈下学习可以跨越模态](<https://arxiv.org/abs/2611.31870>)
- [149](../references/101-200.zh-CN.md#ref-149) · [经历顿悟的 Transformer 是隐式推理器：从机制上探究泛化的边界](<https://arxiv.org/abs/2405.15071>)
- [150](../references/101-200.zh-CN.md#ref-150) · [自监督序列模型所学世界模型中的涌现线性表征](<https://aclanthology.org/2023.blackboxnlp-1.2/>)
- [151](../references/101-200.zh-CN.md#ref-151) · [利用学得的模型进行规划，掌握 Atari 游戏、围棋、国际象棋和将棋](<https://doi.org/10.1038/s41586-020-03051-4>)

</details>

<a id="sec-2-3"></a>

## 2.3 · 追溯知识的形成与演化

这条信息最早来自预训练、后续更新，还是当前输入？

<details>
<summary>本节引用（27）</summary>

- [031](../references/001-100.zh-CN.md#ref-031) · [从自然语言监督中学习可迁移的视觉模型](<https://arxiv.org/abs/2103.00020>)
- 047 · [利用人类反馈训练语言模型遵循指令](../references/001-100.zh-CN.md#ref-047)
- [048](../references/001-100.zh-CN.md#ref-048) · [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>)
- 049 · [从大语言模型中提取训练数据](../references/001-100.zh-CN.md#ref-049)
- [050](../references/001-100.zh-CN.md#ref-050) · [TOFU：面向大语言模型的虚构信息遗忘任务](<https://arxiv.org/abs/2401.06121>)
- 073 · [思维链提示能引出大语言模型的推理能力](../references/001-100.zh-CN.md#ref-073)
- [089](../references/001-100.zh-CN.md#ref-089) · [微调后的语言模型是零样本学习器](<https://arxiv.org/abs/2109.01652>)
- 090 · [直接偏好优化：你的语言模型其实也是奖励模型](../references/001-100.zh-CN.md#ref-090)
- [091](../references/001-100.zh-CN.md#ref-091) · [LoRA：大语言模型的低秩适配](<https://arxiv.org/abs/2106.09685>)
- [102](../references/101-200.zh-CN.md#ref-102) · [TIES-Merging：消解模型融合时的干扰](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>)
- 124 · [预训练中的程序性知识驱动大语言模型推理](../references/101-200.zh-CN.md#ref-124)
- 132 · [提升推理能力时，最优地扩展大语言模型的测试时计算量可能比增加参数更有效](../references/101-200.zh-CN.md#ref-132)
- [150](../references/101-200.zh-CN.md#ref-150) · [自监督序列模型所学世界模型中的涌现线性表征](<https://aclanthology.org/2023.blackboxnlp-1.2/>)
- [152](../references/101-200.zh-CN.md#ref-152) · [从包括生产环境模型在内的语言模型中规模化提取训练数据](<https://arxiv.org/abs/2311.17035>)
- [153](../references/101-200.zh-CN.md#ref-153) · [语言模型学到什么，又在何时学到？隐式课程假说](<https://arxiv.org/abs/2604.08510>)
- 154 · [采用人类发育阶段的视觉输入分布，可使人工智能视觉更稳健并更多依赖形状](../references/101-200.zh-CN.md#ref-154)
- [155](../references/101-200.zh-CN.md#ref-155) · [ChatGPT 介绍](<https://openai.com/index/chatgpt/>)
- [156](../references/101-200.zh-CN.md#ref-156) · [从机制上理解对齐算法：以 DPO 和毒性为例](<https://arxiv.org/abs/2401.01967>)
- 157 · [大语言模型分别编码有害性和拒答](../references/101-200.zh-CN.md#ref-157)
- 158 · [揭示并应对大语言模型中的伪遗忘](../references/101-200.zh-CN.md#ref-158)
- [159](../references/101-200.zh-CN.md#ref-159) · [机器遗忘不等于删除：探究大语言模型中机器遗忘的可逆性](<https://arxiv.org/abs/2505.16831>)
- 160 · [语言模型的拒答行为由单一方向介导](../references/101-200.zh-CN.md#ref-160)
- [161](../references/101-200.zh-CN.md#ref-161) · [LoRA 学得更少，也忘得更少](<https://arxiv.org/abs/2405.09673>)
- 162 · [FreshLLMs：借助搜索引擎增强，让大语言模型利用最新信息](../references/101-200.zh-CN.md#ref-162)
- [163](../references/101-200.zh-CN.md#ref-163) · [EviCast：通过共享的回答校准预测检索收益](<https://arxiv.org/abs/2611.02387>)
- 164 · [语言模型是少样本学习器](../references/101-200.zh-CN.md#ref-164)
- 165 · [标签词是锚点：从信息流角度理解上下文学习](../references/101-200.zh-CN.md#ref-165)

</details>

<a id="sec-2-4"></a>

## 2.4 · 按内容区分知识类型

模型能辨认一枚棋子属于哪一方，也能在下一步应用改变其归属的规则吗？

<details>
<summary>本节引用（20）</summary>

- [005](../references/001-100.zh-CN.md#ref-005) · [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>)
- 009 · [使事情发生：因果解释理论](../references/001-100.zh-CN.md#ref-009)
- 042 · [利用 AlphaFold 高精度预测蛋白质结构](../references/001-100.zh-CN.md#ref-042)
- [043](../references/001-100.zh-CN.md#ref-043) · [世界模型](<https://arxiv.org/abs/1803.10122>)
- [051](../references/001-100.zh-CN.md#ref-051) · [基于视频的潜在动作预训练](<https://arxiv.org/abs/2410.11758>)
- [052](../references/001-100.zh-CN.md#ref-052) · [大语言模型中的功能向量](<https://arxiv.org/abs/2310.15213>)
- [053](../references/001-100.zh-CN.md#ref-053) · [探测视觉基础模型的三维感知能力](<https://arxiv.org/abs/2404.08636>)
- [054](../references/001-100.zh-CN.md#ref-054) · [宪法式 AI：利用 AI 反馈实现无害性](<https://arxiv.org/abs/2212.08073>)
- [150](../references/101-200.zh-CN.md#ref-150) · [自监督序列模型所学世界模型中的涌现线性表征](<https://aclanthology.org/2023.blackboxnlp-1.2/>)
- [151](../references/101-200.zh-CN.md#ref-151) · [利用学得的模型进行规划，掌握 Atari 游戏、围棋、国际象棋和将棋](<https://doi.org/10.1038/s41586-020-03051-4>)
- 157 · [大语言模型分别编码有害性和拒答](../references/101-200.zh-CN.md#ref-157)
- 160 · [语言模型的拒答行为由单一方向介导](../references/101-200.zh-CN.md#ref-160)
- 166 · [以末层为中心的特征重组：释放 DINOv3 的三维几何知识以估计单目深度](../references/101-200.zh-CN.md#ref-166)
- [167](../references/101-200.zh-CN.md#ref-167) · [超越表面统计：潜在扩散模型中的场景表征](<https://arxiv.org/abs/2306.05720>)
- 168 · [通过深度神经网络与树搜索掌握围棋](../references/101-200.zh-CN.md#ref-168)
- 169 · [无需人类知识即可掌握围棋](../references/101-200.zh-CN.md#ref-169)
- 170 · [通过自我对弈掌握国际象棋、将棋与围棋的通用强化学习算法](../references/101-200.zh-CN.md#ref-170)
- [171](../references/101-200.zh-CN.md#ref-171) · [重新思考示例的作用：什么让上下文学习奏效？](<https://doi.org/10.18653/v1/2022.emnlp-main.759>)
- [172](../references/101-200.zh-CN.md#ref-172) · [LAPT-Scale：通过人类视频上的潜在动作预训练扩展具身策略](<https://arxiv.org/abs/2610.13732>)
- [173](../references/101-200.zh-CN.md#ref-173) · [通过人类反馈强化学习训练有用且无害的助手](<https://arxiv.org/abs/2204.05862>)

</details>

<a id="sec-2-5"></a>

## 2.5 · 刻画知识载体及其组织方式

一个候选特征集中在单个神经元中，还是分布在多个神经元中，又有哪些回路会调用它？

<details>
<summary>本节引用（23）</summary>

- [011](../references/001-100.zh-CN.md#ref-011) · [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>)
- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [016](../references/001-100.zh-CN.md#ref-016) · [大语言模型中的知识机制：综述与展望](<https://aclanthology.org/2024.findings-emnlp.416/>)
- [029](../references/001-100.zh-CN.md#ref-029) · [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>)
- [055](../references/001-100.zh-CN.md#ref-055) · [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [056](../references/001-100.zh-CN.md#ref-056) · [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [057](../references/001-100.zh-CN.md#ref-057) · [表征叠加的简化模型](<https://arxiv.org/abs/2209.10652>)
- [058](../references/001-100.zh-CN.md#ref-058) · [Transformer 的前馈层是键值记忆](<https://aclanthology.org/2021.emnlp-main.446/>)
- [065](../references/001-100.zh-CN.md#ref-065) · [预训练 Transformer 中的知识神经元](<https://aclanthology.org/2022.acl-long.581/>)
- 068 · [转码器能发现大语言模型中可解释的特征回路](../references/001-100.zh-CN.md#ref-068)
- [069](../references/001-100.zh-CN.md#ref-069) · [真实模型中的可解释性：GPT-2 Small 识别间接宾语的回路](<https://arxiv.org/abs/2211.00593>)
- [070](../references/001-100.zh-CN.md#ref-070) · [面向机制可解释性的自动回路发现](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- 093 · [语义枢纽假说：语言模型跨语言和模态共享语义表征](../references/001-100.zh-CN.md#ref-093)
- [122](../references/101-200.zh-CN.md#ref-122) · [SAEBench：评估语言模型可解释性研究中稀疏自编码器的综合基准](<https://arxiv.org/abs/2503.09532>)
- [123](../references/101-200.zh-CN.md#ref-123) · [MIB：机制可解释性基准](<https://proceedings.mlr.press/v267/mueller25a.html>)
- 174 · [这是你在寻找的子空间吗？子空间激活修补中的可解释性错觉](../references/101-200.zh-CN.md#ref-174)
- 175 · [定位能够指导编辑吗？语言模型中基于因果关系的定位与知识编辑之间的意外差异](../references/101-200.zh-CN.md#ref-175)
- 176 · [基于字典学习的 Transformer 可视化：将上下文化嵌入表示为 Transformer 因子的线性叠加](../references/101-200.zh-CN.md#ref-176)
- 177 · [迈向单义性：用字典学习分解语言模型](../references/101-200.zh-CN.md#ref-177)
- 178 · [Transformer 回路的数学框架](../references/101-200.zh-CN.md#ref-178)
- 179 · [探索语言模型激活修补的最佳实践：指标与方法](../references/101-200.zh-CN.md#ref-179)
- 180 · [Llama 是用英语工作的吗？论多语言 Transformer 的潜在语言](../references/101-200.zh-CN.md#ref-180)
- [181](../references/101-200.zh-CN.md#ref-181) · [没有单一的神经元故障点：以分布式安全对齐应对白盒攻击](<https://arxiv.org/abs/2608.01414>)

</details>

<a id="sec-2-6"></a>

## 2.6 · 从四个维度比较不同研究

面对同一项知识主张，各研究考察了什么载体、改变或测量了什么，又得出了什么结论？

<details>
<summary>本节引用（20）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [003](../references/001-100.zh-CN.md#ref-003) · [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>)
- [004](../references/001-100.zh-CN.md#ref-004) · [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>)
- [005](../references/001-100.zh-CN.md#ref-005) · [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>)
- [010](../references/001-100.zh-CN.md#ref-010) · [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [012](../references/001-100.zh-CN.md#ref-012) · [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>)
- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [024](../references/001-100.zh-CN.md#ref-024) · [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>)
- [026](../references/001-100.zh-CN.md#ref-026) · [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)
- [027](../references/001-100.zh-CN.md#ref-027) · [无监督发现大语言模型知识面临的挑战](<https://arxiv.org/abs/2312.10029>)
- [048](../references/001-100.zh-CN.md#ref-048) · [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>)
- [055](../references/001-100.zh-CN.md#ref-055) · [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [059](../references/001-100.zh-CN.md#ref-059) · [基于最小描述长度的信息论探测](<https://aclanthology.org/2020.emnlp-main.14/>)
- [088](../references/001-100.zh-CN.md#ref-088) · [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>)
- 124 · [预训练中的程序性知识驱动大语言模型推理](../references/101-200.zh-CN.md#ref-124)
- 134 · [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/101-200.zh-CN.md#ref-134)
- 175 · [定位能够指导编辑吗？语言模型中基于因果关系的定位与知识编辑之间的意外差异](../references/101-200.zh-CN.md#ref-175)
- 179 · [探索语言模型激活修补的最佳实践：指标与方法](../references/101-200.zh-CN.md#ref-179)
- 182 · [预训练 Transformer 中的知识回路](../references/101-200.zh-CN.md#ref-182)
- 183 · [通过深度上下文化词表征检测形式性思维障碍](../references/101-200.zh-CN.md#ref-183)

</details>

## 论文中的图表

<a id="fig2"></a>

### 图 2 · 研究问题分类

<details>
<summary>本节引用（99）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [003](../references/001-100.zh-CN.md#ref-003) · [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>)
- [004](../references/001-100.zh-CN.md#ref-004) · [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>)
- [005](../references/001-100.zh-CN.md#ref-005) · [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>)
- [011](../references/001-100.zh-CN.md#ref-011) · [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>)
- [012](../references/001-100.zh-CN.md#ref-012) · [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>)
- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [018](../references/001-100.zh-CN.md#ref-018) · [引出潜在知识：如何判断眼见是否为实](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- [025](../references/001-100.zh-CN.md#ref-025) · [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>)
- [026](../references/001-100.zh-CN.md#ref-026) · [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)
- [028](../references/001-100.zh-CN.md#ref-028) · [DoLa：通过对比不同层进行解码，提升大语言模型输出的事实性](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>)
- [029](../references/001-100.zh-CN.md#ref-029) · [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>)
- [032](../references/001-100.zh-CN.md#ref-032) · [用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>)
- [033](../references/001-100.zh-CN.md#ref-033) · [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [035](../references/001-100.zh-CN.md#ref-035) · [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>)
- [036](../references/001-100.zh-CN.md#ref-036) · [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>)
- [037](../references/001-100.zh-CN.md#ref-037) · [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>)
- [038](../references/001-100.zh-CN.md#ref-038) · [评估多模态大语言模型中潜在知识的稳定性](<https://arxiv.org/abs/2611.32566>)
- [040](../references/001-100.zh-CN.md#ref-040) · [DV-Lens：揭示语言模型参数的功能组织](<https://arxiv.org/abs/2610.04489>)
- [044](../references/001-100.zh-CN.md#ref-044) · [ReAct：让语言模型协同进行推理与行动](<https://arxiv.org/abs/2210.03629>)
- [045](../references/001-100.zh-CN.md#ref-045) · [蒸馏神经网络中的知识](<https://arxiv.org/abs/1503.02531>)
- [046](../references/001-100.zh-CN.md#ref-046) · [训练大语言模型在连续潜在空间中推理](<https://arxiv.org/abs/2412.06769>)
- 047 · [利用人类反馈训练语言模型遵循指令](../references/001-100.zh-CN.md#ref-047)
- [048](../references/001-100.zh-CN.md#ref-048) · [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>)
- 049 · [从大语言模型中提取训练数据](../references/001-100.zh-CN.md#ref-049)
- [050](../references/001-100.zh-CN.md#ref-050) · [TOFU：面向大语言模型的虚构信息遗忘任务](<https://arxiv.org/abs/2401.06121>)
- [051](../references/001-100.zh-CN.md#ref-051) · [基于视频的潜在动作预训练](<https://arxiv.org/abs/2410.11758>)
- [052](../references/001-100.zh-CN.md#ref-052) · [大语言模型中的功能向量](<https://arxiv.org/abs/2310.15213>)
- [053](../references/001-100.zh-CN.md#ref-053) · [探测视觉基础模型的三维感知能力](<https://arxiv.org/abs/2404.08636>)
- [054](../references/001-100.zh-CN.md#ref-054) · [宪法式 AI：利用 AI 反馈实现无害性](<https://arxiv.org/abs/2212.08073>)
- [055](../references/001-100.zh-CN.md#ref-055) · [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [056](../references/001-100.zh-CN.md#ref-056) · [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [057](../references/001-100.zh-CN.md#ref-057) · [表征叠加的简化模型](<https://arxiv.org/abs/2209.10652>)
- [058](../references/001-100.zh-CN.md#ref-058) · [Transformer 的前馈层是键值记忆](<https://aclanthology.org/2021.emnlp-main.446/>)
- [059](../references/001-100.zh-CN.md#ref-059) · [基于最小描述长度的信息论探测](<https://aclanthology.org/2020.emnlp-main.14/>)
- [060](../references/001-100.zh-CN.md#ref-060) · [多语言模型如何记忆？探究多语言事实回忆机制](<https://arxiv.org/abs/2410.14387>)
- [061](../references/001-100.zh-CN.md#ref-061) · [大语言模型的部分推理过程在思维链中不可见](<https://arxiv.org/abs/2607.22925>)
- [062](../references/001-100.zh-CN.md#ref-062) · [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>)
- 063 · [超越特征归因的可解释性：使用概念激活向量进行定量检验（TCAV）](../references/001-100.zh-CN.md#ref-063)
- 064 · [Gemma Scope：开放覆盖 Gemma 2 各层的稀疏自编码器](../references/001-100.zh-CN.md#ref-064)
- [065](../references/001-100.zh-CN.md#ref-065) · [预训练 Transformer 中的知识神经元](<https://aclanthology.org/2022.acl-long.581/>)
- [066](../references/001-100.zh-CN.md#ref-066) · [上下文学习与归纳头](<https://arxiv.org/abs/2209.11895>)
- 067 · [深度网络的公理化归因](../references/001-100.zh-CN.md#ref-067)
- 068 · [转码器能发现大语言模型中可解释的特征回路](../references/001-100.zh-CN.md#ref-068)
- [069](../references/001-100.zh-CN.md#ref-069) · [真实模型中的可解释性：GPT-2 Small 识别间接宾语的回路](<https://arxiv.org/abs/2211.00593>)
- [070](../references/001-100.zh-CN.md#ref-070) · [面向机制可解释性的自动回路发现](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- 071 · [归因修补优于自动回路发现](../references/001-100.zh-CN.md#ref-071)
- 072 · [RAVEL：评估可解释性方法解耦语言模型表征的能力](../references/001-100.zh-CN.md#ref-072)
- 073 · [思维链提示能引出大语言模型的推理能力](../references/001-100.zh-CN.md#ref-073)
- 074 · [思维树：利用大语言模型审慎求解问题](../references/001-100.zh-CN.md#ref-074)
- [075](../references/001-100.zh-CN.md#ref-075) · [ContractLens：利用潜在安全知识检测恶意智能合约](<https://arxiv.org/abs/2610.04992>)
- [076](../references/001-100.zh-CN.md#ref-076) · [SUPERB：语音处理通用性能基准](<https://arxiv.org/abs/2105.01051>)
- [077](../references/001-100.zh-CN.md#ref-077) · [V-FIND：揭示视频伪造检测器中编码的内在伪造知识](<https://arxiv.org/abs/2608.03008>)
- [078](../references/001-100.zh-CN.md#ref-078) · [PRAM：通过分部件推理激发潜在多模态知识](<https://arxiv.org/abs/2611.34640>)
- 079 · [LEACE：以闭式解实现完全的线性概念擦除](../references/001-100.zh-CN.md#ref-079)
- [080](../references/001-100.zh-CN.md#ref-080) · [通过激活工程引导语言模型](<https://arxiv.org/abs/2308.10248>)
- 081 · [ReFT：语言模型的表征微调](../references/001-100.zh-CN.md#ref-081)
- 082 · [通过对比式激活加法引导 Llama 2](../references/001-100.zh-CN.md#ref-082)
- 083 · [推理时干预：引出语言模型的真实答案](../references/001-100.zh-CN.md#ref-083)
- [084](../references/001-100.zh-CN.md#ref-084) · [移动安全屏障：以动态路由实现抵御白盒攻击的自适应对齐](<https://arxiv.org/abs/2608.02674>)
- [085](../references/001-100.zh-CN.md#ref-085) · [CircuitSteer：利用稀疏自编码器回路实现几何对齐的多层引导](<https://arxiv.org/abs/2608.05732>)
- 086 · [Switch Transformers：通过简单高效的稀疏机制将模型扩展至万亿参数](../references/001-100.zh-CN.md#ref-086)
- [087](../references/001-100.zh-CN.md#ref-087) · [大规模快速模型编辑](<https://arxiv.org/abs/2110.11309>)
- [088](../references/001-100.zh-CN.md#ref-088) · [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>)
- [089](../references/001-100.zh-CN.md#ref-089) · [微调后的语言模型是零样本学习器](<https://arxiv.org/abs/2109.01652>)
- 090 · [直接偏好优化：你的语言模型其实也是奖励模型](../references/001-100.zh-CN.md#ref-090)
- [091](../references/001-100.zh-CN.md#ref-091) · [LoRA：大语言模型的低秩适配](<https://arxiv.org/abs/2106.09685>)
- [092](../references/001-100.zh-CN.md#ref-092) · [利用任务算术编辑模型](<https://arxiv.org/abs/2212.04089>)
- 093 · [语义枢纽假说：语言模型跨语言和模态共享语义表征](../references/001-100.zh-CN.md#ref-093)
- 094 · [语言表征投影：能否在多语言模型中跨语言迁移事实知识？](../references/001-100.zh-CN.md#ref-094)
- 095 · [预测语言模型领域专家之间的可融合性](../references/001-100.zh-CN.md#ref-095)
- [096](../references/001-100.zh-CN.md#ref-096) · [Git Re-Basin：考虑置换对称性的模型融合](<https://arxiv.org/abs/2209.04836>)
- [097](../references/001-100.zh-CN.md#ref-097) · [传输与融合：大语言模型的跨架构融合](<https://arxiv.org/abs/2602.05495>)
- 098 · [ZipIt!：无需训练即可融合面向不同任务的模型](../references/001-100.zh-CN.md#ref-098)
- [099](../references/001-100.zh-CN.md#ref-099) · [SAVERA：通过稀疏对齐与视觉证据复用连接冻结的视觉模型和语言模型](<https://arxiv.org/abs/2611.32828>)
- 100 · [CONTRANS：通过概念移植实现由弱到强的对齐工程](../references/001-100.zh-CN.md#ref-100)
- [101](../references/101-200.zh-CN.md#ref-101) · [语言模型是超级马里奥：从同源模型中免费获取能力](<https://proceedings.mlr.press/v235/yu24p.html>)
- [102](../references/101-200.zh-CN.md#ref-102) · [TIES-Merging：消解模型融合时的干扰](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>)
- 103 · [AdaMerging：面向多任务学习的自适应模型融合](../references/101-200.zh-CN.md#ref-103)
- 104 · [零样本模型的鲁棒微调](../references/101-200.zh-CN.md#ref-104)
- 105 · [MiniLM：通过深层自注意力蒸馏实现预训练 Transformer 的任务无关压缩](../references/101-200.zh-CN.md#ref-105)
- [106](../references/101-200.zh-CN.md#ref-106) · [BARQ：以均衡的码本优化实现大语言模型的低比特量化](<https://arxiv.org/abs/2610.04490>)
- 107 · [SparseGPT：大规模语言模型可以一次性完成精确剪枝](../references/101-200.zh-CN.md#ref-107)
- 108 · [刻画语言模型的事实回忆机制](../references/101-200.zh-CN.md#ref-108)
- [109](../references/101-200.zh-CN.md#ref-109) · [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>)
- [110](../references/101-200.zh-CN.md#ref-110) · [MMBench：你的多模态模型是全能选手吗？](<https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/959_ECCV_2024_paper.php>)
- [111](../references/101-200.zh-CN.md#ref-111) · [重新审视神经网络表征的相似性](<https://proceedings.mlr.press/v97/kornblith19a.html>)
- [112](../references/101-200.zh-CN.md#ref-112) · [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>)
- 113 · [大语言模型知道自己不知道什么吗？](../references/101-200.zh-CN.md#ref-113)
- 114 · [利用语义熵检测大语言模型中的幻觉](../references/101-200.zh-CN.md#ref-114)
- [115](../references/101-200.zh-CN.md#ref-115) · [Circe：利用组件交互一致性实现免训练的大语言模型自评估](<https://arxiv.org/abs/2611.07948>)
- 116 · [我们真的应该编辑语言模型吗？论编辑后语言模型的评估](../references/101-200.zh-CN.md#ref-116)
- 117 · [MQuAKE：通过多跳问题评估语言模型的知识编辑效果](../references/101-200.zh-CN.md#ref-117)
- 118 · [MergeBench：领域专用大语言模型融合基准](../references/101-200.zh-CN.md#ref-118)
- [119](../references/101-200.zh-CN.md#ref-119) · [衡量 AI 完成长时程软件任务的能力](<https://doi.org/10.52202/085713-3086>)
- [120](../references/101-200.zh-CN.md#ref-120) · [ToolSandbox：用于评估大语言模型工具使用能力的有状态对话交互基准](<https://aclanthology.org/2025.findings-naacl.65/>)
- 121 · [FActScore：以原子事实为单位细粒度评估长文本生成的事实准确率](../references/101-200.zh-CN.md#ref-121)
- [122](../references/101-200.zh-CN.md#ref-122) · [SAEBench：评估语言模型可解释性研究中稀疏自编码器的综合基准](<https://arxiv.org/abs/2503.09532>)
- [123](../references/101-200.zh-CN.md#ref-123) · [MIB：机制可解释性基准](<https://proceedings.mlr.press/v267/mueller25a.html>)

</details>

<a id="table2"></a>

### 表 2 · 与潜在知识相近的概念

<a id="fig3"></a>

### 图 3 · 知识的访问条件

<a id="table3"></a>

### 表 3 · 代表性实验及其证据

[阅读实验证据对照](evidence.zh-CN.md)

<details>
<summary>本节引用（14）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [005](../references/001-100.zh-CN.md#ref-005) · [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>)
- [026](../references/001-100.zh-CN.md#ref-026) · [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)
- [030](../references/001-100.zh-CN.md#ref-030) · [AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>)
- [032](../references/001-100.zh-CN.md#ref-032) · [用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>)
- [048](../references/001-100.zh-CN.md#ref-048) · [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>)
- [051](../references/001-100.zh-CN.md#ref-051) · [基于视频的潜在动作预训练](<https://arxiv.org/abs/2410.11758>)
- [110](../references/101-200.zh-CN.md#ref-110) · [MMBench：你的多模态模型是全能选手吗？](<https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/959_ECCV_2024_paper.php>)
- 183 · [通过深度上下文化词表征检测形式性思维障碍](../references/101-200.zh-CN.md#ref-183)
- 184 · [BERT：面向语言理解的深层双向 Transformer 预训练](../references/101-200.zh-CN.md#ref-184)
- [185](../references/101-200.zh-CN.md#ref-185) · [Gemma 2：在实用的参数规模下改进开放语言模型](<https://arxiv.org/abs/2408.00118>)
- [186](../references/101-200.zh-CN.md#ref-186) · [SmolLM3：小型、多语言、长上下文推理模型](<https://huggingface.co/blog/smollm3>)
- [187](../references/101-200.zh-CN.md#ref-187) · [RULER：长上下文语言模型的实际有效上下文长度是多少？](<https://arxiv.org/abs/2404.06654>)
- 188 · [通过视觉指令微调改进基线模型](../references/101-200.zh-CN.md#ref-188)

</details>

---

[← 引言](01-introduction.zh-CN.md) · [发现与验证 →](03-discovery.zh-CN.md)
