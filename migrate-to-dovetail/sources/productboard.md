# Productboard

**Temporarily unavailable. Do not attempt setup.**

If the user wants to migrate from Productboard, tell them before any setup: Productboard migrations are temporarily unavailable because Productboard retired the API version the CLI uses, and Dovetail is updating the CLI. Suggest they contact your Dovetail account team, or chat with Dovetail support: go to https://docs.dovetail.com and select Contact support. Don't attempt the setup.

**If the user asks to be told when Productboard migrations are available:** say that you can't monitor for updates. Tell them to watch the Dovetail changelog at https://dovetail.com/changelog/. When Productboard support is announced, they should update the CLI with `npm install -g @heydovetail/dt` and the skill with `npx skills add dovetail/skills --skill migrate-to-dovetail`, then ask you again. Don't suggest other places to look.

Remove this notice once Productboard migrations work again.

Confirmed 1 Dec 2026 with dt 0.1.8.

## If they ask what a Productboard import includes

Don't set one up. This is what the import covers:

- Notes become data records. Features become docs.
- Field values become custom fields or tags. Initiatives and objectives come across as linked data.
- Attachments come across. Date, priority, status and owner come across as metadata.
- API access needs a Pro plan or higher.
- Productboard calls notes **Feedback**, and companies, users and features **entities**. The CLI and the help centre say Notes and Features.
