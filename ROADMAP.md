# Roadmap

| Phase | Goal | Gate to move on |
|---|---|---|
| **0 · Validate** (now) | Run the v1 workflow with one community using a Google Form + Sheet for 4 weeks | ≥ 90% of cell meetings recorded and the follow-up list leads to real contact |
| **1 · Build v1** | Everything in [`docs/v1-scope.md`](docs/v1-scope.md) | The pilot community uses Tend for 4 straight weeks with no paper or Sheet |
| **2 · Pilot more** | 3–5 more communities; v2 items (member login, QR check-in, prayer notes) | 3 communities running weekly without help from the maintainers |
| **3 · Public 1.0** | Installer guide, demo site, optional hosted multi-community instance | — |

## Starter tasks (good first issues)

No code is required for the first ones.

- [ ] Translate the README and docs into clean English and Bahasa Indonesia (review)
- [ ] Draft the data model: Community, Cell, Member, Gathering, Attendance, FollowUp
- [ ] Write user stories for the Cell Coordinator, Attendance Recorder and Door Team
- [ ] Build the Phase 0 Google Form + Sheet template with conditional formatting for "no notice ×2"
- [ ] Propose a tech stack (must run on cheap shared hosting; PHP/Laravel is the current proposal)
- [ ] Design the "no meeting this week" and offline-sync flows
- [ ] Write a privacy note aligned with Indonesia's Personal Data Protection Law (UU PDP No. 27/2022)
- [ ] Create a logo and simple brand guide for Tend
- [ ] Define the CSV import format for existing rosters
- [ ] Add screenshots of the clickable mockups to `docs/`
