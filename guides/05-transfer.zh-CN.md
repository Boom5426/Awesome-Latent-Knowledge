[综述首页](../README.zh-CN.md) · [参考文献](../references/README.zh-CN.md)　|　[English](05-transfer.md) · **简体中文**

# 5. 潜在知识的迁移与融合

供体可能唤起接收模型已有的答案，为当前这一道题补充线索，也可能贡献可用于新任务的技能。要判断哪种解释成立，需要弄清测试的究竟是哪一套系统、推理时依赖哪些组件，以及接收模型保留了哪些原有能力。

## 本章小节

- [5.1 · 识别可复用的知识与互补来源](#sec-5-1)
- [5.2 · 跨模型对齐表征与组件](#sec-5-2)
- [5.3 · 检验接收模型如何使用传入的信息](#sec-5-3)
- [5.4 · 融合多个知识来源并控制干扰](#sec-5-4)
- [5.5 · 在部署约束下保持已有能力](#sec-5-5)

## 代表研究

**[通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/pdf/2609.17094>)** · [§5.2](#sec-5-2)  
两种模态即使没有直接配对的数据，也可以通过各自与同一枢轴模态的配对来对齐。用未参与对齐的数据测试检索，才能检验恢复的对应关系是否可用。

**[用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>)** · [§5.3](#sec-5-3)  
CALM 用训练得到的接口连接冻结模型。组合系统能够求解新的含键算式，说明了供体参与推理时，这对模型可以共同完成什么任务。

**[TIES-Merging：消解模型融合时的干扰](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>)** · [§5.4](#sec-5-4)  
TIES 通过去除幅度较小的参数更新并处理更新方向的符号冲突，减轻不同任务更新之间的干扰。融合模型在各任务上的表现可用于检验它保留了哪些能力。

<a id="sec-5"></a>

## 本章引言

<details>
<summary>本节引用（7）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- 021 · [大语言模型、多模态大语言模型及其他模型的融合：方法、理论、应用与机遇](../references/001-100.zh-CN.md#ref-021)
- [030](../references/001-100.zh-CN.md#ref-030) · [AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>)
- [032](../references/001-100.zh-CN.md#ref-032) · [用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>)
- [033](../references/001-100.zh-CN.md#ref-033) · [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [037](../references/001-100.zh-CN.md#ref-037) · [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>)
- 338 · [WizardMath：通过强化的 Evol-Instruct 增强大语言模型的数学推理能力](../references/301-400.zh-CN.md#ref-338)

</details>

<a id="sec-5-1"></a>

## 5.1 · 识别可复用的知识与互补来源

复合任务中的哪些步骤可由各供体独立完成，哪些需要组合它们的能力？

<details>
<summary>本节引用（29）</summary>

- [011](../references/001-100.zh-CN.md#ref-011) · [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>)
- [032](../references/001-100.zh-CN.md#ref-032) · [用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>)
- [033](../references/001-100.zh-CN.md#ref-033) · [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [035](../references/001-100.zh-CN.md#ref-035) · [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>)
- [037](../references/001-100.zh-CN.md#ref-037) · [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>)
- [060](../references/001-100.zh-CN.md#ref-060) · [多语言模型如何记忆？探究多语言事实回忆机制](<https://arxiv.org/abs/2410.14387>)
- [092](../references/001-100.zh-CN.md#ref-092) · [利用任务算术编辑模型](<https://arxiv.org/abs/2212.04089>)
- 093 · [语义枢纽假说：语言模型跨语言和模态共享语义表征](../references/001-100.zh-CN.md#ref-093)
- 094 · [语言表征投影：能否在多语言模型中跨语言迁移事实知识？](../references/001-100.zh-CN.md#ref-094)
- 095 · [预测语言模型领域专家之间的可融合性](../references/001-100.zh-CN.md#ref-095)
- 118 · [MergeBench：领域专用大语言模型融合基准](../references/101-200.zh-CN.md#ref-118)
- 160 · [语言模型的拒答行为由单一方向介导](../references/101-200.zh-CN.md#ref-160)
- [211](../references/201-300.zh-CN.md#ref-211) · [谁在架起安全之桥？识别并定向干预跨语言共享的安全通路](<https://arxiv.org/abs/2608.09095>)
- 220 · [一致性表象之下：探究大语言模型的跨语言知识表征共享](../references/201-300.zh-CN.md#ref-220)
- 226 · [寻找基于预训练 Transformer 的语言模型中的技能神经元](../references/201-300.zh-CN.md#ref-226)
- 227 · [语言特异性神经元：大语言模型多语言能力的关键](../references/201-300.zh-CN.md#ref-227)
- 236 · [迈向可解释的序列续写：分析大语言模型中的共享回路](../references/201-300.zh-CN.md#ref-236)
- 238 · [Transformer 语言模型中回路组件的跨任务复用](../references/201-300.zh-CN.md#ref-238)
- [242](../references/201-300.zh-CN.md#ref-242) · [谁在传递安全能力？识别并定向干预跨语言共享的安全神经元](<https://arxiv.org/abs/2602.01283>)
- [263](../references/201-300.zh-CN.md#ref-263) · [SafeNexus：发现并引导多模态大语言模型中跨模态通用的安全神经元](<https://arxiv.org/abs/2607.28969>)
- [265](../references/201-300.zh-CN.md#ref-265) · [Safety Kernel：面向大语言模型跨语言防御的机制对齐](<https://arxiv.org/abs/2610.24614>)
- [325](../references/301-400.zh-CN.md#ref-325) · [一个锚点，统一对齐：大型视觉语言模型的多语言与多模态安全对齐](<https://arxiv.org/abs/2607.27917>)
- [339](../references/301-400.zh-CN.md#ref-339) · [让视觉具备推理能力：通过模型合并理解感知与推理](<https://arxiv.org/abs/2505.05464>)
- [340](../references/301-400.zh-CN.md#ref-340) · [大规模模型合并中，哪些因素最重要？](<https://arxiv.org/abs/2410.03617>)
- [341](../references/301-400.zh-CN.md#ref-341) · [视觉语言模型是否在不同模态间共享安全神经元？](<https://aclanthology.org/2026.emnlp-main.471/>)
- 342 · [语言模型可利用跨任务上下文学习应对数据稀缺的新任务](../references/301-400.zh-CN.md#ref-342)
- 343 · [探索和预测自然语言处理任务间的可迁移性](../references/301-400.zh-CN.md#ref-343)
- 344 · [切空间中的任务算术：改进预训练模型的编辑](../references/301-400.zh-CN.md#ref-344)
- [345](../references/301-400.zh-CN.md#ref-345) · [语言模型能够进行多语言思维链推理](<https://arxiv.org/abs/2210.03057>)

</details>

<a id="sec-5-2"></a>

## 5.2 · 跨模型对齐表征与组件

在两个模型的表征之间学到的对应关系，换一组输入后还能匹配到目标特征吗？

<details>
<summary>本节引用（29）</summary>

- [010](../references/001-100.zh-CN.md#ref-010) · [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [024](../references/001-100.zh-CN.md#ref-024) · [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>)
- [033](../references/001-100.zh-CN.md#ref-033) · [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [035](../references/001-100.zh-CN.md#ref-035) · [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>)
- [036](../references/001-100.zh-CN.md#ref-036) · [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>)
- [037](../references/001-100.zh-CN.md#ref-037) · [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>)
- [096](../references/001-100.zh-CN.md#ref-096) · [Git Re-Basin：考虑置换对称性的模型融合](<https://arxiv.org/abs/2209.04836>)
- [097](../references/001-100.zh-CN.md#ref-097) · [传输与融合：大语言模型的跨架构融合](<https://arxiv.org/abs/2602.05495>)
- 098 · [ZipIt!：无需训练即可融合面向不同任务的模型](../references/001-100.zh-CN.md#ref-098)
- [111](../references/101-200.zh-CN.md#ref-111) · [重新审视神经网络表征的相似性](<https://proceedings.mlr.press/v97/kornblith19a.html>)
- 346 · [通过语义对齐实现潜在空间转换](../references/301-400.zh-CN.md#ref-346)
- [347](../references/301-400.zh-CN.md#ref-347) · [Mistral 7B](<https://arxiv.org/abs/2310.06825>)
- 348 · [通过最优传输实现模型融合](../references/301-400.zh-CN.md#ref-348)
- 354 · [SVCCA：用于研究深度学习动态和可解释性的奇异向量典型相关分析](../references/301-400.zh-CN.md#ref-354)
- [366](../references/301-400.zh-CN.md#ref-366) · [趋同学习：不同神经网络会学到相同的表征吗？](<https://arxiv.org/abs/1511.07543>)
- [367](../references/301-400.zh-CN.md#ref-367) · [大语言模型与视觉语言模型在推理时会使用相同的神经元吗？跨模态迁移的证据与机制](<https://arxiv.org/abs/2602.19058>)
- [368](../references/301-400.zh-CN.md#ref-368) · [上下文词表征模型的相似性分析](<https://aclanthology.org/2020.acl-main.422/>)
- 369 · [用典型相关分析理解神经网络的表征相似性](../references/301-400.zh-CN.md#ref-369)
- 370 · [利用多层次最优传输对齐模型各层与不同脑区的表征](../references/301-400.zh-CN.md#ref-370)
- [371](../references/301-400.zh-CN.md#ref-371) · [REPAIR：通过重新归一化置换后的激活来修复模型插值](<https://arxiv.org/abs/2211.08403>)
- 372 · [软匹配距离：一种能刻画单神经元调谐特性的神经表征度量](../references/301-400.zh-CN.md#ref-372)
- [373](../references/301-400.zh-CN.md#ref-373) · [重审柏拉图表征假说：亚里士多德视角](<https://arxiv.org/abs/2602.14486>)
- [374](../references/301-400.zh-CN.md#ref-374) · [利用交叉编码器（Crosscoders）进行跨架构模型差异分析：无监督发现大语言模型之间的差异](<https://arxiv.org/abs/2602.11729>)
- [375](../references/301-400.zh-CN.md#ref-375) · [趋同演化：不同语言模型如何学到相似的数值表征](<https://arxiv.org/abs/2604.20817>)
- [376](../references/301-400.zh-CN.md#ref-376) · [观点：柏拉图表征假说](<https://proceedings.mlr.press/v235/huh24a.html>)
- [377](../references/301-400.zh-CN.md#ref-377) · [只需注意力机制](<https://arxiv.org/abs/1706.03762>)
- 378 · [概念的柏拉图式表征在大语言模型之间的可迁移性](../references/301-400.zh-CN.md#ref-378)
- 379 · [功能对齐可能产生误导：重新审视模型拼接](../references/301-400.zh-CN.md#ref-379)
- 380 · [无需联合训练的跨语言对齐：单语语言模型会形成通用表征吗？](../references/301-400.zh-CN.md#ref-380)

</details>

<a id="sec-5-3"></a>

## 5.3 · 检验接收模型如何使用传入的信息

供体是在唤起已有答案、给当前样本补充线索，还是帮助接收模型处理新样本？

<details>
<summary>本节引用（23）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [032](../references/001-100.zh-CN.md#ref-032) · [用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>)
- [033](../references/001-100.zh-CN.md#ref-033) · [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [034](../references/001-100.zh-CN.md#ref-034) · [在语言模型智能体之间传递激活值](<https://proceedings.mlr.press/v267/ramesh25a.html>)
- [036](../references/001-100.zh-CN.md#ref-036) · [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>)
- [062](../references/001-100.zh-CN.md#ref-062) · [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>)
- [097](../references/001-100.zh-CN.md#ref-097) · [传输与融合：大语言模型的跨架构融合](<https://arxiv.org/abs/2602.05495>)
- [099](../references/001-100.zh-CN.md#ref-099) · [SAVERA：通过稀疏对齐与视觉证据复用连接冻结的视觉模型和语言模型](<https://arxiv.org/abs/2611.32828>)
- 100 · [CONTRANS：通过概念移植实现由弱到强的对齐工程](../references/001-100.zh-CN.md#ref-100)
- [339](../references/301-400.zh-CN.md#ref-339) · [让视觉具备推理能力：通过模型合并理解感知与推理](<https://arxiv.org/abs/2505.05464>)
- 346 · [通过语义对齐实现潜在空间转换](../references/301-400.zh-CN.md#ref-346)
- 349 · [重新审视通过模型拼接比较神经表征的方法](../references/301-400.zh-CN.md#ref-349)
- [350](../references/301-400.zh-CN.md#ref-350) · [在不同架构间免训练迁移任务向量](<https://proceedings.mlr.press/v306/rinaldi26a.html>)
- 351 · [Cache-to-Cache：大语言模型之间的直接语义通信](../references/301-400.zh-CN.md#ref-351)
- [353](../references/301-400.zh-CN.md#ref-353) · [Cross-LoRA：面向异构大语言模型的无数据 LoRA 迁移框架](<https://arxiv.org/abs/2508.05232>)
- 378 · [概念的柏拉图式表征在大语言模型之间的可迁移性](../references/301-400.zh-CN.md#ref-378)
- 381 · [图像问答的模型与数据探索](../references/301-400.zh-CN.md#ref-381)
- 382 · [通过模型拼接在语言模型之间迁移线性特征](../references/301-400.zh-CN.md#ref-382)
- [383](../references/301-400.zh-CN.md#ref-383) · [激活空间干预可在大语言模型之间迁移](<https://proceedings.mlr.press/v267/oozeer25a.html>)
- 384 · [跨模态技能注入研究：场景、方法与超参数](../references/301-400.zh-CN.md#ref-384)
- 385 · [MathVista：评估基础模型在视觉情境中的数学推理能力](../references/301-400.zh-CN.md#ref-385)
- 386 · [StitchLLM：逐块提供大语言模型推理服务](../references/301-400.zh-CN.md#ref-386)
- 387 · [通过层交换实现大语言模型的零样本跨语言迁移](../references/301-400.zh-CN.md#ref-387)

</details>

<a id="sec-5-4"></a>

## 5.4 · 融合多个知识来源并控制干扰

融合中加入一个专家模型后，哪些任务变好，哪些原本相容的更新开始相互干扰？

<details>
<summary>本节引用（35）</summary>

- 021 · [大语言模型、多模态大语言模型及其他模型的融合：方法、理论、应用与机遇](../references/001-100.zh-CN.md#ref-021)
- [036](../references/001-100.zh-CN.md#ref-036) · [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>)
- [037](../references/001-100.zh-CN.md#ref-037) · [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>)
- 086 · [Switch Transformers：通过简单高效的稀疏机制将模型扩展至万亿参数](../references/001-100.zh-CN.md#ref-086)
- [091](../references/001-100.zh-CN.md#ref-091) · [LoRA：大语言模型的低秩适配](<https://arxiv.org/abs/2106.09685>)
- [092](../references/001-100.zh-CN.md#ref-092) · [利用任务算术编辑模型](<https://arxiv.org/abs/2212.04089>)
- [097](../references/001-100.zh-CN.md#ref-097) · [传输与融合：大语言模型的跨架构融合](<https://arxiv.org/abs/2602.05495>)
- [101](../references/101-200.zh-CN.md#ref-101) · [语言模型是超级马里奥：从同源模型中免费获取能力](<https://proceedings.mlr.press/v235/yu24p.html>)
- [102](../references/101-200.zh-CN.md#ref-102) · [TIES-Merging：消解模型融合时的干扰](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>)
- 103 · [AdaMerging：面向多任务学习的自适应模型融合](../references/101-200.zh-CN.md#ref-103)
- [312](../references/301-400.zh-CN.md#ref-312) · [超大规模神经网络：稀疏门控的混合专家层](<https://arxiv.org/abs/1701.06538>)
- 313 · [丰富的知识来源带来复杂的知识冲突：重新校准模型以反映相互矛盾的证据](../references/301-400.zh-CN.md#ref-313)
- [340](../references/301-400.zh-CN.md#ref-340) · [大规模模型合并中，哪些因素最重要？](<https://arxiv.org/abs/2410.03617>)
- [345](../references/301-400.zh-CN.md#ref-345) · [语言模型能够进行多语言思维链推理](<https://arxiv.org/abs/2210.03057>)
- [350](../references/301-400.zh-CN.md#ref-350) · [在不同架构间免训练迁移任务向量](<https://proceedings.mlr.press/v306/rinaldi26a.html>)
- [356](../references/301-400.zh-CN.md#ref-356) · [ACE-Merging：利用自适应协方差估计实现无数据模型合并](<https://arxiv.org/abs/2603.02945>)
- [357](../references/301-400.zh-CN.md#ref-357) · [正交模型合并](<https://arxiv.org/abs/2602.05943>)
- 358 · [CollabEdit：迈向无损的协作式知识编辑](../references/301-400.zh-CN.md#ref-358)
- [359](../references/301-400.zh-CN.md#ref-359) · [基于 LoRA 的持续学习中面向知识共享与隔离的任务驱动子空间分解](<https://arxiv.org/abs/2603.00191>)
- [360](../references/301-400.zh-CN.md#ref-360) · [通过合并语言模型权重实现无数据知识融合](<https://openreview.net/forum?id=FCnohuR6AnM>)
- 388 · [融合生成知识与检索知识以回答开放域问题](../references/301-400.zh-CN.md#ref-388)
- 389 · [Twin-Merging：在模型融合中动态整合模块化专长](../references/301-400.zh-CN.md#ref-389)
- [390](../references/301-400.zh-CN.md#ref-390) · [Branch-Train-MiX：将多个专家大语言模型组合成混合专家大语言模型](<https://arxiv.org/abs/2403.07816>)
- [391](../references/301-400.zh-CN.md#ref-391) · [真实场景下大语言模型融合的系统研究](<https://arxiv.org/abs/2511.21437>)
- 393 · [通过 Fisher 加权平均融合模型](../references/301-400.zh-CN.md#ref-393)
- 394 · [进化策略中完全去随机化的自适应机制](../references/301-400.zh-CN.md#ref-394)
- [395](../references/301-400.zh-CN.md#ref-395) · [训练验证器求解数学应用题](<https://arxiv.org/abs/2110.14168>)
- [396](../references/301-400.zh-CN.md#ref-396) · [面向多任务模型融合的“表征手术”](<https://proceedings.mlr.press/v235/yang24t.html>)
- 397 · [基于概率建模的模型融合“表征手术”](../references/301-400.zh-CN.md#ref-397)
- [398](../references/301-400.zh-CN.md#ref-398) · [CAT Merging：无需训练即可化解模型融合冲突](<https://proceedings.mlr.press/v267/sun25i.html>)
- 399 · [任务奇异向量：减少模型融合中的任务干扰](../references/301-400.zh-CN.md#ref-399)
- [400](../references/301-400.zh-CN.md#ref-400) · [兼顾每项任务：利用共享子空间与任务专属子空间进行各向同性模型融合](<https://proceedings.mlr.press/v267/marczak25a.html>)
- 401 · [LoRARetriever：在真实混合任务中根据输入检索与组合 LoRA](../references/401-482.zh-CN.md#ref-401)
- [402](../references/401-482.zh-CN.md#ref-402) · [SimMerge：从相似性信号中学习选择融合算子](<https://arxiv.org/abs/2601.09473>)
- [403](../references/401-482.zh-CN.md#ref-403) · [论涌现能力与模型融合](<https://arxiv.org/abs/2609.24504>)

</details>

<a id="sec-5-5"></a>

## 5.5 · 在部署约束下保持已有能力

经过融合或压缩，部署后的模型还能答对哪些它原本就能答对的题目？

<details>
<summary>本节引用（38）</summary>

- [036](../references/001-100.zh-CN.md#ref-036) · [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>)
- [037](../references/001-100.zh-CN.md#ref-037) · [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>)
- [045](../references/001-100.zh-CN.md#ref-045) · [蒸馏神经网络中的知识](<https://arxiv.org/abs/1503.02531>)
- [050](../references/001-100.zh-CN.md#ref-050) · [TOFU：面向大语言模型的虚构信息遗忘任务](<https://arxiv.org/abs/2401.06121>)
- 104 · [零样本模型的鲁棒微调](../references/101-200.zh-CN.md#ref-104)
- 105 · [MiniLM：通过深层自注意力蒸馏实现预训练 Transformer 的任务无关压缩](../references/101-200.zh-CN.md#ref-105)
- [106](../references/101-200.zh-CN.md#ref-106) · [BARQ：以均衡的码本优化实现大语言模型的低比特量化](<https://arxiv.org/abs/2610.04490>)
- 107 · [SparseGPT：大规模语言模型可以一次性完成精确剪枝](../references/101-200.zh-CN.md#ref-107)
- 118 · [MergeBench：领域专用大语言模型融合基准](../references/101-200.zh-CN.md#ref-118)
- 158 · [揭示并应对大语言模型中的伪遗忘](../references/101-200.zh-CN.md#ref-158)
- [161](../references/101-200.zh-CN.md#ref-161) · [LoRA 学得更少，也忘得更少](<https://arxiv.org/abs/2405.09673>)
- 164 · [语言模型是少样本学习器](../references/101-200.zh-CN.md#ref-164)
- [186](../references/101-200.zh-CN.md#ref-186) · [SmolLM3：小型、多语言、长上下文推理模型](<https://huggingface.co/blog/smollm3>)
- [187](../references/101-200.zh-CN.md#ref-187) · [RULER：长上下文语言模型的实际有效上下文长度是多少？](<https://arxiv.org/abs/2404.06654>)
- [340](../references/301-400.zh-CN.md#ref-340) · [大规模模型合并中，哪些因素最重要？](<https://arxiv.org/abs/2410.03617>)
- [345](../references/301-400.zh-CN.md#ref-345) · [语言模型能够进行多语言思维链推理](<https://arxiv.org/abs/2210.03057>)
- 355 · [Model Soups：对多个微调模型的权重取平均，在不增加推理时间的情况下提高准确率](../references/301-400.zh-CN.md#ref-355)
- [361](../references/301-400.zh-CN.md#ref-361) · [同策略蒸馏能教会模型新技能，但不能教给它新知识](<https://arxiv.org/abs/2610.09639>)
- 362 · [一种简单有效的大语言模型剪枝方法](../references/301-400.zh-CN.md#ref-362)
- [363](../references/301-400.zh-CN.md#ref-363) · [GPTQ：生成式预训练 Transformer 的高精度训练后量化](<https://arxiv.org/abs/2210.17323>)
- [364](../references/301-400.zh-CN.md#ref-364) · [迈向跨分词器蒸馏：适用于大语言模型的通用 logit 蒸馏损失](<https://arxiv.org/abs/2402.12030>)
- 365 · [大语言模型的知识融合](../references/301-400.zh-CN.md#ref-365)
- 389 · [Twin-Merging：在模型融合中动态整合模块化专长](../references/301-400.zh-CN.md#ref-389)
- [390](../references/301-400.zh-CN.md#ref-390) · [Branch-Train-MiX：将多个专家大语言模型组合成混合专家大语言模型](<https://arxiv.org/abs/2403.07816>)
- 404 · [仅有准确率还不够](../references/401-482.zh-CN.md#ref-404)
- [405](../references/401-482.zh-CN.md#ref-405) · [语言模型对零散事实的持续记忆](<https://arxiv.org/abs/2411.07175>)
- [406](../references/401-482.zh-CN.md#ref-406) · [更新大语言模型知识时，常见知识会传播更多错误](<https://arxiv.org/abs/2609.08067>)
- [407](../references/401-482.zh-CN.md#ref-407) · [语言模型能将新事实持续编码到权重中吗？](<https://arxiv.org/abs/2607.11020>)
- [408](../references/401-482.zh-CN.md#ref-408) · [衡量大规模多任务语言理解能力](<https://arxiv.org/abs/2009.03300>)
- 409 · [预训练语言模型的中间任务迁移学习：何时有效，为何有效？](../references/401-482.zh-CN.md#ref-409)
- 410 · [Rewarded Soups：对不同奖励下微调得到的权重进行插值，探索帕累托最优对齐](../references/401-482.zh-CN.md#ref-410)
- 411 · [用具备视角鲁棒性的知识蒸馏加速车辆重识别](../references/401-482.zh-CN.md#ref-411)
- [412](../references/401-482.zh-CN.md#ref-412) · [学你之所好：通过迁移神经元选择性实现知识蒸馏](<https://arxiv.org/abs/1707.01219>)
- [413](../references/401-482.zh-CN.md#ref-413) · [同策略蒸馏](<https://thinkingmachines.ai/blog/on-policy-distillation/>)
- [414](../references/401-482.zh-CN.md#ref-414) · [大语言模型预训练中的隐藏层蒸馏研究](<https://arxiv.org/abs/2605.11513>)
- 415 · [压缩的代价：考察压缩对语言模型参数知识的影响](../references/401-482.zh-CN.md#ref-415)
- [416](../references/401-482.zh-CN.md#ref-416) · [缩小语言模型规模的代价：事实回忆先于上下文学习退化](<https://arxiv.org/abs/2310.04680>)
- [417](../references/401-482.zh-CN.md#ref-417) · [超越离群值：由数值与结构双重敏感性驱动的无数据逐层混合精度量化](<https://arxiv.org/abs/2603.17354>)

</details>

## 论文中的图表

<a id="fig10"></a>

### 图 10 · 知识迁移与融合

<details>
<summary>本节引用（2）</summary>

- [037](../references/001-100.zh-CN.md#ref-037) · [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>)
- 338 · [WizardMath：通过强化的 Evol-Instruct 增强大语言模型的数学推理能力](../references/301-400.zh-CN.md#ref-338)

</details>

<a id="table7"></a>

### 表 7 · 知识迁移、融合与保持

<details>
<summary>本节引用（37）</summary>

- [032](../references/001-100.zh-CN.md#ref-032) · [用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>)
- [033](../references/001-100.zh-CN.md#ref-033) · [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [034](../references/001-100.zh-CN.md#ref-034) · [在语言模型智能体之间传递激活值](<https://proceedings.mlr.press/v267/ramesh25a.html>)
- [036](../references/001-100.zh-CN.md#ref-036) · [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>)
- [037](../references/001-100.zh-CN.md#ref-037) · [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>)
- [045](../references/001-100.zh-CN.md#ref-045) · [蒸馏神经网络中的知识](<https://arxiv.org/abs/1503.02531>)
- [092](../references/001-100.zh-CN.md#ref-092) · [利用任务算术编辑模型](<https://arxiv.org/abs/2212.04089>)
- [096](../references/001-100.zh-CN.md#ref-096) · [Git Re-Basin：考虑置换对称性的模型融合](<https://arxiv.org/abs/2209.04836>)
- [097](../references/001-100.zh-CN.md#ref-097) · [传输与融合：大语言模型的跨架构融合](<https://arxiv.org/abs/2602.05495>)
- 098 · [ZipIt!：无需训练即可融合面向不同任务的模型](../references/001-100.zh-CN.md#ref-098)
- [099](../references/001-100.zh-CN.md#ref-099) · [SAVERA：通过稀疏对齐与视觉证据复用连接冻结的视觉模型和语言模型](<https://arxiv.org/abs/2611.32828>)
- 100 · [CONTRANS：通过概念移植实现由弱到强的对齐工程](../references/001-100.zh-CN.md#ref-100)
- [101](../references/101-200.zh-CN.md#ref-101) · [语言模型是超级马里奥：从同源模型中免费获取能力](<https://proceedings.mlr.press/v235/yu24p.html>)
- [102](../references/101-200.zh-CN.md#ref-102) · [TIES-Merging：消解模型融合时的干扰](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>)
- 103 · [AdaMerging：面向多任务学习的自适应模型融合](../references/101-200.zh-CN.md#ref-103)
- 105 · [MiniLM：通过深层自注意力蒸馏实现预训练 Transformer 的任务无关压缩](../references/101-200.zh-CN.md#ref-105)
- [106](../references/101-200.zh-CN.md#ref-106) · [BARQ：以均衡的码本优化实现大语言模型的低比特量化](<https://arxiv.org/abs/2610.04490>)
- 107 · [SparseGPT：大规模语言模型可以一次性完成精确剪枝](../references/101-200.zh-CN.md#ref-107)
- 145 · [TinyBERT：面向自然语言理解的 BERT 蒸馏](../references/101-200.zh-CN.md#ref-145)
- 348 · [通过最优传输实现模型融合](../references/301-400.zh-CN.md#ref-348)
- 349 · [重新审视通过模型拼接比较神经表征的方法](../references/301-400.zh-CN.md#ref-349)
- [350](../references/301-400.zh-CN.md#ref-350) · [在不同架构间免训练迁移任务向量](<https://proceedings.mlr.press/v306/rinaldi26a.html>)
- 351 · [Cache-to-Cache：大语言模型之间的直接语义通信](../references/301-400.zh-CN.md#ref-351)
- 352 · [Command-V：无需训练的表征微调迁移](../references/301-400.zh-CN.md#ref-352)
- [353](../references/301-400.zh-CN.md#ref-353) · [Cross-LoRA：面向异构大语言模型的无数据 LoRA 迁移框架](<https://arxiv.org/abs/2508.05232>)
- 354 · [SVCCA：用于研究深度学习动态和可解释性的奇异向量典型相关分析](../references/301-400.zh-CN.md#ref-354)
- 355 · [Model Soups：对多个微调模型的权重取平均，在不增加推理时间的情况下提高准确率](../references/301-400.zh-CN.md#ref-355)
- [356](../references/301-400.zh-CN.md#ref-356) · [ACE-Merging：利用自适应协方差估计实现无数据模型合并](<https://arxiv.org/abs/2603.02945>)
- [357](../references/301-400.zh-CN.md#ref-357) · [正交模型合并](<https://arxiv.org/abs/2602.05943>)
- 358 · [CollabEdit：迈向无损的协作式知识编辑](../references/301-400.zh-CN.md#ref-358)
- [359](../references/301-400.zh-CN.md#ref-359) · [基于 LoRA 的持续学习中面向知识共享与隔离的任务驱动子空间分解](<https://arxiv.org/abs/2603.00191>)
- [360](../references/301-400.zh-CN.md#ref-360) · [通过合并语言模型权重实现无数据知识融合](<https://openreview.net/forum?id=FCnohuR6AnM>)
- [361](../references/301-400.zh-CN.md#ref-361) · [同策略蒸馏能教会模型新技能，但不能教给它新知识](<https://arxiv.org/abs/2610.09639>)
- 362 · [一种简单有效的大语言模型剪枝方法](../references/301-400.zh-CN.md#ref-362)
- [363](../references/301-400.zh-CN.md#ref-363) · [GPTQ：生成式预训练 Transformer 的高精度训练后量化](<https://arxiv.org/abs/2210.17323>)
- [364](../references/301-400.zh-CN.md#ref-364) · [迈向跨分词器蒸馏：适用于大语言模型的通用 logit 蒸馏损失](<https://arxiv.org/abs/2402.12030>)
- 365 · [大语言模型的知识融合](../references/301-400.zh-CN.md#ref-365)

</details>

<a id="fig11"></a>

### 图 11 · 跨模型对齐

<details>
<summary>本节引用（6）</summary>

- [033](../references/001-100.zh-CN.md#ref-033) · [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [035](../references/001-100.zh-CN.md#ref-035) · [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>)
- [036](../references/001-100.zh-CN.md#ref-036) · [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>)
- [097](../references/001-100.zh-CN.md#ref-097) · [传输与融合：大语言模型的跨架构融合](<https://arxiv.org/abs/2602.05495>)
- [111](../references/101-200.zh-CN.md#ref-111) · [重新审视神经网络表征的相似性](<https://proceedings.mlr.press/v97/kornblith19a.html>)
- 370 · [利用多层次最优传输对齐模型各层与不同脑区的表征](../references/301-400.zh-CN.md#ref-370)

</details>

<a id="fig12"></a>

### 图 12 · 知识来源的贡献与相互干扰

<details>
<summary>本节引用（6）</summary>

- [036](../references/001-100.zh-CN.md#ref-036) · [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>)
- [037](../references/001-100.zh-CN.md#ref-037) · [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>)
- [097](../references/001-100.zh-CN.md#ref-097) · [传输与融合：大语言模型的跨架构融合](<https://arxiv.org/abs/2602.05495>)
- [345](../references/301-400.zh-CN.md#ref-345) · [语言模型能够进行多语言思维链推理](<https://arxiv.org/abs/2210.03057>)
- 355 · [Model Soups：对多个微调模型的权重取平均，在不增加推理时间的情况下提高准确率](../references/301-400.zh-CN.md#ref-355)
- 392 · [MalayMMLU：面向低资源马来语的多任务基准](../references/301-400.zh-CN.md#ref-392)

</details>

---

[← 激发与调控](04-elicitation.zh-CN.md) · [知识与能力评估 →](06-evaluation.zh-CN.md)
