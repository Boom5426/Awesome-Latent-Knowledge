[综述首页](../README.zh-CN.md) · [参考文献](../references/README.zh-CN.md)　|　[English](01-introduction.md) · **简体中文**

# 1. 引言

同一个事实，换一种问法，模型就可能想不起来。视觉问答则可能让我们高估模型：即使忽略图像，它有时也能碰巧答对。这两种情形引出了三个需要分别回答的问题：模型学过什么，给定的访问方式能引出什么，它作出判断时又实际用到了什么？

[九项实验及其证据边界](evidence.zh-CN.md)

<a id="sec-1"></a>

## 引言文献

<details>
<summary>本节引用（44）</summary>

- [大语言模型评估综述](../references/a-d.zh-CN.md#chang2024survey)
- [AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>) · [书目](../references/a-d.zh-CN.md#wu2025axbench)
- [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>) · [书目](../references/a-d.zh-CN.md#geiger2025causal)
- [无监督发现大语言模型知识面临的挑战](<https://arxiv.org/abs/2312.10029>) · [书目](../references/a-d.zh-CN.md#farquhar2023challenges)
- [在语言模型智能体之间传递激活值](<https://proceedings.mlr.press/v267/ramesh25a.html>) · [书目](../references/a-d.zh-CN.md#ramesh2025communicating)
- [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>) · [书目](../references/a-d.zh-CN.md#liao2026decodable)
- [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>) · [书目](../references/a-d.zh-CN.md#hewitt2019designing)
- [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>) · [书目](../references/a-d.zh-CN.md#burns2022discovering)
- [DoLa：通过对比不同层进行解码，提升大语言模型输出的事实性](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>) · [书目](../references/a-d.zh-CN.md#chuang2024dola)
- [DV-Lens：揭示语言模型参数的功能组织](<https://arxiv.org/abs/2610.04489>) · [书目](../references/a-d.zh-CN.md#cui2026dv)
- [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>) · [书目](../references/e-h.zh-CN.md#mallen2023eliciting)
- [引出潜在知识：如何判断眼见是否为实](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>) · [书目](../references/e-h.zh-CN.md#christiano2021elk)
- [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>) · [书目](../references/e-h.zh-CN.md#belrose2023eliciting)
- [评估多模态大语言模型中潜在知识的稳定性](<https://arxiv.org/abs/2611.32566>) · [书目](../references/e-h.zh-CN.md#shi2026evaluating)
- [模型融合方案的演化优化](<https://www.nature.com/articles/s42256-024-00975-8>) · [书目](../references/e-h.zh-CN.md#akiba2025evolutionary)
- [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>) · [书目](../references/e-h.zh-CN.md#geiger2024das)
- [利用 AlphaFold 高精度预测蛋白质结构](../references/e-h.zh-CN.md#jumper2021highly)
- [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>) · [书目](../references/e-h.zh-CN.md#jiang2020can)
- [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>) · [书目](../references/e-h.zh-CN.md#guo2026hub)
- [知道如何做与知道某事为真：主席演讲](<https://academic.oup.com/aristotelian/article-abstract/46/1/1/1805552>) · [书目](../references/i-m.zh-CN.md#ryle1946knowing)
- [大语言模型的知识边界：综述](<https://aclanthology.org/2025.acl-long.256/>) · [书目](../references/i-m.zh-CN.md#li2025knowledge)
- [大语言模型中的知识机制：综述与展望](<https://aclanthology.org/2024.findings-emnlp.416/>) · [书目](../references/i-m.zh-CN.md#wang2024knowledge)
- [语言模型能充当知识库吗？](<https://arxiv.org/abs/1909.01066>) · [书目](../references/i-m.zh-CN.md#petroni2019language)
- [语言模型能够表征空间与时间](<https://arxiv.org/abs/2310.02207>) · [书目](../references/i-m.zh-CN.md#gurnee2024language)
- [从自然语言监督中学习可迁移的视觉模型](<https://arxiv.org/abs/2103.00020>) · [书目](../references/i-m.zh-CN.md#radford2021learning)
- [学习与表现：一项整合性综述](<https://doi.org/10.1177/1745691615569000>) · [书目](../references/i-m.zh-CN.md#soderstrom2015learning)
- [用大语言模型增强大语言模型：通过模型组合扩展能力](<https://arxiv.org/abs/2401.02412>) · [书目](../references/i-m.zh-CN.md#bansal2024llm)
- [定位、引导与改进：大语言模型中可用于指导干预的机制可解释性研究综述](../references/i-m.zh-CN.md#zhang2026locate)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [让 VQA 中的“视觉”真正发挥作用：提升图像理解在视觉问答中的地位](<https://arxiv.org/abs/1612.00837>) · [书目](../references/i-m.zh-CN.md#goyal2017making)
- [使事情发生：因果解释理论](../references/i-m.zh-CN.md#woodward2003making)
- [通过大语言模型程序搜索取得的数学发现](<https://www.nature.com/articles/s41586-023-06924-6>) · [书目](../references/i-m.zh-CN.md#romeraparedes2024funsearch)
- [大语言模型理解能力的机制性指标](../references/i-m.zh-CN.md#beckmann2026indicators)
- [面向 AI 安全的机制可解释性：综述](<https://arxiv.org/abs/2404.14082>) · [书目](../references/i-m.zh-CN.md#bereska2024mechanistic)
- [MME-Survey：多模态大语言模型评估综合综述](<https://arxiv.org/abs/2411.15296>) · [书目](../references/i-m.zh-CN.md#fu2024mme)
- [大语言模型、多模态大语言模型及其他模型的融合：方法、理论、应用与机遇](../references/i-m.zh-CN.md#yang2026mergingsurvey)
- [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [书目](../references/n-r.zh-CN.md#cheng2026platoskey)
- [ReAct：让语言模型协同进行推理与行动](<https://arxiv.org/abs/2210.03629>) · [书目](../references/n-r.zh-CN.md#yao2023react)
- [用简单的事实性探针检测长篇自然语言生成中的幻觉](<https://aclanthology.org/2025.findings-emnlp.880/>) · [书目](../references/s-z.zh-CN.md#han2025simple)
- [SuperAI：跨异构基础模型的能力融合](<https://arxiv.org/abs/2610.15322>) · [书目](../references/s-z.zh-CN.md#dou2026superai)
- [默会维度](../references/s-z.zh-CN.md#polanyi1966tacit)
- [TraceRouter：通过路径级干预提升大型基础模型安全性的鲁棒性](<https://arxiv.org/abs/2601.21900>) · [书目](../references/s-z.zh-CN.md#shi2026tracerouter)
- [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>) · [书目](../references/s-z.zh-CN.md#alain2016understanding)
- [世界模型](<https://arxiv.org/abs/1803.10122>) · [书目](../references/s-z.zh-CN.md#ha2018world)

</details>

## 论文中的图表

<a id="table1"></a>

### 表 1 · 相关研究传统

<details>
<summary>本节引用（8）</summary>

- [大语言模型评估综述](../references/a-d.zh-CN.md#chang2024survey)
- [引出潜在知识：如何判断眼见是否为实](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>) · [书目](../references/e-h.zh-CN.md#christiano2021elk)
- [大语言模型的知识边界：综述](<https://aclanthology.org/2025.acl-long.256/>) · [书目](../references/i-m.zh-CN.md#li2025knowledge)
- [大语言模型中的知识机制：综述与展望](<https://aclanthology.org/2024.findings-emnlp.416/>) · [书目](../references/i-m.zh-CN.md#wang2024knowledge)
- [定位、引导与改进：大语言模型中可用于指导干预的机制可解释性研究综述](../references/i-m.zh-CN.md#zhang2026locate)
- [面向 AI 安全的机制可解释性：综述](<https://arxiv.org/abs/2404.14082>) · [书目](../references/i-m.zh-CN.md#bereska2024mechanistic)
- [MME-Survey：多模态大语言模型评估综合综述](<https://arxiv.org/abs/2411.15296>) · [书目](../references/i-m.zh-CN.md#fu2024mme)
- [大语言模型、多模态大语言模型及其他模型的融合：方法、理论、应用与机遇](../references/i-m.zh-CN.md#yang2026mergingsurvey)

</details>

<a id="fig1"></a>

### 图 1 · 综述结构

---

[基础与组织 →](02-foundations.zh-CN.md)
