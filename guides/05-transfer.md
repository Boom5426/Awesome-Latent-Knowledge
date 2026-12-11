[Overview](../README.md) · [References](../references/README.md)　|　**English** · [简体中文](05-transfer.zh-CN.md)

# 5. Transfer and Fusion of Latent Knowledge

A donor can cue an old answer, supply evidence for one item, or contribute a skill that carries over to new tasks. Reading the receiving side of an experiment means checking which system was tested, which components it needed at inference, and which original capabilities survived.

## Sections

- [5.1 · Identifying Reusable Knowledge and Complementary Sources](#sec-5-1)
- [5.2 · Aligning Representations and Components across Models](#sec-5-2)
- [5.3 · Testing How Target Models Use Transferred Information](#sec-5-3)
- [5.4 · Combining Knowledge Sources and Managing Interference](#sec-5-4)
- [5.5 · Preserving Existing Capabilities under Deployment Constraints](#sec-5-5)

## Selected studies

**[Hub-Spectral Activation of Latent Multimodal Knowledge](<https://arxiv.org/pdf/2609.17094>)** · [§5.2](#sec-5-2)  
Two modalities can be aligned for retrieval through their separate pairings with a shared third modality. Held-out retrieval tests whether the recovered correspondence is useful.

**[LLM Augmented LLMs: Expanding Capabilities through Composition](<https://arxiv.org/abs/2401.02412>)** · [§5.3](#sec-5-3)  
CALM connects frozen models through a learned interface. Success on new key-based expressions establishes what the connected pair can do with the donor present.

**[TIES-Merging: Resolving Interference When Merging Models](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>)** · [§5.4](#sec-5-4)  
TIES reduces interference between task updates by trimming small changes and resolving conflicting signs. The merged model’s task scores test which capabilities survive.

<a id="sec-5"></a>

## Chapter opening

<details>
<summary>Cited sources (7)</summary>

- [AxBench: Steering LLMs? even simple baselines outperform sparse autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>) · [Citation](../references/a-d.md#wu2025axbench)
- [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>) · [Citation](../references/e-h.md#akiba2025evolutionary)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [LLM augmented LLMs: Expanding capabilities through composition](<https://arxiv.org/abs/2401.02412>) · [Citation](../references/i-m.md#bansal2024llm)
- [Model merging in LLMs, MLLMs, and beyond: Methods, theories, applications, and opportunities](../references/i-m.md#yang2026mergingsurvey)
- [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [Citation](../references/n-r.md#cheng2026platoskey)
- [Wizardmath: Empowering mathematical reasoning for large language models via reinforced evol-instruct](../references/s-z.md#luo2025wizardmath)

</details>

<a id="sec-5-1"></a>

## 5.1 · Identifying Reusable Knowledge and Complementary Sources

Which part of a compound task can each source solve alone, and which part requires their combination?

<details>
<summary>Cited sources (29)</summary>

- [Beneath the surface of consistency: Exploring cross-lingual knowledge representation sharing in LLMs](../references/a-d.md#ifergan2025beneath)
- [Bring reason to vision: Understanding perception and reasoning through model merging](<https://arxiv.org/abs/2505.05464>) · [Citation](../references/a-d.md#chen2025bring)
- [Circuit component reuse across tasks in transformer language models](../references/a-d.md#merullo2024circuit)
- [Do VLMs share safety neurons across modalities?](<https://aclanthology.org/2026.emnlp-main.471/>) · [Citation](../references/a-d.md#li2026vlmsafety)
- [Editing models with task arithmetic](<https://arxiv.org/abs/2212.04089>) · [Citation](../references/e-h.md#ilharco2022editing)
- [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>) · [Citation](../references/e-h.md#akiba2025evolutionary)
- [Exploring and predicting transferability across NLP tasks](../references/e-h.md#vu2020exploring)
- [Finding skill neurons in pre-trained transformer-based language models](../references/e-h.md#wang2022finding)
- [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>) · [Citation](../references/e-h.md#fierro2024multilingual)
- [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>) · [Citation](../references/e-h.md#guo2026hub)
- [Language models are multilingual chain-of-thought reasoners](<https://arxiv.org/abs/2210.03057>) · [Citation](../references/i-m.md#shi2022language)
- [Language models can exploit cross-task in-context learning for data-scarce novel tasks](../references/i-m.md#chatterjee2024language)
- [Language representation projection: Can we transfer factual knowledge across languages in multilingual language models?](../references/i-m.md#xu2023language)
- [Language-specific neurons: The key to multilingual capabilities in large language models](../references/i-m.md#tang2024language)
- [LLM augmented LLMs: Expanding capabilities through composition](<https://arxiv.org/abs/2401.02412>) · [Citation](../references/i-m.md#bansal2024llm)
- [MergeBench: A benchmark for merging domain-specialized LLMs](../references/i-m.md#he2026mergebench)
- [One anchor for all: Unified multilingual and multimodal safety alignment for LVLMs](<https://arxiv.org/abs/2607.27917>) · [Citation](../references/n-r.md#shi2026one)
- [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [Citation](../references/n-r.md#cheng2026platoskey)
- [Predicting mergeability of language model domain experts](../references/n-r.md#dervishaj-etal-2026-predicting)
- [Refusal in language models is mediated by a single direction](../references/n-r.md#arditi2024refusal)
- [SafeNexus: Discovering and steering modality-universal safety neurons in MLLMs](<https://arxiv.org/abs/2607.28969>) · [Citation](../references/s-z.md#yu2026safenexus)
- [Safety kernel: Mechanistic alignment for cross-lingual defense in LLMs](<https://arxiv.org/abs/2610.24614>) · [Citation](../references/s-z.md#xie2026safety)
- [Task arithmetic in the tangent space: Improved editing of pre-trained models](../references/s-z.md#ortiz2023task)
- [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/s-z.md#wu2025semantic)
- [Towards interpretable sequence continuation: Analyzing shared circuits in large language models](../references/s-z.md#lan2024towards)
- [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>) · [Citation](../references/s-z.md#shi2026tracerouter)
- [What matters for model merging at scale?](<https://arxiv.org/abs/2410.03617>) · [Citation](../references/s-z.md#yadav2025mergingscale)
- [Who bridges safety? identifying and targeting cross-lingual shared safety pathways](<https://arxiv.org/abs/2608.09095>) · [Citation](../references/s-z.md#miao2026bridges)
- [Who transfers safety? identifying and targeting cross-lingual shared safety neurons](<https://arxiv.org/abs/2602.01283>) · [Citation](../references/s-z.md#zhang2026transfers)

</details>

<a id="sec-5-2"></a>

## 5.2 · Aligning Representations and Components across Models

Does a correspondence learned between two models' representations still match the intended feature on new inputs?

<details>
<summary>Cited sources (29)</summary>

- [Attention is all you need](<https://arxiv.org/abs/1706.03762>) · [Citation](../references/a-d.md#vaswani2023attentionneed)
- [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>) · [Citation](../references/a-d.md#geiger2025causal)
- [Convergent evolution: How different language models learn similar number representations](<https://arxiv.org/abs/2604.20817>) · [Citation](../references/a-d.md#lksurvey1x7)
- [Convergent learning: Do different neural networks learn the same representations?](<https://arxiv.org/abs/1511.07543>) · [Citation](../references/a-d.md#li2015convergent)
- [Cross-architecture model diffing with crosscoders: Unsupervised discovery of differences between LLMs](<https://arxiv.org/abs/2602.11729>) · [Citation](../references/a-d.md#jiralerspong2026diff)
- [Cross-lingual alignment without joint training: Do monolingual language models converge on universal representations?](../references/a-d.md#zhou2026monolingual)
- [Cross-model transferability among large language models on the Platonic representations of concepts](../references/a-d.md#huang2025cross)
- [Do LLMs and VLMs share neurons for inference? evidence and mechanisms of cross-modal transfer](<https://arxiv.org/abs/2602.19058>) · [Citation](../references/a-d.md#cui2026llms)
- [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>) · [Citation](../references/e-h.md#akiba2025evolutionary)
- [Functional alignment can mislead: Examining model stitching](../references/e-h.md#smith2025functional)
- [Git Re-Basin: Merging models modulo permutation symmetries](<https://arxiv.org/abs/2209.04836>) · [Citation](../references/e-h.md#ainsworth2022git)
- [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>) · [Citation](../references/e-h.md#guo2026hub)
- [Insights on representational similarity in neural networks with canonical correlation](../references/i-m.md#morcos2018insights)
- [Latent space translation via semantic alignment](../references/i-m.md#maiorca2023latent)
- [Mistral 7b](<https://arxiv.org/abs/2310.06825>) · [Citation](../references/i-m.md#jiang2023mistral7b)
- [Model fusion via optimal transport](../references/i-m.md#singh2020model)
- [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [Citation](../references/n-r.md#cheng2026platoskey)
- [Position: The Platonic Representation Hypothesis](<https://proceedings.mlr.press/v235/huh24a.html>) · [Citation](../references/n-r.md#huh2024platonic)
- [REPAIR: Renormalizing permuted activations for interpolation repair](<https://arxiv.org/abs/2211.08403>) · [Citation](../references/n-r.md#jordan2022repair)
- [Representational alignment across model layers and brain regions with multi-level optimal transport](../references/n-r.md#shah2026representational)
- [Revisiting the Platonic representation hypothesis: An Aristotelian view](<https://arxiv.org/abs/2602.14486>) · [Citation](../references/n-r.md#groger2026revisiting)
- [Similarity Analysis of Contextual Word Representation Models](<https://aclanthology.org/2020.acl-main.422/>) · [Citation](../references/s-z.md#wu2020similarity)
- [Similarity of neural network representations revisited](<https://proceedings.mlr.press/v97/kornblith19a.html>) · [Citation](../references/s-z.md#kornblith2019similarity)
- [Soft matching distance: A metric on neural representations that captures single-neuron tuning](../references/s-z.md#khosla2024soft)
- [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>) · [Citation](../references/s-z.md#dou2026superai)
- [SVCCA: Singular vector canonical correlation analysis for deep learning dynamics and interpretability](../references/s-z.md#raghu2017svcca)
- [Transport and merge: Cross-architecture merging for large language models](<https://arxiv.org/abs/2602.05495>) · [Citation](../references/s-z.md#cui2026transport)
- [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>) · [Citation](../references/s-z.md#alain2016understanding)
- [ZipIt! merging models from different tasks without training](../references/s-z.md#stoica2024zipit)

</details>

<a id="sec-5-3"></a>

## 5.3 · Testing How Target Models Use Transferred Information

Does the donor cue an old answer, supply a clue for this item, or help the recipient handle new items?

<details>
<summary>Cited sources (23)</summary>

- [Activation Space Interventions Can Be Transferred Between Large Language Models](<https://proceedings.mlr.press/v267/oozeer25a.html>) · [Citation](../references/a-d.md#oozeer2025interventions)
- [Bring reason to vision: Understanding perception and reasoning through model merging](<https://arxiv.org/abs/2505.05464>) · [Citation](../references/a-d.md#chen2025bring)
- [Cache-to-cache: Direct semantic communication between large language models](../references/a-d.md#fu2026cache)
- [Communicating Activations Between Language Model Agents](<https://proceedings.mlr.press/v267/ramesh25a.html>) · [Citation](../references/a-d.md#ramesh2025communicating)
- [CONTRANS: Weak-to-strong alignment engineering via concept transplantation](../references/a-d.md#dong2025contrans)
- [Cross-LoRA: A data-free LoRA transfer framework across heterogeneous LLMs](<https://arxiv.org/abs/2508.05232>) · [Citation](../references/a-d.md#xia2025cross)
- [Cross-model transferability among large language models on the Platonic representations of concepts](../references/a-d.md#huang2025cross)
- [Exploring models and data for image question answering](../references/e-h.md#ren2015exploring)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [Investigating cross-modal skill injection: Scenarios, methods, and hyperparameters](../references/i-m.md#xu-etal-2026-investigating-cross)
- [Latent space translation via semantic alignment](../references/i-m.md#maiorca2023latent)
- [Layer swapping for zero-shot cross-lingual transfer in large language models](../references/i-m.md#bandarkar2025layer)
- [LLM augmented LLMs: Expanding capabilities through composition](<https://arxiv.org/abs/2401.02412>) · [Citation](../references/i-m.md#bansal2024llm)
- [Mathvista: Evaluating mathematical reasoning of foundation models in visual contexts](../references/i-m.md#lu2024mathvista)
- [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>) · [Citation](../references/n-r.md#ghandeharioun2024patchscopes)
- [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [Citation](../references/n-r.md#cheng2026platoskey)
- [Revisiting model stitching to compare neural representations](../references/n-r.md#bansal2021revisiting)
- [SAVERA: Bridging frozen vision and language models via sparse alignment and visual evidence reuse](<https://arxiv.org/abs/2611.32828>) · [Citation](../references/s-z.md#shen2026savera)
- [StitchLLM: Serving LLMs, one block at a time](../references/s-z.md#hu2025stitchllm)
- [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>) · [Citation](../references/s-z.md#dou2026superai)
- [Transferring linear features across language models with model stitching](../references/s-z.md#chen2026transferring)
- [Transport and merge: Cross-architecture merging for large language models](<https://arxiv.org/abs/2602.05495>) · [Citation](../references/s-z.md#cui2026transport)
- [Transporting Task Vectors across Different Architectures without Training](<https://proceedings.mlr.press/v306/rinaldi26a.html>) · [Citation](../references/s-z.md#rinaldi2026theseus)

</details>

<a id="sec-5-4"></a>

## 5.4 · Combining Knowledge Sources and Managing Interference

When an expert joins a merge, which tasks improve and which previously compatible updates begin to interfere?

<details>
<summary>Cited sources (35)</summary>

- [A systematic study of in-the-wild model merging for large language models](<https://arxiv.org/abs/2511.21437>) · [Citation](../references/a-d.md#hitit2025systematic)
- [ACE-Merging: Data-free model merging with adaptive covariance estimation](<https://arxiv.org/abs/2603.02945>) · [Citation](../references/a-d.md#lksurvey2x9)
- [AdaMerging: Adaptive model merging for multi-task learning](../references/a-d.md#yang2024adamerging)
- [Branch-Train-MiX: Mixing expert LLMs into a mixture-of-experts LLM](<https://arxiv.org/abs/2403.07816>) · [Citation](../references/a-d.md#sukhbaatar2024btx)
- [CAT merging: A training-free approach for resolving conflicts in model merging](<https://proceedings.mlr.press/v267/sun25i.html>) · [Citation](../references/a-d.md#sun2025catmerging)
- [CollabEdit: Towards non-destructive collaborative knowledge editing](../references/a-d.md#zheng2025collabedit)
- [Completely derandomized self-adaptation in evolution strategies](../references/a-d.md#hansen2001completely)
- [Dataless Knowledge Fusion by Merging Weights of Language Models](<https://openreview.net/forum?id=FCnohuR6AnM>) · [Citation](../references/a-d.md#jin2023regmean)
- [Editing models with task arithmetic](<https://arxiv.org/abs/2212.04089>) · [Citation](../references/e-h.md#ilharco2022editing)
- [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>) · [Citation](../references/e-h.md#akiba2025evolutionary)
- [Language models are multilingual chain-of-thought reasoners](<https://arxiv.org/abs/2210.03057>) · [Citation](../references/i-m.md#shi2022language)
- [Language Models are Super Mario: Absorbing Abilities from Homologous Models as a Free Lunch](<https://proceedings.mlr.press/v235/yu24p.html>) · [Citation](../references/i-m.md#yu2024dare)
- [LoRA: Low-rank adaptation of large language models](<https://arxiv.org/abs/2106.09685>) · [Citation](../references/i-m.md#hu2021lora)
- [LoraRetriever: Input-aware LoRA retrieval and composition for mixed tasks in the wild](../references/i-m.md#zhao2024loraretriever)
- [Merging generated and retrieved knowledge for open-domain QA](../references/i-m.md#zhang2023combo)
- [Merging models with Fisher-weighted averaging](../references/i-m.md#matena2022fisher)
- [Model merging in LLMs, MLLMs, and beyond: Methods, theories, applications, and opportunities](../references/i-m.md#yang2026mergingsurvey)
- [No task left behind: Isotropic model merging with common and task-specific subspaces](<https://proceedings.mlr.press/v267/marczak25a.html>) · [Citation](../references/n-r.md#marczak2025isotropic)
- [On emergent capabilities and model merging](<https://arxiv.org/abs/2609.24504>) · [Citation](../references/n-r.md#zhou2026emergentmerge)
- [Orthogonal model merging](<https://arxiv.org/abs/2602.05943>) · [Citation](../references/n-r.md#lksurvey2x20)
- [Outrageously large neural networks: The sparsely-gated mixture-of-experts layer](<https://arxiv.org/abs/1701.06538>) · [Citation](../references/n-r.md#shazeer2017outrageously)
- [Representation surgery for multi-task model merging](<https://proceedings.mlr.press/v235/yang24t.html>) · [Citation](../references/n-r.md#yang2024surgery)
- [Representation surgery in model merging with probabilistic modeling](../references/n-r.md#wei2025representation)
- [Rich knowledge sources bring complex knowledge conflicts: Recalibrating models to reflect conflicting evidence](../references/n-r.md#chen2022rich)
- [SimMerge: Learning to select merge operators from similarity signals](<https://arxiv.org/abs/2601.09473>) · [Citation](../references/s-z.md#bolton2026simmerge)
- [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>) · [Citation](../references/s-z.md#dou2026superai)
- [Switch transformers: Scaling to trillion parameter models with simple and efficient sparsity](../references/s-z.md#fedus2022switch)
- [Task singular vectors: Reducing task interference in model merging](../references/s-z.md#gargiulo2025task)
- [Task-driven subspace decomposition for knowledge sharing and isolation in LoRA-based continual learning](<https://arxiv.org/abs/2603.00191>) · [Citation](../references/s-z.md#lksurvey1x8)
- [TIES-Merging: Resolving interference when merging models](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>) · [Citation](../references/s-z.md#yadav2023ties)
- [Training verifiers to solve math word problems](<https://arxiv.org/abs/2110.14168>) · [Citation](../references/s-z.md#cobbe2021training)
- [Transport and merge: Cross-architecture merging for large language models](<https://arxiv.org/abs/2602.05495>) · [Citation](../references/s-z.md#cui2026transport)
- [Transporting Task Vectors across Different Architectures without Training](<https://proceedings.mlr.press/v306/rinaldi26a.html>) · [Citation](../references/s-z.md#rinaldi2026theseus)
- [Twin-Merging: Dynamic integration of modular expertise in model merging](../references/s-z.md#lu2024twin)
- [What matters for model merging at scale?](<https://arxiv.org/abs/2410.03617>) · [Citation](../references/s-z.md#yadav2025mergingscale)

</details>

<a id="sec-5-5"></a>

## 5.5 · Preserving Existing Capabilities under Deployment Constraints

After merging or compression, which items can the deployed model still solve from the set it originally got right?

<details>
<summary>Cited sources (38)</summary>

- [A simple and effective pruning approach for large language models](../references/a-d.md#sun2024simple)
- [A study on hidden layer distillation for large language model pre-training](<https://arxiv.org/abs/2605.11513>) · [Citation](../references/a-d.md#lksurvey2x25)
- [Accuracy is not all you need](../references/a-d.md#dutta2024accuracy)
- [BARQ: Balanced codebook refinement for low-bit LLM quantization](<https://arxiv.org/abs/2610.04490>) · [Citation](../references/a-d.md#cui2026barq)
- [Beyond outliers: A data-free layer-wise mixed-precision quantization approach driven by numerical and structural dual-sensitivity](<https://arxiv.org/abs/2603.17354>) · [Citation](../references/a-d.md#lksurvey1x10)
- [Branch-Train-MiX: Mixing expert LLMs into a mixture-of-experts LLM](<https://arxiv.org/abs/2403.07816>) · [Citation](../references/a-d.md#sukhbaatar2024btx)
- [Can a language model learn facts continually in its weights?](<https://arxiv.org/abs/2607.11020>) · [Citation](../references/a-d.md#o2026can)
- [Continual memorization of factoids in language models](<https://arxiv.org/abs/2411.07175>) · [Citation](../references/a-d.md#chen2024continual)
- [Distilling the knowledge in a neural network](<https://arxiv.org/abs/1503.02531>) · [Citation](../references/a-d.md#hinton2015distilling)
- [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>) · [Citation](../references/e-h.md#akiba2025evolutionary)
- [GPTQ: Accurate post-training quantization for generative pre-trained transformers](<https://arxiv.org/abs/2210.17323>) · [Citation](../references/e-h.md#frantar2022gptq)
- [Intermediate-task transfer learning with pretrained language models: When and why does it work?](../references/i-m.md#pruksachatkun2020intermediate)
- [Knowledge fusion of large language models](../references/i-m.md#wan2024fusellm)
- [Language models are few-shot learners](../references/i-m.md#brown2020language)
- [Language models are multilingual chain-of-thought reasoners](<https://arxiv.org/abs/2210.03057>) · [Citation](../references/i-m.md#shi2022language)
- [Like what you like: Knowledge distill via neuron selectivity transfer](<https://arxiv.org/abs/1707.01219>) · [Citation](../references/i-m.md#huang2017like)
- [LoRA learns less and forgets less](<https://arxiv.org/abs/2405.09673>) · [Citation](../references/i-m.md#biderman2024lora)
- [Measuring massive multitask language understanding](<https://arxiv.org/abs/2009.03300>) · [Citation](../references/i-m.md#hendrycks2020measuring)
- [MergeBench: A benchmark for merging domain-specialized LLMs](../references/i-m.md#he2026mergebench)
- [MiniLM: Deep self-attention distillation for task-agnostic compression of pre-trained transformers](../references/i-m.md#wang2020minilm)
- [Model soups: averaging weights of multiple fine-tuned models improves accuracy without increasing inference time](../references/i-m.md#wortsman2022model)
- [On-policy distillation](<https://thinkingmachines.ai/blog/on-policy-distillation/>) · [Citation](../references/n-r.md#lu2025onpolicy)
- [On-policy distillation teaches new skills but not new knowledge](<https://arxiv.org/abs/2610.09639>) · [Citation](../references/n-r.md#tang2026policy)
- [Popular knowledge propagates more errors in LLM knowledge updating](<https://arxiv.org/abs/2609.08067>) · [Citation](../references/n-r.md#zhang2026factprop)
- [Rewarded soups: towards Pareto-optimal alignment by interpolating weights fine-tuned on diverse rewards](../references/n-r.md#rame2023rewarded)
- [Robust fine-tuning of zero-shot models](../references/n-r.md#wortsman2022robust)
- [Ruler: What’s the real context size of your long-context language models?](<https://arxiv.org/abs/2404.06654>) · [Citation](../references/n-r.md#hsieh2024ruler)
- [SmolLM3: Smol, multilingual, long-context reasoner](<https://huggingface.co/blog/smollm3>) · [Citation](../references/s-z.md#bakouch2025smollm3)
- [SparseGPT: Massive language models can be accurately pruned in one-shot](../references/s-z.md#frantar2023sparsegpt)
- [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>) · [Citation](../references/s-z.md#dou2026superai)
- [The cost of compression: Investigating the impact of compression on parametric knowledge in language models](../references/s-z.md#namburi2023cost)
- [The cost of down-scaling language models: Fact recall deteriorates before in-context learning](<https://arxiv.org/abs/2310.04680>) · [Citation](../references/s-z.md#jin2023cost)
- [TOFU: A task of fictitious unlearning for LLMs](<https://arxiv.org/abs/2401.06121>) · [Citation](../references/s-z.md#maini2024tofu)
- [Towards cross-tokenizer distillation: the universal logit distillation loss for LLMs](<https://arxiv.org/abs/2402.12030>) · [Citation](../references/s-z.md#boizard2025uld)
- [Twin-Merging: Dynamic integration of modular expertise in model merging](../references/s-z.md#lu2024twin)
- [Unveiling and addressing pseudo forgetting in large language models](../references/s-z.md#sun2025unveiling)
- [Viewpoint robust knowledge distillation for accelerating vehicle re-identification](../references/s-z.md#xie2021viewpoint)
- [What matters for model merging at scale?](<https://arxiv.org/abs/2410.03617>) · [Citation](../references/s-z.md#yadav2025mergingscale)

</details>

## Figures and tables in the survey

<a id="fig10"></a>

### Figure 10 · Transfer and fusion

<details>
<summary>Cited sources (2)</summary>

- [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>) · [Citation](../references/e-h.md#akiba2025evolutionary)
- [Wizardmath: Empowering mathematical reasoning for large language models via reinforced evol-instruct](../references/s-z.md#luo2025wizardmath)

</details>

<a id="table7"></a>

### Table 7 · Transfer, fusion, and retention

<details>
<summary>Cited sources (37)</summary>

- [A simple and effective pruning approach for large language models](../references/a-d.md#sun2024simple)
- [ACE-Merging: Data-free model merging with adaptive covariance estimation](<https://arxiv.org/abs/2603.02945>) · [Citation](../references/a-d.md#lksurvey2x9)
- [AdaMerging: Adaptive model merging for multi-task learning](../references/a-d.md#yang2024adamerging)
- [BARQ: Balanced codebook refinement for low-bit LLM quantization](<https://arxiv.org/abs/2610.04490>) · [Citation](../references/a-d.md#cui2026barq)
- [Cache-to-cache: Direct semantic communication between large language models](../references/a-d.md#fu2026cache)
- [CollabEdit: Towards non-destructive collaborative knowledge editing](../references/a-d.md#zheng2025collabedit)
- [Command-V: Training-free representation finetuning transfer](../references/a-d.md#wang2026command)
- [Communicating Activations Between Language Model Agents](<https://proceedings.mlr.press/v267/ramesh25a.html>) · [Citation](../references/a-d.md#ramesh2025communicating)
- [CONTRANS: Weak-to-strong alignment engineering via concept transplantation](../references/a-d.md#dong2025contrans)
- [Cross-LoRA: A data-free LoRA transfer framework across heterogeneous LLMs](<https://arxiv.org/abs/2508.05232>) · [Citation](../references/a-d.md#xia2025cross)
- [Dataless Knowledge Fusion by Merging Weights of Language Models](<https://openreview.net/forum?id=FCnohuR6AnM>) · [Citation](../references/a-d.md#jin2023regmean)
- [Distilling the knowledge in a neural network](<https://arxiv.org/abs/1503.02531>) · [Citation](../references/a-d.md#hinton2015distilling)
- [Editing models with task arithmetic](<https://arxiv.org/abs/2212.04089>) · [Citation](../references/e-h.md#ilharco2022editing)
- [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>) · [Citation](../references/e-h.md#akiba2025evolutionary)
- [Git Re-Basin: Merging models modulo permutation symmetries](<https://arxiv.org/abs/2209.04836>) · [Citation](../references/e-h.md#ainsworth2022git)
- [GPTQ: Accurate post-training quantization for generative pre-trained transformers](<https://arxiv.org/abs/2210.17323>) · [Citation](../references/e-h.md#frantar2022gptq)
- [Knowledge fusion of large language models](../references/i-m.md#wan2024fusellm)
- [Language Models are Super Mario: Absorbing Abilities from Homologous Models as a Free Lunch](<https://proceedings.mlr.press/v235/yu24p.html>) · [Citation](../references/i-m.md#yu2024dare)
- [LLM augmented LLMs: Expanding capabilities through composition](<https://arxiv.org/abs/2401.02412>) · [Citation](../references/i-m.md#bansal2024llm)
- [MiniLM: Deep self-attention distillation for task-agnostic compression of pre-trained transformers](../references/i-m.md#wang2020minilm)
- [Model fusion via optimal transport](../references/i-m.md#singh2020model)
- [Model soups: averaging weights of multiple fine-tuned models improves accuracy without increasing inference time](../references/i-m.md#wortsman2022model)
- [On-policy distillation teaches new skills but not new knowledge](<https://arxiv.org/abs/2610.09639>) · [Citation](../references/n-r.md#tang2026policy)
- [Orthogonal model merging](<https://arxiv.org/abs/2602.05943>) · [Citation](../references/n-r.md#lksurvey2x20)
- [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [Citation](../references/n-r.md#cheng2026platoskey)
- [Revisiting model stitching to compare neural representations](../references/n-r.md#bansal2021revisiting)
- [SAVERA: Bridging frozen vision and language models via sparse alignment and visual evidence reuse](<https://arxiv.org/abs/2611.32828>) · [Citation](../references/s-z.md#shen2026savera)
- [SparseGPT: Massive language models can be accurately pruned in one-shot](../references/s-z.md#frantar2023sparsegpt)
- [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>) · [Citation](../references/s-z.md#dou2026superai)
- [SVCCA: Singular vector canonical correlation analysis for deep learning dynamics and interpretability](../references/s-z.md#raghu2017svcca)
- [Task-driven subspace decomposition for knowledge sharing and isolation in LoRA-based continual learning](<https://arxiv.org/abs/2603.00191>) · [Citation](../references/s-z.md#lksurvey1x8)
- [TIES-Merging: Resolving interference when merging models](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>) · [Citation](../references/s-z.md#yadav2023ties)
- [TinyBERT: Distilling BERT for natural language understanding](../references/s-z.md#jiao2020tinybert)
- [Towards cross-tokenizer distillation: the universal logit distillation loss for LLMs](<https://arxiv.org/abs/2402.12030>) · [Citation](../references/s-z.md#boizard2025uld)
- [Transport and merge: Cross-architecture merging for large language models](<https://arxiv.org/abs/2602.05495>) · [Citation](../references/s-z.md#cui2026transport)
- [Transporting Task Vectors across Different Architectures without Training](<https://proceedings.mlr.press/v306/rinaldi26a.html>) · [Citation](../references/s-z.md#rinaldi2026theseus)
- [ZipIt! merging models from different tasks without training](../references/s-z.md#stoica2024zipit)

</details>

<a id="fig11"></a>

### Figure 11 · Cross-model alignment

<details>
<summary>Cited sources (6)</summary>

- [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>) · [Citation](../references/e-h.md#guo2026hub)
- [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [Citation](../references/n-r.md#cheng2026platoskey)
- [Representational alignment across model layers and brain regions with multi-level optimal transport](../references/n-r.md#shah2026representational)
- [Similarity of neural network representations revisited](<https://proceedings.mlr.press/v97/kornblith19a.html>) · [Citation](../references/s-z.md#kornblith2019similarity)
- [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>) · [Citation](../references/s-z.md#dou2026superai)
- [Transport and merge: Cross-architecture merging for large language models](<https://arxiv.org/abs/2602.05495>) · [Citation](../references/s-z.md#cui2026transport)

</details>

<a id="fig12"></a>

### Figure 12 · Source contributions and interference

<details>
<summary>Cited sources (6)</summary>

- [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>) · [Citation](../references/e-h.md#akiba2025evolutionary)
- [Language models are multilingual chain-of-thought reasoners](<https://arxiv.org/abs/2210.03057>) · [Citation](../references/i-m.md#shi2022language)
- [Malaymmlu: A multitask benchmark for the low-resource malay language](../references/i-m.md#poh2024malaymmlu)
- [Model soups: averaging weights of multiple fine-tuned models improves accuracy without increasing inference time](../references/i-m.md#wortsman2022model)
- [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>) · [Citation](../references/s-z.md#dou2026superai)
- [Transport and merge: Cross-architecture merging for large language models](<https://arxiv.org/abs/2602.05495>) · [Citation](../references/s-z.md#cui2026transport)

</details>

---

[← Elicitation and control](04-elicitation.md) · [Evaluation of knowledge and capabilities →](06-evaluation.md)
