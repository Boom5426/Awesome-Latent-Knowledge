[Survey guide](../README.md) · [中文导航](../README.zh-CN.md) · [Reference index](../references/README.md)

# 6. Evaluation of Latent Knowledge and Model Capabilities

**知识与能力评估** · 同一知识项的访问是否稳定？内部信号能预示哪些错误？

An apparently stable accuracy score can conceal individual items switching from right to wrong and vice versa. This chapter separates the knowledge item, the particular response, and the model as units of evaluation. For each metric, ask when its input becomes available and on which outcomes it has been validated.

分别考察一个知识项、一条回答和整个模型。指标解释哪种误差，还取决于它在什么时候取得了什么信号。

## Sections

- [6.1 · Measuring Knowledge Availability across Access Conditions](#sec-6-1)
- [6.2 · Measuring the Stability of Knowledge Representations](#sec-6-2)
- [6.3 · Assessing Responses and Model Capabilities with Internal Signals](#sec-6-3)
- [6.4 · Comparing the Gains and Costs of Elicitation and Transfer](#sec-6-4)
- [6.5 · Selecting Benchmarks and Tools for Reproducible Evaluation](#sec-6-5)

## Start with these readings

**[MMBench: Is Your Multi-modal Model an All-around Player?](<https://arxiv.org/abs/2307.06281>)** · [§6.2](#sec-6-2)  
CircularEval rotates the answer choices for a fixed image and question. Scoring an item across all rotations exposes order sensitivity hidden by a single pass.

**[Similarity of Neural Network Representations Revisited](<https://proceedings.mlr.press/v97/kornblith19a.html>)** · [§6.2](#sec-6-2)  
Centered kernel alignment compares how two representations relate the same examples to one another. Similar geometry alone leaves an individual answer’s stability unresolved.

**[Language Models (Mostly) Know What They Know](<https://arxiv.org/abs/2207.05221>)** · [§6.3](#sec-6-3)  
Estimating whether a model can answer a question and judging a particular proposed answer require different targets. Calibration on unfamiliar tasks is a further test.

<a id="sec-6"></a>

## Chapter opening

<details>
<summary>References cited here (15)</summary>

- [003](<../references/001-100.md#ref-003>) · [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>)
- [017](<../references/001-100.md#ref-017>) · [Knowledge boundary of large language models: A survey](<https://aclanthology.org/2025.acl-long.256/>)
- [018](<../references/001-100.md#ref-018>) · [Eliciting latent knowledge: How to tell if your eyes deceive you](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- [060](<../references/001-100.md#ref-060>) · [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>)
- [094](<../references/001-100.md#ref-094>) · [Language representation projection: Can we transfer factual knowledge across languages in multilingual language models?](../references/001-100.md#ref-094)
- [220](<../references/201-300.md#ref-220>) · [Beneath the surface of consistency: Exploring cross-lingual knowledge representation sharing in LLMs](../references/201-300.md#ref-220)
- [418](<../references/401-482.md#ref-418>) · [Measuring progress toward AGI: A cognitive framework](<https://arxiv.org/abs/2605.28405>)
- [419](<../references/401-482.md#ref-419>) · [LLMs meet Bloom’s taxonomy: A cognitive view on large language model evaluations](../references/401-482.md#ref-419)
- [420](<../references/401-482.md#ref-420>) · [Towards AI-45 law: A roadmap to trustworthy AGI](../references/401-482.md#ref-420)
- [421](<../references/401-482.md#ref-421>) · [Position: Levels of AGI for operationalizing progress on the path to AGI](../references/401-482.md#ref-421)
- [422](<../references/401-482.md#ref-422>) · [Alexa, Siri, Cortana, and more: an introduction to voice assistants](../references/401-482.md#ref-422)
- [423](<../references/401-482.md#ref-423>) · [GPT-4 technical report](<https://arxiv.org/abs/2303.08774>)
- [424](<../references/401-482.md#ref-424>) · [Gemini: a family of highly capable multimodal models](<https://arxiv.org/abs/2312.11805>)
- [425](<../references/401-482.md#ref-425>) · [Metacognition and cognitive monitoring: A new area of cognitive–developmental inquiry](../references/401-482.md#ref-425)
- [426](<../references/401-482.md#ref-426>) · [Metacognition in LLMs: Foundations, progress, and opportunities](<https://arxiv.org/abs/2607.11881>)

</details>

<a id="sec-6-1"></a>

## 6.1 · Measuring Knowledge Availability across Access Conditions

What is the least help the model needs to recover a particular fact?  
模型要找回某一条事实，最少需要什么帮助？

<details>
<summary>References cited here (26)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [012](<../references/001-100.md#ref-012>) · [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>)
- [024](<../references/001-100.md#ref-024>) · [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>)
- [025](<../references/001-100.md#ref-025>) · [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>)
- [026](<../references/001-100.md#ref-026>) · [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>)
- [060](<../references/001-100.md#ref-060>) · [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>)
- [062](<../references/001-100.md#ref-062>) · [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>)
- [072](<../references/001-100.md#ref-072>) · [RAVEL: Evaluating interpretability methods on disentangling language model representations](../references/001-100.md#ref-072)
- [093](<../references/001-100.md#ref-093>) · [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/001-100.md#ref-093)
- [108](<../references/101-200.md#ref-108>) · [Characterizing mechanisms for factual recall in language models](../references/101-200.md#ref-108)
- [109](<../references/101-200.md#ref-109>) · [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>)
- [112](<../references/101-200.md#ref-112>) · [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>)
- [134](<../references/101-200.md#ref-134>) · [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/101-200.md#ref-134)
- [135](<../references/101-200.md#ref-135>) · [Dissecting recall of factual associations in auto-regressive language models](../references/101-200.md#ref-135)
- [174](<../references/101-200.md#ref-174>) · [Is this the subspace you are looking for? an interpretability illusion for subspace activation patching](../references/101-200.md#ref-174)
- [180](<../references/101-200.md#ref-180>) · [Do Llamas work in English? on the latent language of multilingual transformers](../references/101-200.md#ref-180)
- [182](<../references/101-200.md#ref-182>) · [Knowledge circuits in pretrained transformers](../references/101-200.md#ref-182)
- [213](<../references/201-300.md#ref-213>) · [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/201-300.md#ref-213)
- [215](<../references/201-300.md#ref-215>) · [Causal mediation analysis for interpreting neural NLP: The case of gender bias](<https://arxiv.org/abs/2004.12265>)
- [227](<../references/201-300.md#ref-227>) · [Language-specific neurons: The key to multilingual capabilities in large language models](../references/201-300.md#ref-227)
- [241](<../references/201-300.md#ref-241>) · [Separating tongue from thought: Activation patching reveals language-agnostic concept representations in transformers](../references/201-300.md#ref-241)
- [311](<../references/301-400.md#ref-311>) · [Hopping too late: Exploring the limitations of large language models on multi-hop queries](../references/301-400.md#ref-311)
- [313](<../references/301-400.md#ref-313>) · [Rich knowledge sources bring complex knowledge conflicts: Recalibrating models to reflect conflicting evidence](../references/301-400.md#ref-313)
- [404](<../references/401-482.md#ref-404>) · [Accuracy is not all you need](../references/401-482.md#ref-404)
- [427](<../references/401-482.md#ref-427>) · [Between multiple choice and open response: Evaluating LLMs with option-free deterministic scoring](../references/401-482.md#ref-427)
- [437](<../references/401-482.md#ref-437>) · [Do large language models latently perform multi-hop reasoning?](../references/401-482.md#ref-437)

</details>

<a id="sec-6-2"></a>

## 6.2 · Measuring the Stability of Knowledge Representations

If the answer stays correct after a prompt change, does its margin over the nearest competitor also hold?  
改写提示后答案依然正确，它相对最强干扰项的得分优势也保持住了吗？

<details>
<summary>References cited here (18)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [012](<../references/001-100.md#ref-012>) · [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>)
- [038](<../references/001-100.md#ref-038>) · [Evaluating latent knowledge stability in multimodal large language models](<https://arxiv.org/abs/2611.32566>)
- [060](<../references/001-100.md#ref-060>) · [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>)
- [109](<../references/101-200.md#ref-109>) · [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>)
- [110](<../references/101-200.md#ref-110>) · [MMBench: Is your multi-modal model an all-around player?](<https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/959_ECCV_2024_paper.php>)
- [111](<../references/101-200.md#ref-111>) · [Similarity of neural network representations revisited](<https://proceedings.mlr.press/v97/kornblith19a.html>)
- [112](<../references/101-200.md#ref-112>) · [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>)
- [180](<../references/101-200.md#ref-180>) · [Do Llamas work in English? on the latent language of multilingual transformers](../references/101-200.md#ref-180)
- [214](<../references/201-300.md#ref-214>) · [Verbalizable representations form a global workspace in language models](<https://arxiv.org/abs/2607.15495>)
- [221](<../references/201-300.md#ref-221>) · [MC-MKE: A fine-grained multimodal knowledge editing benchmark emphasizing modality consistency](../references/201-300.md#ref-221)
- [222](<../references/201-300.md#ref-222>) · [Evaluating and steering modality preferences in multi-modal LLMs](<https://proceedings.mlr.press/v306/zhang26ed.html>)
- [227](<../references/201-300.md#ref-227>) · [Language-specific neurons: The key to multilingual capabilities in large language models](../references/201-300.md#ref-227)
- [336](<../references/301-400.md#ref-336>) · [Qwen2.5 technical report](<https://arxiv.org/abs/2412.15115>)
- [441](<../references/401-482.md#ref-441>) · [Correct when paired, wrong when split: Decoupling and editing modality-specific neurons in MLLMs](<https://arxiv.org/abs/2606.17057>)
- [442](<../references/401-482.md#ref-442>) · [Grounding representation similarity through statistical testing](<https://proceedings.neurips.cc/paper/2021/hash/0c0bf917c7942b5a08df71f9da626f97-Abstract.html>)
- [443](<../references/401-482.md#ref-443>) · [Reliability of CKA as a similarity measure in deep learning](<https://openreview.net/forum?id=8HRvyxc606>)
- [444](<../references/401-482.md#ref-444>) · [Mitigating modal imbalance in multimodal reasoning](<https://arxiv.org/abs/2510.02608>)

</details>

<a id="sec-6-3"></a>

## 6.3 · Assessing Responses and Model Capabilities with Internal Signals

Was the signal available before generation, and is it being used to predict success or to judge a particular answer?  
这个信号在生成前就能取得吗，它用来预测能否答对，还是判断一条已有回答？

<details>
<summary>References cited here (32)</summary>

- [039](<../references/001-100.md#ref-039>) · [Simple factuality probes detect hallucinations in long-form natural language generation](<https://aclanthology.org/2025.findings-emnlp.880/>)
- [040](<../references/001-100.md#ref-040>) · [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>)
- [058](<../references/001-100.md#ref-058>) · [Transformer feed-forward layers are key-value memories](<https://aclanthology.org/2021.emnlp-main.446/>)
- [113](<../references/101-200.md#ref-113>) · [Do large language models know what they don’t know?](../references/101-200.md#ref-113)
- [114](<../references/101-200.md#ref-114>) · [Detecting hallucinations in large language models using semantic entropy](../references/101-200.md#ref-114)
- [115](<../references/101-200.md#ref-115>) · [Circe: Training-free LLM self-evaluation via component interaction consistency](<https://arxiv.org/abs/2611.07948>)
- [125](<../references/101-200.md#ref-125>) · [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/101-200.md#ref-125)
- [130](<../references/101-200.md#ref-130>) · [Holistic evaluation of language models](<https://arxiv.org/abs/2211.09110>)
- [142](<../references/101-200.md#ref-142>) · [Language models don’t always say what they think: Unfaithful explanations in chain-of-thought prompting](../references/101-200.md#ref-142)
- [157](<../references/101-200.md#ref-157>) · [LLMs encode harmfulness and refusal separately](../references/101-200.md#ref-157)
- [160](<../references/101-200.md#ref-160>) · [Refusal in language models is mediated by a single direction](../references/101-200.md#ref-160)
- [191](<../references/101-200.md#ref-191>) · [All languages matter: On the multilingual safety of LLMs](../references/101-200.md#ref-191)
- [195](<../references/101-200.md#ref-195>) · [The geometry of truth: Emergent linear structure in large language model representations of true/false datasets](<https://arxiv.org/abs/2310.06824>)
- [196](<../references/101-200.md#ref-196>) · [The internal state of an LLM knows when it’s lying](../references/101-200.md#ref-196)
- [231](<../references/201-300.md#ref-231>) · [The llama 3 herd of models](<https://arxiv.org/abs/2407.21783>)
- [262](<../references/201-300.md#ref-262>) · [EmoRSS: Mitigating emotion-induced over-refusal in large language models](<https://arxiv.org/abs/2610.04998>)
- [336](<../references/301-400.md#ref-336>) · [Qwen2.5 technical report](<https://arxiv.org/abs/2412.15115>)
- [440](<../references/401-482.md#ref-440>) · [Language models (mostly) know what they know](<https://arxiv.org/abs/2207.05221>)
- [445](<../references/401-482.md#ref-445>) · [Evidence for limited metacognition in LLMs](../references/401-482.md#ref-445)
- [446](<../references/401-482.md#ref-446>) · [Mechanisms of introspective awareness](<https://proceedings.mlr.press/v306/macar26a.html>)
- [447](<../references/401-482.md#ref-447>) · [Dissociating direct access from inference in AI introspection](../references/401-482.md#ref-447)
- [448](<../references/401-482.md#ref-448>) · [Monitoring monitorability](../references/401-482.md#ref-448)
- [449](<../references/401-482.md#ref-449>) · [Semantic entropy probes: Robust and cheap hallucination detection in LLMs](<https://arxiv.org/abs/2406.15927>)
- [450](<../references/401-482.md#ref-450>) · [Learning uncertainty from sequential internal dispersion in large language models](../references/401-482.md#ref-450)
- [451](<../references/401-482.md#ref-451>) · [Information Flow Reveals When to Trust Language Models](<https://proceedings.mlr.press/v306/xu26c.html>)
- [452](<../references/401-482.md#ref-452>) · [Decoding self-knowledge from latent reasoning models for selective prediction and adaptive routing](../references/401-482.md#ref-452)
- [453](<../references/401-482.md#ref-453>) · [The selective labels problem: Evaluating algorithmic predictions in the presence of unobservables](<https://doi.org/10.1145/3097983.3098066>)
- [454](<../references/401-482.md#ref-454>) · [Natural language autoencoders produce unsupervised explanations of LLM activations](../references/401-482.md#ref-454)
- [455](<../references/401-482.md#ref-455>) · [Monitoring reasoning models for misbehavior and the risks of promoting obfuscation](<https://arxiv.org/abs/2503.11926>)
- [456](<../references/401-482.md#ref-456>) · [Lingua-SafetyBench: A benchmark for safety evaluation of multilingual vision-language models](<https://arxiv.org/abs/2601.22737>)
- [457](<../references/401-482.md#ref-457>) · [Discovering hierarchical latent capabilities of language models via causal representation learning](<https://openreview.net/forum?id=DLY5xHswjA>)
- [458](<../references/401-482.md#ref-458>) · [Beyond the imitation game: Quantifying and extrapolating the capabilities of language models](<https://arxiv.org/abs/2206.04615>)

</details>

<a id="sec-6-4"></a>

## 6.4 · Comparing the Gains and Costs of Elicitation and Transfer

Which failures were corrected, which earlier successes were lost, and how much extra inference did the change require?  
这项改动纠正了哪些错误、丢掉了哪些原本正确的答案，又增加了多少推理开销？

<details>
<summary>References cited here (30)</summary>

- [001](<../references/001-100.md#ref-001>) · [Learning versus performance: An integrative review](<https://doi.org/10.1177/1745691615569000>)
- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [033](<../references/001-100.md#ref-033>) · [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [036](<../references/001-100.md#ref-036>) · [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>)
- [037](<../references/001-100.md#ref-037>) · [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>)
- [080](<../references/001-100.md#ref-080>) · [Steering language models with activation engineering](<https://arxiv.org/abs/2308.10248>)
- [082](<../references/001-100.md#ref-082>) · [Steering Llama 2 via contrastive activation addition](../references/001-100.md#ref-082)
- [088](<../references/001-100.md#ref-088>) · [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>)
- [099](<../references/001-100.md#ref-099>) · [SAVERA: Bridging frozen vision and language models via sparse alignment and visual evidence reuse](<https://arxiv.org/abs/2611.32828>)
- [109](<../references/101-200.md#ref-109>) · [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>)
- [116](<../references/101-200.md#ref-116>) · [Should we really edit language models? on the evaluation of edited language models](../references/101-200.md#ref-116)
- [117](<../references/101-200.md#ref-117>) · [MQuAKE: Assessing knowledge editing in language models via multi-hop questions](../references/101-200.md#ref-117)
- [118](<../references/101-200.md#ref-118>) · [MergeBench: A benchmark for merging domain-specialized LLMs](../references/101-200.md#ref-118)
- [119](<../references/101-200.md#ref-119>) · [Measuring AI ability to complete long software tasks](<https://doi.org/10.52202/085713-3086>)
- [130](<../references/101-200.md#ref-130>) · [Holistic evaluation of language models](<https://arxiv.org/abs/2211.09110>)
- [131](<../references/101-200.md#ref-131>) · [Pre-train, prompt, and predict: A systematic survey of prompting methods in natural language processing](../references/101-200.md#ref-131)
- [171](<../references/101-200.md#ref-171>) · [Rethinking the role of demonstrations: What makes in-context learning work?](<https://doi.org/10.18653/v1/2022.emnlp-main.759>)
- [268](<../references/201-300.md#ref-268>) · [A prompt pattern catalog to enhance prompt engineering with ChatGPT](<https://arxiv.org/abs/2302.11382>)
- [345](<../references/301-400.md#ref-345>) · [Language models are multilingual chain-of-thought reasoners](<https://arxiv.org/abs/2210.03057>)
- [355](<../references/301-400.md#ref-355>) · [Model soups: averaging weights of multiple fine-tuned models improves accuracy without increasing inference time](../references/301-400.md#ref-355)
- [389](<../references/301-400.md#ref-389>) · [Twin-Merging: Dynamic integration of modular expertise in model merging](../references/301-400.md#ref-389)
- [390](<../references/301-400.md#ref-390>) · [Branch-Train-MiX: Mixing expert LLMs into a mixture-of-experts LLM](<https://arxiv.org/abs/2403.07816>)
- [404](<../references/401-482.md#ref-404>) · [Accuracy is not all you need](../references/401-482.md#ref-404)
- [463](<../references/401-482.md#ref-463>) · [Measuring the impact of early-2025 AI on experienced open-source developer productivity](<https://arxiv.org/abs/2507.09089>)
- [464](<../references/401-482.md#ref-464>) · [Generative AI at work](<https://doi.org/10.1093/qje/qjae044>)
- [465](<../references/401-482.md#ref-465>) · [Photorealistic text-to-image diffusion models with deep language understanding](../references/401-482.md#ref-465)
- [466](<../references/401-482.md#ref-466>) · [Hierarchical text-conditional image generation with CLIP latents](<https://arxiv.org/abs/2204.06125>)
- [467](<../references/401-482.md#ref-467>) · [Position: AI should not be an imitation game: Centaur evaluations](<https://proceedings.mlr.press/v267/haupt25a.html>)
- [468](<../references/401-482.md#ref-468>) · [Bridging the human–AI knowledge gap through concept discovery and transfer in AlphaZero](<https://doi.org/10.1073/pnas.2406675122>)

</details>

<a id="sec-6-5"></a>

## 6.5 · Selecting Benchmarks and Tools for Reproducible Evaluation

Could another evaluator reproduce the result with the recorded model interface, inputs, and scoring rule?  
另一位评估者能否凭记录的模型接口、输入和评分规则复现结果？

<details>
<summary>References cited here (40)</summary>

- [004](<../references/001-100.md#ref-004>) · [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>)
- [010](<../references/001-100.md#ref-010>) · [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [012](<../references/001-100.md#ref-012>) · [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>)
- [018](<../references/001-100.md#ref-018>) · [Eliciting latent knowledge: How to tell if your eyes deceive you](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- [022](<../references/001-100.md#ref-022>) · [A survey on evaluation of large language models](../references/001-100.md#ref-022)
- [024](<../references/001-100.md#ref-024>) · [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>)
- [025](<../references/001-100.md#ref-025>) · [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>)
- [029](<../references/001-100.md#ref-029>) · [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>)
- [038](<../references/001-100.md#ref-038>) · [Evaluating latent knowledge stability in multimodal large language models](<https://arxiv.org/abs/2611.32566>)
- [040](<../references/001-100.md#ref-040>) · [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>)
- [055](<../references/001-100.md#ref-055>) · [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [056](<../references/001-100.md#ref-056>) · [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [062](<../references/001-100.md#ref-062>) · [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>)
- [064](<../references/001-100.md#ref-064>) · [Gemma Scope: Open sparse autoencoders everywhere all at once on Gemma 2](../references/001-100.md#ref-064)
- [070](<../references/001-100.md#ref-070>) · [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- [071](<../references/001-100.md#ref-071>) · [Attribution patching outperforms automated circuit discovery](../references/001-100.md#ref-071)
- [109](<../references/101-200.md#ref-109>) · [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>)
- [112](<../references/101-200.md#ref-112>) · [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>)
- [120](<../references/101-200.md#ref-120>) · [ToolSandbox: A stateful, conversational, interactive evaluation benchmark for LLM tool use capabilities](<https://aclanthology.org/2025.findings-naacl.65/>)
- [121](<../references/101-200.md#ref-121>) · [FActScore: Fine-grained atomic evaluation of factual precision in long form text generation](../references/101-200.md#ref-121)
- [122](<../references/101-200.md#ref-122>) · [SAEBench: A comprehensive benchmark for sparse autoencoders in language model interpretability](<https://arxiv.org/abs/2503.09532>)
- [123](<../references/101-200.md#ref-123>) · [MIB: A mechanistic interpretability benchmark](<https://proceedings.mlr.press/v267/mueller25a.html>)
- [130](<../references/101-200.md#ref-130>) · [Holistic evaluation of language models](<https://arxiv.org/abs/2211.09110>)
- [162](<../references/101-200.md#ref-162>) · [FreshLLMs: Refreshing large language models with search engine augmentation](../references/101-200.md#ref-162)
- [174](<../references/101-200.md#ref-174>) · [Is this the subspace you are looking for? an interpretability illusion for subspace activation patching](../references/101-200.md#ref-174)
- [179](<../references/101-200.md#ref-179>) · [Towards best practices of activation patching in language models: Metrics and methods](../references/101-200.md#ref-179)
- [194](<../references/101-200.md#ref-194>) · [Interpreting GPT: The logit lens](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>)
- [220](<../references/201-300.md#ref-220>) · [Beneath the surface of consistency: Exploring cross-lingual knowledge representation sharing in LLMs](../references/201-300.md#ref-220)
- [457](<../references/401-482.md#ref-457>) · [Discovering hierarchical latent capabilities of language models via causal representation learning](<https://openreview.net/forum?id=DLY5xHswjA>)
- [458](<../references/401-482.md#ref-458>) · [Beyond the imitation game: Quantifying and extrapolating the capabilities of language models](<https://arxiv.org/abs/2206.04615>)
- [459](<../references/401-482.md#ref-459>) · [Evaluating object hallucination in large vision-language models](../references/401-482.md#ref-459)
- [460](<../references/401-482.md#ref-460>) · [Conformal language modeling](../references/401-482.md#ref-460)
- [461](<../references/401-482.md#ref-461>) · [τ-bench: A benchmark for tool-agent-user interaction in real-world domains](<https://openreview.net/forum?id=roNSXZpUDN>)
- [462](<../references/401-482.md#ref-462>) · [Steering evaluation-aware language models to act like they are deployed](<https://proceedings.iclr.cc/paper_files/paper/2026/hash/9334fd3a5170dbfe74eae4755f6c5f89-Abstract-Conference.html>)
- [469](<../references/401-482.md#ref-469>) · [Where culture fades: revealing the cultural gap in text-to-image generation](../references/401-482.md#ref-469)
- [470](<../references/401-482.md#ref-470>) · [Which one is more toxic? findings from Jigsaw rate severity of toxic comments](../references/401-482.md#ref-470)
- [471](<../references/401-482.md#ref-471>) · [Grammatical error correction: A survey of the state of the art](../references/401-482.md#ref-471)
- [472](<../references/401-482.md#ref-472>) · [The MVTec AD 2 dataset: Advanced scenarios for unsupervised anomaly detection](../references/401-482.md#ref-472)
- [473](<../references/401-482.md#ref-473>) · [ChangeRD: A registration-integrated change detection framework for unaligned remote sensing images](../references/401-482.md#ref-473)
- [474](<../references/401-482.md#ref-474>) · [Evaluating the statistical realism of LLM-generated social science data](../references/401-482.md#ref-474)

</details>

## Figures and tables in the survey

<a id="fig13"></a>

### Figure 13 · What an evaluation measures

<details>
<summary>References cited here (5)</summary>

- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [025](<../references/001-100.md#ref-025>) · [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>)
- [040](<../references/001-100.md#ref-040>) · [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>)
- [109](<../references/101-200.md#ref-109>) · [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>)
- [112](<../references/101-200.md#ref-112>) · [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>)

</details>

<a id="fig14"></a>

### Figure 14 · Capability domains

<details>
<summary>References cited here (93)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [003](<../references/001-100.md#ref-003>) · [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>)
- [004](<../references/001-100.md#ref-004>) · [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>)
- [010](<../references/001-100.md#ref-010>) · [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [011](<../references/001-100.md#ref-011>) · [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>)
- [012](<../references/001-100.md#ref-012>) · [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>)
- [013](<../references/001-100.md#ref-013>) · [Language models represent space and time](<https://arxiv.org/abs/2310.02207>)
- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [018](<../references/001-100.md#ref-018>) · [Eliciting latent knowledge: How to tell if your eyes deceive you](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- [019](<../references/001-100.md#ref-019>) · [Locate, steer, and improve: A practical survey of actionable mechanistic interpretability in large language models](../references/001-100.md#ref-019)
- [024](<../references/001-100.md#ref-024>) · [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>)
- [025](<../references/001-100.md#ref-025>) · [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>)
- [026](<../references/001-100.md#ref-026>) · [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>)
- [028](<../references/001-100.md#ref-028>) · [DoLa: Decoding by contrasting layers improves factuality in large language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>)
- [031](<../references/001-100.md#ref-031>) · [Learning transferable visual models from natural language supervision](<https://arxiv.org/abs/2103.00020>)
- [046](<../references/001-100.md#ref-046>) · [Training large language models to reason in a continuous latent space](<https://arxiv.org/abs/2412.06769>)
- [048](<../references/001-100.md#ref-048>) · [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>)
- [052](<../references/001-100.md#ref-052>) · [Function vectors in large language models](<https://arxiv.org/abs/2310.15213>)
- [054](<../references/001-100.md#ref-054>) · [Constitutional AI: Harmlessness from AI feedback](<https://arxiv.org/abs/2212.08073>)
- [055](<../references/001-100.md#ref-055>) · [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>)
- [056](<../references/001-100.md#ref-056>) · [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>)
- [058](<../references/001-100.md#ref-058>) · [Transformer feed-forward layers are key-value memories](<https://aclanthology.org/2021.emnlp-main.446/>)
- [062](<../references/001-100.md#ref-062>) · [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>)
- [064](<../references/001-100.md#ref-064>) · [Gemma Scope: Open sparse autoencoders everywhere all at once on Gemma 2](../references/001-100.md#ref-064)
- [065](<../references/001-100.md#ref-065>) · [Knowledge neurons in pretrained transformers](<https://aclanthology.org/2022.acl-long.581/>)
- [066](<../references/001-100.md#ref-066>) · [In-context learning and induction heads](<https://arxiv.org/abs/2209.11895>)
- [069](<../references/001-100.md#ref-069>) · [Interpretability in the wild: a circuit for indirect object identification in GPT-2 small](<https://arxiv.org/abs/2211.00593>)
- [070](<../references/001-100.md#ref-070>) · [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>)
- [080](<../references/001-100.md#ref-080>) · [Steering language models with activation engineering](<https://arxiv.org/abs/2308.10248>)
- [082](<../references/001-100.md#ref-082>) · [Steering Llama 2 via contrastive activation addition](../references/001-100.md#ref-082)
- [083](<../references/001-100.md#ref-083>) · [Inference-time intervention: Eliciting truthful answers from a language model](../references/001-100.md#ref-083)
- [087](<../references/001-100.md#ref-087>) · [Fast model editing at scale](<https://arxiv.org/abs/2110.11309>)
- [088](<../references/001-100.md#ref-088>) · [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>)
- [090](<../references/001-100.md#ref-090>) · [Direct preference optimization: Your language model is secretly a reward model](../references/001-100.md#ref-090)
- [092](<../references/001-100.md#ref-092>) · [Editing models with task arithmetic](<https://arxiv.org/abs/2212.04089>)
- [093](<../references/001-100.md#ref-093>) · [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/001-100.md#ref-093)
- [108](<../references/101-200.md#ref-108>) · [Characterizing mechanisms for factual recall in language models](../references/101-200.md#ref-108)
- [113](<../references/101-200.md#ref-113>) · [Do large language models know what they don’t know?](../references/101-200.md#ref-113)
- [125](<../references/101-200.md#ref-125>) · [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/101-200.md#ref-125)
- [135](<../references/101-200.md#ref-135>) · [Dissecting recall of factual associations in auto-regressive language models](../references/101-200.md#ref-135)
- [136](<../references/101-200.md#ref-136>) · [Implicit representations of meaning in neural language models](../references/101-200.md#ref-136)
- [149](<../references/101-200.md#ref-149>) · [Grokked transformers are implicit reasoners: A mechanistic journey to the edge of generalization](<https://arxiv.org/abs/2405.15071>)
- [156](<../references/101-200.md#ref-156>) · [A mechanistic understanding of alignment algorithms: A case study on DPO and toxicity](<https://arxiv.org/abs/2401.01967>)
- [157](<../references/101-200.md#ref-157>) · [LLMs encode harmfulness and refusal separately](../references/101-200.md#ref-157)
- [160](<../references/101-200.md#ref-160>) · [Refusal in language models is mediated by a single direction](../references/101-200.md#ref-160)
- [165](<../references/101-200.md#ref-165>) · [Label words are anchors: An information flow perspective for understanding in-context learning](../references/101-200.md#ref-165)
- [175](<../references/101-200.md#ref-175>) · [Does localization inform editing? surprising differences in causality-based localization vs. knowledge editing in language models](../references/101-200.md#ref-175)
- [177](<../references/101-200.md#ref-177>) · [Towards monosemanticity: Decomposing language models with dictionary learning](../references/101-200.md#ref-177)
- [178](<../references/101-200.md#ref-178>) · [A mathematical framework for transformer circuits](../references/101-200.md#ref-178)
- [180](<../references/101-200.md#ref-180>) · [Do Llamas work in English? on the latent language of multilingual transformers](../references/101-200.md#ref-180)
- [182](<../references/101-200.md#ref-182>) · [Knowledge circuits in pretrained transformers](../references/101-200.md#ref-182)
- [194](<../references/101-200.md#ref-194>) · [Interpreting GPT: The logit lens](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>)
- [195](<../references/101-200.md#ref-195>) · [The geometry of truth: Emergent linear structure in large language model representations of true/false datasets](<https://arxiv.org/abs/2310.06824>)
- [196](<../references/101-200.md#ref-196>) · [The internal state of an LLM knows when it’s lying](../references/101-200.md#ref-196)
- [198](<../references/101-200.md#ref-198>) · [The linear representation hypothesis and the geometry of large language models](<https://arxiv.org/abs/2311.03658>)
- [200](<../references/101-200.md#ref-200>) · [Linearity of relation decoding in transformer language models](../references/101-200.md#ref-200)
- [208](<../references/201-300.md#ref-208>) · [How does GPT-2 compute greater-than?: Interpreting mathematical abilities in a pre-trained language model](../references/201-300.md#ref-208)
- [209](<../references/201-300.md#ref-209>) · [A mechanistic interpretation of arithmetic reasoning in language models using causal mediation analysis](../references/201-300.md#ref-209)
- [215](<../references/201-300.md#ref-215>) · [Causal mediation analysis for interpreting neural NLP: The case of gender bias](<https://arxiv.org/abs/2004.12265>)
- [222](<../references/201-300.md#ref-222>) · [Evaluating and steering modality preferences in multi-modal LLMs](<https://proceedings.mlr.press/v306/zhang26ed.html>)
- [224](<../references/201-300.md#ref-224>) · [Scaling monosemanticity: Extracting interpretable features from Claude 3 Sonnet](<https://arxiv.org/abs/2605.29358>)
- [226](<../references/201-300.md#ref-226>) · [Finding skill neurons in pre-trained transformer-based language models](../references/201-300.md#ref-226)
- [227](<../references/201-300.md#ref-227>) · [Language-specific neurons: The key to multilingual capabilities in large language models](../references/201-300.md#ref-227)
- [230](<../references/201-300.md#ref-230>) · [H-Neurons: On the existence, impact, and origin of hallucination-associated neurons in LLMs](<https://arxiv.org/abs/2512.01797>)
- [233](<../references/201-300.md#ref-233>) · [Editing factual knowledge in language models](../references/201-300.md#ref-233)
- [235](<../references/201-300.md#ref-235>) · [Towards identification and intervention of safety-critical parameters in large language models](../references/201-300.md#ref-235)
- [237](<../references/201-300.md#ref-237>) · [Reasoning circuits in language models: A mechanistic interpretation of syllogistic inference](../references/201-300.md#ref-237)
- [240](<../references/201-300.md#ref-240>) · [Disentangling mathematical reasoning in LLMs: A methodological investigation of internal mechanisms](../references/201-300.md#ref-240)
- [259](<../references/201-300.md#ref-259>) · [Representation engineering: A top-down approach to AI transparency](<https://arxiv.org/abs/2310.01405>)
- [260](<../references/201-300.md#ref-260>) · [TruthX: Alleviating hallucinations by editing large language models in truthful space](../references/201-300.md#ref-260)
- [264](<../references/201-300.md#ref-264>) · [Improving alignment and robustness with circuit breakers](../references/201-300.md#ref-264)
- [268](<../references/201-300.md#ref-268>) · [A prompt pattern catalog to enhance prompt engineering with ChatGPT](<https://arxiv.org/abs/2302.11382>)
- [273](<../references/201-300.md#ref-273>) · [In-context learning creates task vectors](../references/201-300.md#ref-273)
- [285](<../references/201-300.md#ref-285>) · [Language models implement simple Word2Vec-style vector arithmetic](../references/201-300.md#ref-285)
- [298](<../references/201-300.md#ref-298>) · [ASGuard: Activation-scaling guard to mitigate targeted jailbreaking attack](../references/201-300.md#ref-298)
- [309](<../references/301-400.md#ref-309>) · [Memory injections: Correcting multi-hop reasoning failures during inference in transformer-based language models](../references/301-400.md#ref-309)
- [311](<../references/301-400.md#ref-311>) · [Hopping too late: Exploring the limitations of large language models on multi-hop queries](../references/301-400.md#ref-311)
- [314](<../references/301-400.md#ref-314>) · [Safety layers in aligned large language models: The key to LLM security](../references/301-400.md#ref-314)
- [317](<../references/301-400.md#ref-317>) · [What happens inside agent memory? circuit analysis from emergence to diagnosis](<https://arxiv.org/abs/2605.03354>)
- [420](<../references/401-482.md#ref-420>) · [Towards AI-45 law: A roadmap to trustworthy AGI](../references/401-482.md#ref-420)
- [428](<../references/401-482.md#ref-428>) · [Flamingo: a visual language model for few-shot learning](../references/401-482.md#ref-428)
- [429](<../references/401-482.md#ref-429>) · [Multimodal neurons in artificial neural networks](../references/401-482.md#ref-429)
- [430](<../references/401-482.md#ref-430>) · [Unveiling visual perception in language models: An attention head analysis approach](../references/401-482.md#ref-430)
- [431](<../references/401-482.md#ref-431>) · [Why do LLaVA vision-language models reply to images in English?](../references/401-482.md#ref-431)
- [432](<../references/401-482.md#ref-432>) · [Universal neurons in GPT2 language models](<https://openreview.net/forum?id=ZeI104QZ8I>)
- [433](<../references/401-482.md#ref-433>) · [Do factual recall mechanisms carry over from text to speech in multimodal language models?](../references/401-482.md#ref-433)
- [434](<../references/401-482.md#ref-434>) · [Can cross-lingual transferability of multilingual transformers be activated without end-task data?](../references/401-482.md#ref-434)
- [435](<../references/401-482.md#ref-435>) · [Progress measures for grokking via mechanistic interpretability](<https://arxiv.org/abs/2301.05217>)
- [436](<../references/401-482.md#ref-436>) · [Implicit reasoning in large language models: A comprehensive survey](<https://arxiv.org/abs/2509.02350>)
- [437](<../references/401-482.md#ref-437>) · [Do large language models latently perform multi-hop reasoning?](../references/401-482.md#ref-437)
- [438](<../references/401-482.md#ref-438>) · [Towards a mechanistic interpretation of multi-step reasoning capabilities of language models](../references/401-482.md#ref-438)
- [439](<../references/401-482.md#ref-439>) · [Language models are capable of metacognitive monitoring and control of their internal activations](../references/401-482.md#ref-439)
- [440](<../references/401-482.md#ref-440>) · [Language models (mostly) know what they know](<https://arxiv.org/abs/2207.05221>)

</details>

<a id="fig15"></a>

### Figure 15 · Four stability measures

<details>
<summary>References cited here (2)</summary>

- [038](<../references/001-100.md#ref-038>) · [Evaluating latent knowledge stability in multimodal large language models](<https://arxiv.org/abs/2611.32566>)
- [112](<../references/101-200.md#ref-112>) · [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>)

</details>

<a id="table8"></a>

### Table 8 · Evaluation methods

<details>
<summary>References cited here (43)</summary>

- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [004](<../references/001-100.md#ref-004>) · [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>)
- [010](<../references/001-100.md#ref-010>) · [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [012](<../references/001-100.md#ref-012>) · [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>)
- [026](<../references/001-100.md#ref-026>) · [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>)
- [037](<../references/001-100.md#ref-037>) · [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>)
- [038](<../references/001-100.md#ref-038>) · [Evaluating latent knowledge stability in multimodal large language models](<https://arxiv.org/abs/2611.32566>)
- [040](<../references/001-100.md#ref-040>) · [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>)
- [109](<../references/101-200.md#ref-109>) · [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>)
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
- [125](<../references/101-200.md#ref-125>) · [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/101-200.md#ref-125)
- [130](<../references/101-200.md#ref-130>) · [Holistic evaluation of language models](<https://arxiv.org/abs/2211.09110>)
- [142](<../references/101-200.md#ref-142>) · [Language models don’t always say what they think: Unfaithful explanations in chain-of-thought prompting](../references/101-200.md#ref-142)
- [162](<../references/101-200.md#ref-162>) · [FreshLLMs: Refreshing large language models with search engine augmentation](../references/101-200.md#ref-162)
- [163](<../references/101-200.md#ref-163>) · [EviCast: Forecasting retrieval gains through shared response calibration](<https://arxiv.org/abs/2611.02387>)
- [195](<../references/101-200.md#ref-195>) · [The geometry of truth: Emergent linear structure in large language model representations of true/false datasets](<https://arxiv.org/abs/2310.06824>)
- [440](<../references/401-482.md#ref-440>) · [Language models (mostly) know what they know](<https://arxiv.org/abs/2207.05221>)
- [441](<../references/401-482.md#ref-441>) · [Correct when paired, wrong when split: Decoupling and editing modality-specific neurons in MLLMs](<https://arxiv.org/abs/2606.17057>)
- [446](<../references/401-482.md#ref-446>) · [Mechanisms of introspective awareness](<https://proceedings.mlr.press/v306/macar26a.html>)
- [448](<../references/401-482.md#ref-448>) · [Monitoring monitorability](../references/401-482.md#ref-448)
- [449](<../references/401-482.md#ref-449>) · [Semantic entropy probes: Robust and cheap hallucination detection in LLMs](<https://arxiv.org/abs/2406.15927>)
- [450](<../references/401-482.md#ref-450>) · [Learning uncertainty from sequential internal dispersion in large language models](../references/401-482.md#ref-450)
- [451](<../references/401-482.md#ref-451>) · [Information Flow Reveals When to Trust Language Models](<https://proceedings.mlr.press/v306/xu26c.html>)
- [452](<../references/401-482.md#ref-452>) · [Decoding self-knowledge from latent reasoning models for selective prediction and adaptive routing](../references/401-482.md#ref-452)
- [456](<../references/401-482.md#ref-456>) · [Lingua-SafetyBench: A benchmark for safety evaluation of multilingual vision-language models](<https://arxiv.org/abs/2601.22737>)
- [458](<../references/401-482.md#ref-458>) · [Beyond the imitation game: Quantifying and extrapolating the capabilities of language models](<https://arxiv.org/abs/2206.04615>)
- [459](<../references/401-482.md#ref-459>) · [Evaluating object hallucination in large vision-language models](../references/401-482.md#ref-459)
- [460](<../references/401-482.md#ref-460>) · [Conformal language modeling](../references/401-482.md#ref-460)
- [461](<../references/401-482.md#ref-461>) · [τ-bench: A benchmark for tool-agent-user interaction in real-world domains](<https://openreview.net/forum?id=roNSXZpUDN>)
- [462](<../references/401-482.md#ref-462>) · [Steering evaluation-aware language models to act like they are deployed](<https://proceedings.iclr.cc/paper_files/paper/2026/hash/9334fd3a5170dbfe74eae4755f6c5f89-Abstract-Conference.html>)
- [463](<../references/401-482.md#ref-463>) · [Measuring the impact of early-2025 AI on experienced open-source developer productivity](<https://arxiv.org/abs/2507.09089>)
- [464](<../references/401-482.md#ref-464>) · [Generative AI at work](<https://doi.org/10.1093/qje/qjae044>)

</details>

---

[← Transfer and fusion](05-transfer.md) · [Challenges and future directions →](07-open-questions.md)
