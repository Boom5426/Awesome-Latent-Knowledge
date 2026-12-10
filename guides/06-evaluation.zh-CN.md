[综述首页](../README.zh-CN.md) · [参考文献](../references/README.zh-CN.md)　|　[English](06-evaluation.md) · **简体中文**

# 6. 潜在知识与模型能力的评估

总体准确率看似稳定，具体题目却可能有的由对变错，有的由错变对。本章区分三种评估对象：单个知识项、一次具体回答，以及模型整体。对每项指标，还要问它所用的信号何时可得，以及哪些实际结果验证了它的判断。

## 本章小节

- [6.1 · 测量不同访问条件下的知识可用性](#sec-6-1)
- [6.2 · 测量知识表征的稳定性](#sec-6-2)
- [6.3 · 利用内部信号评估回答与模型能力](#sec-6-3)
- [6.4 · 比较知识激发与迁移的收益和成本](#sec-6-4)
- [6.5 · 为可复现的评估选择基准与工具](#sec-6-5)

## 代表研究

**[MMBench：你的多模态模型是全能选手吗？](<https://arxiv.org/abs/2307.06281>)** · [§6.2](#sec-6-2)  
CircularEval 保持图像与问题不变，循环调整候选答案的位置。逐题考察每种排列下的表现，可以发现只测一次时看不到的顺序敏感性。

**[重新审视神经网络表征的相似性](<https://proceedings.mlr.press/v97/kornblith19a.html>)** · [§6.2](#sec-6-2)  
中心化核对齐（CKA）比较两组表征如何刻画同一批样本之间的关系。即使整体几何结构接近，单道题的答案能否保持稳定仍需另行检验。

**[语言模型（大多）知道自己知道什么](<https://arxiv.org/abs/2207.05221>)** · [§6.3](#sec-6-3)  
预测模型能否回答一个问题，与判断某个具体答案是否正确，所需的评估目标不同。置信度在陌生任务上是否仍然校准，还需要进一步检验。

<a id="sec-6"></a>

## 本章引言

<details>
<summary>本节引用（15）</summary>

- [003](../references/001-100.zh-CN.md#ref-003) · [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>)
- [017](../references/001-100.zh-CN.md#ref-017) · [大语言模型的知识边界：综述](<https://aclanthology.org/2025.acl-long.256/>)
- [018](../references/001-100.zh-CN.md#ref-018) · [引出潜在知识：如何判断眼见是否为实](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- [060](../references/001-100.zh-CN.md#ref-060) · [多语言模型如何记忆？探究多语言事实回忆机制](<https://arxiv.org/abs/2410.14387>)
- 094 · [语言表征投影：能否在多语言模型中跨语言迁移事实知识？](../references/001-100.zh-CN.md#ref-094)
- 220 · [一致性表象之下：探究大语言模型的跨语言知识表征共享](../references/201-300.zh-CN.md#ref-220)
- [418](../references/401-482.zh-CN.md#ref-418) · [用认知框架衡量通向通用人工智能的进展](<https://arxiv.org/abs/2605.28405>)
- 419 · [当大语言模型遇上布鲁姆分类法：从认知视角审视模型评估](../references/401-482.zh-CN.md#ref-419)
- 420 · [迈向 AI-45 法则：通往可信通用人工智能的路线图](../references/401-482.zh-CN.md#ref-420)
- 421 · [观点：用通用人工智能能力分级衡量通往 AGI 的进展](../references/401-482.zh-CN.md#ref-421)
- 422 · [从 Alexa、Siri 到 Cortana：语音助手入门](../references/401-482.zh-CN.md#ref-422)
- [423](../references/401-482.zh-CN.md#ref-423) · [GPT-4 技术报告](<https://arxiv.org/abs/2303.08774>)
- [424](../references/401-482.zh-CN.md#ref-424) · [Gemini：一族高能力多模态模型](<https://arxiv.org/abs/2312.11805>)
- 425 · [元认知与认知监控：认知发展研究的新领域](../references/401-482.zh-CN.md#ref-425)
- [426](../references/401-482.zh-CN.md#ref-426) · [大语言模型中的元认知：基础、进展与机遇](<https://arxiv.org/abs/2607.11881>)

</details>

<a id="sec-6-1"></a>

## 6.1 · 测量不同访问条件下的知识可用性

模型要找回某一条事实，最少需要什么帮助？

<details>
<summary>本节引用（26）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [012](../references/001-100.zh-CN.md#ref-012) · [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>)
- [024](../references/001-100.zh-CN.md#ref-024) · [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>)
- [025](../references/001-100.zh-CN.md#ref-025) · [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>)
- [026](../references/001-100.zh-CN.md#ref-026) · [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)
- [060](../references/001-100.zh-CN.md#ref-060) · [多语言模型如何记忆？探究多语言事实回忆机制](<https://arxiv.org/abs/2410.14387>)
- [062](../references/001-100.zh-CN.md#ref-062) · [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>)
- 072 · [RAVEL：评估可解释性方法解耦语言模型表征的能力](../references/001-100.zh-CN.md#ref-072)
- 093 · [语义枢纽假说：语言模型跨语言和模态共享语义表征](../references/001-100.zh-CN.md#ref-093)
- 108 · [刻画语言模型的事实回忆机制](../references/101-200.zh-CN.md#ref-108)
- [109](../references/101-200.zh-CN.md#ref-109) · [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>)
- [112](../references/101-200.zh-CN.md#ref-112) · [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>)
- 134 · [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/101-200.zh-CN.md#ref-134)
- 135 · [剖析自回归语言模型如何回忆事实关联](../references/101-200.zh-CN.md#ref-135)
- 174 · [这是你在寻找的子空间吗？子空间激活修补中的可解释性错觉](../references/101-200.zh-CN.md#ref-174)
- 180 · [Llama 是用英语工作的吗？论多语言 Transformer 的潜在语言](../references/101-200.zh-CN.md#ref-180)
- 182 · [预训练 Transformer 中的知识回路](../references/101-200.zh-CN.md#ref-182)
- 213 · [遗忘式探测：通过遗忘式反事实解释模型行为](../references/201-300.zh-CN.md#ref-213)
- [215](../references/201-300.zh-CN.md#ref-215) · [用于解释神经自然语言处理模型的因果中介分析：以性别偏见为例](<https://arxiv.org/abs/2004.12265>)
- 227 · [语言特异性神经元：大语言模型多语言能力的关键](../references/201-300.zh-CN.md#ref-227)
- 241 · [区分语言与思维：激活修补揭示 Transformer 中语言无关的概念表征](../references/201-300.zh-CN.md#ref-241)
- 311 · [跳转得太晚：探索大语言模型回答多跳问题的局限](../references/301-400.zh-CN.md#ref-311)
- 313 · [丰富的知识来源带来复杂的知识冲突：重新校准模型以反映相互矛盾的证据](../references/301-400.zh-CN.md#ref-313)
- 404 · [仅有准确率还不够](../references/401-482.zh-CN.md#ref-404)
- 427 · [在选择题与开放式作答之间：以无选项的确定性评分评估大语言模型](../references/401-482.zh-CN.md#ref-427)
- 437 · [大语言模型会在内部进行多跳推理吗？](../references/401-482.zh-CN.md#ref-437)

</details>

<a id="sec-6-2"></a>

## 6.2 · 测量知识表征的稳定性

改写提示后答案依然正确，它相对最强干扰项的得分优势也保持住了吗？

<details>
<summary>本节引用（18）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [012](../references/001-100.zh-CN.md#ref-012) · [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>)
- [038](../references/001-100.zh-CN.md#ref-038) · [评估多模态大语言模型中潜在知识的稳定性](<https://arxiv.org/abs/2611.32566>)
- [060](../references/001-100.zh-CN.md#ref-060) · [多语言模型如何记忆？探究多语言事实回忆机制](<https://arxiv.org/abs/2410.14387>)
- [109](../references/101-200.zh-CN.md#ref-109) · [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>)
- [110](../references/101-200.zh-CN.md#ref-110) · [MMBench：你的多模态模型是全能选手吗？](<https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/959_ECCV_2024_paper.php>)
- [111](../references/101-200.zh-CN.md#ref-111) · [重新审视神经网络表征的相似性](<https://proceedings.mlr.press/v97/kornblith19a.html>)
- [112](../references/101-200.zh-CN.md#ref-112) · [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>)
- 180 · [Llama 是用英语工作的吗？论多语言 Transformer 的潜在语言](../references/101-200.zh-CN.md#ref-180)
- [214](../references/201-300.zh-CN.md#ref-214) · [可用语言表达的表征在语言模型中构成全局工作空间](<https://arxiv.org/abs/2607.15495>)
- 221 · [MC-MKE：强调模态一致性的细粒度多模态知识编辑基准](../references/201-300.zh-CN.md#ref-221)
- [222](../references/201-300.zh-CN.md#ref-222) · [评估并调控多模态大语言模型的模态偏好](<https://proceedings.mlr.press/v306/zhang26ed.html>)
- 227 · [语言特异性神经元：大语言模型多语言能力的关键](../references/201-300.zh-CN.md#ref-227)
- [336](../references/301-400.zh-CN.md#ref-336) · [Qwen2.5 技术报告](<https://arxiv.org/abs/2412.15115>)
- [441](../references/401-482.zh-CN.md#ref-441) · [配对时正确，拆分后出错：多模态大语言模型中模态专属神经元的解耦与编辑](<https://arxiv.org/abs/2606.17057>)
- [442](../references/401-482.zh-CN.md#ref-442) · [通过统计检验为表征相似性提供依据](<https://proceedings.neurips.cc/paper/2021/hash/0c0bf917c7942b5a08df71f9da626f97-Abstract.html>)
- [443](../references/401-482.zh-CN.md#ref-443) · [将 CKA 用作深度学习相似性度量的可靠性](<https://openreview.net/forum?id=8HRvyxc606>)
- [444](../references/401-482.zh-CN.md#ref-444) · [缓解多模态推理中的模态失衡](<https://arxiv.org/abs/2510.02608>)

</details>

<a id="sec-6-3"></a>

## 6.3 · 利用内部信号评估回答与模型能力

这个信号在生成前就能取得吗，它用来预测能否答对，还是判断一条已有回答？

<details>
<summary>本节引用（32）</summary>

- [039](../references/001-100.zh-CN.md#ref-039) · [用简单的事实性探针检测长篇自然语言生成中的幻觉](<https://aclanthology.org/2025.findings-emnlp.880/>)
- [040](../references/001-100.zh-CN.md#ref-040) · [DV-Lens：揭示语言模型参数的功能组织](<https://arxiv.org/abs/2610.04489>)
- [058](../references/001-100.zh-CN.md#ref-058) · [Transformer 的前馈层是键值记忆](<https://aclanthology.org/2021.emnlp-main.446/>)
- 113 · [大语言模型知道自己不知道什么吗？](../references/101-200.zh-CN.md#ref-113)
- 114 · [利用语义熵检测大语言模型中的幻觉](../references/101-200.zh-CN.md#ref-114)
- [115](../references/101-200.zh-CN.md#ref-115) · [Circe：利用组件交互一致性实现免训练的大语言模型自评估](<https://arxiv.org/abs/2611.07948>)
- 125 · [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/101-200.zh-CN.md#ref-125)
- [130](../references/101-200.zh-CN.md#ref-130) · [语言模型的综合评估](<https://arxiv.org/abs/2211.09110>)
- 142 · [语言模型并非总会说出其所想：思维链提示中不忠实的解释](../references/101-200.zh-CN.md#ref-142)
- 157 · [大语言模型分别编码有害性和拒答](../references/101-200.zh-CN.md#ref-157)
- 160 · [语言模型的拒答行为由单一方向介导](../references/101-200.zh-CN.md#ref-160)
- 191 · [每种语言都重要：论大语言模型的多语言安全性](../references/101-200.zh-CN.md#ref-191)
- [195](../references/101-200.zh-CN.md#ref-195) · [真值的几何结构：大语言模型对真假陈述数据的表征中涌现的线性结构](<https://arxiv.org/abs/2310.06824>)
- 196 · [大语言模型的内部状态知道它何时在说谎](../references/101-200.zh-CN.md#ref-196)
- [231](../references/201-300.zh-CN.md#ref-231) · [Llama 3 模型家族](<https://arxiv.org/abs/2407.21783>)
- [262](../references/201-300.zh-CN.md#ref-262) · [EmoRSS：缓解大语言模型中由情绪诱发的过度拒答](<https://arxiv.org/abs/2610.04998>)
- [336](../references/301-400.zh-CN.md#ref-336) · [Qwen2.5 技术报告](<https://arxiv.org/abs/2412.15115>)
- [440](../references/401-482.zh-CN.md#ref-440) · [语言模型（大多）知道自己知道什么](<https://arxiv.org/abs/2207.05221>)
- 445 · [大语言模型元认知能力有限的证据](../references/401-482.zh-CN.md#ref-445)
- [446](../references/401-482.zh-CN.md#ref-446) · [内省觉知的机制](<https://proceedings.mlr.press/v306/macar26a.html>)
- 447 · [在人工智能的内省中区分直接访问与推断](../references/401-482.zh-CN.md#ref-447)
- 448 · [监测可监测性](../references/401-482.zh-CN.md#ref-448)
- [449](../references/401-482.zh-CN.md#ref-449) · [语义熵探针：稳健、低成本地检测大语言模型幻觉](<https://arxiv.org/abs/2406.15927>)
- 450 · [利用大语言模型内部状态的序列离散度学习估计不确定性](../references/401-482.zh-CN.md#ref-450)
- [451](../references/401-482.zh-CN.md#ref-451) · [信息流揭示何时可以信任语言模型](<https://proceedings.mlr.press/v306/xu26c.html>)
- 452 · [从潜在推理模型中解码自我知识，用于选择性预测和自适应路由](../references/401-482.zh-CN.md#ref-452)
- [453](../references/401-482.zh-CN.md#ref-453) · [选择性标签问题：在存在不可观测因素时评估算法预测](<https://doi.org/10.1145/3097983.3098066>)
- 454 · [自然语言自编码器可无监督生成对大语言模型激活的解释](../references/401-482.zh-CN.md#ref-454)
- [455](../references/401-482.zh-CN.md#ref-455) · [监测推理模型的不当行为及诱发推理过程隐蔽化的风险](<https://arxiv.org/abs/2503.11926>)
- [456](../references/401-482.zh-CN.md#ref-456) · [Lingua-SafetyBench：多语言视觉语言模型安全评估基准](<https://arxiv.org/abs/2601.22737>)
- [457](../references/401-482.zh-CN.md#ref-457) · [通过因果表征学习发现语言模型的层次化潜在能力](<https://openreview.net/forum?id=DLY5xHswjA>)
- [458](../references/401-482.zh-CN.md#ref-458) · [超越模仿游戏：量化并外推语言模型的能力](<https://arxiv.org/abs/2206.04615>)

</details>

<a id="sec-6-4"></a>

## 6.4 · 比较知识激发与迁移的收益和成本

这项改动纠正了哪些错误、丢掉了哪些原本正确的答案，又增加了多少推理开销？

<details>
<summary>本节引用（30）</summary>

- [001](../references/001-100.zh-CN.md#ref-001) · [学习与表现：一项整合性综述](<https://doi.org/10.1177/1745691615569000>)
- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [033](../references/001-100.zh-CN.md#ref-033) · [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [036](../references/001-100.zh-CN.md#ref-036) · [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>)
- [037](../references/001-100.zh-CN.md#ref-037) · [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>)
- [080](../references/001-100.zh-CN.md#ref-080) · [通过激活工程引导语言模型](<https://arxiv.org/abs/2308.10248>)
- 082 · [通过对比式激活加法引导 Llama 2](../references/001-100.zh-CN.md#ref-082)
- [088](../references/001-100.zh-CN.md#ref-088) · [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>)
- [099](../references/001-100.zh-CN.md#ref-099) · [SAVERA：通过稀疏对齐与视觉证据复用连接冻结的视觉模型和语言模型](<https://arxiv.org/abs/2611.32828>)
- [109](../references/101-200.zh-CN.md#ref-109) · [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>)
- 116 · [我们真的应该编辑语言模型吗？论编辑后语言模型的评估](../references/101-200.zh-CN.md#ref-116)
- 117 · [MQuAKE：通过多跳问题评估语言模型的知识编辑效果](../references/101-200.zh-CN.md#ref-117)
- 118 · [MergeBench：领域专用大语言模型融合基准](../references/101-200.zh-CN.md#ref-118)
- [119](../references/101-200.zh-CN.md#ref-119) · [衡量 AI 完成长时程软件任务的能力](<https://doi.org/10.52202/085713-3086>)
- [130](../references/101-200.zh-CN.md#ref-130) · [语言模型的综合评估](<https://arxiv.org/abs/2211.09110>)
- 131 · [预训练、提示与预测：自然语言处理提示方法的系统综述](../references/101-200.zh-CN.md#ref-131)
- [171](../references/101-200.zh-CN.md#ref-171) · [重新思考示例的作用：什么让上下文学习奏效？](<https://doi.org/10.18653/v1/2022.emnlp-main.759>)
- [268](../references/201-300.zh-CN.md#ref-268) · [用于改进 ChatGPT 提示工程的提示模式目录](<https://arxiv.org/abs/2302.11382>)
- [345](../references/301-400.zh-CN.md#ref-345) · [语言模型能够进行多语言思维链推理](<https://arxiv.org/abs/2210.03057>)
- 355 · [Model Soups：对多个微调模型的权重取平均，在不增加推理时间的情况下提高准确率](../references/301-400.zh-CN.md#ref-355)
- 389 · [Twin-Merging：在模型融合中动态整合模块化专长](../references/301-400.zh-CN.md#ref-389)
- [390](../references/301-400.zh-CN.md#ref-390) · [Branch-Train-MiX：将多个专家大语言模型组合成混合专家大语言模型](<https://arxiv.org/abs/2403.07816>)
- 404 · [仅有准确率还不够](../references/401-482.zh-CN.md#ref-404)
- [463](../references/401-482.zh-CN.md#ref-463) · [衡量 2025 年初的人工智能对资深开源开发者生产率的影响](<https://arxiv.org/abs/2507.09089>)
- [464](../references/401-482.zh-CN.md#ref-464) · [工作场景中的生成式人工智能](<https://doi.org/10.1093/qje/qjae044>)
- 465 · [具备深层语言理解能力的照片级逼真文本到图像扩散模型](../references/401-482.zh-CN.md#ref-465)
- [466](../references/401-482.zh-CN.md#ref-466) · [基于 CLIP 潜在表征的分层文本条件图像生成](<https://arxiv.org/abs/2204.06125>)
- [467](../references/401-482.zh-CN.md#ref-467) · [观点：人工智能不应是一场模仿游戏——半人马式人机协作评估](<https://proceedings.mlr.press/v267/haupt25a.html>)
- [468](../references/401-482.zh-CN.md#ref-468) · [通过发现和迁移 AlphaZero 中的概念弥合人机知识差距](<https://doi.org/10.1073/pnas.2406675122>)

</details>

<a id="sec-6-5"></a>

## 6.5 · 为可复现的评估选择基准与工具

另一位评估者能否凭记录的模型接口、输入和评分规则复现结果？

<details>
<summary>本节引用（40）</summary>

- [004](../references/001-100.zh-CN.md#ref-004) · [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>)
- [010](../references/001-100.zh-CN.md#ref-010) · [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [012](../references/001-100.zh-CN.md#ref-012) · [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>)
- [018](../references/001-100.zh-CN.md#ref-018) · [引出潜在知识：如何判断眼见是否为实](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- 022 · [大语言模型评估综述](../references/001-100.zh-CN.md#ref-022)
- [024](../references/001-100.zh-CN.md#ref-024) · [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>)
- [025](../references/001-100.zh-CN.md#ref-025) · [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>)
- [029](../references/001-100.zh-CN.md#ref-029) · [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>)
- [038](../references/001-100.zh-CN.md#ref-038) · [评估多模态大语言模型中潜在知识的稳定性](<https://arxiv.org/abs/2611.32566>)
- [040](../references/001-100.zh-CN.md#ref-040) · [DV-Lens：揭示语言模型参数的功能组织](<https://arxiv.org/abs/2610.04489>)
- [055](../references/001-100.zh-CN.md#ref-055) · [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [056](../references/001-100.zh-CN.md#ref-056) · [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [062](../references/001-100.zh-CN.md#ref-062) · [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>)
- 064 · [Gemma Scope：开放覆盖 Gemma 2 各层的稀疏自编码器](../references/001-100.zh-CN.md#ref-064)
- [070](../references/001-100.zh-CN.md#ref-070) · [面向机制可解释性的自动回路发现](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- 071 · [归因修补优于自动回路发现](../references/001-100.zh-CN.md#ref-071)
- [109](../references/101-200.zh-CN.md#ref-109) · [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>)
- [112](../references/101-200.zh-CN.md#ref-112) · [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>)
- [120](../references/101-200.zh-CN.md#ref-120) · [ToolSandbox：用于评估大语言模型工具使用能力的有状态对话交互基准](<https://aclanthology.org/2025.findings-naacl.65/>)
- 121 · [FActScore：以原子事实为单位细粒度评估长文本生成的事实准确率](../references/101-200.zh-CN.md#ref-121)
- [122](../references/101-200.zh-CN.md#ref-122) · [SAEBench：评估语言模型可解释性研究中稀疏自编码器的综合基准](<https://arxiv.org/abs/2503.09532>)
- [123](../references/101-200.zh-CN.md#ref-123) · [MIB：机制可解释性基准](<https://proceedings.mlr.press/v267/mueller25a.html>)
- [130](../references/101-200.zh-CN.md#ref-130) · [语言模型的综合评估](<https://arxiv.org/abs/2211.09110>)
- 162 · [FreshLLMs：借助搜索引擎增强，让大语言模型利用最新信息](../references/101-200.zh-CN.md#ref-162)
- 174 · [这是你在寻找的子空间吗？子空间激活修补中的可解释性错觉](../references/101-200.zh-CN.md#ref-174)
- 179 · [探索语言模型激活修补的最佳实践：指标与方法](../references/101-200.zh-CN.md#ref-179)
- [194](../references/101-200.zh-CN.md#ref-194) · [解释 GPT：Logit Lens（输出分数透镜）](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>)
- 220 · [一致性表象之下：探究大语言模型的跨语言知识表征共享](../references/201-300.zh-CN.md#ref-220)
- [457](../references/401-482.zh-CN.md#ref-457) · [通过因果表征学习发现语言模型的层次化潜在能力](<https://openreview.net/forum?id=DLY5xHswjA>)
- [458](../references/401-482.zh-CN.md#ref-458) · [超越模仿游戏：量化并外推语言模型的能力](<https://arxiv.org/abs/2206.04615>)
- 459 · [评估大型视觉语言模型的物体幻觉](../references/401-482.zh-CN.md#ref-459)
- 460 · [共形语言建模](../references/401-482.zh-CN.md#ref-460)
- [461](../references/401-482.zh-CN.md#ref-461) · [τ-bench：面向真实应用领域的工具、智能体与用户交互基准](<https://openreview.net/forum?id=roNSXZpUDN>)
- [462](../references/401-482.zh-CN.md#ref-462) · [引导能感知评估情境的语言模型表现得如同已部署](<https://proceedings.iclr.cc/paper_files/paper/2026/hash/9334fd3a5170dbfe74eae4755f6c5f89-Abstract-Conference.html>)
- 469 · [文化何处消隐：揭示文本到图像生成中的文化差距](../references/401-482.zh-CN.md#ref-469)
- 470 · [哪一条评论毒性更强？来自 Jigsaw 评论毒性严重程度评级任务的研究发现](../references/401-482.zh-CN.md#ref-470)
- 471 · [语法纠错：前沿方法综述](../references/401-482.zh-CN.md#ref-471)
- 472 · [MVTec AD 2 数据集：面向无监督异常检测的复杂场景](../references/401-482.zh-CN.md#ref-472)
- 473 · [ChangeRD：面向未对齐遥感图像的配准与变化检测一体化框架](../references/401-482.zh-CN.md#ref-473)
- 474 · [评估大语言模型生成的社会科学数据在统计特征上是否真实](../references/401-482.zh-CN.md#ref-474)

</details>

## 论文中的图表

<a id="fig13"></a>

### 图 13 · 评估对象与测量内容

<details>
<summary>本节引用（5）</summary>

- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [025](../references/001-100.zh-CN.md#ref-025) · [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>)
- [040](../references/001-100.zh-CN.md#ref-040) · [DV-Lens：揭示语言模型参数的功能组织](<https://arxiv.org/abs/2610.04489>)
- [109](../references/101-200.zh-CN.md#ref-109) · [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>)
- [112](../references/101-200.zh-CN.md#ref-112) · [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>)

</details>

<a id="fig14"></a>

### 图 14 · 评估涉及的能力领域

<details>
<summary>本节引用（93）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [003](../references/001-100.zh-CN.md#ref-003) · [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>)
- [004](../references/001-100.zh-CN.md#ref-004) · [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>)
- [010](../references/001-100.zh-CN.md#ref-010) · [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [011](../references/001-100.zh-CN.md#ref-011) · [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>)
- [012](../references/001-100.zh-CN.md#ref-012) · [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>)
- [013](../references/001-100.zh-CN.md#ref-013) · [语言模型能够表征空间与时间](<https://arxiv.org/abs/2310.02207>)
- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [018](../references/001-100.zh-CN.md#ref-018) · [引出潜在知识：如何判断眼见是否为实](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- 019 · [定位、引导与改进：大语言模型中可用于指导干预的机制可解释性研究综述](../references/001-100.zh-CN.md#ref-019)
- [024](../references/001-100.zh-CN.md#ref-024) · [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>)
- [025](../references/001-100.zh-CN.md#ref-025) · [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>)
- [026](../references/001-100.zh-CN.md#ref-026) · [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)
- [028](../references/001-100.zh-CN.md#ref-028) · [DoLa：通过对比不同层进行解码，提升大语言模型输出的事实性](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>)
- [031](../references/001-100.zh-CN.md#ref-031) · [从自然语言监督中学习可迁移的视觉模型](<https://arxiv.org/abs/2103.00020>)
- [046](../references/001-100.zh-CN.md#ref-046) · [训练大语言模型在连续潜在空间中推理](<https://arxiv.org/abs/2412.06769>)
- [048](../references/001-100.zh-CN.md#ref-048) · [涌现的世界表征：探索在合成任务上训练的序列模型](<https://arxiv.org/abs/2210.13382>)
- [052](../references/001-100.zh-CN.md#ref-052) · [大语言模型中的功能向量](<https://arxiv.org/abs/2310.15213>)
- [054](../references/001-100.zh-CN.md#ref-054) · [宪法式 AI：利用 AI 反馈实现无害性](<https://arxiv.org/abs/2212.08073>)
- [055](../references/001-100.zh-CN.md#ref-055) · [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [056](../references/001-100.zh-CN.md#ref-056) · [稀疏自编码器能在语言模型中发现高度可解释的特征](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [058](../references/001-100.zh-CN.md#ref-058) · [Transformer 的前馈层是键值记忆](<https://aclanthology.org/2021.emnlp-main.446/>)
- [062](../references/001-100.zh-CN.md#ref-062) · [Patchscopes：检视语言模型隐藏表征的统一框架](<https://arxiv.org/abs/2401.06102>)
- 064 · [Gemma Scope：开放覆盖 Gemma 2 各层的稀疏自编码器](../references/001-100.zh-CN.md#ref-064)
- [065](../references/001-100.zh-CN.md#ref-065) · [预训练 Transformer 中的知识神经元](<https://aclanthology.org/2022.acl-long.581/>)
- [066](../references/001-100.zh-CN.md#ref-066) · [上下文学习与归纳头](<https://arxiv.org/abs/2209.11895>)
- [069](../references/001-100.zh-CN.md#ref-069) · [真实模型中的可解释性：GPT-2 Small 识别间接宾语的回路](<https://arxiv.org/abs/2211.00593>)
- [070](../references/001-100.zh-CN.md#ref-070) · [面向机制可解释性的自动回路发现](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- [080](../references/001-100.zh-CN.md#ref-080) · [通过激活工程引导语言模型](<https://arxiv.org/abs/2308.10248>)
- 082 · [通过对比式激活加法引导 Llama 2](../references/001-100.zh-CN.md#ref-082)
- 083 · [推理时干预：引出语言模型的真实答案](../references/001-100.zh-CN.md#ref-083)
- [087](../references/001-100.zh-CN.md#ref-087) · [大规模快速模型编辑](<https://arxiv.org/abs/2110.11309>)
- [088](../references/001-100.zh-CN.md#ref-088) · [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>)
- 090 · [直接偏好优化：你的语言模型其实也是奖励模型](../references/001-100.zh-CN.md#ref-090)
- [092](../references/001-100.zh-CN.md#ref-092) · [利用任务算术编辑模型](<https://arxiv.org/abs/2212.04089>)
- 093 · [语义枢纽假说：语言模型跨语言和模态共享语义表征](../references/001-100.zh-CN.md#ref-093)
- 108 · [刻画语言模型的事实回忆机制](../references/101-200.zh-CN.md#ref-108)
- 113 · [大语言模型知道自己不知道什么吗？](../references/101-200.zh-CN.md#ref-113)
- 125 · [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/101-200.zh-CN.md#ref-125)
- 135 · [剖析自回归语言模型如何回忆事实关联](../references/101-200.zh-CN.md#ref-135)
- 136 · [神经语言模型对意义的隐式表征](../references/101-200.zh-CN.md#ref-136)
- [149](../references/101-200.zh-CN.md#ref-149) · [经历顿悟的 Transformer 是隐式推理器：从机制上探究泛化的边界](<https://arxiv.org/abs/2405.15071>)
- [156](../references/101-200.zh-CN.md#ref-156) · [从机制上理解对齐算法：以 DPO 和毒性为例](<https://arxiv.org/abs/2401.01967>)
- 157 · [大语言模型分别编码有害性和拒答](../references/101-200.zh-CN.md#ref-157)
- 160 · [语言模型的拒答行为由单一方向介导](../references/101-200.zh-CN.md#ref-160)
- 165 · [标签词是锚点：从信息流角度理解上下文学习](../references/101-200.zh-CN.md#ref-165)
- 175 · [定位能够指导编辑吗？语言模型中基于因果关系的定位与知识编辑之间的意外差异](../references/101-200.zh-CN.md#ref-175)
- 177 · [迈向单义性：用字典学习分解语言模型](../references/101-200.zh-CN.md#ref-177)
- 178 · [Transformer 回路的数学框架](../references/101-200.zh-CN.md#ref-178)
- 180 · [Llama 是用英语工作的吗？论多语言 Transformer 的潜在语言](../references/101-200.zh-CN.md#ref-180)
- 182 · [预训练 Transformer 中的知识回路](../references/101-200.zh-CN.md#ref-182)
- [194](../references/101-200.zh-CN.md#ref-194) · [解释 GPT：Logit Lens（输出分数透镜）](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>)
- [195](../references/101-200.zh-CN.md#ref-195) · [真值的几何结构：大语言模型对真假陈述数据的表征中涌现的线性结构](<https://arxiv.org/abs/2310.06824>)
- 196 · [大语言模型的内部状态知道它何时在说谎](../references/101-200.zh-CN.md#ref-196)
- [198](../references/101-200.zh-CN.md#ref-198) · [线性表征假说与大语言模型的几何结构](<https://arxiv.org/abs/2311.03658>)
- 200 · [Transformer 语言模型中关系解码的线性特性](../references/101-200.zh-CN.md#ref-200)
- 208 · [GPT-2 如何判断“大于”？解释预训练语言模型的数学能力](../references/201-300.zh-CN.md#ref-208)
- 209 · [利用因果中介分析从机制上解释语言模型的算术推理](../references/201-300.zh-CN.md#ref-209)
- [215](../references/201-300.zh-CN.md#ref-215) · [用于解释神经自然语言处理模型的因果中介分析：以性别偏见为例](<https://arxiv.org/abs/2004.12265>)
- [222](../references/201-300.zh-CN.md#ref-222) · [评估并调控多模态大语言模型的模态偏好](<https://proceedings.mlr.press/v306/zhang26ed.html>)
- [224](../references/201-300.zh-CN.md#ref-224) · [规模化探索单义性：从 Claude 3 Sonnet 中提取可解释特征](<https://arxiv.org/abs/2605.29358>)
- 226 · [寻找基于预训练 Transformer 的语言模型中的技能神经元](../references/201-300.zh-CN.md#ref-226)
- 227 · [语言特异性神经元：大语言模型多语言能力的关键](../references/201-300.zh-CN.md#ref-227)
- [230](../references/201-300.zh-CN.md#ref-230) · [H-Neurons：论大语言模型中幻觉相关神经元的存在、影响与起源](<https://arxiv.org/abs/2512.01797>)
- 233 · [编辑语言模型中的事实性知识](../references/201-300.zh-CN.md#ref-233)
- 235 · [识别并干预大语言模型中的安全关键参数](../references/201-300.zh-CN.md#ref-235)
- 237 · [语言模型中的推理回路：三段论推理的机制解释](../references/201-300.zh-CN.md#ref-237)
- 240 · [解耦大语言模型中的数学推理：对内部机制的方法论研究](../references/201-300.zh-CN.md#ref-240)
- [259](../references/201-300.zh-CN.md#ref-259) · [表征工程：一种自上而下研究人工智能透明性的方法](<https://arxiv.org/abs/2310.01405>)
- 260 · [TruthX：在真实性表征空间中编辑大语言模型以缓解幻觉](../references/201-300.zh-CN.md#ref-260)
- 264 · [通过回路熔断机制改善对齐与鲁棒性](../references/201-300.zh-CN.md#ref-264)
- [268](../references/201-300.zh-CN.md#ref-268) · [用于改进 ChatGPT 提示工程的提示模式目录](<https://arxiv.org/abs/2302.11382>)
- 273 · [上下文学习会形成任务向量](../references/201-300.zh-CN.md#ref-273)
- 285 · [语言模型实现了简单的 Word2Vec 式向量运算](../references/201-300.zh-CN.md#ref-285)
- 298 · [ASGuard：通过缩放激活缓解定向越狱攻击](../references/201-300.zh-CN.md#ref-298)
- 309 · [记忆注入：在推理阶段纠正 Transformer 语言模型的多跳推理错误](../references/301-400.zh-CN.md#ref-309)
- 311 · [跳转得太晚：探索大语言模型回答多跳问题的局限](../references/301-400.zh-CN.md#ref-311)
- 314 · [已对齐大语言模型中的安全层：保障大语言模型安全的关键](../references/301-400.zh-CN.md#ref-314)
- [317](../references/301-400.zh-CN.md#ref-317) · [智能体记忆内部发生了什么？从涌现到诊断的回路分析](<https://arxiv.org/abs/2605.03354>)
- 420 · [迈向 AI-45 法则：通往可信通用人工智能的路线图](../references/401-482.zh-CN.md#ref-420)
- 428 · [Flamingo：面向少样本学习的视觉语言模型](../references/401-482.zh-CN.md#ref-428)
- 429 · [人工神经网络中的多模态神经元](../references/401-482.zh-CN.md#ref-429)
- 430 · [揭示语言模型的视觉感知：基于注意力头的分析方法](../references/401-482.zh-CN.md#ref-430)
- 431 · [为什么 LLaVA 视觉语言模型用英语回应图像？](../references/401-482.zh-CN.md#ref-431)
- [432](../references/401-482.zh-CN.md#ref-432) · [GPT-2 语言模型中的通用神经元](<https://openreview.net/forum?id=ZeI104QZ8I>)
- 433 · [多模态语言模型中的事实回忆机制能从文本迁移到语音吗？](../references/401-482.zh-CN.md#ref-433)
- 434 · [能否在没有下游任务数据的情况下激发多语言 Transformer 的跨语言迁移能力？](../references/401-482.zh-CN.md#ref-434)
- [435](../references/401-482.zh-CN.md#ref-435) · [通过机制可解释性衡量顿悟式泛化（grokking）的进展](<https://arxiv.org/abs/2301.05217>)
- [436](../references/401-482.zh-CN.md#ref-436) · [大语言模型中的隐式推理：综合综述](<https://arxiv.org/abs/2509.02350>)
- 437 · [大语言模型会在内部进行多跳推理吗？](../references/401-482.zh-CN.md#ref-437)
- 438 · [探索语言模型多步推理能力的机制解释](../references/401-482.zh-CN.md#ref-438)
- 439 · [语言模型能够对自身的内部激活进行元认知监控与调节](../references/401-482.zh-CN.md#ref-439)
- [440](../references/401-482.zh-CN.md#ref-440) · [语言模型（大多）知道自己知道什么](<https://arxiv.org/abs/2207.05221>)

</details>

<a id="fig15"></a>

### 图 15 · 四种稳定性度量

<details>
<summary>本节引用（2）</summary>

- [038](../references/001-100.zh-CN.md#ref-038) · [评估多模态大语言模型中潜在知识的稳定性](<https://arxiv.org/abs/2611.32566>)
- [112](../references/101-200.zh-CN.md#ref-112) · [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>)

</details>

<a id="table8"></a>

### 表 8 · 评估方法

<details>
<summary>本节引用（43）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [004](../references/001-100.zh-CN.md#ref-004) · [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>)
- [010](../references/001-100.zh-CN.md#ref-010) · [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [012](../references/001-100.zh-CN.md#ref-012) · [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>)
- [026](../references/001-100.zh-CN.md#ref-026) · [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)
- [037](../references/001-100.zh-CN.md#ref-037) · [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>)
- [038](../references/001-100.zh-CN.md#ref-038) · [评估多模态大语言模型中潜在知识的稳定性](<https://arxiv.org/abs/2611.32566>)
- [040](../references/001-100.zh-CN.md#ref-040) · [DV-Lens：揭示语言模型参数的功能组织](<https://arxiv.org/abs/2610.04489>)
- [109](../references/101-200.zh-CN.md#ref-109) · [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>)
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
- 125 · [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/101-200.zh-CN.md#ref-125)
- [130](../references/101-200.zh-CN.md#ref-130) · [语言模型的综合评估](<https://arxiv.org/abs/2211.09110>)
- 142 · [语言模型并非总会说出其所想：思维链提示中不忠实的解释](../references/101-200.zh-CN.md#ref-142)
- 162 · [FreshLLMs：借助搜索引擎增强，让大语言模型利用最新信息](../references/101-200.zh-CN.md#ref-162)
- [163](../references/101-200.zh-CN.md#ref-163) · [EviCast：通过共享的回答校准预测检索收益](<https://arxiv.org/abs/2611.02387>)
- [195](../references/101-200.zh-CN.md#ref-195) · [真值的几何结构：大语言模型对真假陈述数据的表征中涌现的线性结构](<https://arxiv.org/abs/2310.06824>)
- [440](../references/401-482.zh-CN.md#ref-440) · [语言模型（大多）知道自己知道什么](<https://arxiv.org/abs/2207.05221>)
- [441](../references/401-482.zh-CN.md#ref-441) · [配对时正确，拆分后出错：多模态大语言模型中模态专属神经元的解耦与编辑](<https://arxiv.org/abs/2606.17057>)
- [446](../references/401-482.zh-CN.md#ref-446) · [内省觉知的机制](<https://proceedings.mlr.press/v306/macar26a.html>)
- 448 · [监测可监测性](../references/401-482.zh-CN.md#ref-448)
- [449](../references/401-482.zh-CN.md#ref-449) · [语义熵探针：稳健、低成本地检测大语言模型幻觉](<https://arxiv.org/abs/2406.15927>)
- 450 · [利用大语言模型内部状态的序列离散度学习估计不确定性](../references/401-482.zh-CN.md#ref-450)
- [451](../references/401-482.zh-CN.md#ref-451) · [信息流揭示何时可以信任语言模型](<https://proceedings.mlr.press/v306/xu26c.html>)
- 452 · [从潜在推理模型中解码自我知识，用于选择性预测和自适应路由](../references/401-482.zh-CN.md#ref-452)
- [456](../references/401-482.zh-CN.md#ref-456) · [Lingua-SafetyBench：多语言视觉语言模型安全评估基准](<https://arxiv.org/abs/2601.22737>)
- [458](../references/401-482.zh-CN.md#ref-458) · [超越模仿游戏：量化并外推语言模型的能力](<https://arxiv.org/abs/2206.04615>)
- 459 · [评估大型视觉语言模型的物体幻觉](../references/401-482.zh-CN.md#ref-459)
- 460 · [共形语言建模](../references/401-482.zh-CN.md#ref-460)
- [461](../references/401-482.zh-CN.md#ref-461) · [τ-bench：面向真实应用领域的工具、智能体与用户交互基准](<https://openreview.net/forum?id=roNSXZpUDN>)
- [462](../references/401-482.zh-CN.md#ref-462) · [引导能感知评估情境的语言模型表现得如同已部署](<https://proceedings.iclr.cc/paper_files/paper/2026/hash/9334fd3a5170dbfe74eae4755f6c5f89-Abstract-Conference.html>)
- [463](../references/401-482.zh-CN.md#ref-463) · [衡量 2025 年初的人工智能对资深开源开发者生产率的影响](<https://arxiv.org/abs/2507.09089>)
- [464](../references/401-482.zh-CN.md#ref-464) · [工作场景中的生成式人工智能](<https://doi.org/10.1093/qje/qjae044>)

</details>

---

[← 迁移与融合](05-transfer.zh-CN.md) · [挑战与未来方向 →](07-open-questions.zh-CN.md)
