# Ananya Tiwari

I work on model serving, document retrieval and data pipelines. My favourite part is finding out whether the thing actually works.

[LinkedIn](https://www.linkedin.com/in/ananya-tiwari0212/)

<br>

## Stratum

**An LLM gateway that remembers why.**

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/routing-small-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/routing-small-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/routing-dark.svg">
  <img src="assets/routing-light.svg" alt="Four requests from a local run. Each is logged first, then sent to worker 0 or worker 1 in turn." width="100%">
</picture>

When a request lands on the wrong worker, the reason is usually gone by the time anyone looks. Stratum writes each routing decision to an ordered log before the request leaves, and a small Go tool reads it back. The gateway is Rust. You can try it in a few commands, with no model to download.

[Code](https://github.com/ananyat6979-commits/Stratum) · [Try it](https://github.com/ananyat6979-commits/Stratum#try-it-without-a-model)

<br>

## Model Collapse Observatory

**Most of the collapse was something else.**

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/control-small-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/control-small-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/control-dark.svg">
  <img src="assets/control-light.svg" alt="Perplexity by condition. Before fine-tuning 29.01. After human text only 5.49. After half synthetic text 4.31." width="100%">
</picture>

I trained a small language model on text that was half its own output, and its perplexity fell from 29.01 to 4.31. It looked like a clear case of model collapse. Then I ran the control, with human text only, and got about 95% of the same drop. What remains is small but measurable, from one training run per condition.

[Code](https://github.com/ananyat6979-commits/Model-Collapse-Observatory) · [Control data](https://github.com/ananyat6979-commits/Model-Collapse-Observatory/blob/main/g_human_ablation.json)

<br>

## DocMind

**Finding the right passage was the easy part.**

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/answers-small-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/answers-small-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/answers-dark.svg">
  <img src="assets/answers-light.svg" alt="200 dots, one per question. 40 are highlighted as answered exactly." width="100%">
</picture>

On 200 HotpotQA questions, the retriever put 94% of the supporting passages in its top five, chosen from ten per question. A small 1.5B reader then answered 40 exactly. So DocMind shows the quote behind every draft answer and leaves the decision to a person.

[Code](https://github.com/ananyat6979-commits/DocMind) · [Evidence notebook](https://ananyat6979-commits.github.io/DocMind/) · [Evaluation](https://github.com/ananyat6979-commits/DocMind/blob/main/docs/EVALUATION.md)

<br>

## Data Integrity Compiler

**What one duplicate row costs.**

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/duplicate-small-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/duplicate-small-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/duplicate-dark.svg">
  <img src="assets/duplicate-light.svg" alt="One duplicated row fans out into 50 extra trips worth 4,134.35 dollars, stopped at a publication gate." width="100%">
</picture>

I copied a single row in a lookup table, then joined it to 2.87 million New York taxi trips. The result gained 50 trips and $4,134.35 that never existed. The pipeline caught it, refused to publish, and kept the last good version live.

[Code](https://github.com/ananyat6979-commits/Data-Integrity-Compiler) · [Evidence](https://github.com/ananyat6979-commits/Data-Integrity-Compiler/tree/main/results/m1)

<br>

## Also here

[The Living Internet](https://github.com/ananyat6979-commits/The-living-internet) turns a day of public GitHub events into a short documentary.

[MARKETSCAR](https://github.com/ananyat6979-commits/MARKETSCAR) is a prototype safety gate for automated pricing.
