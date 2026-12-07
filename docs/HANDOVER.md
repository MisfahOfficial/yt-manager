# Handover: Abdul Haseeb maintains the YT Manager

**Agreement:** Abdul Haseeb is the independent maintainer. He changes the code, fixes problems, publishes to the live site and decides how, without asking for approval. The Owner stays the owner of the accounts and is told about publishes as a courtesy, not for permission.

## Access the Owner gives (about 10 minutes, once)
1. **GitHub:** repository `MisfahOfficial/yt-manager`, Settings, Collaborators, Add people, his GitHub username, he appears as **Collaborator** (the only level a personal-account repo offers; it lets him push, merge and read history). Repo settings and GitHub secrets stay with the Owner; publishing goes through Cloudflare, so he does not need them.
2. **Cloudflare:** dash.cloudflare.com, Manage account, Members, Invite. His email, role **Workers Platform Admin** (can deploy, read and change the database and the backup storage). He then runs `npx wrangler login` with his own login.
3. **The two keys, through a password manager's sharing feature (never chat or email):**
   - `ENCRYPTION_KEY`: needed to open or restore backups.
   - Everything else is already stored inside Cloudflare and survives deploys: the setup code is no longer needed, and the ClickUp token can be regenerated in ClickUp when required.
4. **In the app:** People, Add person, role **Owner/Admin**, so he can approve computers, fix settings and read the audit history. (The app always keeps at least one Owner; the Owner account remains the original.)

What this means in plain words: he can read all employee data, change the live database and publish. That is the intended level of trust. The Owner stays safe in three ways: he keeps the original Cloudflare and GitHub ownership (do not transfer it), keeps his own copy of `ENCRYPTION_KEY`, and keeps the monthly backup in Google Drive.

## How he works (suggested, his call)
1. Work on a branch from `dev`, or on `dev` directly for small fixes. A free test workflow (`tests`) runs on every push and pull request and shows a red cross if something broke.
2. Run the app on his own computer with fake data (free, touches nothing live):
   ```bash
   cd worker && npm install
   cp .dev.vars.example .dev.vars
   npx wrangler d1 migrations apply ytm --local
   npx wrangler dev --port 8787 --ip 127.0.0.1 --local
   ```
   Open http://127.0.0.1:8787 and create a test owner with the setup code from `.dev.vars`.
3. Make the change **with a test** in `worker/test/`, and run `npm test` in `worker/` (162 pass at handover).
4. Publish when he is satisfied:
   ```bash
   cd worker
   npx wrangler d1 export ytm --remote --output ../../backups/ytm-before-<what>.sql   # always first
   npx wrangler d1 migrations apply ytm --remote                                      # only if there is a new file in migrations/
   npx wrangler deploy
   ```
   Then open the live site once and check Today, Team and Reports. Roll back with `npx wrangler rollback` if anything is wrong (data is untouched by a rollback).
5. Tell the Owner in one line what changed (a message is enough).

## Everything is tracked: how the Owner can check anytime
Abdul does not need permission, but every change leaves a trace he cannot hide without it showing:
| What | Where the Owner looks | Records |
|---|---|---|
| Every code change | GitHub, `MisfahOfficial/yt-manager`, Commits (and `docs/CHANGELOG.md`) | who, when, exact lines changed |
| Every publish | Cloudflare, Workers, yt-manager, Deployments | who, when, which version; one-click rollback |
| Every login and setting change in Cloudflare (database, secrets, deploys) | Cloudflare, Manage account, Audit logs | who, when, what |
| Every change inside the app (people, devices, networks, corrections, settings) | App, Settings, Audit history | who, when, before/after |
| Database state before each publish | `backups/ytm-before-<what>.sql` and the weekly Drive backup | full copy to compare or restore |

Rules that keep this complete:
- Every publish is made from a commit that is **pushed to GitHub first**, and gets one line in `docs/CHANGELOG.md` (date, what, why). No publishing code that is not in GitHub.
- Any manual database fix (`wrangler d1 execute`) is written in `docs/CHANGELOG.md` with the exact command and the reason. Prefer fixing through the app so it lands in the audit history.
- The Owner keeps his Cloudflare and GitHub ownership and email notifications on, so changes are visible even without looking.

## Rules that protect the team's records
- Database changes are new numbered files in `worker/migrations/`, additive, never deleting columns or data. Always take the backup first.
- Permissions are enforced on the server (route table in `worker/src/index.js` and each handler). Hiding a button is not a permission.
- Never log or return secrets, password hashes or tokens. Never add an outside service, tracker or anything paid.
- Stay inside the free limits: each request under about 100 database calls and about 10 ms of work (see `docs/SECURITY-REPORT.md`, round 2).
- A wrong time or number is a serious bug (it affects people's records): reproduce it in a test first, then fix.
- Keep the 15-minute sync, the weekly backup and the end-of-day schedule working: after any change to `worker/src/index.js` or `wrangler.jsonc`, confirm the cron triggers still list after `wrangler deploy`.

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
- **A new ClickUp status name:** no code (Settings, in the app): ClickUp status names.
- **A new channel code:** no code (Settings, in the app), Channels.
- **A new check for writers:** no code (Settings, in the app), Script and title checks.
- **A new report column:** `reports.js` (data), `web/js/manager.js` (table), `admin.js validators` (the Owner's column choices), plus tests.

## If something goes wrong after a publish
`cd worker && npx wrangler rollback` returns to the previous version. Data is untouched by a rollback. Backups and restore: `docs/BACKUP.md`.

## Where to read first
`README.md`, `docs/USER-GUIDE.md`, `docs/SECURITY-REPORT.md`, `docs/LIMITATIONS.md`, then the tests.
