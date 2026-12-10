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

**Figure 2. A taxonomy of latent knowledge research across Sections 2–6**

[![Figure 2. A taxonomy of latent knowledge research across Sections 2–6](assets/fig-02.webp)](assets/fig-02.webp)

**Figure 3. Latent knowledge and its access conditions**

[![Figure 3. Latent knowledge and its access conditions](assets/fig-03.webp)](assets/fig-03.webp)

[![Figure 4. In a birthplace example, the model answers Paris, a probe recovers Warsaw, and restoring a candidate signal changes the answer.](assets/fig-04.webp)](assets/fig-04.webp)

**Figure 4.** In this example, a probe recovers Warsaw even though the model answers Paris. Restoring a candidate signal lets us test whether it can change the answer.

[See how this distinction plays out in nine experiments →](guides/evidence.md)

**Figure 5. Probing representations for encoded concepts**

[![Figure 5. Probing representations for encoded concepts](assets/fig-05.webp)](assets/fig-05.webp)

**Figure 6. Causal tracing of factual recall**

[![Figure 6. Causal tracing of factual recall](assets/fig-06.webp)](assets/fig-06.webp)

**Figure 7. Elicitation and control of latent knowledge**

[![Figure 7. Elicitation and control of latent knowledge](assets/fig-07.webp)](assets/fig-07.webp)

**Figure 8. Task readouts from frozen representations**

[![Figure 8. Task readouts from frozen representations](assets/fig-08.webp)](assets/fig-08.webp)

**Figure 9. Local representation intervention and information-flow control**

[![Figure 9. Local representation intervention and information-flow control](assets/fig-09.webp)](assets/fig-09.webp)

**Figure 10. Transfer and fusion of latent knowledge**

[![Figure 10. Transfer and fusion of latent knowledge](assets/fig-10.webp)](assets/fig-10.webp)

**Figure 11. Selecting and testing a cross-model alignment**

[![Figure 11. Selecting and testing a cross-model alignment](assets/fig-11.webp)](assets/fig-11.webp)

**Figure 12. Source contributions and interference in knowledge fusion**

[![Figure 12. Source contributions and interference in knowledge fusion](assets/fig-12.webp)](assets/fig-12.webp)

**Figure 13. A framework for evaluating latent knowledge in foundation models**

[![Figure 13. A framework for evaluating latent knowledge in foundation models](assets/fig-13.webp)](assets/fig-13.webp)

**Figure 14. Capability domains involved in latent knowledge evaluation**

[![Figure 14. Capability domains involved in latent knowledge evaluation](assets/fig-14.webp)](assets/fig-14.webp)

**Figure 15. Four perspectives on knowledge representation stability**

[![Figure 15. Four perspectives on knowledge representation stability](assets/fig-15.webp)](assets/fig-15.webp)

**Figure 16. Five research directions for latent knowledge**

[![Figure 16. Five research directions for latent knowledge](assets/fig-16.webp)](assets/fig-16.webp)
