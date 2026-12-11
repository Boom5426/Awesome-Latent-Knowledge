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

- [AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>) · [书目](../references/a-d.zh-CN.md#wu2025axbench)
- [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>) · [书目](../references/e-h.zh-CN.md#akiba2025evolutionary)
- [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>) · [书目](../references/e-h.zh-CN.md#jiang2020can)
- [用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>) · [书目](../references/i-m.zh-CN.md#bansal2024llm)
- [大语言模型、多模态大语言模型及其他模型的融合：方法、理论、应用与机遇](../references/i-m.zh-CN.md#yang2026mergingsurvey)
- [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [书目](../references/n-r.zh-CN.md#cheng2026platoskey)
- [WizardMath：通过强化的 Evol-Instruct 增强大语言模型的数学推理能力](../references/s-z.zh-CN.md#luo2025wizardmath)

</details>

<a id="sec-5-1"></a>

## 5.1 · 识别可复用的知识与互补来源

复合任务中的哪些步骤可由各供体独立完成，哪些需要组合它们的能力？

<details>
<summary>本节引用（29）</summary>

- [一致性表象之下：探究大语言模型的跨语言知识表征共享](../references/a-d.zh-CN.md#ifergan2025beneath)
- [让视觉具备推理能力：通过模型合并理解感知与推理](<https://arxiv.org/abs/2505.05464>) · [书目](../references/a-d.zh-CN.md#chen2025bring)
- [Transformer 语言模型中回路组件的跨任务复用](../references/a-d.zh-CN.md#merullo2024circuit)
- [视觉语言模型是否在不同模态间共享安全神经元？](<https://aclanthology.org/2026.emnlp-main.471/>) · [书目](../references/a-d.zh-CN.md#li2026vlmsafety)
- [利用任务算术编辑模型](<https://arxiv.org/abs/2212.04089>) · [书目](../references/e-h.zh-CN.md#ilharco2022editing)
- [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>) · [书目](../references/e-h.zh-CN.md#akiba2025evolutionary)
- [探索和预测自然语言处理任务间的可迁移性](../references/e-h.zh-CN.md#vu2020exploring)
- [寻找基于预训练 Transformer 的语言模型中的技能神经元](../references/e-h.zh-CN.md#wang2022finding)
- [多语言模型如何记忆？探究多语言事实回忆机制](<https://arxiv.org/abs/2410.14387>) · [书目](../references/e-h.zh-CN.md#fierro2024multilingual)
- [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>) · [书目](../references/e-h.zh-CN.md#guo2026hub)
- [语言模型能够进行多语言思维链推理](<https://arxiv.org/abs/2210.03057>) · [书目](../references/i-m.zh-CN.md#shi2022language)
- [语言模型可利用跨任务上下文学习应对数据稀缺的新任务](../references/i-m.zh-CN.md#chatterjee2024language)
- [语言表征投影：能否在多语言模型中跨语言迁移事实知识？](../references/i-m.zh-CN.md#xu2023language)
- [语言特异性神经元：大语言模型多语言能力的关键](../references/i-m.zh-CN.md#tang2024language)
- [用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>) · [书目](../references/i-m.zh-CN.md#bansal2024llm)
- [MergeBench：领域专用大语言模型融合基准](../references/i-m.zh-CN.md#he2026mergebench)
- [一个锚点，统一对齐：大型视觉语言模型的多语言与多模态安全对齐](<https://arxiv.org/abs/2607.27917>) · [书目](../references/n-r.zh-CN.md#shi2026one)
- [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [书目](../references/n-r.zh-CN.md#cheng2026platoskey)
- [预测语言模型领域专家之间的可融合性](../references/n-r.zh-CN.md#dervishaj-etal-2026-predicting)
- [语言模型的拒答行为由单一方向介导](../references/n-r.zh-CN.md#arditi2024refusal)
- [SafeNexus：发现并引导多模态大语言模型中跨模态通用的安全神经元](<https://arxiv.org/abs/2607.28969>) · [书目](../references/s-z.zh-CN.md#yu2026safenexus)
- [Safety Kernel：面向大语言模型跨语言防御的机制对齐](<https://arxiv.org/abs/2610.24614>) · [书目](../references/s-z.zh-CN.md#xie2026safety)
- [切空间中的任务算术：改进预训练模型的编辑](../references/s-z.zh-CN.md#ortiz2023task)
- [语义枢纽假说：语言模型跨语言和模态共享语义表征](../references/s-z.zh-CN.md#wu2025semantic)
- [迈向可解释的序列续写：分析大语言模型中的共享回路](../references/s-z.zh-CN.md#lan2024towards)
- [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>) · [书目](../references/s-z.zh-CN.md#shi2026tracerouter)
- [大规模模型合并中，哪些因素最重要？](<https://arxiv.org/abs/2410.03617>) · [书目](../references/s-z.zh-CN.md#yadav2025mergingscale)
- [谁在架起安全之桥？识别并定向干预跨语言共享的安全通路](<https://arxiv.org/abs/2608.09095>) · [书目](../references/s-z.zh-CN.md#miao2026bridges)
- [谁在传递安全能力？识别并定向干预跨语言共享的安全神经元](<https://arxiv.org/abs/2602.01283>) · [书目](../references/s-z.zh-CN.md#zhang2026transfers)

</details>

<a id="sec-5-2"></a>

## 5.2 · 跨模型对齐表征与组件

在两个模型的表征之间学到的对应关系，换一组输入后还能匹配到目标特征吗？

<details>
<summary>本节引用（29）</summary>

- [只需注意力机制](<https://arxiv.org/abs/1706.03762>) · [书目](../references/a-d.zh-CN.md#vaswani2023attentionneed)
- [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>) · [书目](../references/a-d.zh-CN.md#geiger2025causal)
- [趋同演化：不同语言模型如何学到相似的数值表征](<https://arxiv.org/abs/2604.20817>) · [书目](../references/a-d.zh-CN.md#lksurvey1x7)
- [趋同学习：不同神经网络会学到相同的表征吗？](<https://arxiv.org/abs/1511.07543>) · [书目](../references/a-d.zh-CN.md#li2015convergent)
- [利用交叉编码器（Crosscoders）进行跨架构模型差异分析：无监督发现大语言模型之间的差异](<https://arxiv.org/abs/2602.11729>) · [书目](../references/a-d.zh-CN.md#jiralerspong2026diff)
- [无需联合训练的跨语言对齐：单语语言模型会形成通用表征吗？](../references/a-d.zh-CN.md#zhou2026monolingual)
- [概念的柏拉图式表征在大语言模型之间的可迁移性](../references/a-d.zh-CN.md#huang2025cross)
- [大语言模型与视觉语言模型在推理时会使用相同的神经元吗？跨模态迁移的证据与机制](<https://arxiv.org/abs/2602.19058>) · [书目](../references/a-d.zh-CN.md#cui2026llms)
- [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>) · [书目](../references/e-h.zh-CN.md#akiba2025evolutionary)
- [功能对齐可能产生误导：重新审视模型拼接](../references/e-h.zh-CN.md#smith2025functional)
- [Git Re-Basin：考虑置换对称性的模型融合](<https://arxiv.org/abs/2209.04836>) · [书目](../references/e-h.zh-CN.md#ainsworth2022git)
- [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>) · [书目](../references/e-h.zh-CN.md#guo2026hub)
- [用典型相关分析理解神经网络的表征相似性](../references/i-m.zh-CN.md#morcos2018insights)
- [通过语义对齐实现潜在空间转换](../references/i-m.zh-CN.md#maiorca2023latent)
- [Mistral 7B](<https://arxiv.org/abs/2310.06825>) · [书目](../references/i-m.zh-CN.md#jiang2023mistral7b)
- [通过最优传输实现模型融合](../references/i-m.zh-CN.md#singh2020model)
- [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [书目](../references/n-r.zh-CN.md#cheng2026platoskey)
- [观点：柏拉图表征假说](<https://proceedings.mlr.press/v235/huh24a.html>) · [书目](../references/n-r.zh-CN.md#huh2024platonic)
- [REPAIR：通过重新归一化置换后的激活来修复模型插值](<https://arxiv.org/abs/2211.08403>) · [书目](../references/n-r.zh-CN.md#jordan2022repair)
- [利用多层次最优传输对齐模型各层与不同脑区的表征](../references/n-r.zh-CN.md#shah2026representational)
- [重审柏拉图表征假说：亚里士多德视角](<https://arxiv.org/abs/2602.14486>) · [书目](../references/n-r.zh-CN.md#groger2026revisiting)
- [上下文词表征模型的相似性分析](<https://aclanthology.org/2020.acl-main.422/>) · [书目](../references/s-z.zh-CN.md#wu2020similarity)
- [重新审视神经网络表征的相似性](<https://proceedings.mlr.press/v97/kornblith19a.html>) · [书目](../references/s-z.zh-CN.md#kornblith2019similarity)
- [软匹配距离：一种能刻画单神经元调谐特性的神经表征度量](../references/s-z.zh-CN.md#khosla2024soft)
- [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>) · [书目](../references/s-z.zh-CN.md#dou2026superai)
- [SVCCA：用于研究深度学习动态和可解释性的奇异向量典型相关分析](../references/s-z.zh-CN.md#raghu2017svcca)
- [传输与融合：大语言模型的跨架构融合](<https://arxiv.org/abs/2602.05495>) · [书目](../references/s-z.zh-CN.md#cui2026transport)
- [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>) · [书目](../references/s-z.zh-CN.md#alain2016understanding)
- [ZipIt!：无需训练即可融合面向不同任务的模型](../references/s-z.zh-CN.md#stoica2024zipit)

</details>

<a id="sec-5-3"></a>

## 5.3 · 检验接收模型如何使用传入的信息

供体是在唤起已有答案、给当前样本补充线索，还是帮助接收模型处理新样本？

<details>
<summary>本节引用（23）</summary>

- [激活空间干预可在大语言模型之间迁移](<https://proceedings.mlr.press/v267/oozeer25a.html>) · [书目](../references/a-d.zh-CN.md#oozeer2025interventions)
- [让视觉具备推理能力：通过模型合并理解感知与推理](<https://arxiv.org/abs/2505.05464>) · [书目](../references/a-d.zh-CN.md#chen2025bring)
- [Cache-to-Cache：大语言模型之间的直接语义通信](../references/a-d.zh-CN.md#fu2026cache)
- [在语言模型智能体之间传递激活值](<https://proceedings.mlr.press/v267/ramesh25a.html>) · [书目](../references/a-d.zh-CN.md#ramesh2025communicating)
- [CONTRANS：通过概念移植实现由弱到强的对齐工程](../references/a-d.zh-CN.md#dong2025contrans)
- [Cross-LoRA：面向异构大语言模型的无数据 LoRA 迁移框架](<https://arxiv.org/abs/2508.05232>) · [书目](../references/a-d.zh-CN.md#xia2025cross)
- [概念的柏拉图式表征在大语言模型之间的可迁移性](../references/a-d.zh-CN.md#huang2025cross)
- [图像问答的模型与数据探索](../references/e-h.zh-CN.md#ren2015exploring)
- [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>) · [书目](../references/e-h.zh-CN.md#jiang2020can)
- [跨模态技能注入研究：场景、方法与超参数](../references/i-m.zh-CN.md#xu-etal-2026-investigating-cross)
- [通过语义对齐实现潜在空间转换](../references/i-m.zh-CN.md#maiorca2023latent)
- [通过层交换实现大语言模型的零样本跨语言迁移](../references/i-m.zh-CN.md#bandarkar2025layer)
- [用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>) · [书目](../references/i-m.zh-CN.md#bansal2024llm)
- [MathVista：评估基础模型在视觉情境中的数学推理能力](../references/i-m.zh-CN.md#lu2024mathvista)
- [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>) · [书目](../references/n-r.zh-CN.md#ghandeharioun2024patchscopes)
- [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [书目](../references/n-r.zh-CN.md#cheng2026platoskey)
- [重新审视通过模型拼接比较神经表征的方法](../references/n-r.zh-CN.md#bansal2021revisiting)
- [SAVERA：通过稀疏对齐与视觉证据复用连接冻结的视觉模型和语言模型](<https://arxiv.org/abs/2611.32828>) · [书目](../references/s-z.zh-CN.md#shen2026savera)
- [StitchLLM：逐块提供大语言模型推理服务](../references/s-z.zh-CN.md#hu2025stitchllm)
- [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>) · [书目](../references/s-z.zh-CN.md#dou2026superai)
- [通过模型拼接在语言模型之间迁移线性特征](../references/s-z.zh-CN.md#chen2026transferring)
- [传输与融合：大语言模型的跨架构融合](<https://arxiv.org/abs/2602.05495>) · [书目](../references/s-z.zh-CN.md#cui2026transport)
- [在不同架构间免训练迁移任务向量](<https://proceedings.mlr.press/v306/rinaldi26a.html>) · [书目](../references/s-z.zh-CN.md#rinaldi2026theseus)

</details>

<a id="sec-5-4"></a>

## 5.4 · 融合多个知识来源并控制干扰

融合中加入一个专家模型后，哪些任务变好，哪些原本相容的更新开始相互干扰？

<details>
<summary>本节引用（35）</summary>

- [真实场景下大语言模型融合的系统研究](<https://arxiv.org/abs/2511.21437>) · [书目](../references/a-d.zh-CN.md#hitit2025systematic)
- [ACE-Merging：利用自适应协方差估计实现无数据模型合并](<https://arxiv.org/abs/2603.02945>) · [书目](../references/a-d.zh-CN.md#lksurvey2x9)
- [AdaMerging：面向多任务学习的自适应模型融合](../references/a-d.zh-CN.md#yang2024adamerging)
- [Branch-Train-MiX：将多个专家大语言模型组合成混合专家大语言模型](<https://arxiv.org/abs/2403.07816>) · [书目](../references/a-d.zh-CN.md#sukhbaatar2024btx)
- [CAT Merging：无需训练即可化解模型融合冲突](<https://proceedings.mlr.press/v267/sun25i.html>) · [书目](../references/a-d.zh-CN.md#sun2025catmerging)
- [CollabEdit：迈向无损的协作式知识编辑](../references/a-d.zh-CN.md#zheng2025collabedit)
- [进化策略中完全去随机化的自适应机制](../references/a-d.zh-CN.md#hansen2001completely)
- [通过合并语言模型权重实现无数据知识融合](<https://openreview.net/forum?id=FCnohuR6AnM>) · [书目](../references/a-d.zh-CN.md#jin2023regmean)
- [利用任务算术编辑模型](<https://arxiv.org/abs/2212.04089>) · [书目](../references/e-h.zh-CN.md#ilharco2022editing)
- [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>) · [书目](../references/e-h.zh-CN.md#akiba2025evolutionary)
- [语言模型能够进行多语言思维链推理](<https://arxiv.org/abs/2210.03057>) · [书目](../references/i-m.zh-CN.md#shi2022language)
- [语言模型是超级马里奥：从同源模型中免费获取能力](<https://proceedings.mlr.press/v235/yu24p.html>) · [书目](../references/i-m.zh-CN.md#yu2024dare)
- [LoRA：大语言模型的低秩适配](<https://arxiv.org/abs/2106.09685>) · [书目](../references/i-m.zh-CN.md#hu2021lora)
- [LoRARetriever：在真实混合任务中根据输入检索与组合 LoRA](../references/i-m.zh-CN.md#zhao2024loraretriever)
- [融合生成知识与检索知识以回答开放域问题](../references/i-m.zh-CN.md#zhang2023combo)
- [通过 Fisher 加权平均融合模型](../references/i-m.zh-CN.md#matena2022fisher)
- [大语言模型、多模态大语言模型及其他模型的融合：方法、理论、应用与机遇](../references/i-m.zh-CN.md#yang2026mergingsurvey)
- [兼顾每项任务：利用共享子空间与任务专属子空间进行各向同性模型融合](<https://proceedings.mlr.press/v267/marczak25a.html>) · [书目](../references/n-r.zh-CN.md#marczak2025isotropic)
- [论涌现能力与模型融合](<https://arxiv.org/abs/2609.24504>) · [书目](../references/n-r.zh-CN.md#zhou2026emergentmerge)
- [正交模型合并](<https://arxiv.org/abs/2602.05943>) · [书目](../references/n-r.zh-CN.md#lksurvey2x20)
- [超大规模神经网络：稀疏门控的混合专家层](<https://arxiv.org/abs/1701.06538>) · [书目](../references/n-r.zh-CN.md#shazeer2017outrageously)
- [面向多任务模型融合的“表征手术”](<https://proceedings.mlr.press/v235/yang24t.html>) · [书目](../references/n-r.zh-CN.md#yang2024surgery)
- [基于概率建模的模型融合“表征手术”](../references/n-r.zh-CN.md#wei2025representation)
- [丰富的知识来源带来复杂的知识冲突：重新校准模型以反映相互矛盾的证据](../references/n-r.zh-CN.md#chen2022rich)
- [SimMerge：从相似性信号中学习选择融合算子](<https://arxiv.org/abs/2601.09473>) · [书目](../references/s-z.zh-CN.md#bolton2026simmerge)
- [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>) · [书目](../references/s-z.zh-CN.md#dou2026superai)
- [Switch Transformers：通过简单高效的稀疏机制将模型扩展至万亿参数](../references/s-z.zh-CN.md#fedus2022switch)
- [任务奇异向量：减少模型融合中的任务干扰](../references/s-z.zh-CN.md#gargiulo2025task)
- [基于 LoRA 的持续学习中面向知识共享与隔离的任务驱动子空间分解](<https://arxiv.org/abs/2603.00191>) · [书目](../references/s-z.zh-CN.md#lksurvey1x8)
- [TIES-Merging：消解模型融合时的干扰](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#yadav2023ties)
- [训练验证器求解数学应用题](<https://arxiv.org/abs/2110.14168>) · [书目](../references/s-z.zh-CN.md#cobbe2021training)
- [传输与融合：大语言模型的跨架构融合](<https://arxiv.org/abs/2602.05495>) · [书目](../references/s-z.zh-CN.md#cui2026transport)
- [在不同架构间免训练迁移任务向量](<https://proceedings.mlr.press/v306/rinaldi26a.html>) · [书目](../references/s-z.zh-CN.md#rinaldi2026theseus)
- [Twin-Merging：在模型融合中动态整合模块化专长](../references/s-z.zh-CN.md#lu2024twin)
- [大规模模型合并中，哪些因素最重要？](<https://arxiv.org/abs/2410.03617>) · [书目](../references/s-z.zh-CN.md#yadav2025mergingscale)

</details>

<a id="sec-5-5"></a>

## 5.5 · 在部署约束下保持已有能力

经过融合或压缩，部署后的模型还能答对哪些它原本就能答对的题目？

<details>
<summary>本节引用（38）</summary>

- [一种简单有效的大语言模型剪枝方法](../references/a-d.zh-CN.md#sun2024simple)
- [大语言模型预训练中的隐藏层蒸馏研究](<https://arxiv.org/abs/2605.11513>) · [书目](../references/a-d.zh-CN.md#lksurvey2x25)
- [仅有准确率还不够](../references/a-d.zh-CN.md#dutta2024accuracy)
- [BARQ：以均衡的码本优化实现大语言模型的低比特量化](<https://arxiv.org/abs/2610.04490>) · [书目](../references/a-d.zh-CN.md#cui2026barq)
- [超越离群值：由数值与结构双重敏感性驱动的无数据逐层混合精度量化](<https://arxiv.org/abs/2603.17354>) · [书目](../references/a-d.zh-CN.md#lksurvey1x10)
- [Branch-Train-MiX：将多个专家大语言模型组合成混合专家大语言模型](<https://arxiv.org/abs/2403.07816>) · [书目](../references/a-d.zh-CN.md#sukhbaatar2024btx)
- [语言模型能将新事实持续编码到权重中吗？](<https://arxiv.org/abs/2607.11020>) · [书目](../references/a-d.zh-CN.md#o2026can)
- [语言模型对零散事实的持续记忆](<https://arxiv.org/abs/2411.07175>) · [书目](../references/a-d.zh-CN.md#chen2024continual)
- [蒸馏神经网络中的知识](<https://arxiv.org/abs/1503.02531>) · [书目](../references/a-d.zh-CN.md#hinton2015distilling)
- [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>) · [书目](../references/e-h.zh-CN.md#akiba2025evolutionary)
- [GPTQ：生成式预训练 Transformer 的高精度训练后量化](<https://arxiv.org/abs/2210.17323>) · [书目](../references/e-h.zh-CN.md#frantar2022gptq)
- [预训练语言模型的中间任务迁移学习：何时有效，为何有效？](../references/i-m.zh-CN.md#pruksachatkun2020intermediate)
- [大语言模型的知识融合](../references/i-m.zh-CN.md#wan2024fusellm)
- [语言模型是少样本学习器](../references/i-m.zh-CN.md#brown2020language)
- [语言模型能够进行多语言思维链推理](<https://arxiv.org/abs/2210.03057>) · [书目](../references/i-m.zh-CN.md#shi2022language)
- [学你之所好：通过迁移神经元选择性实现知识蒸馏](<https://arxiv.org/abs/1707.01219>) · [书目](../references/i-m.zh-CN.md#huang2017like)
- [LoRA 学得更少，也忘得更少](<https://arxiv.org/abs/2405.09673>) · [书目](../references/i-m.zh-CN.md#biderman2024lora)
- [衡量大规模多任务语言理解能力](<https://arxiv.org/abs/2009.03300>) · [书目](../references/i-m.zh-CN.md#hendrycks2020measuring)
- [MergeBench：领域专用大语言模型融合基准](../references/i-m.zh-CN.md#he2026mergebench)
- [MiniLM：通过深层自注意力蒸馏实现预训练 Transformer 的任务无关压缩](../references/i-m.zh-CN.md#wang2020minilm)
- [Model Soups：对多个微调模型的权重取平均，在不增加推理时间的情况下提高准确率](../references/i-m.zh-CN.md#wortsman2022model)
- [同策略蒸馏](<https://thinkingmachines.ai/blog/on-policy-distillation/>) · [书目](../references/n-r.zh-CN.md#lu2025onpolicy)
- [同策略蒸馏能教会模型新技能，但不能教给它新知识](<https://arxiv.org/abs/2610.09639>) · [书目](../references/n-r.zh-CN.md#tang2026policy)
- [更新大语言模型知识时，常见知识会传播更多错误](<https://arxiv.org/abs/2609.08067>) · [书目](../references/n-r.zh-CN.md#zhang2026factprop)
- [Rewarded Soups：对不同奖励下微调得到的权重进行插值，探索帕累托最优对齐](../references/n-r.zh-CN.md#rame2023rewarded)
- [零样本模型的鲁棒微调](../references/n-r.zh-CN.md#wortsman2022robust)
- [RULER：长上下文语言模型的实际有效上下文长度是多少？](<https://arxiv.org/abs/2404.06654>) · [书目](../references/n-r.zh-CN.md#hsieh2024ruler)
- [SmolLM3：小型、多语言、长上下文推理模型](<https://huggingface.co/blog/smollm3>) · [书目](../references/s-z.zh-CN.md#bakouch2025smollm3)
- [SparseGPT：大规模语言模型可以一次性完成精确剪枝](../references/s-z.zh-CN.md#frantar2023sparsegpt)
- [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>) · [书目](../references/s-z.zh-CN.md#dou2026superai)
- [压缩的代价：考察压缩对语言模型参数知识的影响](../references/s-z.zh-CN.md#namburi2023cost)
- [缩小语言模型规模的代价：事实回忆先于上下文学习退化](<https://arxiv.org/abs/2310.04680>) · [书目](../references/s-z.zh-CN.md#jin2023cost)
- [TOFU：面向大语言模型的虚构信息遗忘任务](<https://arxiv.org/abs/2401.06121>) · [书目](../references/s-z.zh-CN.md#maini2024tofu)
- [迈向跨分词器蒸馏：适用于大语言模型的通用 logit 蒸馏损失](<https://arxiv.org/abs/2402.12030>) · [书目](../references/s-z.zh-CN.md#boizard2025uld)
- [Twin-Merging：在模型融合中动态整合模块化专长](../references/s-z.zh-CN.md#lu2024twin)
- [揭示并应对大语言模型中的伪遗忘](../references/s-z.zh-CN.md#sun2025unveiling)
- [用具备视角鲁棒性的知识蒸馏加速车辆重识别](../references/s-z.zh-CN.md#xie2021viewpoint)
- [大规模模型合并中，哪些因素最重要？](<https://arxiv.org/abs/2410.03617>) · [书目](../references/s-z.zh-CN.md#yadav2025mergingscale)

</details>

## 论文中的图表

<a id="fig10"></a>

### 图 10 · 知识迁移与融合

<details>
<summary>本节引用（2）</summary>

- [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>) · [书目](../references/e-h.zh-CN.md#akiba2025evolutionary)
- [WizardMath：通过强化的 Evol-Instruct 增强大语言模型的数学推理能力](../references/s-z.zh-CN.md#luo2025wizardmath)

</details>

<a id="table7"></a>

### 表 7 · 知识迁移、融合与保持

<details>
<summary>本节引用（37）</summary>

- [一种简单有效的大语言模型剪枝方法](../references/a-d.zh-CN.md#sun2024simple)
- [ACE-Merging：利用自适应协方差估计实现无数据模型合并](<https://arxiv.org/abs/2603.02945>) · [书目](../references/a-d.zh-CN.md#lksurvey2x9)
- [AdaMerging：面向多任务学习的自适应模型融合](../references/a-d.zh-CN.md#yang2024adamerging)
- [BARQ：以均衡的码本优化实现大语言模型的低比特量化](<https://arxiv.org/abs/2610.04490>) · [书目](../references/a-d.zh-CN.md#cui2026barq)
- [Cache-to-Cache：大语言模型之间的直接语义通信](../references/a-d.zh-CN.md#fu2026cache)
- [CollabEdit：迈向无损的协作式知识编辑](../references/a-d.zh-CN.md#zheng2025collabedit)
- [Command-V：无需训练的表征微调迁移](../references/a-d.zh-CN.md#wang2026command)
- [在语言模型智能体之间传递激活值](<https://proceedings.mlr.press/v267/ramesh25a.html>) · [书目](../references/a-d.zh-CN.md#ramesh2025communicating)
- [CONTRANS：通过概念移植实现由弱到强的对齐工程](../references/a-d.zh-CN.md#dong2025contrans)
- [Cross-LoRA：面向异构大语言模型的无数据 LoRA 迁移框架](<https://arxiv.org/abs/2508.05232>) · [书目](../references/a-d.zh-CN.md#xia2025cross)
- [通过合并语言模型权重实现无数据知识融合](<https://openreview.net/forum?id=FCnohuR6AnM>) · [书目](../references/a-d.zh-CN.md#jin2023regmean)
- [蒸馏神经网络中的知识](<https://arxiv.org/abs/1503.02531>) · [书目](../references/a-d.zh-CN.md#hinton2015distilling)
- [利用任务算术编辑模型](<https://arxiv.org/abs/2212.04089>) · [书目](../references/e-h.zh-CN.md#ilharco2022editing)
- [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>) · [书目](../references/e-h.zh-CN.md#akiba2025evolutionary)
- [Git Re-Basin：考虑置换对称性的模型融合](<https://arxiv.org/abs/2209.04836>) · [书目](../references/e-h.zh-CN.md#ainsworth2022git)
- [GPTQ：生成式预训练 Transformer 的高精度训练后量化](<https://arxiv.org/abs/2210.17323>) · [书目](../references/e-h.zh-CN.md#frantar2022gptq)
- [大语言模型的知识融合](../references/i-m.zh-CN.md#wan2024fusellm)
- [语言模型是超级马里奥：从同源模型中免费获取能力](<https://proceedings.mlr.press/v235/yu24p.html>) · [书目](../references/i-m.zh-CN.md#yu2024dare)
- [用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>) · [书目](../references/i-m.zh-CN.md#bansal2024llm)
- [MiniLM：通过深层自注意力蒸馏实现预训练 Transformer 的任务无关压缩](../references/i-m.zh-CN.md#wang2020minilm)
- [通过最优传输实现模型融合](../references/i-m.zh-CN.md#singh2020model)
- [Model Soups：对多个微调模型的权重取平均，在不增加推理时间的情况下提高准确率](../references/i-m.zh-CN.md#wortsman2022model)
- [同策略蒸馏能教会模型新技能，但不能教给它新知识](<https://arxiv.org/abs/2610.09639>) · [书目](../references/n-r.zh-CN.md#tang2026policy)
- [正交模型合并](<https://arxiv.org/abs/2602.05943>) · [书目](../references/n-r.zh-CN.md#lksurvey2x20)
- [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [书目](../references/n-r.zh-CN.md#cheng2026platoskey)
- [重新审视通过模型拼接比较神经表征的方法](../references/n-r.zh-CN.md#bansal2021revisiting)
- [SAVERA：通过稀疏对齐与视觉证据复用连接冻结的视觉模型和语言模型](<https://arxiv.org/abs/2611.32828>) · [书目](../references/s-z.zh-CN.md#shen2026savera)
- [SparseGPT：大规模语言模型可以一次性完成精确剪枝](../references/s-z.zh-CN.md#frantar2023sparsegpt)
- [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>) · [书目](../references/s-z.zh-CN.md#dou2026superai)
- [SVCCA：用于研究深度学习动态和可解释性的奇异向量典型相关分析](../references/s-z.zh-CN.md#raghu2017svcca)
- [基于 LoRA 的持续学习中面向知识共享与隔离的任务驱动子空间分解](<https://arxiv.org/abs/2603.00191>) · [书目](../references/s-z.zh-CN.md#lksurvey1x8)
- [TIES-Merging：消解模型融合时的干扰](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#yadav2023ties)
- [TinyBERT：面向自然语言理解的 BERT 蒸馏](../references/s-z.zh-CN.md#jiao2020tinybert)
- [迈向跨分词器蒸馏：适用于大语言模型的通用 logit 蒸馏损失](<https://arxiv.org/abs/2402.12030>) · [书目](../references/s-z.zh-CN.md#boizard2025uld)
- [传输与融合：大语言模型的跨架构融合](<https://arxiv.org/abs/2602.05495>) · [书目](../references/s-z.zh-CN.md#cui2026transport)
- [在不同架构间免训练迁移任务向量](<https://proceedings.mlr.press/v306/rinaldi26a.html>) · [书目](../references/s-z.zh-CN.md#rinaldi2026theseus)
- [ZipIt!：无需训练即可融合面向不同任务的模型](../references/s-z.zh-CN.md#stoica2024zipit)

</details>

<a id="fig11"></a>

### 图 11 · 跨模型对齐

<details>
<summary>本节引用（6）</summary>

- [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>) · [书目](../references/e-h.zh-CN.md#guo2026hub)
- [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [书目](../references/n-r.zh-CN.md#cheng2026platoskey)
- [利用多层次最优传输对齐模型各层与不同脑区的表征](../references/n-r.zh-CN.md#shah2026representational)
- [重新审视神经网络表征的相似性](<https://proceedings.mlr.press/v97/kornblith19a.html>) · [书目](../references/s-z.zh-CN.md#kornblith2019similarity)
- [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>) · [书目](../references/s-z.zh-CN.md#dou2026superai)
- [传输与融合：大语言模型的跨架构融合](<https://arxiv.org/abs/2602.05495>) · [书目](../references/s-z.zh-CN.md#cui2026transport)

</details>

<a id="fig12"></a>

### 图 12 · 知识来源的贡献与相互干扰

<details>
<summary>本节引用（6）</summary>

- [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>) · [书目](../references/e-h.zh-CN.md#akiba2025evolutionary)
- [语言模型能够进行多语言思维链推理](<https://arxiv.org/abs/2210.03057>) · [书目](../references/i-m.zh-CN.md#shi2022language)
- [MalayMMLU：面向低资源马来语的多任务基准](../references/i-m.zh-CN.md#poh2024malaymmlu)
- [Model Soups：对多个微调模型的权重取平均，在不增加推理时间的情况下提高准确率](../references/i-m.zh-CN.md#wortsman2022model)
- [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>) · [书目](../references/s-z.zh-CN.md#dou2026superai)
- [传输与融合：大语言模型的跨架构融合](<https://arxiv.org/abs/2602.05495>) · [书目](../references/s-z.zh-CN.md#cui2026transport)

</details>

---

[← 激发与调控](04-elicitation.zh-CN.md) · [知识与能力评估 →](06-evaluation.zh-CN.md)
