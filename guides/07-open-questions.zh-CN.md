[综述首页](../README.zh-CN.md) · [参考文献](../references/README.zh-CN.md)　|　[English](07-open-questions.md) · **简体中文**

# 7. 潜在知识研究的挑战与未来方向

一条结论离开最初的实验后，还能经受什么检验？非语言表征的读出结果可以用独立的物理测量核对吗？新的观测能够区分哪些竞争解释？环境改变后，哪些结论需要修订？本章所列研究为这些开放问题提供了起点。

## 本章小节

- [7.1 · 构建面向多种模态的统一潜在知识读出工具](#sec-7-1)
- [7.2 · 从潜在知识中提出并检验新假说](#sec-7-2)
- [7.3 · 形式化描述读出、调控与迁移的条件](#sec-7-3)
- [7.4 · 权衡潜在知识利用的效用与安全性](#sec-7-4)
- [7.5 · 随适用条件的变化修订潜在知识](#sec-7-5)

## 代表研究

**[探测视觉基础模型的三维感知能力](<https://arxiv.org/abs/2404.08636>)** · [§7.1](#sec-7-1)  
这项研究为跨模态读出提供了参照：从单个视角估计深度或表面朝向后，还可以换一个视角，检验读出器能否持续追踪同一表面。

**[通过大语言模型程序搜索取得的数学发现](<https://www.nature.com/articles/s41586-023-06924-6>)** · [§7.2](#sec-7-2)  
FunSearch 将候选程序的生成和检验分开。独立的评估器既提供了验证新发现的办法，也让研究者能够追踪反馈对发现过程的贡献。

**[施为性预测](<https://proceedings.mlr.press/v119/perdomo20a.html>)** · [§7.5](#sec-7-5)  
在研究知识更新时，还需考虑部署本身的影响：预测一旦付诸使用，就可能改变之后观察到的数据。评估一次修订时，需要追踪哪些样本仍获得了独立验证。

<a id="sec-7"></a>

## 本章引言

<details>
<summary>本节引用（10）</summary>

- [010](../references/001-100.zh-CN.md#ref-010) · [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [035](../references/001-100.zh-CN.md#ref-035) · [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>)
- [041](../references/001-100.zh-CN.md#ref-041) · [通过大语言模型程序搜索取得的数学发现](<https://www.nature.com/articles/s41586-023-06924-6>)
- 093 · [语义枢纽假说：语言模型跨语言和模态共享语义表征](../references/001-100.zh-CN.md#ref-093)
- 133 · [用信息论探针研究语言结构](../references/101-200.zh-CN.md#ref-133)
- 162 · [FreshLLMs：借助搜索引擎增强，让大语言模型利用最新信息](../references/101-200.zh-CN.md#ref-162)
- 247 · [当引导偏离方向：语言模型引导的可靠性挑战](../references/201-300.zh-CN.md#ref-247)
- 313 · [丰富的知识来源带来复杂的知识冲突：重新校准模型以反映相互矛盾的证据](../references/301-400.zh-CN.md#ref-313)
- 379 · [功能对齐可能产生误导：重新审视模型拼接](../references/301-400.zh-CN.md#ref-379)
- [468](../references/401-482.zh-CN.md#ref-468) · [通过发现和迁移 AlphaZero 中的概念弥合人机知识差距](<https://doi.org/10.1073/pnas.2406675122>)

</details>

<a id="sec-7-1"></a>

## 7.1 · 构建面向多种模态的统一潜在知识读出工具

对照独立的物理测量，能否分别从声音和视频中读出同一接触时刻？

<details>
<summary>本节引用（19）</summary>

- [005](../references/001-100.zh-CN.md#ref-005) · [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>)
- [010](../references/001-100.zh-CN.md#ref-010) · [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [024](../references/001-100.zh-CN.md#ref-024) · [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>)
- [025](../references/001-100.zh-CN.md#ref-025) · [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>)
- [026](../references/001-100.zh-CN.md#ref-026) · [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)
- [035](../references/001-100.zh-CN.md#ref-035) · [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>)
- [053](../references/001-100.zh-CN.md#ref-053) · [探测视觉基础模型的三维感知能力](<https://arxiv.org/abs/2404.08636>)
- 093 · [语义枢纽假说：语言模型跨语言和模态共享语义表征](../references/001-100.zh-CN.md#ref-093)
- 134 · [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/101-200.zh-CN.md#ref-134)
- 166 · [以末层为中心的特征重组：释放 DINOv3 的三维几何知识以估计单目深度](../references/101-200.zh-CN.md#ref-166)
- 179 · [探索语言模型激活修补的最佳实践：指标与方法](../references/101-200.zh-CN.md#ref-179)
- 213 · [遗忘式探测：通过遗忘式反事实解释模型行为](../references/201-300.zh-CN.md#ref-213)
- 286 · [ImageBind：用一个嵌入空间联结多种模态](../references/201-300.zh-CN.md#ref-286)
- 287 · [LanguageBind：通过基于语言的语义对齐，将视频–语言预训练扩展到 N 种模态](../references/201-300.zh-CN.md#ref-287)
- 346 · [通过语义对齐实现潜在空间转换](../references/301-400.zh-CN.md#ref-346)
- [367](../references/301-400.zh-CN.md#ref-367) · [大语言模型与视觉语言模型在推理时会使用相同的神经元吗？跨模态迁移的证据与机制](<https://arxiv.org/abs/2602.19058>)
- [376](../references/301-400.zh-CN.md#ref-376) · [观点：柏拉图表征假说](<https://proceedings.mlr.press/v235/huh24a.html>)
- 433 · [多模态语言模型中的事实回忆机制能从文本迁移到语音吗？](../references/401-482.zh-CN.md#ref-433)
- [475](../references/401-482.zh-CN.md#ref-475) · [感知可供性：视觉如何引导人爬楼梯](<https://doi.org/10.1037/0096-1523.10.5.683>)

</details>

<a id="sec-7-2"></a>

## 7.2 · 从潜在知识中提出并检验新假说

哪一项新的观测能区分从模型中提炼的假说和另一种解释？

<details>
<summary>本节引用（23）</summary>

- [001](../references/001-100.zh-CN.md#ref-001) · [学习与表现：一项整合性综述](<https://doi.org/10.1177/1745691615569000>)
- [003](../references/001-100.zh-CN.md#ref-003) · [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>)
- 006 · [默会维度](../references/001-100.zh-CN.md#ref-006)
- [008](../references/001-100.zh-CN.md#ref-008) · [让 VQA 中的“视觉”真正发挥作用：提升图像理解在视觉问答中的地位](<https://arxiv.org/abs/1612.00837>)
- 009 · [使事情发生：因果解释理论](../references/001-100.zh-CN.md#ref-009)
- [010](../references/001-100.zh-CN.md#ref-010) · [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [027](../references/001-100.zh-CN.md#ref-027) · [无监督发现大语言模型知识面临的挑战](<https://arxiv.org/abs/2312.10029>)
- [029](../references/001-100.zh-CN.md#ref-029) · [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>)
- [041](../references/001-100.zh-CN.md#ref-041) · [通过大语言模型程序搜索取得的数学发现](<https://www.nature.com/articles/s41586-023-06924-6>)
- 063 · [超越特征归因的可解释性：使用概念激活向量进行定量检验（TCAV）](../references/001-100.zh-CN.md#ref-063)
- [066](../references/001-100.zh-CN.md#ref-066) · [上下文学习与归纳头](<https://arxiv.org/abs/2209.11895>)
- 170 · [通过自我对弈掌握国际象棋、将棋与围棋的通用强化学习算法](../references/101-200.zh-CN.md#ref-170)
- [212](../references/201-300.zh-CN.md#ref-212) · [机制性数据归因：追溯大语言模型可解释单元的训练来源](<https://arxiv.org/abs/2601.21996>)
- [245](../references/201-300.zh-CN.md#ref-245) · [统计学中的因果推断概览](<https://doi.org/10.1214/09-ss057>)
- 272 · [推理还是背诵？通过反事实任务探索语言模型的能力与局限](../references/201-300.zh-CN.md#ref-272)
- 276 · [人类类比引导通过激活跨领域知识提升大语言模型的表现](../references/201-300.zh-CN.md#ref-276)
- 315 · [Pythia：用于分析大语言模型训练过程与规模变化的模型套件](../references/301-400.zh-CN.md#ref-315)
- 326 · [融合物理知识的机器学习](../references/301-400.zh-CN.md#ref-326)
- 327 · [通过反向传播编程：微调大语言模型时，一条指令可抵一百个示例](../references/301-400.zh-CN.md#ref-327)
- [464](../references/401-482.zh-CN.md#ref-464) · [工作场景中的生成式人工智能](<https://doi.org/10.1093/qje/qjae044>)
- [467](../references/401-482.zh-CN.md#ref-467) · [观点：人工智能不应是一场模仿游戏——半人马式人机协作评估](<https://proceedings.mlr.press/v267/haupt25a.html>)
- [468](../references/401-482.zh-CN.md#ref-468) · [通过发现和迁移 AlphaZero 中的概念弥合人机知识差距](<https://doi.org/10.1073/pnas.2406675122>)
- [476](../references/401-482.zh-CN.md#ref-476) · [LimiX：为通用智能发掘结构化数据建模能力](<https://arxiv.org/abs/2509.03505>)

</details>

<a id="sec-7-3"></a>

## 7.3 · 形式化描述读出、调控与迁移的条件

在什么假设下，一个可读出的差异还能被选择性地控制，或被另一个模型利用？

<details>
<summary>本节引用（21）</summary>

- 009 · [使事情发生：因果解释理论](../references/001-100.zh-CN.md#ref-009)
- [010](../references/001-100.zh-CN.md#ref-010) · [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [018](../references/001-100.zh-CN.md#ref-018) · [引出潜在知识：如何判断眼见是否为实](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- [026](../references/001-100.zh-CN.md#ref-026) · [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)
- [033](../references/001-100.zh-CN.md#ref-033) · [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [055](../references/001-100.zh-CN.md#ref-055) · [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [059](../references/001-100.zh-CN.md#ref-059) · [基于最小描述长度的信息论探测](<https://aclanthology.org/2020.emnlp-main.14/>)
- 072 · [RAVEL：评估可解释性方法解耦语言模型表征的能力](../references/001-100.zh-CN.md#ref-072)
- [096](../references/001-100.zh-CN.md#ref-096) · [Git Re-Basin：考虑置换对称性的模型融合](<https://arxiv.org/abs/2209.04836>)
- 133 · [用信息论探针研究语言结构](../references/101-200.zh-CN.md#ref-133)
- 134 · [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/101-200.zh-CN.md#ref-134)
- [198](../references/101-200.zh-CN.md#ref-198) · [线性表征假说与大语言模型的几何结构](<https://arxiv.org/abs/2311.03658>)
- [243](../references/201-300.zh-CN.md#ref-243) · [九头蛇效应：语言模型计算中涌现的自我修复](<https://arxiv.org/abs/2307.15771>)
- [245](../references/201-300.zh-CN.md#ref-245) · [统计学中的因果推断概览](<https://doi.org/10.1214/09-ss057>)
- 247 · [当引导偏离方向：语言模型引导的可靠性挑战](../references/201-300.zh-CN.md#ref-247)
- 248 · [分析引导向量的安全隐患](../references/201-300.zh-CN.md#ref-248)
- 349 · [重新审视通过模型拼接比较神经表征的方法](../references/301-400.zh-CN.md#ref-349)
- 379 · [功能对齐可能产生误导：重新审视模型拼接](../references/301-400.zh-CN.md#ref-379)
- 382 · [通过模型拼接在语言模型之间迁移线性特征](../references/301-400.zh-CN.md#ref-382)
- [442](../references/401-482.zh-CN.md#ref-442) · [通过统计检验为表征相似性提供依据](<https://proceedings.neurips.cc/paper/2021/hash/0c0bf917c7942b5a08df71f9da626f97-Abstract.html>)
- [443](../references/401-482.zh-CN.md#ref-443) · [将 CKA 用作深度学习相似性度量的可靠性](<https://openreview.net/forum?id=8HRvyxc606>)

</details>

<a id="sec-7-4"></a>

## 7.4 · 权衡潜在知识利用的效用与安全性

在成本和安全收益相同的条件下，另一种干预能否保留更多有用行为？

<details>
<summary>本节引用（22）</summary>

- [030](../references/001-100.zh-CN.md#ref-030) · [AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>)
- 082 · [通过对比式激活加法引导 Llama 2](../references/001-100.zh-CN.md#ref-082)
- 083 · [推理时干预：引出语言模型的真实答案](../references/001-100.zh-CN.md#ref-083)
- [109](../references/101-200.zh-CN.md#ref-109) · [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>)
- [112](../references/101-200.zh-CN.md#ref-112) · [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>)
- [130](../references/101-200.zh-CN.md#ref-130) · [语言模型的综合评估](<https://arxiv.org/abs/2211.09110>)
- 157 · [大语言模型分别编码有害性和拒答](../references/101-200.zh-CN.md#ref-157)
- 160 · [语言模型的拒答行为由单一方向介导](../references/101-200.zh-CN.md#ref-160)
- [161](../references/101-200.zh-CN.md#ref-161) · [LoRA 学得更少，也忘得更少](<https://arxiv.org/abs/2405.09673>)
- [173](../references/101-200.zh-CN.md#ref-173) · [通过人类反馈强化学习训练有用且无害的助手](<https://arxiv.org/abs/2204.05862>)
- 191 · [每种语言都重要：论大语言模型的多语言安全性](../references/101-200.zh-CN.md#ref-191)
- 235 · [识别并干预大语言模型中的安全关键参数](../references/201-300.zh-CN.md#ref-235)
- 248 · [分析引导向量的安全隐患](../references/201-300.zh-CN.md#ref-248)
- [262](../references/201-300.zh-CN.md#ref-262) · [EmoRSS：缓解大语言模型中由情绪诱发的过度拒答](<https://arxiv.org/abs/2610.04998>)
- 314 · [已对齐大语言模型中的安全层：保障大语言模型安全的关键](../references/301-400.zh-CN.md#ref-314)
- [324](../references/301-400.zh-CN.md#ref-324) · [Precise Shield：通过神经元级引导解释和对齐视觉大语言模型的安全行为](<https://arxiv.org/abs/2604.08881>)
- [325](../references/301-400.zh-CN.md#ref-325) · [一个锚点，统一对齐：大型视觉语言模型的多语言与多模态安全对齐](<https://arxiv.org/abs/2607.27917>)
- 331 · [利用人类反馈学习生成摘要](../references/301-400.zh-CN.md#ref-331)
- 410 · [Rewarded Soups：对不同奖励下微调得到的权重进行插值，探索帕累托最优对齐](../references/401-482.zh-CN.md#ref-410)
- 452 · [从潜在推理模型中解码自我知识，用于选择性预测和自适应路由](../references/401-482.zh-CN.md#ref-452)
- [456](../references/401-482.zh-CN.md#ref-456) · [Lingua-SafetyBench：多语言视觉语言模型安全评估基准](<https://arxiv.org/abs/2601.22737>)
- [477](../references/401-482.zh-CN.md#ref-477) · [奖励模型过度优化的缩放定律](<https://proceedings.mlr.press/v202/gao23h.html>)

</details>

<a id="sec-7-5"></a>

## 7.5 · 随适用条件的变化修订潜在知识

一条规则失效后，应在哪里修订它，又有哪些先前判断依赖这条规则？

<details>
<summary>本节引用（31）</summary>

- [002](../references/001-100.zh-CN.md#ref-002) · [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>)
- [004](../references/001-100.zh-CN.md#ref-004) · [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>)
- [010](../references/001-100.zh-CN.md#ref-010) · [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [014](../references/001-100.zh-CN.md#ref-014) · [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [024](../references/001-100.zh-CN.md#ref-024) · [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>)
- [026](../references/001-100.zh-CN.md#ref-026) · [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>)
- [034](../references/001-100.zh-CN.md#ref-034) · [在语言模型智能体之间传递激活值](<https://proceedings.mlr.press/v267/ramesh25a.html>)
- [038](../references/001-100.zh-CN.md#ref-038) · [评估多模态大语言模型中潜在知识的稳定性](<https://arxiv.org/abs/2611.32566>)
- [043](../references/001-100.zh-CN.md#ref-043) · [世界模型](<https://arxiv.org/abs/1803.10122>)
- [088](../references/001-100.zh-CN.md#ref-088) · [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>)
- [112](../references/101-200.zh-CN.md#ref-112) · [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>)
- 116 · [我们真的应该编辑语言模型吗？论编辑后语言模型的评估](../references/101-200.zh-CN.md#ref-116)
- 117 · [MQuAKE：通过多跳问题评估语言模型的知识编辑效果](../references/101-200.zh-CN.md#ref-117)
- 125 · [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/101-200.zh-CN.md#ref-125)
- 140 · [ClearFairy：通过梳理决策、现场提问与推断决策理由来记录创意工作流程](../references/101-200.zh-CN.md#ref-140)
- [151](../references/101-200.zh-CN.md#ref-151) · [利用学得的模型进行规划，掌握 Atari 游戏、围棋、国际象棋和将棋](<https://doi.org/10.1038/s41586-020-03051-4>)
- 162 · [FreshLLMs：借助搜索引擎增强，让大语言模型利用最新信息](../references/101-200.zh-CN.md#ref-162)
- 174 · [这是你在寻找的子空间吗？子空间激活修补中的可解释性错觉](../references/101-200.zh-CN.md#ref-174)
- 313 · [丰富的知识来源带来复杂的知识冲突：重新校准模型以反映相互矛盾的证据](../references/301-400.zh-CN.md#ref-313)
- 333 · [大规模基于记忆的模型编辑](../references/301-400.zh-CN.md#ref-333)
- 351 · [Cache-to-Cache：大语言模型之间的直接语义通信](../references/301-400.zh-CN.md#ref-351)
- 404 · [仅有准确率还不够](../references/401-482.zh-CN.md#ref-404)
- [405](../references/401-482.zh-CN.md#ref-405) · [语言模型对零散事实的持续记忆](<https://arxiv.org/abs/2411.07175>)
- [406](../references/401-482.zh-CN.md#ref-406) · [更新大语言模型知识时，常见知识会传播更多错误](<https://arxiv.org/abs/2609.08067>)
- [407](../references/401-482.zh-CN.md#ref-407) · [语言模型能将新事实持续编码到权重中吗？](<https://arxiv.org/abs/2607.11020>)
- [453](../references/401-482.zh-CN.md#ref-453) · [选择性标签问题：在存在不可观测因素时评估算法预测](<https://doi.org/10.1145/3097983.3098066>)
- 478 · [真实情境中的认知](../references/401-482.zh-CN.md#ref-478)
- 479 · [利用大语言模型发现组织情境中的默会知识](../references/401-482.zh-CN.md#ref-479)
- [480](../references/401-482.zh-CN.md#ref-480) · [施为性预测](<https://proceedings.mlr.press/v119/perdomo20a.html>)
- 481 · [将知识理解为公地：从理论到实践](../references/401-482.zh-CN.md#ref-481)
- [482](../references/401-482.zh-CN.md#ref-482) · [同意机制的危机：人工智能数据公地的急剧萎缩](<https://doi.org/10.52202/079017-3431>)

</details>

## 论文中的图表

<a id="fig16"></a>

### 图 16 · 五个开放问题

<details>
<summary>本节引用（3）</summary>

- 157 · [大语言模型分别编码有害性和拒答](../references/101-200.zh-CN.md#ref-157)
- [456](../references/401-482.zh-CN.md#ref-456) · [Lingua-SafetyBench：多语言视觉语言模型安全评估基准](<https://arxiv.org/abs/2601.22737>)
- [475](../references/401-482.zh-CN.md#ref-475) · [感知可供性：视觉如何引导人爬楼梯](<https://doi.org/10.1037/0096-1523.10.5.683>)

</details>

---

[← 知识与能力评估](06-evaluation.zh-CN.md)
