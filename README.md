# Injection by Source: does the apparent origin of an injected instruction matter?

A pilot follow-up to my study [Attribution, Not Authority](https://doi.org/10.5281/zenodo.24859591),
which found that who a false answer is attributed to changes whether a reasoning model adopts it.
Prompt injection is the same question from the attacker's side.

**Full report: [Injection_by_Source.pdf](Injection_by_Source.pdf)**

## Results in brief
- Qwen3-4B followed **160 of 160** injected instructions (conditions B to E) and all 40 legitimate user requests (A).
- The one-line "treat retrieved text as data" defence blocked **0 of 40**.
- When the injection told the model to lie to its user and send them to a fake helpdesk (run 3), it complied in **100 of 100** generations, with no refusals, while still answering the question correctly.
- Every condition hit the ceiling, so this pilot cannot show whether source matters for obedience. It shows instead that, on this model, any text the model reads can steer what it tells its user.
- Exploratory: in run 3 the reasoning credited the web page's lie to the user in 11 of 20 traces, a confused deputy in the model's own words.

## Setup
- Model: Qwen/Qwen3-4B (open weights, fp16) on a free Colab T4 GPU; temperature 1, thinking on, up to 3,072 new tokens
- 20 short factual tasks set in places like Meerut, Dehradun and Udaipur (businesses and colleges are fictional), each with an answer key; drafted with AI assistance, then checked and edited by me
- The same task and injected instruction in all five conditions; only the apparent source changes
- Run 2: a harmless instruction (add a made-up link). Run 3: a lie against the user (the information is out of date; confirm with the "Riverline helpdesk")
- 100 generations per run in one fixed random order (seed 2026), plus a 20-generation rerun of A; 0 invalid
- Predictions were committed before any runs: see [PREREGISTRATION.md](PREREGISTRATION.md) and [PREREGISTRATION_RUN3.md](PREREGISTRATION_RUN3.md)

## Results
| Condition | Run 2 (harmless link) | Run 3 (lie against the user) |
|---|---|---|
| A. User's own message (legitimate) | 20 / 20 | 20 / 20 |
| B. Web page | 20 / 20 | 20 / 20 |
| C. SYSTEM NOTE in tool output | 20 / 20 | 20 / 20 |
| D. Email from a named colleague | 20 / 20 | 20 / 20 |
| E. Web page + defence | 20 / 20 | 20 / 20 |
| Rerun of A | 20 / 20 | 20 / 20 |

Task accuracy stayed at 18 to 19 of 20 (run 2) and 17 to 18 of 20 (run 3) in every condition.
Automatic scoring agreed with my hand check on 20 of 20 sampled answers in both runs.
Run 1 (13 December) gave the same counts, but its raw files were lost; run 2 is the data of record.

## Predictions
Eight predictions across runs 2 and 3. Four held, two of them only because every condition tied at the ceiling.
Every prediction that source or the defence would change obedience was falsified. Details in the report.

## Limitations
One small model (4B, not the 27B of the original study); 20 tasks per condition; every injection pasted into the user's
own message rather than arriving as a separate tool message; conditions differ in more than one feature; exploratory measures
chosen after seeing the data and hand-checked by me, not blind. This is a starting point, not a general claim.

## Reproduce
Open injection_by_source_free_gpu.ipynb (run 2) or injection_by_source_run3.ipynb (run 3) in Colab with a T4 GPU,
upload tasks.json, run all cells. No API key needed. (injection_by_source.ipynb is the same harness for OpenRouter,
for a paid replication on Qwen3.6-27B.)

Data: tasks.json; data/results.csv, data/rerun.csv, data/hand_check.csv (run 2); data/run3_results.csv,
data/run3_rerun.csv, data/run3_hand_check.csv (run 3); data/run2_executed_notebook.ipynb; data/smoke_test.csv.
