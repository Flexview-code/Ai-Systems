# 01 Document Assistant

## Purpose
Upload condominium governing documents and ask questions in plain English.
Answers come only from the documents and show exactly where each fact came from.
Example: "What is the notice period for a pet complaint?" gives an answer plus the
document name, page, and highlighted passage.

## Inputs
- `reference/`: public or sample declaration, by-laws, rules, sample minutes (PDF).
  Anything confidential goes in `reference/private/` (gitignored) or not at all.

## Process (phase loop from LEARNING_PATH.md)
1. Load PDFs and extract text with page numbers.
2. Split text into chunks (with overlap) and keep page metadata.
3. Create embeddings and store them in Supabase pgvector.
4. On a question: embed it, retrieve the closest chunks, send them to Claude.
5. Claude answers only from those chunks, with citations; says "not found" otherwise.
6. Simple web page: upload, ask, see answer with clickable sources.

## Outputs
- `app/`: the working app
- `output/PLAN.md`, `output/DECISIONS.md`
- `output/test-set.md`: 20 to 30 hand-checked questions with expected answers and pages
  (this becomes the first test set for stage 02)
- `output/DONE.md`

## Human check
Dimitrios checks 10 answers against the source documents before stage is marked done.

## Key concepts to teach
RAG, chunking, embeddings, vector database, similarity search, grounding,
citations, hallucination, "I don't know" behaviour, context window.

## Decisions to make in Plan phase
Embedding provider; chunk size and overlap; how many chunks to retrieve;
PDF text extraction library.

## Done when
Every answer cites document and page; unanswerable questions get "not found";
the test set passes at a level Dimitrios accepts.
