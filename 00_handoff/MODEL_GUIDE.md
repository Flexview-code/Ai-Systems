# Model Guide

Two separate choices:
- **Build model:** the model running Claude Code while we build. Switch with `/model`.
- **Runtime model:** the model each finished system calls through the Claude API.

These are recommendations, not fixed rules. Check current pricing in the Claude docs.

## Build model, by phase

| Phase | Model | Why |
|-------|-------|-----|
| 0 Orient | Opus 5.5 | Best explanations and analogies; sets up understanding |
| 1 Plan | Opus 5.5 | Architecture and trade-off decisions are costly to get wrong |
| 2 Data | Sonnet 5.5 | Routine scripting and file handling |
| 3 Core engine | Sonnet 5.5 | Strong, faster, cheaper for day-to-day coding |
| 3 Hard bug (stuck after two tries) | Opus 5.5 | Deeper reasoning for root causes |
| 4 Interface | Sonnet 5.5 | Standard web work |
| 5 Evaluate (design the tests and judge) | Opus 5.5 | Eval design needs careful reasoning |
| 5 Evaluate (run tests, fix small issues) | Sonnet 5.5 | Routine |
| 6 Deploy | Sonnet 5.5 | Routine; Haiku 5.5 for trivial config edits |
| 7 Review and quiz | Opus 5.5 | Better at teaching and spotting gaps |
| Quick edits, renames, formatting | Haiku 5.5 | Fastest and cheapest |

Fable 5.2 is not needed for this plan. Keep it in reserve for a problem Opus 5.5 cannot solve.

Exceptions by stage: use Opus 5.5 for all of Phase 1 and 3 in stage 02 (eval platform)
and stage 05 (voice), because both have subtle design problems.

## Runtime model, by system (model strings for the API)

| System | Task | Suggested model |
|--------|------|-----------------|
| 01 Document assistant | Answer from retrieved passages | `claude-sonnet-5-5` |
| 01 Document assistant | Embeddings | Not a Claude model. Choose in Plan phase (Voyage AI is the provider Anthropic points to; alternatives exist) |
| 02 Eval platform | Judge | `claude-opus-5-5` (judge with a stronger model than the one judged) |
| 03 Invoice processing | Extraction | `claude-haiku-5-5`; escalate low-confidence invoices to `claude-sonnet-5-5` |
| 04 Research assistant | Search and reasoning | `claude-sonnet-5-5`; optional `claude-opus-5-5` for the final report |
| 05 Voice receptionist | Conversation | `claude-haiku-5-5` or `claude-sonnet-5-5` (speed matters on a call); speech handled by a voice provider |

Lesson built in: comparing models on cost, speed, and quality is exactly what the
eval platform (02) is for. Test these choices rather than trusting this table.
