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

Later I repeated the failure tests with a real model of 7 billion parameters on two GPUs. With one part at a time stopped, frozen or slowed down, 3,546 of 3,547 questions were answered. Then I put the whole system on Kubernetes, which spreads it over several machines, so I could switch off an entire machine. That lost 24 of 2,062 questions. When it was the machine with the main database, nearly all questions were turned down until a copy took over, which took up to 80 seconds. My three machines were containers on one computer, with stand-ins for the models. I haven't run it in a real cloud yet.

### How Stratum works

Stratum is a gateway, a program that stands between an app and the servers that run the AI model. The app sends every question to Stratum, and Stratum decides which server answers it.

1. The question joins one line inside Stratum, oldest first. A server only gets what it can start right away, so if it breaks, only the few questions it was working on have to start over. When the line is full, new questions are turned down at once and told when to try again.
2. Stratum works out how long the question would wait at each server. It counts the answers that server still has to finish, adds this one, and multiplies by how slow the server has been lately. The shortest wait wins. When I made one server ten times slower, it finished 7 answers and the other one 729.
3. The choice and the reason for it are saved to a log on disk. No answer leaves before that's done, so I can look up which server wrote it, even after a crash.
4. Every two seconds, Stratum asks each server for a sign of life. If one is silent twice in a row, or stops sending words for too long, its questions start over at the other server. This is called failover. A question gets two tries at most, because more would pile extra work onto a system that's already in trouble.
5. The answer goes back once it's complete. There are two copies of Stratum too, and the app switches to the second if the first one stops.

There's another way to pick a server, and it's the one behind the 22% above. A model keeps what it has just read in memory, and can skip it when the next question starts the same way. So Stratum remembers which openings each server has read, in blocks of 64 bytes, and prefers the server with the longest match.

The gateway and the log are written in Rust, with Axum and a small database called redb. The gateway adds less than 25 milliseconds to 95% of the questions. A Go program reads the log, and the load tests are in Python. Ollama runs the models, Docker Compose starts everything with one command, and Grafana shows how long each step took. On every change to it, GitHub starts the whole system, breaks four parts of it, and fails the check if too many questions get lost.

Here are the same five steps in the café.

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/cafe-path-small.svg">
  <img width="100%" src="assets/cafe-path.svg" alt="The five steps of Stratum, drawn as a café. One: people join one line, oldest first, and when it is full the next person is told at once when to come back. Two: the waiter picks the cook who will be free first, and a spare waiter stands ready. Three: the choice is written into a book before any answer leaves. Four: one cook falls asleep, and the order moves to the other one. Every two seconds the cooks are asked if they are awake. Five: the finished order goes out to the person who asked.">
</picture>
</p>

[How I broke it and fixed it](https://github.com/ananyat6979-commits/Stratum/blob/main/docs/postmortems/2026-12-22-one-worker-down.md) · [Speed test](https://github.com/ananyat6979-commits/Stratum/tree/main/benchmarks/results/two_backends_2026-12-23) · [GPU test](https://github.com/ananyat6979-commits/Stratum/blob/main/docs/postmortems/2026-12-22-one-worker-down.md#with-a-larger-model-on-two-gpus) · [Kubernetes test](https://github.com/ananyat6979-commits/Stratum/tree/main/system/kubernetes) · [Code](https://github.com/ananyat6979-commits/Stratum)

## DocMind

Say you ask a question in a library. The librarian finds the right pages, and someone else reads them and writes you an answer, with the quotes marked. DocMind does this with your PDFs and Word files. You can then approve, correct or reject the answer.

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/library-small.svg">
  <img width="100%" src="assets/library.svg" alt="A comic about a library, in three pictures. The librarian finds the two right pages for 177 of 200 questions. The reader has both pages open, with the answer marked, and still says it is not in there, 95 of those 177 times. Two piles of cards show the questions that got no answer: 14 because the search missed a page, and 95 because of the reader.">
</picture>
</p>

**The reader gave up more than half the time, with the answer in front of it.** I used 200 questions with known answers, and a small language model as the reader. For 177 of them, both pages it needed were on the table, and in 95 of those it still said the answer wasn't there. Only 14 questions went unanswered because a page was missing, so the reader is the part to fix.

So I looked for the reason. The reader had to say whether there was an answer before it had looked for one. Now it first copies the sentence that comes closest, compares it with the question, and only then decides. After that it takes a second look, and can take its answer back. I tried it on 600 new questions, half of them without an answer. It gave a right answer to 64% of those that have one, up from 49%. Of those that have none, it still answered 16%, down from 32%. It also gives up on 30% of the questions that have an answer, so there's more to do. This was one small model on English text from Wikipedia, and every answer now takes two requests instead of one.

### How DocMind works

The language model never sees your whole file. DocMind finds the five passages that fit your question best, and the model has to answer from those, with quotes. This is called retrieval-augmented generation, or RAG.

When you add a file:

1. A separate program opens it and takes out the text, with the page numbers. That program is cut off from the network, can't change your files and only gets a little memory, because a PDF or Word file from outside can be broken or harmful.
2. The text is cut into passages of up to 1,200 characters, between paragraphs where possible. Each passage repeats about 100 characters from the end of the one before, so a sentence that got cut can still be found.
3. A small model called E5 turns each passage into 384 numbers that stand for its meaning. Passages about the same thing get similar numbers, even if they use different words. This is called an embedding. I chose E5 after a test with Hindi questions, where it had 75.9% of the right passages in its top five and an English-only model had 0.8%.

When you ask a question:

4. The question is turned into 384 numbers too, and the five passages with the closest numbers are picked. I also tried adding a keyword search and a second model that sorts the results again. That found 89% of the needed passages instead of 94%, so it's switched off.
5. The language model gets the question and the five passages. For every claim it makes, it has to give the exact quote and say which passage it's from. It can also say that the answer isn't there. To decide that, it first copies the sentence that comes closest and compares it with the question. If it does answer, it gets one more short question, with only the quoted passage in view: does this text really give that answer? If not, the answer is taken back.
6. Ordinary code, with no AI in it, looks for each quote in its passage and compares the numbers in the claim with the numbers in the quote. If something doesn't match, the answer is held back.
7. A quote can be real and still not prove the claim. In a review of 25 claims, that happened twice. So every answer is marked unverified until you approve, correct or reject it.

It's written in Python, with FastAPI for the service and Streamlit for the screens. The passages and their numbers are stored in PostgreSQL with pgvector, or in SQLite when it runs on one laptop. The language model can be a hosted one (Groq) or a local one that gets its questions through Stratum.

Here are the same seven steps in the library.

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/library-path-small.svg">
  <img width="100%" src="assets/library-path.svg" alt="The seven steps of DocMind, drawn as a library. Once, when you add a file. One: PDF and Word files are opened in a separate, locked room. Two: the text is cut into passages. Three: each passage gets a place on a map, where passages that mean similar things sit close together. Every time you ask a question. Four: your question lands on the same map, and the five closest passages are picked up. Five: the reader writes an answer from those five, with a quote for every claim. Six: every quote is looked up in your file, and the answer is held back if one is missing. Seven: you approve it, correct it or reject it.">
</picture>
</p>

[See recorded runs](https://ananyat6979-commits.github.io/DocMind/) · [Test of the new reader](https://github.com/ananyat6979-commits/DocMind/tree/main/reports/releases/r16) · [Code](https://github.com/ananyat6979-commits/DocMind)

## Data Integrity Compiler

If a guest list has one name on it twice, that guest gets counted twice. Reports have the same problem when two lists are matched, and no error appears. Data Integrity Compiler checks the lists first. If something is wrong, it stops the update and keeps the last good report.

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/taxis-small.svg">
  <img width="100%" src="assets/taxis.svg" alt="A comic about New York taxis, in three pictures. An inspector finds Newark Airport twice in a list of taxi zones. Every ride from there is counted twice, which makes the total $4,134 too high, while a man with a report says the average looks normal. Then a check stops the wrong numbers at a barrier, and the last good report stays up.">
</picture>
</p>

**One copied line added $4,134 that nobody paid, and the average fare didn't move.** To test the check, I copied the line for Newark Airport in a list used with 2.87 million New York taxi trips. All 50 rides from there were counted twice. The total and the number of rides doubled together, so the average stayed the same and nothing looked wrong. The check found the copied line and blocked the update.

### How Data Integrity Compiler works

It's a data pipeline, a program that turns a raw file into tables a report can use. New York publishes a file of its taxi trips for every month, and this pipeline adds up the fares by day and by zone. January 2024 has 2,964,624 trips.

1. It compares the columns in the file with the ones it expects. If one is missing, or there's a new one it doesn't know, the run stops until someone has looked.
2. It takes out the rows that break a rule, and counts them. The rules are in a small text file that anyone can read, called a data contract. A fare can't be below zero, the distance has to be above zero, and the times and the zone have to be there. In January 2024 that took out 94,436 rows.
3. It matches every trip with a list of 265 zones, because a trip only comes with a zone number. This step is called a join, and it's the one from the story. If a zone is on the list twice, SQL returns each of its trips twice and shows no error.
4. It checks the result. Each zone may be on the list only once, and as many trips have to come out as went in. With the copied line, 2,870,188 went in and 2,870,238 came out.
5. It saves the new tables in a new folder. One small file tells the report which folder to read, and that file is replaced in a single step, after every check has passed. So the report shows all of the new numbers or all of the old ones, never a mix. If a check fails, the old ones stay, and a note says what went wrong. When I copied the line, it named that line, the 50 trips and the $4,134.35.

DuckDB does the heavy work. It runs SQL inside the Python program, straight on the trip files, so there's no database server to set up. A month takes 7 to 8 seconds on a free Kaggle machine. A small dbt project then adds up the fares by borough from the checked tables, and compares every daily total with the pipeline's own. For January 2024, all 6,859 matched.

Here are the same five steps with taxis.

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/taxis-path-small.svg">
  <img width="100%" src="assets/taxis-path.svg" alt="The five steps of Data Integrity Compiler, drawn as New York taxis. One: the file for January 2024 arrives with 2,964,624 rows, and everything stops if a column is missing or new. Two: an inspector turns away a taxi with a fare below zero. 94,436 rows broke a rule, and each is counted. Three: a list of 265 zones turns the number on a taxi into a name, such as JFK Airport. Four: 2,870,188 rides went in, and the same number has to come out. Five: one sign turns from the old report to the new one if every check passed, and stays on the old one if not.">
</picture>
</p>

[Code](https://github.com/ananyat6979-commits/Data-Integrity-Compiler)

## Also here

[The Living Internet](https://ananyat6979-commits.github.io/The-living-internet/) is a website that reads public GitHub activity every day and tells at most one story from it, with the evidence shown. [Model Collapse Observatory](https://github.com/ananyat6979-commits/Model-Collapse-Observatory) is an experiment on what happens when a language model learns from its own writing.

I mostly write Python and SQL. Stratum is in Rust and Go, and The Living Internet's site is in TypeScript.
