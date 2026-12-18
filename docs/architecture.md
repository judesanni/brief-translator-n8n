# Architecture

Text intake form -> prepare text brief -> Groq interpretation -> finalise structured brief -> upsert record.

PDF / image intake form -> preserve original in Drive -> download for OCR -> extract document text -> prepare OCR brief -> Groq interpretation -> finalise structured brief -> upsert record.

Gmail creative brief intake -> prepare email brief -> Groq interpretation -> finalise structured brief -> upsert record.

## Shared output

The workflow normalises requests into a repeatable brief record. Typical fields include project context, objective, audience, deliverables, timing, assets, constraints and unresolved questions.

The output should preserve the difference between information explicitly supplied, interpretation, and information that is missing and must be confirmed.

## Human review

The structured result is a working draft. A person should confirm dates, scope, budget, deliverable quantities, brand assets and approval ownership before production begins.
