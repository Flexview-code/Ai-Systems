# 04 Research Assistant

## Purpose
Take a research question, search several sources, compare what they say, and write a
short report where every claim is backed by a citation that actually supports it.
Conflicting information is flagged, not hidden.
Example: "What are an Ontario condo corporation's obligations for reserve fund studies?"

## Inputs
- A web search API (chosen in Plan phase)
- The document store from 01 (internal documents as an additional source)

## Process
1. Break the question into sub-questions (the agent plans its own searches).
2. Search, fetch, and extract relevant passages from several sources.
3. Draft the report with citations.
4. Verify: a second pass checks each citation against its source passage and removes
   or flags any claim the source does not support.
5. Flag disagreements between sources and note source date and authority.
6. Score with the eval platform (02): citation accuracy and unsupported claims.

## Outputs
- `app/`, `output/PLAN.md`, `output/DECISIONS.md`, `output/DONE.md`
- `output/test-set.md`: research questions with known good sources

## Human check
Dimitrios spot-checks 10 citations by opening the sources himself.
Reports are research aids, not legal advice.

## Key concepts to teach
Agents and tool use, planning loops, search APIs, source verification,
citation faithfulness, conflicting sources, stopping conditions, cost control for agents.

## Done when
Reports cite real sources that support each claim; conflicts are flagged;
eval scores recorded in 02.
