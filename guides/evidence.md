<a id="english"></a>
<a id="中文"></a>

[Overview](../README.md) · [References](../references/README.md)　|　**English** · [简体中文](evidence.zh-CN.md)

# What the experiments establish

Suppose a model correctly places a cup to the left of a book. Did it use the image? In the framework of §2.6, the **content** is the spatial relation, and a candidate **carrier** is the hidden state at a particular layer. The **operation** determines what counts as **evidence**. Swapping the objects tests whether the answer tracks the scene. Decoding their relation from a frozen state tests what a reader can recover. Altering that state while holding the image fixed tests whether the signal can influence the model’s own answer.

[![Figure 6. Clean, noisy and patched runs localize where restoring a hidden state raises the probability of Seattle.](../assets/fig-06.webp)](../assets/fig-06.webp)

**Figure 6.** After noise disrupts factual recall, restoring one hidden state at a time reveals which token positions and layers help recover the answer “Seattle.”

Table 3 of the survey applies these distinctions to nine experiments.

## Access, readout, and use

| Study | Comparison and finding | Limit of the evidence |
|---|---|---|
| [LPAQA][lpaqa] | With BERT-base fixed, selecting one prompt per relation on a separate set of labeled facts raised micro-averaged factual accuracy from 31.1% with manual templates to 34.1%. | A wording may favor particular answers. The improvement leaves the location of the stored fact unresolved. |
| [Control-task probes][control] | On frozen ELMo representations, a probe with one hidden layer reached 97.3% on part-of-speech tags and 92.8% on random labels fixed for each word type. The probe could learn arbitrary associations. | The score on real tags alone leaves open how much the probe learned from supervision and how much linguistic structure it recovered from ELMo. |
| [Visual ablation][visual] | A probe decoded vertical direction from hidden states. Comparing the model’s answers on original and blank images showed that its directional bias persisted when the image was removed. | Other spatial axes responded differently. The result concerns the relation tested. |
| [Othello-GPT][othello] | Changing the internal board representation shifted predictions toward moves legal on the modified board. The rules of Othello independently specified those moves. | Other computational paths may also support move selection during ordinary play. |

## Elicitation and learning

| Study | Comparison and finding | Limit of the evidence |
|---|---|---|
| [LAPA][lapa] | Two runs used the same base model and labeled robot demonstrations for fine-tuning. Adding pretraining on action codes from human videos raised strict task success on a real robot from 7.41% to 20.37% over 54 trials per model. | The demonstrations supplied motor commands and fine-tuning changed the policy. Executable control before that supervision remains untested. |
| [AxBench][axbench] | On Gemma 2 models of sizes 2B and 9B, differences between class-mean activations detected concepts well. Direct prompting outperformed the other existing methods tested for steering generation. | The ranking can depend on the model, concepts, and scoring rule. |

## Composition, retention, and evaluation

| Study | Comparison and finding | Limit of the evidence |
|---|---|---|
| [CALM][calm] | On held-out arithmetic expressions containing lookup keys, the frozen key–value donor and arithmetic recipient scored 0.7% and 0.0% separately. A learned bridge connected the two, and the pair solved 84.3%. | The donor was present at inference. Independent use by the recipient remains untested. |
| [SmolLM3][smollm3] | After reasoning training, a linear merge combined preference-trained weights with an earlier checkpoint of the same model. Giving the earlier checkpoint 10% weight recovered the base model’s RULER score at context lengths up to 128k tokens. | Equal aggregate scores can conceal gains and losses on different items. |
| [MMBench CircularEval][mmbench] | LLaVA-v1.5-7B answered 62.5% of MMBench development items correctly under every cyclic ordering of the answer choices, 11.2 percentage points below its score on a single pass. | The gap reveals order sensitivity. Its source in the model remains unknown. |

[lpaqa]: https://aclanthology.org/2020.tacl-1.28/
[control]: https://aclanthology.org/D19-1275/
[visual]: https://arxiv.org/abs/2606.31257
[othello]: https://arxiv.org/abs/2210.13382
[lapa]: https://arxiv.org/abs/2410.11758
[axbench]: https://proceedings.mlr.press/v267/wu25a.html
[calm]: https://arxiv.org/abs/2401.02412
[smollm3]: https://huggingface.co/blog/smollm3#model-merging
[mmbench]: https://arxiv.org/abs/2307.06281
