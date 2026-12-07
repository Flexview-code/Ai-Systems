# 03 Invoice Processing

## Purpose
Turn vendor invoices (PDF or photo) into clean, validated records, and send anything
doubtful to a person instead of guessing.

## Inputs
- `reference/`: sample or anonymized vendor invoices (mix of clean, messy, and scanned)
- Optional: a sample chart of accounts or budget lines for matching

## Process
1. Read the file; use OCR when the PDF is a scan or photo.
2. Extract fields with a structured output schema: vendor, invoice number, date,
   subtotal, HST, total, description, budget line (if matched).
3. Validate with code: totals add up, HST rate is plausible for Ontario, date is valid,
   duplicate invoice number check.
4. Give each record a confidence result; low confidence or failed checks go to
   a review queue.
5. Review screen: approve, correct, or reject; corrections are saved.
6. Score with the eval platform (02) on a labelled invoice set.

## Outputs
- `app/`, `output/PLAN.md`, `output/DECISIONS.md`, `output/DONE.md`
- `output/test-set.md`: invoices with correct field values

## Human check
Dimitrios reviews the queue and confirms the flagged items deserved flagging.

## Key concepts to teach
OCR, structured outputs, JSON schema, validation rules vs AI judgement,
confidence, human-in-the-loop, false positives vs false negatives.

## Done when
Clean invoices extract correctly; every bad or unclear invoice lands in review;
eval scores recorded in 02.
