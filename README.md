![n8n workflow canvas: Gmail trigger, CV PDF and national ID extraction, LLM scoring, Google Sheets logging, and the accept or reject reply](assets/workflow-cover.png)

# HR CV Screening — n8n Workflow

An n8n workflow that screens job applications end to end. It reads the CV and the Egyptian national ID attached to each application email, scores the candidate against the role with an LLM, logs the result to Google Sheets, and sends the accept or reject reply, with nobody opening the inbox.

## What it does

- Reads the text of the attached CV PDF.
- Reads the Egyptian national ID card image attached to the same email: Arabic name, address and the 14-digit national number.
- Scores the candidate out of 10 against the job requirements in the prompt, and lists the weak points.
- Checks the documents are complete (CV present, ID present, national number valid) and flags what is missing.
- Logs one row per applicant to Google Sheets.
- Sends an interview invitation or a rejection reply, written to the candidate.

## The pipeline

1. **Gmail Trigger** polls the inbox every minute for application emails. The default filter is `subject:("data analyst" OR "data analysis")`; change it to the subject your role uses.
2. **Get a message** fetches the full message with its attachments.
3. **Code in JavaScript1** splits the attachments: the PDF becomes `cv_pdf`, the first image becomes `id_image`. If no ID image is attached it inserts a 1x1 transparent PNG, so the model node never stalls on a missing image.
4. **Extract from File** pulls the text out of the CV PDF.
5. **Merge** combines the CV text with the original item, by position.
6. **Basic LLM Chain** (with **OpenRouter Chat Model**) reads the CV text and the ID image together and returns raw JSON: candidate name, email, phone, skills; the Arabic name, address, 14-digit number and serial code from the ID card; a score out of 10 against the job requirements; the weak points; and a drafted rejection email.
7. **Code in JavaScript** parses the model output, normalises Arabic-Indic digits, validates the national ID (14 digits, starts with 2 or 3, real birth date, age between 10 and 100, and it also tries the digits in reverse), sets the document status, and turns the result into a decision: a score of 6 or more with both documents present is an initial acceptance, anything less is a rejection.
8. **Append row in sheet** writes one row per applicant: name, ID name, email (falls back to the sender's address), phone, national ID, birth date, age, address, skills, document status, score, weak points, decision and rejection email.
9. **If** routes on the decision.
10. **Acceptance** and **Rejection** (both Gmail) send the interview invitation or the rejection reply.

## Stack

n8n · OpenRouter (`openai/gpt-4o-mini` by default) · Gmail · Google Sheets

## Import it into your own n8n

1. In n8n: **Workflows → Import from File** and select `hr-cv-screening-n8n.json`.
2. Open each node with a credential warning and reconnect it (next section).
3. In **Append row in sheet**, choose your own spreadsheet (`documentId` ships as `YOUR_GOOGLE_SHEET_ID`) and confirm the sheet name.
4. Adjust the Gmail Trigger filter to your role, and the job requirements inside the **Basic LLM Chain** prompt.
5. The acceptance threshold is one line in **Code in JavaScript**: `score >= 6 && hasCV && hasID`.
6. Run it once manually on a test email before you activate it.

## Reconnect your own credentials

The file ships with no credentials at all: no API keys, no OAuth tokens, no credential IDs, no spreadsheet ID, no instance or workflow ID. You connect your own:

- **Gmail** (Gmail Trigger, Get a message, Acceptance, Rejection): create a **Gmail OAuth2** credential and select it on all four nodes.
- **Google Sheets** (Append row in sheet): create a **Google Sheets OAuth2** credential, select it, then pick your spreadsheet and sheet.
- **OpenRouter** (OpenRouter Chat Model): create an **OpenRouter** credential with your API key and select it. Change the model if you want something other than `openai/gpt-4o-mini`.

## Personal data

This workflow processes CVs and Egyptian national ID card images. Both are personal data, and a national ID number is sensitive data. If you run it, you are responsible for handling that data lawfully: a lawful basis for processing, retention limits, access control on the sheet and the mailbox, and the rules that apply where you and your candidates are. Nothing here is legal advice.

## What is not in this repository

- No spreadsheet ID, no credential IDs, no instance or workflow ID.
- No real CVs, no ID images, no applicant records from any run.
