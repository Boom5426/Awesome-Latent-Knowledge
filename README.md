# Awesome Latent Knowledge Papers

**English** · [简体中文](README.zh-CN.md)

A model can miss a fact in one question and recall it when the question is rephrased. Our survey, **Understanding and Harnessing Latent Knowledge in Large Foundation Models**, examines what a model has learned, when it can express that knowledge, and which information actually guides its decisions.

[Project page](https://latentknowledge.org/) · [Evidence from representative studies](guides/evidence.md)

## Survey roadmap

[![Figure 1. The survey follows a spatial judgment about a cup and a book through discovery, elicitation, transfer and evaluation.](assets/fig-01.webp)](assets/fig-01.webp)

**Figure 1.** The cup and book anchor a question that runs through the survey. Can another model reuse the same spatial knowledge on a new scene?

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

[![Figure 4. In a birthplace example, the model answers Paris, a probe recovers Warsaw, and restoring a candidate signal changes the answer.](assets/fig-04.webp)](assets/fig-04.webp)

**Figure 4.** In this example, a probe recovers Warsaw even though the model answers Paris. Restoring a candidate signal lets us test whether it can change the answer.

[See how this distinction plays out in nine experiments →](guides/evidence.md)
