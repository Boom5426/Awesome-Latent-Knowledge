[Overview](../README.md) · [References](../references/README.md)　|　**English** · [简体中文](06-evaluation.zh-CN.md)

# 6. Evaluation of Latent Knowledge and Model Capabilities

An apparently stable accuracy score can conceal individual items switching from right to wrong and vice versa. This chapter separates the knowledge item, the particular response, and the model as units of evaluation. For each metric, ask when its input becomes available and on which outcomes it has been validated.

## Sections

- [6.1 · Measuring Knowledge Availability across Access Conditions](#sec-6-1)
- [6.2 · Measuring the Stability of Knowledge Representations](#sec-6-2)
- [6.3 · Assessing Responses and Model Capabilities with Internal Signals](#sec-6-3)
- [6.4 · Comparing the Gains and Costs of Elicitation and Transfer](#sec-6-4)
- [6.5 · Selecting Benchmarks and Tools for Reproducible Evaluation](#sec-6-5)

## Selected studies

**[MMBench: Is Your Multi-modal Model an All-around Player?](<https://arxiv.org/abs/2307.06281>)** · [§6.2](#sec-6-2)  
CircularEval rotates the answer choices for a fixed image and question. Scoring an item across all rotations exposes order sensitivity hidden by a single pass.

**[Similarity of Neural Network Representations Revisited](<https://proceedings.mlr.press/v97/kornblith19a.html>)** · [§6.2](#sec-6-2)  
Centered kernel alignment compares how two representations relate the same examples to one another. Similar geometry alone leaves an individual answer’s stability unresolved.

**[Language Models (Mostly) Know What They Know](<https://arxiv.org/abs/2207.05221>)** · [§6.3](#sec-6-3)  
Estimating whether a model can answer a question and judging a particular proposed answer require different targets. Calibration on unfamiliar tasks is a further test.

<a id="sec-6"></a>

## Chapter opening

<details>
<summary>Cited sources (15)</summary>

- [Alexa, Siri, Cortana, and more: an introduction to voice assistants](../references/a-d.md#hoy2018alexa)
- [Beneath the surface of consistency: Exploring cross-lingual knowledge representation sharing in LLMs](../references/a-d.md#ifergan2025beneath)
- [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>) · [Citation](../references/a-d.md#burns2022discovering)
- [Eliciting latent knowledge: How to tell if your eyes deceive you](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>) · [Citation](../references/e-h.md#christiano2021elk)
- [Gemini: a family of highly capable multimodal models](<https://arxiv.org/abs/2312.11805>) · [Citation](../references/e-h.md#team2023gemini)
- [GPT-4 technical report](<https://arxiv.org/abs/2303.08774>) · [Citation](../references/e-h.md#openai2024gpt4technicalreport)
- [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>) · [Citation](../references/e-h.md#fierro2024multilingual)
- [Knowledge boundary of large language models: A survey](<https://aclanthology.org/2025.acl-long.256/>) · [Citation](../references/i-m.md#li2025knowledge)
- [Language representation projection: Can we transfer factual knowledge across languages in multilingual language models?](../references/i-m.md#xu2023language)
- [LLMs meet Bloom’s taxonomy: A cognitive view on large language model evaluations](../references/i-m.md#huber2025llms)
- [Measuring progress toward AGI: A cognitive framework](<https://arxiv.org/abs/2605.28405>) · [Citation](../references/i-m.md#burnell2026measuring)
- [Metacognition and cognitive monitoring: A new area of cognitive–developmental inquiry](../references/i-m.md#flavell1979metacognition)
- [Metacognition in LLMs: Foundations, progress, and opportunities](<https://arxiv.org/abs/2607.11881>) · [Citation](../references/i-m.md#liu2026metacognition)
- [Position: Levels of AGI for operationalizing progress on the path to AGI](../references/n-r.md#morris2024position)
- [Towards AI-45° law: A roadmap to trustworthy AGI](../references/s-z.md#yang2024ai45)

</details>

<a id="sec-6-1"></a>

## 6.1 · Measuring Knowledge Availability across Access Conditions

What is the least help the model needs to recover a particular fact?

<details>
<summary>Cited sources (26)</summary>

- [Accuracy is not all you need](../references/a-d.md#dutta2024accuracy)
- [Amnesic probing: Behavioral explanation with amnesic counterfactuals](../references/a-d.md#elazar2021amnesic)
- [Between multiple choice and open response: Evaluating LLMs with option-free deterministic scoring](../references/a-d.md#hew2026between)
- [Causal mediation analysis for interpreting neural NLP: The case of gender bias](<https://arxiv.org/abs/2004.12265>) · [Citation](../references/a-d.md#vig2020causal)
- [Characterizing mechanisms for factual recall in language models](../references/a-d.md#yu2023factualrecall)
- [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>) · [Citation](../references/a-d.md#hewitt2019designing)
- [Dissecting recall of factual associations in auto-regressive language models](../references/a-d.md#geva2023dissecting)
- [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>) · [Citation](../references/a-d.md#shi2026correct)
- [Do large language models latently perform multi-hop reasoning?](../references/a-d.md#yang2024latentmultihop)
- [Do Llamas work in English? on the latent language of multilingual transformers](../references/a-d.md#wendler2024llamas)
- [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>) · [Citation](../references/e-h.md#belrose2023eliciting)
- [Hopping too late: Exploring the limitations of large language models on multi-hop queries](../references/e-h.md#biran2024hopping)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>) · [Citation](../references/e-h.md#fierro2024multilingual)
- [Is this the subspace you are looking for? an interpretability illusion for subspace activation patching](../references/i-m.md#makelov2024subspace)
- [Knowledge circuits in pretrained transformers](../references/i-m.md#yao2024knowledgecircuits)
- [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>) · [Citation](../references/i-m.md#petroni2019language)
- [Language-specific neurons: The key to multilingual capabilities in large language models](../references/i-m.md#tang2024language)
- [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>) · [Citation](../references/i-m.md#elazar2021consistency)
- [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>) · [Citation](../references/n-r.md#ghandeharioun2024patchscopes)
- [Probing the probing paradigm: Does probing accuracy entail task relevance?](../references/n-r.md#ravichander2021probing)
- [RAVEL: Evaluating interpretability methods on disentangling language model representations](../references/n-r.md#huang-etal-2024-ravel)
- [Rich knowledge sources bring complex knowledge conflicts: Recalibrating models to reflect conflicting evidence](../references/n-r.md#chen2022rich)
- [Separating tongue from thought: Activation patching reveals language-agnostic concept representations in transformers](../references/s-z.md#dumas2025separating)
- [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/s-z.md#wu2025semantic)
- [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>) · [Citation](../references/s-z.md#alain2016understanding)

</details>

<a id="sec-6-2"></a>

## 6.2 · Measuring the Stability of Knowledge Representations

If the answer stays correct after a prompt change, does its margin over the nearest competitor also hold?

<details>
<summary>Cited sources (18)</summary>

- [Correct when paired, wrong when split: Decoupling and editing modality-specific neurons in MLLMs](<https://arxiv.org/abs/2606.17057>) · [Citation](../references/a-d.md#lksurvey2x17)
- [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>) · [Citation](../references/a-d.md#shi2026correct)
- [Do Llamas work in English? on the latent language of multilingual transformers](../references/a-d.md#wendler2024llamas)
- [Evaluating and steering modality preferences in multi-modal LLMs](<https://proceedings.mlr.press/v306/zhang26ed.html>) · [Citation](../references/e-h.md#chen2025modality)
- [Evaluating latent knowledge stability in multimodal large language models](<https://arxiv.org/abs/2611.32566>) · [Citation](../references/e-h.md#shi2026evaluating)
- [Grounding representation similarity through statistical testing](<https://proceedings.neurips.cc/paper/2021/hash/0c0bf917c7942b5a08df71f9da626f97-Abstract.html>) · [Citation](../references/e-h.md#ding2021grounding)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [How do multilingual models remember? investigating multilingual factual recall mechanisms](<https://arxiv.org/abs/2410.14387>) · [Citation](../references/e-h.md#fierro2024multilingual)
- [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>) · [Citation](../references/i-m.md#petroni2019language)
- [Language-specific neurons: The key to multilingual capabilities in large language models](../references/i-m.md#tang2024language)
- [MC-MKE: A fine-grained multimodal knowledge editing benchmark emphasizing modality consistency](../references/i-m.md#zhang2025mc)
- [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>) · [Citation](../references/i-m.md#elazar2021consistency)
- [Mitigating modal imbalance in multimodal reasoning](<https://arxiv.org/abs/2510.02608>) · [Citation](../references/i-m.md#wu2025mitigating)
- [MMBench: Is your multi-modal model an all-around player?](<https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/959_ECCV_2024_paper.php>) · [Citation](../references/i-m.md#liu2024mmbench)
- [Qwen2.5 technical report](<https://arxiv.org/abs/2412.15115>) · [Citation](../references/n-r.md#qwen2025qwen25technicalreport)
- [Reliability of CKA as a similarity measure in deep learning](<https://openreview.net/forum?id=8HRvyxc606>) · [Citation](../references/n-r.md#davari2023reliability)
- [Similarity of neural network representations revisited](<https://proceedings.mlr.press/v97/kornblith19a.html>) · [Citation](../references/s-z.md#kornblith2019similarity)
- [Verbalizable representations form a global workspace in language models](<https://arxiv.org/abs/2607.15495>) · [Citation](../references/s-z.md#gurnee2026verbalizable)

</details>

<a id="sec-6-3"></a>

## 6.3 · Assessing Responses and Model Capabilities with Internal Signals

Was the signal available before generation, and is it being used to predict success or to judge a particular answer?

<details>
<summary>Cited sources (32)</summary>

- [All languages matter: On the multilingual safety of LLMs](../references/a-d.md#wang2024all)
- [Beyond the imitation game: Quantifying and extrapolating the capabilities of language models](<https://arxiv.org/abs/2206.04615>) · [Citation](../references/a-d.md#srivastava2022beyond)
- [Circe: Training-free LLM self-evaluation via component interaction consistency](<https://arxiv.org/abs/2611.07948>) · [Citation](../references/a-d.md#miao2026circe)
- [Decoding self-knowledge from latent reasoning models for selective prediction and adaptive routing](../references/a-d.md#li-etal-2026-decoding)
- [Detecting hallucinations in large language models using semantic entropy](../references/a-d.md#farquhar2024entropy)
- [Discovering hierarchical latent capabilities of language models via causal representation learning](<https://openreview.net/forum?id=DLY5xHswjA>) · [Citation](../references/a-d.md#jin2026hierarchical)
- [Dissociating direct access from inference in AI introspection](../references/a-d.md#lederman2026dissociating)
- [Do large language models know what they don’t know?](../references/a-d.md#yin2023dontknow)
- [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>) · [Citation](../references/a-d.md#cui2026dv)
- [EmoRSS: Mitigating emotion-induced over-refusal in large language models](<https://arxiv.org/abs/2610.04998>) · [Citation](../references/e-h.md#miao2026emorss)
- [Evidence for limited metacognition in LLMs](../references/e-h.md#ackerman2026evidence)
- [Holistic evaluation of language models](<https://arxiv.org/abs/2211.09110>) · [Citation](../references/e-h.md#liang2022holistic)
- [Information Flow Reveals When to Trust Language Models](<https://proceedings.mlr.press/v306/xu26c.html>) · [Citation](../references/i-m.md#lksurvey3x11)
- [Language models (mostly) know what they know](<https://arxiv.org/abs/2207.05221>) · [Citation](../references/i-m.md#kadavath2022language)
- [Language models don’t always say what they think: Unfaithful explanations in chain-of-thought prompting](../references/i-m.md#turpin2023language)
- [Learning uncertainty from sequential internal dispersion in large language models](../references/i-m.md#lksurvey3x7)
- [Lingua-SafetyBench: A benchmark for safety evaluation of multilingual vision-language models](<https://arxiv.org/abs/2601.22737>) · [Citation](../references/i-m.md#shi2026linguasafetybench)
- [LLMs encode harmfulness and refusal separately](../references/i-m.md#zhao2025harmrefusal)
- [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/i-m.md#orgad2025llms)
- [Mechanisms of introspective awareness](<https://proceedings.mlr.press/v306/macar26a.html>) · [Citation](../references/i-m.md#macar2026introspective)
- [Monitoring monitorability](../references/i-m.md#guan2025monitoring)
- [Monitoring reasoning models for misbehavior and the risks of promoting obfuscation](<https://arxiv.org/abs/2503.11926>) · [Citation](../references/i-m.md#baker2025monitoring)
- [Natural language autoencoders produce unsupervised explanations of LLM activations](../references/n-r.md#frasertaliente2026nla)
- [Qwen2.5 technical report](<https://arxiv.org/abs/2412.15115>) · [Citation](../references/n-r.md#qwen2025qwen25technicalreport)
- [Refusal in language models is mediated by a single direction](../references/n-r.md#arditi2024refusal)
- [Semantic entropy probes: Robust and cheap hallucination detection in LLMs](<https://arxiv.org/abs/2406.15927>) · [Citation](../references/s-z.md#kossen2024sep)
- [Simple factuality probes detect hallucinations in long-form natural language generation](<https://aclanthology.org/2025.findings-emnlp.880/>) · [Citation](../references/s-z.md#han2025simple)
- [The geometry of truth: Emergent linear structure in large language model representations of true/false datasets](<https://arxiv.org/abs/2310.06824>) · [Citation](../references/s-z.md#marks2023geometry)
- [The internal state of an LLM knows when it’s lying](../references/s-z.md#azaria2023internal)
- [The llama 3 herd of models](<https://arxiv.org/abs/2407.21783>) · [Citation](../references/s-z.md#grattafiori2024llama)
- [The selective labels problem: Evaluating algorithmic predictions in the presence of unobservables](<https://doi.org/10.1145/3097983.3098066>) · [Citation](../references/s-z.md#lakkaraju2017selective)
- [Transformer feed-forward layers are key-value memories](<https://aclanthology.org/2021.emnlp-main.446/>) · [Citation](../references/s-z.md#geva2021transformer)

</details>

<a id="sec-6-4"></a>

## 6.4 · Comparing the Gains and Costs of Elicitation and Transfer

Which failures were corrected, which earlier successes were lost, and how much extra inference did the change require?

<details>
<summary>Cited sources (30)</summary>

- [A prompt pattern catalog to enhance prompt engineering with ChatGPT](<https://arxiv.org/abs/2302.11382>) · [Citation](../references/a-d.md#white2023prompt)
- [Accuracy is not all you need](../references/a-d.md#dutta2024accuracy)
- [Branch-Train-MiX: Mixing expert LLMs into a mixture-of-experts LLM](<https://arxiv.org/abs/2403.07816>) · [Citation](../references/a-d.md#sukhbaatar2024btx)
- [Bridging the human–AI knowledge gap through concept discovery and transfer in AlphaZero](<https://doi.org/10.1073/pnas.2406675122>) · [Citation](../references/a-d.md#schut2025bridging)
- [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>) · [Citation](../references/e-h.md#akiba2025evolutionary)
- [Generative AI at work](<https://doi.org/10.1093/qje/qjae044>) · [Citation](../references/e-h.md#brynjolfsson2025work)
- [Hierarchical text-conditional image generation with CLIP latents](<https://arxiv.org/abs/2204.06125>) · [Citation](../references/e-h.md#ramesh2022hierarchical)
- [Holistic evaluation of language models](<https://arxiv.org/abs/2211.09110>) · [Citation](../references/e-h.md#liang2022holistic)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [Language models are multilingual chain-of-thought reasoners](<https://arxiv.org/abs/2210.03057>) · [Citation](../references/i-m.md#shi2022language)
- [Learning versus performance: An integrative review](<https://doi.org/10.1177/1745691615569000>) · [Citation](../references/i-m.md#soderstrom2015learning)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>) · [Citation](../references/i-m.md#meng2022mass)
- [Measuring AI ability to complete long software tasks](<https://doi.org/10.52202/085713-3086>) · [Citation](../references/i-m.md#kwa2025horizon)
- [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>) · [Citation](../references/i-m.md#elazar2021consistency)
- [Measuring the impact of early-2025 AI on experienced open-source developer productivity](<https://arxiv.org/abs/2507.09089>) · [Citation](../references/i-m.md#becker2025productivity)
- [MergeBench: A benchmark for merging domain-specialized LLMs](../references/i-m.md#he2026mergebench)
- [Model soups: averaging weights of multiple fine-tuned models improves accuracy without increasing inference time](../references/i-m.md#wortsman2022model)
- [MQuAKE: Assessing knowledge editing in language models via multi-hop questions](../references/i-m.md#zhong-etal-2023-mquake)
- [Photorealistic text-to-image diffusion models with deep language understanding](../references/n-r.md#saharia2022photorealistic)
- [Plato’s Key](<https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key>) · [Citation](../references/n-r.md#cheng2026platoskey)
- [Position: AI should not be an imitation game: Centaur evaluations](<https://proceedings.mlr.press/v267/haupt25a.html>) · [Citation](../references/n-r.md#haupt2025centaur)
- [Pre-train, prompt, and predict: A systematic survey of prompting methods in natural language processing](../references/n-r.md#liu2023pre)
- [Rethinking the role of demonstrations: What makes in-context learning work?](<https://doi.org/10.18653/v1/2022.emnlp-main.759>) · [Citation](../references/n-r.md#min2022demonstrations)
- [SAVERA: Bridging frozen vision and language models via sparse alignment and visual evidence reuse](<https://arxiv.org/abs/2611.32828>) · [Citation](../references/s-z.md#shen2026savera)
- [Should we really edit language models? on the evaluation of edited language models](../references/s-z.md#li2024should)
- [Steering language models with activation engineering](<https://arxiv.org/abs/2308.10248>) · [Citation](../references/s-z.md#turner2023steering)
- [Steering Llama 2 via contrastive activation addition](../references/s-z.md#rimsky2024steering)
- [SuperAI: Merging capabilities across heterogeneous foundation models](<https://arxiv.org/abs/2610.15322>) · [Citation](../references/s-z.md#dou2026superai)
- [Twin-Merging: Dynamic integration of modular expertise in model merging](../references/s-z.md#lu2024twin)

</details>

<a id="sec-6-5"></a>

## 6.5 · Selecting Benchmarks and Tools for Reproducible Evaluation

Could another evaluator reproduce the result with the recorded model interface, inputs, and scoring rule?

<details>
<summary>Cited sources (40)</summary>

- [A survey on evaluation of large language models](../references/a-d.md#chang2024survey)
- [Attribution patching outperforms automated circuit discovery](../references/a-d.md#syed2024attribution)
- [Beneath the surface of consistency: Exploring cross-lingual knowledge representation sharing in LLMs](../references/a-d.md#ifergan2025beneath)
- [Beyond the imitation game: Quantifying and extrapolating the capabilities of language models](<https://arxiv.org/abs/2206.04615>) · [Citation](../references/a-d.md#srivastava2022beyond)
- [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>) · [Citation](../references/a-d.md#geiger2025causal)
- [ChangeRD: A registration-integrated change detection framework for unaligned remote sensing images](../references/a-d.md#jing2025changerd)
- [Conformal language modeling](../references/a-d.md#quach2024conformal)
- [Discovering hierarchical latent capabilities of language models via causal representation learning](<https://openreview.net/forum?id=DLY5xHswjA>) · [Citation](../references/a-d.md#jin2026hierarchical)
- [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>) · [Citation](../references/a-d.md#shi2026correct)
- [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>) · [Citation](../references/a-d.md#cui2026dv)
- [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>) · [Citation](../references/e-h.md#mallen2023eliciting)
- [Eliciting latent knowledge: How to tell if your eyes deceive you](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>) · [Citation](../references/e-h.md#christiano2021elk)
- [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>) · [Citation](../references/e-h.md#belrose2023eliciting)
- [Evaluating latent knowledge stability in multimodal large language models](<https://arxiv.org/abs/2611.32566>) · [Citation](../references/e-h.md#shi2026evaluating)
- [Evaluating object hallucination in large vision-language models](../references/e-h.md#li-etal-2023-evaluating)
- [Evaluating the statistical realism of LLM-generated social science data](../references/e-h.md#lksurvey3x14)
- [FActScore: Fine-grained atomic evaluation of factual precision in long form text generation](../references/e-h.md#min-etal-2023-factscore)
- [Finding alignments between interpretable causal variables and distributed neural representations](<https://proceedings.mlr.press/v236/geiger24a>) · [Citation](../references/e-h.md#geiger2024das)
- [FreshLLMs: Refreshing large language models with search engine augmentation](../references/e-h.md#vu-etal-2024-freshllms)
- [Gemma Scope: Open sparse autoencoders everywhere all at once on Gemma 2](../references/e-h.md#lieberum2024gemma)
- [Grammatical error correction: A survey of the state of the art](../references/e-h.md#bryant2023grammatical)
- [Holistic evaluation of language models](<https://arxiv.org/abs/2211.09110>) · [Citation](../references/e-h.md#liang2022holistic)
- [Interpreting GPT: The logit lens](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>) · [Citation](../references/i-m.md#nostalgebraist2020logitlens)
- [Is this the subspace you are looking for? an interpretability illusion for subspace activation patching](../references/i-m.md#makelov2024subspace)
- [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>) · [Citation](../references/i-m.md#petroni2019language)
- [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>) · [Citation](../references/i-m.md#elazar2021consistency)
- [MIB: A mechanistic interpretability benchmark](<https://proceedings.mlr.press/v267/mueller25a.html>) · [Citation](../references/i-m.md#mueller2025mib)
- [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>) · [Citation](../references/n-r.md#ghandeharioun2024patchscopes)
- [SAEBench: A comprehensive benchmark for sparse autoencoders in language model interpretability](<https://arxiv.org/abs/2503.09532>) · [Citation](../references/s-z.md#karvonen2025saebench)
- [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [Citation](../references/s-z.md#huben2024sparse)
- [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [Citation](../references/s-z.md#marks2025sparse)
- [Steering evaluation-aware language models to act like they are deployed](<https://proceedings.iclr.cc/paper_files/paper/2026/hash/9334fd3a5170dbfe74eae4755f6c5f89-Abstract-Conference.html>) · [Citation](../references/s-z.md#hua2026evaluation)
- [τ-bench: A benchmark for tool-agent-user interaction in real-world domains](<https://openreview.net/forum?id=roNSXZpUDN>) · [Citation](../references/s-z.md#yao2025taubench)
- [The MVTec AD 2 dataset: Advanced scenarios for unsupervised anomaly detection](../references/s-z.md#heckler2026mvtec)
- [ToolSandbox: A stateful, conversational, interactive evaluation benchmark for LLM tool use capabilities](<https://aclanthology.org/2025.findings-naacl.65/>) · [Citation](../references/s-z.md#lu-etal-2025-toolsandbox)
- [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>) · [Citation](../references/s-z.md#conmy2023towards)
- [Towards best practices of activation patching in language models: Metrics and methods](../references/s-z.md#zhang2024patching)
- [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>) · [Citation](../references/s-z.md#alain2016understanding)
- [Where culture fades: revealing the cultural gap in text-to-image generation](../references/s-z.md#shi2026culture)
- [Which one is more toxic? findings from Jigsaw rate severity of toxic comments](../references/s-z.md#das2022one)

</details>

## Figures and tables in the survey

<a id="fig13"></a>

### Figure 13 · What an evaluation measures

<details>
<summary>Cited sources (5)</summary>

- [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>) · [Citation](../references/a-d.md#shi2026correct)
- [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>) · [Citation](../references/a-d.md#cui2026dv)
- [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>) · [Citation](../references/e-h.md#belrose2023eliciting)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>) · [Citation](../references/i-m.md#elazar2021consistency)

</details>

<a id="fig14"></a>

### Figure 14 · Capability domains

<details>
<summary>Cited sources (93)</summary>

- [A mathematical framework for transformer circuits](../references/a-d.md#elhage2021mathematical)
- [A mechanistic interpretation of arithmetic reasoning in language models using causal mediation analysis](../references/a-d.md#stolfo2023mechanistic)
- [A mechanistic understanding of alignment algorithms: A case study on DPO and toxicity](<https://arxiv.org/abs/2401.01967>) · [Citation](../references/a-d.md#lee2024mechanistic)
- [A prompt pattern catalog to enhance prompt engineering with ChatGPT](<https://arxiv.org/abs/2302.11382>) · [Citation](../references/a-d.md#white2023prompt)
- [ASGuard: Activation-scaling guard to mitigate targeted jailbreaking attack](../references/a-d.md#park2026asguard)
- [Can cross-lingual transferability of multilingual transformers be activated without end-task data?](../references/a-d.md#chi2023can)
- [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>) · [Citation](../references/a-d.md#geiger2025causal)
- [Causal mediation analysis for interpreting neural NLP: The case of gender bias](<https://arxiv.org/abs/2004.12265>) · [Citation](../references/a-d.md#vig2020causal)
- [Characterizing mechanisms for factual recall in language models](../references/a-d.md#yu2023factualrecall)
- [Constitutional AI: Harmlessness from AI feedback](<https://arxiv.org/abs/2212.08073>) · [Citation](../references/a-d.md#bai2022constitutional)
- [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>) · [Citation](../references/a-d.md#hewitt2019designing)
- [Direct preference optimization: Your language model is secretly a reward model](../references/a-d.md#rafailov2023direct)
- [Discovering latent knowledge in language models without supervision](<https://arxiv.org/abs/2212.03827>) · [Citation](../references/a-d.md#burns2022discovering)
- [Disentangling mathematical reasoning in LLMs: A methodological investigation of internal mechanisms](../references/a-d.md#baeumel2025disentangling)
- [Dissecting recall of factual associations in auto-regressive language models](../references/a-d.md#geva2023dissecting)
- [Do factual recall mechanisms carry over from text to speech in multimodal language models?](../references/a-d.md#modica2026factual)
- [Do large language models know what they don’t know?](../references/a-d.md#yin2023dontknow)
- [Do large language models latently perform multi-hop reasoning?](../references/a-d.md#yang2024latentmultihop)
- [Do Llamas work in English? on the latent language of multilingual transformers](../references/a-d.md#wendler2024llamas)
- [Does localization inform editing? surprising differences in causality-based localization vs. knowledge editing in language models](../references/a-d.md#hase2023does)
- [DoLa: Decoding by contrasting layers improves factuality in large language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html>) · [Citation](../references/a-d.md#chuang2024dola)
- [Editing factual knowledge in language models](../references/e-h.md#de2021editing)
- [Editing models with task arithmetic](<https://arxiv.org/abs/2212.04089>) · [Citation](../references/e-h.md#ilharco2022editing)
- [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>) · [Citation](../references/e-h.md#mallen2023eliciting)
- [Eliciting latent knowledge: How to tell if your eyes deceive you](<https://www.alignment.org/blog/arcs-first-technical-report-eliciting-latent-knowledge/>) · [Citation](../references/e-h.md#christiano2021elk)
- [Eliciting latent predictions from transformers with the tuned lens](<https://arxiv.org/abs/2303.08112>) · [Citation](../references/e-h.md#belrose2023eliciting)
- [Emergent world representations: Exploring a sequence model trained on a synthetic task](<https://arxiv.org/abs/2210.13382>) · [Citation](../references/e-h.md#li2022emergent)
- [Evaluating and steering modality preferences in multi-modal LLMs](<https://proceedings.mlr.press/v306/zhang26ed.html>) · [Citation](../references/e-h.md#chen2025modality)
- [Fast model editing at scale](<https://arxiv.org/abs/2110.11309>) · [Citation](../references/e-h.md#mitchell2021fast)
- [Finding skill neurons in pre-trained transformer-based language models](../references/e-h.md#wang2022finding)
- [Flamingo: a visual language model for few-shot learning](../references/e-h.md#alayrac2022flamingo)
- [Function vectors in large language models](<https://arxiv.org/abs/2310.15213>) · [Citation](../references/e-h.md#todd2024function)
- [Gemma Scope: Open sparse autoencoders everywhere all at once on Gemma 2](../references/e-h.md#lieberum2024gemma)
- [Grokked transformers are implicit reasoners: A mechanistic journey to the edge of generalization](<https://arxiv.org/abs/2405.15071>) · [Citation](../references/e-h.md#wang2024grokked)
- [H-Neurons: On the existence, impact, and origin of hallucination-associated neurons in LLMs](<https://arxiv.org/abs/2512.01797>) · [Citation](../references/e-h.md#gao2025h)
- [Hopping too late: Exploring the limitations of large language models on multi-hop queries](../references/e-h.md#biran2024hopping)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [How does GPT-2 compute greater-than?: Interpreting mathematical abilities in a pre-trained language model](../references/e-h.md#hanna2023does)
- [Implicit reasoning in large language models: A comprehensive survey](<https://arxiv.org/abs/2509.02350>) · [Citation](../references/i-m.md#li2025implicit)
- [Implicit representations of meaning in neural language models](../references/i-m.md#li2021implicit)
- [Improving alignment and robustness with circuit breakers](../references/i-m.md#zou2024circuitbreakers)
- [In-context learning and induction heads](<https://arxiv.org/abs/2209.11895>) · [Citation](../references/i-m.md#olsson2022context)
- [In-context learning creates task vectors](../references/i-m.md#hendel2023context)
- [Inference-time intervention: Eliciting truthful answers from a language model](../references/i-m.md#li2023inference)
- [Interpretability in the wild: a circuit for indirect object identification in GPT-2 small](<https://arxiv.org/abs/2211.00593>) · [Citation](../references/i-m.md#wang2022interpretability)
- [Interpreting GPT: The logit lens](<https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>) · [Citation](../references/i-m.md#nostalgebraist2020logitlens)
- [Knowledge circuits in pretrained transformers](../references/i-m.md#yao2024knowledgecircuits)
- [Knowledge neurons in pretrained transformers](<https://aclanthology.org/2022.acl-long.581/>) · [Citation](../references/i-m.md#dai2022knowledge)
- [Label words are anchors: An information flow perspective for understanding in-context learning](../references/i-m.md#wang2023label)
- [Language models (mostly) know what they know](<https://arxiv.org/abs/2207.05221>) · [Citation](../references/i-m.md#kadavath2022language)
- [Language models are capable of metacognitive monitoring and control of their internal activations](../references/i-m.md#li2026language)
- [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>) · [Citation](../references/i-m.md#petroni2019language)
- [Language models implement simple Word2Vec-style vector arithmetic](../references/i-m.md#merullo2024language)
- [Language models represent space and time](<https://arxiv.org/abs/2310.02207>) · [Citation](../references/i-m.md#gurnee2024language)
- [Language-specific neurons: The key to multilingual capabilities in large language models](../references/i-m.md#tang2024language)
- [Learning transferable visual models from natural language supervision](<https://arxiv.org/abs/2103.00020>) · [Citation](../references/i-m.md#radford2021learning)
- [Linearity of relation decoding in transformer language models](../references/i-m.md#hernandez2024linearity)
- [LLMs encode harmfulness and refusal separately](../references/i-m.md#zhao2025harmrefusal)
- [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/i-m.md#orgad2025llms)
- [Locate, steer, and improve: A practical survey of actionable mechanistic interpretability in large language models](../references/i-m.md#zhang2026locate)
- [Locating and editing factual associations in GPT](<https://papers.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html>) · [Citation](../references/i-m.md#meng2022locating)
- [Mass-editing memory in a transformer](<https://arxiv.org/abs/2210.07229>) · [Citation](../references/i-m.md#meng2022mass)
- [Memory injections: Correcting multi-hop reasoning failures during inference in transformer-based language models](../references/i-m.md#sakarvadia2023memory)
- [Multimodal neurons in artificial neural networks](../references/i-m.md#goh2021multimodal)
- [Patchscopes: A unifying framework for inspecting hidden representations of language models](<https://arxiv.org/abs/2401.06102>) · [Citation](../references/n-r.md#ghandeharioun2024patchscopes)
- [Progress measures for grokking via mechanistic interpretability](<https://arxiv.org/abs/2301.05217>) · [Citation](../references/n-r.md#nanda2023progress)
- [Reasoning circuits in language models: A mechanistic interpretation of syllogistic inference](../references/n-r.md#kim2025reasoning)
- [Refusal in language models is mediated by a single direction](../references/n-r.md#arditi2024refusal)
- [Representation engineering: A top-down approach to AI transparency](<https://arxiv.org/abs/2310.01405>) · [Citation](../references/n-r.md#zou2023representation)
- [Safety layers in aligned large language models: The key to LLM security](../references/s-z.md#li2025safety)
- [Scaling monosemanticity: Extracting interpretable features from Claude 3 Sonnet](<https://arxiv.org/abs/2605.29358>) · [Citation](../references/s-z.md#templeton2026scaling)
- [Sparse autoencoders find highly interpretable features in language models](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Abstract-Conference.html>) · [Citation](../references/s-z.md#huben2024sparse)
- [Sparse feature circuits: Discovering and editing interpretable causal graphs in language models](<https://proceedings.iclr.cc/paper_files/paper/2025/hash/3ba4d47a83e498c2b1a0868cba20f6de-Abstract-Conference.html>) · [Citation](../references/s-z.md#marks2025sparse)
- [Steering language models with activation engineering](<https://arxiv.org/abs/2308.10248>) · [Citation](../references/s-z.md#turner2023steering)
- [Steering Llama 2 via contrastive activation addition](../references/s-z.md#rimsky2024steering)
- [The geometry of truth: Emergent linear structure in large language model representations of true/false datasets](<https://arxiv.org/abs/2310.06824>) · [Citation](../references/s-z.md#marks2023geometry)
- [The internal state of an LLM knows when it’s lying](../references/s-z.md#azaria2023internal)
- [The linear representation hypothesis and the geometry of large language models](<https://arxiv.org/abs/2311.03658>) · [Citation](../references/s-z.md#park2023linear)
- [The semantic hub hypothesis: Language models share semantic representations across languages and modalities](../references/s-z.md#wu2025semantic)
- [Towards a mechanistic interpretation of multi-step reasoning capabilities of language models](../references/s-z.md#hou2023towards)
- [Towards AI-45° law: A roadmap to trustworthy AGI](../references/s-z.md#yang2024ai45)
- [Towards automated circuit discovery for mechanistic interpretability](<https://proceedings.neurips.cc/paper_files/paper/2023/hash/34e1dbe95d34d7ebaf99b9bcaeb5b2be-Abstract-Conference.html>) · [Citation](../references/s-z.md#conmy2023towards)
- [Towards identification and intervention of safety-critical parameters in large language models](../references/s-z.md#qi2026towards)
- [Towards monosemanticity: Decomposing language models with dictionary learning](../references/s-z.md#bricken2023towards)
- [TraceRouter: robust safety for large foundation models via path-level intervention](<https://arxiv.org/abs/2601.21900>) · [Citation](../references/s-z.md#shi2026tracerouter)
- [Training large language models to reason in a continuous latent space](<https://arxiv.org/abs/2412.06769>) · [Citation](../references/s-z.md#hao2024training)
- [Transformer feed-forward layers are key-value memories](<https://aclanthology.org/2021.emnlp-main.446/>) · [Citation](../references/s-z.md#geva2021transformer)
- [TruthX: Alleviating hallucinations by editing large language models in truthful space](../references/s-z.md#zhang-etal-2024-truthx)
- [Understanding intermediate layers using linear classifier probes](<https://arxiv.org/abs/1610.01644>) · [Citation](../references/s-z.md#alain2016understanding)
- [Universal neurons in GPT2 language models](<https://openreview.net/forum?id=ZeI104QZ8I>) · [Citation](../references/s-z.md#gurnee2024universal)
- [Unveiling visual perception in language models: An attention head analysis approach](../references/s-z.md#bi2025unveiling)
- [What happens inside agent memory? circuit analysis from emergence to diagnosis](<https://arxiv.org/abs/2605.03354>) · [Citation](../references/s-z.md#mao2026happens)
- [Why do LLaVA vision-language models reply to images in English?](../references/s-z.md#hinck2024llava)

</details>

<a id="fig15"></a>

### Figure 15 · Four stability measures

<details>
<summary>Cited sources (2)</summary>

- [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>) · [Citation](../references/a-d.md#shi2026correct)
- [Evaluating latent knowledge stability in multimodal large language models](<https://arxiv.org/abs/2611.32566>) · [Citation](../references/e-h.md#shi2026evaluating)

</details>

<a id="table8"></a>

### Table 8 · Evaluation methods

<details>
<summary>Cited sources (43)</summary>

- [Beyond the imitation game: Quantifying and extrapolating the capabilities of language models](<https://arxiv.org/abs/2206.04615>) · [Citation](../references/a-d.md#srivastava2022beyond)
- [Causal abstraction: A theoretical foundation for mechanistic interpretability](<https://www.jmlr.org/papers/v26/23-0058.html>) · [Citation](../references/a-d.md#geiger2025causal)
- [Circe: Training-free LLM self-evaluation via component interaction consistency](<https://arxiv.org/abs/2611.07948>) · [Citation](../references/a-d.md#miao2026circe)
- [Conformal language modeling](../references/a-d.md#quach2024conformal)
- [Correct when paired, wrong when split: Decoupling and editing modality-specific neurons in MLLMs](<https://arxiv.org/abs/2606.17057>) · [Citation](../references/a-d.md#lksurvey2x17)
- [Decoding self-knowledge from latent reasoning models for selective prediction and adaptive routing](../references/a-d.md#li-etal-2026-decoding)
- [Designing and interpreting probes with control tasks](<https://aclanthology.org/D19-1275/>) · [Citation](../references/a-d.md#hewitt2019designing)
- [Detecting hallucinations in large language models using semantic entropy](../references/a-d.md#farquhar2024entropy)
- [Do correct answers have stable latent knowledge support?](<https://arxiv.org/abs/2610.15277>) · [Citation](../references/a-d.md#shi2026correct)
- [Do large language models know what they don’t know?](../references/a-d.md#yin2023dontknow)
- [DV-Lens: Revealing the functional organization of language model parameters](<https://arxiv.org/abs/2610.04489>) · [Citation](../references/a-d.md#cui2026dv)
- [Eliciting latent knowledge from quirky language models](<https://arxiv.org/abs/2312.01037>) · [Citation](../references/e-h.md#mallen2023eliciting)
- [Evaluating latent knowledge stability in multimodal large language models](<https://arxiv.org/abs/2611.32566>) · [Citation](../references/e-h.md#shi2026evaluating)
- [Evaluating object hallucination in large vision-language models](../references/e-h.md#li-etal-2023-evaluating)
- [EviCast: Forecasting retrieval gains through shared response calibration](<https://arxiv.org/abs/2611.02387>) · [Citation](../references/e-h.md#wang2026evicast)
- [Evolutionary optimization of model merging recipes](<https://www.nature.com/articles/s42256-024-00975-8>) · [Citation](../references/e-h.md#akiba2025evolutionary)
- [FActScore: Fine-grained atomic evaluation of factual precision in long form text generation](../references/e-h.md#min-etal-2023-factscore)
- [FreshLLMs: Refreshing large language models with search engine augmentation](../references/e-h.md#vu-etal-2024-freshllms)
- [Generative AI at work](<https://doi.org/10.1093/qje/qjae044>) · [Citation](../references/e-h.md#brynjolfsson2025work)
- [Holistic evaluation of language models](<https://arxiv.org/abs/2211.09110>) · [Citation](../references/e-h.md#liang2022holistic)
- [How can we know what language models know?](<https://aclanthology.org/2020.tacl-1.28/>) · [Citation](../references/e-h.md#jiang2020can)
- [Information Flow Reveals When to Trust Language Models](<https://proceedings.mlr.press/v306/xu26c.html>) · [Citation](../references/i-m.md#lksurvey3x11)
- [Language models (mostly) know what they know](<https://arxiv.org/abs/2207.05221>) · [Citation](../references/i-m.md#kadavath2022language)
- [Language models as knowledge bases?](<https://arxiv.org/abs/1909.01066>) · [Citation](../references/i-m.md#petroni2019language)
- [Language models don’t always say what they think: Unfaithful explanations in chain-of-thought prompting](../references/i-m.md#turpin2023language)
- [Learning uncertainty from sequential internal dispersion in large language models](../references/i-m.md#lksurvey3x7)
- [Lingua-SafetyBench: A benchmark for safety evaluation of multilingual vision-language models](<https://arxiv.org/abs/2601.22737>) · [Citation](../references/i-m.md#shi2026linguasafetybench)
- [LLMs know more than they show: On the intrinsic representation of LLM hallucinations](../references/i-m.md#orgad2025llms)
- [Measuring AI ability to complete long software tasks](<https://doi.org/10.52202/085713-3086>) · [Citation](../references/i-m.md#kwa2025horizon)
- [Measuring and improving consistency in pretrained language models](<https://aclanthology.org/2021.tacl-1.60/>) · [Citation](../references/i-m.md#elazar2021consistency)
- [Measuring the impact of early-2025 AI on experienced open-source developer productivity](<https://arxiv.org/abs/2507.09089>) · [Citation](../references/i-m.md#becker2025productivity)
- [Mechanisms of introspective awareness](<https://proceedings.mlr.press/v306/macar26a.html>) · [Citation](../references/i-m.md#macar2026introspective)
- [MergeBench: A benchmark for merging domain-specialized LLMs](../references/i-m.md#he2026mergebench)
- [MIB: A mechanistic interpretability benchmark](<https://proceedings.mlr.press/v267/mueller25a.html>) · [Citation](../references/i-m.md#mueller2025mib)
- [Monitoring monitorability](../references/i-m.md#guan2025monitoring)
- [MQuAKE: Assessing knowledge editing in language models via multi-hop questions](../references/i-m.md#zhong-etal-2023-mquake)
- [SAEBench: A comprehensive benchmark for sparse autoencoders in language model interpretability](<https://arxiv.org/abs/2503.09532>) · [Citation](../references/s-z.md#karvonen2025saebench)
- [Semantic entropy probes: Robust and cheap hallucination detection in LLMs](<https://arxiv.org/abs/2406.15927>) · [Citation](../references/s-z.md#kossen2024sep)
- [Should we really edit language models? on the evaluation of edited language models](../references/s-z.md#li2024should)
- [Steering evaluation-aware language models to act like they are deployed](<https://proceedings.iclr.cc/paper_files/paper/2026/hash/9334fd3a5170dbfe74eae4755f6c5f89-Abstract-Conference.html>) · [Citation](../references/s-z.md#hua2026evaluation)
- [τ-bench: A benchmark for tool-agent-user interaction in real-world domains](<https://openreview.net/forum?id=roNSXZpUDN>) · [Citation](../references/s-z.md#yao2025taubench)
- [The geometry of truth: Emergent linear structure in large language model representations of true/false datasets](<https://arxiv.org/abs/2310.06824>) · [Citation](../references/s-z.md#marks2023geometry)
- [ToolSandbox: A stateful, conversational, interactive evaluation benchmark for LLM tool use capabilities](<https://aclanthology.org/2025.findings-naacl.65/>) · [Citation](../references/s-z.md#lu-etal-2025-toolsandbox)

</details>

---

[← Transfer and fusion](05-transfer.md) · [Challenges and future directions →](07-open-questions.md)
