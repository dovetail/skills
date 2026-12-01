# Known issues in dt 0.1.8

Found in testing (November and December 2026). Check `dt --version`; if it's newer than 0.1.8, some of these may be fixed. Describe these to the user in plain words.

## Productboard

- **Productboard migrations are temporarily unavailable.** Productboard retired the API version the CLI uses. In dt 0.1.8, adding Productboard during `dt init` fails with `productboard API error 404: {"message":"no Route matched with those values"}`. If the user names Productboard, tell them before any setup, and say: contact your Dovetail account team, or chat with Dovetail support: go to https://docs.dovetail.com and select Contact support. Don't attempt the setup. Remove this once Productboard migrations work again.

## Re-running a migration and choosing projects

- **`--upsert` is broken.** It fails to find the existing project (an HTTP 400 warning that's easy to miss among the progress bars), creates a second, empty project with the same name, updates nothing, and reports success. Never use it.
- **The CLI remembers what it has imported in the local `dovetail-workspace` folder,** not in Dovetail. A re-run from the same folder skips records it has already processed, even if they were deleted in Dovetail, and may still create an empty project.
- **To re-import everything** (for example, after changing settings): with the user's confirmation, delete the imported projects in Dovetail, rename the folder, then run again:
  ```
  mv dovetail-workspace dovetail-workspace-old
  dt migrate run --dry-run
  dt migrate run
  ```
- **To add records created in the source since the first run,** there's no safe way yet. Explain this, and suggest waiting for a fix or doing the migration once the old tool is no longer in use.

- **Choose "+ Create new" with a different project name for each table, database or space. Don't pick an existing project.** In testing, three migrations pointed at one existing project made the run create three new projects with the same name, with all records in the first and nothing in the others. A saved existing project was ignored the same way with Confluence. `dt.json` stores the project by name, not ID, and Dovetail's project list shows no IDs, so same-name projects look identical. A new project with a different name for each table worked for Airtable. After the run, check in Dovetail which project holds the records, and delete the empty ones only after checking each.
- **Migrations to the same project share one staging folder.** All three Notion migrations wrote to the same folder in `dovetail-workspace`. Nothing was skipped in testing, but it adds to the risk in the point above about re-runs.

## Running migrations

- **`dt migrate run` always runs every saved migration.** There's no way to run just one. `--project` starts a separate one-off migration and fails for Airtable.
- **`--limit` is ignored after a dry run,** because the dry run has already prepared every record. If the user wants a small test, run it into a separate test project before any dry run, or skip it.
- **Summaries are unreliable.** Real runs often say "0 records uploaded" when records arrived (all 26 Notion records arrived while every migration said 0); dry runs say "records uploaded" when nothing was sent. The progress bar isn't reliable either. The links printed after each migration can go to empty projects. Always check counts in Dovetail, and use the project list to find the project that holds the records. The dry run's counts themselves were right.
- **The "Proceed?" prompt shows no counts, and confirmation lines don't name the database.** Keep your own note of what was chosen for each table or database.
- **`--preview` shows "Estimated records: unknown".** Use `--dry-run` for counts.

## Setup

- Source tokens are saved in plain text in `dt.json`, including the Notion token.
- The Notion database picker shows an 8-character ID that is usually the same for every database. Use the names.
- Choosing Docs adds a "Destination container" question (Project or Folder) that Data doesn't. Choose Project.
- An invalid Dovetail key makes `dt init` crash with a long error trace; set the correct key and run it again.
- The key preview in `dt init` shows the first characters, which are the same for every key from one account.
- The wizard ends by suggesting `dt migrate run`; do the dry run first.
- The wizard's link for API keys (`/settings/api`) may not match the real location: Settings → Account → Personal API keys.
- "Upsert migrations" in `dt source config` means "add or edit migrations" (spaces, tables and destinations). To change a base URL, email or token, choose "Update credentials" instead.

## Notion

- **Pages and child pages don't migrate.** The wizard lists databases only, and nested pages didn't arrive. The help centre says they do. Ask early whether the user's research is in databases or pages.
- **Properties dropped:** emails, company, the Date and Study date properties, Type, session length, consent, recording URL, the Owner (person) property, and the relation to the participant. Text, select and multi-select properties came through (multi-select became Dovetail tags).
- "Created at" shows the Notion creation date, not the session date.
- See `sources/notion.md` for the full list.

## Confluence

- **Running the dry run twice reports 0 records.** The CLI skips pages it already staged in `dovetail-workspace`, so a second dry run in the same folder shows 0 and "0 records processed successfully". Nothing is lost. Run the dry run once per folder, or start a fresh folder.
- **Upload can create a duplicate project instead of using the saved one.** In testing, the saved project was ignored, and the 21 pages went into a new project with the same name. Check the project list after every run. Don't delete anything until you've checked which project holds the records.
- **Summaries are wrong.** Dry runs say "records uploaded" and real runs say 0. Check the counts in Dovetail.
- **Attachments not shown inline are dropped.** Only images a page shows inline come across. PDFs attached to a page but not mentioned in its text, and videos embedded with the multimedia macro, are missing. There's no warning. Tell the customer which files are missing, and add them by hand.
- **Macro settings appear as text, and a macro-built page can arrive empty.** The Project Tracker macro leaks its raw settings into the body. A page made of a status block, a task list and an embedded video arrived as an empty doc. Check any page with a macro, delete leftover settings text, and rewrite any empty page by hand.
- **Page hierarchy is flattened.** Child pages appear as top-level docs. Customers who rely on the tree need to rebuild it in Dovetail.
- **Space home pages and default templates come across.** Delete the ones the customer doesn't want.
- **Wizard quirks.** A blank workspace URL falls back to `dovetail.com`; a Confluence address without `/wiki` is saved before it's tested; the cancel key prints a crash report; "Upserted" is used where "Saved" would be clearer.

## In Dovetail

- New records may not appear until the project is opened fresh, or a record is opened from a notification.

## Docs mismatch

- The help centre describes `dt.yaml`; the CLI actually writes `dt.json`.
- The help centre says Notion pages and child pages (up to 3 levels) migrate. In dt 0.1.8 only database entries did.
