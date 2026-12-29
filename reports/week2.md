# Week 2 Report: Aditya (adi-IITB1809)

## Setup
- Laptop OS (and WSL or Colab?): Windows, with WSL (Ubuntu)
- Ollama model I used: None; I used the no-model/fallback path
- AI help with this report: I decided the points and gave them to an AI tool, which reworded them.

## Task 1: Running code safely
1. What I tried first: I implemented syntax checking, verdict classification, and the sandbox run path for Python and C++.
2. What went wrong or confused me: I initially had to distinguish timeout, memory, output, signal, and ordinary runtime failures clearly.
3. What I did about it (docs, a friend, AI): I read the task's verdict rules and used the provided `_run_with_limits` and compiler pieces.
4. One thing I understand now: "OK" only means the program exited normally; it does not mean the answer is correct.

## Task 2: The bug set
1. What I tried first: I implemented the logic and correct-entry checkers and added four entries for my GitHub username.
2. What went wrong or confused me: Checking a failing input requires the input to follow the problem format and the reference solution to run successfully.
3. What I did about it (docs, a friend, AI): I used the provided reference output and random-input helpers, then ran `scripts/add_entry.py` for each entry.
4. One thing I understand now: A bug set needs both honest bugs and correct code, otherwise the measurement would be misleading.

## Task 3: The stress tester
1. What I tried first: I implemented deterministic random testing and greedy shrinking for counterexamples.
2. What went wrong or confused me: Shrinking has to keep calling `still_fails` instead of assuming a candidate is valid.
3. What I did about it (docs, a friend, AI): I followed the candidate loop and used the fixed seed in the tests and practice command.
4. One thing I understand now: Random testing gives evidence, and shrinking makes the evidence easier to understand.

## Task 4: The speed checker
1. What I tried first: I added timing repeats, log-log slopes, predictions, and the speed verdict rules.
2. What went wrong or confused me: Very short runs are noisy, and the distinction between O(n) and O(n log n) is not reliable on one laptop.
3. What I did about it (docs, a friend, AI): I kept only runs above the minimum time, kept the fastest repeat, and used the task's conservative margins.
4. One thing I understand now: "Not sure" is preferable when timings do not give enough evidence to decide.

## Task 5: The tutor's brain
1. What I tried first: I implemented JSON action parsing, the agent loop, evidence enforcement, and reply composition.
2. What went wrong or confused me: Small model replies can contain chatter or malformed JSON, and a model can claim a bug without evidence.
3. What I did about it (docs, a friend, AI): I added a retry, the evidence rule, a fixed fallback plan, and a one-question reply template.
4. One thing I understand now: The model should choose tools, while the tool results supply the facts in the answer.

## Task 6: Measuring the tutor
1. What I tried first: I implemented input verification, row scoring, summaries, and the tools-only evaluation.
2. What went wrong or confused me: An outcome that claims a bug is only "found" if the claimed input really fails the submitted code.
3. What I did about it (docs, a friend, AI): I ran the entry code and the reference code through the sandbox and compared their outputs and verdicts.
4. One thing I understand now: Detection and false-alarm rates must be read together because a tutor that always says "bug" can look successful but is not useful.
