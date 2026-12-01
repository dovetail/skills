# Airtable

Status: tested end to end with dt 0.1.8 (November 2026).

## Before you start

- **Plan:** any plan works. The free plan limits API calls per month, so very large migrations from a free workspace may hit the limit.
- **Terminology:** Airtable sometimes calls bases "apps" now.
- **Each table is a separate migration.** List every table to import in Step 1, and add them all before the first run.

## Create the token

1. Go to https://airtable.com/create/tokens and select **Create token**.
2. Name it, for example "Dovetail CLI".
3. Under **Scopes**, add only `data.records:read` and `schema.bases:read`. Read-only is enough.
4. Under **Access**, add only the base or bases being migrated.
5. Select **Create token** and copy it straight away. Remind the user not to paste it into the chat.

## In the setup wizard

- After choosing Airtable, the wizard shows the scopes needed and asks for the **Airtable personal access token**. The input is hidden (shown as asterisks); that's expected.
- It then asks for an **Airtable table URL**, not a base ID. To get it: open the base in a browser, click the table's tab, choose the view showing all records (usually "Grid view"), and copy the address bar. It looks like `https://airtable.com/appXXX/tblXXX/viwXXX`.
- It confirms the connection with the table name and field count, for example "table: Sessions, 18 fields". Check the table name is right.
- **Import content as:** usually **Data**, since Airtable rows are usually records like interviews, sessions or feedback.
- **Select project:** choose "+ Create new" and type a different project name for each table. Don't pick an existing project.

For more tables, use `dt source config airtable` → "Upsert migrations", and paste the next table's URL.

## What to expect in Dovetail

Explain these to the user before they check results, so nothing is a surprise:

- **Each row becomes a record,** titled from the table's first (primary) field.
- **Every other field becomes a field** in the record's side panel (the fields icon on the right). The record body is empty unless the row has an attachment.
- **Field types become text.** Dates, numbers, checkboxes, URLs, ratings, currency, formulas, lookups and counts all arrive as text fields, with their values. Currency loses its symbol. Only the creation date (shown as "Created at") and multi-select fields keep a real type.
- **Attachments come across,** shown as thumbnails. **Video and audio** arrive as recordings and are transcribed automatically.
- **Dates:** the record's "Date created" is the import date; the Airtable creation date is in the "Created at" field.

## Known limitations (dt 0.1.8)

Tell the user about any that apply to their data, before the run if possible:

- **Linked-record fields are dropped.** Links between tables (for example a session's participant) don't come across at all.
- **Long text keeps only its first line.** Anything after a line break is lost.
- **Rich text shows raw markdown** (like `**bold**`), and lines inside it like "- Severity: High" are split off into separate fields.
- **Multi-select fields don't become Dovetail tags;** they become a field.
- **People don't become contacts.** Importing a participants table creates records, not Dovetail contacts.
- **Copy the table link with the main, unfiltered view open,** so every record is included.

If a limitation matters to the user (for example, they rely on linked records or long notes), say: contact your Dovetail account team, or chat with Dovetail support: go to https://docs.dovetail.com and select Contact support.
