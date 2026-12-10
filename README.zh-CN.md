![分层内部表征中的一条路径通向模型输出。](assets/cover.svg)

# 大型基础模型的潜在知识

[English](README.md) · **简体中文**

这是综述 **Understanding and Harnessing Latent Knowledge in Large Foundation Models** 的配套阅读指南。这里的“潜在知识”指模型此前已经学到、在给定任务与访问条件下尚未充分表达或使用的信息与规律。

[项目主页](https://latentknowledge.org/) · [九项代表实验证据](guides/evidence.md#中文) · [完整参考文献](references/README.md)

## 按研究问题阅读

| 章 | 主题 | 阅读时带着的问题 |
|:--:|---|---|
| 1 | [引言](guides/01-introduction.md) | 模型答对时，我们凭什么判断它用了什么知识？ |
| 2 | [基础与组织](guides/02-foundations.md) | 已经学到的内容，在什么条件下才称得上“潜在”？ |
| 3 | [发现与验证](guides/03-discovery.md) | 哪些实验能区分“内部可读出”与“决策用到了”？ |
| 4 | [激发与调控](guides/04-elicitation.md) | 回答改善后，起作用的信息来自哪里？ |
| 5 | [迁移与融合](guides/05-transfer.md) | 接收模型在新样本上能做什么？推理时是否仍依赖供体？ |
| 6 | [知识与能力评估](guides/06-evaluation.md) | 同一知识项的访问是否稳定？内部信号能预示哪些错误？ |
| 7 | [挑战与未来方向](guides/07-open-questions.md) | 哪些独立证据可以验证或推翻从模型中提炼的结论？ |

## 同一道题，三种证据

杯子和书交换位置后，模型会跟着改口吗？如果它仍然答错，探针能从冻结的表征读出正确位置吗？再保持图像不变，只改变候选内部信号，看答案是否按预期变化。这三个实验分别考察外部表达、内部可读性和对决策的影响。

<p align="center"><a href="guides/evidence.md"><img src="assets/spatial-evidence.svg" width="660" alt="同一空间关系下，交换物体、读取表征和干预模型分别支持什么判断。"></a></p>

[查看九项实验的关键对照、结果与证据边界 →](guides/evidence.md#中文)

## 对照论文查找文献

各章保留论文的小节编号。可以沿着小节问题查阅相关来源，也可以从论文中的引用编号反查完整书目及其出现位置。索引依据 **2026 年 12 月 9 日** 的论文版本，收录全部 **482 条参考文献**，包括论文、技术报告和背景资料。

[按论文编号浏览 1–482](references/README.md) · [下载结构化书目](data/references.json)
