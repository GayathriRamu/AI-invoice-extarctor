# ⭐️AI Invoice Extractor (n8n + Gemini)

An n8n workflow that reads invoices (pasted text or PDF), extracts the key fields with an LLM, validates them, catches duplicates, routes them to Google Sheets, alerts Slack when a human needs to check one, and reports its own failures through a separate error workflow.

<img width="2328" height="898" alt="image" src="https://github.com/user-attachments/assets/f87235ae-fbee-4c50-8e75-cb9c8cbb7571" />


## ⭐️The problem

Small teams still copy invoice details into spreadsheets by hand, which is slow and error-prone. This project automates the repetitive part and keeps a person in the loop for anything uncertain: invoices that fail validation go to a review queue and trigger a Slack message instead of silently entering the records.

## ⭐️Features

- **Two entry points:** a text webhook and a PDF upload webhook feed the same pipeline
- **Structured extraction:** Gemini returns supplier, invoice number, date, subtotal, VAT, total and currency as JSON (missing values are `null`, never guessed)
- **Validation in code:** required fields present, output is valid JSON, subtotal + VAT equals total (within 1p), and readable text exists (catches scanned PDFs)
- **Duplicate detection:** a Log tab records every unique invoice with its status, and a repeat is rejected whether the first copy was processed or waiting for review
- **Human-in-the-loop:** failed validations go to a Needs review tab with the reason and the original text, plus a Slack alert
- **API-style responses:** the webhook replies with a JSON status for each outcome
- **Reliability:** retry on fail for temporary LLM errors, and a dedicated error workflow with Slack alerts

## ⭐️Tech stack

- n8n (self-hosted Community Edition, Docker)
- Google Gemini API (free tier; Used Gemini 3.5 Flash Lite)
- Google Sheets (data store), Slack (alerts)
- JavaScript (n8n Code nodes), Postman / curl for testing

## ⭐️Repository structure

```
AI-invoice-extractor-n8n/
├── README.md
├── LICENSE
├── workflows/
│   ├── invoice-extractor-final.json
│   └── error-handler.json
├── sample-data/
│   ├── text-invoices.md
│   └── invoice - pdfs
├── screenshots/
│   └── Screenshot-aiInvoiceExtractor.png
|   └── Screenshot-errorHandler.png
└── docs/
    └── extraction-prompt.md
    └── setup.md
```

## ⭐️Test data and results

All data is synthetic. Sample invoices are in `sample-data/`.

| Test | Expected result |
|---|---|
| Clean text invoice | Processed |
| Wrong maths (total does not equal subtotal + VAT) | Needs review: Totals do not match |
| Missing supplier | Needs review: Missing supplier |
| Same invoice sent twice | Second one returns duplicate, nothing saved |
| Same invoice already in review, sent again | Returns duplicate, no second review item |
| Clean PDF | Processed |
| Scanned PDF with no text layer | Needs review: No readable text found |
| No file attached to the PDF webhook | Workflow fails, Error Handler sends a Slack alert |

**Extraction accuracy:** Accuracy test in progress...

## ⭐️Design decisions

- **Validate after the AI.** LLM output isn't guaranteed to be correct, so code checks the required fields and the arithmetic. Anything uncertain goes to a human.
- **A Log tab for duplicates.** Checking only the Processed tab missed invoices that were waiting in review. The Log records every unique invoice with its status, so one lookup covers both.
- **Null instead of guessing.** The prompt tells the model to return null for missing fields, which the validation then flags.
- **A separate error workflow.** Failures alert me with the failing node and message, and the same handler can serve other workflows.
- **Retry on fail** on the LLM node, because free-tier models occasionally return temporary 503 errors.

## ⭐️Limitations

- Runs locally in Docker; the webhooks are not exposed to the internet and have no authentication
- PDFs must contain real text; scanned PDFs are sent to review instead of being read
- The free Gemini tier is rate limited, and model names and limits can change
- Duplicate matching uses supplier and invoice number (normalised for case and spaces), so it is not a fuzzy match
- UK date format and GBP amounts are assumed in the prompt
- Tested only with synthetic invoices; accuracy has not been measured at scale
- Google OAuth in Testing mode needs reconnecting about every 7 days

## ⭐️Testing

I tested the workflow with 20 synthetic invoices covering clean, messy, wrong-maths and missing-field cases. All 20 were routed correctly (processed or needs review), invoice numbers were extracted correctly on all 13 processed invoices, and every review case carried the right reason. The invoices are fake edge cases, so this is not a claim about accuracy on real-world invoices.

## ⭐️Security and privacy

No credentials or API keys are included in this repository. The workflow JSON files have had private IDs replaced with placeholders. Use synthetic data only; do not send real invoices through the free-tier model.
