# Project Brief

## Origin
An Instagram reel argued that a basic chatbot (an LLM API wired to a chat box) does not
prove AI engineering skill, and proposed five systems instead. Its core message: real AI
engineering is processing data, retrieving information, connecting tools, validating
outputs, evaluating performance, and handling failures, then documenting and deploying.

## Goal
Build all five as working, deployed systems, and understand each one well enough to
explain it to a board, a developer, or an investor. Learning is a first-class goal:
see `LEARNING_PATH.md`.

## The five systems (in build order)

| # | System | Skills it teaches | Condo version (assumption) | Done when |
|---|--------|-------------------|----------------------------|-----------|
| 01 | Document assistant | RAG, document processing, embeddings, vector database, retrieval | Ask questions across a declaration, by-laws, rules, and sample minutes | Every answer cites the document, page, and passage |
| 02 | Evaluation platform | LLM evaluation, LLM-as-judge, regression testing, observability | Scores system 01 on a test set, then every later system | A score report after each change; regressions flagged |
| 03 | Invoice processing | OCR, structured outputs, data validation, human-in-the-loop | Vendor invoices: vendor, invoice number, date, amount, HST | Doubtful invoices land in a human review queue |
| 04 | Research assistant | Search integration, agents, source verification | Legal and vendor research with cited reports | Every citation supports its claim; conflicts are flagged |
| 05 | Voice receptionist | Speech to text, text to speech, tool calling, API integration | After-hours line that checks a calendar and books a slot | Booking confirmed by voice; handles interruptions and errors |

## Why this order
- 01 first: it is the foundation. 03 and 04 reuse its document store and retrieval code.
- 02 second: every later system gets measured from day one, which is the habit that
  separates production AI from demos.
- 05 last: telephony, latency, and interruptions make it the hardest and costliest to test.

Alternative considered: the reel's order (01, 05, 03, 04, 02).
For: simplest to follow. Against: nothing is measured until the very end, and the
hardest system comes second.

## Key decisions
- One GitHub repo (this one) holding the workspace and all five apps, each in its own
  `app/` folder. For: one clone gives a cloud session everything; one `CLAUDE.md`.
  Against: a larger repo. Each app still deploys as its own Vercel project.
- ICM-style layout: folders organize the work and context. ICM does not provide
  retrieval, evaluation, or voice; those are code we write.
- Condo use cases (assumption, see open questions).

## Data rules
- Use public, sample, or anonymized documents only.
- Never load owner names tied to units, in camera minutes, collections files, or account numbers.
- Real client documents need employer permission and a privacy review first.
- Ownership of anything later used commercially should be settled in writing
  before any company deployment.

## Out of scope for now
Multi-user accounts, billing, mobile apps, production-grade security review.

## Open questions
- Condo use cases or generic portfolio versions? Current assumption: condo.
- Who builds? Assumption: Dimitrios, using Claude Code, learning as he goes.
- Embedding provider for 01 (decide in 01 Plan phase; see MODEL_GUIDE.md).
- Voice provider for 05 (decide in 05 Plan phase).

Planning board: https://claude.ai/artifact/7W5yT8LMRkTSoSBsp4c8CM
