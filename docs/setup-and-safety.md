# Setup and safety

## Before importing
- Import the JSON into a non-production n8n workspace.
- Reconnect your own Groq, Google Drive and Gmail credentials. Credential references are intentionally removed from the public export.
- Recreate or map the target n8n Data Table used for structured briefs.
- Reconfigure form endpoints, Drive destination and Gmail trigger settings.
- Confirm that the workflow is inactive while configuring.

## Test plan
1. Submit a short text request with deliberately missing details.
2. Upload a searchable PDF.
3. Test a scanned image/PDF and inspect OCR quality.
4. Send a synthetic request to the Gmail intake.
5. Confirm all three routes produce the expected structure.
6. Check that missing dates, budgets and quantities are flagged rather than invented.
7. Confirm the original PDF/image is preserved in the intended Drive location.

Use synthetic examples for public demonstrations. Do not publish real client emails, attachments, contact information or private Drive links.
