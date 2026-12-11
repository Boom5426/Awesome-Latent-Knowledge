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

- [大语言模型的知识边界：综述](<https://aclanthology.org/2025.acl-long.256/>) · [书目](../references/i-m.zh-CN.md#li2025knowledge)
- [学习与表现：一项整合性综述](<https://doi.org/10.1177/1745691615569000>) · [书目](../references/i-m.zh-CN.md#soderstrom2015learning)

</details>

<a id="sec-2-1"></a>

## 2.1 · 潜在知识的定义与访问条件

模型在什么访问条件下才能表达它此前已经学到的内容？

<details>
<summary>本节引用（19）</summary>

- [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>) · [书目](../references/a-d.zh-CN.md#geiger2025causal)
- [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>) · [书目](../references/a-d.zh-CN.md#hewitt2019designing)
- [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>) · [书目](../references/a-d.zh-CN.md#burns2022discovering)
- [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>) · [书目](../references/e-h.zh-CN.md#mallen2023eliciting)
- [语言模型的综合评估](<https://arxiv.org/abs/2211.09110>) · [书目](../references/e-h.zh-CN.md#liang2022holistic)
- [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>) · [书目](../references/e-h.zh-CN.md#jiang2020can)
- [用信息论探针研究语言结构](../references/i-m.zh-CN.md#pimentel2020information)
- [基于最小描述长度的信息论探测](<https://aclanthology.org/2020.emnlp-main.14/>) · [书目](../references/i-m.zh-CN.md#voita2020information)
- [Llama 2：开放的基础模型与经过微调的对话模型](<https://arxiv.org/abs/2307.09288>) · [书目](../references/i-m.zh-CN.md#touvron2023llama)
- [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/i-m.zh-CN.md#orgad2025llms)
- [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>) · [书目](../references/i-m.zh-CN.md#elazar2021consistency)
- [PaLM 2 技术报告](<https://arxiv.org/abs/2305.10403>) · [书目](../references/n-r.zh-CN.md#anil2023palm)
- [预训练、提示与预测：自然语言处理提示方法的系统综述](../references/n-r.zh-CN.md#liu2023pre)
- [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/n-r.zh-CN.md#ravichander2021probing)
- [预训练中的程序性知识驱动大语言模型推理](../references/n-r.zh-CN.md#ruis2025procedural)
- [在自然语言理解程序中用过程表示数据](../references/n-r.zh-CN.md#winograd1970procedures)
- [提升推理能力时，最优地扩展大语言模型的测试时计算量可能比增加参数更有效](../references/s-z.zh-CN.md#snell2025compute)
- [剑桥人工智能手册](../references/s-z.zh-CN.md#frankish2014cambridge)
- [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>) · [书目](../references/s-z.zh-CN.md#alain2016understanding)

</details>

<a id="sec-2-2"></a>

## 2.2 · 潜在知识与相近概念的辨析

一项研究关注的是知识存在哪里、如何表达，还是学生模型能从输出中学到什么？

<details>
<summary>本节引用（27）</summary>

- [暗知识：机器认知如何颠覆商业和社会](../references/a-d.zh-CN.md#wang2019anzhishi)
- [ClearFairy：通过梳理决策、现场提问与推断决策理由来记录创意工作流程](../references/a-d.zh-CN.md#lksurveyclear)
- [深蓝（Deep Blue）](../references/a-d.zh-CN.md#campbell2002deep)
- [剖析自回归语言模型如何回忆事实关联](../references/a-d.zh-CN.md#geva2023dissecting)
- [蒸馏神经网络中的知识](<https://arxiv.org/abs/1503.02531>) · [书目](../references/a-d.zh-CN.md#hinton2015distilling)
- [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>) · [书目](../references/e-h.zh-CN.md#mallen2023eliciting)
- [引出潜在知识：如何判断眼见是否为实](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>) · [书目](../references/e-h.zh-CN.md#christiano2021elk)
- [自监督序列模型所学世界模型中的涌现线性表征](<https://aclanthology.org/2023.blackboxnlp-1.2/>) · [书目](../references/e-h.zh-CN.md#nanda-etal-2023-emergent)
- [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>) · [书目](../references/e-h.zh-CN.md#li2022emergent)
- [GenQuery：用生成模型支持更富表现力的视觉搜索](../references/e-h.zh-CN.md#lksurveygenquery)
- [经历顿悟的 Transformer 是隐式推理器：从机制上探究泛化的边界](<https://arxiv.org/abs/2405.15071>) · [书目](../references/e-h.zh-CN.md#wang2024grokked)
- [用生成式人工智能识别、捕捉和复用创意领域的默会知识](../references/i-m.zh-CN.md#lksurveyson)
- [神经语言模型对意义的隐式表征](../references/i-m.zh-CN.md#li2021implicit)
- [知道如何做与知道某事为真：主席演讲](<https://academic.oup.com/aristotelian/article-abstract/46/1/1/1805552>) · [书目](../references/i-m.zh-CN.md#ryle1946knowing)
- [大语言模型的知识边界：综述](<https://aclanthology.org/2025.acl-long.256/>) · [书目](../references/i-m.zh-CN.md#li2025knowledge)
- [语言模型并非总会说出其所想：思维链提示中不忠实的解释](../references/i-m.zh-CN.md#turpin2023language)
- [语言模型通过数据中的隐藏信号传递行为特征](../references/i-m.zh-CN.md#cloud2026language)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [利用学得的模型进行规划，掌握 Atari 游戏、围棋、国际象棋和将棋](<https://doi.org/10.1038/s41586-020-03051-4>) · [书目](../references/i-m.zh-CN.md#schrittwieser2020mastering)
- [Stockfish：开源国际象棋引擎](<https://stockfishchess.org/>) · [书目](../references/s-z.zh-CN.md#stockfish2023)
- [阈下学习可以跨越模态](<https://arxiv.org/abs/2611.31870>) · [书目](../references/s-z.zh-CN.md#amjith2026subliminal)
- [默会维度](../references/s-z.zh-CN.md#polanyi1966tacit)
- [TEA 研究群体：默会知识与科学网络](<https://doi.org/10.1177/030631277400400203>) · [书目](../references/s-z.zh-CN.md#collins1974tea)
- [TinyBERT：面向自然语言理解的 BERT 蒸馏](../references/s-z.zh-CN.md#jiao2020tinybert)
- [训练大语言模型在连续潜在空间中推理](<https://arxiv.org/abs/2412.06769>) · [书目](../references/s-z.zh-CN.md#hao2024training)
- [大语言模型知道什么？作为潜在因果解释结构的默会知识](../references/s-z.zh-CN.md#lksurveytacit)
- [世界模型](<https://arxiv.org/abs/1803.10122>) · [书目](../references/s-z.zh-CN.md#ha2018world)

</details>

<a id="sec-2-3"></a>

## 2.3 · 追溯知识的形成与演化

这条信息最早来自预训练、后续更新，还是当前输入？

<details>
<summary>本节引用（27）</summary>

- [从机制上理解对齐算法：以 DPO 和毒性为例](<https://arxiv.org/abs/2401.01967>) · [书目](../references/a-d.zh-CN.md#lee2024mechanistic)
- [采用人类发育阶段的视觉输入分布，可使人工智能视觉更稳健并更多依赖形状](../references/a-d.zh-CN.md#lksurvey2x11)
- [思维链提示能引出大语言模型的推理能力](../references/a-d.zh-CN.md#wei2022chain)
- [直接偏好优化：你的语言模型其实也是奖励模型](../references/a-d.zh-CN.md#rafailov2023direct)
- [自监督序列模型所学世界模型中的涌现线性表征](<https://aclanthology.org/2023.blackboxnlp-1.2/>) · [书目](../references/e-h.zh-CN.md#nanda-etal-2023-emergent)
- [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>) · [书目](../references/e-h.zh-CN.md#li2022emergent)
- [EviCast：通过共享的回答校准预测检索收益](<https://arxiv.org/abs/2611.02387>) · [书目](../references/e-h.zh-CN.md#wang2026evicast)
- [从大语言模型中提取训练数据](../references/e-h.zh-CN.md#carlini2021extracting)
- [微调后的语言模型是零样本学习器](<https://arxiv.org/abs/2109.01652>) · [书目](../references/e-h.zh-CN.md#wei2021finetuned)
- [FreshLLMs：借助搜索引擎增强，让大语言模型利用最新信息](../references/e-h.zh-CN.md#vu-etal-2024-freshllms)
- [ChatGPT 介绍](<https://openai.com/index/chatgpt/>) · [书目](../references/i-m.zh-CN.md#openai2022chatgpt)
- [标签词是锚点：从信息流角度理解上下文学习](../references/i-m.zh-CN.md#wang2023label)
- [语言模型是少样本学习器](../references/i-m.zh-CN.md#brown2020language)
- [从自然语言监督中学习可迁移的视觉模型](<https://arxiv.org/abs/2103.00020>) · [书目](../references/i-m.zh-CN.md#radford2021learning)
- [大语言模型分别编码有害性和拒答](../references/i-m.zh-CN.md#zhao2025harmrefusal)
- [LoRA 学得更少，也忘得更少](<https://arxiv.org/abs/2405.09673>) · [书目](../references/i-m.zh-CN.md#biderman2024lora)
- [LoRA：大语言模型的低秩适配](<https://arxiv.org/abs/2106.09685>) · [书目](../references/i-m.zh-CN.md#hu2021lora)
- [预训练中的程序性知识驱动大语言模型推理](../references/n-r.zh-CN.md#ruis2025procedural)
- [语言模型的拒答行为由单一方向介导](../references/n-r.zh-CN.md#arditi2024refusal)
- [从包括生产环境模型在内的语言模型中规模化提取训练数据](<https://arxiv.org/abs/2311.17035>) · [书目](../references/s-z.zh-CN.md#nasr2023scalable)
- [提升推理能力时，最优地扩展大语言模型的测试时计算量可能比增加参数更有效](../references/s-z.zh-CN.md#snell2025compute)
- [TIES-Merging：消解模型融合时的干扰](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#yadav2023ties)
- [TOFU：面向大语言模型的虚构信息遗忘任务](<https://arxiv.org/abs/2401.06121>) · [书目](../references/s-z.zh-CN.md#maini2024tofu)
- [利用人类反馈训练语言模型遵循指令](../references/s-z.zh-CN.md#ouyang2022training)
- [机器遗忘不等于删除：探究大语言模型中机器遗忘的可逆性](<https://arxiv.org/abs/2505.16831>) · [书目](../references/s-z.zh-CN.md#xu2025unlearning)
- [揭示并应对大语言模型中的伪遗忘](../references/s-z.zh-CN.md#sun2025unveiling)
- [语言模型学到什么，又在何时学到？隐式课程假说](<https://arxiv.org/abs/2604.08510>) · [书目](../references/s-z.zh-CN.md#lksurvey1x2)

</details>

<a id="sec-2-4"></a>

## 2.4 · 按内容区分知识类型

模型能辨认一枚棋子属于哪一方，也能在下一步应用改变其归属的规则吗？

<details>
<summary>本节引用（20）</summary>

- [通过自我对弈掌握国际象棋、将棋与围棋的通用强化学习算法](../references/a-d.zh-CN.md#silver2018general)
- [超越表面统计：潜在扩散模型中的场景表征](<https://arxiv.org/abs/2306.05720>) · [书目](../references/a-d.zh-CN.md#chen2023beyond)
- [宪法式 AI：利用 AI 反馈实现无害性](<https://arxiv.org/abs/2212.08073>) · [书目](../references/a-d.zh-CN.md#bai2022constitutional)
- [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>) · [书目](../references/a-d.zh-CN.md#liao2026decodable)
- [自监督序列模型所学世界模型中的涌现线性表征](<https://aclanthology.org/2023.blackboxnlp-1.2/>) · [书目](../references/e-h.zh-CN.md#nanda-etal-2023-emergent)
- [大语言模型中的功能向量](<https://arxiv.org/abs/2310.15213>) · [书目](../references/e-h.zh-CN.md#todd2024function)
- [利用 AlphaFold 高精度预测蛋白质结构](../references/e-h.zh-CN.md#jumper2021highly)
- [LAPT-Scale：通过人类视频上的潜在动作预训练扩展具身策略](<https://arxiv.org/abs/2610.13732>) · [书目](../references/i-m.zh-CN.md#xiang2026lapt)
- [以末层为中心的特征重组：释放 DINOv3 的三维几何知识以估计单目深度](../references/i-m.zh-CN.md#lksurvey1x9)
- [基于视频的潜在动作预训练](<https://arxiv.org/abs/2410.11758>) · [书目](../references/i-m.zh-CN.md#ye2025latentaction)
- [大语言模型分别编码有害性和拒答](../references/i-m.zh-CN.md#zhao2025harmrefusal)
- [使事情发生：因果解释理论](../references/i-m.zh-CN.md#woodward2003making)
- [利用学得的模型进行规划，掌握 Atari 游戏、围棋、国际象棋和将棋](<https://doi.org/10.1038/s41586-020-03051-4>) · [书目](../references/i-m.zh-CN.md#schrittwieser2020mastering)
- [通过深度神经网络与树搜索掌握围棋](../references/i-m.zh-CN.md#silver2016mastering)
- [无需人类知识即可掌握围棋](../references/i-m.zh-CN.md#silver2017mastering)
- [探测视觉基础模型的三维感知能力](<https://arxiv.org/abs/2404.08636>) · [书目](../references/n-r.zh-CN.md#el2024probing)
- [语言模型的拒答行为由单一方向介导](../references/n-r.zh-CN.md#arditi2024refusal)
- [重新思考示例的作用：什么让上下文学习奏效？](<https://doi.org/10.18653/v1/2022.emnlp-main.759>) · [书目](../references/n-r.zh-CN.md#min2022demonstrations)
- [通过人类反馈强化学习训练有用且无害的助手](<https://arxiv.org/abs/2204.05862>) · [书目](../references/s-z.zh-CN.md#bai2022training)
- [世界模型](<https://arxiv.org/abs/1803.10122>) · [书目](../references/s-z.zh-CN.md#ha2018world)

</details>

<a id="sec-2-5"></a>

## 2.5 · 刻画知识载体及其组织方式

一个候选特征集中在单个神经元中，还是分布在多个神经元中，又有哪些回路会调用它？

<details>
<summary>本节引用（23）</summary>

- [Transformer 回路的数学框架](../references/a-d.zh-CN.md#elhage2021mathematical)
- [Llama 是用英语工作的吗？论多语言 Transformer 的潜在语言](../references/a-d.zh-CN.md#wendler2024llamas)
- [定位能够指导编辑吗？语言模型中基于因果关系的定位与知识编辑之间的意外差异](../references/a-d.zh-CN.md#hase2023does)
- [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>) · [书目](../references/e-h.zh-CN.md#geiger2024das)
- [真实模型中的可解释性：GPT-2 Small 识别间接宾语的回路](<https://arxiv.org/abs/2211.00593>) · [书目](../references/i-m.zh-CN.md#wang2022interpretability)
- [这是你在寻找的子空间吗？子空间激活修补中的可解释性错觉](../references/i-m.zh-CN.md#makelov2024subspace)
- [大语言模型中的知识机制：综述与展望](<https://aclanthology.org/2024.findings-emnlp.416/>) · [书目](../references/i-m.zh-CN.md#wang2024knowledge)
- [预训练 Transformer 中的知识神经元](<https://aclanthology.org/2022.acl-long.581/>) · [书目](../references/i-m.zh-CN.md#dai2022knowledge)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [MIB：机制可解释性基准](<https://proceedings.mlr.press/v267/mueller25a.html>) · [书目](../references/i-m.zh-CN.md#mueller2025mib)
- [没有单一的神经元故障点：以分布式安全对齐应对白盒攻击](<https://arxiv.org/abs/2608.01414>) · [书目](../references/n-r.zh-CN.md#xie2026no)
- [SAEBench：评估语言模型可解释性研究中稀疏自编码器的综合基准](<https://arxiv.org/abs/2503.09532>) · [书目](../references/s-z.zh-CN.md#karvonen2025saebench)
- [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#huben2024sparse)
- [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#marks2025sparse)
- [语义枢纽假说：语言模型跨语言和模态共享语义表征](../references/s-z.zh-CN.md#wu2025semantic)
- [面向机制可解释性的自动回路发现](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#conmy2023towards)
- [探索语言模型激活修补的最佳实践：指标与方法](../references/s-z.zh-CN.md#zhang2024patching)
- [迈向单义性：用字典学习分解语言模型](../references/s-z.zh-CN.md#bricken2023towards)
- [表征叠加的简化模型](<https://arxiv.org/abs/2209.10652>) · [书目](../references/s-z.zh-CN.md#elhage2022toy)
- [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>) · [书目](../references/s-z.zh-CN.md#shi2026tracerouter)
- [转码器能发现大语言模型中可解释的特征回路](../references/s-z.zh-CN.md#dunefsky2024transcoders)
- [Transformer 的前馈层是键值记忆](<https://aclanthology.org/2021.emnlp-main.446/>) · [书目](../references/s-z.zh-CN.md#geva2021transformer)
- [基于字典学习的 Transformer 可视化：将上下文化嵌入表示为 Transformer 因子的线性叠加](../references/s-z.zh-CN.md#yun2021dictionary)

</details>

<a id="sec-2-6"></a>

## 2.6 · 从四个维度比较不同研究

面对同一项知识主张，各研究考察了什么载体、改变或测量了什么，又得出了什么结论？

<details>
<summary>本节引用（20）</summary>

- [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>) · [书目](../references/a-d.zh-CN.md#geiger2025causal)
- [无监督发现大语言模型知识面临的挑战](<https://arxiv.org/abs/2312.10029>) · [书目](../references/a-d.zh-CN.md#farquhar2023challenges)
- [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>) · [书目](../references/a-d.zh-CN.md#liao2026decodable)
- [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>) · [书目](../references/a-d.zh-CN.md#hewitt2019designing)
- [通过深度上下文化词表征检测形式性思维障碍](../references/a-d.zh-CN.md#sarzynska2021detecting)
- [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>) · [书目](../references/a-d.zh-CN.md#burns2022discovering)
- [定位能够指导编辑吗？语言模型中基于因果关系的定位与知识编辑之间的意外差异](../references/a-d.zh-CN.md#hase2023does)
- [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>) · [书目](../references/e-h.zh-CN.md#mallen2023eliciting)
- [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>) · [书目](../references/e-h.zh-CN.md#li2022emergent)
- [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>) · [书目](../references/e-h.zh-CN.md#jiang2020can)
- [基于最小描述长度的信息论探测](<https://aclanthology.org/2020.emnlp-main.14/>) · [书目](../references/i-m.zh-CN.md#voita2020information)
- [预训练 Transformer 中的知识回路](../references/i-m.zh-CN.md#yao2024knowledgecircuits)
- [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>) · [书目](../references/i-m.zh-CN.md#petroni2019language)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>) · [书目](../references/i-m.zh-CN.md#meng2022mass)
- [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/n-r.zh-CN.md#ravichander2021probing)
- [预训练中的程序性知识驱动大语言模型推理](../references/n-r.zh-CN.md#ruis2025procedural)
- [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#marks2025sparse)
- [探索语言模型激活修补的最佳实践：指标与方法](../references/s-z.zh-CN.md#zhang2024patching)
- [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>) · [书目](../references/s-z.zh-CN.md#alain2016understanding)

</details>

## 论文中的图表

<a id="fig2"></a>

### 图 2 · 研究问题分类

<details>
<summary>本节引用（99）</summary>

- [AdaMerging：面向多任务学习的自适应模型融合](../references/a-d.zh-CN.md#yang2024adamerging)
- [归因修补优于自动回路发现](../references/a-d.zh-CN.md#syed2024attribution)
- [深度网络的公理化归因](../references/a-d.zh-CN.md#sundararajan2017axiomatic)
- [BARQ：以均衡的码本优化实现大语言模型的低比特量化](<https://arxiv.org/abs/2610.04490>) · [书目](../references/a-d.zh-CN.md#cui2026barq)
- [思维链提示能引出大语言模型的推理能力](../references/a-d.zh-CN.md#wei2022chain)
- [刻画语言模型的事实回忆机制](../references/a-d.zh-CN.md#yu2023factualrecall)
- [Circe：利用组件交互一致性实现免训练的大语言模型自评估](<https://arxiv.org/abs/2611.07948>) · [书目](../references/a-d.zh-CN.md#miao2026circe)
- [CircuitSteer：利用稀疏自编码器回路实现几何对齐的多层引导](<https://arxiv.org/abs/2608.05732>) · [书目](../references/a-d.zh-CN.md#saadatinia2026circuitsteer)
- [宪法式 AI：利用 AI 反馈实现无害性](<https://arxiv.org/abs/2212.08073>) · [书目](../references/a-d.zh-CN.md#bai2022constitutional)
- [ContractLens：利用潜在安全知识检测恶意智能合约](<https://arxiv.org/abs/2610.04992>) · [书目](../references/a-d.zh-CN.md#miao2026contractlens)
- [CONTRANS：通过概念移植实现由弱到强的对齐工程](../references/a-d.zh-CN.md#dong2025contrans)
- [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>) · [书目](../references/a-d.zh-CN.md#liao2026decodable)
- [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>) · [书目](../references/a-d.zh-CN.md#hewitt2019designing)
- [利用语义熵检测大语言模型中的幻觉](../references/a-d.zh-CN.md#farquhar2024entropy)
- [直接偏好优化：你的语言模型其实也是奖励模型](../references/a-d.zh-CN.md#rafailov2023direct)
- [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>) · [书目](../references/a-d.zh-CN.md#burns2022discovering)
- [蒸馏神经网络中的知识](<https://arxiv.org/abs/1503.02531>) · [书目](../references/a-d.zh-CN.md#hinton2015distilling)
- [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>) · [书目](../references/a-d.zh-CN.md#shi2026correct)
- [大语言模型知道自己不知道什么吗？](../references/a-d.zh-CN.md#yin2023dontknow)
- [DoLa：通过对比不同层进行解码，提升大语言模型输出的事实性](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>) · [书目](../references/a-d.zh-CN.md#chuang2024dola)
- [DV-Lens：揭示语言模型参数的功能组织](<https://arxiv.org/abs/2610.04489>) · [书目](../references/a-d.zh-CN.md#cui2026dv)
- [利用任务算术编辑模型](<https://arxiv.org/abs/2212.04089>) · [书目](../references/e-h.zh-CN.md#ilharco2022editing)
- [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>) · [书目](../references/e-h.zh-CN.md#mallen2023eliciting)
- [引出潜在知识：如何判断眼见是否为实](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>) · [书目](../references/e-h.zh-CN.md#christiano2021elk)
- [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>) · [书目](../references/e-h.zh-CN.md#belrose2023eliciting)
- [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>) · [书目](../references/e-h.zh-CN.md#li2022emergent)
- [评估多模态大语言模型中潜在知识的稳定性](<https://arxiv.org/abs/2611.32566>) · [书目](../references/e-h.zh-CN.md#shi2026evaluating)
- [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>) · [书目](../references/e-h.zh-CN.md#akiba2025evolutionary)
- [从大语言模型中提取训练数据](../references/e-h.zh-CN.md#carlini2021extracting)
- [FActScore：以原子事实为单位细粒度评估长文本生成的事实准确率](../references/e-h.zh-CN.md#min-etal-2023-factscore)
- [大规模快速模型编辑](<https://arxiv.org/abs/2110.11309>) · [书目](../references/e-h.zh-CN.md#mitchell2021fast)
- [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>) · [书目](../references/e-h.zh-CN.md#geiger2024das)
- [微调后的语言模型是零样本学习器](<https://arxiv.org/abs/2109.01652>) · [书目](../references/e-h.zh-CN.md#wei2021finetuned)
- [大语言模型中的功能向量](<https://arxiv.org/abs/2310.15213>) · [书目](../references/e-h.zh-CN.md#todd2024function)
- [Gemma Scope：开放覆盖 Gemma 2 各层的稀疏自编码器](../references/e-h.zh-CN.md#lieberum2024gemma)
- [Git Re-Basin：考虑置换对称性的模型融合](<https://arxiv.org/abs/2209.04836>) · [书目](../references/e-h.zh-CN.md#ainsworth2022git)
- [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>) · [书目](../references/e-h.zh-CN.md#jiang2020can)
- [多语言模型如何记忆？探究多语言事实回忆机制](<https://arxiv.org/abs/2410.14387>) · [书目](../references/e-h.zh-CN.md#fierro2024multilingual)
- [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>) · [书目](../references/e-h.zh-CN.md#guo2026hub)
- [上下文学习与归纳头](<https://arxiv.org/abs/2209.11895>) · [书目](../references/i-m.zh-CN.md#olsson2022context)
- [推理时干预：引出语言模型的真实答案](../references/i-m.zh-CN.md#li2023inference)
- [基于最小描述长度的信息论探测](<https://aclanthology.org/2020.emnlp-main.14/>) · [书目](../references/i-m.zh-CN.md#voita2020information)
- [超越特征归因的可解释性：使用概念激活向量进行定量检验（TCAV）](../references/i-m.zh-CN.md#kim2018tcav)
- [真实模型中的可解释性：GPT-2 Small 识别间接宾语的回路](<https://arxiv.org/abs/2211.00593>) · [书目](../references/i-m.zh-CN.md#wang2022interpretability)
- [预训练 Transformer 中的知识神经元](<https://aclanthology.org/2022.acl-long.581/>) · [书目](../references/i-m.zh-CN.md#dai2022knowledge)
- [语言模型是超级马里奥：从同源模型中免费获取能力](<https://proceedings.mlr.press/v235/yu24p.html>) · [书目](../references/i-m.zh-CN.md#yu2024dare)
- [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>) · [书目](../references/i-m.zh-CN.md#petroni2019language)
- [语言表征投影：能否在多语言模型中跨语言迁移事实知识？](../references/i-m.zh-CN.md#xu2023language)
- [基于视频的潜在动作预训练](<https://arxiv.org/abs/2410.11758>) · [书目](../references/i-m.zh-CN.md#ye2025latentaction)
- [LEACE：以闭式解实现完全的线性概念擦除](../references/i-m.zh-CN.md#belrose2023leace)
- [用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>) · [书目](../references/i-m.zh-CN.md#bansal2024llm)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [LoRA：大语言模型的低秩适配](<https://arxiv.org/abs/2106.09685>) · [书目](../references/i-m.zh-CN.md#hu2021lora)
- [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>) · [书目](../references/i-m.zh-CN.md#meng2022mass)
- [衡量 AI 完成长时程软件任务的能力](<https://doi.org/10.52202/085713-3086>) · [书目](../references/i-m.zh-CN.md#kwa2025horizon)
- [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>) · [书目](../references/i-m.zh-CN.md#elazar2021consistency)
- [MergeBench：领域专用大语言模型融合基准](../references/i-m.zh-CN.md#he2026mergebench)
- [MIB：机制可解释性基准](<https://proceedings.mlr.press/v267/mueller25a.html>) · [书目](../references/i-m.zh-CN.md#mueller2025mib)
- [MiniLM：通过深层自注意力蒸馏实现预训练 Transformer 的任务无关压缩](../references/i-m.zh-CN.md#wang2020minilm)
- [MMBench：你的多模态模型是全能选手吗？](<https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/959_ECCV_2024_paper.php>) · [书目](../references/i-m.zh-CN.md#liu2024mmbench)
- [移动安全屏障：以动态路由实现抵御白盒攻击的自适应对齐](<https://arxiv.org/abs/2608.02674>) · [书目](../references/i-m.zh-CN.md#li2026moving)
- [MQuAKE：通过多跳问题评估语言模型的知识编辑效果](../references/i-m.zh-CN.md#zhong-etal-2023-mquake)
- [大语言模型的部分推理过程在思维链中不可见](<https://arxiv.org/abs/2607.22925>) · [书目](../references/n-r.zh-CN.md#baherwani2026invisible)
- [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>) · [书目](../references/n-r.zh-CN.md#ghandeharioun2024patchscopes)
- [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [书目](../references/n-r.zh-CN.md#cheng2026platoskey)
- [PRAM：通过分部件推理激发潜在多模态知识](<https://arxiv.org/abs/2611.34640>) · [书目](../references/n-r.zh-CN.md#chen2026pramactivatinglatentmultimodal)
- [预测语言模型领域专家之间的可融合性](../references/n-r.zh-CN.md#dervishaj-etal-2026-predicting)
- [探测视觉基础模型的三维感知能力](<https://arxiv.org/abs/2404.08636>) · [书目](../references/n-r.zh-CN.md#el2024probing)
- [RAVEL：评估可解释性方法解耦语言模型表征的能力](../references/n-r.zh-CN.md#huang-etal-2024-ravel)
- [ReAct：让语言模型协同进行推理与行动](<https://arxiv.org/abs/2210.03629>) · [书目](../references/n-r.zh-CN.md#yao2023react)
- [ReFT：语言模型的表征微调](../references/n-r.zh-CN.md#wu2024reft)
- [零样本模型的鲁棒微调](../references/n-r.zh-CN.md#wortsman2022robust)
- [SAEBench：评估语言模型可解释性研究中稀疏自编码器的综合基准](<https://arxiv.org/abs/2503.09532>) · [书目](../references/s-z.zh-CN.md#karvonen2025saebench)
- [SAVERA：通过稀疏对齐与视觉证据复用连接冻结的视觉模型和语言模型](<https://arxiv.org/abs/2611.32828>) · [书目](../references/s-z.zh-CN.md#shen2026savera)
- [我们真的应该编辑语言模型吗？论编辑后语言模型的评估](../references/s-z.zh-CN.md#li2024should)
- [重新审视神经网络表征的相似性](<https://proceedings.mlr.press/v97/kornblith19a.html>) · [书目](../references/s-z.zh-CN.md#kornblith2019similarity)
- [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#huben2024sparse)
- [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#marks2025sparse)
- [SparseGPT：大规模语言模型可以一次性完成精确剪枝](../references/s-z.zh-CN.md#frantar2023sparsegpt)
- [通过激活工程引导语言模型](<https://arxiv.org/abs/2308.10248>) · [书目](../references/s-z.zh-CN.md#turner2023steering)
- [通过对比式激活加法引导 Llama 2](../references/s-z.zh-CN.md#rimsky2024steering)
- [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>) · [书目](../references/s-z.zh-CN.md#dou2026superai)
- [SUPERB：语音处理通用性能基准](<https://arxiv.org/abs/2105.01051>) · [书目](../references/s-z.zh-CN.md#yang2021superb)
- [Switch Transformers：通过简单高效的稀疏机制将模型扩展至万亿参数](../references/s-z.zh-CN.md#fedus2022switch)
- [语义枢纽假说：语言模型跨语言和模态共享语义表征](../references/s-z.zh-CN.md#wu2025semantic)
- [TIES-Merging：消解模型融合时的干扰](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#yadav2023ties)
- [TOFU：面向大语言模型的虚构信息遗忘任务](<https://arxiv.org/abs/2401.06121>) · [书目](../references/s-z.zh-CN.md#maini2024tofu)
- [ToolSandbox：用于评估大语言模型工具使用能力的有状态对话交互基准](<https://aclanthology.org/2025.findings-naacl.65/>) · [书目](../references/s-z.zh-CN.md#lu-etal-2025-toolsandbox)
- [面向机制可解释性的自动回路发现](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#conmy2023towards)
- [表征叠加的简化模型](<https://arxiv.org/abs/2209.10652>) · [书目](../references/s-z.zh-CN.md#elhage2022toy)
- [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>) · [书目](../references/s-z.zh-CN.md#shi2026tracerouter)
- [利用人类反馈训练语言模型遵循指令](../references/s-z.zh-CN.md#ouyang2022training)
- [训练大语言模型在连续潜在空间中推理](<https://arxiv.org/abs/2412.06769>) · [书目](../references/s-z.zh-CN.md#hao2024training)
- [转码器能发现大语言模型中可解释的特征回路](../references/s-z.zh-CN.md#dunefsky2024transcoders)
- [Transformer 的前馈层是键值记忆](<https://aclanthology.org/2021.emnlp-main.446/>) · [书目](../references/s-z.zh-CN.md#geva2021transformer)
- [传输与融合：大语言模型的跨架构融合](<https://arxiv.org/abs/2602.05495>) · [书目](../references/s-z.zh-CN.md#cui2026transport)
- [思维树：利用大语言模型审慎求解问题](../references/s-z.zh-CN.md#yao2023tree)
- [V-FIND：揭示视频伪造检测器中编码的内在伪造知识](<https://arxiv.org/abs/2608.03008>) · [书目](../references/s-z.zh-CN.md#kan2026v)
- [ZipIt!：无需训练即可融合面向不同任务的模型](../references/s-z.zh-CN.md#stoica2024zipit)

</details>

<a id="table2"></a>

### 表 2 · 与潜在知识相近的概念

<details>
<summary>本节引用（6）</summary>

- [蒸馏神经网络中的知识](<https://arxiv.org/abs/1503.02531>) · [书目](../references/a-d.zh-CN.md#hinton2015distilling)
- [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>) · [书目](../references/e-h.zh-CN.md#jiang2020can)
- [神经语言模型对意义的隐式表征](../references/i-m.zh-CN.md#li2021implicit)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [默会维度](../references/s-z.zh-CN.md#polanyi1966tacit)
- [训练大语言模型在连续潜在空间中推理](<https://arxiv.org/abs/2412.06769>) · [书目](../references/s-z.zh-CN.md#hao2024training)

</details>

<a id="fig3"></a>

### 图 3 · 知识的访问条件

<a id="table3"></a>

### 表 3 · 代表性实验及其证据

[阅读实验证据对照](evidence.zh-CN.md)

<details>
<summary>本节引用（9）</summary>

- [AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>) · [书目](../references/a-d.zh-CN.md#wu2025axbench)
- [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>) · [书目](../references/a-d.zh-CN.md#liao2026decodable)
- [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>) · [书目](../references/a-d.zh-CN.md#hewitt2019designing)
- [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>) · [书目](../references/e-h.zh-CN.md#li2022emergent)
- [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>) · [书目](../references/e-h.zh-CN.md#jiang2020can)
- [基于视频的潜在动作预训练](<https://arxiv.org/abs/2410.11758>) · [书目](../references/i-m.zh-CN.md#ye2025latentaction)
- [用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>) · [书目](../references/i-m.zh-CN.md#bansal2024llm)
- [MMBench：你的多模态模型是全能选手吗？](<https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/959_ECCV_2024_paper.php>) · [书目](../references/i-m.zh-CN.md#liu2024mmbench)
- [SmolLM3：小型、多语言、长上下文推理模型](<https://huggingface.co/blog/smollm3>) · [书目](../references/s-z.zh-CN.md#bakouch2025smollm3)

</details>

延伸阅读：[通过视觉指令微调改进基线模型](../references/README.zh-CN.md#liu2024improved)


---

[← 引言](01-introduction.zh-CN.md) · [发现与验证 →](03-discovery.zh-CN.md)
