[综述首页](../README.zh-CN.md) · [参考文献](../references/README.zh-CN.md)　|　[English](01-introduction.md) · **简体中文**

# 1. 引言

同一个事实，换一种问法，模型就可能想不起来。视觉问答则可能让我们高估模型：即使忽略图像，它有时也能碰巧答对。这两种情形引出了三个需要分别回答的问题：模型学过什么，给定的访问方式能引出什么，它作出判断时又实际用到了什么？

[九项实验及其证据边界](evidence.zh-CN.md)

<a id="sec-1"></a>

## 引言文献

<details>
<summary>本节引用（44）</summary>

- [001](../references/001-100.zh-CN.md#ref-001) · [学习与表现：一项整合性综述](<https://doi.org/10.1177/1745691615569000>)
- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [003](../references/001-100.zh-CN.md#ref-003) · [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>)
- [004](../references/001-100.zh-CN.md#ref-004) · [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>)
- [005](../references/001-100.zh-CN.md#ref-005) · [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>)
- 006 · [默会维度](../references/001-100.zh-CN.md#ref-006)
- [007](../references/001-100.zh-CN.md#ref-007) · [知道如何做与知道某事为真：主席演讲](<https://academic.oup.com/aristotelian/article-abstract/46/1/1/1805552>)
- [008](../references/001-100.zh-CN.md#ref-008) · [让 VQA 中的“视觉”真正发挥作用：提升图像理解在视觉问答中的地位](<https://arxiv.org/abs/1612.00837>)
- 009 · [使事情发生：因果解释理论](../references/001-100.zh-CN.md#ref-009)
- [010](../references/001-100.zh-CN.md#ref-010) · [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [011](../references/001-100.zh-CN.md#ref-011) · [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>)
- [012](../references/001-100.zh-CN.md#ref-012) · [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>)
- [013](../references/001-100.zh-CN.md#ref-013) · [语言模型能够表征空间与时间](<https://arxiv.org/abs/2310.02207>)
- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- 015 · [大语言模型理解能力的机制性指标](../references/001-100.zh-CN.md#ref-015)
- [016](../references/001-100.zh-CN.md#ref-016) · [大语言模型中的知识机制：综述与展望](<https://aclanthology.org/2024.findings-emnlp.416/>)
- [017](../references/001-100.zh-CN.md#ref-017) · [大语言模型的知识边界：综述](<https://aclanthology.org/2025.acl-long.256/>)
- [018](../references/001-100.zh-CN.md#ref-018) · [引出潜在知识：如何判断眼见是否为实](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- 019 · [定位、引导与改进：大语言模型中可用于指导干预的机制可解释性研究综述](../references/001-100.zh-CN.md#ref-019)
- [020](../references/001-100.zh-CN.md#ref-020) · [面向 AI 安全的机制可解释性：综述](<https://arxiv.org/abs/2404.14082>)
- 021 · [大语言模型、多模态大语言模型及其他模型的融合：方法、理论、应用与机遇](../references/001-100.zh-CN.md#ref-021)
- 022 · [大语言模型评估综述](../references/001-100.zh-CN.md#ref-022)
- [023](../references/001-100.zh-CN.md#ref-023) · [MME-Survey：多模态大语言模型评估综合综述](<https://arxiv.org/abs/2411.15296>)
- [024](../references/001-100.zh-CN.md#ref-024) · [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>)
- [025](../references/001-100.zh-CN.md#ref-025) · [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>)
- [026](../references/001-100.zh-CN.md#ref-026) · [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)
- [027](../references/001-100.zh-CN.md#ref-027) · [无监督发现大语言模型知识面临的挑战](<https://arxiv.org/abs/2312.10029>)
- [028](../references/001-100.zh-CN.md#ref-028) · [DoLa：通过对比不同层进行解码，提升大语言模型输出的事实性](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>)
- [029](../references/001-100.zh-CN.md#ref-029) · [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>)
- [030](../references/001-100.zh-CN.md#ref-030) · [AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>)
- [031](../references/001-100.zh-CN.md#ref-031) · [从自然语言监督中学习可迁移的视觉模型](<https://arxiv.org/abs/2103.00020>)
- [032](../references/001-100.zh-CN.md#ref-032) · [用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>)
- [033](../references/001-100.zh-CN.md#ref-033) · [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [034](../references/001-100.zh-CN.md#ref-034) · [在语言模型智能体之间传递激活值](<https://proceedings.mlr.press/v267/ramesh25a.html>)
- [035](../references/001-100.zh-CN.md#ref-035) · [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>)
- [036](../references/001-100.zh-CN.md#ref-036) · [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>)
- [037](../references/001-100.zh-CN.md#ref-037) · [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>)
- [038](../references/001-100.zh-CN.md#ref-038) · [评估多模态大语言模型中潜在知识的稳定性](<https://arxiv.org/abs/2611.32566>)
- [039](../references/001-100.zh-CN.md#ref-039) · [用简单的事实性探针检测长篇自然语言生成中的幻觉](<https://aclanthology.org/2025.findings-emnlp.880/>)
- [040](../references/001-100.zh-CN.md#ref-040) · [DV-Lens：揭示语言模型参数的功能组织](<https://arxiv.org/abs/2610.04489>)
- [041](../references/001-100.zh-CN.md#ref-041) · [通过大语言模型程序搜索取得的数学发现](<https://www.nature.com/articles/s41586-023-06924-6>)
- 042 · [利用 AlphaFold 高精度预测蛋白质结构](../references/001-100.zh-CN.md#ref-042)
- [043](../references/001-100.zh-CN.md#ref-043) · [世界模型](<https://arxiv.org/abs/1803.10122>)
- [044](../references/001-100.zh-CN.md#ref-044) · [ReAct：让语言模型协同进行推理与行动](<https://arxiv.org/abs/2210.03629>)

</details>

## 论文中的图表

<a id="table1"></a>

### 表 1 · 相关研究传统

<details>
<summary>本节引用（8）</summary>

- [016](../references/001-100.zh-CN.md#ref-016) · [大语言模型中的知识机制：综述与展望](<https://aclanthology.org/2024.findings-emnlp.416/>)
- [017](../references/001-100.zh-CN.md#ref-017) · [大语言模型的知识边界：综述](<https://aclanthology.org/2025.acl-long.256/>)
- [018](../references/001-100.zh-CN.md#ref-018) · [引出潜在知识：如何判断眼见是否为实](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- 019 · [定位、引导与改进：大语言模型中可用于指导干预的机制可解释性研究综述](../references/001-100.zh-CN.md#ref-019)
- [020](../references/001-100.zh-CN.md#ref-020) · [面向 AI 安全的机制可解释性：综述](<https://arxiv.org/abs/2404.14082>)
- 021 · [大语言模型、多模态大语言模型及其他模型的融合：方法、理论、应用与机遇](../references/001-100.zh-CN.md#ref-021)
- 022 · [大语言模型评估综述](../references/001-100.zh-CN.md#ref-022)
- [023](../references/001-100.zh-CN.md#ref-023) · [MME-Survey：多模态大语言模型评估综合综述](<https://arxiv.org/abs/2411.15296>)

</details>

<a id="fig1"></a>

### 图 1 · 综述结构

---

[基础与组织 →](02-foundations.zh-CN.md)
