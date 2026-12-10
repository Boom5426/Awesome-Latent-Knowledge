# Awesome Latent Knowledge Papers

**English** · [简体中文](README.zh-CN.md)

A model can miss a fact in one question and recall it when the question is rephrased. Our survey, **Understanding and Harnessing Latent Knowledge in Large Foundation Models**, examines what a model has learned, when it can express that knowledge, and which information actually guides its decisions.

[Project page](https://latentknowledge.org/) · [Evidence from representative studies](guides/evidence.md)

## Survey roadmap

![Sections 1 and 2 introduce access conditions. Sections 3–6 cover discovery, elicitation, transfer, and evaluation. Section 7 develops open questions.](assets/roadmap-en.svg)

| Section | Research question |
|---|---|
| [1 · Introduction](guides/01-introduction.md) | When does a correct answer show what the model knows? |
| [2 · Foundations and organization](guides/02-foundations.md) | Under what conditions does prior learning count as latent? |
| [3 · Discovery and validation](guides/03-discovery.md) | Which experiments separate readable information from information used in a decision? |
| [4 · Elicitation and control](guides/04-elicitation.md) | What supplied the information behind an improved answer? |
| [5 · Transfer and fusion](guides/05-transfer.md) | What can the recipient do on new inputs, and does it still need the donor? |
| [6 · Evaluation of knowledge and capabilities](guides/06-evaluation.md) | How stable is access to an item, and how well does an internal signal predict reliability? |
| [7 · Challenges and future directions](guides/07-open-questions.md) | What independent observation could validate or overturn a model-derived claim? |

## What can a probe tell us?

Suppose a model says the cup is on the right when the image places it on the left. A probe may still recover the correct relation. Four details determine how to interpret that result.

![A cup-and-book example connects knowledge content, internal carrier, research operation and validation evidence.](assets/evidence-map-en.svg)

[See how this distinction plays out in nine experiments →](guides/evidence.md)
