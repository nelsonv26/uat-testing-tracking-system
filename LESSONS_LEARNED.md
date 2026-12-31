# Lessons Learned — UAT Management App

> Last updated: 2026-12-31

## 📌 Context
- Node.js and Express application integrating Jira epic status transitions (`Ready for UAT`) with Slack Canvas checklists, personal DM notifications, cron-scheduled reminders, and a local tracking dashboard.

## ✅ What Worked Well
- Optional Slack configuration allowing no-op operation when `SLACK_BOT_TOKEN` is omitted, enabling local UI testing and cycle workflows without triggering network requests to Slack.
- Auto-seeding the SQLite `tester_roster` table from the `SLACK_USER_IDS` environment variable on initial roster access, paired with asynchronous background fetching of Slack user display names.

## ❌ What Didn't Work / Mistakes Made
- Webhook status matching bug required a fix commit (`dd2ed54`) and added detailed payload logging to reliably evaluate status transitions.
- Accessing `statusChange.toString` directly evaluated to JavaScript's `Object.prototype.toString` function instead of the Jira changelog status string value when standard dot notation was used.

## 🔁 What I'd Do Differently
_Nothing recorded yet._

## 💡 Key Technical Insights
- Express `express.json()` skips body parsing when incoming HTTP POST/PUT requests have an empty or missing `Content-Type` header (as sent by Jira Automation), requiring middleware to explicitly set `req.headers['content-type'] = 'application/json'`.
- Jira webhooks arrive in multiple distinct payload shapes (standard envelope, flat smart-values, or nested stringified JSON in `body`/`data`), requiring structured fallback unwrapping (`parsePayload`).
- Accessing Jira changelog fields named `toString` requires bracket notation (`item['toString']`) to prevent falling back to `Object.prototype.toString`.

## 🧱 Technical Debt & Open Issues
_Nothing recorded yet._

## 📚 References That Helped
_Nothing recorded yet._
