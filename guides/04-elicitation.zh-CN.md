[综述首页](../README.zh-CN.md) · [参考文献](../references/README.zh-CN.md)　|　[English](04-elicitation.md) · **简体中文**

# 4. 潜在知识的激发与调控

提示、经过训练的读出器和内部干预，都可能提高准确率。它们给系统提供的信息各不相同，改变的环节也不一样。解释性能提升，需要考察训练前的检查点已经能做什么，方法又提供了哪些样本或标签，以及新观察到的行为依赖哪个组件。

## 本章小节

- [4.1 · 通过提示与解码激发知识](#sec-4-1)
- [4.2 · 为冻结表征构建任务读出器](#sec-4-2)
- [4.3 · 干预神经元、特征与子空间](#sec-4-3)
- [4.4 · 调控跨层信息流](#sec-4-4)
- [4.5 · 通过训练激发已有知识与获取新知识](#sec-4-5)

## 代表研究

**[DoLa：通过对比不同层进行解码，提升大语言模型输出的事实性](<https://arxiv.org/abs/2309.03883>)** · [§4.1](#sec-4-1)  
在模型权重固定的条件下，对比浅层与深层对下一个词元的预测，可以改变最终生成的答案。

**[使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>)** · [§4.2](#sec-4-2)  
训练得到的仿射映射将各层的隐藏状态转为词表上的预测。预测与最终输出的一致程度，反映了这个读出器能恢复多少输出信息。

**[AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>)** · [§4.3](#sec-4-3)  
在被测的 Gemma 2 模型上，两类样本的平均激活之差能较好地检测概念，而直接提示在生成控制基线中表现最好。检测与调控需要分别比较。

<a id="sec-4"></a>

## 本章引言

<details>
<summary>本节引用（9）</summary>

- [DoLa：通过对比不同层进行解码，提升大语言模型输出的事实性](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>) · [书目](../references/a-d.zh-CN.md#chuang2024dola)
- [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>) · [书目](../references/e-h.zh-CN.md#mallen2023eliciting)
- [微调后的语言模型是零样本学习器](<https://arxiv.org/abs/2109.01652>) · [书目](../references/e-h.zh-CN.md#wei2021finetuned)
- [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>) · [书目](../references/e-h.zh-CN.md#jiang2020can)
- [推理时干预：引出语言模型的真实答案](../references/i-m.zh-CN.md#li2023inference)
- [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/i-m.zh-CN.md#orgad2025llms)
- [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>) · [书目](../references/i-m.zh-CN.md#meng2022mass)
- [SUPERB：语音处理通用性能基准](<https://arxiv.org/abs/2105.01051>) · [书目](../references/s-z.zh-CN.md#yang2021superb)
- [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>) · [书目](../references/s-z.zh-CN.md#shi2026tracerouter)

</details>

<a id="sec-4-1"></a>

## 4.1 · 通过提示与解码激发知识

在一组事实上选出的提示或解码规则，能否在不给出答案的情况下改善另一组事实的回忆？

<details>
<summary>本节引用（42）</summary>

- [用于改进 ChatGPT 提示工程的提示模式目录](<https://arxiv.org/abs/2302.11382>) · [书目](../references/a-d.zh-CN.md#white2023prompt)
- [基于大语言模型的自主智能体综述](../references/a-d.zh-CN.md#wang2024survey)
- [激活引导解码：通过双向隐藏状态干预缓解大型视觉语言模型的幻觉](../references/a-d.zh-CN.md#su2025activation)
- [ACTR：对齐思考过程与回答，提升推理型大语言模型的多语言安全性](<https://arxiv.org/abs/2609.37054>) · [书目](../references/a-d.zh-CN.md#zhang2026actr)
- [ARN：叙事文本中的类比推理](../references/a-d.zh-CN.md#sourati2024arn)
- [AtomThink：通过原子步骤推理实现多模态慢思考](../references/a-d.zh-CN.md#xiang2026atomthink)
- [AutoGen：通过多智能体对话构建新一代大语言模型应用](<https://arxiv.org/abs/2308.08155>) · [书目](../references/a-d.zh-CN.md#wu2023autogen)
- [CAMEL：通过可相互通信的智能体探索大语言模型社会的“心智”](../references/a-d.zh-CN.md#li2023camel)
- [思维链提示能引出大语言模型的推理能力](../references/a-d.zh-CN.md#wei2022chain)
- [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>) · [书目](../references/a-d.zh-CN.md#shi2026correct)
- [统一多模态模型中的理解能否指导生成？从分析到未来方向](../references/a-d.zh-CN.md#niu2026does)
- [DoLa：通过对比不同层进行解码，提升大语言模型输出的事实性](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>) · [书目](../references/a-d.zh-CN.md#chuang2024dola)
- [大语言模型中涌现的类比推理](../references/e-h.zh-CN.md#webb2023emergent)
- [EmoRSS：缓解大语言模型中由情绪诱发的过度拒答](<https://arxiv.org/abs/2610.04998>) · [书目](../references/e-h.zh-CN.md#miao2026emorss)
- [EviCast：通过共享的回答校准预测检索收益](<https://arxiv.org/abs/2611.02387>) · [书目](../references/e-h.zh-CN.md#wang2026evicast)
- [大语言模型中的功能向量](<https://arxiv.org/abs/2310.15213>) · [书目](../references/e-h.zh-CN.md#todd2024function)
- [思维图：利用大语言模型解决复杂问题](../references/e-h.zh-CN.md#besta2024graph)
- [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>) · [书目](../references/e-h.zh-CN.md#jiang2020can)
- [人类类比引导通过激活跨领域知识提升大语言模型的表现](../references/e-h.zh-CN.md#larraz2026human)
- [上下文学习与归纳头](<https://arxiv.org/abs/2209.11895>) · [书目](../references/i-m.zh-CN.md#olsson2022context)
- [上下文学习会形成任务向量](../references/i-m.zh-CN.md#hendel2023context)
- [大语言模型的知识边界：综述](<https://aclanthology.org/2025.acl-long.256/>) · [书目](../references/i-m.zh-CN.md#li2025knowledge)
- [标签词是锚点：从信息流角度理解上下文学习](../references/i-m.zh-CN.md#wang2023label)
- [语言模型是少样本学习器](../references/i-m.zh-CN.md#brown2020language)
- [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>) · [书目](../references/i-m.zh-CN.md#petroni2019language)
- [语言模型并非总会说出其所想：思维链提示中不忠实的解释](../references/i-m.zh-CN.md#turpin2023language)
- [将大语言模型用作类比推理器](../references/i-m.zh-CN.md#yasunaga2024large)
- [更大规模的语言模型以不同方式进行上下文学习](<https://arxiv.org/abs/2303.03846>) · [书目](../references/i-m.zh-CN.md#wei2023largericl)
- [让我们逐步验证](../references/i-m.zh-CN.md#lightman2024verify)
- [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>) · [书目](../references/i-m.zh-CN.md#elazar2021consistency)
- [使用 MATH 数据集评测数学解题能力](<https://arxiv.org/abs/2103.03874>) · [书目](../references/i-m.zh-CN.md#hendrycks2021measuring)
- [通过视觉对比解码缓解大型视觉语言模型的物体幻觉](../references/i-m.zh-CN.md#leng2024vcd)
- [穿越迷宫：思维链推理的进展、前沿与未来综述](../references/n-r.zh-CN.md#chu2024navigate)
- [预训练、提示与预测：自然语言处理提示方法的系统综述](../references/n-r.zh-CN.md#liu2023pre)
- [ReAct：让语言模型协同进行推理与行动](<https://arxiv.org/abs/2210.03629>) · [书目](../references/n-r.zh-CN.md#yao2023react)
- [推理还是背诵？通过反事实任务探索语言模型的能力与局限](../references/n-r.zh-CN.md#wu2024reasoning)
- [Reflexion：通过言语强化学习构建语言智能体](../references/n-r.zh-CN.md#shinn2023reflexion)
- [重新思考示例的作用：什么让上下文学习奏效？](<https://doi.org/10.18653/v1/2022.emnlp-main.759>) · [书目](../references/n-r.zh-CN.md#min2022demonstrations)
- [提升推理能力时，最优地扩展大语言模型的测试时计算量可能比增加参数更有效](../references/s-z.zh-CN.md#snell2025compute)
- [自洽性提升语言模型的思维链推理能力](<https://arxiv.org/abs/2203.11171>) · [书目](../references/s-z.zh-CN.md#wang2022self)
- [神经文本生成中的退化现象探析](<https://arxiv.org/abs/1904.09751>) · [书目](../references/s-z.zh-CN.md#holtzman2019curious)
- [思维树：利用大语言模型审慎求解问题](../references/s-z.zh-CN.md#yao2023tree)

</details>

<a id="sec-4-2"></a>

## 4.2 · 为冻结表征构建任务读出器

编码器冻结后，新的读出器需要哪些标签或配对样本才能完成预测？

<details>
<summary>本节引用（40）</summary>

- [遗忘式探测：通过遗忘式反事实解释模型行为](../references/a-d.zh-CN.md#elazar2021amnesic)
- [ContractLens：利用潜在安全知识检测恶意智能合约](<https://arxiv.org/abs/2610.04992>) · [书目](../references/a-d.zh-CN.md#miao2026contractlens)
- [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>) · [书目](../references/a-d.zh-CN.md#hewitt2019designing)
- [DGS-Net：通过蒸馏引导的梯度修正微调 CLIP，用于检测 AI 生成图像](<https://arxiv.org/abs/2511.13108>) · [书目](../references/a-d.zh-CN.md#lksurvey2x12)
- [DINOv3](<https://arxiv.org/abs/2508.10104>) · [书目](../references/a-d.zh-CN.md#simeoni2025dinov3)
- [DINOv3 超越专用检测器：用于图像取证的简洁基础模型基线](<https://arxiv.org/abs/2604.16083>) · [书目](../references/a-d.zh-CN.md#bui2026dinov3)
- [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>) · [书目](../references/a-d.zh-CN.md#burns2022discovering)
- [DNA：揭示通用的潜在伪造知识](<https://arxiv.org/abs/2601.22515>) · [书目](../references/a-d.zh-CN.md#dou2026dna)
- [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>) · [书目](../references/e-h.zh-CN.md#belrose2023eliciting)
- [在草堆里寻找神经元：稀疏探针案例研究](<https://openreview.net/forum?id=JYs1R9IMJr>) · [书目](../references/e-h.zh-CN.md#gurnee2023finding)
- [视觉基础编码器本身就能充当少样本异常检测器](../references/e-h.zh-CN.md#zhai2026foundation)
- [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>) · [书目](../references/e-h.zh-CN.md#guo2026hub)
- [ImageBind：用一个嵌入空间联结多种模态](../references/i-m.zh-CN.md#girdhar2023imagebind)
- [用信息论探针研究语言结构](../references/i-m.zh-CN.md#pimentel2020information)
- [基于最小描述长度的信息论探测](<https://aclanthology.org/2020.emnlp-main.14/>) · [书目](../references/i-m.zh-CN.md#voita2020information)
- [解释 GPT：Logit Lens（输出分数透镜）](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>) · [书目](../references/i-m.zh-CN.md#nostalgebraist2020logitlens)
- [语言模型实现了简单的 Word2Vec 式向量运算](../references/i-m.zh-CN.md#merullo2024language)
- [语言模型能够表征空间与时间](<https://arxiv.org/abs/2310.02207>) · [书目](../references/i-m.zh-CN.md#gurnee2024language)
- [LanguageBind：通过基于语言的语义对齐，将视频–语言预训练扩展到 N 种模态](../references/i-m.zh-CN.md#zhu2024languagebind)
- [挖掘潜在异常知识：揭示视觉语言模型中稀疏分布的敏感神经元](<https://arxiv.org/abs/2604.07802>) · [书目](../references/i-m.zh-CN.md#li2026latent)
- [从自然语言监督中学习可迁移的视觉模型](<https://arxiv.org/abs/2103.00020>) · [书目](../references/i-m.zh-CN.md#radford2021learning)
- [Transformer 语言模型中关系解码的线性特性](../references/i-m.zh-CN.md#hernandez2024linearity)
- [从内部审视大语言模型安全：利用内部表征检测有害内容](../references/i-m.zh-CN.md#jiao2026llm)
- [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/i-m.zh-CN.md#orgad2025llms)
- [LoRA：大语言模型的低秩适配](<https://arxiv.org/abs/2106.09685>) · [书目](../references/i-m.zh-CN.md#hu2021lora)
- [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>) · [书目](../references/n-r.zh-CN.md#ghandeharioun2024patchscopes)
- [PRAM：通过分部件推理激发潜在多模态知识](<https://arxiv.org/abs/2611.34640>) · [书目](../references/n-r.zh-CN.md#chen2026pramactivatinglatentmultimodal)
- [探测视觉基础模型的三维感知能力](<https://arxiv.org/abs/2404.08636>) · [书目](../references/n-r.zh-CN.md#el2024probing)
- [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/n-r.zh-CN.md#ravichander2021probing)
- [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#huben2024sparse)
- [SUPERB：语音处理通用性能基准](<https://arxiv.org/abs/2105.01051>) · [书目](../references/s-z.zh-CN.md#yang2021superb)
- [真值的几何结构：大语言模型对真假陈述数据的表征中涌现的线性结构](<https://arxiv.org/abs/2310.06824>) · [书目](../references/s-z.zh-CN.md#marks2023geometry)
- [大语言模型的内部状态知道它何时在说谎](../references/s-z.zh-CN.md#azaria2023internal)
- [线性表征假说与大语言模型的几何结构](<https://arxiv.org/abs/2311.03658>) · [书目](../references/s-z.zh-CN.md#park2023linear)
- [语义枢纽假说：语言模型跨语言和模态共享语义表征](../references/s-z.zh-CN.md#wu2025semantic)
- [基于字典学习的 Transformer 可视化：将上下文化嵌入表示为 Transformer 因子的线性叠加](../references/s-z.zh-CN.md#yun2021dictionary)
- [TruthX：在真实性表征空间中编辑大语言模型以缓解幻觉](../references/s-z.zh-CN.md#zhang-etal-2024-truthx)
- [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>) · [书目](../references/s-z.zh-CN.md#alain2016understanding)
- [V-FIND：揭示视频伪造检测器中编码的内在伪造知识](<https://arxiv.org/abs/2608.03008>) · [书目](../references/s-z.zh-CN.md#kan2026v)
- [单个向量究竟能装下什么？探测句子嵌入中的语言属性](<https://aclanthology.org/P18-1198/>) · [书目](../references/s-z.zh-CN.md#conneau2018cramsinglevectorprobing)

</details>

<a id="sec-4-3"></a>

## 4.3 · 干预神经元、特征与子空间

能够检测某个概念的激活方向，也能控制模型如何表达这个概念吗？

<details>
<summary>本节引用（57）</summary>

- [通过缩放激活来引导和解释语言模型](../references/a-d.zh-CN.md#stoehr2024activation)
- [掩码扩散语言模型的激活引导](<https://arxiv.org/abs/2512.24143>) · [书目](../references/a-d.zh-CN.md#shnaidman2025activation)
- [遗忘式探测：通过遗忘式反事实解释模型行为](../references/a-d.zh-CN.md#elazar2021amnesic)
- [分析引导向量的安全隐患](../references/a-d.zh-CN.md#li2026analysing)
- [ASGuard：通过缩放激活缓解定向越狱攻击](../references/a-d.zh-CN.md#park2026asguard)
- [AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>) · [书目](../references/a-d.zh-CN.md#wu2025axbench)
- [BBQ：手工构建的问答偏见评测基准](../references/a-d.zh-CN.md#parrish2022bbq)
- [CAST：利用图像描述引导视觉注意力，缓解大型视觉语言模型的物体幻觉](<https://arxiv.org/abs/2605.04641>) · [书目](../references/a-d.zh-CN.md#li2026cast)
- [通过稀疏中介实现因果激活引导](../references/a-d.zh-CN.md#doan2026causal)
- [面向多语言模型的跨语言激活引导](<https://arxiv.org/abs/2601.16390>) · [书目](../references/a-d.zh-CN.md#pokharel2026cross)
- [沿网络深度引导激活以提升语言模型的诚实性](<https://arxiv.org/abs/2512.07667>) · [书目](../references/a-d.zh-CN.md#goral2025depth)
- [发现大型音频语言模型中的情绪敏感神经元并验证其因果作用](../references/a-d.zh-CN.md#zhao2026discovering)
- [定位能够指导编辑吗？语言模型中基于因果关系的定位与知识编辑之间的意外差异](../references/a-d.zh-CN.md#hase2023does)
- [通过神经元激活差异分析增强思维链推理](../references/e-h.zh-CN.md#tang2025enhancing)
- [评估并调控多模态大语言模型的模态偏好](<https://proceedings.mlr.press/v306/zhang26ed.html>) · [书目](../references/e-h.zh-CN.md#chen2025modality)
- [评估特征引导：以缓解社会偏见为例](<https://www.anthropic.com/research/evaluating-feature-steering>) · [书目](../references/e-h.zh-CN.md#durmus2024steering)
- [探索语言模型的自我修复](<https://arxiv.org/abs/2402.15390>) · [书目](../references/e-h.zh-CN.md#rushing2024explorations)
- [寻找基于预训练 Transformer 的语言模型中的技能神经元](../references/e-h.zh-CN.md#wang2022finding)
- [大语言模型中的功能向量](<https://arxiv.org/abs/2310.15213>) · [书目](../references/e-h.zh-CN.md#todd2024function)
- [Gemma 2：在实用的参数规模下改进开放语言模型](<https://arxiv.org/abs/2408.00118>) · [书目](../references/e-h.zh-CN.md#team2024gemma)
- [全局演化引导：利用跨层一致性改进激活引导控制](<https://arxiv.org/abs/2603.12298>) · [书目](../references/e-h.zh-CN.md#jiang2026global)
- [H-Neurons：论大语言模型中幻觉相关神经元的存在、影响与起源](<https://arxiv.org/abs/2512.01797>) · [书目](../references/e-h.zh-CN.md#gao2025h)
- [模仿真实：通过兼顾注意力与真实性引导的增强方法，缓解大型视觉语言模型的幻觉](../references/i-m.zh-CN.md#ren2026imitating)
- [上下文学习会形成任务向量](../references/i-m.zh-CN.md#hendel2023context)
- [推理时干预：引出语言模型的真实答案](../references/i-m.zh-CN.md#li2023inference)
- [这是你在寻找的子空间吗？子空间激活修补中的可解释性错觉](../references/i-m.zh-CN.md#makelov2024subspace)
- [预训练 Transformer 中的知识神经元](<https://aclanthology.org/2022.acl-long.581/>) · [书目](../references/i-m.zh-CN.md#dai2022knowledge)
- [LEACE：以闭式解实现完全的线性概念擦除](../references/i-m.zh-CN.md#belrose2023leace)
- [学习大语言模型激活的生成式元模型](<https://proceedings.mlr.press/v306/luo26d.html>) · [书目](../references/i-m.zh-CN.md#luo2026learning)
- [大语言模型分别编码有害性和拒答](../references/i-m.zh-CN.md#zhao2025harmrefusal)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [流形引导揭示神经网络表征与行为共有的几何结构](<https://arxiv.org/abs/2605.05115>) · [书目](../references/i-m.zh-CN.md#wurgaft2026manifold)
- [记忆注入：在推理阶段纠正 Transformer 语言模型的多跳推理错误](../references/i-m.zh-CN.md#sakarvadia2023memory)
- [论大语言模型中的关系特异性神经元](../references/n-r.zh-CN.md#liu2025relation)
- [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>) · [书目](../references/n-r.zh-CN.md#ghandeharioun2024patchscopes)
- [大语言模型的个性化引导：通过双向偏好优化获得通用引导向量](../references/n-r.zh-CN.md#cao2024personalized)
- [保留还是修改？面向文本引导图像编辑的上下文感知评估，权衡保留与修改](../references/n-r.zh-CN.md#kim2025preserve)
- [ReFT：语言模型的表征微调](../references/n-r.zh-CN.md#wu2024reft)
- [语言模型的拒答行为由单一方向介导](../references/n-r.zh-CN.md#arditi2024refusal)
- [重复神经元：语言模型如何生成重复内容？](../references/n-r.zh-CN.md#hiraoka2025repetition)
- [表征工程：一种自上而下研究人工智能透明性的方法](<https://arxiv.org/abs/2310.01405>) · [书目](../references/n-r.zh-CN.md#zou2023representation)
- [SafeNexus：发现并引导多模态大语言模型中跨模态通用的安全神经元](<https://arxiv.org/abs/2607.28969>) · [书目](../references/s-z.zh-CN.md#yu2026safenexus)
- [规模化探索单义性：从 Claude 3 Sonnet 中提取可解释特征](<https://arxiv.org/abs/2605.29358>) · [书目](../references/s-z.zh-CN.md#templeton2026scaling)
- [区分语言与思维：激活修补揭示 Transformer 中语言无关的概念表征](../references/s-z.zh-CN.md#dumas2025separating)
- [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#huben2024sparse)
- [通过激活工程引导语言模型](<https://arxiv.org/abs/2308.10248>) · [书目](../references/s-z.zh-CN.md#turner2023steering)
- [通过对比式激活加法引导 Llama 2](../references/s-z.zh-CN.md#rimsky2024steering)
- [通过稀疏自编码器引导大型视觉语言模型以缓解幻觉](<https://arxiv.org/abs/2505.16146>) · [书目](../references/s-z.zh-CN.md#hua2025steering)
- [当引导偏离方向：语言模型引导的可靠性挑战](../references/s-z.zh-CN.md#da2025steering)
- [强化目标语言特征：基于稀疏自编码器（SAE）的多语言推理引导](<https://arxiv.org/abs/2608.04904>) · [书目](../references/s-z.zh-CN.md#wang2026strengthening)
- [用于语言模型引导的圆柱表征假说](<https://proceedings.mlr.press/v306/gao26al.html>) · [书目](../references/s-z.zh-CN.md#gao2026cylindrical)
- [九头蛇效应：语言模型计算中涌现的自我修复](<https://arxiv.org/abs/2307.15771>) · [书目](../references/s-z.zh-CN.md#mcgrath2023hydra)
- [探索语言模型激活修补的最佳实践：指标与方法](../references/s-z.zh-CN.md#zhang2024patching)
- [理解安全对齐：来自安全神经元的机制视角](../references/s-z.zh-CN.md#chen2026towards)
- [表征叠加的简化模型](<https://arxiv.org/abs/2209.10652>) · [书目](../references/s-z.zh-CN.md#elhage2022toy)
- [TruthX：在真实性表征空间中编辑大语言模型以缓解幻觉](../references/s-z.zh-CN.md#zhang-etal-2024-truthx)
- [YaPO：用于领域适配的可学习稀疏激活引导向量](../references/s-z.zh-CN.md#bounhar2026yapo)

</details>

<a id="sec-4-4"></a>

## 4.4 · 调控跨层信息流

如果把事实信号提前送到较浅层，模型能否及时用它完成下一步推断？

<details>
<summary>本节引用（34）</summary>

- [激活引导解码：通过双向隐藏状态干预缓解大型视觉语言模型的幻觉](../references/a-d.zh-CN.md#su2025activation)
- [CAST：利用图像描述引导视觉注意力，缓解大型视觉语言模型的物体幻觉](<https://arxiv.org/abs/2605.04641>) · [书目](../references/a-d.zh-CN.md#li2026cast)
- [刻画语言模型的事实回忆机制](../references/a-d.zh-CN.md#yu2023factualrecall)
- [CircuitSteer：利用稀疏自编码器回路实现几何对齐的多层引导](<https://arxiv.org/abs/2608.05732>) · [书目](../references/a-d.zh-CN.md#saadatinia2026circuitsteer)
- [DeepSeek-V3 技术报告](<https://arxiv.org/abs/2412.19437>) · [书目](../references/a-d.zh-CN.md#liu2024deepseek)
- [沿网络深度引导激活以提升语言模型的诚实性](<https://arxiv.org/abs/2512.07667>) · [书目](../references/a-d.zh-CN.md#goral2025depth)
- [剖析自回归语言模型如何回忆事实关联](../references/a-d.zh-CN.md#geva2023dissecting)
- [利用动态多模态激活引导缓解大型视觉语言模型的幻觉](<https://arxiv.org/abs/2602.21704>) · [书目](../references/a-d.zh-CN.md#yin2026dynamic)
- [评估并调控多模态大语言模型的模态偏好](<https://proceedings.mlr.press/v306/zhang26ed.html>) · [书目](../references/e-h.zh-CN.md#chen2025modality)
- [全局演化引导：利用跨层一致性改进激活引导控制](<https://arxiv.org/abs/2603.12298>) · [书目](../references/e-h.zh-CN.md#jiang2026global)
- [跳转得太晚：探索大语言模型回答多跳问题的局限](../references/e-h.zh-CN.md#biran2024hopping)
- [用假设检验审视大语言模型的回路假说](../references/e-h.zh-CN.md#shi2024hypothesis)
- [通过回路熔断机制改善对齐与鲁棒性](../references/i-m.zh-CN.md#zou2024circuitbreakers)
- [真实模型中的可解释性：GPT-2 Small 识别间接宾语的回路](<https://arxiv.org/abs/2211.00593>) · [书目](../references/i-m.zh-CN.md#wang2022interpretability)
- [预训练 Transformer 中的知识回路](../references/i-m.zh-CN.md#yao2024knowledgecircuits)
- [移动安全屏障：以动态路由实现抵御白盒攻击的自适应对齐](<https://arxiv.org/abs/2608.02674>) · [书目](../references/i-m.zh-CN.md#li2026moving)
- [通过动态组合激活引导大语言模型的多种属性](../references/i-m.zh-CN.md#scalena2024multi)
- [没有单一的神经元故障点：以分布式安全对齐应对白盒攻击](<https://arxiv.org/abs/2608.01414>) · [书目](../references/n-r.zh-CN.md#xie2026no)
- [一个锚点，统一对齐：大型视觉语言模型的多语言与多模态安全对齐](<https://arxiv.org/abs/2607.27917>) · [书目](../references/n-r.zh-CN.md#shi2026one)
- [超大规模神经网络：稀疏门控的混合专家层](<https://arxiv.org/abs/1701.06538>) · [书目](../references/n-r.zh-CN.md#shazeer2017outrageously)
- [Precise Shield：通过神经元级引导解释和对齐视觉大语言模型的安全行为](<https://arxiv.org/abs/2604.08881>) · [书目](../references/n-r.zh-CN.md#shi2026precise)
- [Pythia：用于分析大语言模型训练过程与规模变化的模型套件](../references/n-r.zh-CN.md#biderman2023pythia)
- [重新审视回路熔断机制的鲁棒对齐](<https://arxiv.org/abs/2407.15902>) · [书目](../references/n-r.zh-CN.md#schwinn2024revisiting)
- [丰富的知识来源带来复杂的知识冲突：重新校准模型以反映相互矛盾的证据](../references/n-r.zh-CN.md#chen2022rich)
- [SafeNeuron：大语言模型的神经元级安全对齐](<https://arxiv.org/abs/2602.12158>) · [书目](../references/s-z.zh-CN.md#wang2026safeneuron)
- [已对齐大语言模型中的安全层：保障大语言模型安全的关键](../references/s-z.zh-CN.md#li2025safety)
- [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#marks2025sparse)
- [通过基于稀疏自编码器（SAE）的表征工程引导大语言模型的知识选择行为](../references/s-z.zh-CN.md#zhao2025steering)
- [利用引导向量场实现大语言模型推理阶段的上下文感知控制](<https://arxiv.org/abs/2602.01654>) · [书目](../references/s-z.zh-CN.md#li2026steering)
- [Switch Transformers：通过简单高效的稀疏机制将模型扩展至万亿参数](../references/s-z.zh-CN.md#fedus2022switch)
- [九头蛇效应：语言模型计算中涌现的自我修复](<https://arxiv.org/abs/2307.15771>) · [书目](../references/s-z.zh-CN.md#mcgrath2023hydra)
- [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>) · [书目](../references/s-z.zh-CN.md#shi2026tracerouter)
- [智能体记忆内部发生了什么？从涌现到诊断的回路分析](<https://arxiv.org/abs/2605.03354>) · [书目](../references/s-z.zh-CN.md#mao2026happens)
- [谁在架起安全之桥？识别并定向干预跨语言共享的安全通路](<https://arxiv.org/abs/2608.09095>) · [书目](../references/s-z.zh-CN.md#miao2026bridges)

</details>

<a id="sec-4-5"></a>

## 4.5 · 通过训练激发已有知识与获取新知识

训练前的检查点能否在另一种条件下解决同一问题，这轮训练又提供了哪些新信息？

<details>
<summary>本节引用（34）</summary>

- [从机制上理解对齐算法：以 DPO 和毒性为例](<https://arxiv.org/abs/2401.01967>) · [书目](../references/a-d.zh-CN.md#lee2024mechanistic)
- [遗忘式探测：通过遗忘式反事实解释模型行为](../references/a-d.zh-CN.md#elazar2021amnesic)
- [利用电机电流信号监测机电驱动系统中的轴承损伤：用于数据驱动分类的基准数据集](../references/a-d.zh-CN.md#lessmeier2016condition)
- [构造性回路放大：通过定向更新子网络改善大语言模型的数学推理](<https://arxiv.org/abs/2512.16914>) · [书目](../references/a-d.zh-CN.md#prakash2025constructive)
- [DeepSeekMath：拓展开放语言模型的数学推理边界](<https://arxiv.org/abs/2402.03300>) · [书目](../references/a-d.zh-CN.md#shao2024deepseekmath)
- [直接偏好优化：你的语言模型其实也是奖励模型](../references/a-d.zh-CN.md#rafailov2023direct)
- [强化学习真的能激发大语言模型超越基座模型的推理能力吗？](../references/a-d.zh-CN.md#yue2025rlvr)
- [编辑语言模型中的事实性知识](../references/e-h.zh-CN.md#de2021editing)
- [评估并调控多模态大语言模型的模态偏好](<https://proceedings.mlr.press/v306/zhang26ed.html>) · [书目](../references/e-h.zh-CN.md#chen2025modality)
- [大规模快速模型编辑](<https://arxiv.org/abs/2110.11309>) · [书目](../references/e-h.zh-CN.md#mitchell2021fast)
- [微调后的语言模型是零样本学习器](<https://arxiv.org/abs/2109.01652>) · [书目](../references/e-h.zh-CN.md#wei2021finetuned)
- [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>) · [书目](../references/e-h.zh-CN.md#jiang2020can)
- [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>) · [书目](../references/i-m.zh-CN.md#petroni2019language)
- [利用人类反馈学习生成摘要](../references/i-m.zh-CN.md#stiennon2020learning)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [LoRA 学得更少，也忘得更少](<https://arxiv.org/abs/2405.09673>) · [书目](../references/i-m.zh-CN.md#biderman2024lora)
- [LoRA：大语言模型的低秩适配](<https://arxiv.org/abs/2106.09685>) · [书目](../references/i-m.zh-CN.md#hu2021lora)
- [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>) · [书目](../references/i-m.zh-CN.md#meng2022mass)
- [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>) · [书目](../references/i-m.zh-CN.md#elazar2021consistency)
- [大规模基于记忆的模型编辑](../references/i-m.zh-CN.md#mitchell2022serac)
- [模型规范中期训练：改善对齐训练的泛化能力](<https://arxiv.org/abs/2605.02087>) · [书目](../references/i-m.zh-CN.md#lksurvey2x26)
- [融合物理知识的机器学习](../references/n-r.zh-CN.md#karniadakis2021physics)
- [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/n-r.zh-CN.md#ravichander2021probing)
- [通过反向传播编程：微调大语言模型时，一条指令可抵一百个示例](../references/n-r.zh-CN.md#cook2026programming)
- [ProRL：延长强化学习训练可拓展大语言模型的推理边界](../references/n-r.zh-CN.md#liu2026prorl)
- [Qwen2.5 技术报告](<https://arxiv.org/abs/2412.15115>) · [书目](../references/n-r.zh-CN.md#qwen2025qwen25technicalreport)
- [ReFT：语言模型的表征微调](../references/n-r.zh-CN.md#wu2024reft)
- [重新审视大语言模型推理中的强化学习：稀疏策略选择，而非能力学习](<https://arxiv.org/abs/2605.06241>) · [书目](../references/n-r.zh-CN.md#akgul2026rethinking)
- [通过人类反馈强化学习训练有用且无害的助手](<https://arxiv.org/abs/2204.05862>) · [书目](../references/s-z.zh-CN.md#bai2022training)
- [利用人类反馈训练语言模型遵循指令](../references/s-z.zh-CN.md#ouyang2022training)
- [训练大语言模型在连续潜在空间中推理](<https://arxiv.org/abs/2412.06769>) · [书目](../references/s-z.zh-CN.md#hao2024training)
- [揭示并应对大语言模型中的伪遗忘](../references/s-z.zh-CN.md#sun2025unveiling)
- [从弱到强的泛化：用弱监督引出强能力](<https://arxiv.org/abs/2312.09390>) · [书目](../references/s-z.zh-CN.md#burns2024weak)
- [谁在架起安全之桥？识别并定向干预跨语言共享的安全通路](<https://arxiv.org/abs/2608.09095>) · [书目](../references/s-z.zh-CN.md#miao2026bridges)

</details>

## 论文中的图表

<a id="fig7"></a>

### 图 7 · 知识激发与调控

<a id="table6"></a>

### 表 6 · 知识激发与调控方法

<details>
<summary>本节引用（45）</summary>

- [ACTR：对齐思考过程与回答，提升推理型大语言模型的多语言安全性](<https://arxiv.org/abs/2609.37054>) · [书目](../references/a-d.zh-CN.md#zhang2026actr)
- [CAMEL：通过可相互通信的智能体探索大语言模型社会的“心智”](../references/a-d.zh-CN.md#li2023camel)
- [思维链提示能引出大语言模型的推理能力](../references/a-d.zh-CN.md#wei2022chain)
- [ContractLens：利用潜在安全知识检测恶意智能合约](<https://arxiv.org/abs/2610.04992>) · [书目](../references/a-d.zh-CN.md#miao2026contractlens)
- [DINOv3 超越专用检测器：用于图像取证的简洁基础模型基线](<https://arxiv.org/abs/2604.16083>) · [书目](../references/a-d.zh-CN.md#bui2026dinov3)
- [直接偏好优化：你的语言模型其实也是奖励模型](../references/a-d.zh-CN.md#rafailov2023direct)
- [DNA：揭示通用的潜在伪造知识](<https://arxiv.org/abs/2601.22515>) · [书目](../references/a-d.zh-CN.md#dou2026dna)
- [DoLa：通过对比不同层进行解码，提升大语言模型输出的事实性](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>) · [书目](../references/a-d.zh-CN.md#chuang2024dola)
- [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>) · [书目](../references/e-h.zh-CN.md#belrose2023eliciting)
- [EmoRSS：缓解大语言模型中由情绪诱发的过度拒答](<https://arxiv.org/abs/2610.04998>) · [书目](../references/e-h.zh-CN.md#miao2026emorss)
- [微调后的语言模型是零样本学习器](<https://arxiv.org/abs/2109.01652>) · [书目](../references/e-h.zh-CN.md#wei2021finetuned)
- [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>) · [书目](../references/e-h.zh-CN.md#guo2026hub)
- [通过回路熔断机制改善对齐与鲁棒性](../references/i-m.zh-CN.md#zou2024circuitbreakers)
- [推理时干预：引出语言模型的真实答案](../references/i-m.zh-CN.md#li2023inference)
- [解释 GPT：Logit Lens（输出分数透镜）](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>) · [书目](../references/i-m.zh-CN.md#nostalgebraist2020logitlens)
- [语言模型是少样本学习器](../references/i-m.zh-CN.md#brown2020language)
- [大语言模型是零样本推理器](../references/i-m.zh-CN.md#kojima2022large)
- [挖掘潜在异常知识：揭示视觉语言模型中稀疏分布的敏感神经元](<https://arxiv.org/abs/2604.07802>) · [书目](../references/i-m.zh-CN.md#li2026latent)
- [LEACE：以闭式解实现完全的线性概念擦除](../references/i-m.zh-CN.md#belrose2023leace)
- [学习大语言模型激活的生成式元模型](<https://proceedings.mlr.press/v306/luo26d.html>) · [书目](../references/i-m.zh-CN.md#luo2026learning)
- [让我们逐步验证](../references/i-m.zh-CN.md#lightman2024verify)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>) · [书目](../references/i-m.zh-CN.md#meng2022mass)
- [通过视觉对比解码缓解大型视觉语言模型的物体幻觉](../references/i-m.zh-CN.md#leng2024vcd)
- [移动安全屏障：以动态路由实现抵御白盒攻击的自适应对齐](<https://arxiv.org/abs/2608.02674>) · [书目](../references/i-m.zh-CN.md#li2026moving)
- [没有单一的神经元故障点：以分布式安全对齐应对白盒攻击](<https://arxiv.org/abs/2608.01414>) · [书目](../references/n-r.zh-CN.md#xie2026no)
- [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>) · [书目](../references/n-r.zh-CN.md#ghandeharioun2024patchscopes)
- [PRAM：通过分部件推理激发潜在多模态知识](<https://arxiv.org/abs/2611.34640>) · [书目](../references/n-r.zh-CN.md#chen2026pramactivatinglatentmultimodal)
- [ReAct：让语言模型协同进行推理与行动](<https://arxiv.org/abs/2210.03629>) · [书目](../references/n-r.zh-CN.md#yao2023react)
- [Reflexion：通过言语强化学习构建语言智能体](../references/n-r.zh-CN.md#shinn2023reflexion)
- [ReFT：语言模型的表征微调](../references/n-r.zh-CN.md#wu2024reft)
- [语言模型的拒答行为由单一方向介导](../references/n-r.zh-CN.md#arditi2024refusal)
- [表征工程：一种自上而下研究人工智能透明性的方法](<https://arxiv.org/abs/2310.01405>) · [书目](../references/n-r.zh-CN.md#zou2023representation)
- [重新审视大语言模型推理中的强化学习：稀疏策略选择，而非能力学习](<https://arxiv.org/abs/2605.06241>) · [书目](../references/n-r.zh-CN.md#akgul2026rethinking)
- [SafeNexus：发现并引导多模态大语言模型中跨模态通用的安全神经元](<https://arxiv.org/abs/2607.28969>) · [书目](../references/s-z.zh-CN.md#yu2026safenexus)
- [Safety Kernel：面向大语言模型跨语言防御的机制对齐](<https://arxiv.org/abs/2610.24614>) · [书目](../references/s-z.zh-CN.md#xie2026safety)
- [自洽性提升语言模型的思维链推理能力](<https://arxiv.org/abs/2203.11171>) · [书目](../references/s-z.zh-CN.md#wang2022self)
- [通过激活工程引导语言模型](<https://arxiv.org/abs/2308.10248>) · [书目](../references/s-z.zh-CN.md#turner2023steering)
- [通过对比式激活加法引导 Llama 2](../references/s-z.zh-CN.md#rimsky2024steering)
- [SUPERB：语音处理通用性能基准](<https://arxiv.org/abs/2105.01051>) · [书目](../references/s-z.zh-CN.md#yang2021superb)
- [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>) · [书目](../references/s-z.zh-CN.md#shi2026tracerouter)
- [利用人类反馈训练语言模型遵循指令](../references/s-z.zh-CN.md#ouyang2022training)
- [思维树：利用大语言模型审慎求解问题](../references/s-z.zh-CN.md#yao2023tree)
- [TruthX：在真实性表征空间中编辑大语言模型以缓解幻觉](../references/s-z.zh-CN.md#zhang-etal-2024-truthx)
- [V-FIND：揭示视频伪造检测器中编码的内在伪造知识](<https://arxiv.org/abs/2608.03008>) · [书目](../references/s-z.zh-CN.md#kan2026v)

</details>

<a id="fig8"></a>

### 图 8 · 从冻结表征中读出信息

<a id="fig9"></a>

### 图 9 · 局部干预与跨层干预

---

[← 发现与验证](03-discovery.zh-CN.md) · [迁移与融合 →](05-transfer.zh-CN.md)
