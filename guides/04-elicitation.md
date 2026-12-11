[Overview](../README.md) · [References](../references/README.md)　|　**English** · [简体中文](04-elicitation.zh-CN.md)

# 4. Elicitation and Control of Latent Knowledge

A prompt, a trained readout, and an internal intervention can all improve accuracy. They give the system different information and change different parts of it. The comparison turns on what the original checkpoint could already do, which examples or labels the method adds, and where the resulting behavior resides.

## Sections

- [4.1 · Eliciting Knowledge through Prompting and Decoding](#sec-4-1)
- [4.2 · Building Task Readouts for Frozen Representations](#sec-4-2)
- [4.3 · Intervening on Neurons, Features, and Subspaces](#sec-4-3)
- [4.4 · Controlling Information Flow across Layers](#sec-4-4)
- [4.5 · Eliciting and Acquiring Knowledge through Training](#sec-4-5)

## Selected studies

**[DoLa: Decoding by Contrasting Layers Improves Factuality in Large Language Models](<https://arxiv.org/abs/2309.03883>)** · [§4.1](#sec-4-1)  
Contrasting token predictions from earlier and later layers changes which answer is generated while keeping model weights fixed.

**[Eliciting Latent Predictions from Transformers with the Tuned Lens](<https://arxiv.org/abs/2303.08112>)** · [§4.2](#sec-4-2)  
A learned affine map converts each layer’s hidden state into a vocabulary prediction. Its agreement with the final output measures what that fitted readout can recover.

**[AxBench: Steering LLMs? Even Simple Baselines Outperform Sparse Autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>)** · [§4.3](#sec-4-3)  
On the Gemma 2 models tested, mean activation differences detected concepts well, while direct prompting led the steering baselines. Detection and control call for separate comparisons.

<a id="sec-4"></a>

## Chapter opening

<details>
<summary>Cited sources (9)</summary>

- [DoLa: Decoding by contrasting layers improves factuality in large language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>) · [Citation](../references/a-d.md#chuang2024dola)
- [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>) · [Citation](../references/e-h.md#mallen2023eliciting)
- [Finetuned language models are zero-shot learners](<https://arxiv.org/abs/2109.01652>) · [Citation](../references/e-h.md#wei2021finetuned)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [Inference-time intervention: Eliciting truthful answers from a language model](../references/i-m.md#li2023inference)
- [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/i-m.md#orgad2025llms)
- [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>) · [Citation](../references/i-m.md#meng2022mass)
- [SUPERB: Speech processing universal performance benchmark](<https://arxiv.org/abs/2105.01051>) · [Citation](../references/s-z.md#yang2021superb)
- [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>) · [Citation](../references/s-z.md#shi2026tracerouter)

</details>

<a id="sec-4-1"></a>

## 4.1 · Eliciting Knowledge through Prompting and Decoding

Does a prompt or decoding rule selected on one set of facts improve recall on new facts without supplying the answers?

<details>
<summary>Cited sources (42)</summary>

- [A prompt pattern catalog to enhance prompt engineering with ChatGPT](<https://arxiv.org/abs/2302.11382>) · [Citation](../references/a-d.md#white2023prompt)
- [A survey on large language model based autonomous agents](../references/a-d.md#wang2024survey)
- [Activation steering decoding: Mitigating hallucination in large vision-language models through bidirectional hidden state intervention](../references/a-d.md#su2025activation)
- [ACTR: Aligning thoughts and responses for multilingual safety in reasoning LLMs](<https://arxiv.org/abs/2609.37054>) · [Citation](../references/a-d.md#zhang2026actr)
- [Arn: Analogical reasoning on narratives](../references/a-d.md#sourati2024arn)
- [AtomThink: Multimodal slow thinking with atomic step reasoning](../references/a-d.md#xiang2026atomthink)
- [AutoGen: Enabling next-gen LLM applications via multi-agent conversation](<https://arxiv.org/abs/2308.08155>) · [Citation](../references/a-d.md#wu2023autogen)
- [CAMEL: Communicative agents for "mind" exploration of large language model society](../references/a-d.md#li2023camel)
- [Chain-of-thought prompting elicits reasoning in large language models](../references/a-d.md#wei2022chain)
- [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>) · [Citation](../references/a-d.md#shi2026correct)
- [Does understanding inform generation in unified multimodal models? from analysis to path forward](../references/a-d.md#niu2026does)
- [DoLa: Decoding by contrasting layers improves factuality in large language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>) · [Citation](../references/a-d.md#chuang2024dola)
- [Emergent analogical reasoning in large language models](../references/e-h.md#webb2023emergent)
- [EmoRSS: Mitigating emotion-induced over-refusal in large language models](<https://arxiv.org/abs/2610.04998>) · [Citation](../references/e-h.md#miao2026emorss)
- [EviCast: Forecasting retrieval gains through shared response calibration](<https://arxiv.org/abs/2611.02387>) · [Citation](../references/e-h.md#wang2026evicast)
- [Function vectors in large language models](<https://arxiv.org/abs/2310.15213>) · [Citation](../references/e-h.md#todd2024function)
- [Graph of thoughts: Solving elaborate problems with large language models](../references/e-h.md#besta2024graph)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [Human analogical guidance amplifies LLM performance through cross-domain knowledge activation](../references/e-h.md#larraz2026human)
- [In-context learning and induction heads](<https://arxiv.org/abs/2209.11895>) · [Citation](../references/i-m.md#olsson2022context)
- [In-context learning creates task vectors](../references/i-m.md#hendel2023context)
- [Knowledge boundary of large language models: A survey](<https://aclanthology.org/2025.acl-long.256/>) · [Citation](../references/i-m.md#li2025knowledge)
- [Label words are anchors: An information flow perspective for understanding in-context learning](../references/i-m.md#wang2023label)
- [Language models are few-shot learners](../references/i-m.md#brown2020language)
- [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>) · [Citation](../references/i-m.md#petroni2019language)
- [Language models don’t always say what they think: Unfaithful explanations in chain-of-thought prompting](../references/i-m.md#turpin2023language)
- [Large language models as analogical reasoners](../references/i-m.md#yasunaga2024large)
- [Larger language models do in-context learning differently](<https://arxiv.org/abs/2303.03846>) · [Citation](../references/i-m.md#wei2023largericl)
- [Let’s verify step by step](../references/i-m.md#lightman2024verify)
- [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>) · [Citation](../references/i-m.md#elazar2021consistency)
- [Measuring mathematical problem solving with the math dataset](<https://arxiv.org/abs/2103.03874>) · [Citation](../references/i-m.md#hendrycks2021measuring)
- [Mitigating object hallucinations in large vision-language models through visual contrastive decoding](../references/i-m.md#leng2024vcd)
- [Navigate through enigmatic labyrinth a survey of chain of thought reasoning: Advances, frontiers and future](../references/n-r.md#chu2024navigate)
- [Pre-train, prompt, and predict: A systematic survey of prompting methods in natural language processing](../references/n-r.md#liu2023pre)
- [ReAct: Synergizing reasoning and acting in language models](<https://arxiv.org/abs/2210.03629>) · [Citation](../references/n-r.md#yao2023react)
- [Reasoning or reciting? exploring the capabilities and limitations of language models through counterfactual tasks](../references/n-r.md#wu2024reasoning)
- [Reflexion: Language agents with verbal reinforcement learning](../references/n-r.md#shinn2023reflexion)
- [Rethinking the role of demonstrations: What makes in-context learning work?](<https://doi.org/10.18653/v1/2022.emnlp-main.759>) · [Citation](../references/n-r.md#min2022demonstrations)
- [Scaling LLM test-time compute optimally can be more effective than scaling parameters for reasoning](../references/s-z.md#snell2025compute)
- [Self-consistency improves chain of thought reasoning in language models](<https://arxiv.org/abs/2203.11171>) · [Citation](../references/s-z.md#wang2022self)
- [The curious case of neural text degeneration](<https://arxiv.org/abs/1904.09751>) · [Citation](../references/s-z.md#holtzman2019curious)
- [Tree of thoughts: Deliberate problem solving with large language models](../references/s-z.md#yao2023tree)

</details>

<a id="sec-4-2"></a>

## 4.2 · Building Task Readouts for Frozen Representations

With the encoder frozen, which labels or paired examples does a new readout need to make useful predictions?

<details>
<summary>Cited sources (40)</summary>

- [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/a-d.md#elazar2021amnesic)
- [ContractLens: Latent security knowledge for malicious smart contract detection](<https://arxiv.org/abs/2610.04992>) · [Citation](../references/a-d.md#miao2026contractlens)
- [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>) · [Citation](../references/a-d.md#hewitt2019designing)
- [DGS-Net: Distillation-guided gradient surgery for CLIP fine-tuning in AI-generated image detection](<https://arxiv.org/abs/2511.13108>) · [Citation](../references/a-d.md#lksurvey2x12)
- [Dinov3](<https://arxiv.org/abs/2508.10104>) · [Citation](../references/a-d.md#simeoni2025dinov3)
- [DINOv3 beats specialized detectors: A simple foundation model baseline for image forensics](<https://arxiv.org/abs/2604.16083>) · [Citation](../references/a-d.md#bui2026dinov3)
- [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>) · [Citation](../references/a-d.md#burns2022discovering)
- [DNA: Uncovering universal latent forgery knowledge](<https://arxiv.org/abs/2601.22515>) · [Citation](../references/a-d.md#dou2026dna)
- [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>) · [Citation](../references/e-h.md#belrose2023eliciting)
- [Finding neurons in a haystack: Case studies with sparse probing](<https://openreview.net/forum?id=JYs1R9IMJr>) · [Citation](../references/e-h.md#gurnee2023finding)
- [Foundation visual encoders are secretly few-shot anomaly detectors](../references/e-h.md#zhai2026foundation)
- [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>) · [Citation](../references/e-h.md#guo2026hub)
- [Imagebind one embedding space to bind them all](../references/i-m.md#girdhar2023imagebind)
- [Information-theoretic probing for linguistic structure](../references/i-m.md#pimentel2020information)
- [Information-theoretic probing with minimum description length](<https://aclanthology.org/2020.emnlp-main.14/>) · [Citation](../references/i-m.md#voita2020information)
- [Interpreting GPT: The logit lens](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>) · [Citation](../references/i-m.md#nostalgebraist2020logitlens)
- [Language models implement simple Word2Vec-style vector arithmetic](../references/i-m.md#merullo2024language)
- [Language models represent space and time](<https://arxiv.org/abs/2310.02207>) · [Citation](../references/i-m.md#gurnee2024language)
- [Languagebind: Extending video-language pretraining to n-modality by language-based semantic alignment](../references/i-m.md#zhu2024languagebind)
- [Latent anomaly knowledge excavation: Unveiling sparse sensitive neurons in vision-language models](<https://arxiv.org/abs/2604.07802>) · [Citation](../references/i-m.md#li2026latent)
- [Learning transferable visual models from natural language supervision](<https://arxiv.org/abs/2103.00020>) · [Citation](../references/i-m.md#radford2021learning)
- [Linearity of relation decoding in transformer language models](../references/i-m.md#hernandez2024linearity)
- [LLM safety from within: Detecting harmful content with internal representations](../references/i-m.md#jiao2026llm)
- [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/i-m.md#orgad2025llms)
- [LoRA: Low-rank adaptation of large language models](<https://arxiv.org/abs/2106.09685>) · [Citation](../references/i-m.md#hu2021lora)
- [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>) · [Citation](../references/n-r.md#ghandeharioun2024patchscopes)
- [PRAM: Activating latent multimodal knowledge through partwise reasoning](<https://arxiv.org/abs/2611.34640>) · [Citation](../references/n-r.md#chen2026pramactivatinglatentmultimodal)
- [Probing the 3D awareness of visual foundation models](<https://arxiv.org/abs/2404.08636>) · [Citation](../references/n-r.md#el2024probing)
- [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/n-r.md#ravichander2021probing)
- [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [Citation](../references/s-z.md#huben2024sparse)
- [SUPERB: Speech processing universal performance benchmark](<https://arxiv.org/abs/2105.01051>) · [Citation](../references/s-z.md#yang2021superb)
- [The geometry of truth: Emergent linear structure in large language model representations of true/false datasets](<https://arxiv.org/abs/2310.06824>) · [Citation](../references/s-z.md#marks2023geometry)
- [The internal state of an LLM knows when it’s lying](../references/s-z.md#azaria2023internal)
- [The linear representation hypothesis and the geometry of large language models](<https://arxiv.org/abs/2311.03658>) · [Citation](../references/s-z.md#park2023linear)
- [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/s-z.md#wu2025semantic)
- [Transformer visualization via dictionary learning: contextualized embedding as a linear superposition of transformer factors](../references/s-z.md#yun2021dictionary)
- [TruthX: Alleviating hallucinations by editing large language models in truthful space](../references/s-z.md#zhang-etal-2024-truthx)
- [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>) · [Citation](../references/s-z.md#alain2016understanding)
- [V-FIND: Revealing the intrinsic forgery knowledge encoded in video forgery detectors](<https://arxiv.org/abs/2608.03008>) · [Citation](../references/s-z.md#kan2026v)
- [What you can cram into a single $&!#* vector: Probing sentence embeddings for linguistic properties](<https://aclanthology.org/P18-1198/>) · [Citation](../references/s-z.md#conneau2018cramsinglevectorprobing)

</details>

<a id="sec-4-3"></a>

## 4.3 · Intervening on Neurons, Features, and Subspaces

Does an activation direction that detects a concept also control how the model expresses it?

<details>
<summary>Cited sources (57)</summary>

- [Activation scaling for steering and interpreting language models](../references/a-d.md#stoehr2024activation)
- [Activation steering for masked diffusion language models](<https://arxiv.org/abs/2512.24143>) · [Citation](../references/a-d.md#shnaidman2025activation)
- [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/a-d.md#elazar2021amnesic)
- [Analysing the safety pitfalls of steering vectors](../references/a-d.md#li2026analysing)
- [ASGuard: Activation-scaling guard to mitigate targeted jailbreaking attack](../references/a-d.md#park2026asguard)
- [AxBench: Steering LLMs? even simple baselines outperform sparse autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>) · [Citation](../references/a-d.md#wu2025axbench)
- [Bbq: A hand-built bias benchmark for question answering](../references/a-d.md#parrish2022bbq)
- [CAST: Mitigating object hallucination in large vision-language models via caption-guided visual attention steering](<https://arxiv.org/abs/2605.04641>) · [Citation](../references/a-d.md#li2026cast)
- [Causal activation steering via sparse mediation](../references/a-d.md#doan2026causal)
- [Cross-lingual activation steering for multilingual language models](<https://arxiv.org/abs/2601.16390>) · [Citation](../references/a-d.md#pokharel2026cross)
- [Depth-wise activation steering for honest language models](<https://arxiv.org/abs/2512.07667>) · [Citation](../references/a-d.md#goral2025depth)
- [Discovering and causally validating emotion-sensitive neurons in large audio-language models](../references/a-d.md#zhao2026discovering)
- [Does localization inform editing? surprising differences in causality-based localization vs. knowledge editing in language models](../references/a-d.md#hase2023does)
- [Enhancing chain-of-thought reasoning via neuron activation differential analysis](../references/e-h.md#tang2025enhancing)
- [Evaluating and steering modality preferences in multi-modal LLMs](<https://proceedings.mlr.press/v306/zhang26ed.html>) · [Citation](../references/e-h.md#chen2025modality)
- [Evaluating feature steering: A case study in mitigating social biases](<https://www.anthropic.com/research/evaluating-feature-steering>) · [Citation](../references/e-h.md#durmus2024steering)
- [Explorations of self-repair in language models](<https://arxiv.org/abs/2402.15390>) · [Citation](../references/e-h.md#rushing2024explorations)
- [Finding skill neurons in pre-trained transformer-based language models](../references/e-h.md#wang2022finding)
- [Function vectors in large language models](<https://arxiv.org/abs/2310.15213>) · [Citation](../references/e-h.md#todd2024function)
- [Gemma 2: Improving open language models at a practical size](<https://arxiv.org/abs/2408.00118>) · [Citation](../references/e-h.md#team2024gemma)
- [Global evolutionary steering: Refining activation steering control via cross-layer consistency](<https://arxiv.org/abs/2603.12298>) · [Citation](../references/e-h.md#jiang2026global)
- [H-Neurons: On the existence, impact, and origin of hallucination-associated neurons in LLMs](<https://arxiv.org/abs/2512.01797>) · [Citation](../references/e-h.md#gao2025h)
- [Imitating the truth: Attention-aware truth-guided enhancement for hallucination mitigation in large vision-language models](../references/i-m.md#ren2026imitating)
- [In-context learning creates task vectors](../references/i-m.md#hendel2023context)
- [Inference-time intervention: Eliciting truthful answers from a language model](../references/i-m.md#li2023inference)
- [Is this the subspace you are looking for? an interpretability illusion for subspace activation patching](../references/i-m.md#makelov2024subspace)
- [Knowledge neurons in pretrained transformers](<https://aclanthology.org/2022.acl-long.581/>) · [Citation](../references/i-m.md#dai2022knowledge)
- [LEACE: Perfect linear concept erasure in closed form](../references/i-m.md#belrose2023leace)
- [Learning a generative meta-model of LLM activations](<https://proceedings.mlr.press/v306/luo26d.html>) · [Citation](../references/i-m.md#luo2026learning)
- [LLMs encode harmfulness and refusal separately](../references/i-m.md#zhao2025harmrefusal)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [Manifold steering reveals the shared geometry of neural network representation and behavior](<https://arxiv.org/abs/2605.05115>) · [Citation](../references/i-m.md#wurgaft2026manifold)
- [Memory injections: Correcting multi-hop reasoning failures during inference in transformer-based language models](../references/i-m.md#sakarvadia2023memory)
- [On relation-specific neurons in large language models](../references/n-r.md#liu2025relation)
- [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>) · [Citation](../references/n-r.md#ghandeharioun2024patchscopes)
- [Personalized steering of large language models: Versatile steering vectors through bi-directional preference optimization](../references/n-r.md#cao2024personalized)
- [Preserve or modify? context-aware evaluation for balancing preservation and modification in text-guided image editing](../references/n-r.md#kim2025preserve)
- [ReFT: Representation finetuning for language models](../references/n-r.md#wu2024reft)
- [Refusal in language models is mediated by a single direction](../references/n-r.md#arditi2024refusal)
- [Repetition neurons: How do language models produce repetitions?](../references/n-r.md#hiraoka2025repetition)
- [Representation engineering: A top-down approach to AI transparency](<https://arxiv.org/abs/2310.01405>) · [Citation](../references/n-r.md#zou2023representation)
- [SafeNexus: Discovering and steering modality-universal safety neurons in MLLMs](<https://arxiv.org/abs/2607.28969>) · [Citation](../references/s-z.md#yu2026safenexus)
- [Scaling monosemanticity: Extracting interpretable features from Claude 3 Sonnet](<https://arxiv.org/abs/2605.29358>) · [Citation](../references/s-z.md#templeton2026scaling)
- [Separating tongue from thought: Activation patching reveals language-agnostic concept representations in transformers](../references/s-z.md#dumas2025separating)
- [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [Citation](../references/s-z.md#huben2024sparse)
- [Steering language models with activation engineering](<https://arxiv.org/abs/2308.10248>) · [Citation](../references/s-z.md#turner2023steering)
- [Steering Llama 2 via contrastive activation addition](../references/s-z.md#rimsky2024steering)
- [Steering LVLMs via sparse autoencoder for hallucination mitigation](<https://arxiv.org/abs/2505.16146>) · [Citation](../references/s-z.md#hua2025steering)
- [Steering off course: Reliability challenges in steering language models](../references/s-z.md#da2025steering)
- [Strengthening target-language features: SAE-based steering for multilingual inference](<https://arxiv.org/abs/2608.04904>) · [Citation](../references/s-z.md#wang2026strengthening)
- [The cylindrical representation hypothesis for language model steering](<https://proceedings.mlr.press/v306/gao26al.html>) · [Citation](../references/s-z.md#gao2026cylindrical)
- [The hydra effect: Emergent self-repair in language model computations](<https://arxiv.org/abs/2307.15771>) · [Citation](../references/s-z.md#mcgrath2023hydra)
- [Towards best practices of activation patching in language models: Metrics and methods](../references/s-z.md#zhang2024patching)
- [Towards understanding safety alignment: A mechanistic perspective from safety neurons](../references/s-z.md#chen2026towards)
- [Toy models of superposition](<https://arxiv.org/abs/2209.10652>) · [Citation](../references/s-z.md#elhage2022toy)
- [TruthX: Alleviating hallucinations by editing large language models in truthful space](../references/s-z.md#zhang-etal-2024-truthx)
- [YaPO: Learnable sparse activation steering vectors for domain adaptation](../references/s-z.md#bounhar2026yapo)

</details>

<a id="sec-4-4"></a>

## 4.4 · Controlling Information Flow across Layers

Can routing a fact to an earlier layer make it available in time for the next inference step?

<details>
<summary>Cited sources (34)</summary>

- [Activation steering decoding: Mitigating hallucination in large vision-language models through bidirectional hidden state intervention](../references/a-d.md#su2025activation)
- [CAST: Mitigating object hallucination in large vision-language models via caption-guided visual attention steering](<https://arxiv.org/abs/2605.04641>) · [Citation](../references/a-d.md#li2026cast)
- [Characterizing mechanisms for factual recall in language models](../references/a-d.md#yu2023factualrecall)
- [CircuitSteer: Geometrically aligned multi-layer steering via sparse autoencoder circuits](<https://arxiv.org/abs/2608.05732>) · [Citation](../references/a-d.md#saadatinia2026circuitsteer)
- [DeepSeek-V3 technical report](<https://arxiv.org/abs/2412.19437>) · [Citation](../references/a-d.md#liu2024deepseek)
- [Depth-wise activation steering for honest language models](<https://arxiv.org/abs/2512.07667>) · [Citation](../references/a-d.md#goral2025depth)
- [Dissecting recall of factual associations in auto-regressive language models](../references/a-d.md#geva2023dissecting)
- [Dynamic multimodal activation steering for hallucination mitigation in large vision-language models](<https://arxiv.org/abs/2602.21704>) · [Citation](../references/a-d.md#yin2026dynamic)
- [Evaluating and steering modality preferences in multi-modal LLMs](<https://proceedings.mlr.press/v306/zhang26ed.html>) · [Citation](../references/e-h.md#chen2025modality)
- [Global evolutionary steering: Refining activation steering control via cross-layer consistency](<https://arxiv.org/abs/2603.12298>) · [Citation](../references/e-h.md#jiang2026global)
- [Hopping too late: Exploring the limitations of large language models on multi-hop queries](../references/e-h.md#biran2024hopping)
- [Hypothesis testing the circuit hypothesis in llms](../references/e-h.md#shi2024hypothesis)
- [Improving alignment and robustness with circuit breakers](../references/i-m.md#zou2024circuitbreakers)
- [Interpretability in the wild: a circuit for indirect object identification in GPT-2 small](<https://arxiv.org/abs/2211.00593>) · [Citation](../references/i-m.md#wang2022interpretability)
- [Knowledge circuits in pretrained transformers](../references/i-m.md#yao2024knowledgecircuits)
- [Moving the safety barrier: Dynamic routing adaptive alignment against white-box attacks](<https://arxiv.org/abs/2608.02674>) · [Citation](../references/i-m.md#li2026moving)
- [Multi-property steering of large language models with dynamic activation composition](../references/i-m.md#scalena2024multi)
- [No single neuron of failure: Distributed safety alignment against white-box attacks](<https://arxiv.org/abs/2608.01414>) · [Citation](../references/n-r.md#xie2026no)
- [One anchor for all: Unified multilingual and multimodal safety alignment for LVLMs](<https://arxiv.org/abs/2607.27917>) · [Citation](../references/n-r.md#shi2026one)
- [Outrageously large neural networks: The sparsely-gated mixture-of-experts layer](<https://arxiv.org/abs/1701.06538>) · [Citation](../references/n-r.md#shazeer2017outrageously)
- [Precise shield: Explaining and aligning VLLM safety via neuron-level guidance](<https://arxiv.org/abs/2604.08881>) · [Citation](../references/n-r.md#shi2026precise)
- [Pythia: A suite for analyzing large language models across training and scaling](../references/n-r.md#biderman2023pythia)
- [Revisiting the robust alignment of circuit breakers](<https://arxiv.org/abs/2407.15902>) · [Citation](../references/n-r.md#schwinn2024revisiting)
- [Rich knowledge sources bring complex knowledge conflicts: Recalibrating models to reflect conflicting evidence](../references/n-r.md#chen2022rich)
- [SafeNeuron: Neuron-level safety alignment for large language models](<https://arxiv.org/abs/2602.12158>) · [Citation](../references/s-z.md#wang2026safeneuron)
- [Safety layers in aligned large language models: The key to LLM security](../references/s-z.md#li2025safety)
- [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [Citation](../references/s-z.md#marks2025sparse)
- [Steering knowledge selection behaviours in LLMs via SAE-based representation engineering](../references/s-z.md#zhao2025steering)
- [Steering vector fields for context-aware inference-time control in large language models](<https://arxiv.org/abs/2602.01654>) · [Citation](../references/s-z.md#li2026steering)
- [Switch transformers: Scaling to trillion parameter models with simple and efficient sparsity](../references/s-z.md#fedus2022switch)
- [The hydra effect: Emergent self-repair in language model computations](<https://arxiv.org/abs/2307.15771>) · [Citation](../references/s-z.md#mcgrath2023hydra)
- [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>) · [Citation](../references/s-z.md#shi2026tracerouter)
- [What happens inside agent memory? circuit analysis from emergence to diagnosis](<https://arxiv.org/abs/2605.03354>) · [Citation](../references/s-z.md#mao2026happens)
- [Who bridges safety? identifying and targeting cross-lingual shared safety pathways](<https://arxiv.org/abs/2608.09095>) · [Citation](../references/s-z.md#miao2026bridges)

</details>

<a id="sec-4-5"></a>

## 4.5 · Eliciting and Acquiring Knowledge through Training

Could the earlier checkpoint solve the problem under another access condition, and what new information did training supply?

<details>
<summary>Cited sources (34)</summary>

- [A mechanistic understanding of alignment algorithms: A case study on DPO and toxicity](<https://arxiv.org/abs/2401.01967>) · [Citation](../references/a-d.md#lee2024mechanistic)
- [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/a-d.md#elazar2021amnesic)
- [Condition monitoring of bearing damage in electromechanical drive systems by using motor current signals of electric motors: A benchmark data set for data-driven classification](../references/a-d.md#lessmeier2016condition)
- [Constructive circuit amplification: Improving math reasoning in LLMs via targeted sub-network updates](<https://arxiv.org/abs/2512.16914>) · [Citation](../references/a-d.md#prakash2025constructive)
- [Deepseekmath: Pushing the limits of mathematical reasoning in open language models](<https://arxiv.org/abs/2402.03300>) · [Citation](../references/a-d.md#shao2024deepseekmath)
- [Direct preference optimization: Your language model is secretly a reward model](../references/a-d.md#rafailov2023direct)
- [Does reinforcement learning really incentivize reasoning capacity in LLMs beyond the base model?](../references/a-d.md#yue2025rlvr)
- [Editing factual knowledge in language models](../references/e-h.md#de2021editing)
- [Evaluating and steering modality preferences in multi-modal LLMs](<https://proceedings.mlr.press/v306/zhang26ed.html>) · [Citation](../references/e-h.md#chen2025modality)
- [Fast model editing at scale](<https://arxiv.org/abs/2110.11309>) · [Citation](../references/e-h.md#mitchell2021fast)
- [Finetuned language models are zero-shot learners](<https://arxiv.org/abs/2109.01652>) · [Citation](../references/e-h.md#wei2021finetuned)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>) · [Citation](../references/i-m.md#petroni2019language)
- [Learning to summarize with human feedback](../references/i-m.md#stiennon2020learning)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [LoRA learns less and forgets less](<https://arxiv.org/abs/2405.09673>) · [Citation](../references/i-m.md#biderman2024lora)
- [LoRA: Low-rank adaptation of large language models](<https://arxiv.org/abs/2106.09685>) · [Citation](../references/i-m.md#hu2021lora)
- [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>) · [Citation](../references/i-m.md#meng2022mass)
- [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>) · [Citation](../references/i-m.md#elazar2021consistency)
- [Memory-based model editing at scale](../references/i-m.md#mitchell2022serac)
- [Model spec midtraining: Improving how alignment training generalizes](<https://arxiv.org/abs/2605.02087>) · [Citation](../references/i-m.md#lksurvey2x26)
- [Physics-informed machine learning](../references/n-r.md#karniadakis2021physics)
- [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/n-r.md#ravichander2021probing)
- [Programming by backprop: An instruction is worth 100 examples when finetuning LLMs](../references/n-r.md#cook2026programming)
- [ProRL: Prolonged reinforcement learning expands reasoning boundaries in large language models](../references/n-r.md#liu2026prorl)
- [Qwen2.5 technical report](<https://arxiv.org/abs/2412.15115>) · [Citation](../references/n-r.md#qwen2025qwen25technicalreport)
- [ReFT: Representation finetuning for language models](../references/n-r.md#wu2024reft)
- [Rethinking RL for LLM reasoning: It’s sparse policy selection, not capability learning](<https://arxiv.org/abs/2605.06241>) · [Citation](../references/n-r.md#akgul2026rethinking)
- [Training a helpful and harmless assistant with reinforcement learning from human feedback](<https://arxiv.org/abs/2204.05862>) · [Citation](../references/s-z.md#bai2022training)
- [Training language models to follow instructions with human feedback](../references/s-z.md#ouyang2022training)
- [Training large language models to reason in a continuous latent space](<https://arxiv.org/abs/2412.06769>) · [Citation](../references/s-z.md#hao2024training)
- [Unveiling and addressing pseudo forgetting in large language models](../references/s-z.md#sun2025unveiling)
- [Weak-to-strong generalization: Eliciting strong capabilities with weak supervision](<https://arxiv.org/abs/2312.09390>) · [Citation](../references/s-z.md#burns2024weak)
- [Who bridges safety? identifying and targeting cross-lingual shared safety pathways](<https://arxiv.org/abs/2608.09095>) · [Citation](../references/s-z.md#miao2026bridges)

</details>

## Figures and tables in the survey

<a id="fig7"></a>

### Figure 7 · Elicitation and control

<a id="table6"></a>

### Table 6 · Elicitation and control methods

<details>
<summary>Cited sources (45)</summary>

- [ACTR: Aligning thoughts and responses for multilingual safety in reasoning LLMs](<https://arxiv.org/abs/2609.37054>) · [Citation](../references/a-d.md#zhang2026actr)
- [CAMEL: Communicative agents for "mind" exploration of large language model society](../references/a-d.md#li2023camel)
- [Chain-of-thought prompting elicits reasoning in large language models](../references/a-d.md#wei2022chain)
- [ContractLens: Latent security knowledge for malicious smart contract detection](<https://arxiv.org/abs/2610.04992>) · [Citation](../references/a-d.md#miao2026contractlens)
- [DINOv3 beats specialized detectors: A simple foundation model baseline for image forensics](<https://arxiv.org/abs/2604.16083>) · [Citation](../references/a-d.md#bui2026dinov3)
- [Direct preference optimization: Your language model is secretly a reward model](../references/a-d.md#rafailov2023direct)
- [DNA: Uncovering universal latent forgery knowledge](<https://arxiv.org/abs/2601.22515>) · [Citation](../references/a-d.md#dou2026dna)
- [DoLa: Decoding by contrasting layers improves factuality in large language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>) · [Citation](../references/a-d.md#chuang2024dola)
- [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>) · [Citation](../references/e-h.md#belrose2023eliciting)
- [EmoRSS: Mitigating emotion-induced over-refusal in large language models](<https://arxiv.org/abs/2610.04998>) · [Citation](../references/e-h.md#miao2026emorss)
- [Finetuned language models are zero-shot learners](<https://arxiv.org/abs/2109.01652>) · [Citation](../references/e-h.md#wei2021finetuned)
- [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>) · [Citation](../references/e-h.md#guo2026hub)
- [Improving alignment and robustness with circuit breakers](../references/i-m.md#zou2024circuitbreakers)
- [Inference-time intervention: Eliciting truthful answers from a language model](../references/i-m.md#li2023inference)
- [Interpreting GPT: The logit lens](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>) · [Citation](../references/i-m.md#nostalgebraist2020logitlens)
- [Language models are few-shot learners](../references/i-m.md#brown2020language)
- [Large language models are zero-shot reasoners](../references/i-m.md#kojima2022large)
- [Latent anomaly knowledge excavation: Unveiling sparse sensitive neurons in vision-language models](<https://arxiv.org/abs/2604.07802>) · [Citation](../references/i-m.md#li2026latent)
- [LEACE: Perfect linear concept erasure in closed form](../references/i-m.md#belrose2023leace)
- [Learning a generative meta-model of LLM activations](<https://proceedings.mlr.press/v306/luo26d.html>) · [Citation](../references/i-m.md#luo2026learning)
- [Let’s verify step by step](../references/i-m.md#lightman2024verify)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>) · [Citation](../references/i-m.md#meng2022mass)
- [Mitigating object hallucinations in large vision-language models through visual contrastive decoding](../references/i-m.md#leng2024vcd)
- [Moving the safety barrier: Dynamic routing adaptive alignment against white-box attacks](<https://arxiv.org/abs/2608.02674>) · [Citation](../references/i-m.md#li2026moving)
- [No single neuron of failure: Distributed safety alignment against white-box attacks](<https://arxiv.org/abs/2608.01414>) · [Citation](../references/n-r.md#xie2026no)
- [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>) · [Citation](../references/n-r.md#ghandeharioun2024patchscopes)
- [PRAM: Activating latent multimodal knowledge through partwise reasoning](<https://arxiv.org/abs/2611.34640>) · [Citation](../references/n-r.md#chen2026pramactivatinglatentmultimodal)
- [ReAct: Synergizing reasoning and acting in language models](<https://arxiv.org/abs/2210.03629>) · [Citation](../references/n-r.md#yao2023react)
- [Reflexion: Language agents with verbal reinforcement learning](../references/n-r.md#shinn2023reflexion)
- [ReFT: Representation finetuning for language models](../references/n-r.md#wu2024reft)
- [Refusal in language models is mediated by a single direction](../references/n-r.md#arditi2024refusal)
- [Representation engineering: A top-down approach to AI transparency](<https://arxiv.org/abs/2310.01405>) · [Citation](../references/n-r.md#zou2023representation)
- [Rethinking RL for LLM reasoning: It’s sparse policy selection, not capability learning](<https://arxiv.org/abs/2605.06241>) · [Citation](../references/n-r.md#akgul2026rethinking)
- [SafeNexus: Discovering and steering modality-universal safety neurons in MLLMs](<https://arxiv.org/abs/2607.28969>) · [Citation](../references/s-z.md#yu2026safenexus)
- [Safety kernel: Mechanistic alignment for cross-lingual defense in LLMs](<https://arxiv.org/abs/2610.24614>) · [Citation](../references/s-z.md#xie2026safety)
- [Self-consistency improves chain of thought reasoning in language models](<https://arxiv.org/abs/2203.11171>) · [Citation](../references/s-z.md#wang2022self)
- [Steering language models with activation engineering](<https://arxiv.org/abs/2308.10248>) · [Citation](../references/s-z.md#turner2023steering)
- [Steering Llama 2 via contrastive activation addition](../references/s-z.md#rimsky2024steering)
- [SUPERB: Speech processing universal performance benchmark](<https://arxiv.org/abs/2105.01051>) · [Citation](../references/s-z.md#yang2021superb)
- [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>) · [Citation](../references/s-z.md#shi2026tracerouter)
- [Training language models to follow instructions with human feedback](../references/s-z.md#ouyang2022training)
- [Tree of thoughts: Deliberate problem solving with large language models](../references/s-z.md#yao2023tree)
- [TruthX: Alleviating hallucinations by editing large language models in truthful space](../references/s-z.md#zhang-etal-2024-truthx)
- [V-FIND: Revealing the intrinsic forgery knowledge encoded in video forgery detectors](<https://arxiv.org/abs/2608.03008>) · [Citation](../references/s-z.md#kan2026v)

</details>

<a id="fig8"></a>

### Figure 8 · Readouts from frozen representations

<a id="fig9"></a>

### Figure 9 · Local and cross-layer interventions

---

[← Discovery and validation](03-discovery.md) · [Transfer and fusion →](05-transfer.md)
