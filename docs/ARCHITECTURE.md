# Architecture Overview

This project is a set of **n8n workflows** that automate two everyday
restaurant back-office jobs:

```
                     ┌─────────────────────────────┐
                     │        Gmail Inbox          │
                     │  (invoices / receipts come  │
                     │      in as attachments)     │
                     └──────────────┬───────────────┘
                                    │ every 15 min
                                    ▼
                     ┌─────────────────────────────┐
                     │   WF1 - Gmail to Drive       │
                     │  classify → dedupe → upload  │
                     └──────────────┬───────────────┘
                                    ▼
                     ┌─────────────────────────────┐
                     │   Google Drive (filed docs)  │
                     │   Google Sheet (audit log)   │
                     └─────────────────────────────┘


                     ┌─────────────────────────────┐
                     │  Toast POS API (or the Mock  │
                     │      Toast API workflow)     │
                     └──────────────┬───────────────┘
                                    │ once a day
                                    ▼
                     ┌─────────────────────────────┐
                     │ WF2 - Toast POS → Dashboard  │
                     │ auth → fetch orders → build  │
                     │   HTML report → email it     │
                     └──────────────┬───────────────┘
                                    ▼
                     ┌─────────────────────────────┐
                     │   Manager's inbox (report)   │
                     │   Google Sheet (run log)     │
                     └─────────────────────────────┘
```

## Components

| File | Type | Purpose |
|---|---|---|
| `WF1_-_Gmail_to_Google_Drive.json` | n8n workflow | Files incoming invoice/receipt emails into Google Drive |
| `WF2_-_Toast_POS_to_Daily_Email_Dashboard__v3_.json` | n8n workflow | Sends a daily sales-summary email from Toast POS data |
| `WF_-_Mock_Toast_POS_API.json` | n8n workflow | Fake Toast API for testing WF2 without a real POS account |

## Where things run
All three `.json` files are **n8n workflows** — they must be imported and
run inside an n8n instance (n8n Cloud, or self-hosted via Docker). n8n is
the automation engine; it's what actually calls Gmail, Google Drive,
Google Sheets, and the Toast API on a schedule.

The `site/` folder in this repo is a separate, static documentation
website (plain HTML/CSS) that explains the project — that part is what
gets deployed to Netlify. It's a project homepage, not the automation
engine itself.

## Shared data store
Both WF1 and WF2 use the same Google Sheet as a lightweight database:
- WF1 uses it to avoid re-filing the same email attachment twice, and to
  log successes/failures.
- WF2 uses a separate tab (`WF2_Log`) in the same style, to log the
  outcome of every daily run (auth failures, API failures, validation
  failures, missing recipients, or a successful send).

This keeps the whole system auditable from one spreadsheet, without
needing a real database.
