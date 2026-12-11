[Overview](../README.md) · [References](../references/README.md)　|　**English** · [简体中文](03-discovery.zh-CN.md)

# 3. Discovery and Validation of Latent Knowledge

A probe can recover something a model fails to say. Whether the same information helps produce the model’s answer is a second, experimentally testable claim. Follow the chapter from changes in behavior to candidate representations, computational paths, and tests of causal influence.

## Sections

- [3.1 · Comparing Behavior across Access Conditions](#sec-3-1)
- [3.2 · Probing Representations for Encoded Concepts](#sec-3-2)
- [3.3 · Interpreting the Functions of Parameters and Components](#sec-3-3)
- [3.4 · Tracing Information Flow across Layers](#sec-3-4)
- [3.5 · Testing Causal Roles and Explanatory Faithfulness](#sec-3-5)

## Selected studies

**[Designing and Interpreting Probes with Control Tasks](<https://aclanthology.org/D19-1275/>)** · [§3.2](#sec-3-2)  
A probe that learns random labels for word types can score highly without recovering the linguistic property of interest. A matched control exposes this capacity.

**[Emergent World Representations: Exploring a Sequence Model Trained on a Synthetic Task](<https://arxiv.org/abs/2210.13382>)** · [§3.5](#sec-3-5)  
Changing an internal board representation shifts next-move predictions toward moves legal on the altered Othello board. Game rules supply an independent prediction for the intervention.

<a id="sec-3"></a>

## Chapter opening

<details>
<summary>Cited sources (6)</summary>

- [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>) · [Citation](../references/a-d.md#geiger2025causal)
- [Dissecting recall of factual associations in auto-regressive language models](../references/a-d.md#geva2023dissecting)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>) · [Citation](../references/i-m.md#elazar2021consistency)
- [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>) · [Citation](../references/s-z.md#conmy2023towards)
- [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>) · [Citation](../references/s-z.md#alain2016understanding)

</details>

<a id="sec-3-1"></a>

## 3.1 · Comparing Behavior across Access Conditions

If rephrasing a question changes the answer, did the two prompts give equally informative clues?

<details>
<summary>Cited sources (24)</summary>

- [Beneath the surface of consistency: Exploring cross-lingual knowledge representation sharing in LLMs](../references/a-d.md#ifergan2025beneath)
- [Bert: Pre-training of deep bidirectional transformers for language understanding](../references/a-d.md#devlin2019bert)
- [Chain-of-thought prompting elicits reasoning in large language models](../references/a-d.md#wei2022chain)
- [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>) · [Citation](../references/a-d.md#shi2026correct)
- [Does understanding inform generation in unified multimodal models? from analysis to path forward](../references/a-d.md#niu2026does)
- [Evaluating and steering modality preferences in multi-modal LLMs](<https://proceedings.mlr.press/v306/zhang26ed.html>) · [Citation](../references/e-h.md#chen2025modality)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [How do different types of filler tokens affect LLM reasoning?](<https://github.com/andreach3n/filler-token-facts>) · [Citation](../references/e-h.md#wuchen2026filler)
- [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>) · [Citation](../references/e-h.md#fierro2024multilingual)
- [Knowledge boundary of large language models: A survey](<https://aclanthology.org/2025.acl-long.256/>) · [Citation](../references/i-m.md#li2025knowledge)
- [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>) · [Citation](../references/i-m.md#petroni2019language)
- [Language representation projection: Can we transfer factual knowledge across languages in multilingual language models?](../references/i-m.md#xu2023language)
- [Large language models are zero-shot reasoners](../references/i-m.md#kojima2022large)
- [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/i-m.md#orgad2025llms)
- [MC-MKE: A fine-grained multimodal knowledge editing benchmark emphasizing modality consistency](../references/i-m.md#zhang2025mc)
- [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>) · [Citation](../references/i-m.md#elazar2021consistency)
- [Navigate through enigmatic labyrinth a survey of chain of thought reasoning: Advances, frontiers and future](../references/n-r.md#chu2024navigate)
- [Not all LLM reasoning is visible in the chain-of-thought](<https://arxiv.org/abs/2607.22925>) · [Citation](../references/n-r.md#baherwani2026invisible)
- [Pre-train, prompt, and predict: A systematic survey of prompting methods in natural language processing](../references/n-r.md#liu2023pre)
- [Reading between the dots: Decoding hidden computation across filler tokens](<https://arxiv.org/abs/2607.03502>) · [Citation](../references/n-r.md#brauer2026reading)
- [RS-Reasoning: Mitigating overthinking in remote sensing image understanding via concise reasoning-then-answering](../references/n-r.md#xu2026rs)
- [Scaling LLM test-time compute optimally can be more effective than scaling parameters for reasoning](../references/s-z.md#snell2025compute)
- [Simple factuality probes detect hallucinations in long-form natural language generation](<https://aclanthology.org/2025.findings-emnlp.880/>) · [Citation](../references/s-z.md#han2025simple)
- [The internal state of an LLM knows when it’s lying](../references/s-z.md#azaria2023internal)

</details>

<a id="sec-3-2"></a>

## 3.2 · Probing Representations for Encoded Concepts

Can a probe recover the city itself on unseen examples, or only detect that the model named the wrong city?

<details>
<summary>Cited sources (37)</summary>

- [Activation oracles: Training and evaluating LLMs as general-purpose activation explainers](<https://arxiv.org/abs/2512.15674>) · [Citation](../references/a-d.md#karvonen2026oracle)
- [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/a-d.md#elazar2021amnesic)
- [Analyzing transformers in embedding space](../references/a-d.md#dar2023analyzing)
- [AxBench: Steering LLMs? even simple baselines outperform sparse autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>) · [Citation](../references/a-d.md#wu2025axbench)
- [BERT rediscovers the classical NLP pipeline](../references/a-d.md#tenney2019bert)
- [Challenges with unsupervised LLM knowledge discovery](<https://arxiv.org/abs/2312.10029>) · [Citation](../references/a-d.md#farquhar2023challenges)
- [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>) · [Citation](../references/a-d.md#liao2026decodable)
- [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>) · [Citation](../references/a-d.md#hewitt2019designing)
- [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>) · [Citation](../references/a-d.md#burns2022discovering)
- [Do sparse autoencoders identify reasoning features in language models?](<https://arxiv.org/abs/2601.05679>) · [Citation](../references/a-d.md#ma2026saereason)
- [Domain adaptation with pre-trained transformers for query-focused abstractive text summarization](../references/a-d.md#laskar2022domain)
- [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>) · [Citation](../references/e-h.md#mallen2023eliciting)
- [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>) · [Citation](../references/e-h.md#belrose2023eliciting)
- [Finding neurons in a haystack: Case studies with sparse probing](<https://openreview.net/forum?id=JYs1R9IMJr>) · [Citation](../references/e-h.md#gurnee2023finding)
- [Gemma 2: Improving open language models at a practical size](<https://arxiv.org/abs/2408.00118>) · [Citation](../references/e-h.md#team2024gemma)
- [Gemma Scope: Open sparse autoencoders everywhere all at once on Gemma 2](../references/e-h.md#lieberum2024gemma)
- [Information-theoretic probing for linguistic structure](../references/i-m.md#pimentel2020information)
- [Information-theoretic probing with minimum description length](<https://aclanthology.org/2020.emnlp-main.14/>) · [Citation](../references/i-m.md#voita2020information)
- [Interpretability beyond feature attribution: Quantitative testing with concept activation vectors (TCAV)](../references/i-m.md#kim2018tcav)
- [Interpreting GPT: The logit lens](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>) · [Citation](../references/i-m.md#nostalgebraist2020logitlens)
- [Language models represent space and time](<https://arxiv.org/abs/2310.02207>) · [Citation](../references/i-m.md#gurnee2024language)
- [Linearity of relation decoding in transformer language models](../references/i-m.md#hernandez2024linearity)
- [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/i-m.md#orgad2025llms)
- [Network dissection: Quantifying interpretability of deep visual representations](../references/n-r.md#bau2017dissection)
- [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>) · [Citation](../references/n-r.md#ghandeharioun2024patchscopes)
- [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/n-r.md#ravichander2021probing)
- [Scaling monosemanticity: Extracting interpretable features from Claude 3 Sonnet](<https://arxiv.org/abs/2605.29358>) · [Citation](../references/s-z.md#templeton2026scaling)
- [Simple factuality probes detect hallucinations in long-form natural language generation](<https://aclanthology.org/2025.findings-emnlp.880/>) · [Citation](../references/s-z.md#han2025simple)
- [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [Citation](../references/s-z.md#huben2024sparse)
- [The geometry of truth: Emergent linear structure in large language model representations of true/false datasets](<https://arxiv.org/abs/2310.06824>) · [Citation](../references/s-z.md#marks2023geometry)
- [The internal state of an LLM knows when it’s lying](../references/s-z.md#azaria2023internal)
- [The linear representation hypothesis and the geometry of large language models](<https://arxiv.org/abs/2311.03658>) · [Citation](../references/s-z.md#park2023linear)
- [The truth lies somewhere in the middle (of the generated tokens)](<https://arxiv.org/abs/2605.09969>) · [Citation](../references/s-z.md#lksurvey1x20)
- [Toy models of superposition](<https://arxiv.org/abs/2209.10652>) · [Citation](../references/s-z.md#elhage2022toy)
- [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>) · [Citation](../references/s-z.md#alain2016understanding)
- [What do your logits know? (the answer may surprise you!)](<https://arxiv.org/abs/2604.09885>) · [Citation](../references/s-z.md#lksurvey1x6)
- [What you can cram into a single $&!#* vector: Probing sentence embeddings for linguistic properties](<https://aclanthology.org/P18-1198/>) · [Citation](../references/s-z.md#conneau2018cramsinglevectorprobing)

</details>

<a id="sec-3-3"></a>

## 3.3 · Interpreting the Functions of Parameters and Components

Does a component favor one factual association or raise the scores of many related answers?

<details>
<summary>Cited sources (27)</summary>

- [A mathematical framework for transformer circuits](../references/a-d.md#elhage2021mathematical)
- [Analyzing transformers in embedding space](../references/a-d.md#dar2023analyzing)
- [Axiomatic attribution for deep networks](../references/a-d.md#sundararajan2017axiomatic)
- [Causal mediation analysis for interpreting neural NLP: The case of gender bias](<https://arxiv.org/abs/2004.12265>) · [Citation](../references/a-d.md#vig2020causal)
- [Characterizing mechanisms for factual recall in language models](../references/a-d.md#yu2023factualrecall)
- [Dissecting recall of factual associations in auto-regressive language models](../references/a-d.md#geva2023dissecting)
- [Does localization inform editing? surprising differences in causality-based localization vs. knowledge editing in language models](../references/a-d.md#hase2023does)
- [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>) · [Citation](../references/a-d.md#cui2026dv)
- [Editing factual knowledge in language models](../references/e-h.md#de2021editing)
- [Fast model editing at scale](<https://arxiv.org/abs/2110.11309>) · [Citation](../references/e-h.md#mitchell2021fast)
- [Finding skill neurons in pre-trained transformer-based language models](../references/e-h.md#wang2022finding)
- [Gpt-j-6b: A 6 billion parameter autoregressive language model](<https://github.com/kingoflolz/mesh-transformer-jax>) · [Citation](../references/e-h.md#wang2022gpt)
- [H-Neurons: On the existence, impact, and origin of hallucination-associated neurons in LLMs](<https://arxiv.org/abs/2512.01797>) · [Citation](../references/e-h.md#gao2025h)
- [In-context learning and induction heads](<https://arxiv.org/abs/2209.11895>) · [Citation](../references/i-m.md#olsson2022context)
- [Knowledge neurons in pretrained transformers](<https://aclanthology.org/2022.acl-long.581/>) · [Citation](../references/i-m.md#dai2022knowledge)
- [Label words are anchors: An information flow perspective for understanding in-context learning](../references/i-m.md#wang2023label)
- [Language-specific neurons: The key to multilingual capabilities in large language models](../references/i-m.md#tang2024language)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>) · [Citation](../references/i-m.md#meng2022mass)
- [On relation-specific neurons in large language models](../references/n-r.md#liu2025relation)
- [RAVEL: Evaluating interpretability methods on disentangling language model representations](../references/n-r.md#huang-etal-2024-ravel)
- [Returning to the Neuron Basis for Interpretability, Part 1: Answering Three Objections](<https://alignment.anthropic.com/2026/neuron-basis-theory/>) · [Citation](../references/n-r.md#shone2026neuron)
- [The llama 3 herd of models](<https://arxiv.org/abs/2407.21783>) · [Citation](../references/s-z.md#grattafiori2024llama)
- [The singular value decompositions of transformer weight matrices are highly interpretable](../references/s-z.md#millidge2022singular)
- [Towards identification and intervention of safety-critical parameters in large language models](../references/s-z.md#qi2026towards)
- [Towards understanding safety alignment: A mechanistic perspective from safety neurons](../references/s-z.md#chen2026towards)
- [Transformer feed-forward layers are key-value memories](<https://aclanthology.org/2021.emnlp-main.446/>) · [Citation](../references/s-z.md#geva2021transformer)

</details>

<a id="sec-3-4"></a>

## 3.4 · Tracing Information Flow across Layers

Through which sequence of layers does a signal reach the output, and can another path carry it?

<details>
<summary>Cited sources (32)</summary>

- [A mathematical framework for transformer circuits](../references/a-d.md#elhage2021mathematical)
- [A mechanistic interpretation of arithmetic reasoning in language models using causal mediation analysis](../references/a-d.md#stolfo2023mechanistic)
- [All languages matter: On the multilingual safety of LLMs](../references/a-d.md#wang2024all)
- [Attribution patching outperforms automated circuit discovery](../references/a-d.md#syed2024attribution)
- [Beneath the surface of consistency: Exploring cross-lingual knowledge representation sharing in LLMs](../references/a-d.md#ifergan2025beneath)
- [Circuit component reuse across tasks in transformer language models](../references/a-d.md#merullo2024circuit)
- [Circuit Tracing: Revealing Computational Graphs in Language Models](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>) · [Citation](../references/a-d.md#ameisen2025tracing)
- [Disentangling mathematical reasoning in LLMs: A methodological investigation of internal mechanisms](../references/a-d.md#baeumel2025disentangling)
- [Dissecting recall of factual associations in auto-regressive language models](../references/a-d.md#geva2023dissecting)
- [Do Llamas work in English? on the latent language of multilingual transformers](../references/a-d.md#wendler2024llamas)
- [Explorations of self-repair in language models](<https://arxiv.org/abs/2402.15390>) · [Citation](../references/e-h.md#rushing2024explorations)
- [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>) · [Citation](../references/e-h.md#geiger2024das)
- [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>) · [Citation](../references/e-h.md#fierro2024multilingual)
- [How does GPT-2 compute greater-than?: Interpreting mathematical abilities in a pre-trained language model](../references/e-h.md#hanna2023does)
- [Interpretability in the wild: a circuit for indirect object identification in GPT-2 small](<https://arxiv.org/abs/2211.00593>) · [Citation](../references/i-m.md#wang2022interpretability)
- [Knowledge circuits in pretrained transformers](../references/i-m.md#yao2024knowledgecircuits)
- [Language models are unsupervised multitask learners](../references/i-m.md#radford2019language)
- [MIB: A mechanistic interpretability benchmark](<https://proceedings.mlr.press/v267/mueller25a.html>) · [Citation](../references/i-m.md#mueller2025mib)
- [No single neuron of failure: Distributed safety alignment against white-box attacks](<https://arxiv.org/abs/2608.01414>) · [Citation](../references/n-r.md#xie2026no)
- [On the biology of a large language model](<https://transformer-circuits.pub/2025/attribution-graphs/biology.html>) · [Citation](../references/n-r.md#lindsey2025biology)
- [Reasoning circuits in language models: A mechanistic interpretation of syllogistic inference](../references/n-r.md#kim2025reasoning)
- [Separating tongue from thought: Activation patching reveals language-agnostic concept representations in transformers](../references/s-z.md#dumas2025separating)
- [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [Citation](../references/s-z.md#huben2024sparse)
- [Sparse crosscoders for cross-layer features and model diffing](<https://transformer-circuits.pub/2024/crosscoders/index.html>) · [Citation](../references/s-z.md#lindsey2024crosscoders)
- [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [Citation](../references/s-z.md#marks2025sparse)
- [The hydra effect: Emergent self-repair in language model computations](<https://arxiv.org/abs/2307.15771>) · [Citation](../references/s-z.md#mcgrath2023hydra)
- [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>) · [Citation](../references/s-z.md#conmy2023towards)
- [Towards interpretable sequence continuation: Analyzing shared circuits in large language models](../references/s-z.md#lan2024towards)
- [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>) · [Citation](../references/s-z.md#shi2026tracerouter)
- [Transcoders find interpretable LLM feature circuits](../references/s-z.md#dunefsky2024transcoders)
- [Who bridges safety? identifying and targeting cross-lingual shared safety pathways](<https://arxiv.org/abs/2608.09095>) · [Citation](../references/s-z.md#miao2026bridges)
- [Who transfers safety? identifying and targeting cross-lingual shared safety neurons](<https://arxiv.org/abs/2602.01283>) · [Citation](../references/s-z.md#zhang2026transfers)

</details>

<a id="sec-3-5"></a>

## 3.5 · Testing Causal Roles and Explanatory Faithfulness

Does the proposed mechanism predict what happens when an internal state is removed, restored, or replaced on new cases?

<details>
<summary>Cited sources (30)</summary>

- [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/a-d.md#elazar2021amnesic)
- [Analysing the safety pitfalls of steering vectors](../references/a-d.md#li2026analysing)
- [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>) · [Citation](../references/a-d.md#geiger2025causal)
- [Causal inference in statistics: An overview](<https://doi.org/10.1214/09-ss057>) · [Citation](../references/a-d.md#pearl2009causal)
- [Causal mediation analysis for interpreting neural NLP: The case of gender bias](<https://arxiv.org/abs/2004.12265>) · [Citation](../references/a-d.md#vig2020causal)
- [Circuit Tracing: Revealing Computational Graphs in Language Models](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>) · [Citation](../references/a-d.md#ameisen2025tracing)
- [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>) · [Citation](../references/a-d.md#shi2026correct)
- [Does localization inform editing? surprising differences in causality-based localization vs. knowledge editing in language models](../references/a-d.md#hase2023does)
- [Editing factual knowledge in language models](../references/e-h.md#de2021editing)
- [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>) · [Citation](../references/e-h.md#li2022emergent)
- [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>) · [Citation](../references/e-h.md#geiger2024das)
- [Hypothesis testing the circuit hypothesis in llms](../references/e-h.md#shi2024hypothesis)
- [Inference-time intervention: Eliciting truthful answers from a language model](../references/i-m.md#li2023inference)
- [Interpretability in the wild: a circuit for indirect object identification in GPT-2 small](<https://arxiv.org/abs/2211.00593>) · [Citation](../references/i-m.md#wang2022interpretability)
- [Is this the subspace you are looking for? an interpretability illusion for subspace activation patching](../references/i-m.md#makelov2024subspace)
- [Language models don’t always say what they think: Unfaithful explanations in chain-of-thought prompting](../references/i-m.md#turpin2023language)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [Making things happen: A theory of causal explanation](../references/i-m.md#woodward2003making)
- [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>) · [Citation](../references/i-m.md#meng2022mass)
- [On the biology of a large language model](<https://transformer-circuits.pub/2025/attribution-graphs/biology.html>) · [Citation](../references/n-r.md#lindsey2025biology)
- [RAVEL: Evaluating interpretability methods on disentangling language model representations](../references/n-r.md#huang-etal-2024-ravel)
- [Refusal in language models is mediated by a single direction](../references/n-r.md#arditi2024refusal)
- [Separating tongue from thought: Activation patching reveals language-agnostic concept representations in transformers](../references/s-z.md#dumas2025separating)
- [Steering language models with activation engineering](<https://arxiv.org/abs/2308.10248>) · [Citation](../references/s-z.md#turner2023steering)
- [Steering Llama 2 via contrastive activation addition](../references/s-z.md#rimsky2024steering)
- [Steering off course: Reliability challenges in steering language models](../references/s-z.md#da2025steering)
- [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>) · [Citation](../references/s-z.md#conmy2023towards)
- [Towards best practices of activation patching in language models: Metrics and methods](../references/s-z.md#zhang2024patching)
- [Transformer circuit evaluation metrics are not robust](../references/s-z.md#miller2024transformer)
- [Verbalizable representations form a global workspace in language models](<https://arxiv.org/abs/2607.15495>) · [Citation](../references/s-z.md#gurnee2026verbalizable)

</details>

## Figures and tables in the survey

<a id="fig4"></a>

### Figure 4 · Discovery and validation

<details>
<summary>Cited sources (4)</summary>

- [Attribution patching outperforms automated circuit discovery](../references/a-d.md#syed2024attribution)
- [Circuit Tracing: Revealing Computational Graphs in Language Models](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>) · [Citation](../references/a-d.md#ameisen2025tracing)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>) · [Citation](../references/s-z.md#alain2016understanding)

</details>

<a id="table4"></a>

### Table 4 · Behavioral and representational tests

<details>
<summary>Cited sources (36)</summary>

- [Activation oracles: Training and evaluating LLMs as general-purpose activation explainers](<https://arxiv.org/abs/2512.15674>) · [Citation](../references/a-d.md#karvonen2026oracle)
- [All languages matter: On the multilingual safety of LLMs](../references/a-d.md#wang2024all)
- [AxBench: Steering LLMs? even simple baselines outperform sparse autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>) · [Citation](../references/a-d.md#wu2025axbench)
- [BERT rediscovers the classical NLP pipeline](../references/a-d.md#tenney2019bert)
- [Chain-of-thought prompting elicits reasoning in large language models](../references/a-d.md#wei2022chain)
- [Challenges with unsupervised LLM knowledge discovery](<https://arxiv.org/abs/2312.10029>) · [Citation](../references/a-d.md#farquhar2023challenges)
- [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>) · [Citation](../references/a-d.md#liao2026decodable)
- [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>) · [Citation](../references/a-d.md#hewitt2019designing)
- [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>) · [Citation](../references/a-d.md#burns2022discovering)
- [Do sparse autoencoders identify reasoning features in language models?](<https://arxiv.org/abs/2601.05679>) · [Citation](../references/a-d.md#ma2026saereason)
- [Does understanding inform generation in unified multimodal models? from analysis to path forward](../references/a-d.md#niu2026does)
- [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>) · [Citation](../references/e-h.md#mallen2023eliciting)
- [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>) · [Citation](../references/e-h.md#belrose2023eliciting)
- [Finding neurons in a haystack: Case studies with sparse probing](<https://openreview.net/forum?id=JYs1R9IMJr>) · [Citation](../references/e-h.md#gurnee2023finding)
- [Gemma Scope: Open sparse autoencoders everywhere all at once on Gemma 2](../references/e-h.md#lieberum2024gemma)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>) · [Citation](../references/e-h.md#fierro2024multilingual)
- [Information-theoretic probing with minimum description length](<https://aclanthology.org/2020.emnlp-main.14/>) · [Citation](../references/i-m.md#voita2020information)
- [Interpretability beyond feature attribution: Quantitative testing with concept activation vectors (TCAV)](../references/i-m.md#kim2018tcav)
- [Interpreting GPT: The logit lens](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>) · [Citation](../references/i-m.md#nostalgebraist2020logitlens)
- [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>) · [Citation](../references/i-m.md#petroni2019language)
- [Language models don’t always say what they think: Unfaithful explanations in chain-of-thought prompting](../references/i-m.md#turpin2023language)
- [Language models represent space and time](<https://arxiv.org/abs/2310.02207>) · [Citation](../references/i-m.md#gurnee2024language)
- [Large language models are zero-shot reasoners](../references/i-m.md#kojima2022large)
- [Linearity of relation decoding in transformer language models](../references/i-m.md#hernandez2024linearity)
- [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/i-m.md#orgad2025llms)
- [Network dissection: Quantifying interpretability of deep visual representations](../references/n-r.md#bau2017dissection)
- [Not all LLM reasoning is visible in the chain-of-thought](<https://arxiv.org/abs/2607.22925>) · [Citation](../references/n-r.md#baherwani2026invisible)
- [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>) · [Citation](../references/n-r.md#ghandeharioun2024patchscopes)
- [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [Citation](../references/s-z.md#huben2024sparse)
- [The geometry of truth: Emergent linear structure in large language model representations of true/false datasets](<https://arxiv.org/abs/2310.06824>) · [Citation](../references/s-z.md#marks2023geometry)
- [The internal state of an LLM knows when it’s lying](../references/s-z.md#azaria2023internal)
- [The linear representation hypothesis and the geometry of large language models](<https://arxiv.org/abs/2311.03658>) · [Citation](../references/s-z.md#park2023linear)
- [The truth lies somewhere in the middle (of the generated tokens)](<https://arxiv.org/abs/2605.09969>) · [Citation](../references/s-z.md#lksurvey1x20)
- [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>) · [Citation](../references/s-z.md#alain2016understanding)
- [What do your logits know? (the answer may surprise you!)](<https://arxiv.org/abs/2604.09885>) · [Citation](../references/s-z.md#lksurvey1x6)

</details>

<a id="table5"></a>

### Table 5 · Component and circuit tests

<details>
<summary>Cited sources (35)</summary>

- [A mechanistic interpretation of arithmetic reasoning in language models using causal mediation analysis](../references/a-d.md#stolfo2023mechanistic)
- [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/a-d.md#elazar2021amnesic)
- [Analyzing transformers in embedding space](../references/a-d.md#dar2023analyzing)
- [Attribution patching outperforms automated circuit discovery](../references/a-d.md#syed2024attribution)
- [Causal mediation analysis for interpreting neural NLP: The case of gender bias](<https://arxiv.org/abs/2004.12265>) · [Citation](../references/a-d.md#vig2020causal)
- [Circuit Tracing: Revealing Computational Graphs in Language Models](<https://transformer-circuits.pub/2025/attribution-graphs/methods.html>) · [Citation](../references/a-d.md#ameisen2025tracing)
- [Dissecting recall of factual associations in auto-regressive language models](../references/a-d.md#geva2023dissecting)
- [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>) · [Citation](../references/a-d.md#shi2026correct)
- [Does localization inform editing? surprising differences in causality-based localization vs. knowledge editing in language models](../references/a-d.md#hase2023does)
- [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>) · [Citation](../references/a-d.md#cui2026dv)
- [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>) · [Citation](../references/e-h.md#li2022emergent)
- [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>) · [Citation](../references/e-h.md#geiger2024das)
- [How does GPT-2 compute greater-than?: Interpreting mathematical abilities in a pre-trained language model](../references/e-h.md#hanna2023does)
- [In-context learning and induction heads](<https://arxiv.org/abs/2209.11895>) · [Citation](../references/i-m.md#olsson2022context)
- [Inference-time intervention: Eliciting truthful answers from a language model](../references/i-m.md#li2023inference)
- [Interpretability in the wild: a circuit for indirect object identification in GPT-2 small](<https://arxiv.org/abs/2211.00593>) · [Citation](../references/i-m.md#wang2022interpretability)
- [Is this the subspace you are looking for? an interpretability illusion for subspace activation patching](../references/i-m.md#makelov2024subspace)
- [Knowledge circuits in pretrained transformers](../references/i-m.md#yao2024knowledgecircuits)
- [Knowledge neurons in pretrained transformers](<https://aclanthology.org/2022.acl-long.581/>) · [Citation](../references/i-m.md#dai2022knowledge)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [Mechanistic data attribution: Tracing the training origins of interpretable LLM units](<https://arxiv.org/abs/2601.21996>) · [Citation](../references/i-m.md#lksurvey1x23)
- [On the biology of a large language model](<https://transformer-circuits.pub/2025/attribution-graphs/biology.html>) · [Citation](../references/n-r.md#lindsey2025biology)
- [RAVEL: Evaluating interpretability methods on disentangling language model representations](../references/n-r.md#huang-etal-2024-ravel)
- [Reading between the dots: Decoding hidden computation across filler tokens](<https://arxiv.org/abs/2607.03502>) · [Citation](../references/n-r.md#brauer2026reading)
- [Refusal in language models is mediated by a single direction](../references/n-r.md#arditi2024refusal)
- [Sparse crosscoders for cross-layer features and model diffing](<https://transformer-circuits.pub/2024/crosscoders/index.html>) · [Citation](../references/s-z.md#lindsey2024crosscoders)
- [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [Citation](../references/s-z.md#marks2025sparse)
- [The singular value decompositions of transformer weight matrices are highly interpretable](../references/s-z.md#millidge2022singular)
- [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>) · [Citation](../references/s-z.md#conmy2023towards)
- [Towards best practices of activation patching in language models: Metrics and methods](../references/s-z.md#zhang2024patching)
- [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>) · [Citation](../references/s-z.md#shi2026tracerouter)
- [Transcoders find interpretable LLM feature circuits](../references/s-z.md#dunefsky2024transcoders)
- [Transformer feed-forward layers are key-value memories](<https://aclanthology.org/2021.emnlp-main.446/>) · [Citation](../references/s-z.md#geva2021transformer)
- [Verbalizable representations form a global workspace in language models](<https://arxiv.org/abs/2607.15495>) · [Citation](../references/s-z.md#gurnee2026verbalizable)
- [Who bridges safety? identifying and targeting cross-lingual shared safety pathways](<https://arxiv.org/abs/2608.09095>) · [Citation](../references/s-z.md#miao2026bridges)

</details>

<a id="fig5"></a>

### Figure 5 · Concepts in representations

<details>
<summary>Cited sources (8)</summary>

- [Challenges with unsupervised LLM knowledge discovery](<https://arxiv.org/abs/2312.10029>) · [Citation](../references/a-d.md#farquhar2023challenges)
- [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>) · [Citation](../references/a-d.md#burns2022discovering)
- [Emergent linear representations in world models of self-supervised sequence models](<https://aclanthology.org/2023.blackboxnlp-1.2/>) · [Citation](../references/e-h.md#nanda-etal-2023-emergent)
- [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>) · [Citation](../references/e-h.md#li2022emergent)
- [Interpretability beyond feature attribution: Quantitative testing with concept activation vectors (TCAV)](../references/i-m.md#kim2018tcav)
- [Interpreting GPT: The logit lens](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>) · [Citation](../references/i-m.md#nostalgebraist2020logitlens)
- [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>) · [Citation](../references/n-r.md#ghandeharioun2024patchscopes)
- [Towards monosemanticity: Decomposing language models with dictionary learning](../references/s-z.md#bricken2023towards)

</details>

<a id="fig6"></a>

### Figure 6 · Causal tracing of factual recall

<details>
<summary>Cited sources (1)</summary>

- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)

</details>

---

[← Foundations and organization](02-foundations.md) · [Elicitation and control →](04-elicitation.md)
