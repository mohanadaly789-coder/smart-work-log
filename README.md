# Smart Work Log & Salary Tracker — Personal

> **This repository is public, and that is safe: it contains no personal
> data.** No working days, no locations, no period labels and no salary
> figures are in this code. The owner's real data lives only in his own
> separate cloud account (below), protected by Row Level Security, and is
> loaded once from a private seed file that is kept outside this repo and
> must never be committed (`.gitignore` covers `private-seed/` and
> `*seed*.json` as a guard).

A single-file web app (`index.html`) for logging working days and
calculating salary on a 22 paid + 8 rolled-forward cycle:

- **Dashboard** — period totals, salary breakdown, rolled-days count.
- **Work Log** — the 30-day sheet: days 01–22 paid, days 23–30 rolled into
  the next period, where they become its first paid days. Saving a day that
  lands in a later period automatically opens that period's sheet.
- **Salary V1** — editable assumptions (basic salary, overtime multiplier,
  session/school bonuses) with live derived rates, calculated from the paid
  days only. All amounts ship as 0; the real contract figures arrive with
  the imported data and then live in the cloud account.
- **Settings & History** — cycle length, locations, period labels, period
  history, JSON backup/import.
- **HR Excel export** — a formatted 30-day `.xlsx` with attendance/session
  data only; it contains no salary figures.

This app is fully separate: its own repo, its own directory, its own cloud
project, its own browser storage keys. It shares nothing with any other app.

## Data & sync

- Until cloud config is filled in (below), the app opens and works fully
  on this device, with a banner saying cloud is not configured yet. Data
  is stored in this browser only in that state.
- Once configured, sign-in is required (email + password; create the
  account in the app the first time). Entries, settings and salary
  assumptions then sync between phone and laptop through this app's own
  separate Supabase project, in a `work_log_state` row protected by Row
  Level Security — only the signed-in owner can read or write it. The
  selected period and active tab stay per-device.
- Every change is written to the browser immediately (offline cache) and
  then upserted to the cloud; the header shows **Synced**, **Syncing…**, or
  **Offline — saved on this device**.
- Safety guard: an empty or stale device can never overwrite a non-empty
  cloud row. Only an explicit **Import JSON** or **Reset** may replace the
  cloud copy wholesale. Reset returns everything to empty/generic
  defaults — it does not restore any earlier data, because there is
  none in this repo. Export a JSON backup before resetting.
- The publishable/anon key in `index.html` is safe to keep in the public
  repo because RLS does the isolation. The database password and
  `service_role` key must never be put in the app or the repo.

## One-time setup

1. **Create a NEW, separate Supabase project** for this app only (do not
   reuse any other app's project). Note its **Project URL** and
   **anon/publishable key** from the project settings. Keep the database
   password and `service_role` key out of chat, code and repo.
2. **Create the cloud table.** In that new project's **SQL Editor**, paste
   [`supabase/work_log_state.sql`](supabase/work_log_state.sql) and run it.
   Safe to re-run.
3. **Fill in the public config and push.** In `index.html`, set the two
   values in `SUPABASE_CONFIG` (`url` and `anonKey`) to the new project's
   Project URL and publishable key, push this folder to the public GitHub
   repo, and enable GitHub Pages.
4. **Create your account in the app.** Open the site, enter your email and
   a password, tap **Create account** (confirm by email first if the
   project asks), then sign in. The app starts empty — that is expected.
5. **Import your private seed once.** In **Settings & History → Import
   JSON**, choose your private seed/backup file (kept outside this repo).
   Your entries, locations, period labels and salary assumptions load and
   sync to your cloud row automatically. From then on the cloud copy is
   the source of truth; keep the seed file private as a backup.
6. **Check the phone.** Open the same URL on your phone, sign in with the
   same account, and confirm the same entries appear. Add a day on one
   device and confirm it shows on the other after reopening the tab.

## Tests

```sh
node tests/run-tests.js
```

Covers period slicing (22→P1, 23→P2, 45→P3), the empty/stale overwrite
guard, sync payload shape, push behavior with a mocked backend, sign-up,
empty cloud placeholders, and that the shipped defaults are empty/generic
(zero entries, placeholder locations, no period labels, all salary
assumptions 0).

## Notes

- The HR Excel export and fonts load from public CDNs, so first load and
  Excel export need internet. Day-to-day logging works offline after
  sign-in and syncs when the connection returns.
- If sync shows **Offline** while you are online right after setup, the SQL
  in step 2 probably has not been run yet.
- A free-tier Supabase project can pause after inactivity; if sign-in
  suddenly fails after a long break, open the project dashboard to wake it.
