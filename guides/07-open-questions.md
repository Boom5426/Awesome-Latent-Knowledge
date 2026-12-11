[Overview](../README.md) · [References](../references/README.md)　|　**English** · [简体中文](07-open-questions.zh-CN.md)

# 7. Challenges and Future Directions for Latent Knowledge

The final chapter follows a claim beyond the experiment in which it first appeared. Can a nonverbal readout be checked against a physical measurement? Which competing explanation would survive a new observation? What should be revised when an environment changes? The readings identify starting points for these open questions.

## Sections

- [7.1 · Building a Unified Lens for Latent Knowledge across Modalities](#sec-7-1)
- [7.2 · Generating and Testing New Hypotheses from Latent Knowledge](#sec-7-2)
- [7.3 · Formalizing the Conditions for Readout, Control, and Transfer](#sec-7-3)
- [7.4 · Balancing Utility and Safety in the Use of Latent Knowledge](#sec-7-4)
- [7.5 · Revising Latent Knowledge as Conditions Change](#sec-7-5)

## Selected studies

**[Probing the 3D Awareness of Visual Foundation Models](<https://arxiv.org/abs/2404.08636>)** · [§7.1](#sec-7-1)  
Background for a multimodal lens: evaluating depth or surface orientation from a single view leaves open whether a readout tracks the same surface from another viewpoint.

**[Mathematical discoveries from program search with large language models](<https://www.nature.com/articles/s41586-023-06924-6>)** · [§7.2](#sec-7-2)  
FunSearch separates generating candidate programs from testing them. Its external evaluator illustrates how to validate a discovery while tracking what feedback contributed.

**[Performative Prediction](<https://proceedings.mlr.press/v119/perdomo20a.html>)** · [§7.5](#sec-7-5)  
Background for studying updates: deployed predictions can change later observations. Tracking which cases still receive independent verification becomes part of evaluating a revision.

<a id="sec-7"></a>

## Chapter opening

<details>
<summary>Cited sources (10)</summary>

- [Bridging the human–AI knowledge gap through concept discovery and transfer in AlphaZero](<https://doi.org/10.1073/pnas.2406675122>) · [Citation](../references/a-d.md#schut2025bridging)
- [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>) · [Citation](../references/a-d.md#geiger2025causal)
- [FreshLLMs: Refreshing large language models with search engine augmentation](../references/e-h.md#vu-etal-2024-freshllms)
- [Functional alignment can mislead: Examining model stitching](../references/e-h.md#smith2025functional)
- [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>) · [Citation](../references/e-h.md#guo2026hub)
- [Information-theoretic probing for linguistic structure](../references/i-m.md#pimentel2020information)
- [Mathematical discoveries from program search with large language models](<https://www.nature.com/articles/s41586-023-06924-6>) · [Citation](../references/i-m.md#romeraparedes2024funsearch)
- [Rich knowledge sources bring complex knowledge conflicts: Recalibrating models to reflect conflicting evidence](../references/n-r.md#chen2022rich)
- [Steering off course: Reliability challenges in steering language models](../references/s-z.md#da2025steering)
- [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/s-z.md#wu2025semantic)

</details>

<a id="sec-7-1"></a>

## 7.1 · Building a Unified Lens for Latent Knowledge across Modalities

Can a sound and a video independently recover the same contact time when checked against a physical measurement?

<details>
<summary>Cited sources (19)</summary>

- [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/a-d.md#elazar2021amnesic)
- [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>) · [Citation](../references/a-d.md#geiger2025causal)
- [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>) · [Citation](../references/a-d.md#liao2026decodable)
- [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>) · [Citation](../references/a-d.md#hewitt2019designing)
- [Do factual recall mechanisms carry over from text to speech in multimodal language models?](../references/a-d.md#modica2026factual)
- [Do LLMs and VLMs share neurons for inference? evidence and mechanisms of cross-modal transfer](<https://arxiv.org/abs/2602.19058>) · [Citation](../references/a-d.md#cui2026llms)
- [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>) · [Citation](../references/e-h.md#belrose2023eliciting)
- [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>) · [Citation](../references/e-h.md#guo2026hub)
- [Imagebind one embedding space to bind them all](../references/i-m.md#girdhar2023imagebind)
- [Languagebind: Extending video-language pretraining to n-modality by language-based semantic alignment](../references/i-m.md#zhu2024languagebind)
- [Last-layer-centric feature recombination: Unleashing 3D geometric knowledge in DINOv3 for monocular depth estimation](../references/i-m.md#lksurvey1x9)
- [Latent space translation via semantic alignment](../references/i-m.md#maiorca2023latent)
- [Perceiving affordances: Visual guidance of stair climbing](<https://doi.org/10.1037/0096-1523.10.5.683>) · [Citation](../references/n-r.md#warren1984affordances)
- [Position: The Platonic Representation Hypothesis](<https://proceedings.mlr.press/v235/huh24a.html>) · [Citation](../references/n-r.md#huh2024platonic)
- [Probing the 3D awareness of visual foundation models](<https://arxiv.org/abs/2404.08636>) · [Citation](../references/n-r.md#el2024probing)
- [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/n-r.md#ravichander2021probing)
- [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/s-z.md#wu2025semantic)
- [Towards best practices of activation patching in language models: Metrics and methods](../references/s-z.md#zhang2024patching)
- [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>) · [Citation](../references/s-z.md#alain2016understanding)

</details>

<a id="sec-7-2"></a>

## 7.2 · Generating and Testing New Hypotheses from Latent Knowledge

What new observation would distinguish a model-derived hypothesis from a competing explanation?

<details>
<summary>Cited sources (23)</summary>

- [A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play](../references/a-d.md#silver2018general)
- [Bridging the human–AI knowledge gap through concept discovery and transfer in AlphaZero](<https://doi.org/10.1073/pnas.2406675122>) · [Citation](../references/a-d.md#schut2025bridging)
- [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>) · [Citation](../references/a-d.md#geiger2025causal)
- [Causal inference in statistics: An overview](<https://doi.org/10.1214/09-ss057>) · [Citation](../references/a-d.md#pearl2009causal)
- [Challenges with unsupervised LLM knowledge discovery](<https://arxiv.org/abs/2312.10029>) · [Citation](../references/a-d.md#farquhar2023challenges)
- [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>) · [Citation](../references/a-d.md#burns2022discovering)
- [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>) · [Citation](../references/e-h.md#geiger2024das)
- [Generative AI at work](<https://doi.org/10.1093/qje/qjae044>) · [Citation](../references/e-h.md#brynjolfsson2025work)
- [Human analogical guidance amplifies LLM performance through cross-domain knowledge activation](../references/e-h.md#larraz2026human)
- [In-context learning and induction heads](<https://arxiv.org/abs/2209.11895>) · [Citation](../references/i-m.md#olsson2022context)
- [Interpretability beyond feature attribution: Quantitative testing with concept activation vectors (TCAV)](../references/i-m.md#kim2018tcav)
- [Learning versus performance: An integrative review](<https://doi.org/10.1177/1745691615569000>) · [Citation](../references/i-m.md#soderstrom2015learning)
- [LimiX: Unleashing structured-data modeling capability for generalist intelligence](<https://arxiv.org/abs/2509.03505>) · [Citation](../references/i-m.md#zhang2025limix)
- [Making the V in VQA matter: Elevating the role of image understanding in visual question answering](<https://arxiv.org/abs/1612.00837>) · [Citation](../references/i-m.md#goyal2017making)
- [Making things happen: A theory of causal explanation](../references/i-m.md#woodward2003making)
- [Mathematical discoveries from program search with large language models](<https://www.nature.com/articles/s41586-023-06924-6>) · [Citation](../references/i-m.md#romeraparedes2024funsearch)
- [Mechanistic data attribution: Tracing the training origins of interpretable LLM units](<https://arxiv.org/abs/2601.21996>) · [Citation](../references/i-m.md#lksurvey1x23)
- [Physics-informed machine learning](../references/n-r.md#karniadakis2021physics)
- [Position: AI should not be an imitation game: Centaur evaluations](<https://proceedings.mlr.press/v267/haupt25a.html>) · [Citation](../references/n-r.md#haupt2025centaur)
- [Programming by backprop: An instruction is worth 100 examples when finetuning LLMs](../references/n-r.md#cook2026programming)
- [Pythia: A suite for analyzing large language models across training and scaling](../references/n-r.md#biderman2023pythia)
- [Reasoning or reciting? exploring the capabilities and limitations of language models through counterfactual tasks](../references/n-r.md#wu2024reasoning)
- [The tacit dimension](../references/s-z.md#polanyi1966tacit)

</details>

<a id="sec-7-3"></a>

## 7.3 · Formalizing the Conditions for Readout, Control, and Transfer

Under what assumptions can a readable distinction be selectively controlled or used by a second model?

<details>
<summary>Cited sources (21)</summary>

- [Analysing the safety pitfalls of steering vectors](../references/a-d.md#li2026analysing)
- [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>) · [Citation](../references/a-d.md#geiger2025causal)
- [Causal inference in statistics: An overview](<https://doi.org/10.1214/09-ss057>) · [Citation](../references/a-d.md#pearl2009causal)
- [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>) · [Citation](../references/a-d.md#hewitt2019designing)
- [Eliciting latent knowledge: How to tell if your eyes deceive you](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>) · [Citation](../references/e-h.md#christiano2021elk)
- [Functional alignment can mislead: Examining model stitching](../references/e-h.md#smith2025functional)
- [Git Re-Basin: Merging models modulo permutation symmetries](<https://arxiv.org/abs/2209.04836>) · [Citation](../references/e-h.md#ainsworth2022git)
- [Grounding representation similarity through statistical testing](<https://proceedings.neurips.cc/paper/2021/hash/0c0bf917c7942b5a08df71f9da626f97-Abstract.html>) · [Citation](../references/e-h.md#ding2021grounding)
- [Information-theoretic probing for linguistic structure](../references/i-m.md#pimentel2020information)
- [Information-theoretic probing with minimum description length](<https://aclanthology.org/2020.emnlp-main.14/>) · [Citation](../references/i-m.md#voita2020information)
- [Making things happen: A theory of causal explanation](../references/i-m.md#woodward2003making)
- [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [Citation](../references/n-r.md#cheng2026platoskey)
- [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/n-r.md#ravichander2021probing)
- [RAVEL: Evaluating interpretability methods on disentangling language model representations](../references/n-r.md#huang-etal-2024-ravel)
- [Reliability of CKA as a similarity measure in deep learning](<https://openreview.net/forum?id=8HRvyxc606>) · [Citation](../references/n-r.md#davari2023reliability)
- [Revisiting model stitching to compare neural representations](../references/n-r.md#bansal2021revisiting)
- [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [Citation](../references/s-z.md#marks2025sparse)
- [Steering off course: Reliability challenges in steering language models](../references/s-z.md#da2025steering)
- [The hydra effect: Emergent self-repair in language model computations](<https://arxiv.org/abs/2307.15771>) · [Citation](../references/s-z.md#mcgrath2023hydra)
- [The linear representation hypothesis and the geometry of large language models](<https://arxiv.org/abs/2311.03658>) · [Citation](../references/s-z.md#park2023linear)
- [Transferring linear features across language models with model stitching](../references/s-z.md#chen2026transferring)

</details>

<a id="sec-7-4"></a>

## 7.4 · Balancing Utility and Safety in the Use of Latent Knowledge

Could a different intervention deliver the same safety gain at the same cost while preserving more useful behavior?

<details>
<summary>Cited sources (22)</summary>

- [All languages matter: On the multilingual safety of LLMs](../references/a-d.md#wang2024all)
- [Analysing the safety pitfalls of steering vectors](../references/a-d.md#li2026analysing)
- [AxBench: Steering LLMs? even simple baselines outperform sparse autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>) · [Citation](../references/a-d.md#wu2025axbench)
- [Decoding self-knowledge from latent reasoning models for selective prediction and adaptive routing](../references/a-d.md#li-etal-2026-decoding)
- [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>) · [Citation](../references/a-d.md#shi2026correct)
- [EmoRSS: Mitigating emotion-induced over-refusal in large language models](<https://arxiv.org/abs/2610.04998>) · [Citation](../references/e-h.md#miao2026emorss)
- [Holistic evaluation of language models](<https://arxiv.org/abs/2211.09110>) · [Citation](../references/e-h.md#liang2022holistic)
- [Inference-time intervention: Eliciting truthful answers from a language model](../references/i-m.md#li2023inference)
- [Learning to summarize with human feedback](../references/i-m.md#stiennon2020learning)
- [Lingua-SafetyBench: A benchmark for safety evaluation of multilingual vision-language models](<https://arxiv.org/abs/2601.22737>) · [Citation](../references/i-m.md#shi2026linguasafetybench)
- [LLMs encode harmfulness and refusal separately](../references/i-m.md#zhao2025harmrefusal)
- [LoRA learns less and forgets less](<https://arxiv.org/abs/2405.09673>) · [Citation](../references/i-m.md#biderman2024lora)
- [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>) · [Citation](../references/i-m.md#elazar2021consistency)
- [One anchor for all: Unified multilingual and multimodal safety alignment for LVLMs](<https://arxiv.org/abs/2607.27917>) · [Citation](../references/n-r.md#shi2026one)
- [Precise shield: Explaining and aligning VLLM safety via neuron-level guidance](<https://arxiv.org/abs/2604.08881>) · [Citation](../references/n-r.md#shi2026precise)
- [Refusal in language models is mediated by a single direction](../references/n-r.md#arditi2024refusal)
- [Rewarded soups: towards Pareto-optimal alignment by interpolating weights fine-tuned on diverse rewards](../references/n-r.md#rame2023rewarded)
- [Safety layers in aligned large language models: The key to LLM security](../references/s-z.md#li2025safety)
- [Scaling laws for reward model overoptimization](<https://proceedings.mlr.press/v202/gao23h.html>) · [Citation](../references/s-z.md#gao2023overoptimization)
- [Steering Llama 2 via contrastive activation addition](../references/s-z.md#rimsky2024steering)
- [Towards identification and intervention of safety-critical parameters in large language models](../references/s-z.md#qi2026towards)
- [Training a helpful and harmless assistant with reinforcement learning from human feedback](<https://arxiv.org/abs/2204.05862>) · [Citation](../references/s-z.md#bai2022training)

</details>

<a id="sec-7-5"></a>

## 7.5 · Revising Latent Knowledge as Conditions Change

When a rule stops holding, where should it be revised and which earlier decisions depended on it?

<details>
<summary>Cited sources (31)</summary>

- [Accuracy is not all you need](../references/a-d.md#dutta2024accuracy)
- [Cache-to-cache: Direct semantic communication between large language models](../references/a-d.md#fu2026cache)
- [Can a language model learn facts continually in its weights?](<https://arxiv.org/abs/2607.11020>) · [Citation](../references/a-d.md#o2026can)
- [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>) · [Citation](../references/a-d.md#geiger2025causal)
- [ClearFairy: Capturing creative workflows through decision structuring, in-situ questioning, and rationale inference](../references/a-d.md#lksurveyclear)
- [Cognition in the Wild](../references/a-d.md#hutchins1995cognition)
- [Communicating Activations Between Language Model Agents](<https://proceedings.mlr.press/v267/ramesh25a.html>) · [Citation](../references/a-d.md#ramesh2025communicating)
- [Consent in crisis: The rapid decline of the AI data commons](<https://doi.org/10.52202/079017-3431>) · [Citation](../references/a-d.md#longpre2024consent)
- [Continual memorization of factoids in language models](<https://arxiv.org/abs/2411.07175>) · [Citation](../references/a-d.md#chen2024continual)
- [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>) · [Citation](../references/a-d.md#hewitt2019designing)
- [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>) · [Citation](../references/a-d.md#shi2026correct)
- [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>) · [Citation](../references/e-h.md#mallen2023eliciting)
- [Evaluating latent knowledge stability in multimodal large language models](<https://arxiv.org/abs/2611.32566>) · [Citation](../references/e-h.md#shi2026evaluating)
- [FreshLLMs: Refreshing large language models with search engine augmentation](../references/e-h.md#vu-etal-2024-freshllms)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [Is this the subspace you are looking for? an interpretability illusion for subspace activation patching](../references/i-m.md#makelov2024subspace)
- [Leveraging large language models for tacit knowledge discovery in organizational contexts](../references/i-m.md#lksurveyorg)
- [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/i-m.md#orgad2025llms)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>) · [Citation](../references/i-m.md#meng2022mass)
- [Mastering Atari, Go, chess and shogi by planning with a learned model](<https://doi.org/10.1038/s41586-020-03051-4>) · [Citation](../references/i-m.md#schrittwieser2020mastering)
- [Memory-based model editing at scale](../references/i-m.md#mitchell2022serac)
- [MQuAKE: Assessing knowledge editing in language models via multi-hop questions](../references/i-m.md#zhong-etal-2023-mquake)
- [Performative prediction](<https://proceedings.mlr.press/v119/perdomo20a.html>) · [Citation](../references/n-r.md#perdomo2020performative)
- [Popular knowledge propagates more errors in LLM knowledge updating](<https://arxiv.org/abs/2609.08067>) · [Citation](../references/n-r.md#zhang2026factprop)
- [Rich knowledge sources bring complex knowledge conflicts: Recalibrating models to reflect conflicting evidence](../references/n-r.md#chen2022rich)
- [Should we really edit language models? on the evaluation of edited language models](../references/s-z.md#li2024should)
- [The selective labels problem: Evaluating algorithmic predictions in the presence of unobservables](<https://doi.org/10.1145/3097983.3098066>) · [Citation](../references/s-z.md#lakkaraju2017selective)
- [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>) · [Citation](../references/s-z.md#alain2016understanding)
- [Understanding Knowledge as a Commons: From Theory to Practice](../references/s-z.md#hess2006commons)
- [World models](<https://arxiv.org/abs/1803.10122>) · [Citation](../references/s-z.md#ha2018world)

</details>

## Figures and tables in the survey

<a id="fig16"></a>

### Figure 16 · Five open questions

<details>
<summary>Cited sources (3)</summary>

- [Lingua-SafetyBench: A benchmark for safety evaluation of multilingual vision-language models](<https://arxiv.org/abs/2601.22737>) · [Citation](../references/i-m.md#shi2026linguasafetybench)
- [LLMs encode harmfulness and refusal separately](../references/i-m.md#zhao2025harmrefusal)
- [Perceiving affordances: Visual guidance of stair climbing](<https://doi.org/10.1037/0096-1523.10.5.683>) · [Citation](../references/n-r.md#warren1984affordances)

</details>

---

[← Evaluation of knowledge and capabilities](06-evaluation.md)
