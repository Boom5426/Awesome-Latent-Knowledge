[Survey guide](../README.md) · [中文导航](../README.zh-CN.md) · [Reference index](../references/README.md)

# 1. Introduction

**引言** · 模型答对时，我们凭什么判断它用了什么知识？

Rephrasing a question can hide a fact the model previously recalled. A visual question can produce the opposite error of interpretation: a model can give the right answer while ignoring the image. These two cases motivate the distinction between what a model has learned, what a given interface can elicit, and what the model uses to decide.

同一事实换一种问法可能答错，同一道视觉题也可能在忽略图像时碰巧答对。两种情形共同说明，学习、表达和实际使用需要不同的证据。

[Explore the cup-and-book example and the evidence in Table 3 →](evidence.md)

<a id="sec-1"></a>

## Introduction references

<details>
<summary>References cited here (44)</summary>

- [001](<../references/001-100.md#ref-001>) · [Learning versus performance: An integrative review](<https://doi.org/10.1177/1745691615569000>)
- [002](<../references/001-100.md#ref-002>) · [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>)
- [003](<../references/001-100.md#ref-003>) · [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>)
- [004](<../references/001-100.md#ref-004>) · [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>)
- [005](<../references/001-100.md#ref-005>) · [Decodable is not grounded: A vision-ablation arbiter for VLM spatial reasoning](<https://arxiv.org/abs/2606.31257>)
- [006](<../references/001-100.md#ref-006>) · [The tacit dimension](../references/001-100.md#ref-006)
- [007](<../references/001-100.md#ref-007>) · [Knowing how and knowing that: The presidential address](<https://academic.oup.com/aristotelian/article-abstract/46/1/1/1805552>)
- [008](<../references/001-100.md#ref-008>) · [Making the V in VQA matter: Elevating the role of image understanding in visual question answering](<https://arxiv.org/abs/1612.00837>)
- [009](<../references/001-100.md#ref-009>) · [Making things happen: A theory of causal explanation](../references/001-100.md#ref-009)
- [010](<../references/001-100.md#ref-010>) · [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>)
- [011](<../references/001-100.md#ref-011>) · [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>)
- [012](<../references/001-100.md#ref-012>) · [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>)
- [013](<../references/001-100.md#ref-013>) · [Language models represent space and time](<https://arxiv.org/abs/2310.02207>)
- [014](<../references/001-100.md#ref-014>) · [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>)
- [015](<../references/001-100.md#ref-015>) · [Mechanistic indicators of understanding in large language models](../references/001-100.md#ref-015)
- [016](<../references/001-100.md#ref-016>) · [Knowledge mechanisms in large language models: A survey and perspective](<https://aclanthology.org/2024.findings-emnlp.416/>)
- [017](<../references/001-100.md#ref-017>) · [Knowledge boundary of large language models: A survey](<https://aclanthology.org/2025.acl-long.256/>)
- [018](<../references/001-100.md#ref-018>) · [Eliciting latent knowledge: How to tell if your eyes deceive you](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- [019](<../references/001-100.md#ref-019>) · [Locate, steer, and improve: A practical survey of actionable mechanistic interpretability in large language models](../references/001-100.md#ref-019)
- [020](<../references/001-100.md#ref-020>) · [Mechanistic interpretability for AI safety–a review](<https://arxiv.org/abs/2404.14082>)
- [021](<../references/001-100.md#ref-021>) · [Model merging in LLMs, MLLMs, and beyond: Methods, theories, applications, and opportunities](../references/001-100.md#ref-021)
- [022](<../references/001-100.md#ref-022>) · [A survey on evaluation of large language models](../references/001-100.md#ref-022)
- [023](<../references/001-100.md#ref-023>) · [MME-Survey: A comprehensive survey on evaluation of multimodal LLMs](<https://arxiv.org/abs/2411.15296>)
- [024](<../references/001-100.md#ref-024>) · [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>)
- [025](<../references/001-100.md#ref-025>) · [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>)
- [026](<../references/001-100.md#ref-026>) · [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>)
- [027](<../references/001-100.md#ref-027>) · [Challenges with unsupervised LLM knowledge discovery](<https://arxiv.org/abs/2312.10029>)
- [028](<../references/001-100.md#ref-028>) · [DoLa: Decoding by contrasting layers improves factuality in large language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>)
- [029](<../references/001-100.md#ref-029>) · [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>)
- [030](<../references/001-100.md#ref-030>) · [AxBench: Steering LLMs? even simple baselines outperform sparse autoencoders](<https://proceedings.mlr.press/v267/wu25a.html>)
- [031](<../references/001-100.md#ref-031>) · [Learning transferable visual models from natural language supervision](<https://arxiv.org/abs/2103.00020>)
- [032](<../references/001-100.md#ref-032>) · [LLM augmented LLMs: Expanding capabilities through composition](<https://arxiv.org/abs/2401.02412>)
- [033](<../references/001-100.md#ref-033>) · [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>)
- [034](<../references/001-100.md#ref-034>) · [Communicating Activations Between Language Model Agents](<https://proceedings.mlr.press/v267/ramesh25a.html>)
- [035](<../references/001-100.md#ref-035>) · [Hub-spectral activation of latent multimodal knowledge](<https://arxiv.org/abs/2609.17094>)
- [036](<../references/001-100.md#ref-036>) · [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>)
- [037](<../references/001-100.md#ref-037>) · [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>)
- [038](<../references/001-100.md#ref-038>) · [Evaluating latent knowledge stability in multimodal large language models](<https://arxiv.org/abs/2611.32566>)
- [039](<../references/001-100.md#ref-039>) · [Simple factuality probes detect hallucinations in long-form natural language generation](<https://aclanthology.org/2025.findings-emnlp.880/>)
- [040](<../references/001-100.md#ref-040>) · [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>)
- [041](<../references/001-100.md#ref-041>) · [Mathematical discoveries from program search with large language models](<https://www.nature.com/articles/s41586-023-06924-6>)
- [042](<../references/001-100.md#ref-042>) · [Highly accurate protein structure prediction with AlphaFold](../references/001-100.md#ref-042)
- [043](<../references/001-100.md#ref-043>) · [World models](<https://arxiv.org/abs/1803.10122>)
- [044](<../references/001-100.md#ref-044>) · [ReAct: Synergizing reasoning and acting in language models](<https://arxiv.org/abs/2210.03629>)

</details>

## Figures and tables in the survey

<a id="table1"></a>

### Table 1 · Neighboring research traditions

<details>
<summary>References cited here (8)</summary>

- [016](<../references/001-100.md#ref-016>) · [Knowledge mechanisms in large language models: A survey and perspective](<https://aclanthology.org/2024.findings-emnlp.416/>)
- [017](<../references/001-100.md#ref-017>) · [Knowledge boundary of large language models: A survey](<https://aclanthology.org/2025.acl-long.256/>)
- [018](<../references/001-100.md#ref-018>) · [Eliciting latent knowledge: How to tell if your eyes deceive you](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>)
- [019](<../references/001-100.md#ref-019>) · [Locate, steer, and improve: A practical survey of actionable mechanistic interpretability in large language models](../references/001-100.md#ref-019)
- [020](<../references/001-100.md#ref-020>) · [Mechanistic interpretability for AI safety–a review](<https://arxiv.org/abs/2404.14082>)
- [021](<../references/001-100.md#ref-021>) · [Model merging in LLMs, MLLMs, and beyond: Methods, theories, applications, and opportunities](../references/001-100.md#ref-021)
- [022](<../references/001-100.md#ref-022>) · [A survey on evaluation of large language models](../references/001-100.md#ref-022)
- [023](<../references/001-100.md#ref-023>) · [MME-Survey: A comprehensive survey on evaluation of multimodal LLMs](<https://arxiv.org/abs/2411.15296>)

</details>

<a id="fig1"></a>

### Figure 1 · Survey roadmap

Conceptual illustration.

---

[Foundations and organization →](02-foundations.md)
