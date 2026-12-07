# AI Systems Workspace

Five AI systems, built in order, by someone learning AI engineering as he builds.
Read this file first, then load only what the current step needs.

## Who you are working with
Dimitrios: licensed condominium manager in Ontario, non-technical founder.
He wants to understand every stage, not just receive code.
Before any build work, read `00_handoff/LEARNING_PATH.md` and follow its phase loop.

## Where things are
- `00_handoff/PROJECT_BRIEF.md`: what we build, why, decisions, open questions
- `00_handoff/LEARNING_PATH.md`: the phase loop and teaching rules (mandatory)
- `00_handoff/MODEL_GUIDE.md`: which model to use for each phase
- `00_handoff/STACK_AND_SETUP.md`: stack, accounts, secrets, Supabase, network
- `00_handoff/LEARNING_LOG.md`: one entry per finished phase
- `01_` to `05_`: one folder per system, in build order. Each holds:
  - `CONTEXT.md`: inputs, process, outputs, human check, concepts to teach
  - `reference/`: fixed source material for that system
  - `app/`: that system's code
  - `output/`: plans, decisions, eval results, and `DONE.md` when finished

## Status
Status is what exists in the `output/` folders.
Current stage = the lowest-numbered folder without `output/DONE.md`.
Current phase = the last phase recorded in that folder's `output/PLAN.md`.

## Rules
- Never commit secrets. Use `.env.local` (gitignored) and cloud environment variables.
- No confidential condo data: no owner names, units tied to people, in camera
  minutes, or account numbers. Use public, sample, or anonymized documents.
- Explain, then build, then check, then log. Small steps. Wait for "go" between phases.
- Record non-obvious decisions in the stage's `output/DECISIONS.md` with the reason.
- Anything Dimitrios reads: plain, professional English, no em dashes or en dashes.
- Before stage 03, the eval platform (02) must score every new system.
