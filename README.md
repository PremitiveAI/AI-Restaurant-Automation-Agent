# Restaurant Automation 🍽️🤖

**Simple explanation:** Two automated robots that handle boring restaurant tasks for you. One organizes all your emails and documents. The other pulls sales data from your POS system and sends you a daily summary — no manual work required.

**Who should use this?**
- Restaurant owners and managers who waste time organizing documents
- Small to mid-size restaurants using a POS system like Toast
- Anyone tired of manually checking POS dashboards and filing paperwork
- Restaurants that want to save 2-3 hours of admin work per day

**The story (a real-world example)**

Meet **Raj**, who owns a restaurant in Mumbai. Every day, two annoying
things happen:

1. **Emails pile up.** Suppliers send invoices, delivery apps send
   receipts — all as PDF attachments in Raj's inbox. Someone has to open
   each one, figure out what it is, rename it properly, and save it in
   the right Google Drive folder. It's tedious and easy to forget.

2. **Nobody knows how the day went until someone checks.** Raj's POS
   system (Toast) has all the sales data, but nobody opens the dashboard
   every evening to see how much was sold, how many orders came in, or
   what the best-selling item was.

This project fixes both problems automatically:

- **Robot #1 (WF1)** checks Raj's inbox every 15 minutes. If it finds an
  email with an attachment, it reads it, decides "this is an invoice" or
  "this is a receipt," renames the file nicely, and drops it into the
  correct Google Drive folder — no human needed. It also keeps a log
  sheet so nothing is ever filed twice.

- **Robot #2 (WF2)** wakes up once a day, logs into the POS system, pulls
  every order from that day, does the maths (total sales, how many
  orders, what got voided, best-selling dishes), turns it into a
  nice-looking email, and sends it straight to Raj's inbox. No dashboard
  login required.

- **Bonus: a fake POS system (Mock Toast API)** is included so you can
  try Robot #2 immediately, even before you have a real Toast POS
  account. It pretends to be Toast and hands back realistic sample data.

That's the whole project — two automations that quietly do a manager's
least favorite chores, plus a test double so you can try it risk-free.

## What's in this repo

```
├── README.md                     ← you are here
├── docs/
│   ├── ARCHITECTURE.md           ← how everything fits together
│   ├── WF1-Gmail-to-Drive.md     ← WF1 explained step by step
│   ├── WF2-Toast-POS-Dashboard.md← WF2 explained step by step
│   └── WF-Mock-Toast-API.md      ← the fake POS server explained
├── workflows/
│   ├── WF1_-_Gmail_to_Google_Drive.json
│   ├── WF2_-_Toast_POS_to_Daily_Email_Dashboard__v3_.json
│   └── WF_-_Mock_Toast_POS_API.json
└── site/                         ← static docs website (deploy to Netlify)
    ├── index.html
    ├── assets/style.css
    └── netlify.toml
```

## ⚠️ Important: where does this actually run?

The three `.json` files are **n8n workflows**, not a web app. They need to
be imported into an **n8n** instance to run — n8n is the engine that
actually checks Gmail, talks to Google Drive/Sheets, and calls the Toast
API on a schedule.

**Netlify cannot run n8n workflows** — Netlify only hosts static websites
and small serverless functions, not a full workflow engine with
schedules, OAuth logins, and long-running polling. So in this repo:

- The **`workflows/` folder** → import these into n8n (see below).
- The **`site/` folder** → a small, static "project homepage" that *can*
  be deployed to Netlify in one click, showing off the project and
  linking to the docs.

## How to run the actual automations (n8n)

1. Sign up for a free [n8n Cloud](https://n8n.io) account, **or**
   self-host it in one command:
   ```bash
   docker run -it --rm -p 5678:5678 n8nio/n8n
   ```
2. In n8n, go to **Workflows → Import from File** and import each `.json`
   file from the `workflows/` folder.
3. Connect your credentials inside n8n:
   - Gmail (OAuth2) — for WF1 and WF2's email sending
   - Google Sheets — for the audit logs
   - Google Drive — for WF1's file uploads
   - Toast POS API credentials — for WF2 (or just point it at the Mock
     Toast API workflow to try it out first)
4. Turn on (activate) the **Mock Toast POS API** workflow first if you
   want to test WF2 without real Toast credentials.
5. Activate **WF1** and **WF2**. That's it — they now run on their own
   schedules.

Full step-by-step explanations of each workflow's internal logic are in
the `docs/` folder.

## How to deploy the docs website to Netlify

The `site/` folder is a plain static site (no build step) that gives your
project a homepage.

**Option A — drag and drop:**
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the `site/` folder onto the page
3. Done — you get a live URL instantly

**Option B — connect this GitHub repo:**
1. Push this whole project to GitHub (see below)
2. In Netlify: **Add new site → Import an existing project → GitHub**
3. Set:
   - **Base directory:** `site`
   - **Build command:** *(leave empty — it's static HTML)*
   - **Publish directory:** `site`
4. Deploy — Netlify will auto-redeploy every time you push to GitHub

## Pushing this to GitHub

```bash
git init
git add .
git commit -m "Restaurant automation: n8n workflows + docs + Netlify site"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## License
Use, modify, and adapt freely for your own restaurant or business.
