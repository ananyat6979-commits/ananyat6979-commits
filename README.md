# Ananya Tiwari

I build inference and data systems, and I run the experiment that could prove them wrong.

Rust, Python, Go and TypeScript. Sequential testing, retrieval evaluation, data contracts.

[LinkedIn](https://www.linkedin.com/in/ananya-tiwari0212/)

### An inference gateway that keeps its receipts

[Stratum](https://github.com/ananyat6979-commits/Stratum) is an LLM gateway in Rust. It commits each routing decision to an ordered log before the request leaves, and a Go tool reads the log back. A Python engine supplies the sequential tests for comparing routing strategies. You can run the round-robin path in a few commands without downloading a model.

### The control that changed my conclusion

I fine-tuned a small language model on a mix that was half its own output and watched its perplexity fall from 29.01 to 4.31. That looked like model collapse. Then I repeated the training with no synthetic text at all.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/control-dark.svg">
  <img src="assets/control-light.svg" alt="Perplexity by condition. Before fine-tuning 29.01. Fine-tuned on human text only 5.49. Fine-tuned on half synthetic text 4.31." width="100%">
</picture>

The human-only control accounts for about 95% of the drop. The part left for synthetic text is small but detectable (Mann-Whitney p < 0.001, 200 samples per condition, one training run each).

[Model Collapse Observatory](https://github.com/ananyat6979-commits/Model-Collapse-Observatory) · [control data](https://github.com/ananyat6979-commits/Model-Collapse-Observatory/blob/main/g_human_ablation.json)

## More work

**[DocMind](https://github.com/ananyat6979-commits/DocMind)** · Python, PostgreSQL, Docker<br>
Document question answering that shows the quoted passage behind each draft answer. On 200 HotpotQA questions with ten supplied passages each, retrieval reached 94% recall at five while a 1.5B reader got 20% exact match. The app therefore shows answers as unverified drafts for a person to check. [Evidence notebook](https://ananyat6979-commits.github.io/DocMind/) · [Evaluation](https://github.com/ananyat6979-commits/DocMind/blob/main/docs/EVALUATION.md)

**[Data Integrity Compiler](https://github.com/ananyat6979-commits/Data-Integrity-Compiler)** · Python, DuckDB<br>
A pipeline that checks a join before publishing its result. I duplicated one row in the zone table joined to 2.87 million NYC taxi trips. It added 50 rows and $4,134.35 of false revenue, and the gate blocked the run and kept the last good version live. [Evidence](https://github.com/ananyat6979-commits/Data-Integrity-Compiler/tree/main/results/m1)

**[The Living Internet](https://github.com/ananyat6979-commits/The-living-internet)** · TypeScript, Python, DuckDB<br>
A daily pipeline and scroll-driven site that turn public GitHub events into short stories, with event IDs and archive hashes kept behind each one. I am correcting the rules for silence and growth stories, so treat the published archive as provisional.

**[MARKETSCAR](https://github.com/ananyat6979-commits/MARKETSCAR)** · Python<br>
A prototype policy gate that opens, throttles or locks automated pricing for a given drift score, and signs a receipt. Tested on three replays with hand-written scores. Live drift detection is not connected yet.
