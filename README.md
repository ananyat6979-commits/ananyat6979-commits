# Hi, I'm Ananya

I build data pipelines, and AI tools whose answers people can check. Before this I spent about two and a half years at BT Group, working on reporting and analytics.

I'm looking for analyst, applied AI and AI deployment roles, in India or abroad. [LinkedIn](https://www.linkedin.com/in/ananya-tiwari0212/) is the best place to reach me.

## Stratum

Keeps an AI service answering when part of it breaks. It shares questions between several copies of a model, and moves them to another copy when one fails.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/faults-dark.svg">
  <img align="right" width="340" src="assets/faults-light.svg" alt="Questions answered while one part was broken. The first version answered between 1% and 96%, depending on the fault. The current one answered all of them in all six tests.">
</picture>

After connecting it to DocMind, the project below, I broke one part at a time while questions kept coming. With one of the two model servers down, the first version answered 85% of them. With its only gateway down, it answered 23%. I fixed what broke and added a second gateway, and now it answers all of them in the same tests. If both model servers or the database go down, nobody gets an answer, but people are told right away.

These tests ran on one machine, with stand-ins for the models.

With a real model on two GPUs, sending a question to the copy that had already read its long opening cut the average wait by 22%. Without shared openings it made no difference.

[What broke and how I fixed it](https://github.com/ananyat6979-commits/Stratum/blob/main/docs/postmortems/2026-12-22-one-worker-down.md) · [Speed test](https://github.com/ananyat6979-commits/Stratum/tree/main/benchmarks/results/two_backends_2026-12-23) · [Code](https://github.com/ananyat6979-commits/Stratum)

<br clear="right">

## DocMind

Ask questions about your PDFs and Word files, and see the quotes behind each answer. A person can then approve, correct or reject it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/docmind-dark.svg">
  <img align="right" width="340" src="assets/docmind-light.svg" alt="200 test questions. In 95 the model had both passages and gave no answer, in 91 it gave an answer, and in 14 a passage was missing and it gave no answer.">
</picture>

When I tested it with a small language model on 200 questions, search found the right passages for most of them, but the model often failed to use them. In 95 cases it had what it needed and still said it could not find an answer.

[See recorded runs](https://ananyat6979-commits.github.io/DocMind/) · [Code](https://github.com/ananyat6979-commits/DocMind)

<br clear="right">

## Data Integrity Compiler

Checks data before it reaches a report. If something is wrong, it stops the update and keeps the last good tables.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/integrity-dark.svg">
  <img align="right" width="340" src="assets/integrity-light.svg" alt="Newark Airport fares by day in January 2024, doubled by one duplicated row.">
</picture>

To test it, I duplicated one row in a lookup table used with 2.87 million New York taxi trips. That row would have added $4,134 in fares that nobody paid. The pipeline found it and blocked the update.

[Code](https://github.com/ananyat6979-commits/Data-Integrity-Compiler)

<br clear="right">

## Also here

[The Living Internet](https://ananyat6979-commits.github.io/The-living-internet/) is a website that reads public GitHub activity every day and tells at most one story from it, with the evidence shown. [Model Collapse Observatory](https://github.com/ananyat6979-commits/Model-Collapse-Observatory) is an experiment on what happens when a language model learns from its own writing.

I mostly write Python and SQL. Stratum is in Rust and Go, and The Living Internet's site is in TypeScript.
