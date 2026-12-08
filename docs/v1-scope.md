# v1 scope

**v1 does one job end to end: a cell's attendance is recorded in under a minute, and anyone drifting away is followed up within a week.** Everything else waits.

## The v1 loop

```
Cell meets → recorder marks absentees (≈30 s) → 2× absent without notice
→ appears on Korsel's follow-up list → Korsel reaches out and logs it
→ monthly summary + yearly attendance rate generated automatically
```

## In v1

| # | Capability | Detail |
|---|---|---|
| 1 | Communities, cells and roster | Cells with a type (e.g. Young Professional, Married Couples), members assigned to one cell. Import the roster from an existing spreadsheet (CSV/Google Sheets export). |
| 2 | Gathering schedules | Recurring weekly cell meetings, a monthly all-community gathering that replaces the cell meeting on its week, and a weekly community-wide service. One tap for "no meeting this week". |
| 3 | Exception-based cell check-in | Everyone is present by default; tap only absentees and pick a reason: *Excused*, *Sick*, *Out of town*, *No notice*. Works offline and syncs later. |
| 4 | Door check-in for large gatherings | Search two or three letters and tap a name; add a first-time visitor (name + phone) on the same screen. |
| 5 | Follow-up list | Rule: absent **without notice** for **2** consecutive meetings (configurable). Routed to that cell's coordinator. |
| 6 | Follow-up log | *WhatsApp* (opens a pre-written message via a `wa.me` link), *Called*, *Visited*, optional short note, and *Resolved*. Visible to the coordinator and the cell lead above them. |
| 7 | Automatic reports | Monthly cell summary for the cell lead; each member's yearly attendance rate against a configurable threshold (default 70%); export to Excel/CSV. |
| 8 | Roles, scoped by cell | Admin · Cell Lead (sees all cells of a type) · Cell Coordinator (own cell) · Attendance Recorder (own cell, check-in only) · Door Team (large gatherings only). |
| 9 | Basics | Bahasa Indonesia + English, installable phone web app (PWA), data export, multi-community database design from day one. |

## Deliberately not in v1

| Left out | Why | When |
|---|---|---|
| Member logins and member home screen | Doubles the auth and privacy work; coordinators get value without it | v2 |
| Announcements | WhatsApp groups already do this well | v2 (maybe never) |
| Pledges and finance | Sensitive, treasurer-only, separate trust problem | v3 |
| QR self check-in | Nice for large gatherings, not needed to prove the loop | v2 |
| WhatsApp bot | Paid Meta API, setup burden; `wa.me` links cover v1 | v2/v3, hosted plan |
| Prayer-request notes | Confidential sharing; needs careful permission design | v2 |
| Hosted multi-community sign-up UI | Schema is ready in v1; UI and billing later | v3 |
| Calendar sync, push notifications | Convenience, not core | v2 |

## Success criteria for the pilot (8 weeks)

- **≥ 90%** of cell meetings recorded in Tend
- Median input time **≤ 60 s** per cell meeting
- **≥ 80%** of follow-up-list entries get a logged action within **7 days**
- Coordinators stop producing their monthly report by hand

## Open questions

- [ ] Married-couple cells: record attendance per person or per couple?
- [ ] Who can see absence reasons beyond the cell coordinator?
- [ ] Should "no notice" become "excused" automatically if the person messages later?
