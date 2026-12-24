# Hi, I'm Ananya

I build data pipelines, and AI tools whose answers people can check. Before this I spent about two and a half years at BT Group, building dashboards and reports for people in the UK, the US and India, and checking that the billing matched the work.

I'm looking for analyst, applied AI and AI deployment roles, in India or abroad. [LinkedIn](https://www.linkedin.com/in/ananya-tiwari0212/) is the best place to reach me.

Below are three short stories from my projects. In each one, something looked fine and wasn't.

## Stratum

Picture a café with two cooks and one waiter. The cooks are copies of an AI model, and each can only handle a few orders at a time. The waiter decides who gets the next one. Stratum is the waiter.

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/cafe-small.svg">
  <img width="100%" src="assets/cafe.svg" alt="A comic about a café, in three pictures. Before, a cook walks out, and 30 of 748 orders are lost. Before, a cook falls asleep at the stove while the waiter thinks everything looks fine, and 157 of 749 orders are lost. Now the waiter asks the cooks if they are awake and gives the order to the one who is, and none of 744 orders are lost, either way.">
</picture>
</p>

**A frozen server was five times worse than a stopped one.** A cook who walks out is easy to notice, because the orders start coming back. A cook who falls asleep still takes every order and never finishes one. So now Stratum asks every server every two seconds whether it's awake, and moves the questions of one that isn't. In the same tests it lost none. If both are out, nobody gets an answer, but people are told right away.

These tests ran on one machine, with stand-ins for the models. With a real model on two GPUs, sending a question to the server that had already read its long opening cut the average wait by 22%. Without shared openings it made no difference.

[How I broke it and fixed it](https://github.com/ananyat6979-commits/Stratum/blob/main/docs/postmortems/2026-12-22-one-worker-down.md) · [Speed test](https://github.com/ananyat6979-commits/Stratum/tree/main/benchmarks/results/two_backends_2026-12-23) · [Code](https://github.com/ananyat6979-commits/Stratum)

## DocMind

Say you ask a question in a library. The librarian finds the right pages, and someone else reads them and writes you an answer, with the quotes marked. DocMind does this with your PDFs and Word files. You can then approve, correct or reject the answer.

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/library-small.svg">
  <img width="100%" src="assets/library.svg" alt="A comic about a library, in three pictures. The librarian finds the two right pages for 177 of 200 questions. The reader has both pages open, with the answer marked, and still says it is not in there, 95 of those 177 times. Two piles of cards show the questions that got no answer: 14 because the search missed a page, and 95 because of the reader.">
</picture>
</p>

**The reader gave up more than half the time, with the answer in front of it.** I used 200 questions with known answers, and a small language model as the reader. For 177 of them, both pages it needed were on the table, and in 95 of those it still said the answer wasn't there. Only 14 questions went unanswered because a page was missing, so the reader is the part to fix.

[See recorded runs](https://ananyat6979-commits.github.io/DocMind/) · [Code](https://github.com/ananyat6979-commits/DocMind)

## Data Integrity Compiler

If a guest list has one name on it twice, that guest gets counted twice. Reports have the same problem when two lists are matched, and no error appears. Data Integrity Compiler checks the lists first. If something is wrong, it stops the update and keeps the last good report.

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/taxis-small.svg">
  <img width="100%" src="assets/taxis.svg" alt="A comic about New York taxis, in three pictures. An inspector finds Newark Airport twice in a list of taxi zones. Every ride from there is counted twice, which makes the total $4,134 too high, while a man with a report says the average looks normal. Then a check stops the wrong numbers at a barrier, and the last good report stays up.">
</picture>
</p>

**One copied line added $4,134 that nobody paid, and the average fare didn't move.** To test the check, I copied the line for Newark Airport in a list used with 2.87 million New York taxi trips. All 50 rides from there were counted twice. The total and the number of rides doubled together, so the average stayed the same and nothing looked wrong. The check found the copied line and blocked the update.

[Code](https://github.com/ananyat6979-commits/Data-Integrity-Compiler)

## Also here

[The Living Internet](https://ananyat6979-commits.github.io/The-living-internet/) is a website that reads public GitHub activity every day and tells at most one story from it, with the evidence shown. [Model Collapse Observatory](https://github.com/ananyat6979-commits/Model-Collapse-Observatory) is an experiment on what happens when a language model learns from its own writing.

I mostly write Python and SQL. Stratum is in Rust and Go, and The Living Internet's site is in TypeScript.
