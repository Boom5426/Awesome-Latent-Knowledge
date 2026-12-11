[Overview](../README.md) · [References](../references/README.md)　|　**English** · [简体中文](02-foundations.zh-CN.md)

# 2. Foundations and Organization of Latent Knowledge

A fact can be easy to state yet difficult for a particular model to retrieve. A skill can be hard to describe yet visible in action. This chapter defines the task and access conditions first, then asks how learning arose, what it contains, and where it might be carried.

[Nine experiments and what they establish](evidence.md)

## Sections

- [2.1 · Defining Latent Knowledge and Its Access Conditions](#sec-2-1)
- [2.2 · Distinguishing Latent Knowledge from Related Concepts](#sec-2-2)
- [2.3 · Tracing Knowledge Formation and Evolution](#sec-2-3)
- [2.4 · Classifying Knowledge by Content](#sec-2-4)
- [2.5 · Characterizing Knowledge Carriers and Their Organization](#sec-2-5)
- [2.6 · Comparing Studies across Four Analytical Dimensions](#sec-2-6)

## Selected studies

**[How Can We Know What Language Models Know?](<https://aclanthology.org/2020.tacl-1.28/>)** · [§2.1](#sec-2-1)  
Different prompts recover different facts from the same frozen model. Compare the clues each prompt supplies before attributing a gain to easier recall.

**[Distilling the Knowledge in a Neural Network](<https://arxiv.org/abs/1503.02531>)** · [§2.2](#sec-2-2)  
A teacher’s soft predictions reveal which alternative classes it considers similar. This is the specific meaning of dark knowledge in distillation.

**[Latent Action Pretraining from Videos](<https://arxiv.org/abs/2410.11758>)** · [§2.4](#sec-2-4)  
Unlabeled video supplies patterns of state change. Labeled robot demonstrations then ground the learned codes in actions the robot can execute.

<a id="sec-2"></a>

## Chapter opening

<details>
<summary>Cited sources (2)</summary>

- [Knowledge boundary of large language models: A survey](<https://aclanthology.org/2025.acl-long.256/>) · [Citation](../references/i-m.md#li2025knowledge)
- [Learning versus performance: An integrative review](<https://doi.org/10.1177/1745691615569000>) · [Citation](../references/i-m.md#soderstrom2015learning)

</details>

<a id="sec-2-1"></a>

## 2.1 · Defining Latent Knowledge and Its Access Conditions

Under which access condition does the model express something it had already learned?

<details>
<summary>Cited sources (19)</summary>

- [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>) · [Citation](../references/a-d.md#geiger2025causal)
- [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>) · [Citation](../references/a-d.md#hewitt2019designing)
- [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>) · [Citation](../references/a-d.md#burns2022discovering)
- [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>) · [Citation](../references/e-h.md#mallen2023eliciting)
- [Holistic evaluation of language models](<https://arxiv.org/abs/2211.09110>) · [Citation](../references/e-h.md#liang2022holistic)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [Information-theoretic probing for linguistic structure](../references/i-m.md#pimentel2020information)
- [Information-theoretic probing with minimum description length](<https://aclanthology.org/2020.emnlp-main.14/>) · [Citation](../references/i-m.md#voita2020information)
- [Llama 2: Open foundation and fine-tuned chat models](<https://arxiv.org/abs/2307.09288>) · [Citation](../references/i-m.md#touvron2023llama)
- [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/i-m.md#orgad2025llms)
- [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>) · [Citation](../references/i-m.md#elazar2021consistency)
- [PaLM 2 technical report](<https://arxiv.org/abs/2305.10403>) · [Citation](../references/n-r.md#anil2023palm)
- [Pre-train, prompt, and predict: A systematic survey of prompting methods in natural language processing](../references/n-r.md#liu2023pre)
- [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/n-r.md#ravichander2021probing)
- [Procedural knowledge in pretraining drives reasoning in large language models](../references/n-r.md#ruis2025procedural)
- [Procedures as a representation for data in a computer program for understanding natural language](../references/n-r.md#winograd1970procedures)
- [Scaling LLM test-time compute optimally can be more effective than scaling parameters for reasoning](../references/s-z.md#snell2025compute)
- [The Cambridge handbook of artificial intelligence](../references/s-z.md#frankish2014cambridge)
- [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>) · [Citation](../references/s-z.md#alain2016understanding)

</details>

<a id="sec-2-2"></a>

## 2.2 · Distinguishing Latent Knowledge from Related Concepts

Does the claim concern where knowledge is stored, how it is expressed, or what a student can learn from the output?

<details>
<summary>Cited sources (27)</summary>

- [An Zhishi: Jiqi Renzhi Ruhe Dianfu Shangye he Shehui](../references/a-d.md#wang2019anzhishi)
- [ClearFairy: Capturing creative workflows through decision structuring, in-situ questioning, and rationale inference](../references/a-d.md#lksurveyclear)
- [Deep Blue](../references/a-d.md#campbell2002deep)
- [Dissecting recall of factual associations in auto-regressive language models](../references/a-d.md#geva2023dissecting)
- [Distilling the knowledge in a neural network](<https://arxiv.org/abs/1503.02531>) · [Citation](../references/a-d.md#hinton2015distilling)
- [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>) · [Citation](../references/e-h.md#mallen2023eliciting)
- [Eliciting latent knowledge: How to tell if your eyes deceive you](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>) · [Citation](../references/e-h.md#christiano2021elk)
- [Emergent linear representations in world models of self-supervised sequence models](<https://aclanthology.org/2023.blackboxnlp-1.2/>) · [Citation](../references/e-h.md#nanda-etal-2023-emergent)
- [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>) · [Citation](../references/e-h.md#li2022emergent)
- [GenQuery: Supporting expressive visual search with generative models](../references/e-h.md#lksurveygenquery)
- [Grokked transformers are implicit reasoners: A mechanistic journey to the edge of generalization](<https://arxiv.org/abs/2405.15071>) · [Citation](../references/e-h.md#wang2024grokked)
- [Identifying, capturing, and reusing tacit knowledge in creative domains with generative AI](../references/i-m.md#lksurveyson)
- [Implicit representations of meaning in neural language models](../references/i-m.md#li2021implicit)
- [Knowing how and knowing that: The presidential address](<https://academic.oup.com/aristotelian/article-abstract/46/1/1/1805552>) · [Citation](../references/i-m.md#ryle1946knowing)
- [Knowledge boundary of large language models: A survey](<https://aclanthology.org/2025.acl-long.256/>) · [Citation](../references/i-m.md#li2025knowledge)
- [Language models don’t always say what they think: Unfaithful explanations in chain-of-thought prompting](../references/i-m.md#turpin2023language)
- [Language models transmit behavioural traits through hidden signals in data](../references/i-m.md#cloud2026language)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [Mastering Atari, Go, chess and shogi by planning with a learned model](<https://doi.org/10.1038/s41586-020-03051-4>) · [Citation](../references/i-m.md#schrittwieser2020mastering)
- [Stockfish — open source chess engine](<https://stockfishchess.org/>) · [Citation](../references/s-z.md#stockfish2023)
- [Subliminal learning crosses modalities](<https://arxiv.org/abs/2611.31870>) · [Citation](../references/s-z.md#amjith2026subliminal)
- [The tacit dimension](../references/s-z.md#polanyi1966tacit)
- [The TEA set: Tacit knowledge and scientific networks](<https://doi.org/10.1177/030631277400400203>) · [Citation](../references/s-z.md#collins1974tea)
- [TinyBERT: Distilling BERT for natural language understanding](../references/s-z.md#jiao2020tinybert)
- [Training large language models to reason in a continuous latent space](<https://arxiv.org/abs/2412.06769>) · [Citation](../references/s-z.md#hao2024training)
- [What do large language models know? tacit knowledge as a potential causal-explanatory structure](../references/s-z.md#lksurveytacit)
- [World models](<https://arxiv.org/abs/1803.10122>) · [Citation](../references/s-z.md#ha2018world)

</details>

<a id="sec-2-3"></a>

## 2.3 · Tracing Knowledge Formation and Evolution

When did the information first become available: during pretraining, during later updates, or in the current input?

<details>
<summary>Cited sources (27)</summary>

- [A mechanistic understanding of alignment algorithms: A case study on DPO and toxicity](<https://arxiv.org/abs/2401.01967>) · [Citation](../references/a-d.md#lee2024mechanistic)
- [Adopting a human developmental visual diet yields robust and shape-based AI vision](../references/a-d.md#lksurvey2x11)
- [Chain-of-thought prompting elicits reasoning in large language models](../references/a-d.md#wei2022chain)
- [Direct preference optimization: Your language model is secretly a reward model](../references/a-d.md#rafailov2023direct)
- [Emergent linear representations in world models of self-supervised sequence models](<https://aclanthology.org/2023.blackboxnlp-1.2/>) · [Citation](../references/e-h.md#nanda-etal-2023-emergent)
- [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>) · [Citation](../references/e-h.md#li2022emergent)
- [EviCast: Forecasting retrieval gains through shared response calibration](<https://arxiv.org/abs/2611.02387>) · [Citation](../references/e-h.md#wang2026evicast)
- [Extracting training data from large language models](../references/e-h.md#carlini2021extracting)
- [Finetuned language models are zero-shot learners](<https://arxiv.org/abs/2109.01652>) · [Citation](../references/e-h.md#wei2021finetuned)
- [FreshLLMs: Refreshing large language models with search engine augmentation](../references/e-h.md#vu-etal-2024-freshllms)
- [Introducing ChatGPT](<https://openai.com/index/chatgpt/>) · [Citation](../references/i-m.md#openai2022chatgpt)
- [Label words are anchors: An information flow perspective for understanding in-context learning](../references/i-m.md#wang2023label)
- [Language models are few-shot learners](../references/i-m.md#brown2020language)
- [Learning transferable visual models from natural language supervision](<https://arxiv.org/abs/2103.00020>) · [Citation](../references/i-m.md#radford2021learning)
- [LLMs encode harmfulness and refusal separately](../references/i-m.md#zhao2025harmrefusal)
- [LoRA learns less and forgets less](<https://arxiv.org/abs/2405.09673>) · [Citation](../references/i-m.md#biderman2024lora)
- [LoRA: Low-rank adaptation of large language models](<https://arxiv.org/abs/2106.09685>) · [Citation](../references/i-m.md#hu2021lora)
- [Procedural knowledge in pretraining drives reasoning in large language models](../references/n-r.md#ruis2025procedural)
- [Refusal in language models is mediated by a single direction](../references/n-r.md#arditi2024refusal)
- [Scalable extraction of training data from (production) language models](<https://arxiv.org/abs/2311.17035>) · [Citation](../references/s-z.md#nasr2023scalable)
- [Scaling LLM test-time compute optimally can be more effective than scaling parameters for reasoning](../references/s-z.md#snell2025compute)
- [TIES-Merging: Resolving interference when merging models](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>) · [Citation](../references/s-z.md#yadav2023ties)
- [TOFU: A task of fictitious unlearning for LLMs](<https://arxiv.org/abs/2401.06121>) · [Citation](../references/s-z.md#maini2024tofu)
- [Training language models to follow instructions with human feedback](../references/s-z.md#ouyang2022training)
- [Unlearning isn’t deletion: Investigating reversibility of machine unlearning in LLMs](<https://arxiv.org/abs/2505.16831>) · [Citation](../references/s-z.md#xu2025unlearning)
- [Unveiling and addressing pseudo forgetting in large language models](../references/s-z.md#sun2025unveiling)
- [What do language models learn and when? the implicit curriculum hypothesis](<https://arxiv.org/abs/2604.08510>) · [Citation](../references/s-z.md#lksurvey1x2)

</details>

<a id="sec-2-4"></a>

## 2.4 · Classifying Knowledge by Content

Can the model identify who owns a game piece, and can it apply the rule that changes ownership on the next move?

<details>
<summary>Cited sources (20)</summary>

- [A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play](../references/a-d.md#silver2018general)
- [Beyond surface statistics: Scene representations in a latent diffusion model](<https://arxiv.org/abs/2306.05720>) · [Citation](../references/a-d.md#chen2023beyond)
- [Constitutional AI: Harmlessness from AI feedback](<https://arxiv.org/abs/2212.08073>) · [Citation](../references/a-d.md#bai2022constitutional)
- [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>) · [Citation](../references/a-d.md#liao2026decodable)
- [Emergent linear representations in world models of self-supervised sequence models](<https://aclanthology.org/2023.blackboxnlp-1.2/>) · [Citation](../references/e-h.md#nanda-etal-2023-emergent)
- [Function vectors in large language models](<https://arxiv.org/abs/2310.15213>) · [Citation](../references/e-h.md#todd2024function)
- [Highly accurate protein structure prediction with AlphaFold](../references/e-h.md#jumper2021highly)
- [LAPT-Scale: Scaling embodied policies with latent action pre-training on human videos](<https://arxiv.org/abs/2610.13732>) · [Citation](../references/i-m.md#xiang2026lapt)
- [Last-layer-centric feature recombination: Unleashing 3D geometric knowledge in DINOv3 for monocular depth estimation](../references/i-m.md#lksurvey1x9)
- [Latent action pretraining from videos](<https://arxiv.org/abs/2410.11758>) · [Citation](../references/i-m.md#ye2025latentaction)
- [LLMs encode harmfulness and refusal separately](../references/i-m.md#zhao2025harmrefusal)
- [Making things happen: A theory of causal explanation](../references/i-m.md#woodward2003making)
- [Mastering Atari, Go, chess and shogi by planning with a learned model](<https://doi.org/10.1038/s41586-020-03051-4>) · [Citation](../references/i-m.md#schrittwieser2020mastering)
- [Mastering the game of Go with deep neural networks and tree search](../references/i-m.md#silver2016mastering)
- [Mastering the game of Go without human knowledge](../references/i-m.md#silver2017mastering)
- [Probing the 3D awareness of visual foundation models](<https://arxiv.org/abs/2404.08636>) · [Citation](../references/n-r.md#el2024probing)
- [Refusal in language models is mediated by a single direction](../references/n-r.md#arditi2024refusal)
- [Rethinking the role of demonstrations: What makes in-context learning work?](<https://doi.org/10.18653/v1/2022.emnlp-main.759>) · [Citation](../references/n-r.md#min2022demonstrations)
- [Training a helpful and harmless assistant with reinforcement learning from human feedback](<https://arxiv.org/abs/2204.05862>) · [Citation](../references/s-z.md#bai2022training)
- [World models](<https://arxiv.org/abs/1803.10122>) · [Citation](../references/s-z.md#ha2018world)

</details>

<a id="sec-2-5"></a>

## 2.5 · Characterizing Knowledge Carriers and Their Organization

Is a candidate feature localized to one neuron, distributed across several, or recruited by several circuits?

<details>
<summary>Cited sources (23)</summary>

- [A mathematical framework for transformer circuits](../references/a-d.md#elhage2021mathematical)
- [Do Llamas work in English? on the latent language of multilingual transformers](../references/a-d.md#wendler2024llamas)
- [Does localization inform editing? surprising differences in causality-based localization vs. knowledge editing in language models](../references/a-d.md#hase2023does)
- [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>) · [Citation](../references/e-h.md#geiger2024das)
- [Interpretability in the wild: a circuit for indirect object identification in GPT-2 small](<https://arxiv.org/abs/2211.00593>) · [Citation](../references/i-m.md#wang2022interpretability)
- [Is this the subspace you are looking for? an interpretability illusion for subspace activation patching](../references/i-m.md#makelov2024subspace)
- [Knowledge mechanisms in large language models: A survey and perspective](<https://aclanthology.org/2024.findings-emnlp.416/>) · [Citation](../references/i-m.md#wang2024knowledge)
- [Knowledge neurons in pretrained transformers](<https://aclanthology.org/2022.acl-long.581/>) · [Citation](../references/i-m.md#dai2022knowledge)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [MIB: A mechanistic interpretability benchmark](<https://proceedings.mlr.press/v267/mueller25a.html>) · [Citation](../references/i-m.md#mueller2025mib)
- [No single neuron of failure: Distributed safety alignment against white-box attacks](<https://arxiv.org/abs/2608.01414>) · [Citation](../references/n-r.md#xie2026no)
- [SAEBench: A comprehensive benchmark for sparse autoencoders in language model interpretability](<https://arxiv.org/abs/2503.09532>) · [Citation](../references/s-z.md#karvonen2025saebench)
- [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [Citation](../references/s-z.md#huben2024sparse)
- [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [Citation](../references/s-z.md#marks2025sparse)
- [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/s-z.md#wu2025semantic)
- [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>) · [Citation](../references/s-z.md#conmy2023towards)
- [Towards best practices of activation patching in language models: Metrics and methods](../references/s-z.md#zhang2024patching)
- [Towards monosemanticity: Decomposing language models with dictionary learning](../references/s-z.md#bricken2023towards)
- [Toy models of superposition](<https://arxiv.org/abs/2209.10652>) · [Citation](../references/s-z.md#elhage2022toy)
- [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>) · [Citation](../references/s-z.md#shi2026tracerouter)
- [Transcoders find interpretable LLM feature circuits](../references/s-z.md#dunefsky2024transcoders)
- [Transformer feed-forward layers are key-value memories](<https://aclanthology.org/2021.emnlp-main.446/>) · [Citation](../references/s-z.md#geva2021transformer)
- [Transformer visualization via dictionary learning: contextualized embedding as a linear superposition of transformer factors](../references/s-z.md#yun2021dictionary)

</details>

<a id="sec-2-6"></a>

## 2.6 · Comparing Studies across Four Analytical Dimensions

For the same knowledge claim, which carrier did each study examine, what did it change or measure, and what did the result establish?

<details>
<summary>Cited sources (20)</summary>

- [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>) · [Citation](../references/a-d.md#geiger2025causal)
- [Challenges with unsupervised LLM knowledge discovery](<https://arxiv.org/abs/2312.10029>) · [Citation](../references/a-d.md#farquhar2023challenges)
- [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>) · [Citation](../references/a-d.md#liao2026decodable)
- [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>) · [Citation](../references/a-d.md#hewitt2019designing)
- [Detecting formal thought disorder by deep contextualized word representations](../references/a-d.md#sarzynska2021detecting)
- [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>) · [Citation](../references/a-d.md#burns2022discovering)
- [Does localization inform editing? surprising differences in causality-based localization vs. knowledge editing in language models](../references/a-d.md#hase2023does)
- [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>) · [Citation](../references/e-h.md#mallen2023eliciting)
- [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>) · [Citation](../references/e-h.md#li2022emergent)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [Information-theoretic probing with minimum description length](<https://aclanthology.org/2020.emnlp-main.14/>) · [Citation](../references/i-m.md#voita2020information)
- [Knowledge circuits in pretrained transformers](../references/i-m.md#yao2024knowledgecircuits)
- [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>) · [Citation](../references/i-m.md#petroni2019language)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>) · [Citation](../references/i-m.md#meng2022mass)
- [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/n-r.md#ravichander2021probing)
- [Procedural knowledge in pretraining drives reasoning in large language models](../references/n-r.md#ruis2025procedural)
- [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [Citation](../references/s-z.md#marks2025sparse)
- [Towards best practices of activation patching in language models: Metrics and methods](../references/s-z.md#zhang2024patching)
- [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>) · [Citation](../references/s-z.md#alain2016understanding)

</details>

## Figures and tables in the survey

<a id="fig2"></a>

### Figure 2 · Taxonomy of research questions

<details>
<summary>Cited sources (99)</summary>

- [AdaMerging: Adaptive model merging for multi-task learning](../references/a-d.md#yang2024adamerging)
- [Attribution patching outperforms automated circuit discovery](../references/a-d.md#syed2024attribution)
- [Axiomatic attribution for deep networks](../references/a-d.md#sundararajan2017axiomatic)
- [BARQ: Balanced codebook refinement for low-bit LLM quantization](<https://arxiv.org/abs/2610.04490>) · [Citation](../references/a-d.md#cui2026barq)
- [Chain-of-thought prompting elicits reasoning in large language models](../references/a-d.md#wei2022chain)
- [Characterizing mechanisms for factual recall in language models](../references/a-d.md#yu2023factualrecall)
- [Circe: Training-free LLM self-evaluation via component interaction consistency](<https://arxiv.org/abs/2611.07948>) · [Citation](../references/a-d.md#miao2026circe)
- [CircuitSteer: Geometrically aligned multi-layer steering via sparse autoencoder circuits](<https://arxiv.org/abs/2608.05732>) · [Citation](../references/a-d.md#saadatinia2026circuitsteer)
- [Constitutional AI: Harmlessness from AI feedback](<https://arxiv.org/abs/2212.08073>) · [Citation](../references/a-d.md#bai2022constitutional)
- [ContractLens: Latent security knowledge for malicious smart contract detection](<https://arxiv.org/abs/2610.04992>) · [Citation](../references/a-d.md#miao2026contractlens)
- [CONTRANS: Weak-to-strong alignment engineering via concept transplantation](../references/a-d.md#dong2025contrans)
- [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>) · [Citation](../references/a-d.md#liao2026decodable)
- [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>) · [Citation](../references/a-d.md#hewitt2019designing)
- [Detecting hallucinations in large language models using semantic entropy](../references/a-d.md#farquhar2024entropy)
- [Direct preference optimization: Your language model is secretly a reward model](../references/a-d.md#rafailov2023direct)
- [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>) · [Citation](../references/a-d.md#burns2022discovering)
- [Distilling the knowledge in a neural network](<https://arxiv.org/abs/1503.02531>) · [Citation](../references/a-d.md#hinton2015distilling)
- [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>) · [Citation](../references/a-d.md#shi2026correct)
- [Do large language models know what they don’t know?](../references/a-d.md#yin2023dontknow)
- [DoLa: Decoding by contrasting layers improves factuality in large language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>) · [Citation](../references/a-d.md#chuang2024dola)
- [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>) · [Citation](../references/a-d.md#cui2026dv)
- [Editing models with task arithmetic](<https://arxiv.org/abs/2212.04089>) · [Citation](../references/e-h.md#ilharco2022editing)
- [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>) · [Citation](../references/e-h.md#mallen2023eliciting)
- [Eliciting latent knowledge: How to tell if your eyes deceive you](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>) · [Citation](../references/e-h.md#christiano2021elk)
- [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>) · [Citation](../references/e-h.md#belrose2023eliciting)
- [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>) · [Citation](../references/e-h.md#li2022emergent)
- [Evaluating latent knowledge stability in multimodal large language models](<https://arxiv.org/abs/2611.32566>) · [Citation](../references/e-h.md#shi2026evaluating)
- [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>) · [Citation](../references/e-h.md#akiba2025evolutionary)
- [Extracting training data from large language models](../references/e-h.md#carlini2021extracting)
- [FActScore: Fine-grained atomic evaluation of factual precision in long form text generation](../references/e-h.md#min-etal-2023-factscore)
- [Fast model editing at scale](<https://arxiv.org/abs/2110.11309>) · [Citation](../references/e-h.md#mitchell2021fast)
- [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>) · [Citation](../references/e-h.md#geiger2024das)
- [Finetuned language models are zero-shot learners](<https://arxiv.org/abs/2109.01652>) · [Citation](../references/e-h.md#wei2021finetuned)
- [Function vectors in large language models](<https://arxiv.org/abs/2310.15213>) · [Citation](../references/e-h.md#todd2024function)
- [Gemma Scope: Open sparse autoencoders everywhere all at once on Gemma 2](../references/e-h.md#lieberum2024gemma)
- [Git Re-Basin: Merging models modulo permutation symmetries](<https://arxiv.org/abs/2209.04836>) · [Citation](../references/e-h.md#ainsworth2022git)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>) · [Citation](../references/e-h.md#fierro2024multilingual)
- [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>) · [Citation](../references/e-h.md#guo2026hub)
- [In-context learning and induction heads](<https://arxiv.org/abs/2209.11895>) · [Citation](../references/i-m.md#olsson2022context)
- [Inference-time intervention: Eliciting truthful answers from a language model](../references/i-m.md#li2023inference)
- [Information-theoretic probing with minimum description length](<https://aclanthology.org/2020.emnlp-main.14/>) · [Citation](../references/i-m.md#voita2020information)
- [Interpretability beyond feature attribution: Quantitative testing with concept activation vectors (TCAV)](../references/i-m.md#kim2018tcav)
- [Interpretability in the wild: a circuit for indirect object identification in GPT-2 small](<https://arxiv.org/abs/2211.00593>) · [Citation](../references/i-m.md#wang2022interpretability)
- [Knowledge neurons in pretrained transformers](<https://aclanthology.org/2022.acl-long.581/>) · [Citation](../references/i-m.md#dai2022knowledge)
- [Language Models are Super Mario: Absorbing Abilities from Homologous Models as a Free Lunch](<https://proceedings.mlr.press/v235/yu24p.html>) · [Citation](../references/i-m.md#yu2024dare)
- [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>) · [Citation](../references/i-m.md#petroni2019language)
- [Language representation projection: Can we transfer factual knowledge across languages in multilingual language models?](../references/i-m.md#xu2023language)
- [Latent action pretraining from videos](<https://arxiv.org/abs/2410.11758>) · [Citation](../references/i-m.md#ye2025latentaction)
- [LEACE: Perfect linear concept erasure in closed form](../references/i-m.md#belrose2023leace)
- [LLM augmented LLMs: Expanding capabilities through composition](<https://arxiv.org/abs/2401.02412>) · [Citation](../references/i-m.md#bansal2024llm)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [LoRA: Low-rank adaptation of large language models](<https://arxiv.org/abs/2106.09685>) · [Citation](../references/i-m.md#hu2021lora)
- [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>) · [Citation](../references/i-m.md#meng2022mass)
- [Measuring AI ability to complete long software tasks](<https://doi.org/10.52202/085713-3086>) · [Citation](../references/i-m.md#kwa2025horizon)
- [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>) · [Citation](../references/i-m.md#elazar2021consistency)
- [MergeBench: A benchmark for merging domain-specialized LLMs](../references/i-m.md#he2026mergebench)
- [MIB: A mechanistic interpretability benchmark](<https://proceedings.mlr.press/v267/mueller25a.html>) · [Citation](../references/i-m.md#mueller2025mib)
- [MiniLM: Deep self-attention distillation for task-agnostic compression of pre-trained transformers](../references/i-m.md#wang2020minilm)
- [MMBench: Is your multi-modal model an all-around player?](<https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/959_ECCV_2024_paper.php>) · [Citation](../references/i-m.md#liu2024mmbench)
- [Moving the safety barrier: Dynamic routing adaptive alignment against white-box attacks](<https://arxiv.org/abs/2608.02674>) · [Citation](../references/i-m.md#li2026moving)
- [MQuAKE: Assessing knowledge editing in language models via multi-hop questions](../references/i-m.md#zhong-etal-2023-mquake)
- [Not all LLM reasoning is visible in the chain-of-thought](<https://arxiv.org/abs/2607.22925>) · [Citation](../references/n-r.md#baherwani2026invisible)
- [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>) · [Citation](../references/n-r.md#ghandeharioun2024patchscopes)
- [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [Citation](../references/n-r.md#cheng2026platoskey)
- [PRAM: Activating latent multimodal knowledge through partwise reasoning](<https://arxiv.org/abs/2611.34640>) · [Citation](../references/n-r.md#chen2026pramactivatinglatentmultimodal)
- [Predicting mergeability of language model domain experts](../references/n-r.md#dervishaj-etal-2026-predicting)
- [Probing the 3D awareness of visual foundation models](<https://arxiv.org/abs/2404.08636>) · [Citation](../references/n-r.md#el2024probing)
- [RAVEL: Evaluating interpretability methods on disentangling language model representations](../references/n-r.md#huang-etal-2024-ravel)
- [ReAct: Synergizing reasoning and acting in language models](<https://arxiv.org/abs/2210.03629>) · [Citation](../references/n-r.md#yao2023react)
- [ReFT: Representation finetuning for language models](../references/n-r.md#wu2024reft)
- [Robust fine-tuning of zero-shot models](../references/n-r.md#wortsman2022robust)
- [SAEBench: A comprehensive benchmark for sparse autoencoders in language model interpretability](<https://arxiv.org/abs/2503.09532>) · [Citation](../references/s-z.md#karvonen2025saebench)
- [SAVERA: Bridging frozen vision and language models via sparse alignment and visual evidence reuse](<https://arxiv.org/abs/2611.32828>) · [Citation](../references/s-z.md#shen2026savera)
- [Should we really edit language models? on the evaluation of edited language models](../references/s-z.md#li2024should)
- [Similarity of neural network representations revisited](<https://proceedings.mlr.press/v97/kornblith19a.html>) · [Citation](../references/s-z.md#kornblith2019similarity)
- [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [Citation](../references/s-z.md#huben2024sparse)
- [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [Citation](../references/s-z.md#marks2025sparse)
- [SparseGPT: Massive language models can be accurately pruned in one-shot](../references/s-z.md#frantar2023sparsegpt)
- [Steering language models with activation engineering](<https://arxiv.org/abs/2308.10248>) · [Citation](../references/s-z.md#turner2023steering)
- [Steering Llama 2 via contrastive activation addition](../references/s-z.md#rimsky2024steering)
- [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>) · [Citation](../references/s-z.md#dou2026superai)
- [SUPERB: Speech processing universal performance benchmark](<https://arxiv.org/abs/2105.01051>) · [Citation](../references/s-z.md#yang2021superb)
- [Switch transformers: Scaling to trillion parameter models with simple and efficient sparsity](../references/s-z.md#fedus2022switch)
- [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/s-z.md#wu2025semantic)
- [TIES-Merging: Resolving interference when merging models](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>) · [Citation](../references/s-z.md#yadav2023ties)
- [TOFU: A task of fictitious unlearning for LLMs](<https://arxiv.org/abs/2401.06121>) · [Citation](../references/s-z.md#maini2024tofu)
- [ToolSandbox: A stateful, conversational, interactive evaluation benchmark for LLM tool use capabilities](<https://aclanthology.org/2025.findings-naacl.65/>) · [Citation](../references/s-z.md#lu-etal-2025-toolsandbox)
- [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>) · [Citation](../references/s-z.md#conmy2023towards)
- [Toy models of superposition](<https://arxiv.org/abs/2209.10652>) · [Citation](../references/s-z.md#elhage2022toy)
- [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>) · [Citation](../references/s-z.md#shi2026tracerouter)
- [Training language models to follow instructions with human feedback](../references/s-z.md#ouyang2022training)
- [Training large language models to reason in a continuous latent space](<https://arxiv.org/abs/2412.06769>) · [Citation](../references/s-z.md#hao2024training)
- [Transcoders find interpretable LLM feature circuits](../references/s-z.md#dunefsky2024transcoders)
- [Transformer feed-forward layers are key-value memories](<https://aclanthology.org/2021.emnlp-main.446/>) · [Citation](../references/s-z.md#geva2021transformer)
- [Transport and merge: Cross-architecture merging for large language models](<https://arxiv.org/abs/2602.05495>) · [Citation](../references/s-z.md#cui2026transport)
- [Tree of thoughts: Deliberate problem solving with large language models](../references/s-z.md#yao2023tree)
- [V-FIND: Revealing the intrinsic forgery knowledge encoded in video forgery detectors](<https://arxiv.org/abs/2608.03008>) · [Citation](../references/s-z.md#kan2026v)
- [ZipIt! merging models from different tasks without training](../references/s-z.md#stoica2024zipit)

</details>

<a id="table2"></a>

### Table 2 · Related concepts

<details>
<summary>Cited sources (6)</summary>

- [Distilling the knowledge in a neural network](<https://arxiv.org/abs/1503.02531>) · [Citation](../references/a-d.md#hinton2015distilling)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [Implicit representations of meaning in neural language models](../references/i-m.md#li2021implicit)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [The tacit dimension](../references/s-z.md#polanyi1966tacit)
- [Training large language models to reason in a continuous latent space](<https://arxiv.org/abs/2412.06769>) · [Citation](../references/s-z.md#hao2024training)

</details>

<a id="fig3"></a>

### Figure 3 · Access conditions

<a id="table3"></a>

### Table 3 · Representative evidence

[Read the evidence comparisons](evidence.md)

<details>
<summary>Cited sources (9)</summary>

- [AxBench: Steering LLMs? even simple baselines outperform sparse autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>) · [Citation](../references/a-d.md#wu2025axbench)
- [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>) · [Citation](../references/a-d.md#liao2026decodable)
- [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>) · [Citation](../references/a-d.md#hewitt2019designing)
- [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>) · [Citation](../references/e-h.md#li2022emergent)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [Latent action pretraining from videos](<https://arxiv.org/abs/2410.11758>) · [Citation](../references/i-m.md#ye2025latentaction)
- [LLM augmented LLMs: Expanding capabilities through composition](<https://arxiv.org/abs/2401.02412>) · [Citation](../references/i-m.md#bansal2024llm)
- [MMBench: Is your multi-modal model an all-around player?](<https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/959_ECCV_2024_paper.php>) · [Citation](../references/i-m.md#liu2024mmbench)
- [SmolLM3: Smol, multilingual, long-context reasoner](<https://huggingface.co/blog/smollm3>) · [Citation](../references/s-z.md#bakouch2025smollm3)

</details>

Further reading · [Improved baselines with visual instruction tuning](../references/README.md#liu2024improved)


---

[← Introduction](01-introduction.md) · [Discovery and validation →](03-discovery.md)
