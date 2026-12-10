[Survey guide](../README.md) · [中文导航](../README.zh-CN.md) · [Reference index](../references/README.md)

# 7. Challenges and Future Directions for Latent Knowledge

**挑战与未来方向** · 哪些独立证据可以验证或推翻从模型中提炼的结论？

The final chapter follows a claim beyond the experiment in which it first appeared. Can a nonverbal readout be checked against a physical measurement? Which competing explanation would survive a new observation? What should be revised when an environment changes? The readings identify starting points for these open questions.

让非语言规律接受独立测量，让模型生成的假说面对竞争解释，并追踪环境变化后哪些结论仍然成立。

## Sections

- [7.1 · Building a Unified Lens for Latent Knowledge across Modalities](#sec-7-1)
- [7.2 · Generating and Testing New Hypotheses from Latent Knowledge](#sec-7-2)
- [7.3 · Formalizing the Conditions for Readout, Control, and Transfer](#sec-7-3)
- [7.4 · Balancing Utility and Safety in the Use of Latent Knowledge](#sec-7-4)
- [7.5 · Revising Latent Knowledge as Conditions Change](#sec-7-5)

## Start with these readings

**[Probing the 3D Awareness of Visual Foundation Models](<https://arxiv.org/abs/2404.08636>)** · [§7.1](#sec-7-1)  
Background for a multimodal lens: evaluating depth or surface orientation from a single view leaves open whether a readout tracks the same surface from another viewpoint.

**[Mathematical discoveries from program search with large language models](<https://www.nature.com/articles/s41586-023-06924-6>)** · [§7.2](#sec-7-2)  
FunSearch separates generating candidate programs from testing them. Its external evaluator illustrates how to validate a discovery while tracking what feedback contributed.

**[Performative Prediction](<https://proceedings.mlr.press/v119/perdomo20a.html>)** · [§7.5](#sec-7-5)  
Background for studying updates: deployed predictions can change later observations. Tracking which cases still receive independent verification becomes part of evaluating a revision.

<a id="sec-7"></a>

## Chapter opening

<details>
<summary>References cited here (10)</summary>

- [010](<../references/001-100.md#ref-010>) · [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [035](<../references/001-100.md#ref-035>) · [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>)
- [041](<../references/001-100.md#ref-041>) · [Mathematical discoveries from program search with large language models](<https://www.nature.com/articles/s41586-023-06924-6>)
- [093](<../references/001-100.md#ref-093>) · [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/001-100.md#ref-093)
- [133](<../references/101-200.md#ref-133>) · [Information-theoretic probing for linguistic structure](../references/101-200.md#ref-133)
- [162](<../references/101-200.md#ref-162>) · [FreshLLMs: Refreshing large language models with search engine augmentation](../references/101-200.md#ref-162)
- [247](<../references/201-300.md#ref-247>) · [Steering off course: Reliability challenges in steering language models](../references/201-300.md#ref-247)
- [313](<../references/301-400.md#ref-313>) · [Rich knowledge sources bring complex knowledge conflicts: Recalibrating models to reflect conflicting evidence](../references/301-400.md#ref-313)
- [379](<../references/301-400.md#ref-379>) · [Functional alignment can mislead: Examining model stitching](../references/301-400.md#ref-379)
- [468](<../references/401-482.md#ref-468>) · [Bridging the human–AI knowledge gap through concept discovery and transfer in AlphaZero](<https://doi.org/10.1073/pnas.2406675122>)

</details>

<a id="sec-7-1"></a>

## 7.1 · Building a Unified Lens for Latent Knowledge across Modalities

Can a sound and a video independently recover the same contact time when checked against a physical measurement?  
对照独立的物理测量，能否分别从声音和视频中读出同一接触时刻？

<details>
<summary>References cited here (19)</summary>

- [005](<../references/001-100.md#ref-005>) · [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>)
- [010](<../references/001-100.md#ref-010>) · [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [024](<../references/001-100.md#ref-024>) · [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>)
- [025](<../references/001-100.md#ref-025>) · [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>)
- [026](<../references/001-100.md#ref-026>) · [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>)
- [035](<../references/001-100.md#ref-035>) · [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>)
- [053](<../references/001-100.md#ref-053>) · [Probing the 3D awareness of visual foundation models](<https://arxiv.org/abs/2404.08636>)
- [093](<../references/001-100.md#ref-093>) · [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/001-100.md#ref-093)
- [134](<../references/101-200.md#ref-134>) · [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/101-200.md#ref-134)
- [166](<../references/101-200.md#ref-166>) · [Last-layer-centric feature recombination: Unleashing 3D geometric knowledge in DINOv3 for monocular depth estimation](../references/101-200.md#ref-166)
- [179](<../references/101-200.md#ref-179>) · [Towards best practices of activation patching in language models: Metrics and methods](../references/101-200.md#ref-179)
- [213](<../references/201-300.md#ref-213>) · [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/201-300.md#ref-213)
- [286](<../references/201-300.md#ref-286>) · [Imagebind one embedding space to bind them all](../references/201-300.md#ref-286)
- [287](<../references/201-300.md#ref-287>) · [Languagebind: Extending video-language pretraining to n-modality by language-based semantic alignment](../references/201-300.md#ref-287)
- [346](<../references/301-400.md#ref-346>) · [Latent space translation via semantic alignment](../references/301-400.md#ref-346)
- [367](<../references/301-400.md#ref-367>) · [Do LLMs and VLMs share neurons for inference? evidence and mechanisms of cross-modal transfer](<https://arxiv.org/abs/2602.19058>)
- [376](<../references/301-400.md#ref-376>) · [Position: The Platonic Representation Hypothesis](<https://proceedings.mlr.press/v235/huh24a.html>)
- [433](<../references/401-482.md#ref-433>) · [Do factual recall mechanisms carry over from text to speech in multimodal language models?](../references/401-482.md#ref-433)
- [475](<../references/401-482.md#ref-475>) · [Perceiving affordances: Visual guidance of stair climbing](<https://doi.org/10.1037/0096-1523.10.5.683>)

</details>

<a id="sec-7-2"></a>

## 7.2 · Generating and Testing New Hypotheses from Latent Knowledge

What new observation would distinguish a model-derived hypothesis from a competing explanation?  
哪一项新的观测能区分从模型中提炼的假说和另一种解释？

<details>
<summary>References cited here (23)</summary>

- [001](<../references/001-100.md#ref-001>) · [Learning versus performance: An integrative review](<https://doi.org/10.1177/1745691615569000>)
- [003](<../references/001-100.md#ref-003>) · [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>)
- [006](<../references/001-100.md#ref-006>) · [The tacit dimension](../references/001-100.md#ref-006)
- [008](<../references/001-100.md#ref-008>) · [Making the V in VQA matter: Elevating the role of image understanding in visual question answering](<https://arxiv.org/abs/1612.00837>)
- [009](<../references/001-100.md#ref-009>) · [Making things happen: A theory of causal explanation](../references/001-100.md#ref-009)
- [010](<../references/001-100.md#ref-010>) · [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [027](<../references/001-100.md#ref-027>) · [Challenges with unsupervised LLM knowledge discovery](<https://arxiv.org/abs/2312.10029>)
- [029](<../references/001-100.md#ref-029>) · [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>)
- [041](<../references/001-100.md#ref-041>) · [Mathematical discoveries from program search with large language models](<https://www.nature.com/articles/s41586-023-06924-6>)
- [063](<../references/001-100.md#ref-063>) · [Interpretability beyond feature attribution: Quantitative testing with concept activation vectors (TCAV)](../references/001-100.md#ref-063)
- [066](<../references/001-100.md#ref-066>) · [In-context learning and induction heads](<https://arxiv.org/abs/2209.11895>)
- [170](<../references/101-200.md#ref-170>) · [A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play](../references/101-200.md#ref-170)
- [212](<../references/201-300.md#ref-212>) · [Mechanistic data attribution: Tracing the training origins of interpretable LLM units](<https://arxiv.org/abs/2601.21996>)
- [245](<../references/201-300.md#ref-245>) · [Causal inference in statistics: An overview](<https://doi.org/10.1214/09-ss057>)
- [272](<../references/201-300.md#ref-272>) · [Reasoning or reciting? exploring the capabilities and limitations of language models through counterfactual tasks](../references/201-300.md#ref-272)
- [276](<../references/201-300.md#ref-276>) · [Human analogical guidance amplifies LLM performance through cross-domain knowledge activation](../references/201-300.md#ref-276)
- [315](<../references/301-400.md#ref-315>) · [Pythia: A suite for analyzing large language models across training and scaling](../references/301-400.md#ref-315)
- [326](<../references/301-400.md#ref-326>) · [Physics-informed machine learning](../references/301-400.md#ref-326)
- [327](<../references/301-400.md#ref-327>) · [Programming by backprop: An instruction is worth 100 examples when finetuning LLMs](../references/301-400.md#ref-327)
- [464](<../references/401-482.md#ref-464>) · [Generative AI at work](<https://doi.org/10.1093/qje/qjae044>)
- [467](<../references/401-482.md#ref-467>) · [Position: AI should not be an imitation game: Centaur evaluations](<https://proceedings.mlr.press/v267/haupt25a.html>)
- [468](<../references/401-482.md#ref-468>) · [Bridging the human–AI knowledge gap through concept discovery and transfer in AlphaZero](<https://doi.org/10.1073/pnas.2406675122>)
- [476](<../references/401-482.md#ref-476>) · [LimiX: Unleashing structured-data modeling capability for generalist intelligence](<https://arxiv.org/abs/2509.03505>)

</details>

<a id="sec-7-3"></a>

## 7.3 · Formalizing the Conditions for Readout, Control, and Transfer

Under what assumptions can a readable distinction be selectively controlled or used by a second model?  
在什么假设下，一个可读出的差异还能被选择性地控制，或被另一个模型利用？

<details>
<summary>References cited here (21)</summary>

- [009](<../references/001-100.md#ref-009>) · [Making things happen: A theory of causal explanation](../references/001-100.md#ref-009)
- [010](<../references/001-100.md#ref-010>) · [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [018](<../references/001-100.md#ref-018>) · [Eliciting latent knowledge: How to tell if your eyes deceive you](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- [026](<../references/001-100.md#ref-026>) · [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>)
- [033](<../references/001-100.md#ref-033>) · [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [055](<../references/001-100.md#ref-055>) · [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [059](<../references/001-100.md#ref-059>) · [Information-theoretic probing with minimum description length](<https://aclanthology.org/2020.emnlp-main.14/>)
- [072](<../references/001-100.md#ref-072>) · [RAVEL: Evaluating interpretability methods on disentangling language model representations](../references/001-100.md#ref-072)
- [096](<../references/001-100.md#ref-096>) · [Git Re-Basin: Merging models modulo permutation symmetries](<https://arxiv.org/abs/2209.04836>)
- [133](<../references/101-200.md#ref-133>) · [Information-theoretic probing for linguistic structure](../references/101-200.md#ref-133)
- [134](<../references/101-200.md#ref-134>) · [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/101-200.md#ref-134)
- [198](<../references/101-200.md#ref-198>) · [The linear representation hypothesis and the geometry of large language models](<https://arxiv.org/abs/2311.03658>)
- [243](<../references/201-300.md#ref-243>) · [The hydra effect: Emergent self-repair in language model computations](<https://arxiv.org/abs/2307.15771>)
- [245](<../references/201-300.md#ref-245>) · [Causal inference in statistics: An overview](<https://doi.org/10.1214/09-ss057>)
- [247](<../references/201-300.md#ref-247>) · [Steering off course: Reliability challenges in steering language models](../references/201-300.md#ref-247)
- [248](<../references/201-300.md#ref-248>) · [Analysing the safety pitfalls of steering vectors](../references/201-300.md#ref-248)
- [349](<../references/301-400.md#ref-349>) · [Revisiting model stitching to compare neural representations](../references/301-400.md#ref-349)
- [379](<../references/301-400.md#ref-379>) · [Functional alignment can mislead: Examining model stitching](../references/301-400.md#ref-379)
- [382](<../references/301-400.md#ref-382>) · [Transferring linear features across language models with model stitching](../references/301-400.md#ref-382)
- [442](<../references/401-482.md#ref-442>) · [Grounding representation similarity through statistical testing](<https://proceedings.neurips.cc/paper/2021/hash/0c0bf917c7942b5a08df71f9da626f97-Abstract.html>)
- [443](<../references/401-482.md#ref-443>) · [Reliability of CKA as a similarity measure in deep learning](<https://openreview.net/forum?id=8HRvyxc606>)

</details>

<a id="sec-7-4"></a>

## 7.4 · Balancing Utility and Safety in the Use of Latent Knowledge

Could a different intervention deliver the same safety gain at the same cost while preserving more useful behavior?  
在成本和安全收益相同的条件下，另一种干预能否保留更多有用行为？

<details>
<summary>References cited here (22)</summary>

- [030](<../references/001-100.md#ref-030>) · [AxBench: Steering LLMs? even simple baselines outperform sparse autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>)
- [082](<../references/001-100.md#ref-082>) · [Steering Llama 2 via contrastive activation addition](../references/001-100.md#ref-082)
- [083](<../references/001-100.md#ref-083>) · [Inference-time intervention: Eliciting truthful answers from a language model](../references/001-100.md#ref-083)
- [109](<../references/101-200.md#ref-109>) · [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>)
- [112](<../references/101-200.md#ref-112>) · [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>)
- [130](<../references/101-200.md#ref-130>) · [Holistic evaluation of language models](<https://arxiv.org/abs/2211.09110>)
- [157](<../references/101-200.md#ref-157>) · [LLMs encode harmfulness and refusal separately](../references/101-200.md#ref-157)
- [160](<../references/101-200.md#ref-160>) · [Refusal in language models is mediated by a single direction](../references/101-200.md#ref-160)
- [161](<../references/101-200.md#ref-161>) · [LoRA learns less and forgets less](<https://arxiv.org/abs/2405.09673>)
- [173](<../references/101-200.md#ref-173>) · [Training a helpful and harmless assistant with reinforcement learning from human feedback](<https://arxiv.org/abs/2204.05862>)
- [191](<../references/101-200.md#ref-191>) · [All languages matter: On the multilingual safety of LLMs](../references/101-200.md#ref-191)
- [235](<../references/201-300.md#ref-235>) · [Towards identification and intervention of safety-critical parameters in large language models](../references/201-300.md#ref-235)
- [248](<../references/201-300.md#ref-248>) · [Analysing the safety pitfalls of steering vectors](../references/201-300.md#ref-248)
- [262](<../references/201-300.md#ref-262>) · [EmoRSS: Mitigating emotion-induced over-refusal in large language models](<https://arxiv.org/abs/2610.04998>)
- [314](<../references/301-400.md#ref-314>) · [Safety layers in aligned large language models: The key to LLM security](../references/301-400.md#ref-314)
- [324](<../references/301-400.md#ref-324>) · [Precise shield: Explaining and aligning VLLM safety via neuron-level guidance](<https://arxiv.org/abs/2604.08881>)
- [325](<../references/301-400.md#ref-325>) · [One anchor for all: Unified multilingual and multimodal safety alignment for LVLMs](<https://arxiv.org/abs/2607.27917>)
- [331](<../references/301-400.md#ref-331>) · [Learning to summarize with human feedback](../references/301-400.md#ref-331)
- [410](<../references/401-482.md#ref-410>) · [Rewarded soups: towards Pareto-optimal alignment by interpolating weights fine-tuned on diverse rewards](../references/401-482.md#ref-410)
- [452](<../references/401-482.md#ref-452>) · [Decoding self-knowledge from latent reasoning models for selective prediction and adaptive routing](../references/401-482.md#ref-452)
- [456](<../references/401-482.md#ref-456>) · [Lingua-SafetyBench: A benchmark for safety evaluation of multilingual vision-language models](<https://arxiv.org/abs/2601.22737>)
- [477](<../references/401-482.md#ref-477>) · [Scaling laws for reward model overoptimization](<https://proceedings.mlr.press/v202/gao23h.html>)

</details>

<a id="sec-7-5"></a>

## 7.5 · Revising Latent Knowledge as Conditions Change

When a rule stops holding, where should it be revised and which earlier decisions depended on it?  
一条规则失效后，应在哪里修订它，又有哪些先前判断依赖这条规则？

<details>
<summary>References cited here (31)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [004](<../references/001-100.md#ref-004>) · [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>)
- [010](<../references/001-100.md#ref-010>) · [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [024](<../references/001-100.md#ref-024>) · [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>)
- [026](<../references/001-100.md#ref-026>) · [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>)
- [034](<../references/001-100.md#ref-034>) · [Communicating Activations Between Language Model Agents](<https://proceedings.mlr.press/v267/ramesh25a.html>)
- [038](<../references/001-100.md#ref-038>) · [Evaluating latent knowledge stability in multimodal large language models](<https://arxiv.org/abs/2611.32566>)
- [043](<../references/001-100.md#ref-043>) · [World models](<https://arxiv.org/abs/1803.10122>)
- [088](<../references/001-100.md#ref-088>) · [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>)
- [112](<../references/101-200.md#ref-112>) · [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>)
- [116](<../references/101-200.md#ref-116>) · [Should we really edit language models? on the evaluation of edited language models](../references/101-200.md#ref-116)
- [117](<../references/101-200.md#ref-117>) · [MQuAKE: Assessing knowledge editing in language models via multi-hop questions](../references/101-200.md#ref-117)
- [125](<../references/101-200.md#ref-125>) · [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/101-200.md#ref-125)
- [140](<../references/101-200.md#ref-140>) · [ClearFairy: Capturing creative workflows through decision structuring, in-situ questioning, and rationale inference](../references/101-200.md#ref-140)
- [151](<../references/101-200.md#ref-151>) · [Mastering Atari, Go, chess and shogi by planning with a learned model](<https://doi.org/10.1038/s41586-020-03051-4>)
- [162](<../references/101-200.md#ref-162>) · [FreshLLMs: Refreshing large language models with search engine augmentation](../references/101-200.md#ref-162)
- [174](<../references/101-200.md#ref-174>) · [Is this the subspace you are looking for? an interpretability illusion for subspace activation patching](../references/101-200.md#ref-174)
- [313](<../references/301-400.md#ref-313>) · [Rich knowledge sources bring complex knowledge conflicts: Recalibrating models to reflect conflicting evidence](../references/301-400.md#ref-313)
- [333](<../references/301-400.md#ref-333>) · [Memory-based model editing at scale](../references/301-400.md#ref-333)
- [351](<../references/301-400.md#ref-351>) · [Cache-to-cache: Direct semantic communication between large language models](../references/301-400.md#ref-351)
- [404](<../references/401-482.md#ref-404>) · [Accuracy is not all you need](../references/401-482.md#ref-404)
- [405](<../references/401-482.md#ref-405>) · [Continual memorization of factoids in language models](<https://arxiv.org/abs/2411.07175>)
- [406](<../references/401-482.md#ref-406>) · [Popular knowledge propagates more errors in LLM knowledge updating](<https://arxiv.org/abs/2609.08067>)
- [407](<../references/401-482.md#ref-407>) · [Can a language model learn facts continually in its weights?](<https://arxiv.org/abs/2607.11020>)
- [453](<../references/401-482.md#ref-453>) · [The selective labels problem: Evaluating algorithmic predictions in the presence of unobservables](<https://doi.org/10.1145/3097983.3098066>)
- [478](<../references/401-482.md#ref-478>) · [Cognition in the Wild](../references/401-482.md#ref-478)
- [479](<../references/401-482.md#ref-479>) · [Leveraging large language models for tacit knowledge discovery in organizational contexts](../references/401-482.md#ref-479)
- [480](<../references/401-482.md#ref-480>) · [Performative prediction](<https://proceedings.mlr.press/v119/perdomo20a.html>)
- [481](<../references/401-482.md#ref-481>) · [Understanding Knowledge as a Commons: From Theory to Practice](../references/401-482.md#ref-481)
- [482](<../references/401-482.md#ref-482>) · [Consent in crisis: The rapid decline of the AI data commons](<https://doi.org/10.52202/079017-3431>)

</details>

## Figures and tables in the survey

<a id="fig16"></a>

### Figure 16 · Five open questions

<details>
<summary>References cited here (3)</summary>

- [157](<../references/101-200.md#ref-157>) · [LLMs encode harmfulness and refusal separately](../references/101-200.md#ref-157)
- [456](<../references/401-482.md#ref-456>) · [Lingua-SafetyBench: A benchmark for safety evaluation of multilingual vision-language models](<https://arxiv.org/abs/2601.22737>)
- [475](<../references/401-482.md#ref-475>) · [Perceiving affordances: Visual guidance of stair climbing](<https://doi.org/10.1037/0096-1523.10.5.683>)

</details>

---

[← Evaluation of knowledge and capabilities](06-evaluation.md)
