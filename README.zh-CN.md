# 理解与利用大型基础模型中的潜在知识

[English](README.md) · **简体中文**

同一个模型可能在一种问法下答错，换一种问法却能回忆起同一事实。我们梳理了模型已经学到哪些知识、在什么条件下能表达出来，以及哪些知识真正参与了它的判断。

[论文原文《Understanding and Harnessing Latent Knowledge in Large Foundation Models》](https://arxiv.org/abs/2612.17246) · [PDF](https://arxiv.org/pdf/2612.17246) · [项目主页](https://latentknowledge.org/) · [参考文献](references/README.zh-CN.md) · [代表实验证据](guides/evidence.zh-CN.md) · [引用本文](#引用本文)

## 综述框架

下图按 [arXiv v1 论文](https://arxiv.org/html/2612.17246v1)中的顺序排列。

[![图 1 以杯子和书的相对位置展示潜在知识的发现、激发、迁移与评估。](assets/fig-01.webp)](assets/fig-01.webp)

**[图 1](https://arxiv.org/html/2612.17246v1#S1.F1)**　杯子与书的相对位置串起了全篇的研究问题：模型如何判断左右？这项能力迁移到另一个模型后，还能用于新场景吗？

| 章节 | 研究问题 |
|---|---|
| [1 · 引言](guides/01-introduction.zh-CN.md) | 模型答对时，我们凭什么判断它用了什么知识？ |
| [2 · 基础与组织](guides/02-foundations.zh-CN.md) | 已经学到的内容，在什么条件下才称得上“潜在”？ |
| [3 · 发现与验证](guides/03-discovery.zh-CN.md) | 哪些实验能区分“内部可读出”与“决策用到了”？ |
| [4 · 激发与调控](guides/04-elicitation.zh-CN.md) | 回答改善后，起作用的信息来自哪里？ |
| [5 · 迁移与融合](guides/05-transfer.zh-CN.md) | 接收模型在新样本上能做什么？推理时是否仍依赖供体？ |
| [6 · 知识与能力评估](guides/06-evaluation.zh-CN.md) | 同一知识项的访问是否稳定？内部信号能预示哪些错误？ |
| [7 · 挑战与未来方向](guides/07-open-questions.zh-CN.md) | 哪些独立证据可以验证或推翻从模型中提炼的结论？ |

**[图 2](https://arxiv.org/html/2612.17246v1#S1.F2)　第 2 至 6 节的潜在知识研究分类**

[![图 2　第 2 至 6 节的潜在知识研究分类](assets/fig-02.webp)](assets/fig-02.webp)

**[图 3](https://arxiv.org/html/2612.17246v1#S2.F3)　潜在知识及其访问条件**

[![图 3　潜在知识及其访问条件](assets/fig-03.webp)](assets/fig-03.webp)

[![图 4 的出生地示例中，模型回答巴黎，探针读出华沙，恢复候选信号后模型改变了回答。](assets/fig-04.webp)](assets/fig-04.webp)

**[图 4](https://arxiv.org/html/2612.17246v1#S3.F4)**　在这个示例中，模型回答巴黎，探针却能读出华沙。恢复候选信号，可以进一步检验它能否改变模型的回答。

[九项代表实验中的关键对照与结论 →](guides/evidence.zh-CN.md)

**[图 5](https://arxiv.org/html/2612.17246v1#S3.F5)　通过探针识别表征中编码的概念**

[![图 5　通过探针识别表征中编码的概念](assets/fig-05.webp)](assets/fig-05.webp)

**[图 6](https://arxiv.org/html/2612.17246v1#S3.F6)　事实回忆的因果追踪**

[![图 6　事实回忆的因果追踪](assets/fig-06.webp)](assets/fig-06.webp)

**[图 7](https://arxiv.org/html/2612.17246v1#S4.F7)　潜在知识的激发与调控**

[![图 7　潜在知识的激发与调控](assets/fig-07.webp)](assets/fig-07.webp)

**[图 8](https://arxiv.org/html/2612.17246v1#S4.F8)　从冻结表征中读出任务信息**

[![图 8　从冻结表征中读出任务信息](assets/fig-08.webp)](assets/fig-08.webp)

**[图 9](https://arxiv.org/html/2612.17246v1#S4.F9)　局部表征干预与信息流控制**

[![图 9　局部表征干预与信息流控制](assets/fig-09.webp)](assets/fig-09.webp)

**[图 10](https://arxiv.org/html/2612.17246v1#S5.F10)　潜在知识的迁移与融合**

[![图 10　潜在知识的迁移与融合](assets/fig-10.webp)](assets/fig-10.webp)

**[图 11](https://arxiv.org/html/2612.17246v1#S5.F11)　跨模型对齐的选择与检验**

[![图 11　跨模型对齐的选择与检验](assets/fig-11.webp)](assets/fig-11.webp)

**[图 12](https://arxiv.org/html/2612.17246v1#S5.F12)　知识融合中各来源的贡献与干扰**

[![图 12　知识融合中各来源的贡献与干扰](assets/fig-12.webp)](assets/fig-12.webp)

**[图 13](https://arxiv.org/html/2612.17246v1#S6.F13)　基础模型潜在知识的评估框架**

[![图 13　基础模型潜在知识的评估框架](assets/fig-13.webp)](assets/fig-13.webp)

**[图 14](https://arxiv.org/html/2612.17246v1#S6.F14)　潜在知识评估涉及的能力领域**

[![图 14　潜在知识评估涉及的能力领域](assets/fig-14.webp)](assets/fig-14.webp)

**[图 15](https://arxiv.org/html/2612.17246v1#S6.F15)　知识表征稳定性的四个视角**

[![图 15　知识表征稳定性的四个视角](assets/fig-15.webp)](assets/fig-15.webp)

**[图 16](https://arxiv.org/html/2612.17246v1#S7.F16)　潜在知识的五个研究方向**

[![图 16　潜在知识的五个研究方向](assets/fig-16.webp)](assets/fig-16.webp)

## 引用本文

```bibtex
@misc{shen2026understandingharnessinglatentknowledge,
  title         = {Understanding and Harnessing Latent Knowledge in Large Foundation Models},
  author        = {Fei Shen and Linrui Xu and Chuancheng Shi and Chenhang Cui and
                   Yixin Xiang and Yue Feng and Shuyi Miao and Jian Yu and
                   Xiaohao Liu and Jinhe Bi and Pengyang Shao and Yanpeng Sun and
                   Xiaobo Xia and Tat-Seng Chua},
  year          = {2026},
  eprint        = {2612.17246},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2612.17246}
}
```


---

## 补充的 MITNC-1.0 许可

[LICENSE-MITNC](LICENSE-MITNC) 仅对 Bo Li（GitHub: `Boom5426`）创作并拥有版权、且未受既有许可或授权约束的原创材料提供补充许可。它不重新授权上游或第三方内容、共同作者或社区贡献、论文、数据集、图表和图片。原有 LICENSE、NOTICE 及此前已授予的许可继续有效；本声明不撤销既有授权。
