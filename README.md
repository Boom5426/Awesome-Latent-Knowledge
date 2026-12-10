![Latent Knowledge in Large Foundation Models. A highlighted path connects internal representations to an observed output.](assets/cover.svg)

# Awesome Latent Knowledge Papers

**English** · [简体中文](README.zh-CN.md)

A reading companion to **Understanding and Harnessing Latent Knowledge in Large Foundation Models**. Latent knowledge is what a model has already learned but expresses or uses only partially under the task and access conditions being tested.

[Project page](https://latentknowledge.org/) · [Nine evidence comparisons](guides/evidence.md) · [Full reference index](references/README.md)

## Read by research question

| Section | Topic | Question to take into the literature |
|:--:|---|---|
| 1 | [Introduction](guides/01-introduction.md) | When does a correct answer show what the model knows? |
| 2 | [Foundations and organization](guides/02-foundations.md) | Under what conditions does prior learning count as latent? |
| 3 | [Discovery and validation](guides/03-discovery.md) | Which experiments separate readable information from information used in a decision? |
| 4 | [Elicitation and control](guides/04-elicitation.md) | What supplied the information behind an improved answer? |
| 5 | [Transfer and fusion](guides/05-transfer.md) | What can the recipient do on new inputs, and does it still need the donor? |
| 6 | [Evaluation of knowledge and capabilities](guides/06-evaluation.md) | How stable is access to an item, and how well does an internal signal predict reliability? |
| 7 | [Challenges and future directions](guides/07-open-questions.md) | What independent observation could validate or overturn a model-derived claim? |

## One scene, three tests

Swap a cup and a book. Does the answer follow the scene? If the model still answers incorrectly, can a probe read the correct relation from its frozen states? Now keep the image fixed and intervene on the candidate signal. A predicted change in the answer tests a different claim about the role of that signal in the decision.

<p align="center"><a href="guides/evidence.md"><img src="assets/spatial-evidence.svg" width="660" alt="Swapping the objects, probing a frozen state, and intervening on a candidate signal support different conclusions."></a></p>

[Compare the controls, findings, and limits of nine representative studies →](guides/evidence.md)

## Find a source by its citation number

The chapter guides follow the survey’s numbering. Start with a subsection to see what it cites, or look up a reference to see where it appears. The index follows the **December 9, 2026** manuscript and includes all **482 references**, from empirical studies to technical reports and background readings.

[Browse references 1–482](references/README.md) · [Download the structured bibliography](data/references.json)
