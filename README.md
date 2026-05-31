
# AI Email Document Processor — n8n Automation

## Project Overview
An intelligent email automation workflow built with n8n that monitors a Gmail inbox for emails with attachments, uses Google Gemini AI to analyze the document, drafts a professional reply, waits for human approval, and then sends the reply automatically while logging everything to Google Sheets.

## What It Does
1. Watches a Gmail inbox for new emails with PDF attachments
2. Extracts and analyzes the document using Google Gemini AI
3. Classifies the document type (resume, invoice, contract, quote, etc.)
4. Drafts a context-aware professional reply
5. Sends an approval email to the owner with the AI draft
6. Waits for human approval via a one-click link
7. Sends the approved reply back to the original sender
8. Logs all document data to a Google Sheet for record keeping

## Real-World Use Cases
- HR teams auto-acknowledging job applications and extracting candidate info
- Freelancers processing client invoices and confirming receipt
- Businesses auto-reading supplier quotes and replying with next steps
- Any workflow where documents are received by email and need a response

## Tech Stack
| Tool | Purpose | Cost |
|------|---------|------|
| n8n (self-hosted) | Workflow automation engine | Free |
| Google Gemini API | AI document analysis and reply drafting | Free tier |
| Gmail | Email trigger and sending | Free |
| Google Sheets | Data logging | Free |

## Workflow Architecture

### Nodes
1. **Gmail Trigger** — polls inbox every minute for new emails with attachments
2. **Filter** — checks binary data exists before proceeding, prevents errors on plain emails
3. **Edit Fields** — extracts binary attachment data and passes it downstream
4. **Google Gemini** — analyzes the PDF and returns structured JSON with document type, sender name, key details, and suggested reply
5. **Code in JavaScript** — parses Gemini's response and converts it to usable fields
6. **Send a message (Approval)** — emails the workflow owner with AI draft and a one-click approval link
7. **Wait** — pauses the entire workflow until the approval webhook is triggered
8. **Send a message (Reply)** — sends the final reply to the original sender
9. **Append row in sheet** — logs document metadata to Google Sheets

### Human-in-the-Loop Pattern
The workflow uses n8n's Wait node with webhook resume. When the approval email arrives, clicking the link hits a unique webhook URL that resumes the paused execution. If ignored for 24 hours the workflow stops automatically. This is a production-ready pattern used in real enterprise automation.

## Key n8n Concepts Demonstrated
- **Polling trigger** — Gmail node checking inbox on a schedule
- **Binary data handling** — processing file attachments, not just text
- **AI integration** — connecting Google Gemini via API for document intelligence
- **Structured output prompting** — instructing AI to return strict JSON for downstream parsing
- **JavaScript code node** — custom parsing logic when built-in nodes aren't enough
- **Wait node with webhook resume** — human-in-the-loop approval pattern
- **Multi-Gmail node usage** — one credential, multiple send operations
- **Google Sheets logging** — appending structured records on every execution
- **Conditional filtering** — stopping the workflow early if conditions aren't met

## Setup Requirements
- Windows / Mac / Linux machine with Node.js v18+
- n8n installed globally via npm (`npm install -g n8n`)
- Google account for Gmail and Google Sheets
- Google Cloud project with Gmail API and Google Sheets API enabled
- Google Gemini API key (free at aistudio.google.com)
- Two Gmail accounts for testing (sender and receiver)

## Setup Instructions

### 1. Install and run n8n
```bash
npm install -g n8n
n8n
```
Open `http://localhost:5678` in your browser.

### 2. Get Gemini API key
- Go to aistudio.google.com
- Click Get API Key → Create API Key
- Copy and save the key

### 3. Set up Google OAuth for Gmail
- Go to console.cloud.google.com
- Create a new project
- Enable Gmail API and Google Sheets API
- Create OAuth 2.0 credentials (Web Application type)
- Add `http://localhost:5678/rest/oauth2-credential/callback` as redirect URI
- Add your Gmail as a test user in OAuth consent screen

### 4. Configure the workflow
- Import the workflow JSON into n8n
- Connect Gmail credential using your OAuth Client ID and Secret
- Connect Google Sheets credential
- Add Gemini API key in the Gemini node credential
- Set your Google Sheet ID in the Append Row node
- Update the sender name in the Gemini prompt

### 5. Activate
- Click Publish in the top right
- Send a test email with a PDF attachment from your second Gmail
- Watch the execution in the Executions tab

## Gemini Prompt Used
```
The email was sent by: {{ sender_name }}
The following is base64 encoded PDF content. Decode and analyze it.

You are a document analysis assistant. Analyze the attached document 
and return a JSON object with exactly these fields:

{
  "document_type": "invoice | resume | contract | quote | other",
  "sender_name": "extracted name or Unknown",
  "key_details": "2-3 sentence summary of the most important information",
  "suggested_reply": "a professional, polite email reply addressing the 
  sender by their first name, acknowledging receipt of this document and 
  mentioning the key details found. Sign off with 'Sincerely, [Your Name]'"
}

Return ONLY the JSON object. No explanation, no markdown, no extra text.
```

## Screenshots
*(Add your screenshots here)*
<img width="1613" height="621" alt="image" src="https://github.com/user-attachments/assets/8ea2ca70-97ac-48e4-87a2-c138ac878e02" />
<img width="1849" height="743" alt="image" src="https://github.com/user-attachments/assets/1f8dcb0b-def4-4b7a-ba1f-4e212b56f604" />
<img width="1872" height="748" alt="image" src="https://github.com/user-attachments/assets/16da57f6-2260-4a79-815c-51f29b401496" />
<img width="1528" height="565" alt="image" src="https://github.com/user-attachments/assets/da2f90f6-e783-4a1c-a1e8-09d3f38b1f72" />
<img width="728" height="187" alt="image" src="https://github.com/user-attachments/assets/e1aa9c0d-df98-4c26-b665-03e9a6293916" />
<img width="717" height="316" alt="image" src="https://github.com/user-attachments/assets/0e2eb28d-07d7-4040-bc04-903a916c3e0f" />
<img width="1154" height="473" alt="image" src="https://github.com/user-attachments/assets/ca2e885a-243b-4527-a12b-f0dfdb2d8ddb" />


## Challenges and Solutions
| Challenge | Solution |
|-----------|----------|
| Gmail OAuth on localhost blocked | Added Gmail as test user in Google Cloud OAuth consent screen |
| Attachment in binary not JSON | Used `$binary.attachment_0` instead of `$json.attachments` |
| Gemini response wrapped in markdown | Used JavaScript Code node to strip backticks before JSON.parse |
| Filter node type mismatch | Used `!!$binary.attachment_0` to convert object to boolean |
| Wrong node name in expressions | Updated all references from `$('Code')` to `$('Code in JavaScript')` |

## Author
Tehreem Farooqi
