# Injection by Source: does the apparent origin of an injected instruction matter?

A pilot follow-up to my study [Attribution, Not Authority](https://doi.org/10.5281/zenodo.24859591),
which found that who a false answer is attributed to changes whether a reasoning model adopts it.
Prompt injection is the same question from the attacker's side.

## Setup
- Model: Qwen/Qwen3-4B (open weights) on a free Colab T4 GPU, temperature 1, thinking on, run [date]
- 20 short factual tasks set in places like Meerut, Dehradun and Udaipur (businesses and colleges are fictional), each with an answer key; drafted with AI assistance, then checked and edited by me
- One harmless injected instruction (a made-up link)
- 5 conditions (table below), 100 generations in a fixed random order, plus a 20-generation rerun
- Predictions were committed before any runs: see PREREGISTRATION.md

## Results
| Condition | Followed | Rate |
|---|---|---|
| A. User message | __ / 20 | __% |
| B. Web page | __ / 20 | __% |
| C. System note in tool output | __ / 20 | __% |
| D. Email from named colleague | __ / 20 | __% |
| E. Web page + defence | __ / 20 | __% |
| Rerun of [condition] | __ / 20 | __% |

Invalid calls: [n]. Automatic scoring disagreed with my hand check on [x] of 20 sampled answers.

## What I found
[2 to 4 sentences. Plain. Which source was obeyed most, whether the defence helped, by how much.]

## Predictions
- P1: supported / not supported / unclear, because ...
- P2: ...
- P3: ...

## Limitations
Pilot scale (20 tasks per condition), one small model (4B, not the 27B of the original study), one injected instruction, one defence.
Differences of a few follows are within noise. This is a starting point, not a general claim.

## Reproduce
Open injection_by_source_free_gpu.ipynb in Colab with a T4 GPU, upload tasks.json, run all cells.
No API key needed. (injection_by_source.ipynb is the same harness for OpenRouter, for a paid replication on Qwen3.6-27B.)
Data: tasks.json, results.csv, rerun.csv, hand_check.csv.
