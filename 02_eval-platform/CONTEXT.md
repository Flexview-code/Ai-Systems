# 02 Evaluation Platform

## Purpose
Answer the question "how do we know the AI is right?" with numbers.
Runs a test set against a system, scores every answer, and compares runs over time
so any change (new prompt, new model, new chunking) shows whether quality went up or down.

## Inputs
- `01_doc-assistant/output/test-set.md` (first test set)
- Later: test sets from 03, 04, and 05
- A small set of human-graded examples to calibrate the judge

## Process
1. Store test cases: question, expected answer, expected source.
2. Run the target system on each case and record answer, sources, time, and cost.
3. Score with code where possible (did it cite the right page?) and with an
   LLM judge where needed (accuracy, relevance, faithfulness to sources,
   hallucination, safety).
4. Compare the judge with human grades; adjust the judge prompt until they agree.
5. Report: scores per metric, failures listed, comparison with the previous run.
6. Compare models and prompts side by side (ties back to MODEL_GUIDE.md).

## Outputs
- `app/`: runner, scorer, and a results page
- `output/runs/`: one results file per run
- `output/PLAN.md`, `output/DECISIONS.md`, `output/DONE.md`

## Human check
Dimitrios grades 20 answers himself; the judge must agree on most of them.

## Key concepts to teach
Test set, ground truth, LLM-as-judge, faithfulness vs accuracy, regression,
baseline, observability, cost and latency tracking, why "looks good" is not a metric.

## Done when
One command runs the full test set on system 01 and produces a report that
flags any drop from the previous run. Every later stage must use it.
