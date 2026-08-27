# WF1 — Gmail to Google Drive (Invoice/Receipt Filer)

## What it does
Watches a Gmail inbox for unread emails that have attachments, figures out
whether each attachment is an **invoice**, a **receipt**, or **unknown**,
renames it, uploads it to the right Google Drive folder, and logs the result
in a Google Sheet — all without a human touching it.

## Why it exists
Restaurants and small businesses get invoices/receipts by email all day
(vendors, delivery partners, utilities). Manually opening every email,
downloading the PDF, renaming it, and filing it in Drive is slow and
error-prone. WF1 automates that entire chain.

## Trigger
- **Gmail Trigger** — polls the inbox every 15 minutes for emails that are
  `unread` **and** `has:attachment`.

## Step-by-step logic

1. **Read Processed Log** (Google Sheets)
   Pulls the list of attachments already handled before, so the workflow
   never files the same email twice — this is the dedupe reference list.

2. **Split & Classify Attachments** (Code node)
   - Splits a single email with multiple attachments into separate items
     (one per file).
   - Looks at the filename/content to guess a `docType`: `invoice`,
     `receipt`, or `unknown`.
   - Builds a clean `newName` for the file (e.g.
     `INVOICE_2026-08-27_vendorname.pdf`).

3. **Filter Duplicates** (Code node)
   Compares each attachment's unique key (message ID + filename) against
   the "already processed" list from step 1. Anything already logged is
   dropped here so it isn't filed twice.

4. **Route by Doc Type** (Switch node)
   Sends the item down one of three paths based on `docType`:
   `invoice` → Upload Invoice, `receipt` → Upload Receipt,
   anything else → Upload Unknown.

5. **Upload Invoice / Upload Receipt / Upload Unknown** (Google Drive)
   Uploads the actual file (binary attachment) to a specific Drive folder
   for that document type, using the cleaned-up `newName`.

6. **Build Success Row → Log Success** (Set + Google Sheets)
   After a successful upload, a row is appended to the "Hotel Records"
   sheet with timestamp, filename, doc type, and Drive link — this becomes
   the running audit trail and the dedupe source for future runs.

7. **Build Failure Row → Log Failure** (Set + Google Sheets)
   If anything fails along the way, a failure row is logged instead, so
   nothing silently disappears.

## Data store
A Google Sheet called **"Hotel Records"** acts as the workflow's memory:
- What's already been processed (used for dedupe)
- A running log of successes and failures

## Requirements to run this
- A Gmail account connected via n8n's Gmail OAuth credential
- A Google Sheet (with a tab for the processed log) shared with the same
  Google account
- A Google Drive account/folder structure for Invoices / Receipts / Unknown

## Customizing
- Change the polling interval in **Gmail Trigger** (`pollTimes`)
- Adjust the classification rules in **Split & Classify Attachments** to
  match your own vendors' naming patterns
- Point **Upload Invoice / Receipt / Unknown** at your own Drive folder IDs
