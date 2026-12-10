[Survey guide](../README.md) · [中文导航](../README.zh-CN.md) · [Reference index](../references/README.md)

# Reading the evidence · 如何读懂潜在知识的证据

[English](#english) · [中文](#中文)

## English

What would justify saying that a model *knows* where an object is? A correct answer, a successful probe, and a change in the answer after an intervention are three different observations. Section 2.6 of the survey asks four questions about each experiment. **Content** — what fact, relation, or skill is at issue? **Carrier** — which state, parameter, or path might encode it? **Operation** — what did the experimenter change or read? **Evidence** — which comparison supports the claim, and which explanation survives it?

The nine studies in Table 3 illustrate how to apply those questions.

### Access, readout, and use

| Study | What the comparison establishes | What remains open |
|---|---|---|
| [LPAQA][lpaqa] | With BERT-base fixed, selecting a template for each relation on separate labeled facts raised micro-averaged accuracy from 31.1% to 34.1%. | Wording can favor certain answers. Where the fact is stored remains unknown. |
| [Control-task probes][control] | On frozen ELMo states, a probe scored 97.3% on part-of-speech tags and 92.8% on arbitrary labels assigned by word type. The reader itself can learn a substantial mapping. | Real-tag accuracy alone leaves the representation’s contribution uncertain. |
| [Visual ablation][visual] | A probe recovered vertical direction, yet the directional bias in the model’s own answers persisted on blank images. | How strongly the model relies on vision depends on the spatial axis. |
| [Othello-GPT][othello] | Altering the internal board representation shifted predictions toward moves legal on the modified board. The game rules independently specified which moves to expect. | Other computational paths may contribute during ordinary play. |

### Elicitation and learning

| Study | What the comparison establishes | What remains open |
|---|---|---|
| [AxBench][axbench] | On the Gemma 2 models tested, a difference of class means worked well for concept detection. Direct prompting led the existing methods compared for steering generation. | Detector quality alone cannot rank methods for steering a different model or concept. |
| [LAPA][lapa] | With the same robot demonstrations for fine-tuning, pretraining on action codes from human video raised strict real-robot task success from 7.41% to 20.37% across 54 trials per model. | The demonstrations supplied motor commands. Executable control before that stage remains untested. |

### Composition, retention, and evaluation

| Study | What the comparison establishes | What remains open |
|---|---|---|
| [CALM][calm] | A frozen key–value model and a frozen arithmetic model scored below 1% individually on held-out key-based expressions. A trained bridge let the pair reach 84.3%. | The donor was active at inference. Whether the recipient could perform the task independently remains open. |
| [SmolLM3][smollm3] | A linear merge with 10% weight on an earlier checkpoint recovered the base model’s RULER score at context lengths up to 128k tokens. | Equal aggregate scores can conceal gains and losses on different items. |
| [MMBench CircularEval][mmbench] | LLaVA-v1.5-7B answered 62.5% of development items correctly under every cyclic ordering of the options, 11.2 percentage points below its single-pass score. | The gap measures sensitivity to option order. Identifying its internal cause requires another test. |

## 中文

即使模型答对了杯子相对于书的位置，这一个答案也无法告诉我们它是否看了图。综述第 2.6 节建议先明确四件事：**知识内容**是要判断的空间关系，**内部载体**可以是某层的隐藏状态，**研究操作**可以是读取状态、替换图像或干预内部信号，**验证证据**则是这些操作分别造成了什么变化。下面用表 3 的九项研究说明这些证据能把判断推进到哪一步。

| 研究 | 可以得出什么结论？ |
|---|---|
| [LPAQA][lpaqa] | 固定 BERT 后，按关系选择问句模板仍能提高事实回忆准确率。措辞会影响访问，但由此无法定位事实的存储位置。 |
| [对照任务探针][control] | 同一个探针既能预测词性，也能较准确地预测按词型随机分配的标签。解释高分时，要考虑探针从监督中学会了多少。 |
| [视觉消融][visual] | 隐藏状态能读出上下方向，但移除图像后，模型仍偏向原来的方向。读出方向与依赖图像作答需要各自的证据。 |
| [Othello-GPT][othello] | 改变内部棋盘表示后，模型更倾向于选择新棋局的合法走法。这个表示可以影响选步，正常对弈中是否还有其他路径仍待检验。 |
| [AxBench][axbench] | 类别均值之差能检测概念，而在被测 Gemma 2 模型的生成控制比较中，直接提示表现最好。检测结果不足以预测控制效果。 |
| [LAPA][lapa] | 使用相同机器人示教微调时，先从人类视频学习动作编码能提高真机成功率。示教提供了控制指令，因此这项比较支持视频经验可复用，无法单独证明预训练阶段已学会执行动作。 |
| [CALM][calm] | 一个模型查键值，另一个做算术。二者连接后能解出新的含键算式。测试时仍需供体参与，接收模型能否独立完成任务有待验证。 |
| [SmolLM3][smollm3] | 融入较早检查点后，模型恢复了长上下文基准上的总体得分。判断具体保留了哪些知识，还要逐题比较。 |
| [MMBench CircularEval][mmbench] | 同一题轮换选项后，要求每种顺序都答对会拉低准确率。这能测出顺序敏感性，其内部来源仍待定位。 |

[lpaqa]: https://aclanthology.org/2020.tacl-1.28/
[control]: https://aclanthology.org/D19-1275/
[visual]: https://arxiv.org/abs/2606.31257
[othello]: https://arxiv.org/abs/2210.13382
[lapa]: https://arxiv.org/abs/2410.11758
[axbench]: https://proceedings.mlr.press/v267/wu25a.html
[calm]: https://arxiv.org/abs/2401.02412
[smollm3]: https://huggingface.co/blog/smollm3#model-merging
[mmbench]: https://arxiv.org/abs/2307.06281
