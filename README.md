# Brief Translator

**Turn scattered creative requests into structured, usable briefs.**

Brief Translator is an n8n workflow that accepts creative requests through three intake routes, extracts relevant information and standardises it into a consistent brief format.

> Portfolio demo: examples are synthetic. Workflow exports are sanitised snapshots, not a hosted service. Credentials have been removed and workflows are set inactive.

## What it does

- **Text form:** captures a request, prepares the submission, uses Groq GPT-OSS 20B to interpret it, finalises the brief and upserts the structured record.
- **PDF / image form:** preserves the original in Google Drive, downloads it for OCR, extracts text, then standardises the brief.
- **Gmail:** captures creative requests received by email and converts the message into the same structured brief format.

The three routes converge on a shared brief structure. Missing details should be flagged for confirmation rather than invented.

## Workflow snapshot

One workflow, 17 nodes, three intake routes: text, PDF/image with OCR, and Gmail.

## Repository map

- workflows/brief-translator-text-pdf.json: sanitised n8n workflow export.
- docs/architecture.md: intake routes and processing logic.
- docs/creative-intake-template.md: reusable input template.
- docs/sample-input.txt: fictional unstructured request.
- docs/sample-output.md: example standardised brief.
- docs/setup-and-safety.md: import, credential and testing notes.

## Example transformation

A short request for a coworking-space launch campaign is converted into a brief with the objective, audience, deliverables, timing, available assets and open questions.

See docs/sample-input.txt and docs/sample-output.md.

## Stack

n8n, Groq GPT-OSS 20B, Google Drive, Gmail and n8n Data Tables.

## Important boundaries

- The current export includes text, PDF/image and Gmail intake.
- Feedback consolidation is not included in this export.
- OCR quality depends on the source document.
- The generated brief is a draft for human review, not an approved production brief.
- The repository does not include credentials, live customer submissions or personal data.

## Importing into n8n

1. Download the JSON from the workflows folder.
2. In n8n, choose Workflows then Import from File.
3. Reconnect Groq, Google Drive and Gmail credentials.
4. Reconfigure form URLs, Data Table references and Drive destinations for your workspace.
5. Test each intake route with synthetic content before activation.

The exported workflow is deliberately inactive. Do not activate it until credentials, storage destinations and form endpoints have been reviewed.

## Walkthrough

[Watch the Brief Translator walkthrough on Vimeo](https://vimeo.com/1254106298).

## Snapshot note

The source export was taken from the project workflow archive on 10 December 2026. The public copy has had credential references and instance-specific metadata removed. Live activation and execution status are not represented here.
