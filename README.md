# Ahead+ Test Tracker — Phase 5

Lightweight web app the QA & Product team uses to log test cases, record pass/fail, and track follow-up issues for the Ahead+ Dashboard. All data is stored in a shared Google Sheet.

**Live URL:** https://`<your-org>`.github.io/`<this-repo>`/

---

## For testers (everyone except whoever set this up)

1. Open the live URL above in any browser.
2. The first time, you'll see a yellow banner asking you to connect to the Google Sheet. Get the **Apps Script URL** from your QA Lead (sent over Slack / email — it's not in this repo on purpose).
3. Click **Open Settings →**, paste the URL, click **Save URL**. Sync indicator turns green.
4. Pick your name from the **Active tester** dropdown in the top right.
5. Open the **Test Cases** tab, click any row, set status, save. Done.

If you ever see "Sync error" in the top bar, ping the QA Lead — the script URL may have rotated.

---

## For the maintainer

### Repo contents
| File | Purpose |
| --- | --- |
| `index.html` | The web app. GitHub Pages serves this at `/`. |
| `README.md` | This file. |

The `Apps Script URL is intentionally not in this repo.** Anyone with that URL can write to the Google Sheet, and a public repo would expose it to the world.

### Update the app
1. Edit `index.html` directly in GitHub (web UI is fine), commit on `main`.
2. GitHub Pages re-publishes in 30–60 seconds.
3. Tell testers to hard-refresh (Ctrl/Cmd-Shift-R) the first time after a deploy.

Tester progress lives in each user's browser localStorage and the shared Google Sheet, so updating the HTML doesn't lose their data.

### Rotate the Apps Script URL
If the URL ever leaks:
1. Apps Script editor → **Deploy → Manage deployments → New deployment** → copy new URL.
2. Send the new URL to the team. They paste it into Settings.
3. Old URL stops working immediately.

### Tester onboarding template (copy/paste into Slack)
> Hi! We're using a new Phase 5 test tracker. Open https://`<your-org>`.github.io/`<this-repo>`/ in your browser, click **Open Settings →**, paste this URL into "Google Sheets connection", click Save:
> ```
> <paste your Apps Script /exec URL here>
> ```
> Then pick your name from the dropdown and you're good to go.

---

## How it's wired up

```
┌─────────────────────┐    fetch     ┌─────────────────────┐    SpreadsheetApp    ┌──────────────────┐
│  index.html (this)  │  ───────►    │  Apps Script /exec  │  ───────────────►    │  Google Sheet    │
│  hosted on Pages    │              │  doGet/doPost       │                      │  TestCases /     │
│                     │  ◄───────    │  reads/writes rows  │  ◄───────────────    │  Issues / Testers│
└─────────────────────┘   JSON       └─────────────────────┘                      └──────────────────┘
```

- **Frontend:** single static HTML file, ~70KB, no build step, no dependencies.
- **State:** browser localStorage for offline use; Google Sheet is the source of truth.
- **Backend:** Google Apps Script web app (separate repo / not in this repo).
- **Auth:** none. The Apps Script URL acts as the shared secret. Don't post it publicly.
