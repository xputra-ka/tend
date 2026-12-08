# Hosting models and channels

**Tend is independent software that anyone can run. Who hosts it is a separate question from who governs it.**

## Three ways to run Tend

| Model | Who runs the server | Good for | Trade-off |
|---|---|---|---|
| **Self-hosted** | The community's own tech volunteer, on shared hosting or a small VPS | Communities with one capable volunteer; full data ownership | Someone must update and back it up |
| **Multi-community instance** | One organization runs a single installation for many communities (for example a parish, a diocesan commission, or the Tend project's own hosted service) | Communities with no tech volunteer | The host holds the data: a written data agreement and one-click export for each community are required |
| **Google Sheets on-ramp** (planned) | Each community, in its own Google account | Trying Tend's workflow at zero cost before installing anything | Limited permissions; see below |

**Design consequence for v1:** every record belongs to a community from day one, so a single installation can later serve many communities without a data migration.

**Independence:** the project's roadmap and license are not controlled by any host. A diocese or parish hosting an instance is a user of Tend, not its owner, and any community can export its data and leave.

## Google Sheets: what security is possible

A Sheets-based setup can have several layers:

1. Google account sign-in, with 2-step verification required for everyone who has access
2. Sharing with named people only, as viewer, commenter or editor; never "anyone with the link"
3. Protected sheets and ranges, so only chosen editors can change certain tabs
4. Google Forms for input, so recorders submit attendance without opening the data at all
5. Separate files per role or per cell, because anyone who can open a file can see every tab in it
6. An Apps Script web app that runs as the owner and shows each coordinator only their own cell (the only way to get per-row access; it needs custom code)
7. Version history to see and undo changes

**Limits:** there are no built-in row-level permissions, a protected range is still visible, and the file owner sees everything. Fine for a pilot; not suitable for hosting many communities.

## WhatsApp

| Approach | Verdict |
|---|---|
| **`wa.me` click-to-chat links** | **v1.** Tend opens WhatsApp with a pre-written message; the coordinator presses Send. Free, no approval, no ban risk. |
| **Official WhatsApp Business Platform (Cloud API)** | v2/v3, most likely only in a hosted plan. Needs a Meta business account, a dedicated phone number, approved message templates, and per-message fees. |
| **Unofficial libraries that automate WhatsApp Web** | **Not used.** They break WhatsApp's terms; the number can be banned and members' data is exposed. |
| **Telegram bot** | Possible alternative: free official bot API, but most Indonesian church members live on WhatsApp. |
