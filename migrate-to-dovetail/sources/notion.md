# Notion

Status: tested end to end with dt 0.1.8 (November 2026), on one workspace with three databases. **Databases only: pages don't migrate.** Read "Before you start" first and tell the user before going further.

## Before you start

- **Ask this first: does the user's research live in databases, or in pages?** The CLI migrates **database entries only**. Pages and child pages (including nested pages) did **not** come across in testing, even though the help centre says they do. If most of the content is pages, say so now, before they spend time on setup, and say: contact your Dovetail account team, or chat with Dovetail support: go to https://docs.dovetail.com and select Contact support.
- **Terminology:** Notion has renamed integrations to **connections**, and the "internal integration" option is now **API token**. The CLI and the help centre still use the old words.
- Notion needs no workspace address. The CLI finds the databases the connection can see.
- **Each database is a separate migration.** Add them all in the wizard, before the first run.

## Create the token

1. Go to https://www.notion.so/profile/integrations (the wizard links to the older https://www.notion.so/my-integrations) and create a new connection.
2. Name it (for example "Dovetail CLI"), and choose the workspace being migrated. This can't be changed later.
3. Choose **API token** as the authentication method, and create it.
4. Under capabilities, **Read content** is enough. Read comments and user information (including emails) are worth adding if the user wants authors.
5. Copy the API token. Remind the user not to paste it into the chat.

## Give it access

Open the top-level page that holds the databases to migrate, click **•••** at the top right → **Connections**, and add the connection. Databases inside it are included automatically.

Ask the user to confirm this is done **before** going further. If it isn't, Notion returns "object not found", even though the page exists.

## In the setup wizard (observed)

1. After choosing Notion, the wizard asks for the **Notion integration token**. The input is hidden (asterisks); that's expected. Don't use `read -s` for this one.
2. It connects and says how many databases it found, for example "Connecting to Notion... ✓ (3 databases found)". Check the number is right. It lists **databases only**, never pages.
3. **Select databases to migrate:** use the arrows and **space** to select, or the **right arrow** for all. Each entry shows the name and an 8-character ID in brackets, but the IDs are often identical (they start with a shared prefix), so use the names to tell them apart.
4. For **each** selected database, it asks:
   - **Import content as:** **Data** (records) or **Docs**. This is chosen per database, so one run can mix both.
   - **Destination container** (asked for Docs only): Project or Folder. Choose **Project**.
   - **Select project:** see "Choosing the project" below.
5. After each one it prints "Migration added to dt.json → Notion content → CLI - Notion". The line doesn't name the database or say Data or Docs, so keep a note of the choices as you go.
6. **Add another source?** Usually No.

### Choosing the project

In testing, all three migrations were pointed at one **existing** project. The real run ignored it and created **three new projects with the same name**. All records landed in the first new project, and the other two stayed empty. The existing project stayed empty too.

Until this is fixed, tell the user:
- Give each database its own new project, with a different name. That's what worked for Airtable.
- If the run still creates projects with the same name, open each one and check the address, which ends in the project ID. The project list shows no IDs, so same-name projects look identical. Delete the empty ones only after checking each is empty.

## What to expect in Dovetail

Explain these before the user checks results.

- **Each database entry becomes one record or one Doc,** titled from the entry's name.
- **Docs keep their formatting:** headings, lists, tables, code blocks, callouts, toggles and special characters. Attachments and images come through.
- **Data records:** long-text content such as a "Summary" arrives as the body, under a heading. Other properties arrive as fields in the side panel (the fields icon on the right).
- **Came through:** text and select properties (for example Country, Role, Segment, Product area, Researcher, Status, and Team on Docs) as fields; **multi-select Tags became Dovetail tags**; a **Notion URL** field; the author name.
- **Dates:** "Created at" shows when the page was created in Notion, not the record's own date property.
- **Fields are shared across a project,** so participant records show session-only fields (Tags, Product area, Researcher, Status) as empty. Tell the user this is expected.

## Known limitations (dt 0.1.8)

Tell the user about any that apply to their data, before the run if possible:

- **Pages and child pages don't migrate** (see "Before you start"). Nested pages, including the "up to 3 levels" the help centre mentions, didn't come across.
- **Several properties were dropped in testing:** email addresses (on both participants and sessions), company, the **Date** and **Study date** properties, **Type**, session length (a number), consent (a checkbox), the recording **URL**, the **Owner** (a person property), and the **relation** to the participant. Tell the user which of these they rely on, and that these need adding by hand. Consent and recording links matter for research compliance.
- **People don't become contacts,** and sessions aren't linked to participants.
- **Summaries are wrong:** the real run said "0 records uploaded" while everything arrived (see `references/known-issues.md`). Always check counts in Dovetail. The dry run's counts were right.

If a limitation matters to the user (for example, they rely on pages, emails or consent), say: contact your Dovetail account team, or chat with Dovetail support: go to https://docs.dovetail.com and select Contact support.

## After the migration

- The Notion token is saved in plain text in `dt.json`. Once the migration is checked, revoke it: in Notion, open the connection and generate a new token (or delete the connection), then delete `dt.json`.
