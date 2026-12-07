# Handover: giving the YT Manager to a team member

Plain rule: **the team member changes the code; the Owner approves and publishes.** The team member never needs the live database, the passwords or the ClickUp token.

## What the Owner gives (about 5 minutes)
1. **GitHub access:** GitHub, repository `MisfahOfficial/yt-manager`, Settings, Collaborators, Add people, type their GitHub username, role **Write**. They accept the email invitation.
2. **Protect the live code (once):** Settings, Branches, Add rule for `dev`: tick "Require a pull request before merging" and "Require status checks to pass" (choose `tests`). Then nothing can reach the app without your approval and passing tests.
3. **Nothing else.** Do **not** share: the Cloudflare login, `ENCRYPTION_KEY`, `BOOTSTRAP_TOKEN`, the ClickUp token, backup files, or an Owner account.

If they must also publish: add them in Cloudflare (Manage account, Members) with the role **Workers Platform Admin** only after you trust them, and know they could then read the live data. The safer way is that you (or Claude) publish after you approve their pull request.

## How they work (every change)
1. Create a branch from `dev` named after the job, for example `fix-report-column`.
2. Run the app on their own computer with fake data (no cost, nothing live is touched):
   ```bash
   cd worker && npm install
   cp .dev.vars.example .dev.vars        # or create .dev.vars with BOOTSTRAP_TOKEN, ENCRYPTION_KEY (64 hex), PBKDF2_ITER=100000
   npx wrangler d1 migrations apply ytm --local
   npx wrangler dev --port 8787 --ip 127.0.0.1 --local
   ```
   Open http://127.0.0.1:8787 and create their own test owner with their own setup code.
3. Make the change, **add a test for it** in `worker/test/`, and run `npm test` in `worker/`. All tests must pass (162 at handover).
4. Open a pull request into `dev`. GitHub runs the tests by itself. The Owner reads the plain-language description, checks the screens, and approves.
5. After approval the Owner (or Claude) publishes: database backup first, then `npx wrangler deploy`.

## Rules that keep the team safe
- Never edit the live database by hand. Changes to the database structure are new files in `worker/migrations/` (one number higher, additive, never delete columns or data).
- Permissions are enforced on the server (`worker/src/index.js` route table and the handler checks). Hiding a button is not a permission.
- Never log or return secrets, password hashes or tokens. Never add an outside service, tracker or paid product.
- Keep the free-tier limits in mind: each request should stay under about 100 database calls and under 10 ms of work (see `docs/SECURITY-REPORT.md`, round 2).
- A wrong time or number is a serious bug here (it affects people's records): fix it with a test that reproduces it first.

## Map of the code
| Part | Where |
|---|---|
| Server entry, routes, roles | `worker/src/index.js` |
| Login, passwords, approved computers | `worker/src/auth.js` |
| Clock in/out, My Work, deposits | `worker/src/attendance.js`, `work.js` |
| Corrections | `worker/src/corrections.js` |
| ClickUp live events and sync | `worker/src/clickup.js` |
| Task time rules (pure, heavily tested) | `worker/src/lib/timer.js`, `engine.js` |
| Reports, goals, comparison | `worker/src/reports.js` |
| Calendar, channels, categories | `worker/src/calendar.js`, `lib/titles.js` |
| Script and title checks | `worker/src/scriptcheck.js` |
| Backups and spreadsheet exports | `worker/src/backup.js`, `export.js` |
| Owner settings | `worker/src/admin.js` |
| Screens (no build step, plain JavaScript) | `web/js/*.js`, `web/app.css` |
| Database structure | `worker/migrations/` |
| Tests | `worker/test/` (attack and audit tests show the security rules) |

## Everyday tasks (examples)
- **A new ClickUp status name:** no code. Owner: Settings, ClickUp status names.
- **A new channel code:** no code. Owner: Settings, Channels.
- **A new check for writers:** no code. Owner: Settings, Script and title checks.
- **A new report column:** `reports.js` (data), `web/js/manager.js` (table), `admin.js validators` (the Owner's column choices), plus tests.

## If something goes wrong after a publish
`cd worker && npx wrangler rollback` returns to the previous version. Data is untouched by a rollback. Backups and restore: `docs/BACKUP.md`.

## Where to read first
`README.md`, `docs/USER-GUIDE.md`, `docs/SECURITY-REPORT.md`, `docs/LIMITATIONS.md`, then the tests.
