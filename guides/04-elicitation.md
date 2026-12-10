[Survey guide](../README.md) · [中文导航](../README.zh-CN.md) · [Reference index](../references/README.md)

# 4. Elicitation and Control of Latent Knowledge

**激发与调控** · 回答改善后，起作用的信息来自哪里？

A prompt, a trained readout, and an internal intervention can all improve accuracy. They give the system different information and change different parts of it. The comparison turns on what the original checkpoint could already do, which examples or labels the method adds, and where the resulting behavior resides.

提示、读出器和内部干预都可能提高准确率。区分原模型学过什么、方法新增了什么监督，才能解释提升来自哪里。

## Sections

- [4.1 · Eliciting Knowledge through Prompting and Decoding](#sec-4-1)
- [4.2 · Building Task Readouts for Frozen Representations](#sec-4-2)
- [4.3 · Intervening on Neurons, Features, and Subspaces](#sec-4-3)
- [4.4 · Controlling Information Flow across Layers](#sec-4-4)
- [4.5 · Eliciting and Acquiring Knowledge through Training](#sec-4-5)

## Start with these readings

**[DoLa: Decoding by Contrasting Layers Improves Factuality in Large Language Models](<https://arxiv.org/abs/2309.03883>)** · [§4.1](#sec-4-1)  
Contrasting token predictions from earlier and later layers changes which answer is generated while keeping model weights fixed.

**[Eliciting Latent Predictions from Transformers with the Tuned Lens](<https://arxiv.org/abs/2303.08112>)** · [§4.2](#sec-4-2)  
A learned affine map converts each layer’s hidden state into a vocabulary prediction. Its agreement with the final output measures what that fitted readout can recover.

**[AxBench: Steering LLMs? Even Simple Baselines Outperform Sparse Autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>)** · [§4.3](#sec-4-3)  
On the Gemma 2 models tested, mean activation differences detected concepts well, while direct prompting led the steering baselines. Detection and control call for separate comparisons.

<a id="sec-4"></a>

## Chapter opening

<details>
<summary>References cited here (9)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [004](<../references/001-100.md#ref-004>) · [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>)
- [011](<../references/001-100.md#ref-011>) · [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>)
- [028](<../references/001-100.md#ref-028>) · [DoLa: Decoding by contrasting layers improves factuality in large language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>)
- [076](<../references/001-100.md#ref-076>) · [SUPERB: Speech processing universal performance benchmark](<https://arxiv.org/abs/2105.01051>)
- [083](<../references/001-100.md#ref-083>) · [Inference-time intervention: Eliciting truthful answers from a language model](../references/001-100.md#ref-083)
- [088](<../references/001-100.md#ref-088>) · [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>)
- [089](<../references/001-100.md#ref-089>) · [Finetuned language models are zero-shot learners](<https://arxiv.org/abs/2109.01652>)
- [125](<../references/101-200.md#ref-125>) · [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/101-200.md#ref-125)

</details>

<a id="sec-4-1"></a>

## 4.1 · Eliciting Knowledge through Prompting and Decoding

Does a prompt or decoding rule selected on one set of facts improve recall on new facts without supplying the answers?  
在一组事实上选出的提示或解码规则，能否在不给出答案的情况下改善另一组事实的回忆？

<details>
<summary>References cited here (42)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [012](<../references/001-100.md#ref-012>) · [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>)
- [017](<../references/001-100.md#ref-017>) · [Knowledge boundary of large language models: A survey](<https://aclanthology.org/2025.acl-long.256/>)
- [028](<../references/001-100.md#ref-028>) · [DoLa: Decoding by contrasting layers improves factuality in large language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>)
- [044](<../references/001-100.md#ref-044>) · [ReAct: Synergizing reasoning and acting in language models](<https://arxiv.org/abs/2210.03629>)
- [052](<../references/001-100.md#ref-052>) · [Function vectors in large language models](<https://arxiv.org/abs/2310.15213>)
- [066](<../references/001-100.md#ref-066>) · [In-context learning and induction heads](<https://arxiv.org/abs/2209.11895>)
- [073](<../references/001-100.md#ref-073>) · [Chain-of-thought prompting elicits reasoning in large language models](../references/001-100.md#ref-073)
- [074](<../references/001-100.md#ref-074>) · [Tree of thoughts: Deliberate problem solving with large language models](../references/001-100.md#ref-074)
- [109](<../references/101-200.md#ref-109>) · [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>)
- [112](<../references/101-200.md#ref-112>) · [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>)
- [131](<../references/101-200.md#ref-131>) · [Pre-train, prompt, and predict: A systematic survey of prompting methods in natural language processing](../references/101-200.md#ref-131)
- [132](<../references/101-200.md#ref-132>) · [Scaling LLM test-time compute optimally can be more effective than scaling parameters for reasoning](../references/101-200.md#ref-132)
- [142](<../references/101-200.md#ref-142>) · [Language models don’t always say what they think: Unfaithful explanations in chain-of-thought prompting](../references/101-200.md#ref-142)
- [163](<../references/101-200.md#ref-163>) · [EviCast: Forecasting retrieval gains through shared response calibration](<https://arxiv.org/abs/2611.02387>)
- [164](<../references/101-200.md#ref-164>) · [Language models are few-shot learners](../references/101-200.md#ref-164)
- [165](<../references/101-200.md#ref-165>) · [Label words are anchors: An information flow perspective for understanding in-context learning](../references/101-200.md#ref-165)
- [171](<../references/101-200.md#ref-171>) · [Rethinking the role of demonstrations: What makes in-context learning work?](<https://doi.org/10.18653/v1/2022.emnlp-main.759>)
- [192](<../references/101-200.md#ref-192>) · [Does understanding inform generation in unified multimodal models? from analysis to path forward](../references/101-200.md#ref-192)
- [217](<../references/201-300.md#ref-217>) · [Navigate through enigmatic labyrinth a survey of chain of thought reasoning: Advances, frontiers and future](../references/201-300.md#ref-217)
- [250](<../references/201-300.md#ref-250>) · [Larger language models do in-context learning differently](<https://arxiv.org/abs/2303.03846>)
- [251](<../references/201-300.md#ref-251>) · [Reflexion: Language agents with verbal reinforcement learning](../references/201-300.md#ref-251)
- [252](<../references/201-300.md#ref-252>) · [Mitigating object hallucinations in large vision-language models through visual contrastive decoding](../references/201-300.md#ref-252)
- [253](<../references/201-300.md#ref-253>) · [Self-consistency improves chain of thought reasoning in language models](<https://arxiv.org/abs/2203.11171>)
- [254](<../references/201-300.md#ref-254>) · [Let’s verify step by step](../references/201-300.md#ref-254)
- [255](<../references/201-300.md#ref-255>) · [CAMEL: Communicative agents for "mind" exploration of large language model society](../references/201-300.md#ref-255)
- [262](<../references/201-300.md#ref-262>) · [EmoRSS: Mitigating emotion-induced over-refusal in large language models](<https://arxiv.org/abs/2610.04998>)
- [266](<../references/201-300.md#ref-266>) · [ACTR: Aligning thoughts and responses for multilingual safety in reasoning LLMs](<https://arxiv.org/abs/2609.37054>)
- [268](<../references/201-300.md#ref-268>) · [A prompt pattern catalog to enhance prompt engineering with ChatGPT](<https://arxiv.org/abs/2302.11382>)
- [269](<../references/201-300.md#ref-269>) · [Emergent analogical reasoning in large language models](../references/201-300.md#ref-269)
- [270](<../references/201-300.md#ref-270>) · [Large language models as analogical reasoners](../references/201-300.md#ref-270)
- [271](<../references/201-300.md#ref-271>) · [Arn: Analogical reasoning on narratives](../references/201-300.md#ref-271)
- [272](<../references/201-300.md#ref-272>) · [Reasoning or reciting? exploring the capabilities and limitations of language models through counterfactual tasks](../references/201-300.md#ref-272)
- [273](<../references/201-300.md#ref-273>) · [In-context learning creates task vectors](../references/201-300.md#ref-273)
- [274](<../references/201-300.md#ref-274>) · [A survey on large language model based autonomous agents](../references/201-300.md#ref-274)
- [275](<../references/201-300.md#ref-275>) · [AutoGen: Enabling next-gen LLM applications via multi-agent conversation](<https://arxiv.org/abs/2308.08155>)
- [276](<../references/201-300.md#ref-276>) · [Human analogical guidance amplifies LLM performance through cross-domain knowledge activation](../references/201-300.md#ref-276)
- [277](<../references/201-300.md#ref-277>) · [Activation steering decoding: Mitigating hallucination in large vision-language models through bidirectional hidden state intervention](../references/201-300.md#ref-277)
- [278](<../references/201-300.md#ref-278>) · [The curious case of neural text degeneration](<https://arxiv.org/abs/1904.09751>)
- [279](<../references/201-300.md#ref-279>) · [Graph of thoughts: Solving elaborate problems with large language models](../references/201-300.md#ref-279)
- [280](<../references/201-300.md#ref-280>) · [AtomThink: Multimodal slow thinking with atomic step reasoning](../references/201-300.md#ref-280)
- [281](<../references/201-300.md#ref-281>) · [Measuring mathematical problem solving with the math dataset](<https://arxiv.org/abs/2103.03874>)

</details>

<a id="sec-4-2"></a>

## 4.2 · Building Task Readouts for Frozen Representations

With the encoder frozen, which labels or paired examples does a new readout need to make useful predictions?  
编码器冻结后，新的读出器需要哪些标签或配对样本才能完成预测？

<details>
<summary>References cited here (41)</summary>

- [003](<../references/001-100.md#ref-003>) · [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>)
- [013](<../references/001-100.md#ref-013>) · [Language models represent space and time](<https://arxiv.org/abs/2310.02207>)
- [024](<../references/001-100.md#ref-024>) · [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>)
- [025](<../references/001-100.md#ref-025>) · [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>)
- [026](<../references/001-100.md#ref-026>) · [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>)
- [031](<../references/001-100.md#ref-031>) · [Learning transferable visual models from natural language supervision](<https://arxiv.org/abs/2103.00020>)
- [035](<../references/001-100.md#ref-035>) · [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>)
- [053](<../references/001-100.md#ref-053>) · [Probing the 3D awareness of visual foundation models](<https://arxiv.org/abs/2404.08636>)
- [056](<../references/001-100.md#ref-056>) · [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [059](<../references/001-100.md#ref-059>) · [Information-theoretic probing with minimum description length](<https://aclanthology.org/2020.emnlp-main.14/>)
- [062](<../references/001-100.md#ref-062>) · [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>)
- [075](<../references/001-100.md#ref-075>) · [ContractLens: Latent security knowledge for malicious smart contract detection](<https://arxiv.org/abs/2610.04992>)
- [076](<../references/001-100.md#ref-076>) · [SUPERB: Speech processing universal performance benchmark](<https://arxiv.org/abs/2105.01051>)
- [077](<../references/001-100.md#ref-077>) · [V-FIND: Revealing the intrinsic forgery knowledge encoded in video forgery detectors](<https://arxiv.org/abs/2608.03008>)
- [078](<../references/001-100.md#ref-078>) · [PRAM: Activating latent multimodal knowledge through partwise reasoning](<https://arxiv.org/abs/2611.34640>)
- [091](<../references/001-100.md#ref-091>) · [LoRA: Low-rank adaptation of large language models](<https://arxiv.org/abs/2106.09685>)
- [093](<../references/001-100.md#ref-093>) · [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/001-100.md#ref-093)
- [125](<../references/101-200.md#ref-125>) · [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/101-200.md#ref-125)
- [133](<../references/101-200.md#ref-133>) · [Information-theoretic probing for linguistic structure](../references/101-200.md#ref-133)
- [134](<../references/101-200.md#ref-134>) · [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/101-200.md#ref-134)
- [176](<../references/101-200.md#ref-176>) · [Transformer visualization via dictionary learning: contextualized embedding as a linear superposition of transformer factors](../references/101-200.md#ref-176)
- [177](<../references/101-200.md#ref-177>) · [Towards monosemanticity: Decomposing language models with dictionary learning](../references/101-200.md#ref-177)
- [194](<../references/101-200.md#ref-194>) · [Interpreting GPT: The logit lens](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>)
- [195](<../references/101-200.md#ref-195>) · [The geometry of truth: Emergent linear structure in large language model representations of true/false datasets](<https://arxiv.org/abs/2310.06824>)
- [196](<../references/101-200.md#ref-196>) · [The internal state of an LLM knows when it’s lying](../references/101-200.md#ref-196)
- [198](<../references/101-200.md#ref-198>) · [The linear representation hypothesis and the geometry of large language models](<https://arxiv.org/abs/2311.03658>)
- [200](<../references/101-200.md#ref-200>) · [Linearity of relation decoding in transformer language models](../references/101-200.md#ref-200)
- [202](<../references/201-300.md#ref-202>) · [Finding neurons in a haystack: Case studies with sparse probing](<https://openreview.net/forum?id=JYs1R9IMJr>)
- [213](<../references/201-300.md#ref-213>) · [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/201-300.md#ref-213)
- [223](<../references/201-300.md#ref-223>) · [What you can cram into a single $&amp;!#\* vector: Probing sentence embeddings for linguistic properties](<https://aclanthology.org/P18-1198/>)
- [256](<../references/201-300.md#ref-256>) · [DNA: Uncovering universal latent forgery knowledge](<https://arxiv.org/abs/2601.22515>)
- [257](<../references/201-300.md#ref-257>) · [Latent anomaly knowledge excavation: Unveiling sparse sensitive neurons in vision-language models](<https://arxiv.org/abs/2604.07802>)
- [258](<../references/201-300.md#ref-258>) · [DINOv3 beats specialized detectors: A simple foundation model baseline for image forensics](<https://arxiv.org/abs/2604.16083>)
- [260](<../references/201-300.md#ref-260>) · [TruthX: Alleviating hallucinations by editing large language models in truthful space](../references/201-300.md#ref-260)
- [282](<../references/201-300.md#ref-282>) · [Foundation visual encoders are secretly few-shot anomaly detectors](../references/201-300.md#ref-282)
- [283](<../references/201-300.md#ref-283>) · [LLM safety from within: Detecting harmful content with internal representations](../references/201-300.md#ref-283)
- [284](<../references/201-300.md#ref-284>) · [Dinov3](<https://arxiv.org/abs/2508.10104>)
- [285](<../references/201-300.md#ref-285>) · [Language models implement simple Word2Vec-style vector arithmetic](../references/201-300.md#ref-285)
- [286](<../references/201-300.md#ref-286>) · [Imagebind one embedding space to bind them all](../references/201-300.md#ref-286)
- [287](<../references/201-300.md#ref-287>) · [Languagebind: Extending video-language pretraining to n-modality by language-based semantic alignment](../references/201-300.md#ref-287)
- [288](<../references/201-300.md#ref-288>) · [DGS-Net: Distillation-guided gradient surgery for CLIP fine-tuning in AI-generated image detection](<https://arxiv.org/abs/2511.13108>)

</details>

<a id="sec-4-3"></a>

## 4.3 · Intervening on Neurons, Features, and Subspaces

Does an activation direction that detects a concept also control how the model expresses it?  
能够检测某个概念的激活方向，也能控制模型如何表达这个概念吗？

<details>
<summary>References cited here (57)</summary>

- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [030](<../references/001-100.md#ref-030>) · [AxBench: Steering LLMs? even simple baselines outperform sparse autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>)
- [052](<../references/001-100.md#ref-052>) · [Function vectors in large language models](<https://arxiv.org/abs/2310.15213>)
- [056](<../references/001-100.md#ref-056>) · [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [057](<../references/001-100.md#ref-057>) · [Toy models of superposition](<https://arxiv.org/abs/2209.10652>)
- [062](<../references/001-100.md#ref-062>) · [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>)
- [065](<../references/001-100.md#ref-065>) · [Knowledge neurons in pretrained transformers](<https://aclanthology.org/2022.acl-long.581/>)
- [079](<../references/001-100.md#ref-079>) · [LEACE: Perfect linear concept erasure in closed form](../references/001-100.md#ref-079)
- [080](<../references/001-100.md#ref-080>) · [Steering language models with activation engineering](<https://arxiv.org/abs/2308.10248>)
- [081](<../references/001-100.md#ref-081>) · [ReFT: Representation finetuning for language models](../references/001-100.md#ref-081)
- [082](<../references/001-100.md#ref-082>) · [Steering Llama 2 via contrastive activation addition](../references/001-100.md#ref-082)
- [083](<../references/001-100.md#ref-083>) · [Inference-time intervention: Eliciting truthful answers from a language model](../references/001-100.md#ref-083)
- [157](<../references/101-200.md#ref-157>) · [LLMs encode harmfulness and refusal separately](../references/101-200.md#ref-157)
- [160](<../references/101-200.md#ref-160>) · [Refusal in language models is mediated by a single direction](../references/101-200.md#ref-160)
- [174](<../references/101-200.md#ref-174>) · [Is this the subspace you are looking for? an interpretability illusion for subspace activation patching](../references/101-200.md#ref-174)
- [175](<../references/101-200.md#ref-175>) · [Does localization inform editing? surprising differences in causality-based localization vs. knowledge editing in language models](../references/101-200.md#ref-175)
- [179](<../references/101-200.md#ref-179>) · [Towards best practices of activation patching in language models: Metrics and methods](../references/101-200.md#ref-179)
- [185](<../references/101-200.md#ref-185>) · [Gemma 2: Improving open language models at a practical size](<https://arxiv.org/abs/2408.00118>)
- [213](<../references/201-300.md#ref-213>) · [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/201-300.md#ref-213)
- [222](<../references/201-300.md#ref-222>) · [Evaluating and steering modality preferences in multi-modal LLMs](<https://proceedings.mlr.press/v306/zhang26ed.html>)
- [224](<../references/201-300.md#ref-224>) · [Scaling monosemanticity: Extracting interpretable features from Claude 3 Sonnet](<https://arxiv.org/abs/2605.29358>)
- [226](<../references/201-300.md#ref-226>) · [Finding skill neurons in pre-trained transformer-based language models](../references/201-300.md#ref-226)
- [228](<../references/201-300.md#ref-228>) · [On relation-specific neurons in large language models](../references/201-300.md#ref-228)
- [229](<../references/201-300.md#ref-229>) · [Towards understanding safety alignment: A mechanistic perspective from safety neurons](../references/201-300.md#ref-229)
- [230](<../references/201-300.md#ref-230>) · [H-Neurons: On the existence, impact, and origin of hallucination-associated neurons in LLMs](<https://arxiv.org/abs/2512.01797>)
- [241](<../references/201-300.md#ref-241>) · [Separating tongue from thought: Activation patching reveals language-agnostic concept representations in transformers](../references/201-300.md#ref-241)
- [243](<../references/201-300.md#ref-243>) · [The hydra effect: Emergent self-repair in language model computations](<https://arxiv.org/abs/2307.15771>)
- [244](<../references/201-300.md#ref-244>) · [Explorations of self-repair in language models](<https://arxiv.org/abs/2402.15390>)
- [247](<../references/201-300.md#ref-247>) · [Steering off course: Reliability challenges in steering language models](../references/201-300.md#ref-247)
- [248](<../references/201-300.md#ref-248>) · [Analysing the safety pitfalls of steering vectors](../references/201-300.md#ref-248)
- [259](<../references/201-300.md#ref-259>) · [Representation engineering: A top-down approach to AI transparency](<https://arxiv.org/abs/2310.01405>)
- [260](<../references/201-300.md#ref-260>) · [TruthX: Alleviating hallucinations by editing large language models in truthful space](../references/201-300.md#ref-260)
- [261](<../references/201-300.md#ref-261>) · [Learning a generative meta-model of LLM activations](<https://proceedings.mlr.press/v306/luo26d.html>)
- [263](<../references/201-300.md#ref-263>) · [SafeNexus: Discovering and steering modality-universal safety neurons in MLLMs](<https://arxiv.org/abs/2607.28969>)
- [273](<../references/201-300.md#ref-273>) · [In-context learning creates task vectors](../references/201-300.md#ref-273)
- [289](<../references/201-300.md#ref-289>) · [Enhancing chain-of-thought reasoning via neuron activation differential analysis](../references/201-300.md#ref-289)
- [290](<../references/201-300.md#ref-290>) · [Discovering and causally validating emotion-sensitive neurons in large audio-language models](../references/201-300.md#ref-290)
- [291](<../references/201-300.md#ref-291>) · [Imitating the truth: Attention-aware truth-guided enhancement for hallucination mitigation in large vision-language models](../references/201-300.md#ref-291)
- [292](<../references/201-300.md#ref-292>) · [Strengthening target-language features: SAE-based steering for multilingual inference](<https://arxiv.org/abs/2608.04904>)
- [293](<../references/201-300.md#ref-293>) · [Activation scaling for steering and interpreting language models](../references/201-300.md#ref-293)
- [294](<../references/201-300.md#ref-294>) · [Evaluating feature steering: A case study in mitigating social biases](<https://www.anthropic.com/research/evaluating-feature-steering>)
- [295](<../references/201-300.md#ref-295>) · [Bbq: A hand-built bias benchmark for question answering](../references/201-300.md#ref-295)
- [296](<../references/201-300.md#ref-296>) · [Repetition neurons: How do language models produce repetitions?](../references/201-300.md#ref-296)
- [297](<../references/201-300.md#ref-297>) · [Steering LVLMs via sparse autoencoder for hallucination mitigation](<https://arxiv.org/abs/2505.16146>)
- [298](<../references/201-300.md#ref-298>) · [ASGuard: Activation-scaling guard to mitigate targeted jailbreaking attack](../references/201-300.md#ref-298)
- [299](<../references/201-300.md#ref-299>) · [Depth-wise activation steering for honest language models](<https://arxiv.org/abs/2512.07667>)
- [300](<../references/201-300.md#ref-300>) · [Global evolutionary steering: Refining activation steering control via cross-layer consistency](<https://arxiv.org/abs/2603.12298>)
- [301](<../references/301-400.md#ref-301>) · [Cross-lingual activation steering for multilingual language models](<https://arxiv.org/abs/2601.16390>)
- [302](<../references/301-400.md#ref-302>) · [CAST: Mitigating object hallucination in large vision-language models via caption-guided visual attention steering](<https://arxiv.org/abs/2605.04641>)
- [303](<../references/301-400.md#ref-303>) · [Activation steering for masked diffusion language models](<https://arxiv.org/abs/2512.24143>)
- [304](<../references/301-400.md#ref-304>) · [The cylindrical representation hypothesis for language model steering](<https://proceedings.mlr.press/v306/gao26al.html>)
- [305](<../references/301-400.md#ref-305>) · [Personalized steering of large language models: Versatile steering vectors through bi-directional preference optimization](../references/301-400.md#ref-305)
- [306](<../references/301-400.md#ref-306>) · [YaPO: Learnable sparse activation steering vectors for domain adaptation](../references/301-400.md#ref-306)
- [307](<../references/301-400.md#ref-307>) · [Causal activation steering via sparse mediation](../references/301-400.md#ref-307)
- [308](<../references/301-400.md#ref-308>) · [Manifold steering reveals the shared geometry of neural network representation and behavior](<https://arxiv.org/abs/2605.05115>)
- [309](<../references/301-400.md#ref-309>) · [Memory injections: Correcting multi-hop reasoning failures during inference in transformer-based language models](../references/301-400.md#ref-309)
- [310](<../references/301-400.md#ref-310>) · [Preserve or modify? context-aware evaluation for balancing preservation and modification in text-guided image editing](../references/301-400.md#ref-310)

</details>

<a id="sec-4-4"></a>

## 4.4 · Controlling Information Flow across Layers

Can routing a fact to an earlier layer make it available in time for the next inference step?  
如果把事实信号提前送到较浅层，模型能否及时用它完成下一步推断？

<details>
<summary>References cited here (34)</summary>

- [011](<../references/001-100.md#ref-011>) · [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>)
- [055](<../references/001-100.md#ref-055>) · [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [069](<../references/001-100.md#ref-069>) · [Interpretability in the wild: a circuit for indirect object identification in GPT-2 small](<https://arxiv.org/abs/2211.00593>)
- [084](<../references/001-100.md#ref-084>) · [Moving the safety barrier: Dynamic routing adaptive alignment against white-box attacks](<https://arxiv.org/abs/2608.02674>)
- [085](<../references/001-100.md#ref-085>) · [CircuitSteer: Geometrically aligned multi-layer steering via sparse autoencoder circuits](<https://arxiv.org/abs/2608.05732>)
- [086](<../references/001-100.md#ref-086>) · [Switch transformers: Scaling to trillion parameter models with simple and efficient sparsity](../references/001-100.md#ref-086)
- [108](<../references/101-200.md#ref-108>) · [Characterizing mechanisms for factual recall in language models](../references/101-200.md#ref-108)
- [135](<../references/101-200.md#ref-135>) · [Dissecting recall of factual associations in auto-regressive language models](../references/101-200.md#ref-135)
- [181](<../references/101-200.md#ref-181>) · [No single neuron of failure: Distributed safety alignment against white-box attacks](<https://arxiv.org/abs/2608.01414>)
- [182](<../references/101-200.md#ref-182>) · [Knowledge circuits in pretrained transformers](../references/101-200.md#ref-182)
- [211](<../references/201-300.md#ref-211>) · [Who bridges safety? identifying and targeting cross-lingual shared safety pathways](<https://arxiv.org/abs/2608.09095>)
- [222](<../references/201-300.md#ref-222>) · [Evaluating and steering modality preferences in multi-modal LLMs](<https://proceedings.mlr.press/v306/zhang26ed.html>)
- [243](<../references/201-300.md#ref-243>) · [The hydra effect: Emergent self-repair in language model computations](<https://arxiv.org/abs/2307.15771>)
- [249](<../references/201-300.md#ref-249>) · [Hypothesis testing the circuit hypothesis in llms](../references/201-300.md#ref-249)
- [264](<../references/201-300.md#ref-264>) · [Improving alignment and robustness with circuit breakers](../references/201-300.md#ref-264)
- [277](<../references/201-300.md#ref-277>) · [Activation steering decoding: Mitigating hallucination in large vision-language models through bidirectional hidden state intervention](../references/201-300.md#ref-277)
- [299](<../references/201-300.md#ref-299>) · [Depth-wise activation steering for honest language models](<https://arxiv.org/abs/2512.07667>)
- [300](<../references/201-300.md#ref-300>) · [Global evolutionary steering: Refining activation steering control via cross-layer consistency](<https://arxiv.org/abs/2603.12298>)
- [302](<../references/301-400.md#ref-302>) · [CAST: Mitigating object hallucination in large vision-language models via caption-guided visual attention steering](<https://arxiv.org/abs/2605.04641>)
- [311](<../references/301-400.md#ref-311>) · [Hopping too late: Exploring the limitations of large language models on multi-hop queries](../references/301-400.md#ref-311)
- [312](<../references/301-400.md#ref-312>) · [Outrageously large neural networks: The sparsely-gated mixture-of-experts layer](<https://arxiv.org/abs/1701.06538>)
- [313](<../references/301-400.md#ref-313>) · [Rich knowledge sources bring complex knowledge conflicts: Recalibrating models to reflect conflicting evidence](../references/301-400.md#ref-313)
- [314](<../references/301-400.md#ref-314>) · [Safety layers in aligned large language models: The key to LLM security](../references/301-400.md#ref-314)
- [315](<../references/301-400.md#ref-315>) · [Pythia: A suite for analyzing large language models across training and scaling](../references/301-400.md#ref-315)
- [316](<../references/301-400.md#ref-316>) · [DeepSeek-V3 technical report](<https://arxiv.org/abs/2412.19437>)
- [317](<../references/301-400.md#ref-317>) · [What happens inside agent memory? circuit analysis from emergence to diagnosis](<https://arxiv.org/abs/2605.03354>)
- [318](<../references/301-400.md#ref-318>) · [Dynamic multimodal activation steering for hallucination mitigation in large vision-language models](<https://arxiv.org/abs/2602.21704>)
- [319](<../references/301-400.md#ref-319>) · [Steering vector fields for context-aware inference-time control in large language models](<https://arxiv.org/abs/2602.01654>)
- [320](<../references/301-400.md#ref-320>) · [Multi-property steering of large language models with dynamic activation composition](../references/301-400.md#ref-320)
- [321](<../references/301-400.md#ref-321>) · [Steering knowledge selection behaviours in LLMs via SAE-based representation engineering](../references/301-400.md#ref-321)
- [322](<../references/301-400.md#ref-322>) · [Revisiting the robust alignment of circuit breakers](<https://arxiv.org/abs/2407.15902>)
- [323](<../references/301-400.md#ref-323>) · [SafeNeuron: Neuron-level safety alignment for large language models](<https://arxiv.org/abs/2602.12158>)
- [324](<../references/301-400.md#ref-324>) · [Precise shield: Explaining and aligning VLLM safety via neuron-level guidance](<https://arxiv.org/abs/2604.08881>)
- [325](<../references/301-400.md#ref-325>) · [One anchor for all: Unified multilingual and multimodal safety alignment for LVLMs](<https://arxiv.org/abs/2607.27917>)

</details>

<a id="sec-4-5"></a>

## 4.5 · Eliciting and Acquiring Knowledge through Training

Could the earlier checkpoint solve the problem under another access condition, and what new information did training supply?  
训练前的检查点能否在另一种条件下解决同一问题，这轮训练又提供了哪些新信息？

<details>
<summary>References cited here (34)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [012](<../references/001-100.md#ref-012>) · [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>)
- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [046](<../references/001-100.md#ref-046>) · [Training large language models to reason in a continuous latent space](<https://arxiv.org/abs/2412.06769>)
- [047](<../references/001-100.md#ref-047>) · [Training language models to follow instructions with human feedback](../references/001-100.md#ref-047)
- [081](<../references/001-100.md#ref-081>) · [ReFT: Representation finetuning for language models](../references/001-100.md#ref-081)
- [087](<../references/001-100.md#ref-087>) · [Fast model editing at scale](<https://arxiv.org/abs/2110.11309>)
- [088](<../references/001-100.md#ref-088>) · [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>)
- [089](<../references/001-100.md#ref-089>) · [Finetuned language models are zero-shot learners](<https://arxiv.org/abs/2109.01652>)
- [090](<../references/001-100.md#ref-090>) · [Direct preference optimization: Your language model is secretly a reward model](../references/001-100.md#ref-090)
- [091](<../references/001-100.md#ref-091>) · [LoRA: Low-rank adaptation of large language models](<https://arxiv.org/abs/2106.09685>)
- [109](<../references/101-200.md#ref-109>) · [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>)
- [134](<../references/101-200.md#ref-134>) · [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/101-200.md#ref-134)
- [156](<../references/101-200.md#ref-156>) · [A mechanistic understanding of alignment algorithms: A case study on DPO and toxicity](<https://arxiv.org/abs/2401.01967>)
- [158](<../references/101-200.md#ref-158>) · [Unveiling and addressing pseudo forgetting in large language models](../references/101-200.md#ref-158)
- [161](<../references/101-200.md#ref-161>) · [LoRA learns less and forgets less](<https://arxiv.org/abs/2405.09673>)
- [173](<../references/101-200.md#ref-173>) · [Training a helpful and harmless assistant with reinforcement learning from human feedback](<https://arxiv.org/abs/2204.05862>)
- [211](<../references/201-300.md#ref-211>) · [Who bridges safety? identifying and targeting cross-lingual shared safety pathways](<https://arxiv.org/abs/2608.09095>)
- [213](<../references/201-300.md#ref-213>) · [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/201-300.md#ref-213)
- [222](<../references/201-300.md#ref-222>) · [Evaluating and steering modality preferences in multi-modal LLMs](<https://proceedings.mlr.press/v306/zhang26ed.html>)
- [233](<../references/201-300.md#ref-233>) · [Editing factual knowledge in language models](../references/201-300.md#ref-233)
- [267](<../references/201-300.md#ref-267>) · [Rethinking RL for LLM reasoning: It’s sparse policy selection, not capability learning](<https://arxiv.org/abs/2605.06241>)
- [326](<../references/301-400.md#ref-326>) · [Physics-informed machine learning](../references/301-400.md#ref-326)
- [327](<../references/301-400.md#ref-327>) · [Programming by backprop: An instruction is worth 100 examples when finetuning LLMs](../references/301-400.md#ref-327)
- [328](<../references/301-400.md#ref-328>) · [Does reinforcement learning really incentivize reasoning capacity in LLMs beyond the base model?](../references/301-400.md#ref-328)
- [329](<../references/301-400.md#ref-329>) · [ProRL: Prolonged reinforcement learning expands reasoning boundaries in large language models](../references/301-400.md#ref-329)
- [330](<../references/301-400.md#ref-330>) · [Weak-to-strong generalization: Eliciting strong capabilities with weak supervision](<https://arxiv.org/abs/2312.09390>)
- [331](<../references/301-400.md#ref-331>) · [Learning to summarize with human feedback](../references/301-400.md#ref-331)
- [332](<../references/301-400.md#ref-332>) · [Constructive circuit amplification: Improving math reasoning in LLMs via targeted sub-network updates](<https://arxiv.org/abs/2512.16914>)
- [333](<../references/301-400.md#ref-333>) · [Memory-based model editing at scale](../references/301-400.md#ref-333)
- [334](<../references/301-400.md#ref-334>) · [Model spec midtraining: Improving how alignment training generalizes](<https://arxiv.org/abs/2605.02087>)
- [335](<../references/301-400.md#ref-335>) · [Condition monitoring of bearing damage in electromechanical drive systems by using motor current signals of electric motors: A benchmark data set for data-driven classification](../references/301-400.md#ref-335)
- [336](<../references/301-400.md#ref-336>) · [Qwen2.5 technical report](<https://arxiv.org/abs/2412.15115>)
- [337](<../references/301-400.md#ref-337>) · [Deepseekmath: Pushing the limits of mathematical reasoning in open language models](<https://arxiv.org/abs/2402.03300>)

</details>

## Figures and tables in the survey

<a id="fig7"></a>

### Figure 7 · Elicitation and control

Conceptual illustration.

<a id="table6"></a>

### Table 6 · Elicitation and control methods

<details>
<summary>References cited here (45)</summary>

- [011](<../references/001-100.md#ref-011>) · [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>)
- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [025](<../references/001-100.md#ref-025>) · [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>)
- [028](<../references/001-100.md#ref-028>) · [DoLa: Decoding by contrasting layers improves factuality in large language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>)
- [035](<../references/001-100.md#ref-035>) · [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>)
- [044](<../references/001-100.md#ref-044>) · [ReAct: Synergizing reasoning and acting in language models](<https://arxiv.org/abs/2210.03629>)
- [047](<../references/001-100.md#ref-047>) · [Training language models to follow instructions with human feedback](../references/001-100.md#ref-047)
- [062](<../references/001-100.md#ref-062>) · [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>)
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
- [088](<../references/001-100.md#ref-088>) · [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>)
- [089](<../references/001-100.md#ref-089>) · [Finetuned language models are zero-shot learners](<https://arxiv.org/abs/2109.01652>)
- [090](<../references/001-100.md#ref-090>) · [Direct preference optimization: Your language model is secretly a reward model](../references/001-100.md#ref-090)
- [160](<../references/101-200.md#ref-160>) · [Refusal in language models is mediated by a single direction](../references/101-200.md#ref-160)
- [164](<../references/101-200.md#ref-164>) · [Language models are few-shot learners](../references/101-200.md#ref-164)
- [181](<../references/101-200.md#ref-181>) · [No single neuron of failure: Distributed safety alignment against white-box attacks](<https://arxiv.org/abs/2608.01414>)
- [190](<../references/101-200.md#ref-190>) · [Large language models are zero-shot reasoners](../references/101-200.md#ref-190)
- [194](<../references/101-200.md#ref-194>) · [Interpreting GPT: The logit lens](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>)
- [251](<../references/201-300.md#ref-251>) · [Reflexion: Language agents with verbal reinforcement learning](../references/201-300.md#ref-251)
- [252](<../references/201-300.md#ref-252>) · [Mitigating object hallucinations in large vision-language models through visual contrastive decoding](../references/201-300.md#ref-252)
- [253](<../references/201-300.md#ref-253>) · [Self-consistency improves chain of thought reasoning in language models](<https://arxiv.org/abs/2203.11171>)
- [254](<../references/201-300.md#ref-254>) · [Let’s verify step by step](../references/201-300.md#ref-254)
- [255](<../references/201-300.md#ref-255>) · [CAMEL: Communicative agents for "mind" exploration of large language model society](../references/201-300.md#ref-255)
- [256](<../references/201-300.md#ref-256>) · [DNA: Uncovering universal latent forgery knowledge](<https://arxiv.org/abs/2601.22515>)
- [257](<../references/201-300.md#ref-257>) · [Latent anomaly knowledge excavation: Unveiling sparse sensitive neurons in vision-language models](<https://arxiv.org/abs/2604.07802>)
- [258](<../references/201-300.md#ref-258>) · [DINOv3 beats specialized detectors: A simple foundation model baseline for image forensics](<https://arxiv.org/abs/2604.16083>)
- [259](<../references/201-300.md#ref-259>) · [Representation engineering: A top-down approach to AI transparency](<https://arxiv.org/abs/2310.01405>)
- [260](<../references/201-300.md#ref-260>) · [TruthX: Alleviating hallucinations by editing large language models in truthful space](../references/201-300.md#ref-260)
- [261](<../references/201-300.md#ref-261>) · [Learning a generative meta-model of LLM activations](<https://proceedings.mlr.press/v306/luo26d.html>)
- [262](<../references/201-300.md#ref-262>) · [EmoRSS: Mitigating emotion-induced over-refusal in large language models](<https://arxiv.org/abs/2610.04998>)
- [263](<../references/201-300.md#ref-263>) · [SafeNexus: Discovering and steering modality-universal safety neurons in MLLMs](<https://arxiv.org/abs/2607.28969>)
- [264](<../references/201-300.md#ref-264>) · [Improving alignment and robustness with circuit breakers](../references/201-300.md#ref-264)
- [265](<../references/201-300.md#ref-265>) · [Safety kernel: Mechanistic alignment for cross-lingual defense in LLMs](<https://arxiv.org/abs/2610.24614>)
- [266](<../references/201-300.md#ref-266>) · [ACTR: Aligning thoughts and responses for multilingual safety in reasoning LLMs](<https://arxiv.org/abs/2609.37054>)
- [267](<../references/201-300.md#ref-267>) · [Rethinking RL for LLM reasoning: It’s sparse policy selection, not capability learning](<https://arxiv.org/abs/2605.06241>)

</details>

<a id="fig8"></a>

### Figure 8 · Readouts from frozen representations

Conceptual illustration.

<a id="fig9"></a>

### Figure 9 · Local and cross-layer interventions

Conceptual illustration.

---

[← Discovery and validation](03-discovery.md) · [Transfer and fusion →](05-transfer.md)
