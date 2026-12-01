# Confluence

Status: tested end to end on 1 December 2026 with dt 0.1.8 (Confluence Cloud, two spaces, 28 pages). Pages and text came across. Attachments and macros don't, and page hierarchy is lost.

## Before you start

- **Confluence Cloud only.** Server and Data Center aren't supported.
- **The base URL must end in `/wiki`,** for example `https://yourcompany.atlassian.net/wiki`. The setup wizard doesn't check this. Without it, the connection fails with "confluence API 404:" and no other detail.
- **The user needs read access to every space** they want to migrate.
- **Pick the spaces to migrate before you start.** Each space needs its own migration and destination.

## Create the token

1. Go to https://id.atlassian.com/manage-profile/security/api-tokens and select **Create API token**.
2. Name it, and **set an expiry that covers the whole migration.** Expired tokens stop an import partway.
3. Copy it. Never paste it into the chat. It goes into the wizard's hidden prompt.

The CLI also needs the user's Atlassian account email.

## Setup in the wizard

Run `dt init` (or `dt source add confluence` if the workspace is already set up). It asks, in this order:

1. **Workspace URL or subdomain.** Type the full subdomain, for example `yourcompany.dovetail.com`. If you press Enter without typing, the CLI silently uses `dovetail.com`, which is wrong for most users. Check the line that reads "Workspace:" before continuing.
2. **Use DOVETAIL_API_KEY from environment?** Answer **No** if the variable holds anything other than the Dovetail key (for example an Atlassian token starting `ATATT`). The preview shows only the first characters, so check where the key came from.
3. **Enter your Dovetail API key.** Hidden input.
4. **Which source do you want to add?** Choose **Confluence**. The list has no clear highlight, so check the name before pressing Enter.
5. **Confluence base URL.** Must end in `/wiki`.
6. **Atlassian account email.**
7. **Confluence API token.** Hidden input.
8. **Select spaces to migrate.** Use the arrow keys and space bar to tick the spaces, then Enter.
9. **Destination for each space:** choose **Docs**, then **Project**. Choose **＋ Create new** and type a different project name for each space. Don't pick an existing project. A new project only appears in Dovetail once the migration runs.

The wizard says "Confluence credentials saved" before it has checked the connection. If the base URL, email or token is wrong, run `dt source config confluence`, choose **Update credentials**, and re-enter the base URL (ending in `/wiki`), the email and the token. Choose **Upsert migrations** only to add a space or change a destination; it doesn't ask for the base URL.

To cancel the wizard, press **Control + C**. It prints a long technical error, but nothing is uploaded. There's no way to go back a question; cancel and start again.

## Checks before the first run

```
dt source validate confluence
dt doctor
dt migrate run --dry-run
```

- `dt source validate confluence` lists each space's destination.
- `dt doctor` should pass every check.
- The dry run **stages** the pages into `dovetail-workspace` and prints counts. Those counts were correct (7 and 21 pages across two spaces, matched against the spaces in Confluence).
- **Don't run the dry run twice in the same folder.** The second run reports 0 records, because the CLI skips pages it has already staged (see `known-issues.md`).
- The dry run says "records uploaded". Nothing has been sent yet.

Before the real run, count the pages in each space in Confluence (including the home page and template pages) and check they match the dry run.

## The real run

```
dt migrate run
```

Answer **Yes** to "Proceed?". The summary will likely say **0 records uploaded**, and the links at the end may point to an empty project. Don't trust either. Check the counts in Dovetail (see "Check the results" below).

## What to expect

- **Page titles and text.** 27 of the 28 pages came across with their text. One page built mostly from macros arrived empty (see below).
- **Author, created and updated dates, the source URL, and labels as tags** come across.
- **Images that a page shows inline** arrive as attachments.

## What doesn't come across, or comes across wrong

- **Attachments not shown inline are dropped.** A PDF attached to a page but not mentioned in its text was missing (the CLI only fetches attachments that the page shows inline). Confluence videos embedded with the multimedia macro were also missing. The CLI doesn't warn about either.
- **Page hierarchy is flattened.** Child pages (including level 3 and 4 pages) appear as top-level docs. The help centre's "parent-child relationships preserved" claim doesn't hold.
- **Macros leak their settings as text, and a page built from them can arrive empty.** The Project Tracker macro shows its raw settings (for example `com.atlassian.confluence.content.project-linker …`) in the body. The study-tracker page (status block, task list, embedded video, plus a heading and text) arrived in Dovetail as an empty doc. Tell the customer to check any page that uses macros.
- **The home page and the three default templates** (Project plan, Decision documentation, Meeting notes) come across as docs. Customers will probably see them as clutter.
- **Blog posts** come across the same way as pages: title, content, attachments, labels, author and dates.
- **Comments** come across as metadata on the page.

## Check the results

- **Counts:** open each project in Dovetail. The counts should match the dry run.
- **Duplicates:** the run may have created a second project with the same name rather than using the one you chose (see `known-issues.md`). Check the project list for two projects with the same name, and find the one that holds the records.
- **Records may take a minute or two to appear.** Open the project fresh, or open one record from the "transcript is ready" notification.
- **Fields:** the source's labels should appear as tags. Check one record.
