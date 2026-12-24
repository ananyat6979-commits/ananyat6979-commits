# Hi, I'm Ananya

I build data pipelines, and AI tools whose answers people can check. Before this I spent about two and a half years at BT Group, working on reporting and analytics.

I'm looking for analyst, applied AI and AI deployment roles, in India or abroad. [LinkedIn](https://www.linkedin.com/in/ananya-tiwari0212/) is the best place to reach me.

## DocMind

Ask questions about your PDFs and Word files, and see the quotes behind each answer. A person can then approve, correct or reject it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/docmind-dark.svg">
  <img align="right" width="340" src="assets/docmind-light.svg" alt="200 test questions. In 95 the model had both passages and gave no answer, in 91 it gave an answer, and in 14 a passage was missing and it gave no answer.">
</picture>

I tested it with a small language model on 200 questions. Search found the right passages for most of them, but the model often failed to use them. In 95 cases it had what it needed and still said it could not find an answer.

[See recorded runs](https://ananyat6979-commits.github.io/DocMind/) · [Code](https://github.com/ananyat6979-commits/DocMind)

<br clear="right">

## Data Integrity Compiler

Checks data before it reaches a report. If something is wrong, it stops the update and keeps the last good tables.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/integrity-dark.svg">
  <img align="right" width="340" src="assets/integrity-light.svg" alt="Newark Airport fares by day in January 2024, doubled by one duplicated row.">
</picture>

I tested it on 2.87 million New York taxi trips by duplicating one row in a lookup table. That row would have added $4,134 in fares that nobody paid. The pipeline found it and blocked the update.

[Code](https://github.com/ananyat6979-commits/Data-Integrity-Compiler)

<br clear="right">

## Stratum

Shares requests between several copies of a language model, and records why each one went where it did.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stratum-dark.svg">
  <img align="right" width="340" src="assets/stratum-light.svg" alt="Eight conversations of eight messages. Taking turns switched worker 29 times, routing by history switched 0 times.">
</picture>

It can take turns, or send a conversation back to the copy that has already read it. In a test with stand-in models, taking turns switched copies 29 times and routing by history never did. When I ran it with a real model on two GPUs, with long shared openings in the prompts, routing by history cut the average wait by 22%, and a second, longer run gave 23%. With no shared openings it made no difference.

[See the result](https://github.com/ananyat6979-commits/Stratum/tree/main/benchmarks/results/two_backends_2026-12-23) · [Code](https://github.com/ananyat6979-commits/Stratum)

<br clear="right">

## Model Collapse Observatory

An experiment on what happens when a language model learns from its own writing.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/collapse-dark.svg">
  <img align="right" width="340" src="assets/collapse-light.svg" alt="Perplexity of 200 texts before training, after training on Wikipedia only, and after training on Wikipedia and the model's own text. The last two look alike.">
</picture>

Its writing became far more predictable, which is the expected sign of damage. Then I trained a fresh copy on Wikipedia only, and about nine tenths of the change appeared there too. Most of it came from the new subject matter.

[Code](https://github.com/ananyat6979-commits/Model-Collapse-Observatory)

<br clear="right">

## Also here

[The Living Internet](https://ananyat6979-commits.github.io/The-living-internet/) is a website that reads public GitHub activity every day and tells at most one story from it, with the evidence shown. [MARKETSCAR](https://github.com/ananyat6979-commits/MARKETSCAR) is a prototype that decides whether an automated price change is safe to make.

I mostly write Python, SQL, Rust, Go and TypeScript.
