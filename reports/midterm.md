# Midterm report

Name: Aditya Kumar Shah
Roll number: 24B0741
Improvement option (A, B, C or D): None 

<!-- About one page in total, in your own words. Mentioning that AI helped you understand something is fine. -->

## 1. How my tutor answered one doubt

I traced `hidden-06` (`sliding-window-max`, C++ code using a deque of values that fails on duplicate elements). The evaluation script called Week 2's `solve_doubt` directly in tools mode (no LLM), with the language taken from the entry (`"cpp"`).

The syntax gate passed, so the tutor ran the sample tests and then the stress tester against `brute.py`. Stress testing found a failing input (`2 1\n-2 -2\n`) where the code crashed with a runtime error on an empty container (`main.cpp:15`). It finished in 12.61 seconds with 0 model calls and replied:

> What I found:
> On the input
> 2 1
> -2 -2
> the expected output is '-2 -2', but your code ended with RE: main.cpp:15: Error: attempt to access an element in an empty container.
>
> A question to think about:
> Look at the error and the line it points to. What values do the variables on that line have for this input?
>
> To read: Monotonic stack and deque > Monotonic deque for sliding window maximum; Sliding window and two pointers > Common bugs

## 2. My improvement and its numbers

I skipped the optional Part 2, so there are no before/after numbers for an improvement. One clear weakness I saw while running the hidden doubts is that in tools mode, the syntax gate stops the entire pipeline on `syntax_and_logic` doubts.

On `hidden-10` (`next-greater`), the code had both a missing `)` on line 9 and a logic bug (`<=` instead of `<`, which pops equal elements). My tutor correctly reported the syntax error on line 9 in 0.0 seconds, but it never reached the stress tester or notes-based logic check for the `<=` bug. If I were to change one thing, I would let the LLM repair the syntax error and re-run the logic checks automatically, while keeping the syntax error message in the final reply.

## 3. One failure I could not fix

My tutor got 7 of 8 buggy hidden doubts right (with 0 of 2 false alarms on correct code, 0 unbacked bug claims, 1 of 1 syntax lines found, and 0 leaks). The single failure was `hidden-10` (`next-greater`, `fails_hidden_test`).

Because line 9 was missing a closing parenthesis (`print(*ans`), the program could not run, so the syntax gate returned early. In `--mode tools` (no language model), there is no automatic syntax repair step, so the tutor could not execute the code to discover that `while stack and a[stack[-1]] <= a[i]:` also fails on `2\n1 1\n`. Another smaller weakness I noticed in the outputs is noisy note retrieval on some entries—for example, `hidden-09` (`pair-sum-count`) returned Segment Tree and Inclusion-Exclusion headings instead of hash-map/counting notes, and `hidden-03` (`first-occurrence`) returned Mo's algorithm and Dijkstra instead of binary search.

## 4. What I would try next

I would fix the notes retrieval query (Option A from the midterm menu) so that `To read:` suggestions are consistently relevant even without an LLM. Specifically, I would build a better query using the problem's topic/doubt type and failing behavior rather than mostly the raw title/description, and map common doubt types directly to `patterns/` notes (for example, `binary_search_pitfalls.md` for `first-occurrence`).

To measure it fairly, I would run `python scripts/midterm_measure.py --option notes --label before` first, make the change, run `--label after`, and compare them with `--compare` on the 15 mentor entries—reporting the exact `k of 15` score (right note in the top 2) and making sure `pytest tests/week2 -v` still passes.
