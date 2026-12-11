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

- [通过发现和迁移 AlphaZero 中的概念弥合人机知识差距](<https://doi.org/10.1073/pnas.2406675122>) · [书目](../references/a-d.zh-CN.md#schut2025bridging)
- [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>) · [书目](../references/a-d.zh-CN.md#geiger2025causal)
- [FreshLLMs：借助搜索引擎增强，让大语言模型利用最新信息](../references/e-h.zh-CN.md#vu-etal-2024-freshllms)
- [功能对齐可能产生误导：重新审视模型拼接](../references/e-h.zh-CN.md#smith2025functional)
- [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>) · [书目](../references/e-h.zh-CN.md#guo2026hub)
- [用信息论探针研究语言结构](../references/i-m.zh-CN.md#pimentel2020information)
- [通过大语言模型程序搜索取得的数学发现](<https://www.nature.com/articles/s41586-023-06924-6>) · [书目](../references/i-m.zh-CN.md#romeraparedes2024funsearch)
- [丰富的知识来源带来复杂的知识冲突：重新校准模型以反映相互矛盾的证据](../references/n-r.zh-CN.md#chen2022rich)
- [当引导偏离方向：语言模型引导的可靠性挑战](../references/s-z.zh-CN.md#da2025steering)
- [语义枢纽假说：语言模型跨语言和模态共享语义表征](../references/s-z.zh-CN.md#wu2025semantic)

</details>

<a id="sec-7-1"></a>

## 7.1 · 构建面向多种模态的统一潜在知识读出工具

对照独立的物理测量，能否分别从声音和视频中读出同一接触时刻？

<details>
<summary>本节引用（19）</summary>

- [遗忘式探测：通过遗忘式反事实解释模型行为](../references/a-d.zh-CN.md#elazar2021amnesic)
- [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>) · [书目](../references/a-d.zh-CN.md#geiger2025causal)
- [可解码不等于有视觉依据：通过视觉消融检验视觉语言模型的空间推理](<https://arxiv.org/abs/2606.31257>) · [书目](../references/a-d.zh-CN.md#liao2026decodable)
- [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>) · [书目](../references/a-d.zh-CN.md#hewitt2019designing)
- [多模态语言模型中的事实回忆机制能从文本迁移到语音吗？](../references/a-d.zh-CN.md#modica2026factual)
- [大语言模型与视觉语言模型在推理时会使用相同的神经元吗？跨模态迁移的证据与机制](<https://arxiv.org/abs/2602.19058>) · [书目](../references/a-d.zh-CN.md#cui2026llms)
- [使用 Tuned Lens 从 Transformer 中引出潜在预测](<https://arxiv.org/abs/2303.08112>) · [书目](../references/e-h.zh-CN.md#belrose2023eliciting)
- [通过枢轴谱方法激发潜在多模态知识](<https://arxiv.org/abs/2609.17094>) · [书目](../references/e-h.zh-CN.md#guo2026hub)
- [ImageBind：用一个嵌入空间联结多种模态](../references/i-m.zh-CN.md#girdhar2023imagebind)
- [LanguageBind：通过基于语言的语义对齐，将视频–语言预训练扩展到 N 种模态](../references/i-m.zh-CN.md#zhu2024languagebind)
- [以末层为中心的特征重组：释放 DINOv3 的三维几何知识以估计单目深度](../references/i-m.zh-CN.md#lksurvey1x9)
- [通过语义对齐实现潜在空间转换](../references/i-m.zh-CN.md#maiorca2023latent)
- [感知可供性：视觉如何引导人爬楼梯](<https://doi.org/10.1037/0096-1523.10.5.683>) · [书目](../references/n-r.zh-CN.md#warren1984affordances)
- [观点：柏拉图表征假说](<https://proceedings.mlr.press/v235/huh24a.html>) · [书目](../references/n-r.zh-CN.md#huh2024platonic)
- [探测视觉基础模型的三维感知能力](<https://arxiv.org/abs/2404.08636>) · [书目](../references/n-r.zh-CN.md#el2024probing)
- [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/n-r.zh-CN.md#ravichander2021probing)
- [语义枢纽假说：语言模型跨语言和模态共享语义表征](../references/s-z.zh-CN.md#wu2025semantic)
- [探索语言模型激活修补的最佳实践：指标与方法](../references/s-z.zh-CN.md#zhang2024patching)
- [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>) · [书目](../references/s-z.zh-CN.md#alain2016understanding)

</details>

<a id="sec-7-2"></a>

## 7.2 · 从潜在知识中提出并检验新假说

哪一项新的观测能区分从模型中提炼的假说和另一种解释？

<details>
<summary>本节引用（23）</summary>

- [通过自我对弈掌握国际象棋、将棋与围棋的通用强化学习算法](../references/a-d.zh-CN.md#silver2018general)
- [通过发现和迁移 AlphaZero 中的概念弥合人机知识差距](<https://doi.org/10.1073/pnas.2406675122>) · [书目](../references/a-d.zh-CN.md#schut2025bridging)
- [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>) · [书目](../references/a-d.zh-CN.md#geiger2025causal)
- [统计学中的因果推断概览](<https://doi.org/10.1214/09-ss057>) · [书目](../references/a-d.zh-CN.md#pearl2009causal)
- [无监督发现大语言模型知识面临的挑战](<https://arxiv.org/abs/2312.10029>) · [书目](../references/a-d.zh-CN.md#farquhar2023challenges)
- [无监督发现语言模型中的潜在知识](<https://arxiv.org/abs/2212.03827>) · [书目](../references/a-d.zh-CN.md#burns2022discovering)
- [寻找可解释因果变量与分布式神经表征之间的对应关系](<https://proceedings.mlr.press/v236/geiger24a>) · [书目](../references/e-h.zh-CN.md#geiger2024das)
- [工作场景中的生成式人工智能](<https://doi.org/10.1093/qje/qjae044>) · [书目](../references/e-h.zh-CN.md#brynjolfsson2025work)
- [人类类比引导通过激活跨领域知识提升大语言模型的表现](../references/e-h.zh-CN.md#larraz2026human)
- [上下文学习与归纳头](<https://arxiv.org/abs/2209.11895>) · [书目](../references/i-m.zh-CN.md#olsson2022context)
- [超越特征归因的可解释性：使用概念激活向量进行定量检验（TCAV）](../references/i-m.zh-CN.md#kim2018tcav)
- [学习与表现：一项整合性综述](<https://doi.org/10.1177/1745691615569000>) · [书目](../references/i-m.zh-CN.md#soderstrom2015learning)
- [LimiX：为通用智能发掘结构化数据建模能力](<https://arxiv.org/abs/2509.03505>) · [书目](../references/i-m.zh-CN.md#zhang2025limix)
- [让 VQA 中的“视觉”真正发挥作用：提升图像理解在视觉问答中的地位](<https://arxiv.org/abs/1612.00837>) · [书目](../references/i-m.zh-CN.md#goyal2017making)
- [使事情发生：因果解释理论](../references/i-m.zh-CN.md#woodward2003making)
- [通过大语言模型程序搜索取得的数学发现](<https://www.nature.com/articles/s41586-023-06924-6>) · [书目](../references/i-m.zh-CN.md#romeraparedes2024funsearch)
- [机制性数据归因：追溯大语言模型可解释单元的训练来源](<https://arxiv.org/abs/2601.21996>) · [书目](../references/i-m.zh-CN.md#lksurvey1x23)
- [融合物理知识的机器学习](../references/n-r.zh-CN.md#karniadakis2021physics)
- [观点：人工智能不应是一场模仿游戏——半人马式人机协作评估](<https://proceedings.mlr.press/v267/haupt25a.html>) · [书目](../references/n-r.zh-CN.md#haupt2025centaur)
- [通过反向传播编程：微调大语言模型时，一条指令可抵一百个示例](../references/n-r.zh-CN.md#cook2026programming)
- [Pythia：用于分析大语言模型训练过程与规模变化的模型套件](../references/n-r.zh-CN.md#biderman2023pythia)
- [推理还是背诵？通过反事实任务探索语言模型的能力与局限](../references/n-r.zh-CN.md#wu2024reasoning)
- [默会维度](../references/s-z.zh-CN.md#polanyi1966tacit)

</details>

<a id="sec-7-3"></a>

## 7.3 · 形式化描述读出、调控与迁移的条件

在什么假设下，一个可读出的差异还能被选择性地控制，或被另一个模型利用？

<details>
<summary>本节引用（21）</summary>

- [分析引导向量的安全隐患](../references/a-d.zh-CN.md#li2026analysing)
- [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>) · [书目](../references/a-d.zh-CN.md#geiger2025causal)
- [统计学中的因果推断概览](<https://doi.org/10.1214/09-ss057>) · [书目](../references/a-d.zh-CN.md#pearl2009causal)
- [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>) · [书目](../references/a-d.zh-CN.md#hewitt2019designing)
- [引出潜在知识：如何判断眼见是否为实](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>) · [书目](../references/e-h.zh-CN.md#christiano2021elk)
- [功能对齐可能产生误导：重新审视模型拼接](../references/e-h.zh-CN.md#smith2025functional)
- [Git Re-Basin：考虑置换对称性的模型融合](<https://arxiv.org/abs/2209.04836>) · [书目](../references/e-h.zh-CN.md#ainsworth2022git)
- [通过统计检验为表征相似性提供依据](<https://proceedings.neurips.cc/paper/2021/hash/0c0bf917c7942b5a08df71f9da626f97-Abstract.html>) · [书目](../references/e-h.zh-CN.md#ding2021grounding)
- [用信息论探针研究语言结构](../references/i-m.zh-CN.md#pimentel2020information)
- [基于最小描述长度的信息论探测](<https://aclanthology.org/2020.emnlp-main.14/>) · [书目](../references/i-m.zh-CN.md#voita2020information)
- [使事情发生：因果解释理论](../references/i-m.zh-CN.md#woodward2003making)
- [柏拉图之钥（Plato’s Key）](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [书目](../references/n-r.zh-CN.md#cheng2026platoskey)
- [审视探针范式：探针准确率能说明所读出的信息与任务相关吗？](../references/n-r.zh-CN.md#ravichander2021probing)
- [RAVEL：评估可解释性方法解耦语言模型表征的能力](../references/n-r.zh-CN.md#huang-etal-2024-ravel)
- [将 CKA 用作深度学习相似性度量的可靠性](<https://openreview.net/forum?id=8HRvyxc606>) · [书目](../references/n-r.zh-CN.md#davari2023reliability)
- [重新审视通过模型拼接比较神经表征的方法](../references/n-r.zh-CN.md#bansal2021revisiting)
- [稀疏特征回路：发现和编辑语言模型中可解释的因果图](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [书目](../references/s-z.zh-CN.md#marks2025sparse)
- [当引导偏离方向：语言模型引导的可靠性挑战](../references/s-z.zh-CN.md#da2025steering)
- [九头蛇效应：语言模型计算中涌现的自我修复](<https://arxiv.org/abs/2307.15771>) · [书目](../references/s-z.zh-CN.md#mcgrath2023hydra)
- [线性表征假说与大语言模型的几何结构](<https://arxiv.org/abs/2311.03658>) · [书目](../references/s-z.zh-CN.md#park2023linear)
- [通过模型拼接在语言模型之间迁移线性特征](../references/s-z.zh-CN.md#chen2026transferring)

</details>

<a id="sec-7-4"></a>

## 7.4 · 权衡潜在知识利用的效用与安全性

在成本和安全收益相同的条件下，另一种干预能否保留更多有用行为？

<details>
<summary>本节引用（22）</summary>

- [每种语言都重要：论大语言模型的多语言安全性](../references/a-d.zh-CN.md#wang2024all)
- [分析引导向量的安全隐患](../references/a-d.zh-CN.md#li2026analysing)
- [AxBench：如何引导大语言模型？即使是简单基线也优于稀疏自编码器](<https://proceedings.mlr.press/v267/wu25a.html>) · [书目](../references/a-d.zh-CN.md#wu2025axbench)
- [从潜在推理模型中解码自我知识，用于选择性预测和自适应路由](../references/a-d.zh-CN.md#li-etal-2026-decoding)
- [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>) · [书目](../references/a-d.zh-CN.md#shi2026correct)
- [EmoRSS：缓解大语言模型中由情绪诱发的过度拒答](<https://arxiv.org/abs/2610.04998>) · [书目](../references/e-h.zh-CN.md#miao2026emorss)
- [语言模型的综合评估](<https://arxiv.org/abs/2211.09110>) · [书目](../references/e-h.zh-CN.md#liang2022holistic)
- [推理时干预：引出语言模型的真实答案](../references/i-m.zh-CN.md#li2023inference)
- [利用人类反馈学习生成摘要](../references/i-m.zh-CN.md#stiennon2020learning)
- [Lingua-SafetyBench：多语言视觉语言模型安全评估基准](<https://arxiv.org/abs/2601.22737>) · [书目](../references/i-m.zh-CN.md#shi2026linguasafetybench)
- [大语言模型分别编码有害性和拒答](../references/i-m.zh-CN.md#zhao2025harmrefusal)
- [LoRA 学得更少，也忘得更少](<https://arxiv.org/abs/2405.09673>) · [书目](../references/i-m.zh-CN.md#biderman2024lora)
- [衡量并提升预训练语言模型的一致性](<https://aclanthology.org/2021.tacl-1.60/>) · [书目](../references/i-m.zh-CN.md#elazar2021consistency)
- [一个锚点，统一对齐：大型视觉语言模型的多语言与多模态安全对齐](<https://arxiv.org/abs/2607.27917>) · [书目](../references/n-r.zh-CN.md#shi2026one)
- [Precise Shield：通过神经元级引导解释和对齐视觉大语言模型的安全行为](<https://arxiv.org/abs/2604.08881>) · [书目](../references/n-r.zh-CN.md#shi2026precise)
- [语言模型的拒答行为由单一方向介导](../references/n-r.zh-CN.md#arditi2024refusal)
- [Rewarded Soups：对不同奖励下微调得到的权重进行插值，探索帕累托最优对齐](../references/n-r.zh-CN.md#rame2023rewarded)
- [已对齐大语言模型中的安全层：保障大语言模型安全的关键](../references/s-z.zh-CN.md#li2025safety)
- [奖励模型过度优化的缩放定律](<https://proceedings.mlr.press/v202/gao23h.html>) · [书目](../references/s-z.zh-CN.md#gao2023overoptimization)
- [通过对比式激活加法引导 Llama 2](../references/s-z.zh-CN.md#rimsky2024steering)
- [识别并干预大语言模型中的安全关键参数](../references/s-z.zh-CN.md#qi2026towards)
- [通过人类反馈强化学习训练有用且无害的助手](<https://arxiv.org/abs/2204.05862>) · [书目](../references/s-z.zh-CN.md#bai2022training)

</details>

<a id="sec-7-5"></a>

## 7.5 · 随适用条件的变化修订潜在知识

一条规则失效后，应在哪里修订它，又有哪些先前判断依赖这条规则？

<details>
<summary>本节引用（31）</summary>

- [仅有准确率还不够](../references/a-d.zh-CN.md#dutta2024accuracy)
- [Cache-to-Cache：大语言模型之间的直接语义通信](../references/a-d.zh-CN.md#fu2026cache)
- [语言模型能将新事实持续编码到权重中吗？](<https://arxiv.org/abs/2607.11020>) · [书目](../references/a-d.zh-CN.md#o2026can)
- [因果抽象：机制可解释性的理论基础](<https://www.jmlr.org/papers/v26/23-0058.html>) · [书目](../references/a-d.zh-CN.md#geiger2025causal)
- [ClearFairy：通过梳理决策、现场提问与推断决策理由来记录创意工作流程](../references/a-d.zh-CN.md#lksurveyclear)
- [真实情境中的认知](../references/a-d.zh-CN.md#hutchins1995cognition)
- [在语言模型智能体之间传递激活值](<https://proceedings.mlr.press/v267/ramesh25a.html>) · [书目](../references/a-d.zh-CN.md#ramesh2025communicating)
- [同意机制的危机：人工智能数据公地的急剧萎缩](<https://doi.org/10.52202/079017-3431>) · [书目](../references/a-d.zh-CN.md#longpre2024consent)
- [语言模型对零散事实的持续记忆](<https://arxiv.org/abs/2411.07175>) · [书目](../references/a-d.zh-CN.md#chen2024continual)
- [利用对照任务设计和解读探针](<https://aclanthology.org/D19-1275/>) · [书目](../references/a-d.zh-CN.md#hewitt2019designing)
- [正确答案是否有稳定的潜在知识支撑？](<https://arxiv.org/abs/2610.15277>) · [书目](../references/a-d.zh-CN.md#shi2026correct)
- [从行为异常的语言模型中引出潜在知识](<https://arxiv.org/abs/2312.01037>) · [书目](../references/e-h.zh-CN.md#mallen2023eliciting)
- [评估多模态大语言模型中潜在知识的稳定性](<https://arxiv.org/abs/2611.32566>) · [书目](../references/e-h.zh-CN.md#shi2026evaluating)
- [FreshLLMs：借助搜索引擎增强，让大语言模型利用最新信息](../references/e-h.zh-CN.md#vu-etal-2024-freshllms)
- [我们如何知道语言模型知道什么？](<https://aclanthology.org/2020.tacl-1.28/>) · [书目](../references/e-h.zh-CN.md#jiang2020can)
- [这是你在寻找的子空间吗？子空间激活修补中的可解释性错觉](../references/i-m.zh-CN.md#makelov2024subspace)
- [利用大语言模型发现组织情境中的默会知识](../references/i-m.zh-CN.md#lksurveyorg)
- [大语言模型知道的比表现出来的更多：论大语言模型幻觉的内在表征](../references/i-m.zh-CN.md#orgad2025llms)
- [定位和编辑 GPT 中的事实关联](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [书目](../references/i-m.zh-CN.md#meng2022locating)
- [批量编辑 Transformer 中的记忆](<https://arxiv.org/abs/2210.07229>) · [书目](../references/i-m.zh-CN.md#meng2022mass)
- [利用学得的模型进行规划，掌握 Atari 游戏、围棋、国际象棋和将棋](<https://doi.org/10.1038/s41586-020-03051-4>) · [书目](../references/i-m.zh-CN.md#schrittwieser2020mastering)
- [大规模基于记忆的模型编辑](../references/i-m.zh-CN.md#mitchell2022serac)
- [MQuAKE：通过多跳问题评估语言模型的知识编辑效果](../references/i-m.zh-CN.md#zhong-etal-2023-mquake)
- [施为性预测](<https://proceedings.mlr.press/v119/perdomo20a.html>) · [书目](../references/n-r.zh-CN.md#perdomo2020performative)
- [更新大语言模型知识时，常见知识会传播更多错误](<https://arxiv.org/abs/2609.08067>) · [书目](../references/n-r.zh-CN.md#zhang2026factprop)
- [丰富的知识来源带来复杂的知识冲突：重新校准模型以反映相互矛盾的证据](../references/n-r.zh-CN.md#chen2022rich)
- [我们真的应该编辑语言模型吗？论编辑后语言模型的评估](../references/s-z.zh-CN.md#li2024should)
- [选择性标签问题：在存在不可观测因素时评估算法预测](<https://doi.org/10.1145/3097983.3098066>) · [书目](../references/s-z.zh-CN.md#lakkaraju2017selective)
- [用线性分类器探针理解中间层](<https://arxiv.org/abs/1610.01644>) · [书目](../references/s-z.zh-CN.md#alain2016understanding)
- [将知识理解为公地：从理论到实践](../references/s-z.zh-CN.md#hess2006commons)
- [世界模型](<https://arxiv.org/abs/1803.10122>) · [书目](../references/s-z.zh-CN.md#ha2018world)

</details>

## 论文中的图表

<a id="fig16"></a>

### 图 16 · 五个开放问题

<details>
<summary>本节引用（3）</summary>

- [Lingua-SafetyBench：多语言视觉语言模型安全评估基准](<https://arxiv.org/abs/2601.22737>) · [书目](../references/i-m.zh-CN.md#shi2026linguasafetybench)
- [大语言模型分别编码有害性和拒答](../references/i-m.zh-CN.md#zhao2025harmrefusal)
- [感知可供性：视觉如何引导人爬楼梯](<https://doi.org/10.1037/0096-1523.10.5.683>) · [书目](../references/n-r.zh-CN.md#warren1984affordances)

</details>

---

[← 知识与能力评估](06-evaluation.zh-CN.md)
