# Ananya Tiwari

I write Rust, Python, Go and TypeScript, mostly for model serving, document search and data pipelines. You can reach me on [LinkedIn](https://www.linkedin.com/in/ananya-tiwari0212/).

Four projects are below. The charts plot the raw results saved in each repository, so you can check them.

<br>

## Stratum

A gateway that sits in front of LLM workers and picks which one gets each request. It saves the choice and the reason to disk before it sends anything. Four requests from a local round-robin run:

```text
0b89574e  worker-0  round-robin index 0
2acc71db  worker-1  round-robin index 1
ae23a7d9  worker-0  round-robin index 0
6f528602  worker-1  round-robin index 1
```

The gateway is written in Rust, and a Go program reads the log. A second strategy, meant to reuse prompts a worker has already cached, is still being tested.

[Code](https://github.com/ananyat6979-commits/Stratum) · [Run it without a model](https://github.com/ananyat6979-commits/Stratum#try-it-without-a-model)

<br>

## Model Collapse Observatory

I fine-tuned DistilGPT-2 on Wikipedia mixed half and half with its own output. The perplexity of its writing fell from a median of 14.2 to 4.2, which looked like model collapse. Then I fine-tuned a fresh copy on Wikipedia alone, and it fell to 5.3.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/perplexity-small-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/perplexity-small-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/perplexity-dark.svg">
  <img src="assets/perplexity-light.svg" alt="Perplexity of 200 samples per condition. Median 14.2 before fine-tuning, 5.3 after Wikipedia alone, 4.2 after Wikipedia mixed with the model's own output." width="100%">
</picture>

Each dot is one sample. About nine tenths of the drop showed up without any synthetic text. I have done one training run per condition, so the size of the remaining gap could change.

[Code](https://github.com/ananyat6979-commits/Model-Collapse-Observatory) · [Data for the Wikipedia run](https://github.com/ananyat6979-commits/Model-Collapse-Observatory/blob/main/g_human_ablation.json)

<br>

## DocMind

Search over PDFs and Word files, with a language model that drafts an answer from what it finds. I tested a small 1.5B model on 200 HotpotQA questions, each of which needs two passages. In 95 of them it had both passages and still said it could not find an answer.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/questions-small-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/questions-small-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/questions-dark.svg">
  <img src="assets/questions-light.svg" alt="200 questions by outcome. 40 matched the reference answer, 51 gave a different answer, 109 said they could not find one. 95 of those 109 had both passages." width="100%">
</picture>

DocMind shows each draft next to the quotes it used, and a reviewer can approve, correct or reject it.

[Code](https://github.com/ananyat6979-commits/DocMind) · [Recorded runs](https://ananyat6979-commits.github.io/DocMind/) · [Evaluation](https://github.com/ananyat6979-commits/DocMind/blob/main/docs/EVALUATION.md)

<br>

## Data Integrity Compiler

I duplicated one row in New York's taxi zone table, the one for Newark Airport, and ran 2.87 million trips from January 2024 through the join. Every Newark pickup was counted twice, which added 50 trips and $4,134.35.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/newark-small-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/newark-small-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/newark-dark.svg">
  <img src="assets/newark-light.svg" alt="Newark Airport pickup revenue by day in January 2024, with the same amount added again by the duplicate row." width="100%">
</picture>

The pipeline found the duplicate, blocked the run and left the previous tables in place.

[Code](https://github.com/ananyat6979-commits/Data-Integrity-Compiler) · [Saved reports](https://github.com/ananyat6979-commits/Data-Integrity-Compiler/tree/main/results/m1)

<br>

## Smaller or unfinished

[The Living Internet](https://github.com/ananyat6979-commits/The-living-internet) picks one story a day out of public GitHub events.

[MARKETSCAR](https://github.com/ananyat6979-commits/MARKETSCAR) decides whether an automated price change should go through, based on how far prices have drifted. It has only run on replays.
