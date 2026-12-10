[Survey guide](../README.md) · [中文导航](../README.zh-CN.md) · [Reference index](../references/README.md)

# 2. Foundations and Organization of Latent Knowledge

**基础与组织** · 已经学到的内容，在什么条件下才称得上“潜在”？

A fact can be easy to state yet difficult for a particular model to retrieve. A skill can be hard to describe yet visible in action. This chapter defines the task and access conditions first, then asks how learning arose, what it contains, and where it might be carried.

先界定任务与访问条件，再追问知识何时形成、包含什么内容、由哪些内部结构承载。

[See the four analytical dimensions applied to nine experiments →](evidence.md)

## Sections

- [2.1 · Defining Latent Knowledge and Its Access Conditions](#sec-2-1)
- [2.2 · Distinguishing Latent Knowledge from Related Concepts](#sec-2-2)
- [2.3 · Tracing Knowledge Formation and Evolution](#sec-2-3)
- [2.4 · Classifying Knowledge by Content](#sec-2-4)
- [2.5 · Characterizing Knowledge Carriers and Their Organization](#sec-2-5)
- [2.6 · Comparing Studies across Four Analytical Dimensions](#sec-2-6)

## Start with these readings

**[How Can We Know What Language Models Know?](<https://aclanthology.org/2020.tacl-1.28/>)** · [§2.1](#sec-2-1)  
Different prompts recover different facts from the same frozen model. Compare the clues each prompt supplies before attributing a gain to easier recall.

**[Distilling the Knowledge in a Neural Network](<https://arxiv.org/abs/1503.02531>)** · [§2.2](#sec-2-2)  
A teacher’s soft predictions reveal which alternative classes it considers similar. This is the specific meaning of dark knowledge in distillation.

**[Latent Action Pretraining from Videos](<https://arxiv.org/abs/2410.11758>)** · [§2.4](#sec-2-4)  
Unlabeled video supplies patterns of state change. Labeled robot demonstrations then ground the learned codes in actions the robot can execute.

<a id="sec-2"></a>

## Chapter opening

<details>
<summary>References cited here (2)</summary>

- [001](<../references/001-100.md#ref-001>) · [Learning versus performance: An integrative review](<https://doi.org/10.1177/1745691615569000>)
- [017](<../references/001-100.md#ref-017>) · [Knowledge boundary of large language models: A survey](<https://aclanthology.org/2025.acl-long.256/>)

</details>

<a id="sec-2-1"></a>

## 2.1 · Defining Latent Knowledge and Its Access Conditions

Under which access condition does the model express something it had already learned?  
模型在什么访问条件下才能表达它此前已经学到的内容？

<details>
<summary>References cited here (19)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [003](<../references/001-100.md#ref-003>) · [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>)
- [004](<../references/001-100.md#ref-004>) · [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>)
- [010](<../references/001-100.md#ref-010>) · [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [024](<../references/001-100.md#ref-024>) · [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>)
- [026](<../references/001-100.md#ref-026>) · [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>)
- [059](<../references/001-100.md#ref-059>) · [Information-theoretic probing with minimum description length](<https://aclanthology.org/2020.emnlp-main.14/>)
- [109](<../references/101-200.md#ref-109>) · [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>)
- [124](<../references/101-200.md#ref-124>) · [Procedural knowledge in pretraining drives reasoning in large language models](../references/101-200.md#ref-124)
- [125](<../references/101-200.md#ref-125>) · [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/101-200.md#ref-125)
- [126](<../references/101-200.md#ref-126>) · [The Cambridge handbook of artificial intelligence](../references/101-200.md#ref-126)
- [127](<../references/101-200.md#ref-127>) · [Procedures as a representation for data in a computer program for understanding natural language](../references/101-200.md#ref-127)
- [128](<../references/101-200.md#ref-128>) · [PaLM 2 technical report](<https://arxiv.org/abs/2305.10403>)
- [129](<../references/101-200.md#ref-129>) · [Llama 2: Open foundation and fine-tuned chat models](<https://arxiv.org/abs/2307.09288>)
- [130](<../references/101-200.md#ref-130>) · [Holistic evaluation of language models](<https://arxiv.org/abs/2211.09110>)
- [131](<../references/101-200.md#ref-131>) · [Pre-train, prompt, and predict: A systematic survey of prompting methods in natural language processing](../references/101-200.md#ref-131)
- [132](<../references/101-200.md#ref-132>) · [Scaling LLM test-time compute optimally can be more effective than scaling parameters for reasoning](../references/101-200.md#ref-132)
- [133](<../references/101-200.md#ref-133>) · [Information-theoretic probing for linguistic structure](../references/101-200.md#ref-133)
- [134](<../references/101-200.md#ref-134>) · [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/101-200.md#ref-134)

</details>

<a id="sec-2-2"></a>

## 2.2 · Distinguishing Latent Knowledge from Related Concepts

Does the claim concern where knowledge is stored, how it is expressed, or what a student can learn from the output?  
一项研究关注的是知识存在哪里、如何表达，还是学生模型能从输出中学到什么？

<details>
<summary>References cited here (27)</summary>

- [004](<../references/001-100.md#ref-004>) · [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>)
- [006](<../references/001-100.md#ref-006>) · [The tacit dimension](../references/001-100.md#ref-006)
- [007](<../references/001-100.md#ref-007>) · [Knowing how and knowing that: The presidential address](<https://academic.oup.com/aristotelian/article-abstract/46/1/1/1805552>)
- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [017](<../references/001-100.md#ref-017>) · [Knowledge boundary of large language models: A survey](<https://aclanthology.org/2025.acl-long.256/>)
- [018](<../references/001-100.md#ref-018>) · [Eliciting latent knowledge: How to tell if your eyes deceive you](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- [043](<../references/001-100.md#ref-043>) · [World models](<https://arxiv.org/abs/1803.10122>)
- [045](<../references/001-100.md#ref-045>) · [Distilling the knowledge in a neural network](<https://arxiv.org/abs/1503.02531>)
- [046](<../references/001-100.md#ref-046>) · [Training large language models to reason in a continuous latent space](<https://arxiv.org/abs/2412.06769>)
- [048](<../references/001-100.md#ref-048>) · [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>)
- [135](<../references/101-200.md#ref-135>) · [Dissecting recall of factual associations in auto-regressive language models](../references/101-200.md#ref-135)
- [136](<../references/101-200.md#ref-136>) · [Implicit representations of meaning in neural language models](../references/101-200.md#ref-136)
- [137](<../references/101-200.md#ref-137>) · [The TEA set: Tacit knowledge and scientific networks](<https://doi.org/10.1177/030631277400400203>)
- [138](<../references/101-200.md#ref-138>) · [Identifying, capturing, and reusing tacit knowledge in creative domains with generative AI](../references/101-200.md#ref-138)
- [139](<../references/101-200.md#ref-139>) · [GenQuery: Supporting expressive visual search with generative models](../references/101-200.md#ref-139)
- [140](<../references/101-200.md#ref-140>) · [ClearFairy: Capturing creative workflows through decision structuring, in-situ questioning, and rationale inference](../references/101-200.md#ref-140)
- [141](<../references/101-200.md#ref-141>) · [What do large language models know? tacit knowledge as a potential causal-explanatory structure](../references/101-200.md#ref-141)
- [142](<../references/101-200.md#ref-142>) · [Language models don’t always say what they think: Unfaithful explanations in chain-of-thought prompting](../references/101-200.md#ref-142)
- [143](<../references/101-200.md#ref-143>) · [Deep Blue](../references/101-200.md#ref-143)
- [144](<../references/101-200.md#ref-144>) · [Stockfish — open source chess engine](<https://stockfishchess.org/>)
- [145](<../references/101-200.md#ref-145>) · [TinyBERT: Distilling BERT for natural language understanding](../references/101-200.md#ref-145)
- [146](<../references/101-200.md#ref-146>) · [Language models transmit behavioural traits through hidden signals in data](../references/101-200.md#ref-146)
- [147](<../references/101-200.md#ref-147>) · [An Zhishi: Jiqi Renzhi Ruhe Dianfu Shangye he Shehui](../references/101-200.md#ref-147)
- [148](<../references/101-200.md#ref-148>) · [Subliminal learning crosses modalities](<https://arxiv.org/abs/2611.31870>)
- [149](<../references/101-200.md#ref-149>) · [Grokked transformers are implicit reasoners: A mechanistic journey to the edge of generalization](<https://arxiv.org/abs/2405.15071>)
- [150](<../references/101-200.md#ref-150>) · [Emergent linear representations in world models of self-supervised sequence models](<https://aclanthology.org/2023.blackboxnlp-1.2/>)
- [151](<../references/101-200.md#ref-151>) · [Mastering Atari, Go, chess and shogi by planning with a learned model](<https://doi.org/10.1038/s41586-020-03051-4>)

</details>

<a id="sec-2-3"></a>

## 2.3 · Tracing Knowledge Formation and Evolution

When did the information first become available: during pretraining, during later updates, or in the current input?  
这条信息最早来自预训练、后续更新，还是当前输入？

<details>
<summary>References cited here (27)</summary>

- [031](<../references/001-100.md#ref-031>) · [Learning transferable visual models from natural language supervision](<https://arxiv.org/abs/2103.00020>)
- [047](<../references/001-100.md#ref-047>) · [Training language models to follow instructions with human feedback](../references/001-100.md#ref-047)
- [048](<../references/001-100.md#ref-048>) · [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>)
- [049](<../references/001-100.md#ref-049>) · [Extracting training data from large language models](../references/001-100.md#ref-049)
- [050](<../references/001-100.md#ref-050>) · [TOFU: A task of fictitious unlearning for LLMs](<https://arxiv.org/abs/2401.06121>)
- [073](<../references/001-100.md#ref-073>) · [Chain-of-thought prompting elicits reasoning in large language models](../references/001-100.md#ref-073)
- [089](<../references/001-100.md#ref-089>) · [Finetuned language models are zero-shot learners](<https://arxiv.org/abs/2109.01652>)
- [090](<../references/001-100.md#ref-090>) · [Direct preference optimization: Your language model is secretly a reward model](../references/001-100.md#ref-090)
- [091](<../references/001-100.md#ref-091>) · [LoRA: Low-rank adaptation of large language models](<https://arxiv.org/abs/2106.09685>)
- [102](<../references/101-200.md#ref-102>) · [TIES-Merging: Resolving interference when merging models](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>)
- [124](<../references/101-200.md#ref-124>) · [Procedural knowledge in pretraining drives reasoning in large language models](../references/101-200.md#ref-124)
- [132](<../references/101-200.md#ref-132>) · [Scaling LLM test-time compute optimally can be more effective than scaling parameters for reasoning](../references/101-200.md#ref-132)
- [150](<../references/101-200.md#ref-150>) · [Emergent linear representations in world models of self-supervised sequence models](<https://aclanthology.org/2023.blackboxnlp-1.2/>)
- [152](<../references/101-200.md#ref-152>) · [Scalable extraction of training data from (production) language models](<https://arxiv.org/abs/2311.17035>)
- [153](<../references/101-200.md#ref-153>) · [What do language models learn and when? the implicit curriculum hypothesis](<https://arxiv.org/abs/2604.08510>)
- [154](<../references/101-200.md#ref-154>) · [Adopting a human developmental visual diet yields robust and shape-based AI vision](../references/101-200.md#ref-154)
- [155](<../references/101-200.md#ref-155>) · [Introducing ChatGPT](<https://openai.com/index/chatgpt/>)
- [156](<../references/101-200.md#ref-156>) · [A mechanistic understanding of alignment algorithms: A case study on DPO and toxicity](<https://arxiv.org/abs/2401.01967>)
- [157](<../references/101-200.md#ref-157>) · [LLMs encode harmfulness and refusal separately](../references/101-200.md#ref-157)
- [158](<../references/101-200.md#ref-158>) · [Unveiling and addressing pseudo forgetting in large language models](../references/101-200.md#ref-158)
- [159](<../references/101-200.md#ref-159>) · [Unlearning isn’t deletion: Investigating reversibility of machine unlearning in LLMs](<https://arxiv.org/abs/2505.16831>)
- [160](<../references/101-200.md#ref-160>) · [Refusal in language models is mediated by a single direction](../references/101-200.md#ref-160)
- [161](<../references/101-200.md#ref-161>) · [LoRA learns less and forgets less](<https://arxiv.org/abs/2405.09673>)
- [162](<../references/101-200.md#ref-162>) · [FreshLLMs: Refreshing large language models with search engine augmentation](../references/101-200.md#ref-162)
- [163](<../references/101-200.md#ref-163>) · [EviCast: Forecasting retrieval gains through shared response calibration](<https://arxiv.org/abs/2611.02387>)
- [164](<../references/101-200.md#ref-164>) · [Language models are few-shot learners](../references/101-200.md#ref-164)
- [165](<../references/101-200.md#ref-165>) · [Label words are anchors: An information flow perspective for understanding in-context learning](../references/101-200.md#ref-165)

</details>

<a id="sec-2-4"></a>

## 2.4 · Classifying Knowledge by Content

Can the model identify who owns a game piece, and can it apply the rule that changes ownership on the next move?  
模型能辨认一枚棋子属于哪一方，也能在下一步应用改变其归属的规则吗？

<details>
<summary>References cited here (20)</summary>

- [005](<../references/001-100.md#ref-005>) · [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>)
- [009](<../references/001-100.md#ref-009>) · [Making things happen: A theory of causal explanation](../references/001-100.md#ref-009)
- [042](<../references/001-100.md#ref-042>) · [Highly accurate protein structure prediction with AlphaFold](../references/001-100.md#ref-042)
- [043](<../references/001-100.md#ref-043>) · [World models](<https://arxiv.org/abs/1803.10122>)
- [051](<../references/001-100.md#ref-051>) · [Latent action pretraining from videos](<https://arxiv.org/abs/2410.11758>)
- [052](<../references/001-100.md#ref-052>) · [Function vectors in large language models](<https://arxiv.org/abs/2310.15213>)
- [053](<../references/001-100.md#ref-053>) · [Probing the 3D awareness of visual foundation models](<https://arxiv.org/abs/2404.08636>)
- [054](<../references/001-100.md#ref-054>) · [Constitutional AI: Harmlessness from AI feedback](<https://arxiv.org/abs/2212.08073>)
- [150](<../references/101-200.md#ref-150>) · [Emergent linear representations in world models of self-supervised sequence models](<https://aclanthology.org/2023.blackboxnlp-1.2/>)
- [151](<../references/101-200.md#ref-151>) · [Mastering Atari, Go, chess and shogi by planning with a learned model](<https://doi.org/10.1038/s41586-020-03051-4>)
- [157](<../references/101-200.md#ref-157>) · [LLMs encode harmfulness and refusal separately](../references/101-200.md#ref-157)
- [160](<../references/101-200.md#ref-160>) · [Refusal in language models is mediated by a single direction](../references/101-200.md#ref-160)
- [166](<../references/101-200.md#ref-166>) · [Last-layer-centric feature recombination: Unleashing 3D geometric knowledge in DINOv3 for monocular depth estimation](../references/101-200.md#ref-166)
- [167](<../references/101-200.md#ref-167>) · [Beyond surface statistics: Scene representations in a latent diffusion model](<https://arxiv.org/abs/2306.05720>)
- [168](<../references/101-200.md#ref-168>) · [Mastering the game of Go with deep neural networks and tree search](../references/101-200.md#ref-168)
- [169](<../references/101-200.md#ref-169>) · [Mastering the game of Go without human knowledge](../references/101-200.md#ref-169)
- [170](<../references/101-200.md#ref-170>) · [A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play](../references/101-200.md#ref-170)
- [171](<../references/101-200.md#ref-171>) · [Rethinking the role of demonstrations: What makes in-context learning work?](<https://doi.org/10.18653/v1/2022.emnlp-main.759>)
- [172](<../references/101-200.md#ref-172>) · [LAPT-Scale: Scaling embodied policies with latent action pre-training on human videos](<https://arxiv.org/abs/2610.13732>)
- [173](<../references/101-200.md#ref-173>) · [Training a helpful and harmless assistant with reinforcement learning from human feedback](<https://arxiv.org/abs/2204.05862>)

</details>

<a id="sec-2-5"></a>

## 2.5 · Characterizing Knowledge Carriers and Their Organization

Is a candidate feature localized to one neuron, distributed across several, or recruited by several circuits?  
一个候选特征集中在单个神经元中，还是分布在多个神经元中，又有哪些回路会调用它？

<details>
<summary>References cited here (23)</summary>

- [011](<../references/001-100.md#ref-011>) · [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>)
- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [016](<../references/001-100.md#ref-016>) · [Knowledge mechanisms in large language models: A survey and perspective](<https://aclanthology.org/2024.findings-emnlp.416/>)
- [029](<../references/001-100.md#ref-029>) · [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>)
- [055](<../references/001-100.md#ref-055>) · [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [056](<../references/001-100.md#ref-056>) · [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [057](<../references/001-100.md#ref-057>) · [Toy models of superposition](<https://arxiv.org/abs/2209.10652>)
- [058](<../references/001-100.md#ref-058>) · [Transformer feed-forward layers are key-value memories](<https://aclanthology.org/2021.emnlp-main.446/>)
- [065](<../references/001-100.md#ref-065>) · [Knowledge neurons in pretrained transformers](<https://aclanthology.org/2022.acl-long.581/>)
- [068](<../references/001-100.md#ref-068>) · [Transcoders find interpretable LLM feature circuits](../references/001-100.md#ref-068)
- [069](<../references/001-100.md#ref-069>) · [Interpretability in the wild: a circuit for indirect object identification in GPT-2 small](<https://arxiv.org/abs/2211.00593>)
- [070](<../references/001-100.md#ref-070>) · [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- [093](<../references/001-100.md#ref-093>) · [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/001-100.md#ref-093)
- [122](<../references/101-200.md#ref-122>) · [SAEBench: A comprehensive benchmark for sparse autoencoders in language model interpretability](<https://arxiv.org/abs/2503.09532>)
- [123](<../references/101-200.md#ref-123>) · [MIB: A mechanistic interpretability benchmark](<https://proceedings.mlr.press/v267/mueller25a.html>)
- [174](<../references/101-200.md#ref-174>) · [Is this the subspace you are looking for? an interpretability illusion for subspace activation patching](../references/101-200.md#ref-174)
- [175](<../references/101-200.md#ref-175>) · [Does localization inform editing? surprising differences in causality-based localization vs. knowledge editing in language models](../references/101-200.md#ref-175)
- [176](<../references/101-200.md#ref-176>) · [Transformer visualization via dictionary learning: contextualized embedding as a linear superposition of transformer factors](../references/101-200.md#ref-176)
- [177](<../references/101-200.md#ref-177>) · [Towards monosemanticity: Decomposing language models with dictionary learning](../references/101-200.md#ref-177)
- [178](<../references/101-200.md#ref-178>) · [A mathematical framework for transformer circuits](../references/101-200.md#ref-178)
- [179](<../references/101-200.md#ref-179>) · [Towards best practices of activation patching in language models: Metrics and methods](../references/101-200.md#ref-179)
- [180](<../references/101-200.md#ref-180>) · [Do Llamas work in English? on the latent language of multilingual transformers](../references/101-200.md#ref-180)
- [181](<../references/101-200.md#ref-181>) · [No single neuron of failure: Distributed safety alignment against white-box attacks](<https://arxiv.org/abs/2608.01414>)

</details>

<a id="sec-2-6"></a>

## 2.6 · Comparing Studies across Four Analytical Dimensions

For the same knowledge claim, which carrier did each study examine, what did it change or measure, and what did the result establish?  
面对同一项知识主张，各研究考察了什么载体、改变或测量了什么，又得出了什么结论？

<details>
<summary>References cited here (20)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [003](<../references/001-100.md#ref-003>) · [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>)
- [004](<../references/001-100.md#ref-004>) · [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>)
- [005](<../references/001-100.md#ref-005>) · [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>)
- [010](<../references/001-100.md#ref-010>) · [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [012](<../references/001-100.md#ref-012>) · [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>)
- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [024](<../references/001-100.md#ref-024>) · [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>)
- [026](<../references/001-100.md#ref-026>) · [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>)
- [027](<../references/001-100.md#ref-027>) · [Challenges with unsupervised LLM knowledge discovery](<https://arxiv.org/abs/2312.10029>)
- [048](<../references/001-100.md#ref-048>) · [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>)
- [055](<../references/001-100.md#ref-055>) · [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [059](<../references/001-100.md#ref-059>) · [Information-theoretic probing with minimum description length](<https://aclanthology.org/2020.emnlp-main.14/>)
- [088](<../references/001-100.md#ref-088>) · [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>)
- [124](<../references/101-200.md#ref-124>) · [Procedural knowledge in pretraining drives reasoning in large language models](../references/101-200.md#ref-124)
- [134](<../references/101-200.md#ref-134>) · [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/101-200.md#ref-134)
- [175](<../references/101-200.md#ref-175>) · [Does localization inform editing? surprising differences in causality-based localization vs. knowledge editing in language models](../references/101-200.md#ref-175)
- [179](<../references/101-200.md#ref-179>) · [Towards best practices of activation patching in language models: Metrics and methods](../references/101-200.md#ref-179)
- [182](<../references/101-200.md#ref-182>) · [Knowledge circuits in pretrained transformers](../references/101-200.md#ref-182)
- [183](<../references/101-200.md#ref-183>) · [Detecting formal thought disorder by deep contextualized word representations](../references/101-200.md#ref-183)

</details>

## Figures and tables in the survey

<a id="fig2"></a>

### Figure 2 · Taxonomy of research questions

<details>
<summary>References cited here (99)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [003](<../references/001-100.md#ref-003>) · [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>)
- [004](<../references/001-100.md#ref-004>) · [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>)
- [005](<../references/001-100.md#ref-005>) · [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>)
- [011](<../references/001-100.md#ref-011>) · [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>)
- [012](<../references/001-100.md#ref-012>) · [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>)
- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [018](<../references/001-100.md#ref-018>) · [Eliciting latent knowledge: How to tell if your eyes deceive you](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- [025](<../references/001-100.md#ref-025>) · [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>)
- [026](<../references/001-100.md#ref-026>) · [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>)
- [028](<../references/001-100.md#ref-028>) · [DoLa: Decoding by contrasting layers improves factuality in large language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>)
- [029](<../references/001-100.md#ref-029>) · [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>)
- [032](<../references/001-100.md#ref-032>) · [LLM augmented LLMs: Expanding capabilities through composition](<https://arxiv.org/abs/2401.02412>)
- [033](<../references/001-100.md#ref-033>) · [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [035](<../references/001-100.md#ref-035>) · [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>)
- [036](<../references/001-100.md#ref-036>) · [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>)
- [037](<../references/001-100.md#ref-037>) · [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>)
- [038](<../references/001-100.md#ref-038>) · [Evaluating latent knowledge stability in multimodal large language models](<https://arxiv.org/abs/2611.32566>)
- [040](<../references/001-100.md#ref-040>) · [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>)
- [044](<../references/001-100.md#ref-044>) · [ReAct: Synergizing reasoning and acting in language models](<https://arxiv.org/abs/2210.03629>)
- [045](<../references/001-100.md#ref-045>) · [Distilling the knowledge in a neural network](<https://arxiv.org/abs/1503.02531>)
- [046](<../references/001-100.md#ref-046>) · [Training large language models to reason in a continuous latent space](<https://arxiv.org/abs/2412.06769>)
- [047](<../references/001-100.md#ref-047>) · [Training language models to follow instructions with human feedback](../references/001-100.md#ref-047)
- [048](<../references/001-100.md#ref-048>) · [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>)
- [049](<../references/001-100.md#ref-049>) · [Extracting training data from large language models](../references/001-100.md#ref-049)
- [050](<../references/001-100.md#ref-050>) · [TOFU: A task of fictitious unlearning for LLMs](<https://arxiv.org/abs/2401.06121>)
- [051](<../references/001-100.md#ref-051>) · [Latent action pretraining from videos](<https://arxiv.org/abs/2410.11758>)
- [052](<../references/001-100.md#ref-052>) · [Function vectors in large language models](<https://arxiv.org/abs/2310.15213>)
- [053](<../references/001-100.md#ref-053>) · [Probing the 3D awareness of visual foundation models](<https://arxiv.org/abs/2404.08636>)
- [054](<../references/001-100.md#ref-054>) · [Constitutional AI: Harmlessness from AI feedback](<https://arxiv.org/abs/2212.08073>)
- [055](<../references/001-100.md#ref-055>) · [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [056](<../references/001-100.md#ref-056>) · [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [057](<../references/001-100.md#ref-057>) · [Toy models of superposition](<https://arxiv.org/abs/2209.10652>)
- [058](<../references/001-100.md#ref-058>) · [Transformer feed-forward layers are key-value memories](<https://aclanthology.org/2021.emnlp-main.446/>)
- [059](<../references/001-100.md#ref-059>) · [Information-theoretic probing with minimum description length](<https://aclanthology.org/2020.emnlp-main.14/>)
- [060](<../references/001-100.md#ref-060>) · [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>)
- [061](<../references/001-100.md#ref-061>) · [Not all LLM reasoning is visible in the chain-of-thought](<https://arxiv.org/abs/2607.22925>)
- [062](<../references/001-100.md#ref-062>) · [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>)
- [063](<../references/001-100.md#ref-063>) · [Interpretability beyond feature attribution: Quantitative testing with concept activation vectors (TCAV)](../references/001-100.md#ref-063)
- [064](<../references/001-100.md#ref-064>) · [Gemma Scope: Open sparse autoencoders everywhere all at once on Gemma 2](../references/001-100.md#ref-064)
- [065](<../references/001-100.md#ref-065>) · [Knowledge neurons in pretrained transformers](<https://aclanthology.org/2022.acl-long.581/>)
- [066](<../references/001-100.md#ref-066>) · [In-context learning and induction heads](<https://arxiv.org/abs/2209.11895>)
- [067](<../references/001-100.md#ref-067>) · [Axiomatic attribution for deep networks](../references/001-100.md#ref-067)
- [068](<../references/001-100.md#ref-068>) · [Transcoders find interpretable LLM feature circuits](../references/001-100.md#ref-068)
- [069](<../references/001-100.md#ref-069>) · [Interpretability in the wild: a circuit for indirect object identification in GPT-2 small](<https://arxiv.org/abs/2211.00593>)
- [070](<../references/001-100.md#ref-070>) · [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- [071](<../references/001-100.md#ref-071>) · [Attribution patching outperforms automated circuit discovery](../references/001-100.md#ref-071)
- [072](<../references/001-100.md#ref-072>) · [RAVEL: Evaluating interpretability methods on disentangling language model representations](../references/001-100.md#ref-072)
- [073](<../references/001-100.md#ref-073>) · [Chain-of-thought prompting elicits reasoning in large language models](../references/001-100.md#ref-073)
- [074](<../references/001-100.md#ref-074>) · [Tree of thoughts: Deliberate problem solving with large language models](../references/001-100.md#ref-074)
- [075](<../references/001-100.md#ref-075>) · [ContractLens: Latent security knowledge for malicious smart contract detection](<https://arxiv.org/abs/2610.04992>)
- [076](<../references/001-100.md#ref-076>) · [SUPERB: Speech processing universal performance benchmark](<https://arxiv.org/abs/2105.01051>)
- [077](<../references/001-100.md#ref-077>) · [V-FIND: Revealing the intrinsic forgery knowledge encoded in video forgery detectors](<https://arxiv.org/abs/2608.03008>)
- [078](<../references/001-100.md#ref-078>) · [PRAM: Activating latent multimodal knowledge through partwise reasoning](<https://arxiv.org/abs/2611.34640>)
- [079](<../references/001-100.md#ref-079>) · [LEACE: Perfect linear concept erasure in closed form](../references/001-100.md#ref-079)
- [080](<../references/001-100.md#ref-080>) · [Steering language models with activation engineering](<https://arxiv.org/abs/2308.10248>)
- [081](<../references/001-100.md#ref-081>) · [ReFT: Representation finetuning for language models](../references/001-100.md#ref-081)
- [082](<../references/001-100.md#ref-082>) · [Steering Llama 2 via contrastive activation addition](../references/001-100.md#ref-082)
- [083](<../references/001-100.md#ref-083>) · [Inference-time intervention: Eliciting truthful answers from a language model](../references/001-100.md#ref-083)
- [084](<../references/001-100.md#ref-084>) · [Moving the safety barrier: Dynamic routing adaptive alignment against white-box attacks](<https://arxiv.org/abs/2608.02674>)
- [085](<../references/001-100.md#ref-085>) · [CircuitSteer: Geometrically aligned multi-layer steering via sparse autoencoder circuits](<https://arxiv.org/abs/2608.05732>)
- [086](<../references/001-100.md#ref-086>) · [Switch transformers: Scaling to trillion parameter models with simple and efficient sparsity](../references/001-100.md#ref-086)
- [087](<../references/001-100.md#ref-087>) · [Fast model editing at scale](<https://arxiv.org/abs/2110.11309>)
- [088](<../references/001-100.md#ref-088>) · [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>)
- [089](<../references/001-100.md#ref-089>) · [Finetuned language models are zero-shot learners](<https://arxiv.org/abs/2109.01652>)
- [090](<../references/001-100.md#ref-090>) · [Direct preference optimization: Your language model is secretly a reward model](../references/001-100.md#ref-090)
- [091](<../references/001-100.md#ref-091>) · [LoRA: Low-rank adaptation of large language models](<https://arxiv.org/abs/2106.09685>)
- [092](<../references/001-100.md#ref-092>) · [Editing models with task arithmetic](<https://arxiv.org/abs/2212.04089>)
- [093](<../references/001-100.md#ref-093>) · [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/001-100.md#ref-093)
- [094](<../references/001-100.md#ref-094>) · [Language representation projection: Can we transfer factual knowledge across languages in multilingual language models?](../references/001-100.md#ref-094)
- [095](<../references/001-100.md#ref-095>) · [Predicting mergeability of language model domain experts](../references/001-100.md#ref-095)
- [096](<../references/001-100.md#ref-096>) · [Git Re-Basin: Merging models modulo permutation symmetries](<https://arxiv.org/abs/2209.04836>)
- [097](<../references/001-100.md#ref-097>) · [Transport and merge: Cross-architecture merging for large language models](<https://arxiv.org/abs/2602.05495>)
- [098](<../references/001-100.md#ref-098>) · [ZipIt! merging models from different tasks without training](../references/001-100.md#ref-098)
- [099](<../references/001-100.md#ref-099>) · [SAVERA: Bridging frozen vision and language models via sparse alignment and visual evidence reuse](<https://arxiv.org/abs/2611.32828>)
- [100](<../references/001-100.md#ref-100>) · [CONTRANS: Weak-to-strong alignment engineering via concept transplantation](../references/001-100.md#ref-100)
- [101](<../references/101-200.md#ref-101>) · [Language Models are Super Mario: Absorbing Abilities from Homologous Models as a Free Lunch](<https://proceedings.mlr.press/v235/yu24p.html>)
- [102](<../references/101-200.md#ref-102>) · [TIES-Merging: Resolving interference when merging models](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>)
- [103](<../references/101-200.md#ref-103>) · [AdaMerging: Adaptive model merging for multi-task learning](../references/101-200.md#ref-103)
- [104](<../references/101-200.md#ref-104>) · [Robust fine-tuning of zero-shot models](../references/101-200.md#ref-104)
- [105](<../references/101-200.md#ref-105>) · [MiniLM: Deep self-attention distillation for task-agnostic compression of pre-trained transformers](../references/101-200.md#ref-105)
- [106](<../references/101-200.md#ref-106>) · [BARQ: Balanced codebook refinement for low-bit LLM quantization](<https://arxiv.org/abs/2610.04490>)
- [107](<../references/101-200.md#ref-107>) · [SparseGPT: Massive language models can be accurately pruned in one-shot](../references/101-200.md#ref-107)
- [108](<../references/101-200.md#ref-108>) · [Characterizing mechanisms for factual recall in language models](../references/101-200.md#ref-108)
- [109](<../references/101-200.md#ref-109>) · [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>)
- [110](<../references/101-200.md#ref-110>) · [MMBench: Is your multi-modal model an all-around player?](<https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/959_ECCV_2024_paper.php>)
- [111](<../references/101-200.md#ref-111>) · [Similarity of neural network representations revisited](<https://proceedings.mlr.press/v97/kornblith19a.html>)
- [112](<../references/101-200.md#ref-112>) · [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>)
- [113](<../references/101-200.md#ref-113>) · [Do large language models know what they don’t know?](../references/101-200.md#ref-113)
- [114](<../references/101-200.md#ref-114>) · [Detecting hallucinations in large language models using semantic entropy](../references/101-200.md#ref-114)
- [115](<../references/101-200.md#ref-115>) · [Circe: Training-free LLM self-evaluation via component interaction consistency](<https://arxiv.org/abs/2611.07948>)
- [116](<../references/101-200.md#ref-116>) · [Should we really edit language models? on the evaluation of edited language models](../references/101-200.md#ref-116)
- [117](<../references/101-200.md#ref-117>) · [MQuAKE: Assessing knowledge editing in language models via multi-hop questions](../references/101-200.md#ref-117)
- [118](<../references/101-200.md#ref-118>) · [MergeBench: A benchmark for merging domain-specialized LLMs](../references/101-200.md#ref-118)
- [119](<../references/101-200.md#ref-119>) · [Measuring AI ability to complete long software tasks](<https://doi.org/10.52202/085713-3086>)
- [120](<../references/101-200.md#ref-120>) · [ToolSandbox: A stateful, conversational, interactive evaluation benchmark for LLM tool use capabilities](<https://aclanthology.org/2025.findings-naacl.65/>)
- [121](<../references/101-200.md#ref-121>) · [FActScore: Fine-grained atomic evaluation of factual precision in long form text generation](../references/101-200.md#ref-121)
- [122](<../references/101-200.md#ref-122>) · [SAEBench: A comprehensive benchmark for sparse autoencoders in language model interpretability](<https://arxiv.org/abs/2503.09532>)
- [123](<../references/101-200.md#ref-123>) · [MIB: A mechanistic interpretability benchmark](<https://proceedings.mlr.press/v267/mueller25a.html>)

</details>

<a id="table2"></a>

### Table 2 · Related concepts

Conceptual comparison.

<a id="fig3"></a>

### Figure 3 · Access conditions

Conceptual illustration.

<a id="table3"></a>

### Table 3 · Representative evidence

[Read the evidence comparisons →](evidence.md)

<details>
<summary>References cited here (14)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [005](<../references/001-100.md#ref-005>) · [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>)
- [026](<../references/001-100.md#ref-026>) · [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>)
- [030](<../references/001-100.md#ref-030>) · [AxBench: Steering LLMs? even simple baselines outperform sparse autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>)
- [032](<../references/001-100.md#ref-032>) · [LLM augmented LLMs: Expanding capabilities through composition](<https://arxiv.org/abs/2401.02412>)
- [048](<../references/001-100.md#ref-048>) · [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>)
- [051](<../references/001-100.md#ref-051>) · [Latent action pretraining from videos](<https://arxiv.org/abs/2410.11758>)
- [110](<../references/101-200.md#ref-110>) · [MMBench: Is your multi-modal model an all-around player?](<https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/959_ECCV_2024_paper.php>)
- [183](<../references/101-200.md#ref-183>) · [Detecting formal thought disorder by deep contextualized word representations](../references/101-200.md#ref-183)
- [184](<../references/101-200.md#ref-184>) · [Bert: Pre-training of deep bidirectional transformers for language understanding](../references/101-200.md#ref-184)
- [185](<../references/101-200.md#ref-185>) · [Gemma 2: Improving open language models at a practical size](<https://arxiv.org/abs/2408.00118>)
- [186](<../references/101-200.md#ref-186>) · [SmolLM3: Smol, multilingual, long-context reasoner](<https://huggingface.co/blog/smollm3>)
- [187](<../references/101-200.md#ref-187>) · [Ruler: What’s the real context size of your long-context language models?](<https://arxiv.org/abs/2404.06654>)
- [188](<../references/101-200.md#ref-188>) · [Improved baselines with visual instruction tuning](../references/101-200.md#ref-188)

</details>

---

[← Introduction](01-introduction.md) · [Discovery and validation →](03-discovery.md)
