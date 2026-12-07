# First prompt for Claude Code

Set the model to Opus 5.5 (`/model`), then paste:

---

Read CLAUDE.md, then 00_handoff/PROJECT_BRIEF.md, 00_handoff/LEARNING_PATH.md,
00_handoff/MODEL_GUIDE.md and 00_handoff/STACK_AND_SETUP.md.

Then:
1. Summarize in under 200 words what we are building and how we will work together.
2. Walk me through the account checklist in STACK_AND_SETUP.md and tell me which items
   I still need to do. Do not ask me to paste any key into the chat.
3. Start stage 01 (Document assistant), Phase 0: Orient, exactly as LEARNING_PATH.md
   describes. Stop after the check questions and wait for my "go".

Tell me whenever you recommend switching models, based on MODEL_GUIDE.md.

---

## Resuming later
Paste:

Read CLAUDE.md and find the current stage and phase from the output folders.
Remind me in a few lines where we are and what we learned last time
(00_handoff/LEARNING_LOG.md), then continue the phase loop.
