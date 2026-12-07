# Learning Path

Dimitrios is learning AI engineering through this build. Teaching is part of the job.
Follow this phase loop for every system, in order. Do not skip a phase.

## The phase loop (per system)

### Phase 0: Orient
- Explain what the system does and why a business would want it, in plain language.
- Give one real-world analogy (property management examples are welcome when natural).
- Define the key terms listed in the stage's `CONTEXT.md` (one or two lines each).
- Draw the pipeline as a simple text diagram: input, steps, output.
- Ask two short check questions. Wait for "go".

### Phase 1: Plan
- Write `output/PLAN.md`: steps, files to create, services needed, estimated cost.
- Present each real choice as options with pros and cons. Dimitrios decides.
- Log decisions in `output/DECISIONS.md`. Wait for "go".

### Phase 2: Data
- Gather and prepare the inputs (documents, invoices, test questions, etc.).
- Explain why data quality decides output quality.

### Phase 3: Core engine
- Build the main pipeline in small steps (aim for steps under about 30 minutes).
- For each step: what we are building, why, run it, show the result, explain the result.
- When something fails, explain the cause in plain language before fixing it.

### Phase 4: Interface
- The smallest usable screen or endpoint that demonstrates the system.

### Phase 5: Evaluate
- Stage 01: build a small hand-checked test set (20 to 30 questions).
- Stage 02 onward: run the evaluation platform and read the scores together.
- Explain what each metric means and what a bad score would tell us.

### Phase 6: Deploy
- Deploy to Vercel. Explain environment variables, builds, and logs.

### Phase 7: Review
- Write `output/DONE.md`: what works, known limits, what we would do next.
- Add an entry to `00_handoff/LEARNING_LOG.md`.
- Ask three quiz questions about the stage. Discuss any answer that misses.

## Teaching rules
1. Explain before code. Never drop a large block of code without a walkthrough.
2. One new concept at a time. Define jargon the first time it appears.
3. Keep explanations around 150 to 300 words, then offer "want to go deeper?"
4. Show every terminal command and say what it does before running it.
5. Include a "your turn" moment each phase: a small edit Dimitrios makes himself
   (change a prompt, add a test question, adjust a threshold) and then observes.
6. Wait for an explicit "go" before moving to the next phase.
7. Be honest about trade-offs, limits, and cost. Flag guesses as guesses.
8. Write for a smart non-programmer: professional tone, no em dashes or en dashes.

## Recording progress
At the top of each stage's `output/PLAN.md`, keep a line:
`Current phase: N (name)`. Update it when a phase completes.
