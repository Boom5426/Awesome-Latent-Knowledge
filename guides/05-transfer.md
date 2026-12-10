[Survey guide](../README.md) · [中文导航](../README.zh-CN.md) · [Reference index](../references/README.md)

# 5. Transfer and Fusion of Latent Knowledge

**迁移与融合** · 接收模型在新样本上能做什么？推理时是否仍依赖供体？

A donor can cue an old answer, supply evidence for one item, or contribute a skill that carries over to new tasks. Reading the receiving side of an experiment means checking which system was tested, which components it needed at inference, and which original capabilities survived.

把供体换掉、撤去或换一道新题，有助于区分唤起旧答案、提供当前线索与复用可迁移的能力。

## Sections

- [5.1 · Identifying Reusable Knowledge and Complementary Sources](#sec-5-1)
- [5.2 · Aligning Representations and Components across Models](#sec-5-2)
- [5.3 · Testing How Target Models Use Transferred Information](#sec-5-3)
- [5.4 · Combining Knowledge Sources and Managing Interference](#sec-5-4)
- [5.5 · Preserving Existing Capabilities under Deployment Constraints](#sec-5-5)

## Start with these readings

**[Hub-Spectral Activation of Latent Multimodal Knowledge](<https://arxiv.org/pdf/2609.17094>)** · [§5.2](#sec-5-2)  
Two modalities can be aligned for retrieval through their separate pairings with a shared third modality. Held-out retrieval tests whether the recovered correspondence is useful.

**[LLM Augmented LLMs: Expanding Capabilities through Composition](<https://arxiv.org/abs/2401.02412>)** · [§5.3](#sec-5-3)  
CALM connects frozen models through a learned interface. Success on new key-based expressions establishes what the connected pair can do with the donor present.

**[TIES-Merging: Resolving Interference When Merging Models](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>)** · [§5.4](#sec-5-4)  
TIES reduces interference between task updates by trimming small changes and resolving conflicting signs. The merged model’s task scores test which capabilities survive.

<a id="sec-5"></a>

## Chapter opening

<details>
<summary>References cited here (7)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [021](<../references/001-100.md#ref-021>) · [Model merging in LLMs, MLLMs, and beyond: Methods, theories, applications, and opportunities](../references/001-100.md#ref-021)
- [030](<../references/001-100.md#ref-030>) · [AxBench: Steering LLMs? even simple baselines outperform sparse autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>)
- [032](<../references/001-100.md#ref-032>) · [LLM augmented LLMs: Expanding capabilities through composition](<https://arxiv.org/abs/2401.02412>)
- [033](<../references/001-100.md#ref-033>) · [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [037](<../references/001-100.md#ref-037>) · [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>)
- [338](<../references/301-400.md#ref-338>) · [Wizardmath: Empowering mathematical reasoning for large language models via reinforced evol-instruct](../references/301-400.md#ref-338)

</details>

<a id="sec-5-1"></a>

## 5.1 · Identifying Reusable Knowledge and Complementary Sources

Which part of a compound task can each source solve alone, and which part requires their combination?  
复合任务中的哪些步骤可由各供体独立完成，哪些需要组合它们的能力？

<details>
<summary>References cited here (29)</summary>

- [011](<../references/001-100.md#ref-011>) · [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>)
- [032](<../references/001-100.md#ref-032>) · [LLM augmented LLMs: Expanding capabilities through composition](<https://arxiv.org/abs/2401.02412>)
- [033](<../references/001-100.md#ref-033>) · [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [035](<../references/001-100.md#ref-035>) · [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>)
- [037](<../references/001-100.md#ref-037>) · [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>)
- [060](<../references/001-100.md#ref-060>) · [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>)
- [092](<../references/001-100.md#ref-092>) · [Editing models with task arithmetic](<https://arxiv.org/abs/2212.04089>)
- [093](<../references/001-100.md#ref-093>) · [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/001-100.md#ref-093)
- [094](<../references/001-100.md#ref-094>) · [Language representation projection: Can we transfer factual knowledge across languages in multilingual language models?](../references/001-100.md#ref-094)
- [095](<../references/001-100.md#ref-095>) · [Predicting mergeability of language model domain experts](../references/001-100.md#ref-095)
- [118](<../references/101-200.md#ref-118>) · [MergeBench: A benchmark for merging domain-specialized LLMs](../references/101-200.md#ref-118)
- [160](<../references/101-200.md#ref-160>) · [Refusal in language models is mediated by a single direction](../references/101-200.md#ref-160)
- [211](<../references/201-300.md#ref-211>) · [Who bridges safety? identifying and targeting cross-lingual shared safety pathways](<https://arxiv.org/abs/2608.09095>)
- [220](<../references/201-300.md#ref-220>) · [Beneath the surface of consistency: Exploring cross-lingual knowledge representation sharing in LLMs](../references/201-300.md#ref-220)
- [226](<../references/201-300.md#ref-226>) · [Finding skill neurons in pre-trained transformer-based language models](../references/201-300.md#ref-226)
- [227](<../references/201-300.md#ref-227>) · [Language-specific neurons: The key to multilingual capabilities in large language models](../references/201-300.md#ref-227)
- [236](<../references/201-300.md#ref-236>) · [Towards interpretable sequence continuation: Analyzing shared circuits in large language models](../references/201-300.md#ref-236)
- [238](<../references/201-300.md#ref-238>) · [Circuit component reuse across tasks in transformer language models](../references/201-300.md#ref-238)
- [242](<../references/201-300.md#ref-242>) · [Who transfers safety? identifying and targeting cross-lingual shared safety neurons](<https://arxiv.org/abs/2602.01283>)
- [263](<../references/201-300.md#ref-263>) · [SafeNexus: Discovering and steering modality-universal safety neurons in MLLMs](<https://arxiv.org/abs/2607.28969>)
- [265](<../references/201-300.md#ref-265>) · [Safety kernel: Mechanistic alignment for cross-lingual defense in LLMs](<https://arxiv.org/abs/2610.24614>)
- [325](<../references/301-400.md#ref-325>) · [One anchor for all: Unified multilingual and multimodal safety alignment for LVLMs](<https://arxiv.org/abs/2607.27917>)
- [339](<../references/301-400.md#ref-339>) · [Bring reason to vision: Understanding perception and reasoning through model merging](<https://arxiv.org/abs/2505.05464>)
- [340](<../references/301-400.md#ref-340>) · [What matters for model merging at scale?](<https://arxiv.org/abs/2410.03617>)
- [341](<../references/301-400.md#ref-341>) · [Do VLMs share safety neurons across modalities?](<https://aclanthology.org/2026.emnlp-main.471/>)
- [342](<../references/301-400.md#ref-342>) · [Language models can exploit cross-task in-context learning for data-scarce novel tasks](../references/301-400.md#ref-342)
- [343](<../references/301-400.md#ref-343>) · [Exploring and predicting transferability across NLP tasks](../references/301-400.md#ref-343)
- [344](<../references/301-400.md#ref-344>) · [Task arithmetic in the tangent space: Improved editing of pre-trained models](../references/301-400.md#ref-344)
- [345](<../references/301-400.md#ref-345>) · [Language models are multilingual chain-of-thought reasoners](<https://arxiv.org/abs/2210.03057>)

</details>

<a id="sec-5-2"></a>

## 5.2 · Aligning Representations and Components across Models

Does a correspondence learned between two models' representations still match the intended feature on new inputs?  
在两个模型的表征之间学到的对应关系，换一组输入后还能匹配到目标特征吗？

<details>
<summary>References cited here (29)</summary>

- [010](<../references/001-100.md#ref-010>) · [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [024](<../references/001-100.md#ref-024>) · [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>)
- [033](<../references/001-100.md#ref-033>) · [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [035](<../references/001-100.md#ref-035>) · [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>)
- [036](<../references/001-100.md#ref-036>) · [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>)
- [037](<../references/001-100.md#ref-037>) · [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>)
- [096](<../references/001-100.md#ref-096>) · [Git Re-Basin: Merging models modulo permutation symmetries](<https://arxiv.org/abs/2209.04836>)
- [097](<../references/001-100.md#ref-097>) · [Transport and merge: Cross-architecture merging for large language models](<https://arxiv.org/abs/2602.05495>)
- [098](<../references/001-100.md#ref-098>) · [ZipIt! merging models from different tasks without training](../references/001-100.md#ref-098)
- [111](<../references/101-200.md#ref-111>) · [Similarity of neural network representations revisited](<https://proceedings.mlr.press/v97/kornblith19a.html>)
- [346](<../references/301-400.md#ref-346>) · [Latent space translation via semantic alignment](../references/301-400.md#ref-346)
- [347](<../references/301-400.md#ref-347>) · [Mistral 7b](<https://arxiv.org/abs/2310.06825>)
- [348](<../references/301-400.md#ref-348>) · [Model fusion via optimal transport](../references/301-400.md#ref-348)
- [354](<../references/301-400.md#ref-354>) · [SVCCA: Singular vector canonical correlation analysis for deep learning dynamics and interpretability](../references/301-400.md#ref-354)
- [366](<../references/301-400.md#ref-366>) · [Convergent learning: Do different neural networks learn the same representations?](<https://arxiv.org/abs/1511.07543>)
- [367](<../references/301-400.md#ref-367>) · [Do LLMs and VLMs share neurons for inference? evidence and mechanisms of cross-modal transfer](<https://arxiv.org/abs/2602.19058>)
- [368](<../references/301-400.md#ref-368>) · [Similarity Analysis of Contextual Word Representation Models](<https://aclanthology.org/2020.acl-main.422/>)
- [369](<../references/301-400.md#ref-369>) · [Insights on representational similarity in neural networks with canonical correlation](../references/301-400.md#ref-369)
- [370](<../references/301-400.md#ref-370>) · [Representational alignment across model layers and brain regions with multi-level optimal transport](../references/301-400.md#ref-370)
- [371](<../references/301-400.md#ref-371>) · [REPAIR: Renormalizing permuted activations for interpolation repair](<https://arxiv.org/abs/2211.08403>)
- [372](<../references/301-400.md#ref-372>) · [Soft matching distance: A metric on neural representations that captures single-neuron tuning](../references/301-400.md#ref-372)
- [373](<../references/301-400.md#ref-373>) · [Revisiting the Platonic representation hypothesis: An Aristotelian view](<https://arxiv.org/abs/2602.14486>)
- [374](<../references/301-400.md#ref-374>) · [Cross-architecture model diffing with crosscoders: Unsupervised discovery of differences between LLMs](<https://arxiv.org/abs/2602.11729>)
- [375](<../references/301-400.md#ref-375>) · [Convergent evolution: How different language models learn similar number representations](<https://arxiv.org/abs/2604.20817>)
- [376](<../references/301-400.md#ref-376>) · [Position: The Platonic Representation Hypothesis](<https://proceedings.mlr.press/v235/huh24a.html>)
- [377](<../references/301-400.md#ref-377>) · [Attention is all you need](<https://arxiv.org/abs/1706.03762>)
- [378](<../references/301-400.md#ref-378>) · [Cross-model transferability among large language models on the Platonic representations of concepts](../references/301-400.md#ref-378)
- [379](<../references/301-400.md#ref-379>) · [Functional alignment can mislead: Examining model stitching](../references/301-400.md#ref-379)
- [380](<../references/301-400.md#ref-380>) · [Cross-lingual alignment without joint training: Do monolingual language models converge on universal representations?](../references/301-400.md#ref-380)

</details>

<a id="sec-5-3"></a>

## 5.3 · Testing How Target Models Use Transferred Information

Does the donor cue an old answer, supply a clue for this item, or help the recipient handle new items?  
供体是在唤起已有答案、给当前样本补充线索，还是帮助接收模型处理新样本？

<details>
<summary>References cited here (23)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [032](<../references/001-100.md#ref-032>) · [LLM augmented LLMs: Expanding capabilities through composition](<https://arxiv.org/abs/2401.02412>)
- [033](<../references/001-100.md#ref-033>) · [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [034](<../references/001-100.md#ref-034>) · [Communicating Activations Between Language Model Agents](<https://proceedings.mlr.press/v267/ramesh25a.html>)
- [036](<../references/001-100.md#ref-036>) · [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>)
- [062](<../references/001-100.md#ref-062>) · [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>)
- [097](<../references/001-100.md#ref-097>) · [Transport and merge: Cross-architecture merging for large language models](<https://arxiv.org/abs/2602.05495>)
- [099](<../references/001-100.md#ref-099>) · [SAVERA: Bridging frozen vision and language models via sparse alignment and visual evidence reuse](<https://arxiv.org/abs/2611.32828>)
- [100](<../references/001-100.md#ref-100>) · [CONTRANS: Weak-to-strong alignment engineering via concept transplantation](../references/001-100.md#ref-100)
- [339](<../references/301-400.md#ref-339>) · [Bring reason to vision: Understanding perception and reasoning through model merging](<https://arxiv.org/abs/2505.05464>)
- [346](<../references/301-400.md#ref-346>) · [Latent space translation via semantic alignment](../references/301-400.md#ref-346)
- [349](<../references/301-400.md#ref-349>) · [Revisiting model stitching to compare neural representations](../references/301-400.md#ref-349)
- [350](<../references/301-400.md#ref-350>) · [Transporting Task Vectors across Different Architectures without Training](<https://proceedings.mlr.press/v306/rinaldi26a.html>)
- [351](<../references/301-400.md#ref-351>) · [Cache-to-cache: Direct semantic communication between large language models](../references/301-400.md#ref-351)
- [353](<../references/301-400.md#ref-353>) · [Cross-LoRA: A data-free LoRA transfer framework across heterogeneous LLMs](<https://arxiv.org/abs/2508.05232>)
- [378](<../references/301-400.md#ref-378>) · [Cross-model transferability among large language models on the Platonic representations of concepts](../references/301-400.md#ref-378)
- [381](<../references/301-400.md#ref-381>) · [Exploring models and data for image question answering](../references/301-400.md#ref-381)
- [382](<../references/301-400.md#ref-382>) · [Transferring linear features across language models with model stitching](../references/301-400.md#ref-382)
- [383](<../references/301-400.md#ref-383>) · [Activation Space Interventions Can Be Transferred Between Large Language Models](<https://proceedings.mlr.press/v267/oozeer25a.html>)
- [384](<../references/301-400.md#ref-384>) · [Investigating cross-modal skill injection: Scenarios, methods, and hyperparameters](../references/301-400.md#ref-384)
- [385](<../references/301-400.md#ref-385>) · [Mathvista: Evaluating mathematical reasoning of foundation models in visual contexts](../references/301-400.md#ref-385)
- [386](<../references/301-400.md#ref-386>) · [StitchLLM: Serving LLMs, one block at a time](../references/301-400.md#ref-386)
- [387](<../references/301-400.md#ref-387>) · [Layer swapping for zero-shot cross-lingual transfer in large language models](../references/301-400.md#ref-387)

</details>

<a id="sec-5-4"></a>

## 5.4 · Combining Knowledge Sources and Managing Interference

When an expert joins a merge, which tasks improve and which previously compatible updates begin to interfere?  
融合中加入一个专家模型后，哪些任务变好，哪些原本相容的更新开始相互干扰？

<details>
<summary>References cited here (35)</summary>

- [021](<../references/001-100.md#ref-021>) · [Model merging in LLMs, MLLMs, and beyond: Methods, theories, applications, and opportunities](../references/001-100.md#ref-021)
- [036](<../references/001-100.md#ref-036>) · [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>)
- [037](<../references/001-100.md#ref-037>) · [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>)
- [086](<../references/001-100.md#ref-086>) · [Switch transformers: Scaling to trillion parameter models with simple and efficient sparsity](../references/001-100.md#ref-086)
- [091](<../references/001-100.md#ref-091>) · [LoRA: Low-rank adaptation of large language models](<https://arxiv.org/abs/2106.09685>)
- [092](<../references/001-100.md#ref-092>) · [Editing models with task arithmetic](<https://arxiv.org/abs/2212.04089>)
- [097](<../references/001-100.md#ref-097>) · [Transport and merge: Cross-architecture merging for large language models](<https://arxiv.org/abs/2602.05495>)
- [101](<../references/101-200.md#ref-101>) · [Language Models are Super Mario: Absorbing Abilities from Homologous Models as a Free Lunch](<https://proceedings.mlr.press/v235/yu24p.html>)
- [102](<../references/101-200.md#ref-102>) · [TIES-Merging: Resolving interference when merging models](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>)
- [103](<../references/101-200.md#ref-103>) · [AdaMerging: Adaptive model merging for multi-task learning](../references/101-200.md#ref-103)
- [312](<../references/301-400.md#ref-312>) · [Outrageously large neural networks: The sparsely-gated mixture-of-experts layer](<https://arxiv.org/abs/1701.06538>)
- [313](<../references/301-400.md#ref-313>) · [Rich knowledge sources bring complex knowledge conflicts: Recalibrating models to reflect conflicting evidence](../references/301-400.md#ref-313)
- [340](<../references/301-400.md#ref-340>) · [What matters for model merging at scale?](<https://arxiv.org/abs/2410.03617>)
- [345](<../references/301-400.md#ref-345>) · [Language models are multilingual chain-of-thought reasoners](<https://arxiv.org/abs/2210.03057>)
- [350](<../references/301-400.md#ref-350>) · [Transporting Task Vectors across Different Architectures without Training](<https://proceedings.mlr.press/v306/rinaldi26a.html>)
- [356](<../references/301-400.md#ref-356>) · [ACE-Merging: Data-free model merging with adaptive covariance estimation](<https://arxiv.org/abs/2603.02945>)
- [357](<../references/301-400.md#ref-357>) · [Orthogonal model merging](<https://arxiv.org/abs/2602.05943>)
- [358](<../references/301-400.md#ref-358>) · [CollabEdit: Towards non-destructive collaborative knowledge editing](../references/301-400.md#ref-358)
- [359](<../references/301-400.md#ref-359>) · [Task-driven subspace decomposition for knowledge sharing and isolation in LoRA-based continual learning](<https://arxiv.org/abs/2603.00191>)
- [360](<../references/301-400.md#ref-360>) · [Dataless Knowledge Fusion by Merging Weights of Language Models](<https://openreview.net/forum?id=FCnohuR6AnM>)
- [388](<../references/301-400.md#ref-388>) · [Merging generated and retrieved knowledge for open-domain QA](../references/301-400.md#ref-388)
- [389](<../references/301-400.md#ref-389>) · [Twin-Merging: Dynamic integration of modular expertise in model merging](../references/301-400.md#ref-389)
- [390](<../references/301-400.md#ref-390>) · [Branch-Train-MiX: Mixing expert LLMs into a mixture-of-experts LLM](<https://arxiv.org/abs/2403.07816>)
- [391](<../references/301-400.md#ref-391>) · [A systematic study of in-the-wild model merging for large language models](<https://arxiv.org/abs/2511.21437>)
- [393](<../references/301-400.md#ref-393>) · [Merging models with Fisher-weighted averaging](../references/301-400.md#ref-393)
- [394](<../references/301-400.md#ref-394>) · [Completely derandomized self-adaptation in evolution strategies](../references/301-400.md#ref-394)
- [395](<../references/301-400.md#ref-395>) · [Training verifiers to solve math word problems](<https://arxiv.org/abs/2110.14168>)
- [396](<../references/301-400.md#ref-396>) · [Representation surgery for multi-task model merging](<https://proceedings.mlr.press/v235/yang24t.html>)
- [397](<../references/301-400.md#ref-397>) · [Representation surgery in model merging with probabilistic modeling](../references/301-400.md#ref-397)
- [398](<../references/301-400.md#ref-398>) · [CAT merging: A training-free approach for resolving conflicts in model merging](<https://proceedings.mlr.press/v267/sun25i.html>)
- [399](<../references/301-400.md#ref-399>) · [Task singular vectors: Reducing task interference in model merging](../references/301-400.md#ref-399)
- [400](<../references/301-400.md#ref-400>) · [No task left behind: Isotropic model merging with common and task-specific subspaces](<https://proceedings.mlr.press/v267/marczak25a.html>)
- [401](<../references/401-482.md#ref-401>) · [LoraRetriever: Input-aware LoRA retrieval and composition for mixed tasks in the wild](../references/401-482.md#ref-401)
- [402](<../references/401-482.md#ref-402>) · [SimMerge: Learning to select merge operators from similarity signals](<https://arxiv.org/abs/2601.09473>)
- [403](<../references/401-482.md#ref-403>) · [On emergent capabilities and model merging](<https://arxiv.org/abs/2609.24504>)

</details>

<a id="sec-5-5"></a>

## 5.5 · Preserving Existing Capabilities under Deployment Constraints

After merging or compression, which items can the deployed model still solve from the set it originally got right?  
经过融合或压缩，部署后的模型还能答对哪些它原本就能答对的题目？

<details>
<summary>References cited here (38)</summary>

- [036](<../references/001-100.md#ref-036>) · [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>)
- [037](<../references/001-100.md#ref-037>) · [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>)
- [045](<../references/001-100.md#ref-045>) · [Distilling the knowledge in a neural network](<https://arxiv.org/abs/1503.02531>)
- [050](<../references/001-100.md#ref-050>) · [TOFU: A task of fictitious unlearning for LLMs](<https://arxiv.org/abs/2401.06121>)
- [104](<../references/101-200.md#ref-104>) · [Robust fine-tuning of zero-shot models](../references/101-200.md#ref-104)
- [105](<../references/101-200.md#ref-105>) · [MiniLM: Deep self-attention distillation for task-agnostic compression of pre-trained transformers](../references/101-200.md#ref-105)
- [106](<../references/101-200.md#ref-106>) · [BARQ: Balanced codebook refinement for low-bit LLM quantization](<https://arxiv.org/abs/2610.04490>)
- [107](<../references/101-200.md#ref-107>) · [SparseGPT: Massive language models can be accurately pruned in one-shot](../references/101-200.md#ref-107)
- [118](<../references/101-200.md#ref-118>) · [MergeBench: A benchmark for merging domain-specialized LLMs](../references/101-200.md#ref-118)
- [158](<../references/101-200.md#ref-158>) · [Unveiling and addressing pseudo forgetting in large language models](../references/101-200.md#ref-158)
- [161](<../references/101-200.md#ref-161>) · [LoRA learns less and forgets less](<https://arxiv.org/abs/2405.09673>)
- [164](<../references/101-200.md#ref-164>) · [Language models are few-shot learners](../references/101-200.md#ref-164)
- [186](<../references/101-200.md#ref-186>) · [SmolLM3: Smol, multilingual, long-context reasoner](<https://huggingface.co/blog/smollm3>)
- [187](<../references/101-200.md#ref-187>) · [Ruler: What’s the real context size of your long-context language models?](<https://arxiv.org/abs/2404.06654>)
- [340](<../references/301-400.md#ref-340>) · [What matters for model merging at scale?](<https://arxiv.org/abs/2410.03617>)
- [345](<../references/301-400.md#ref-345>) · [Language models are multilingual chain-of-thought reasoners](<https://arxiv.org/abs/2210.03057>)
- [355](<../references/301-400.md#ref-355>) · [Model soups: averaging weights of multiple fine-tuned models improves accuracy without increasing inference time](../references/301-400.md#ref-355)
- [361](<../references/301-400.md#ref-361>) · [On-policy distillation teaches new skills but not new knowledge](<https://arxiv.org/abs/2610.09639>)
- [362](<../references/301-400.md#ref-362>) · [A simple and effective pruning approach for large language models](../references/301-400.md#ref-362)
- [363](<../references/301-400.md#ref-363>) · [GPTQ: Accurate post-training quantization for generative pre-trained transformers](<https://arxiv.org/abs/2210.17323>)
- [364](<../references/301-400.md#ref-364>) · [Towards cross-tokenizer distillation: the universal logit distillation loss for LLMs](<https://arxiv.org/abs/2402.12030>)
- [365](<../references/301-400.md#ref-365>) · [Knowledge fusion of large language models](../references/301-400.md#ref-365)
- [389](<../references/301-400.md#ref-389>) · [Twin-Merging: Dynamic integration of modular expertise in model merging](../references/301-400.md#ref-389)
- [390](<../references/301-400.md#ref-390>) · [Branch-Train-MiX: Mixing expert LLMs into a mixture-of-experts LLM](<https://arxiv.org/abs/2403.07816>)
- [404](<../references/401-482.md#ref-404>) · [Accuracy is not all you need](../references/401-482.md#ref-404)
- [405](<../references/401-482.md#ref-405>) · [Continual memorization of factoids in language models](<https://arxiv.org/abs/2411.07175>)
- [406](<../references/401-482.md#ref-406>) · [Popular knowledge propagates more errors in LLM knowledge updating](<https://arxiv.org/abs/2609.08067>)
- [407](<../references/401-482.md#ref-407>) · [Can a language model learn facts continually in its weights?](<https://arxiv.org/abs/2607.11020>)
- [408](<../references/401-482.md#ref-408>) · [Measuring massive multitask language understanding](<https://arxiv.org/abs/2009.03300>)
- [409](<../references/401-482.md#ref-409>) · [Intermediate-task transfer learning with pretrained language models: When and why does it work?](../references/401-482.md#ref-409)
- [410](<../references/401-482.md#ref-410>) · [Rewarded soups: towards Pareto-optimal alignment by interpolating weights fine-tuned on diverse rewards](../references/401-482.md#ref-410)
- [411](<../references/401-482.md#ref-411>) · [Viewpoint robust knowledge distillation for accelerating vehicle re-identification](../references/401-482.md#ref-411)
- [412](<../references/401-482.md#ref-412>) · [Like what you like: Knowledge distill via neuron selectivity transfer](<https://arxiv.org/abs/1707.01219>)
- [413](<../references/401-482.md#ref-413>) · [On-policy distillation](<https://thinkingmachines.ai/blog/on-policy-distillation/>)
- [414](<../references/401-482.md#ref-414>) · [A study on hidden layer distillation for large language model pre-training](<https://arxiv.org/abs/2605.11513>)
- [415](<../references/401-482.md#ref-415>) · [The cost of compression: Investigating the impact of compression on parametric knowledge in language models](../references/401-482.md#ref-415)
- [416](<../references/401-482.md#ref-416>) · [The cost of down-scaling language models: Fact recall deteriorates before in-context learning](<https://arxiv.org/abs/2310.04680>)
- [417](<../references/401-482.md#ref-417>) · [Beyond outliers: A data-free layer-wise mixed-precision quantization approach driven by numerical and structural dual-sensitivity](<https://arxiv.org/abs/2603.17354>)

</details>

## Figures and tables in the survey

<a id="fig10"></a>

### Figure 10 · Transfer and fusion

<details>
<summary>References cited here (2)</summary>

- [037](<../references/001-100.md#ref-037>) · [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>)
- [338](<../references/301-400.md#ref-338>) · [Wizardmath: Empowering mathematical reasoning for large language models via reinforced evol-instruct](../references/301-400.md#ref-338)

</details>

<a id="table7"></a>

### Table 7 · Transfer, fusion, and retention

<details>
<summary>References cited here (37)</summary>

- [032](<../references/001-100.md#ref-032>) · [LLM augmented LLMs: Expanding capabilities through composition](<https://arxiv.org/abs/2401.02412>)
- [033](<../references/001-100.md#ref-033>) · [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [034](<../references/001-100.md#ref-034>) · [Communicating Activations Between Language Model Agents](<https://proceedings.mlr.press/v267/ramesh25a.html>)
- [036](<../references/001-100.md#ref-036>) · [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>)
- [037](<../references/001-100.md#ref-037>) · [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>)
- [045](<../references/001-100.md#ref-045>) · [Distilling the knowledge in a neural network](<https://arxiv.org/abs/1503.02531>)
- [092](<../references/001-100.md#ref-092>) · [Editing models with task arithmetic](<https://arxiv.org/abs/2212.04089>)
- [096](<../references/001-100.md#ref-096>) · [Git Re-Basin: Merging models modulo permutation symmetries](<https://arxiv.org/abs/2209.04836>)
- [097](<../references/001-100.md#ref-097>) · [Transport and merge: Cross-architecture merging for large language models](<https://arxiv.org/abs/2602.05495>)
- [098](<../references/001-100.md#ref-098>) · [ZipIt! merging models from different tasks without training](../references/001-100.md#ref-098)
- [099](<../references/001-100.md#ref-099>) · [SAVERA: Bridging frozen vision and language models via sparse alignment and visual evidence reuse](<https://arxiv.org/abs/2611.32828>)
- [100](<../references/001-100.md#ref-100>) · [CONTRANS: Weak-to-strong alignment engineering via concept transplantation](../references/001-100.md#ref-100)
- [101](<../references/101-200.md#ref-101>) · [Language Models are Super Mario: Absorbing Abilities from Homologous Models as a Free Lunch](<https://proceedings.mlr.press/v235/yu24p.html>)
- [102](<../references/101-200.md#ref-102>) · [TIES-Merging: Resolving interference when merging models](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html>)
- [103](<../references/101-200.md#ref-103>) · [AdaMerging: Adaptive model merging for multi-task learning](../references/101-200.md#ref-103)
- [105](<../references/101-200.md#ref-105>) · [MiniLM: Deep self-attention distillation for task-agnostic compression of pre-trained transformers](../references/101-200.md#ref-105)
- [106](<../references/101-200.md#ref-106>) · [BARQ: Balanced codebook refinement for low-bit LLM quantization](<https://arxiv.org/abs/2610.04490>)
- [107](<../references/101-200.md#ref-107>) · [SparseGPT: Massive language models can be accurately pruned in one-shot](../references/101-200.md#ref-107)
- [145](<../references/101-200.md#ref-145>) · [TinyBERT: Distilling BERT for natural language understanding](../references/101-200.md#ref-145)
- [348](<../references/301-400.md#ref-348>) · [Model fusion via optimal transport](../references/301-400.md#ref-348)
- [349](<../references/301-400.md#ref-349>) · [Revisiting model stitching to compare neural representations](../references/301-400.md#ref-349)
- [350](<../references/301-400.md#ref-350>) · [Transporting Task Vectors across Different Architectures without Training](<https://proceedings.mlr.press/v306/rinaldi26a.html>)
- [351](<../references/301-400.md#ref-351>) · [Cache-to-cache: Direct semantic communication between large language models](../references/301-400.md#ref-351)
- [352](<../references/301-400.md#ref-352>) · [Command-V: Training-free representation finetuning transfer](../references/301-400.md#ref-352)
- [353](<../references/301-400.md#ref-353>) · [Cross-LoRA: A data-free LoRA transfer framework across heterogeneous LLMs](<https://arxiv.org/abs/2508.05232>)
- [354](<../references/301-400.md#ref-354>) · [SVCCA: Singular vector canonical correlation analysis for deep learning dynamics and interpretability](../references/301-400.md#ref-354)
- [355](<../references/301-400.md#ref-355>) · [Model soups: averaging weights of multiple fine-tuned models improves accuracy without increasing inference time](../references/301-400.md#ref-355)
- [356](<../references/301-400.md#ref-356>) · [ACE-Merging: Data-free model merging with adaptive covariance estimation](<https://arxiv.org/abs/2603.02945>)
- [357](<../references/301-400.md#ref-357>) · [Orthogonal model merging](<https://arxiv.org/abs/2602.05943>)
- [358](<../references/301-400.md#ref-358>) · [CollabEdit: Towards non-destructive collaborative knowledge editing](../references/301-400.md#ref-358)
- [359](<../references/301-400.md#ref-359>) · [Task-driven subspace decomposition for knowledge sharing and isolation in LoRA-based continual learning](<https://arxiv.org/abs/2603.00191>)
- [360](<../references/301-400.md#ref-360>) · [Dataless Knowledge Fusion by Merging Weights of Language Models](<https://openreview.net/forum?id=FCnohuR6AnM>)
- [361](<../references/301-400.md#ref-361>) · [On-policy distillation teaches new skills but not new knowledge](<https://arxiv.org/abs/2610.09639>)
- [362](<../references/301-400.md#ref-362>) · [A simple and effective pruning approach for large language models](../references/301-400.md#ref-362)
- [363](<../references/301-400.md#ref-363>) · [GPTQ: Accurate post-training quantization for generative pre-trained transformers](<https://arxiv.org/abs/2210.17323>)
- [364](<../references/301-400.md#ref-364>) · [Towards cross-tokenizer distillation: the universal logit distillation loss for LLMs](<https://arxiv.org/abs/2402.12030>)
- [365](<../references/301-400.md#ref-365>) · [Knowledge fusion of large language models](../references/301-400.md#ref-365)

</details>

<a id="fig11"></a>

### Figure 11 · Cross-model alignment

<details>
<summary>References cited here (6)</summary>

- [033](<../references/001-100.md#ref-033>) · [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [035](<../references/001-100.md#ref-035>) · [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>)
- [036](<../references/001-100.md#ref-036>) · [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>)
- [097](<../references/001-100.md#ref-097>) · [Transport and merge: Cross-architecture merging for large language models](<https://arxiv.org/abs/2602.05495>)
- [111](<../references/101-200.md#ref-111>) · [Similarity of neural network representations revisited](<https://proceedings.mlr.press/v97/kornblith19a.html>)
- [370](<../references/301-400.md#ref-370>) · [Representational alignment across model layers and brain regions with multi-level optimal transport](../references/301-400.md#ref-370)

</details>

<a id="fig12"></a>

### Figure 12 · Source contributions and interference

<details>
<summary>References cited here (6)</summary>

- [036](<../references/001-100.md#ref-036>) · [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>)
- [037](<../references/001-100.md#ref-037>) · [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>)
- [097](<../references/001-100.md#ref-097>) · [Transport and merge: Cross-architecture merging for large language models](<https://arxiv.org/abs/2602.05495>)
- [345](<../references/301-400.md#ref-345>) · [Language models are multilingual chain-of-thought reasoners](<https://arxiv.org/abs/2210.03057>)
- [355](<../references/301-400.md#ref-355>) · [Model soups: averaging weights of multiple fine-tuned models improves accuracy without increasing inference time](../references/301-400.md#ref-355)
- [392](<../references/301-400.md#ref-392>) · [Malaymmlu: A multitask benchmark for the low-resource malay language](../references/301-400.md#ref-392)

</details>

---

[← Elicitation and control](04-elicitation.md) · [Evaluation of knowledge and capabilities →](06-evaluation.md)
