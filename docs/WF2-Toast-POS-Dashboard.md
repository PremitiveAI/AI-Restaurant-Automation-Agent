# WF2 — Toast POS to Daily Email Dashboard (v3)

## What it does
Once a day, this workflow logs into a restaurant's **Toast POS** account,
pulls every order placed that day, builds a nicely formatted HTML sales
report (top items, totals, order counts), and emails it to the restaurant's
managers/owners automatically. Every run — success or failure — is logged
to a Google Sheet.

## Why it exists
Restaurant owners want a daily "how did we do today" summary without
logging into the POS dashboard themselves. WF2 turns raw POS data into a
plain-English email every morning/evening on a schedule.

## Trigger
- **Daily Schedule** — runs every 24 hours (configurable interval).

## Step-by-step logic

1. **WF2 Configuration** (Set node)
   Central place holding all the "settings" for this run: the Toast API
   base URL, the restaurant GUID, API credentials, and the list of email
   recipients. Change these values here rather than hunting through nodes.

2. **Toast Authentication** (HTTP Request)
   Logs into the Toast API using client credentials and receives an
   access token (`token.accessToken`).

3. **Auth Succeeded?** (If node)
   - ✅ Yes → continue to fetch orders
   - ❌ No → **Build Auth-Fail Row → Log Auth Fail** (records the failure
     in the sheet and stops; no broken email gets sent)

4. **Get Scheduled Orders** (HTTP Request)
   Calls Toast's orders endpoint for the current day's date range, using
   the access token from step 2.

5. **Validate Response** (Code node)
   Sanity-checks the API response — makes sure it's actually an array of
   orders and not an error payload or empty response. Sets `isValid`
   true/false plus a human-readable `validationError` if something's off.

6. **Response Valid?** (If node)
   - ✅ Yes → continue to build the dashboard
   - ❌ No → **Build Validation-Fail Row → Log Validation Fail**

7. **Build Email Dashboard** (Code node) — the heart of the workflow
   Takes the raw Toast orders and produces:
   - Total sales for the day
   - Completed vs. voided/cancelled order counts
   - A breakdown of items sold (from each order's `checks[].selections[]`)
   - A ready-to-send HTML email body (`html`) and `subject` line

8. **Recipients Configured?** (If node)
   Checks that at least one email address is set in the configuration.
   - ✅ Yes → send the email
   - ❌ No → **Build No-Recipients Row → Log No Recipients** (report was
     built but nobody to send it to — logged so you notice and fix it)

9. **Send Email** (Gmail)
   Emails the HTML dashboard to the configured recipients.

10. **Build Success Row → Log Success** / **Build Email-Fail Row → Log
    Email Fail**
    Whether the email sends or fails, a row is appended to the
    `WF2_Log` sheet tab with the outcome, timestamp, and report date.

## Data store
A Google Sheet tab named **`WF2_Log`** records every run's outcome:
auth failures, API failures, validation failures, "no recipients"
warnings, and successful sends — so you can audit exactly what happened
on any given day without digging through n8n's execution history.

## Requirements to run this
- A Toast POS developer account (or, for demo/testing, the included
  **Mock Toast POS API** workflow — see `WF-Mock-Toast-API.md`)
- A Gmail account connected via n8n's Gmail OAuth credential
- A Google Sheet with a `WF2_Log` tab
- Recipient email addresses set in the **WF2 Configuration** node

## Customizing
- Change the schedule interval in **Daily Schedule**
- Point `toastApiBaseUrl` at the real Toast API instead of the mock once
  you have production credentials
- Edit the HTML template inside **Build Email Dashboard** to change the
  look of the report or add extra metrics (average order value, best
  sellers, etc.)
