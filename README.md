# Client Onboarding Automation
### HawkOps AI — n8n Workflow

An automated client onboarding pipeline that handles the entire post-signup experience — from welcome email through 7-day nurture sequence — with a live dashboard tracking all clients through the pipeline.

---

## What This Does

When a new client is added to Google Sheets, this workflow automatically:

1. **Triggers** on new row in the clients Google Sheet
2. **Sends a Day 1 welcome email** — AI-generated, personalised via OpenAI
3. **Waits 2 days**, then sends a **Day 3 email** with an onboarding form link
4. **Checks form completion** — if incomplete, sends a reminder; if complete, continues
5. **Waits 3 days**, then sends a **Day 7 check-in email** — AI-generated
6. **Notifies the Account Manager** on Slack with a summary
7. **Runs a daily dashboard update** — reads all clients, calculates pipeline status, writes back to Sheets

---

## Architecture

```
Google Sheets Trigger (New Client)
    │
    ▼
Workflow Configuration (Set Email, Form URL, Slack Channel)
    │
    ▼
Store Customer Data → Google Sheets
    │
    ▼
Generate Welcome Email (OpenAI) → Send Day 1 Email (Gmail)
    │
    ▼
Wait 2 Days
    │
    ▼
Generate Day 3 Email (OpenAI) → Send Day 3 Email with Form (Gmail)
    │
    ▼
Check Form Completion (IF node)
    ├── NOT COMPLETE → Send Reminder Email (Gmail)
    └── COMPLETE → Continue
    │
    ▼
Wait Until Day 7
    │
    ▼
Generate Day 7 Email (OpenAI) → Send Day 7 Email (Gmail)
    │
    ▼
Prepare Slack Message (Code) → Notify Account Manager (Slack)

─────────────────────────────────────────
Schedule Trigger (Daily)
    │
    ▼
Read All Customers (Google Sheets)
    │
    ▼
Calculate Pipeline Status (Code) → Update Dashboard (Google Sheets)
```

---

## Tech Stack

| Service | Purpose |
|---|---|
| Google Sheets | Client database + dashboard |
| Gmail | Automated email delivery |
| OpenAI | AI-generated personalised emails |
| Slack | Internal account manager notifications |
| n8n | Workflow orchestration |

---

## Credentials Required

Before importing, set up the following credentials in your n8n instance:

| Credential Type | Used For |
|---|---|
| `googleSheetsOAuth2Api` | Read/write client data and dashboard |
| `googleSheetsTriggerOAuth2Api` | Trigger on new client added |
| `gmailOAuth2` | Send onboarding emails |
| `openAiApi` | Generate personalised email content |
| `slackOAuth2Api` | Notify account manager |

---

## Setup Instructions

1. **Import the workflow** — In n8n, go to Workflows → Import → paste the JSON
2. **Connect credentials** — Attach your credentials to each node (nodes will show a warning until connected)
3. **Configure your Google Sheet** — Ensure columns include: `Email`, `Form Link`, and any fields referenced in the email templates
4. **Set your Slack channel** — Default is `Onboarding`; update in the `Workflow Configuration` node
5. **Activate the workflow** — Toggle it on; it will now trigger on every new row added to the sheet

---

## Notes

- Email content is AI-generated using OpenAI — prompts are inside the respective OpenAI nodes
- The dashboard update runs daily via Schedule Trigger; adjust the cron timing as needed
- Form completion check uses an IF node — update the condition to match your actual form submission field
- All credential IDs in this file are placeholders (`YOUR_CREDENTIAL_ID`) — they must be replaced with your own after import

---

## Part of HawkOps AI Systems

This workflow is one component of the HawkOps AI client operations infrastructure.  
More systems: [github.com/yourusername/hawkops-ai-systems](https://github.com/yourusername/hawkops-ai-systems)
