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

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [004](../references/001-100.zh-CN.md#ref-004) · [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>)
- [011](../references/001-100.zh-CN.md#ref-011) · [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>)
- [028](../references/001-100.zh-CN.md#ref-028) · [DoLa：通过对比不同层进行解码，提升大语言模型输出的事实性](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>)
- [076](../references/001-100.zh-CN.md#ref-076) · [SUPERB：语音处理通用性能基准](<https://arxiv.org/abs/2105.01051>)
- 083 · [推理时干预：引出语言模型的真实答案](../references/001-100.zh-CN.md#ref-083)
- [088](../references/001-100.zh-CN.md#ref-088) · [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>)
- [089](../references/001-100.zh-CN.md#ref-089) · [微调后的语言模型是零样本学习器](<https://arxiv.org/abs/2109.01652>)
- 125 · [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/101-200.zh-CN.md#ref-125)

</details>

<a id="sec-4-1"></a>

## 4.1 · 通过提示与解码激发知识

在一组事实上选出的提示或解码规则，能否在不给出答案的情况下改善另一组事实的回忆？

<details>
<summary>本节引用（42）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [012](../references/001-100.zh-CN.md#ref-012) · [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>)
- [017](../references/001-100.zh-CN.md#ref-017) · [大语言模型的知识边界：综述](<https://aclanthology.org/2025.acl-long.256/>)
- [028](../references/001-100.zh-CN.md#ref-028) · [DoLa：通过对比不同层进行解码，提升大语言模型输出的事实性](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>)
- [044](../references/001-100.zh-CN.md#ref-044) · [ReAct：让语言模型协同进行推理与行动](<https://arxiv.org/abs/2210.03629>)
- [052](../references/001-100.zh-CN.md#ref-052) · [大语言模型中的功能向量](<https://arxiv.org/abs/2310.15213>)
- [066](../references/001-100.zh-CN.md#ref-066) · [上下文学习与归纳头](<https://arxiv.org/abs/2209.11895>)
- 073 · [思维链提示能引出大语言模型的推理能力](../references/001-100.zh-CN.md#ref-073)
- 074 · [思维树：利用大语言模型审慎求解问题](../references/001-100.zh-CN.md#ref-074)
- [109](../references/101-200.zh-CN.md#ref-109) · [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>)
- [112](../references/101-200.zh-CN.md#ref-112) · [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>)
- 131 · [预训练、提示与预测：自然语言处理提示方法的系统综述](../references/101-200.zh-CN.md#ref-131)
- 132 · [提升推理能力时，最优地扩展大语言模型的测试时计算量可能比增加参数更有效](../references/101-200.zh-CN.md#ref-132)
- 142 · [语言模型并非总会说出其所想：思维链提示中不忠实的解释](../references/101-200.zh-CN.md#ref-142)
- [163](../references/101-200.zh-CN.md#ref-163) · [EviCast：通过共享的回答校准预测检索收益](<https://arxiv.org/abs/2611.02387>)
- 164 · [语言模型是少样本学习器](../references/101-200.zh-CN.md#ref-164)
- 165 · [标签词是锚点：从信息流角度理解上下文学习](../references/101-200.zh-CN.md#ref-165)
- [171](../references/101-200.zh-CN.md#ref-171) · [重新思考示例的作用：什么让上下文学习奏效？](<https://doi.org/10.18653/v1/2022.emnlp-main.759>)
- 192 · [统一多模态模型中的理解能否指导生成？从分析到未来方向](../references/101-200.zh-CN.md#ref-192)
- 217 · [穿越迷宫：思维链推理的进展、前沿与未来综述](../references/201-300.zh-CN.md#ref-217)
- [250](../references/201-300.zh-CN.md#ref-250) · [更大规模的语言模型以不同方式进行上下文学习](<https://arxiv.org/abs/2303.03846>)
- 251 · [Reflexion：通过言语强化学习构建语言智能体](../references/201-300.zh-CN.md#ref-251)
- 252 · [通过视觉对比解码缓解大型视觉语言模型的物体幻觉](../references/201-300.zh-CN.md#ref-252)
- [253](../references/201-300.zh-CN.md#ref-253) · [自洽性提升语言模型的思维链推理能力](<https://arxiv.org/abs/2203.11171>)
- 254 · [让我们逐步验证](../references/201-300.zh-CN.md#ref-254)
- 255 · [CAMEL：通过可相互通信的智能体探索大语言模型社会的“心智”](../references/201-300.zh-CN.md#ref-255)
- [262](../references/201-300.zh-CN.md#ref-262) · [EmoRSS：缓解大语言模型中由情绪诱发的过度拒答](<https://arxiv.org/abs/2610.04998>)
- [266](../references/201-300.zh-CN.md#ref-266) · [ACTR：对齐思考过程与回答，提升推理型大语言模型的多语言安全性](<https://arxiv.org/abs/2609.37054>)
- [268](../references/201-300.zh-CN.md#ref-268) · [用于改进 ChatGPT 提示工程的提示模式目录](<https://arxiv.org/abs/2302.11382>)
- 269 · [大语言模型中涌现的类比推理](../references/201-300.zh-CN.md#ref-269)
- 270 · [将大语言模型用作类比推理器](../references/201-300.zh-CN.md#ref-270)
- 271 · [ARN：叙事文本中的类比推理](../references/201-300.zh-CN.md#ref-271)
- 272 · [推理还是背诵？通过反事实任务探索语言模型的能力与局限](../references/201-300.zh-CN.md#ref-272)
- 273 · [上下文学习会形成任务向量](../references/201-300.zh-CN.md#ref-273)
- 274 · [基于大语言模型的自主智能体综述](../references/201-300.zh-CN.md#ref-274)
- [275](../references/201-300.zh-CN.md#ref-275) · [AutoGen：通过多智能体对话构建新一代大语言模型应用](<https://arxiv.org/abs/2308.08155>)
- 276 · [人类类比引导通过激活跨领域知识提升大语言模型的表现](../references/201-300.zh-CN.md#ref-276)
- 277 · [激活引导解码：通过双向隐藏状态干预缓解大型视觉语言模型的幻觉](../references/201-300.zh-CN.md#ref-277)
- [278](../references/201-300.zh-CN.md#ref-278) · [神经文本生成中的退化现象探析](<https://arxiv.org/abs/1904.09751>)
- 279 · [思维图：利用大语言模型解决复杂问题](../references/201-300.zh-CN.md#ref-279)
- 280 · [AtomThink：通过原子步骤推理实现多模态慢思考](../references/201-300.zh-CN.md#ref-280)
- [281](../references/201-300.zh-CN.md#ref-281) · [使用 MATH 数据集评测数学解题能力](<https://arxiv.org/abs/2103.03874>)

</details>

<a id="sec-4-2"></a>

## 4.2 · 为冻结表征构建任务读出器

编码器冻结后，新的读出器需要哪些标签或配对样本才能完成预测？

<details>
<summary>本节引用（41）</summary>

- [003](../references/001-100.zh-CN.md#ref-003) · [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>)
- [013](../references/001-100.zh-CN.md#ref-013) · [语言模型能够表征空间与时间](<https://arxiv.org/abs/2310.02207>)
- [024](../references/001-100.zh-CN.md#ref-024) · [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>)
- [025](../references/001-100.zh-CN.md#ref-025) · [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>)
- [026](../references/001-100.zh-CN.md#ref-026) · [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)
- [031](../references/001-100.zh-CN.md#ref-031) · [从自然语言监督中学习可迁移的视觉模型](<https://arxiv.org/abs/2103.00020>)
- [035](../references/001-100.zh-CN.md#ref-035) · [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>)
- [053](../references/001-100.zh-CN.md#ref-053) · [探测视觉基础模型的三维感知能力](<https://arxiv.org/abs/2404.08636>)
- [056](../references/001-100.zh-CN.md#ref-056) · [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [059](../references/001-100.zh-CN.md#ref-059) · [基于最小描述长度的信息论探测](<https://aclanthology.org/2020.emnlp-main.14/>)
- [062](../references/001-100.zh-CN.md#ref-062) · [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>)
- [075](../references/001-100.zh-CN.md#ref-075) · [ContractLens：利用潜在安全知识检测恶意智能合约](<https://arxiv.org/abs/2610.04992>)
- [076](../references/001-100.zh-CN.md#ref-076) · [SUPERB：语音处理通用性能基准](<https://arxiv.org/abs/2105.01051>)
- [077](../references/001-100.zh-CN.md#ref-077) · [V-FIND：揭示视频伪造检测器中编码的内在伪造知识](<https://arxiv.org/abs/2608.03008>)
- [078](../references/001-100.zh-CN.md#ref-078) · [PRAM：通过分部件推理激发潜在多模态知识](<https://arxiv.org/abs/2611.34640>)
- [091](../references/001-100.zh-CN.md#ref-091) · [LoRA：大语言模型的低秩适配](<https://arxiv.org/abs/2106.09685>)
- 093 · [语义枢纽假说：语言模型跨语言和模态共享语义表征](../references/001-100.zh-CN.md#ref-093)
- 125 · [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/101-200.zh-CN.md#ref-125)
- 133 · [用信息论探针研究语言结构](../references/101-200.zh-CN.md#ref-133)
- 134 · [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/101-200.zh-CN.md#ref-134)
- 176 · [基于字典学习的 Transformer 可视化：将上下文化嵌入表示为 Transformer 因子的线性叠加](../references/101-200.zh-CN.md#ref-176)
- 177 · [迈向单义性：用字典学习分解语言模型](../references/101-200.zh-CN.md#ref-177)
- [194](../references/101-200.zh-CN.md#ref-194) · [解释 GPT：Logit Lens（输出分数透镜）](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>)
- [195](../references/101-200.zh-CN.md#ref-195) · [真值的几何结构：大语言模型对真假陈述数据的表征中涌现的线性结构](<https://arxiv.org/abs/2310.06824>)
- 196 · [大语言模型的内部状态知道它何时在说谎](../references/101-200.zh-CN.md#ref-196)
- [198](../references/101-200.zh-CN.md#ref-198) · [线性表征假说与大语言模型的几何结构](<https://arxiv.org/abs/2311.03658>)
- 200 · [Transformer 语言模型中关系解码的线性特性](../references/101-200.zh-CN.md#ref-200)
- [202](../references/201-300.zh-CN.md#ref-202) · [在草堆里寻找神经元：稀疏探针案例研究](<https://openreview.net/forum?id=JYs1R9IMJr>)
- 213 · [遗忘式探测：通过遗忘式反事实解释模型行为](../references/201-300.zh-CN.md#ref-213)
- [223](../references/201-300.zh-CN.md#ref-223) · [单个向量究竟能装下什么？探测句子嵌入中的语言属性](<https://aclanthology.org/P18-1198/>)
- [256](../references/201-300.zh-CN.md#ref-256) · [DNA：揭示通用的潜在伪造知识](<https://arxiv.org/abs/2601.22515>)
- [257](../references/201-300.zh-CN.md#ref-257) · [挖掘潜在异常知识：揭示视觉语言模型中稀疏分布的敏感神经元](<https://arxiv.org/abs/2604.07802>)
- [258](../references/201-300.zh-CN.md#ref-258) · [DINOv3 超越专用检测器：用于图像取证的简洁基础模型基线](<https://arxiv.org/abs/2604.16083>)
- 260 · [TruthX：在真实性表征空间中编辑大语言模型以缓解幻觉](../references/201-300.zh-CN.md#ref-260)
- 282 · [视觉基础编码器本身就能充当少样本异常检测器](../references/201-300.zh-CN.md#ref-282)
- 283 · [从内部审视大语言模型安全：利用内部表征检测有害内容](../references/201-300.zh-CN.md#ref-283)
- [284](../references/201-300.zh-CN.md#ref-284) · [DINOv3](<https://arxiv.org/abs/2508.10104>)
- 285 · [语言模型实现了简单的 Word2Vec 式向量运算](../references/201-300.zh-CN.md#ref-285)
- 286 · [ImageBind：用一个嵌入空间联结多种模态](../references/201-300.zh-CN.md#ref-286)
- 287 · [LanguageBind：通过基于语言的语义对齐，将视频–语言预训练扩展到 N 种模态](../references/201-300.zh-CN.md#ref-287)
- [288](../references/201-300.zh-CN.md#ref-288) · [DGS-Net：通过蒸馏引导的梯度修正微调 CLIP，用于检测 AI 生成图像](<https://arxiv.org/abs/2511.13108>)

</details>

<a id="sec-4-3"></a>

## 4.3 · 干预神经元、特征与子空间

能够检测某个概念的激活方向，也能控制模型如何表达这个概念吗？

<details>
<summary>本节引用（57）</summary>

- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [030](../references/001-100.zh-CN.md#ref-030) · [AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>)
- [052](../references/001-100.zh-CN.md#ref-052) · [大语言模型中的功能向量](<https://arxiv.org/abs/2310.15213>)
- [056](../references/001-100.zh-CN.md#ref-056) · [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [057](../references/001-100.zh-CN.md#ref-057) · [表征叠加的简化模型](<https://arxiv.org/abs/2209.10652>)
- [062](../references/001-100.zh-CN.md#ref-062) · [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>)
- [065](../references/001-100.zh-CN.md#ref-065) · [预训练 Transformer 中的知识神经元](<https://aclanthology.org/2022.acl-long.581/>)
- 079 · [LEACE：以闭式解实现完全的线性概念擦除](../references/001-100.zh-CN.md#ref-079)
- [080](../references/001-100.zh-CN.md#ref-080) · [通过激活工程引导语言模型](<https://arxiv.org/abs/2308.10248>)
- 081 · [ReFT：语言模型的表征微调](../references/001-100.zh-CN.md#ref-081)
- 082 · [通过对比式激活加法引导 Llama 2](../references/001-100.zh-CN.md#ref-082)
- 083 · [推理时干预：引出语言模型的真实答案](../references/001-100.zh-CN.md#ref-083)
- 157 · [大语言模型分别编码有害性和拒答](../references/101-200.zh-CN.md#ref-157)
- 160 · [语言模型的拒答行为由单一方向介导](../references/101-200.zh-CN.md#ref-160)
- 174 · [这是你在寻找的子空间吗？子空间激活修补中的可解释性错觉](../references/101-200.zh-CN.md#ref-174)
- 175 · [定位能够指导编辑吗？语言模型中基于因果关系的定位与知识编辑之间的意外差异](../references/101-200.zh-CN.md#ref-175)
- 179 · [探索语言模型激活修补的最佳实践：指标与方法](../references/101-200.zh-CN.md#ref-179)
- [185](../references/101-200.zh-CN.md#ref-185) · [Gemma 2：在实用的参数规模下改进开放语言模型](<https://arxiv.org/abs/2408.00118>)
- 213 · [遗忘式探测：通过遗忘式反事实解释模型行为](../references/201-300.zh-CN.md#ref-213)
- [222](../references/201-300.zh-CN.md#ref-222) · [评估并调控多模态大语言模型的模态偏好](<https://proceedings.mlr.press/v306/zhang26ed.html>)
- [224](../references/201-300.zh-CN.md#ref-224) · [规模化探索单义性：从 Claude 3 Sonnet 中提取可解释特征](<https://arxiv.org/abs/2605.29358>)
- 226 · [寻找基于预训练 Transformer 的语言模型中的技能神经元](../references/201-300.zh-CN.md#ref-226)
- 228 · [论大语言模型中的关系特异性神经元](../references/201-300.zh-CN.md#ref-228)
- 229 · [理解安全对齐：来自安全神经元的机制视角](../references/201-300.zh-CN.md#ref-229)
- [230](../references/201-300.zh-CN.md#ref-230) · [H-Neurons：论大语言模型中幻觉相关神经元的存在、影响与起源](<https://arxiv.org/abs/2512.01797>)
- 241 · [区分语言与思维：激活修补揭示 Transformer 中语言无关的概念表征](../references/201-300.zh-CN.md#ref-241)
- [243](../references/201-300.zh-CN.md#ref-243) · [九头蛇效应：语言模型计算中涌现的自我修复](<https://arxiv.org/abs/2307.15771>)
- [244](../references/201-300.zh-CN.md#ref-244) · [探索语言模型的自我修复](<https://arxiv.org/abs/2402.15390>)
- 247 · [当引导偏离方向：语言模型引导的可靠性挑战](../references/201-300.zh-CN.md#ref-247)
- 248 · [分析引导向量的安全隐患](../references/201-300.zh-CN.md#ref-248)
- [259](../references/201-300.zh-CN.md#ref-259) · [表征工程：一种自上而下研究人工智能透明性的方法](<https://arxiv.org/abs/2310.01405>)
- 260 · [TruthX：在真实性表征空间中编辑大语言模型以缓解幻觉](../references/201-300.zh-CN.md#ref-260)
- [261](../references/201-300.zh-CN.md#ref-261) · [学习大语言模型激活的生成式元模型](<https://proceedings.mlr.press/v306/luo26d.html>)
- [263](../references/201-300.zh-CN.md#ref-263) · [SafeNexus：发现并引导多模态大语言模型中跨模态通用的安全神经元](<https://arxiv.org/abs/2607.28969>)
- 273 · [上下文学习会形成任务向量](../references/201-300.zh-CN.md#ref-273)
- 289 · [通过神经元激活差异分析增强思维链推理](../references/201-300.zh-CN.md#ref-289)
- 290 · [发现大型音频语言模型中的情绪敏感神经元并验证其因果作用](../references/201-300.zh-CN.md#ref-290)
- 291 · [模仿真实：通过兼顾注意力与真实性引导的增强方法，缓解大型视觉语言模型的幻觉](../references/201-300.zh-CN.md#ref-291)
- [292](../references/201-300.zh-CN.md#ref-292) · [强化目标语言特征：基于稀疏自编码器（SAE）的多语言推理引导](<https://arxiv.org/abs/2608.04904>)
- 293 · [通过缩放激活来引导和解释语言模型](../references/201-300.zh-CN.md#ref-293)
- [294](../references/201-300.zh-CN.md#ref-294) · [评估特征引导：以缓解社会偏见为例](<https://www.anthropic.com/research/evaluating-feature-steering>)
- 295 · [BBQ：手工构建的问答偏见评测基准](../references/201-300.zh-CN.md#ref-295)
- 296 · [重复神经元：语言模型如何生成重复内容？](../references/201-300.zh-CN.md#ref-296)
- [297](../references/201-300.zh-CN.md#ref-297) · [通过稀疏自编码器引导大型视觉语言模型以缓解幻觉](<https://arxiv.org/abs/2505.16146>)
- 298 · [ASGuard：通过缩放激活缓解定向越狱攻击](../references/201-300.zh-CN.md#ref-298)
- [299](../references/201-300.zh-CN.md#ref-299) · [沿网络深度引导激活以提升语言模型的诚实性](<https://arxiv.org/abs/2512.07667>)
- [300](../references/201-300.zh-CN.md#ref-300) · [全局演化引导：利用跨层一致性改进激活引导控制](<https://arxiv.org/abs/2603.12298>)
- [301](../references/301-400.zh-CN.md#ref-301) · [面向多语言模型的跨语言激活引导](<https://arxiv.org/abs/2601.16390>)
- [302](../references/301-400.zh-CN.md#ref-302) · [CAST：利用图像描述引导视觉注意力，缓解大型视觉语言模型的物体幻觉](<https://arxiv.org/abs/2605.04641>)
- [303](../references/301-400.zh-CN.md#ref-303) · [掩码扩散语言模型的激活引导](<https://arxiv.org/abs/2512.24143>)
- [304](../references/301-400.zh-CN.md#ref-304) · [用于语言模型引导的圆柱表征假说](<https://proceedings.mlr.press/v306/gao26al.html>)
- 305 · [大语言模型的个性化引导：通过双向偏好优化获得通用引导向量](../references/301-400.zh-CN.md#ref-305)
- 306 · [YaPO：用于领域适配的可学习稀疏激活引导向量](../references/301-400.zh-CN.md#ref-306)
- 307 · [通过稀疏中介实现因果激活引导](../references/301-400.zh-CN.md#ref-307)
- [308](../references/301-400.zh-CN.md#ref-308) · [流形引导揭示神经网络表征与行为共有的几何结构](<https://arxiv.org/abs/2605.05115>)
- 309 · [记忆注入：在推理阶段纠正 Transformer 语言模型的多跳推理错误](../references/301-400.zh-CN.md#ref-309)
- 310 · [保留还是修改？面向文本引导图像编辑的上下文感知评估，权衡保留与修改](../references/301-400.zh-CN.md#ref-310)

</details>

<a id="sec-4-4"></a>

## 4.4 · 调控跨层信息流

如果把事实信号提前送到较浅层，模型能否及时用它完成下一步推断？

<details>
<summary>本节引用（34）</summary>

- [011](../references/001-100.zh-CN.md#ref-011) · [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>)
- [055](../references/001-100.zh-CN.md#ref-055) · [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [069](../references/001-100.zh-CN.md#ref-069) · [真实模型中的可解释性：GPT-2 Small 识别间接宾语的回路](<https://arxiv.org/abs/2211.00593>)
- [084](../references/001-100.zh-CN.md#ref-084) · [移动安全屏障：以动态路由实现抵御白盒攻击的自适应对齐](<https://arxiv.org/abs/2608.02674>)
- [085](../references/001-100.zh-CN.md#ref-085) · [CircuitSteer：利用稀疏自编码器回路实现几何对齐的多层引导](<https://arxiv.org/abs/2608.05732>)
- 086 · [Switch Transformers：通过简单高效的稀疏机制将模型扩展至万亿参数](../references/001-100.zh-CN.md#ref-086)
- 108 · [刻画语言模型的事实回忆机制](../references/101-200.zh-CN.md#ref-108)
- 135 · [剖析自回归语言模型如何回忆事实关联](../references/101-200.zh-CN.md#ref-135)
- [181](../references/101-200.zh-CN.md#ref-181) · [没有单一的神经元故障点：以分布式安全对齐应对白盒攻击](<https://arxiv.org/abs/2608.01414>)
- 182 · [预训练 Transformer 中的知识回路](../references/101-200.zh-CN.md#ref-182)
- [211](../references/201-300.zh-CN.md#ref-211) · [谁在架起安全之桥？识别并定向干预跨语言共享的安全通路](<https://arxiv.org/abs/2608.09095>)
- [222](../references/201-300.zh-CN.md#ref-222) · [评估并调控多模态大语言模型的模态偏好](<https://proceedings.mlr.press/v306/zhang26ed.html>)
- [243](../references/201-300.zh-CN.md#ref-243) · [九头蛇效应：语言模型计算中涌现的自我修复](<https://arxiv.org/abs/2307.15771>)
- 249 · [用假设检验审视大语言模型的回路假说](../references/201-300.zh-CN.md#ref-249)
- 264 · [通过回路熔断机制改善对齐与鲁棒性](../references/201-300.zh-CN.md#ref-264)
- 277 · [激活引导解码：通过双向隐藏状态干预缓解大型视觉语言模型的幻觉](../references/201-300.zh-CN.md#ref-277)
- [299](../references/201-300.zh-CN.md#ref-299) · [沿网络深度引导激活以提升语言模型的诚实性](<https://arxiv.org/abs/2512.07667>)
- [300](../references/201-300.zh-CN.md#ref-300) · [全局演化引导：利用跨层一致性改进激活引导控制](<https://arxiv.org/abs/2603.12298>)
- [302](../references/301-400.zh-CN.md#ref-302) · [CAST：利用图像描述引导视觉注意力，缓解大型视觉语言模型的物体幻觉](<https://arxiv.org/abs/2605.04641>)
- 311 · [跳转得太晚：探索大语言模型回答多跳问题的局限](../references/301-400.zh-CN.md#ref-311)
- [312](../references/301-400.zh-CN.md#ref-312) · [超大规模神经网络：稀疏门控的混合专家层](<https://arxiv.org/abs/1701.06538>)
- 313 · [丰富的知识来源带来复杂的知识冲突：重新校准模型以反映相互矛盾的证据](../references/301-400.zh-CN.md#ref-313)
- 314 · [已对齐大语言模型中的安全层：保障大语言模型安全的关键](../references/301-400.zh-CN.md#ref-314)
- 315 · [Pythia：用于分析大语言模型训练过程与规模变化的模型套件](../references/301-400.zh-CN.md#ref-315)
- [316](../references/301-400.zh-CN.md#ref-316) · [DeepSeek-V3 技术报告](<https://arxiv.org/abs/2412.19437>)
- [317](../references/301-400.zh-CN.md#ref-317) · [智能体记忆内部发生了什么？从涌现到诊断的回路分析](<https://arxiv.org/abs/2605.03354>)
- [318](../references/301-400.zh-CN.md#ref-318) · [利用动态多模态激活引导缓解大型视觉语言模型的幻觉](<https://arxiv.org/abs/2602.21704>)
- [319](../references/301-400.zh-CN.md#ref-319) · [利用引导向量场实现大语言模型推理阶段的上下文感知控制](<https://arxiv.org/abs/2602.01654>)
- 320 · [通过动态组合激活引导大语言模型的多种属性](../references/301-400.zh-CN.md#ref-320)
- 321 · [通过基于稀疏自编码器（SAE）的表征工程引导大语言模型的知识选择行为](../references/301-400.zh-CN.md#ref-321)
- [322](../references/301-400.zh-CN.md#ref-322) · [重新审视回路熔断机制的鲁棒对齐](<https://arxiv.org/abs/2407.15902>)
- [323](../references/301-400.zh-CN.md#ref-323) · [SafeNeuron：大语言模型的神经元级安全对齐](<https://arxiv.org/abs/2602.12158>)
- [324](../references/301-400.zh-CN.md#ref-324) · [Precise Shield：通过神经元级引导解释和对齐视觉大语言模型的安全行为](<https://arxiv.org/abs/2604.08881>)
- [325](../references/301-400.zh-CN.md#ref-325) · [一个锚点，统一对齐：大型视觉语言模型的多语言与多模态安全对齐](<https://arxiv.org/abs/2607.27917>)

</details>

<a id="sec-4-5"></a>

## 4.5 · 通过训练激发已有知识与获取新知识

训练前的检查点能否在另一种条件下解决同一问题，这轮训练又提供了哪些新信息？

<details>
<summary>本节引用（34）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [012](../references/001-100.zh-CN.md#ref-012) · [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>)
- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [046](../references/001-100.zh-CN.md#ref-046) · [训练大语言模型在连续潜在空间中推理](<https://arxiv.org/abs/2412.06769>)
- 047 · [利用人类反馈训练语言模型遵循指令](../references/001-100.zh-CN.md#ref-047)
- 081 · [ReFT：语言模型的表征微调](../references/001-100.zh-CN.md#ref-081)
- [087](../references/001-100.zh-CN.md#ref-087) · [大规模快速模型编辑](<https://arxiv.org/abs/2110.11309>)
- [088](../references/001-100.zh-CN.md#ref-088) · [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>)
- [089](../references/001-100.zh-CN.md#ref-089) · [微调后的语言模型是零样本学习器](<https://arxiv.org/abs/2109.01652>)
- 090 · [直接偏好优化：你的语言模型其实也是奖励模型](../references/001-100.zh-CN.md#ref-090)
- [091](../references/001-100.zh-CN.md#ref-091) · [LoRA：大语言模型的低秩适配](<https://arxiv.org/abs/2106.09685>)
- [109](../references/101-200.zh-CN.md#ref-109) · [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>)
- 134 · [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/101-200.zh-CN.md#ref-134)
- [156](../references/101-200.zh-CN.md#ref-156) · [从机制上理解对齐算法：以 DPO 和毒性为例](<https://arxiv.org/abs/2401.01967>)
- 158 · [揭示并应对大语言模型中的伪遗忘](../references/101-200.zh-CN.md#ref-158)
- [161](../references/101-200.zh-CN.md#ref-161) · [LoRA 学得更少，也忘得更少](<https://arxiv.org/abs/2405.09673>)
- [173](../references/101-200.zh-CN.md#ref-173) · [通过人类反馈强化学习训练有用且无害的助手](<https://arxiv.org/abs/2204.05862>)
- [211](../references/201-300.zh-CN.md#ref-211) · [谁在架起安全之桥？识别并定向干预跨语言共享的安全通路](<https://arxiv.org/abs/2608.09095>)
- 213 · [遗忘式探测：通过遗忘式反事实解释模型行为](../references/201-300.zh-CN.md#ref-213)
- [222](../references/201-300.zh-CN.md#ref-222) · [评估并调控多模态大语言模型的模态偏好](<https://proceedings.mlr.press/v306/zhang26ed.html>)
- 233 · [编辑语言模型中的事实性知识](../references/201-300.zh-CN.md#ref-233)
- [267](../references/201-300.zh-CN.md#ref-267) · [重新审视大语言模型推理中的强化学习：稀疏策略选择，而非能力学习](<https://arxiv.org/abs/2605.06241>)
- 326 · [融合物理知识的机器学习](../references/301-400.zh-CN.md#ref-326)
- 327 · [通过反向传播编程：微调大语言模型时，一条指令可抵一百个示例](../references/301-400.zh-CN.md#ref-327)
- 328 · [强化学习真的能激发大语言模型超越基座模型的推理能力吗？](../references/301-400.zh-CN.md#ref-328)
- 329 · [ProRL：延长强化学习训练可拓展大语言模型的推理边界](../references/301-400.zh-CN.md#ref-329)
- [330](../references/301-400.zh-CN.md#ref-330) · [从弱到强的泛化：用弱监督引出强能力](<https://arxiv.org/abs/2312.09390>)
- 331 · [利用人类反馈学习生成摘要](../references/301-400.zh-CN.md#ref-331)
- [332](../references/301-400.zh-CN.md#ref-332) · [构造性回路放大：通过定向更新子网络改善大语言模型的数学推理](<https://arxiv.org/abs/2512.16914>)
- 333 · [大规模基于记忆的模型编辑](../references/301-400.zh-CN.md#ref-333)
- [334](../references/301-400.zh-CN.md#ref-334) · [模型规范中期训练：改善对齐训练的泛化能力](<https://arxiv.org/abs/2605.02087>)
- 335 · [利用电机电流信号监测机电驱动系统中的轴承损伤：用于数据驱动分类的基准数据集](../references/301-400.zh-CN.md#ref-335)
- [336](../references/301-400.zh-CN.md#ref-336) · [Qwen2.5 技术报告](<https://arxiv.org/abs/2412.15115>)
- [337](../references/301-400.zh-CN.md#ref-337) · [DeepSeekMath：拓展开放语言模型的数学推理边界](<https://arxiv.org/abs/2402.03300>)

</details>

## 论文中的图表

<a id="fig7"></a>

### 图 7 · 知识激发与调控

<a id="table6"></a>

### 表 6 · 知识激发与调控方法

<details>
<summary>本节引用（45）</summary>

- [011](../references/001-100.zh-CN.md#ref-011) · [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>)
- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [025](../references/001-100.zh-CN.md#ref-025) · [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>)
- [028](../references/001-100.zh-CN.md#ref-028) · [DoLa：通过对比不同层进行解码，提升大语言模型输出的事实性](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>)
- [035](../references/001-100.zh-CN.md#ref-035) · [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>)
- [044](../references/001-100.zh-CN.md#ref-044) · [ReAct：让语言模型协同进行推理与行动](<https://arxiv.org/abs/2210.03629>)
- 047 · [利用人类反馈训练语言模型遵循指令](../references/001-100.zh-CN.md#ref-047)
- [062](../references/001-100.zh-CN.md#ref-062) · [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>)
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
- [088](../references/001-100.zh-CN.md#ref-088) · [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>)
- [089](../references/001-100.zh-CN.md#ref-089) · [微调后的语言模型是零样本学习器](<https://arxiv.org/abs/2109.01652>)
- 090 · [直接偏好优化：你的语言模型其实也是奖励模型](../references/001-100.zh-CN.md#ref-090)
- 160 · [语言模型的拒答行为由单一方向介导](../references/101-200.zh-CN.md#ref-160)
- 164 · [语言模型是少样本学习器](../references/101-200.zh-CN.md#ref-164)
- [181](../references/101-200.zh-CN.md#ref-181) · [没有单一的神经元故障点：以分布式安全对齐应对白盒攻击](<https://arxiv.org/abs/2608.01414>)
- 190 · [大语言模型是零样本推理器](../references/101-200.zh-CN.md#ref-190)
- [194](../references/101-200.zh-CN.md#ref-194) · [解释 GPT：Logit Lens（输出分数透镜）](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>)
- 251 · [Reflexion：通过言语强化学习构建语言智能体](../references/201-300.zh-CN.md#ref-251)
- 252 · [通过视觉对比解码缓解大型视觉语言模型的物体幻觉](../references/201-300.zh-CN.md#ref-252)
- [253](../references/201-300.zh-CN.md#ref-253) · [自洽性提升语言模型的思维链推理能力](<https://arxiv.org/abs/2203.11171>)
- 254 · [让我们逐步验证](../references/201-300.zh-CN.md#ref-254)
- 255 · [CAMEL：通过可相互通信的智能体探索大语言模型社会的“心智”](../references/201-300.zh-CN.md#ref-255)
- [256](../references/201-300.zh-CN.md#ref-256) · [DNA：揭示通用的潜在伪造知识](<https://arxiv.org/abs/2601.22515>)
- [257](../references/201-300.zh-CN.md#ref-257) · [挖掘潜在异常知识：揭示视觉语言模型中稀疏分布的敏感神经元](<https://arxiv.org/abs/2604.07802>)
- [258](../references/201-300.zh-CN.md#ref-258) · [DINOv3 超越专用检测器：用于图像取证的简洁基础模型基线](<https://arxiv.org/abs/2604.16083>)
- [259](../references/201-300.zh-CN.md#ref-259) · [表征工程：一种自上而下研究人工智能透明性的方法](<https://arxiv.org/abs/2310.01405>)
- 260 · [TruthX：在真实性表征空间中编辑大语言模型以缓解幻觉](../references/201-300.zh-CN.md#ref-260)
- [261](../references/201-300.zh-CN.md#ref-261) · [学习大语言模型激活的生成式元模型](<https://proceedings.mlr.press/v306/luo26d.html>)
- [262](../references/201-300.zh-CN.md#ref-262) · [EmoRSS：缓解大语言模型中由情绪诱发的过度拒答](<https://arxiv.org/abs/2610.04998>)
- [263](../references/201-300.zh-CN.md#ref-263) · [SafeNexus：发现并引导多模态大语言模型中跨模态通用的安全神经元](<https://arxiv.org/abs/2607.28969>)
- 264 · [通过回路熔断机制改善对齐与鲁棒性](../references/201-300.zh-CN.md#ref-264)
- [265](../references/201-300.zh-CN.md#ref-265) · [Safety Kernel：面向大语言模型跨语言防御的机制对齐](<https://arxiv.org/abs/2610.24614>)
- [266](../references/201-300.zh-CN.md#ref-266) · [ACTR：对齐思考过程与回答，提升推理型大语言模型的多语言安全性](<https://arxiv.org/abs/2609.37054>)
- [267](../references/201-300.zh-CN.md#ref-267) · [重新审视大语言模型推理中的强化学习：稀疏策略选择，而非能力学习](<https://arxiv.org/abs/2605.06241>)

</details>

<a id="fig8"></a>

### 图 8 · 从冻结表征中读出信息

<a id="fig9"></a>

### 图 9 · 局部干预与跨层干预

---

[← 发现与验证](03-discovery.zh-CN.md) · [迁移与融合 →](05-transfer.zh-CN.md)
