# Week 1 Report: Aditya Kumar Shah (adi-IITB1809)

## Setup
- LLM provider and model: Groq, `qwen/qwen3.8-27b` (the default `llama-3.3-70b-versatile` is no longer available there)
- Embedding model: `all-MiniLM-L6-v2`, plus `bge-small-en-v1.5` for the comparison
- Levels completed per task: T0: 1-2-3, T1: 1-2-3, T2: 1-2-3, T3: 1-2-3, T4: 1-2-3, T5: 1-2-3. All 40 tests pass.

## Task 0: First LLM call
`chat()` works against the fake client in the tests. It retries with a longer wait each time (5s, then 10s) and logs time and tokens for every call. `summary()` prints the totals.

**Best hallucination caught**
- **Question:** "What is a sqrt tree, and what are its preprocessing time and query time?"
- **LLM answer:** O(1) queries with O(n log n) preprocessing. It then described overlapping power-of-two ranges, which is a sparse table, and changed its own definition twice ("Actually, let me be more precise", "Wait").
- **Correct answer:** O(1) queries, but O(n log log n) preprocessing and memory. It splits the array into blocks of about √n, then splits each block again the same way.
- **Why it went wrong:** sqrt trees are rare, while sparse tables and sqrt decomposition are everywhere. My guess is that it filled the gap with the closest common thing it knew.
- With RAG, the same question gave the correct O(n log log n), with the right article cited.

It got the well-known ones right, including O(n) for building a heap. For Dijkstra with negative edges it correctly said no, but the example it gave doesn't actually break Dijkstra.

**What changing the system prompt did:** "first-year student, one small example, max 5 sentences" turned "Explain two pointers" into exactly 5 plain sentences. "You are a pirate" kept the content correct but made it long and full of pirate talk. So the system prompt controls length and style a lot.

**Level 3**
- **Latency:** median 0.9 s per call over 89 calls. The average is 7.4 s because some calls had to wait for the free-tier rate limit.
- **Tokens per call:** plain questions used about 47 in and 569 out. RAG used about 2237 in and 103 out. 14 of the 29 plain answers hit the 800-token limit and were cut off.
- **Temperature:** at 0, all three answers were identical. At 1.0 the wording changed each time, but the meaning didn't. We use 0 so that a change in the results comes from what we changed, not from chance.

## Task 1: Corpus and chunking
164 articles.

| | fixed-size | heading-based | headings only, no size rules |
|---|---|---|---|
| chunks | 1858 | 1119 | 1038 |
| min / median / max size | 108 / 1000 / 1000 | 62 / 1199 / 7061 | 31 / 978 / 15775 |

The 7061 is a single block that can't be split without cutting through code.

**Two badly cut fixed-size chunks**, both from the Dijkstra article:
- `graph/dijkstra.md#f7` stops in the middle of the main loop, right after `if (d[v] == INF) break;`. The part that actually relaxes the edges is in the next chunk, so anyone who gets only this one sees half an algorithm.
- `graph/dijkstra.md#f10` starts with the last lines of the path-restoring code, then has the references, then a list of Codeforces links. It is about three things and useful for none of them.

**One design decision:** I made the noise filter a bit wider. It only dropped exact matches like "Practice Problems", so "Practise Problems" and "Practice problems:" got through. I noticed because a list of knapsack practice links was the top BM25 result for "how do I order tasks so each comes after the ones it depends on". I added that spelling, "Reference" and "Literature", and made it ignore a colon at the end. That removed 5 chunks. BM25 and embedding scores stayed the same, and hybrid Recall@5 went from 0.68 to 0.72, which is just one extra question. I kept it because a list of links can never answer a doubt anyway.

## Task 2: BM25
**Worked example:** the IDF of both "negative" and "weights" is 0.470, and the scores for "negative weights" are `[0.963, 1.039, 0.0]`, the same as the hand calculation in the notes.

**Worked well**
- "fenwick tree prefix sum": all 5 results are from the Fenwick article. "Fenwick" is in only 16 of 1119 chunks, so it has a very high IDF (4.22).
- "why can sparse table do range minimum in O(1)": the top 3 are all from the sparse table article, because the question uses the article's own words.

**Failed**
- "how do I order tasks so each comes after the ones it depends on": the top result is about suffix arrays. The question never says "topological", so BM25 is left matching common words like "order" and "each".
- "can I paint a graph with two colours": the tree painting article takes the top 3 because of the word "paint". The right article (bipartite check) is 4th.

**Level 3**
- **Speed:** 57.8 ms per query with plain loops, 0.54 ms with an inverted index, so about 100 times faster. Both versions give the same scores.
- **Library comparison:** on 5 benchmark questions, `rank_bm25` had 4 or 5 of the same top-5 chunks as mine, but the order matched exactly only once. The difference is in IDF. The library's formula goes negative for words in more than half the chunks, and it replaces those with a fixed value. So "n" (in 721 chunks) gets 1.38 while "o" (in 471 chunks) gets 0.32, which means the more common word counts more. The `1 +` inside our log avoids this, so I think ours is more sensible.
- **k1 and b:** Recall@5 was 0.675 with the default (1.5, 0.75). The best was 0.725, for (1.2, 1.0), (1.5, 1.0) and (2.0, 0.75). On 20 questions that gap is one question, and MRR drops for all three, so I kept the default.

## Task 3: Embeddings
| query | BM25 good? | embeddings good? |
|---|---|---|
| fenwick tree prefix sum | yes, all 5 | yes, all 5 |
| how do I order tasks so each comes after the ones it depends on | no, unrelated articles | no, but closer: all about job scheduling |
| can I paint a graph with two colours | partly, right article 4th | no, not in the top 5 |
| why can sparse table do range minimum in O(1) | yes, top 3 | yes, all 5 |
| how many ways to share identical sweets between kids | yes, 1st | yes, 2nd |

**When does each win?** BM25 wins when the question shares an unusual word with the article. In my chocolates question, "identical" and "ways" were enough to put stars and bars first, while embeddings put it 7th. Embeddings win when the idea is the same but the words are too common to help. For "nodes painted with two colours so that no edge joins the same colour", embeddings put the bipartite article 1st and BM25 put it 6th.

I expected embeddings to handle the "order tasks" question. They matched the meaning of "tasks" and gave job scheduling, which is related but the wrong topic.

**Level 3**
- **Cache:** the first build took 82 s, and loading it again takes 0.02 s. The file name depends on the model and the chunks, so changing either one can't load old vectors by mistake.
- **MiniLM vs bge-small:** bge got better Recall@5 (0.66 vs 0.61) but worse MRR (0.56 vs 0.63), and took about 4 times longer to embed. It is not a clear upgrade on our questions. The query prefix does matter: without it, bge drops to 0.56 Recall@5.
- **Why RRF uses ranks:** BM25 scores here go up to about 37 and cosine similarities stay under 1. Adding them directly would let BM25 decide everything.

## Task 4: Benchmark and evaluation
There are only 20 questions right now (10 from the mentors and my 10), so **one question is worth 0.05**. I treated small gaps as noise.

**All questions:**

| retriever | recall@1 | recall@3 | recall@5 | recall@10 | mrr |
|---|---|---|---|---|---|
| bm25 | 0.39 | 0.61 | 0.68 | 0.74 | 0.57 |
| dense | 0.47 | 0.57 | 0.61 | 0.78 | 0.63 |
| hybrid | 0.47 | 0.58 | 0.72 | 0.78 | 0.65 |

**My 10 questions:**

| retriever | recall@1 | recall@3 | recall@5 | recall@10 | mrr |
|---|---|---|---|---|---|
| bm25 | 0.40 | 0.60 | 0.70 | 0.70 | 0.51 |
| dense | 0.45 | 0.50 | 0.50 | 0.80 | 0.54 |
| hybrid | 0.45 | 0.60 | 0.70 | 0.70 | 0.57 |

Recall@5 and MRR disagree here. BM25 beats embeddings on Recall@5 but loses on MRR. So BM25 gets the right article into the top 5 a little more often, but when embeddings find it, it tends to be higher up.

**5 failures analyzed:**
1. **Longest part of a word that reads the same both ways** (wanted Manacher). The question never says "palindrome". BM25 matched "slow" and "fast" and returned the tortoise and hare article. Embeddings at least stayed with string algorithms.
2. **One-way streets and groups** (wanted strongly connected components). BM25 matched "group" and went to string hashing. Embeddings took the streets literally and returned Manhattan distance.
3. **Party menu wishes** (wanted 2-SAT). Nothing in the question sounds like the article, which talks about clauses and implications. The best embedding similarity was only 0.26, so no chunk was really a match.
4. **Shortest path with negative roads** (mentors-01, wanted Bellman-Ford and Dijkstra). Bellman-Ford came first, but several of its chunks and similar shortest-path articles filled the top 5, so Dijkstra was left out. This is only half a failure.
5. **Same friend group** (mentors-02, wanted DSU). BM25 had it 3rd and embeddings had it 2nd, but hybrid dropped it to 8th. They had picked *different* chunks of the DSU article, and RRF merges chunks, not articles, so neither got points from both lists.

### Level 3 experiments

**Chunking**

| corpus | bm25 R@5 / MRR | dense R@5 / MRR | hybrid R@5 / MRR |
|---|---|---|---|
| fixed-size | 0.66 / 0.58 | 0.71 / 0.68 | 0.72 / 0.68 |
| headings only | 0.68 / 0.53 | 0.61 / 0.61 | 0.70 / 0.68 |
| headings + size rules | 0.68 / 0.57 | 0.61 / 0.63 | 0.72 / 0.65 |

Heading chunks did not win, and for embeddings fixed-size was better. My best guess is that MiniLM only reads the first 256 tokens, and 771 of my 1119 chunks are longer than that, so the end of those chunks is never embedded. Fixed-size chunks stop at 1000 characters, so they lose less. I haven't tested this. A smaller `max_chars` would be the way to check.

This also only measures whether the right *article* was found. It doesn't see that a fixed-size chunk may be half a code block, which matters once the LLM has to read it.

**BM25 tuning**, Recall@5 / MRR:

| k1 | b=0.3 | b=0.5 | b=0.75 | b=1.0 |
|---|---|---|---|---|
| 0.9 | 0.58 / 0.56 | 0.68 / 0.58 | 0.68 / 0.57 | 0.68 / 0.55 |
| 1.2 | 0.58 / 0.59 | 0.63 / 0.59 | 0.68 / 0.57 | 0.73 / 0.54 |
| 1.5 | 0.63 / 0.59 | 0.63 / 0.59 | 0.68 / 0.57 | 0.73 / 0.52 |
| 2.0 | 0.66 / 0.60 | 0.63 / 0.59 | 0.73 / 0.56 | 0.68 / 0.51 |

**Embedding model and hybrid**

| retriever | recall@1 | recall@3 | recall@5 | recall@10 | mrr |
|---|---|---|---|---|---|
| MiniLM | 0.47 | 0.57 | 0.61 | 0.78 | 0.63 |
| bge-small | 0.38 | 0.54 | 0.66 | 0.76 | 0.56 |
| BM25 + MiniLM | 0.47 | 0.58 | 0.72 | 0.78 | 0.65 |
| BM25 + bge-small | 0.57 | 0.73 | 0.73 | 0.80 | 0.73 |

**Is the difference real?** At top 5, hybrid beats BM25 on 2 questions and loses on 1, which proves nothing. Against embeddings it is better on 4 and worse on 1, which is a bit more convincing but still a small sample.

**All 7 hybrid (BM25 + MiniLM) misses by category:**

| category | count | questions |
|---|---|---|
| everyday wording, article uses technical terms | 3 | mine 04, 06, 08 |
| several correct articles, only some in the top 5 | 3 | mentors 01, 07, 08 |
| good chunks lost while merging the lists | 1 | mentors 02 |

For the first group, better chunking won't help much. Rewriting the question into technical words before searching might. For the other two, limiting how many chunks one article can take in the top 5, or merging by article, looks worth trying.

**Recommendation:** use **hybrid**. It had the best or joint best Recall@5 in every comparison with the default settings, and it covers for BM25 and embeddings when one of them misses. BM25 + bge-small had the best MRR (0.73), so I would test that pair again once everyone's questions are merged.

## Task 5: RAG with citations
**Summary line** (BM25, my 10 questions plus 5 that the notes can't answer):

> 15 questions. RAG answers with at least one citation: 8/15. Answers citing a source that doesn't exist: 0/15. Answers saying 'not in my notes': 8/15.

The 8 "not in my notes" are the 5 unanswerable questions and 3 of mine where search missed the article. One of those 3 also had a citation, so it is counted in both numbers.

**Verdicts on my 10 questions:** plain LLM better on 6, RAG better on 2, 2 ties.

- **RAG clearly better: linked list loop (02).** RAG gave short, correct steps, all in the source. The plain LLM had the right idea, but its worked example was wrong: it moved the fast pointer from node 5 to node 3 instead of node 2, so the pointers met in the wrong place. A beginner tracing it by hand would get confused.
- **Plain LLM better: chocolates (03).** Both used stars and bars, but the plain LLM worked it out to 286. RAG stopped at C(13, 10), with broken formatting.
- **RAG failed: longest palindrome (04).** BM25 returned the tortoise and hare article, so RAG said it couldn't find the answer. The plain LLM explained Manacher's algorithm properly. This was a search failure, not an LLM failure.

I didn't expect the plain LLM to win this often. These are well-known topics, so the model already knows them. RAG helped more on the rare one (sqrt tree).

### Level 3

**Unanswerable questions:** I asked about centering a div, Raft, Bloom filters, skip lists and red-black tree balancing. RAG refused **5 out of 5**.

**Citation faithfulness: 7/10.** I compared 10 cited sentences with the chunks they cite. Two of the bad ones are in question 01: they cite a chunk about counting paths in a graph for claims about computing 3^(10^18). The third is in question 07. It is a true statement, but it cites the wrong chunk of the right article. The checker passed all three, because it only checks that the source number exists.

**Prompt experiment, removing the "if the sources do not contain the answer" rule:** I expected it to start making things up, but it still declined all 5. What changed is that it no longer used the exact sentence, and it added citations to unrelated sources, like "[S1][S2][S3][S4][S5]". So our checker counted all 5 as cited answers and none as "not found". The rule matters at least as much for checking the output as for the refusal itself.

**Number of sources (BM25):**

| k | my questions answered |
|---|---|
| 2 | 5/10 |
| 5 | 7/10 |
| 10 | 7/10 |

With 2 sources it lost questions 01 and 09, because the right article was ranked 4th and 3rd. With 10, it could also name strongly connected components for question 06, but still had no algorithm for it.

**Retriever choice (k=5):**

| retriever | recall@5 on my questions | questions answered |
|---|---|---|
| bm25 | 0.70 | 7/10 |
| dense | 0.50 | 5/10 |
| hybrid | 0.70 | 7/10 |

Better Recall@5 did lead to more answers, and here the numbers match exactly. The right article isn't always enough, though. For question 01, BM25 found the binary exponentiation article but the wrong part of it, and the answer was vague. Hybrid found a better chunk and explained the squaring properly.

## Reflection
- The most surprising thing this week: cutting every 1000 characters, which looks clearly worse when you read the chunks, did better than headings for embedding search.
- What still feels fuzzy: how to tell a real improvement from luck with so few questions. I can count wins and losses, but I don't know how many questions would be enough.
- 3 questions for my mentor:
  1. Should we judge chunking by the right article, or by the right section? I think the answer could change which chunker wins.
  2. When one article fills most of the top 5, is it better to limit chunks per article or to rerank?
  3. For questions with no technical words at all, is rewriting the question with an LLM the usual fix, or is a better embedding model enough?
