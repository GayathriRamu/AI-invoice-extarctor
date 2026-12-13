### 1. Run n8n with Docker
 
```bash
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 \
  -e GENERIC_TIMEZONE=Europe/London -e TZ=Europe/London \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```
 
Open http://localhost:5678 in your browser and create an owner account.
 
### 2. Create the Google Sheet
 
Create a spreadsheet with three tabs and these headers in row 1:
 
| Tab | Columns |
|---|---|
| Processed | received_at, supplier, invoice_number, invoice_date, subtotal, vat, total, currency |
| Needs review | received_at, supplier, invoice_number, invoice_date, subtotal, vat, total, currency, reason, raw_text |
| Log | received_at, supplier, invoice_number, invoice_date, total, status, reason |
 
### 3. Create the credentials in n8n
 
| Credential | What you need |
|---|---|
| Google Sheets OAuth2 | A Google Cloud project with the Google Sheets and Drive APIs enabled and an OAuth client (Web application) whose redirect URI is `http://localhost:5678/rest/oauth2-credential/callback` |
| Google Gemini (PaLM) API | An API key from Google AI Studio |
| Slack API | A Slack app with a bot token (scope `chat:write`), installed to your workspace, with the bot invited to your channel |
 
Note: while a Google OAuth app is in Testing mode, the token expires after about 7 days and the credential needs reconnecting.
 
### 4. Importing the workflow JSON

The workflow files contain no API keys, tokens or passwords (n8n never exports
credential secrets). Private identifiers (Google Sheet ID, Slack channel,
credential IDs, instance ID and the error-workflow link) were replaced with
placeholders. After importing, a few things need connecting:

1. Import and publish **`error-handler.json`** first, choosing your own Slack credential and channel.
2. Import **`invoice-extractor-v4.json`**. Warnings about missing credentials are expected.
3. On the Gemini, Google Sheets and Slack nodes, select **your own credentials**.
4. In each of the 5 Google Sheets nodes, select **your spreadsheet** and the correct tab (Processed, Needs review or Log).
5. In the Slack node, choose **your channel**.
6. Open the workflow's **Settings > Error workflow** and select the Error Handler (this link is not included in the export).
7. **Publish** the workflow.

If you export your own copy to share, search the file for sheet IDs, channel IDs, email addresses and `pinData` first, and never commit API keys or a `.env` file.
 
## Usage
 
Replace the paths below with the ones set in your two Webhook nodes. Use the **production** URLs once the workflow is published (test URLs contain `webhook-test`).
 
**Text invoice:**
 
```bash
curl -X POST http://localhost:5678/webhook/invoice-v4 \
  -H "Content-Type: application/json" \
  -d '{"invoice_text": "Brightway Cleaning Ltd. Invoice INV-1001. Date: 12 Nov 2026. Subtotal £250.00, VAT (20%) £50.00, Total £300.00"}'
```
 
**PDF invoice:**
 
```bash
curl -X POST http://localhost:5678/webhook/invoice-pdf-v4 \
  -F "file=@sample-data/pdfs/invoice_pdf_1_clean.pdf"
```
 
**Outcomes** (check the exact status strings in your Respond to Webhook nodes and update this table):
 
| Outcome | Where it goes | Response status |
|---|---|---|
| New and valid | Processed tab and Log | [STATUS, e.g. success] |
| New but fails validation | Needs review tab, Log, and a Slack alert | [STATUS, e.g. needs review] |
| Already seen | Nothing written | duplicate |
| Workflow error | Slack alert from the Error Handler | n/a |
