[Survey guide](../README.md) · [中文导航](../README.zh-CN.md) · [Reference index](../references/README.md)

# 3. Discovery and Validation of Latent Knowledge

**发现与验证** · 哪些实验能区分“内部可读出”与“决策用到了”？

A probe can recover something a model fails to say. Whether the same information helps produce the model’s answer is a second, experimentally testable claim. Follow the chapter from changes in behavior to candidate representations, computational paths, and tests of causal influence.

行为差异揭示访问条件，探针揭示可读信息，针对内部状态的干预检验该信息能否影响模型决策。

## Sections

- [3.1 · Comparing Behavior across Access Conditions](#sec-3-1)
- [3.2 · Probing Representations for Encoded Concepts](#sec-3-2)
- [3.3 · Interpreting the Functions of Parameters and Components](#sec-3-3)
- [3.4 · Tracing Information Flow across Layers](#sec-3-4)
- [3.5 · Testing Causal Roles and Explanatory Faithfulness](#sec-3-5)

## Start with these readings

**[Designing and Interpreting Probes with Control Tasks](<https://aclanthology.org/D19-1275/>)** · [§3.2](#sec-3-2)  
A probe that learns random labels for word types can score highly without recovering the linguistic property of interest. A matched control exposes this capacity.

**[Emergent World Representations: Exploring a Sequence Model Trained on a Synthetic Task](<https://arxiv.org/abs/2210.13382>)** · [§3.5](#sec-3-5)  
Changing an internal board representation shifts next-move predictions toward moves legal on the altered Othello board. Game rules supply an independent prediction for the intervention.

<a id="sec-3"></a>

## Chapter opening

<details>
<summary>References cited here (6)</summary>

- [010](<../references/001-100.md#ref-010>) · [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [024](<../references/001-100.md#ref-024>) · [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>)
- [070](<../references/001-100.md#ref-070>) · [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- [109](<../references/101-200.md#ref-109>) · [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>)
- [135](<../references/101-200.md#ref-135>) · [Dissecting recall of factual associations in auto-regressive language models](../references/101-200.md#ref-135)

</details>

<a id="sec-3-1"></a>

## 3.1 · Comparing Behavior across Access Conditions

If rephrasing a question changes the answer, did the two prompts give equally informative clues?  
改写问题后答案变了，两种问法提供的线索是否同样充分？

<details>
<summary>References cited here (24)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [012](<../references/001-100.md#ref-012>) · [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>)
- [017](<../references/001-100.md#ref-017>) · [Knowledge boundary of large language models: A survey](<https://aclanthology.org/2025.acl-long.256/>)
- [039](<../references/001-100.md#ref-039>) · [Simple factuality probes detect hallucinations in long-form natural language generation](<https://aclanthology.org/2025.findings-emnlp.880/>)
- [060](<../references/001-100.md#ref-060>) · [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>)
- [061](<../references/001-100.md#ref-061>) · [Not all LLM reasoning is visible in the chain-of-thought](<https://arxiv.org/abs/2607.22925>)
- [073](<../references/001-100.md#ref-073>) · [Chain-of-thought prompting elicits reasoning in large language models](../references/001-100.md#ref-073)
- [094](<../references/001-100.md#ref-094>) · [Language representation projection: Can we transfer factual knowledge across languages in multilingual language models?](../references/001-100.md#ref-094)
- [109](<../references/101-200.md#ref-109>) · [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>)
- [112](<../references/101-200.md#ref-112>) · [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>)
- [125](<../references/101-200.md#ref-125>) · [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/101-200.md#ref-125)
- [131](<../references/101-200.md#ref-131>) · [Pre-train, prompt, and predict: A systematic survey of prompting methods in natural language processing](../references/101-200.md#ref-131)
- [132](<../references/101-200.md#ref-132>) · [Scaling LLM test-time compute optimally can be more effective than scaling parameters for reasoning](../references/101-200.md#ref-132)
- [184](<../references/101-200.md#ref-184>) · [Bert: Pre-training of deep bidirectional transformers for language understanding](../references/101-200.md#ref-184)
- [190](<../references/101-200.md#ref-190>) · [Large language models are zero-shot reasoners](../references/101-200.md#ref-190)
- [192](<../references/101-200.md#ref-192>) · [Does understanding inform generation in unified multimodal models? from analysis to path forward](../references/101-200.md#ref-192)
- [196](<../references/101-200.md#ref-196>) · [The internal state of an LLM knows when it’s lying](../references/101-200.md#ref-196)
- [216](<../references/201-300.md#ref-216>) · [Reading between the dots: Decoding hidden computation across filler tokens](<https://arxiv.org/abs/2607.03502>)
- [217](<../references/201-300.md#ref-217>) · [Navigate through enigmatic labyrinth a survey of chain of thought reasoning: Advances, frontiers and future](../references/201-300.md#ref-217)
- [218](<../references/201-300.md#ref-218>) · [RS-Reasoning: Mitigating overthinking in remote sensing image understanding via concise reasoning-then-answering](../references/201-300.md#ref-218)
- [219](<../references/201-300.md#ref-219>) · [How do different types of filler tokens affect LLM reasoning?](<https://github.com/andreach3n/filler-token-facts>)
- [220](<../references/201-300.md#ref-220>) · [Beneath the surface of consistency: Exploring cross-lingual knowledge representation sharing in LLMs](../references/201-300.md#ref-220)
- [221](<../references/201-300.md#ref-221>) · [MC-MKE: A fine-grained multimodal knowledge editing benchmark emphasizing modality consistency](../references/201-300.md#ref-221)
- [222](<../references/201-300.md#ref-222>) · [Evaluating and steering modality preferences in multi-modal LLMs](<https://proceedings.mlr.press/v306/zhang26ed.html>)

</details>

<a id="sec-3-2"></a>

## 3.2 · Probing Representations for Encoded Concepts

Can a probe recover the city itself on unseen examples, or only detect that the model named the wrong city?  
在未见样本上，探针能读出正确城市，还是只能判断模型报错了城市？

<details>
<summary>References cited here (38)</summary>

- [003](<../references/001-100.md#ref-003>) · [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>)
- [004](<../references/001-100.md#ref-004>) · [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>)
- [005](<../references/001-100.md#ref-005>) · [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>)
- [013](<../references/001-100.md#ref-013>) · [Language models represent space and time](<https://arxiv.org/abs/2310.02207>)
- [024](<../references/001-100.md#ref-024>) · [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>)
- [025](<../references/001-100.md#ref-025>) · [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>)
- [026](<../references/001-100.md#ref-026>) · [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>)
- [027](<../references/001-100.md#ref-027>) · [Challenges with unsupervised LLM knowledge discovery](<https://arxiv.org/abs/2312.10029>)
- [030](<../references/001-100.md#ref-030>) · [AxBench: Steering LLMs? even simple baselines outperform sparse autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>)
- [039](<../references/001-100.md#ref-039>) · [Simple factuality probes detect hallucinations in long-form natural language generation](<https://aclanthology.org/2025.findings-emnlp.880/>)
- [056](<../references/001-100.md#ref-056>) · [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [057](<../references/001-100.md#ref-057>) · [Toy models of superposition](<https://arxiv.org/abs/2209.10652>)
- [059](<../references/001-100.md#ref-059>) · [Information-theoretic probing with minimum description length](<https://aclanthology.org/2020.emnlp-main.14/>)
- [062](<../references/001-100.md#ref-062>) · [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>)
- [063](<../references/001-100.md#ref-063>) · [Interpretability beyond feature attribution: Quantitative testing with concept activation vectors (TCAV)](../references/001-100.md#ref-063)
- [064](<../references/001-100.md#ref-064>) · [Gemma Scope: Open sparse autoencoders everywhere all at once on Gemma 2](../references/001-100.md#ref-064)
- [125](<../references/101-200.md#ref-125>) · [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/101-200.md#ref-125)
- [133](<../references/101-200.md#ref-133>) · [Information-theoretic probing for linguistic structure](../references/101-200.md#ref-133)
- [134](<../references/101-200.md#ref-134>) · [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/101-200.md#ref-134)
- [177](<../references/101-200.md#ref-177>) · [Towards monosemanticity: Decomposing language models with dictionary learning](../references/101-200.md#ref-177)
- [185](<../references/101-200.md#ref-185>) · [Gemma 2: Improving open language models at a practical size](<https://arxiv.org/abs/2408.00118>)
- [193](<../references/101-200.md#ref-193>) · [BERT rediscovers the classical NLP pipeline](../references/101-200.md#ref-193)
- [194](<../references/101-200.md#ref-194>) · [Interpreting GPT: The logit lens](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>)
- [195](<../references/101-200.md#ref-195>) · [The geometry of truth: Emergent linear structure in large language model representations of true/false datasets](<https://arxiv.org/abs/2310.06824>)
- [196](<../references/101-200.md#ref-196>) · [The internal state of an LLM knows when it’s lying](../references/101-200.md#ref-196)
- [197](<../references/101-200.md#ref-197>) · [Activation oracles: Training and evaluating LLMs as general-purpose activation explainers](<https://arxiv.org/abs/2512.15674>)
- [198](<../references/101-200.md#ref-198>) · [The linear representation hypothesis and the geometry of large language models](<https://arxiv.org/abs/2311.03658>)
- [199](<../references/101-200.md#ref-199>) · [The truth lies somewhere in the middle (of the generated tokens)](<https://arxiv.org/abs/2605.09969>)
- [200](<../references/101-200.md#ref-200>) · [Linearity of relation decoding in transformer language models](../references/101-200.md#ref-200)
- [201](<../references/201-300.md#ref-201>) · [Network dissection: Quantifying interpretability of deep visual representations](../references/201-300.md#ref-201)
- [202](<../references/201-300.md#ref-202>) · [Finding neurons in a haystack: Case studies with sparse probing](<https://openreview.net/forum?id=JYs1R9IMJr>)
- [203](<../references/201-300.md#ref-203>) · [Do sparse autoencoders identify reasoning features in language models?](<https://arxiv.org/abs/2601.05679>)
- [204](<../references/201-300.md#ref-204>) · [What do your logits know? (the answer may surprise you!)](<https://arxiv.org/abs/2604.09885>)
- [206](<../references/201-300.md#ref-206>) · [Analyzing transformers in embedding space](../references/201-300.md#ref-206)
- [213](<../references/201-300.md#ref-213>) · [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/201-300.md#ref-213)
- [223](<../references/201-300.md#ref-223>) · [What you can cram into a single $&amp;!#\* vector: Probing sentence embeddings for linguistic properties](<https://aclanthology.org/P18-1198/>)
- [224](<../references/201-300.md#ref-224>) · [Scaling monosemanticity: Extracting interpretable features from Claude 3 Sonnet](<https://arxiv.org/abs/2605.29358>)
- [225](<../references/201-300.md#ref-225>) · [Domain adaptation with pre-trained transformers for query-focused abstractive text summarization](../references/201-300.md#ref-225)

</details>

<a id="sec-3-3"></a>

## 3.3 · Interpreting the Functions of Parameters and Components

Does a component favor one factual association or raise the scores of many related answers?  
一个组件的作用只针对某项事实关联，还是会普遍抬高一类相关答案的分数？

<details>
<summary>References cited here (27)</summary>

- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [040](<../references/001-100.md#ref-040>) · [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>)
- [058](<../references/001-100.md#ref-058>) · [Transformer feed-forward layers are key-value memories](<https://aclanthology.org/2021.emnlp-main.446/>)
- [065](<../references/001-100.md#ref-065>) · [Knowledge neurons in pretrained transformers](<https://aclanthology.org/2022.acl-long.581/>)
- [066](<../references/001-100.md#ref-066>) · [In-context learning and induction heads](<https://arxiv.org/abs/2209.11895>)
- [067](<../references/001-100.md#ref-067>) · [Axiomatic attribution for deep networks](../references/001-100.md#ref-067)
- [072](<../references/001-100.md#ref-072>) · [RAVEL: Evaluating interpretability methods on disentangling language model representations](../references/001-100.md#ref-072)
- [087](<../references/001-100.md#ref-087>) · [Fast model editing at scale](<https://arxiv.org/abs/2110.11309>)
- [088](<../references/001-100.md#ref-088>) · [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>)
- [108](<../references/101-200.md#ref-108>) · [Characterizing mechanisms for factual recall in language models](../references/101-200.md#ref-108)
- [135](<../references/101-200.md#ref-135>) · [Dissecting recall of factual associations in auto-regressive language models](../references/101-200.md#ref-135)
- [165](<../references/101-200.md#ref-165>) · [Label words are anchors: An information flow perspective for understanding in-context learning](../references/101-200.md#ref-165)
- [175](<../references/101-200.md#ref-175>) · [Does localization inform editing? surprising differences in causality-based localization vs. knowledge editing in language models](../references/101-200.md#ref-175)
- [178](<../references/101-200.md#ref-178>) · [A mathematical framework for transformer circuits](../references/101-200.md#ref-178)
- [206](<../references/201-300.md#ref-206>) · [Analyzing transformers in embedding space](../references/201-300.md#ref-206)
- [207](<../references/201-300.md#ref-207>) · [The singular value decompositions of transformer weight matrices are highly interpretable](../references/201-300.md#ref-207)
- [215](<../references/201-300.md#ref-215>) · [Causal mediation analysis for interpreting neural NLP: The case of gender bias](<https://arxiv.org/abs/2004.12265>)
- [226](<../references/201-300.md#ref-226>) · [Finding skill neurons in pre-trained transformer-based language models](../references/201-300.md#ref-226)
- [227](<../references/201-300.md#ref-227>) · [Language-specific neurons: The key to multilingual capabilities in large language models](../references/201-300.md#ref-227)
- [228](<../references/201-300.md#ref-228>) · [On relation-specific neurons in large language models](../references/201-300.md#ref-228)
- [229](<../references/201-300.md#ref-229>) · [Towards understanding safety alignment: A mechanistic perspective from safety neurons](../references/201-300.md#ref-229)
- [230](<../references/201-300.md#ref-230>) · [H-Neurons: On the existence, impact, and origin of hallucination-associated neurons in LLMs](<https://arxiv.org/abs/2512.01797>)
- [231](<../references/201-300.md#ref-231>) · [The llama 3 herd of models](<https://arxiv.org/abs/2407.21783>)
- [232](<../references/201-300.md#ref-232>) · [Returning to the Neuron Basis for Interpretability, Part 1: Answering Three Objections](<https://alignment.anthropic.com/2026/neuron-basis-theory/>)
- [233](<../references/201-300.md#ref-233>) · [Editing factual knowledge in language models](../references/201-300.md#ref-233)
- [234](<../references/201-300.md#ref-234>) · [Gpt-j-6b: A 6 billion parameter autoregressive language model](<https://github.com/kingoflolz/mesh-transformer-jax>)
- [235](<../references/201-300.md#ref-235>) · [Towards identification and intervention of safety-critical parameters in large language models](../references/201-300.md#ref-235)

</details>

<a id="sec-3-4"></a>

## 3.4 · Tracing Information Flow across Layers

Through which sequence of layers does a signal reach the output, and can another path carry it?  
一条信号经由哪些层传到输出，其他路径也能传递它吗？

<details>
<summary>References cited here (32)</summary>

- [011](<../references/001-100.md#ref-011>) · [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>)
- [029](<../references/001-100.md#ref-029>) · [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>)
- [055](<../references/001-100.md#ref-055>) · [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [056](<../references/001-100.md#ref-056>) · [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [060](<../references/001-100.md#ref-060>) · [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>)
- [068](<../references/001-100.md#ref-068>) · [Transcoders find interpretable LLM feature circuits](../references/001-100.md#ref-068)
- [069](<../references/001-100.md#ref-069>) · [Interpretability in the wild: a circuit for indirect object identification in GPT-2 small](<https://arxiv.org/abs/2211.00593>)
- [070](<../references/001-100.md#ref-070>) · [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- [071](<../references/001-100.md#ref-071>) · [Attribution patching outperforms automated circuit discovery](../references/001-100.md#ref-071)
- [123](<../references/101-200.md#ref-123>) · [MIB: A mechanistic interpretability benchmark](<https://proceedings.mlr.press/v267/mueller25a.html>)
- [135](<../references/101-200.md#ref-135>) · [Dissecting recall of factual associations in auto-regressive language models](../references/101-200.md#ref-135)
- [178](<../references/101-200.md#ref-178>) · [A mathematical framework for transformer circuits](../references/101-200.md#ref-178)
- [180](<../references/101-200.md#ref-180>) · [Do Llamas work in English? on the latent language of multilingual transformers](../references/101-200.md#ref-180)
- [181](<../references/101-200.md#ref-181>) · [No single neuron of failure: Distributed safety alignment against white-box attacks](<https://arxiv.org/abs/2608.01414>)
- [182](<../references/101-200.md#ref-182>) · [Knowledge circuits in pretrained transformers](../references/101-200.md#ref-182)
- [189](<../references/101-200.md#ref-189>) · [Circuit Tracing: Revealing Computational Graphs in Language Models](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>)
- [191](<../references/101-200.md#ref-191>) · [All languages matter: On the multilingual safety of LLMs](../references/101-200.md#ref-191)
- [205](<../references/201-300.md#ref-205>) · [On the biology of a large language model](<https://transformer-circuits.pub/2025/attribution-graphs/biology.html>)
- [208](<../references/201-300.md#ref-208>) · [How does GPT-2 compute greater-than?: Interpreting mathematical abilities in a pre-trained language model](../references/201-300.md#ref-208)
- [209](<../references/201-300.md#ref-209>) · [A mechanistic interpretation of arithmetic reasoning in language models using causal mediation analysis](../references/201-300.md#ref-209)
- [210](<../references/201-300.md#ref-210>) · [Sparse crosscoders for cross-layer features and model diffing](<https://transformer-circuits.pub/2024/crosscoders/index.html>)
- [211](<../references/201-300.md#ref-211>) · [Who bridges safety? identifying and targeting cross-lingual shared safety pathways](<https://arxiv.org/abs/2608.09095>)
- [220](<../references/201-300.md#ref-220>) · [Beneath the surface of consistency: Exploring cross-lingual knowledge representation sharing in LLMs](../references/201-300.md#ref-220)
- [236](<../references/201-300.md#ref-236>) · [Towards interpretable sequence continuation: Analyzing shared circuits in large language models](../references/201-300.md#ref-236)
- [237](<../references/201-300.md#ref-237>) · [Reasoning circuits in language models: A mechanistic interpretation of syllogistic inference](../references/201-300.md#ref-237)
- [238](<../references/201-300.md#ref-238>) · [Circuit component reuse across tasks in transformer language models](../references/201-300.md#ref-238)
- [239](<../references/201-300.md#ref-239>) · [Language models are unsupervised multitask learners](../references/201-300.md#ref-239)
- [240](<../references/201-300.md#ref-240>) · [Disentangling mathematical reasoning in LLMs: A methodological investigation of internal mechanisms](../references/201-300.md#ref-240)
- [241](<../references/201-300.md#ref-241>) · [Separating tongue from thought: Activation patching reveals language-agnostic concept representations in transformers](../references/201-300.md#ref-241)
- [242](<../references/201-300.md#ref-242>) · [Who transfers safety? identifying and targeting cross-lingual shared safety neurons](<https://arxiv.org/abs/2602.01283>)
- [243](<../references/201-300.md#ref-243>) · [The hydra effect: Emergent self-repair in language model computations](<https://arxiv.org/abs/2307.15771>)
- [244](<../references/201-300.md#ref-244>) · [Explorations of self-repair in language models](<https://arxiv.org/abs/2402.15390>)

</details>

<a id="sec-3-5"></a>

## 3.5 · Testing Causal Roles and Explanatory Faithfulness

Does the proposed mechanism predict what happens when an internal state is removed, restored, or replaced on new cases?  
在新样本上，提出的机制能否预测移除、恢复或替换内部状态会怎样改变答案？

<details>
<summary>References cited here (30)</summary>

- [009](<../references/001-100.md#ref-009>) · [Making things happen: A theory of causal explanation](../references/001-100.md#ref-009)
- [010](<../references/001-100.md#ref-010>) · [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [029](<../references/001-100.md#ref-029>) · [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>)
- [048](<../references/001-100.md#ref-048>) · [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>)
- [069](<../references/001-100.md#ref-069>) · [Interpretability in the wild: a circuit for indirect object identification in GPT-2 small](<https://arxiv.org/abs/2211.00593>)
- [070](<../references/001-100.md#ref-070>) · [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- [072](<../references/001-100.md#ref-072>) · [RAVEL: Evaluating interpretability methods on disentangling language model representations](../references/001-100.md#ref-072)
- [080](<../references/001-100.md#ref-080>) · [Steering language models with activation engineering](<https://arxiv.org/abs/2308.10248>)
- [082](<../references/001-100.md#ref-082>) · [Steering Llama 2 via contrastive activation addition](../references/001-100.md#ref-082)
- [083](<../references/001-100.md#ref-083>) · [Inference-time intervention: Eliciting truthful answers from a language model](../references/001-100.md#ref-083)
- [088](<../references/001-100.md#ref-088>) · [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>)
- [112](<../references/101-200.md#ref-112>) · [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>)
- [142](<../references/101-200.md#ref-142>) · [Language models don’t always say what they think: Unfaithful explanations in chain-of-thought prompting](../references/101-200.md#ref-142)
- [160](<../references/101-200.md#ref-160>) · [Refusal in language models is mediated by a single direction](../references/101-200.md#ref-160)
- [174](<../references/101-200.md#ref-174>) · [Is this the subspace you are looking for? an interpretability illusion for subspace activation patching](../references/101-200.md#ref-174)
- [175](<../references/101-200.md#ref-175>) · [Does localization inform editing? surprising differences in causality-based localization vs. knowledge editing in language models](../references/101-200.md#ref-175)
- [179](<../references/101-200.md#ref-179>) · [Towards best practices of activation patching in language models: Metrics and methods](../references/101-200.md#ref-179)
- [189](<../references/101-200.md#ref-189>) · [Circuit Tracing: Revealing Computational Graphs in Language Models](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>)
- [205](<../references/201-300.md#ref-205>) · [On the biology of a large language model](<https://transformer-circuits.pub/2025/attribution-graphs/biology.html>)
- [213](<../references/201-300.md#ref-213>) · [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/201-300.md#ref-213)
- [214](<../references/201-300.md#ref-214>) · [Verbalizable representations form a global workspace in language models](<https://arxiv.org/abs/2607.15495>)
- [215](<../references/201-300.md#ref-215>) · [Causal mediation analysis for interpreting neural NLP: The case of gender bias](<https://arxiv.org/abs/2004.12265>)
- [233](<../references/201-300.md#ref-233>) · [Editing factual knowledge in language models](../references/201-300.md#ref-233)
- [241](<../references/201-300.md#ref-241>) · [Separating tongue from thought: Activation patching reveals language-agnostic concept representations in transformers](../references/201-300.md#ref-241)
- [245](<../references/201-300.md#ref-245>) · [Causal inference in statistics: An overview](<https://doi.org/10.1214/09-ss057>)
- [246](<../references/201-300.md#ref-246>) · [Transformer circuit evaluation metrics are not robust](../references/201-300.md#ref-246)
- [247](<../references/201-300.md#ref-247>) · [Steering off course: Reliability challenges in steering language models](../references/201-300.md#ref-247)
- [248](<../references/201-300.md#ref-248>) · [Analysing the safety pitfalls of steering vectors](../references/201-300.md#ref-248)
- [249](<../references/201-300.md#ref-249>) · [Hypothesis testing the circuit hypothesis in llms](../references/201-300.md#ref-249)

</details>

## Figures and tables in the survey

<a id="fig4"></a>

### Figure 4 · Discovery and validation

<details>
<summary>References cited here (4)</summary>

- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [024](<../references/001-100.md#ref-024>) · [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>)
- [071](<../references/001-100.md#ref-071>) · [Attribution patching outperforms automated circuit discovery](../references/001-100.md#ref-071)
- [189](<../references/101-200.md#ref-189>) · [Circuit Tracing: Revealing Computational Graphs in Language Models](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>)

</details>

<a id="table4"></a>

### Table 4 · Behavioral and representational tests

<details>
<summary>References cited here (36)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [003](<../references/001-100.md#ref-003>) · [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>)
- [004](<../references/001-100.md#ref-004>) · [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>)
- [005](<../references/001-100.md#ref-005>) · [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>)
- [012](<../references/001-100.md#ref-012>) · [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>)
- [013](<../references/001-100.md#ref-013>) · [Language models represent space and time](<https://arxiv.org/abs/2310.02207>)
- [024](<../references/001-100.md#ref-024>) · [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>)
- [025](<../references/001-100.md#ref-025>) · [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>)
- [026](<../references/001-100.md#ref-026>) · [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>)
- [027](<../references/001-100.md#ref-027>) · [Challenges with unsupervised LLM knowledge discovery](<https://arxiv.org/abs/2312.10029>)
- [030](<../references/001-100.md#ref-030>) · [AxBench: Steering LLMs? even simple baselines outperform sparse autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>)
- [056](<../references/001-100.md#ref-056>) · [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [059](<../references/001-100.md#ref-059>) · [Information-theoretic probing with minimum description length](<https://aclanthology.org/2020.emnlp-main.14/>)
- [060](<../references/001-100.md#ref-060>) · [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>)
- [061](<../references/001-100.md#ref-061>) · [Not all LLM reasoning is visible in the chain-of-thought](<https://arxiv.org/abs/2607.22925>)
- [062](<../references/001-100.md#ref-062>) · [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>)
- [063](<../references/001-100.md#ref-063>) · [Interpretability beyond feature attribution: Quantitative testing with concept activation vectors (TCAV)](../references/001-100.md#ref-063)
- [064](<../references/001-100.md#ref-064>) · [Gemma Scope: Open sparse autoencoders everywhere all at once on Gemma 2](../references/001-100.md#ref-064)
- [073](<../references/001-100.md#ref-073>) · [Chain-of-thought prompting elicits reasoning in large language models](../references/001-100.md#ref-073)
- [125](<../references/101-200.md#ref-125>) · [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/101-200.md#ref-125)
- [142](<../references/101-200.md#ref-142>) · [Language models don’t always say what they think: Unfaithful explanations in chain-of-thought prompting](../references/101-200.md#ref-142)
- [190](<../references/101-200.md#ref-190>) · [Large language models are zero-shot reasoners](../references/101-200.md#ref-190)
- [191](<../references/101-200.md#ref-191>) · [All languages matter: On the multilingual safety of LLMs](../references/101-200.md#ref-191)
- [192](<../references/101-200.md#ref-192>) · [Does understanding inform generation in unified multimodal models? from analysis to path forward](../references/101-200.md#ref-192)
- [193](<../references/101-200.md#ref-193>) · [BERT rediscovers the classical NLP pipeline](../references/101-200.md#ref-193)
- [194](<../references/101-200.md#ref-194>) · [Interpreting GPT: The logit lens](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>)
- [195](<../references/101-200.md#ref-195>) · [The geometry of truth: Emergent linear structure in large language model representations of true/false datasets](<https://arxiv.org/abs/2310.06824>)
- [196](<../references/101-200.md#ref-196>) · [The internal state of an LLM knows when it’s lying](../references/101-200.md#ref-196)
- [197](<../references/101-200.md#ref-197>) · [Activation oracles: Training and evaluating LLMs as general-purpose activation explainers](<https://arxiv.org/abs/2512.15674>)
- [198](<../references/101-200.md#ref-198>) · [The linear representation hypothesis and the geometry of large language models](<https://arxiv.org/abs/2311.03658>)
- [199](<../references/101-200.md#ref-199>) · [The truth lies somewhere in the middle (of the generated tokens)](<https://arxiv.org/abs/2605.09969>)
- [200](<../references/101-200.md#ref-200>) · [Linearity of relation decoding in transformer language models](../references/101-200.md#ref-200)
- [201](<../references/201-300.md#ref-201>) · [Network dissection: Quantifying interpretability of deep visual representations](../references/201-300.md#ref-201)
- [202](<../references/201-300.md#ref-202>) · [Finding neurons in a haystack: Case studies with sparse probing](<https://openreview.net/forum?id=JYs1R9IMJr>)
- [203](<../references/201-300.md#ref-203>) · [Do sparse autoencoders identify reasoning features in language models?](<https://arxiv.org/abs/2601.05679>)
- [204](<../references/201-300.md#ref-204>) · [What do your logits know? (the answer may surprise you!)](<https://arxiv.org/abs/2604.09885>)

</details>

<a id="table5"></a>

### Table 5 · Component and circuit tests

<details>
<summary>References cited here (35)</summary>

- [011](<../references/001-100.md#ref-011>) · [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>)
- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [029](<../references/001-100.md#ref-029>) · [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>)
- [040](<../references/001-100.md#ref-040>) · [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>)
- [048](<../references/001-100.md#ref-048>) · [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>)
- [055](<../references/001-100.md#ref-055>) · [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [058](<../references/001-100.md#ref-058>) · [Transformer feed-forward layers are key-value memories](<https://aclanthology.org/2021.emnlp-main.446/>)
- [065](<../references/001-100.md#ref-065>) · [Knowledge neurons in pretrained transformers](<https://aclanthology.org/2022.acl-long.581/>)
- [066](<../references/001-100.md#ref-066>) · [In-context learning and induction heads](<https://arxiv.org/abs/2209.11895>)
- [068](<../references/001-100.md#ref-068>) · [Transcoders find interpretable LLM feature circuits](../references/001-100.md#ref-068)
- [069](<../references/001-100.md#ref-069>) · [Interpretability in the wild: a circuit for indirect object identification in GPT-2 small](<https://arxiv.org/abs/2211.00593>)
- [070](<../references/001-100.md#ref-070>) · [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- [071](<../references/001-100.md#ref-071>) · [Attribution patching outperforms automated circuit discovery](../references/001-100.md#ref-071)
- [072](<../references/001-100.md#ref-072>) · [RAVEL: Evaluating interpretability methods on disentangling language model representations](../references/001-100.md#ref-072)
- [083](<../references/001-100.md#ref-083>) · [Inference-time intervention: Eliciting truthful answers from a language model](../references/001-100.md#ref-083)
- [112](<../references/101-200.md#ref-112>) · [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>)
- [135](<../references/101-200.md#ref-135>) · [Dissecting recall of factual associations in auto-regressive language models](../references/101-200.md#ref-135)
- [160](<../references/101-200.md#ref-160>) · [Refusal in language models is mediated by a single direction](../references/101-200.md#ref-160)
- [174](<../references/101-200.md#ref-174>) · [Is this the subspace you are looking for? an interpretability illusion for subspace activation patching](../references/101-200.md#ref-174)
- [175](<../references/101-200.md#ref-175>) · [Does localization inform editing? surprising differences in causality-based localization vs. knowledge editing in language models](../references/101-200.md#ref-175)
- [179](<../references/101-200.md#ref-179>) · [Towards best practices of activation patching in language models: Metrics and methods](../references/101-200.md#ref-179)
- [182](<../references/101-200.md#ref-182>) · [Knowledge circuits in pretrained transformers](../references/101-200.md#ref-182)
- [189](<../references/101-200.md#ref-189>) · [Circuit Tracing: Revealing Computational Graphs in Language Models](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>)
- [205](<../references/201-300.md#ref-205>) · [On the biology of a large language model](<https://transformer-circuits.pub/2025/attribution-graphs/biology.html>)
- [206](<../references/201-300.md#ref-206>) · [Analyzing transformers in embedding space](../references/201-300.md#ref-206)
- [207](<../references/201-300.md#ref-207>) · [The singular value decompositions of transformer weight matrices are highly interpretable](../references/201-300.md#ref-207)
- [208](<../references/201-300.md#ref-208>) · [How does GPT-2 compute greater-than?: Interpreting mathematical abilities in a pre-trained language model](../references/201-300.md#ref-208)
- [209](<../references/201-300.md#ref-209>) · [A mechanistic interpretation of arithmetic reasoning in language models using causal mediation analysis](../references/201-300.md#ref-209)
- [210](<../references/201-300.md#ref-210>) · [Sparse crosscoders for cross-layer features and model diffing](<https://transformer-circuits.pub/2024/crosscoders/index.html>)
- [211](<../references/201-300.md#ref-211>) · [Who bridges safety? identifying and targeting cross-lingual shared safety pathways](<https://arxiv.org/abs/2608.09095>)
- [212](<../references/201-300.md#ref-212>) · [Mechanistic data attribution: Tracing the training origins of interpretable LLM units](<https://arxiv.org/abs/2601.21996>)
- [213](<../references/201-300.md#ref-213>) · [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/201-300.md#ref-213)
- [214](<../references/201-300.md#ref-214>) · [Verbalizable representations form a global workspace in language models](<https://arxiv.org/abs/2607.15495>)
- [215](<../references/201-300.md#ref-215>) · [Causal mediation analysis for interpreting neural NLP: The case of gender bias](<https://arxiv.org/abs/2004.12265>)
- [216](<../references/201-300.md#ref-216>) · [Reading between the dots: Decoding hidden computation across filler tokens](<https://arxiv.org/abs/2607.03502>)

</details>

<a id="fig5"></a>

### Figure 5 · Concepts in representations

<details>
<summary>References cited here (8)</summary>

- [003](<../references/001-100.md#ref-003>) · [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>)
- [027](<../references/001-100.md#ref-027>) · [Challenges with unsupervised LLM knowledge discovery](<https://arxiv.org/abs/2312.10029>)
- [048](<../references/001-100.md#ref-048>) · [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>)
- [062](<../references/001-100.md#ref-062>) · [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>)
- [063](<../references/001-100.md#ref-063>) · [Interpretability beyond feature attribution: Quantitative testing with concept activation vectors (TCAV)](../references/001-100.md#ref-063)
- [150](<../references/101-200.md#ref-150>) · [Emergent linear representations in world models of self-supervised sequence models](<https://aclanthology.org/2023.blackboxnlp-1.2/>)
- [177](<../references/101-200.md#ref-177>) · [Towards monosemanticity: Decomposing language models with dictionary learning](../references/101-200.md#ref-177)
- [194](<../references/101-200.md#ref-194>) · [Interpreting GPT: The logit lens](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>)

</details>

<a id="fig6"></a>

### Figure 6 · Causal tracing of factual recall

<details>
<summary>References cited here (1)</summary>

- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)

</details>

---

[← Foundations and organization](02-foundations.md) · [Elicitation and control →](04-elicitation.md)
