# Rota2

Tibard holidays, absence and rota. Replaces RotaOne.

Single-file app (`index.html`) for GitHub Pages. No backend and no Google Sheets.

## How it works

- **Shared data** is one JSON file, `data/rota2.json`, in the private repo `Luke5446/rota2-data`.
- The app reads and writes that file through the GitHub API using a fine-grained token.
- The token reaches a device through a **share link** (Settings, Copy share link). Opening the link once stores the token on that device.
- Each person signs in with their **name and a 4 to 6 digit PIN**. Only a hash of the PIN is stored.
- With no token the app runs in **demo mode**: made-up people, saved in that browser only.
- Every change is applied to the newest copy of the file, so two people saving at once do not overwrite each other.
- The app refreshes from the shared file every 5 minutes, when the tab is reopened, and from the refresh button.

## First-time setup (admin)

1. In GitHub, create a fine-grained token: Settings, Developer settings, Fine-grained tokens. Repository access: only `rota2-data`. Permission: Contents, Read and write.
2. Open the app, go to Settings, paste the token under Shared data and press Connect & reload.
3. Fill in the first-time setup form (your name and a PIN). This creates `data/rota2.json`.
4. Add staff under Staff and set a PIN for each person; they cannot sign in until you do, and can change it afterwards with the PIN link. (Settings > First sign-in can let people choose their own first PIN instead.)
5. Settings, Copy share link, and send it to the managers who are testing.

## Limits of this test version

- Anyone who has the share link holds the token, so they could read the whole data file outside the app. Roles (staff, manager, admin) are enforced by the app only. Use it with trusted testers until the on-prem version with real logins.
- No emails are sent. Managers see a badge on Approvals.
- A forgotten PIN is reset by an admin (Staff, open the person, tick Forgotten PIN). If the only admin forgets theirs, set their `pinHash` to `""` in `data/rota2.json` and they choose a new PIN at next sign-in.

## Data model (`data/rota2.json`)

| Field | Contents |
|---|---|
| `v` | Schema version (2) |
| `updatedAt` | ISO time of last save |
| `settings` | `maxDays`, `serviceYears`, `bonusTiming` (after/later), `bhDays`, `bhMode` (deduct/extra), `rounding` (half/whole/none), `bankHolidays[]` |
| `staff[]` | `id`, `name`, `email`, `dob`, `start`, `leave`, `dept`, `role` (staff/manager/admin), `managerId`, `baseDays`, `unit` (days/hours), `canReport`, `pattern[7]` (Sun to Sat, each `{s,e,b}` or null), `pinHash` |
| `requests[]` | `id`, `staffId`, `from`, `to`, `type` (H holiday / U unpaid), `half` (''/am/pm), `note`, `status` (pending/approved/declined/cancelled), `decidedBy`, `decidedAt`, `reason`, `created` |
| `entries{}` | Manual rota days keyed `staffId|YYYY-MM-DD`: `type` (W/H/S/B/U), `half`, `note`, `by` |

Dates are `YYYY-MM-DD`. Holiday year is January to December.

## Changelog

- v0.9.1 (14 Dec 2026): admin's Approvals list and badge show only their own team; other managers' pending requests are in a separate fold-out.
- v0.9 (11 Dec 2026): first PIN must be set by an admin (setting `selfPin`, default off).
- v0.8 (11 Dec 2026): search boxes on the Staff list and the Rota.
- v0.7.1 (11 Dec 2026): month view fits the whole month across the page on tablets and desktops.
- v0.7 (11 Dec 2026): rota month view restyled as small coloured blocks per day to match the week view.
- v0.6 (11 Dec 2026): rota week view with coloured shift blocks grouped by department (month view kept as a toggle); managers see their own team plus the other managers, staff their own department, admins everyone.
- v0.5 (11 Dec 2026): new absence types Paternity / maternity (P; colleagues see Absent) and Volunteer day (V; one paid day per person per year, requested and approved like holiday). Neither uses holiday allowance.
- v0.4 (10 Dec 2026): bank holidays separate from the allowance by default and greyed out on the rota.
- v0.3.1 (10 Dec 2026): clear message when the token cannot see or write to the data repo.
- v0.3 (10 Dec 2026): renamed Rota2; shared data in a private GitHub repo, share link, name + PIN sign-in, first-run setup, change/reset PIN, auto refresh.
- v0.2 (16 Sep 2026): prototype (Tibard Leave Planner).
