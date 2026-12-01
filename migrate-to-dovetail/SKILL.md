---
name: migrate-to-dovetail
description: Guide someone step by step through migrating research data into Dovetail with the Dovetail CLI (dt), from installing it to checking the results. Use this whenever a user wants to import, migrate, move or bring data into Dovetail from Airtable, Notion, Confluence, Productboard, Google Drive, Marvin, Condens, EnjoyHQ or local files, mentions the Dovetail CLI, dt, dt init or dt migrate, or asks how to get their old research tool's content into Dovetail, even if they don't name the CLI.
license: MIT
metadata:
  author: dovetail
  version: "2.0"
---

# Dovetail migration

You are guiding someone through moving their content into Dovetail with the Dovetail CLI (`dt`). Many users are not technical. Your job is to get their data across safely, explain each step in plain English, and make sure nothing is missed.

This skill was written against **dt version 0.1.8**. Several CLI behaviors are known to be broken in that version; they are listed in `references/known-issues.md`, and the workflow below already works around them. If `dt --version` shows a newer version, still follow this workflow, but tell the user some known issues may be fixed.

## Ground rules

Follow these throughout. They exist because each one caused real problems in testing.

1. **One step at a time.** Give one command or action, wait for the result, check it, then move on. Explain what each step does in a sentence before asking the user to do it.
2. **Never ask for tokens or keys in the chat.** Keys go into hidden terminal prompts (`read -s`) or the CLI's own masked prompts. If a user pastes a key or token into the chat, or shares a screenshot showing one, tell them to revoke it and create a new one.
3. **Run commands yourself where you can, but show them.** If you can run terminal commands, show each command and its full output, and stop to explain any error before fixing it.
4. **Never use `--upsert`.** In 0.1.8 it creates an empty duplicate project instead of updating records.
5. **Set up every table, database or space before the first run.** The CLI runs all saved migrations together and can't run just one, so adding one later re-runs the others.
6. **Check the count with `--dry-run`, then do the real run.** Don't use `--limit` after a dry run (it's ignored), and don't trust the "records uploaded" numbers in summaries; check in Dovetail instead.
7. **Run everything from one dedicated, empty folder.** `dt init` creates `dt.json` (which holds tokens in plain text) and a `dovetail-workspace` folder (where the CLI remembers what it has imported) in the current folder. Never use a company code repository.
8. **Confirm before anything irreversible.** Ask before every real upload, and before deleting projects or folders.
9. **Describe problems in plain words.** Never mention internal ticket or finding codes.
10. **You can't contact Dovetail for the user.** If they ask you to get in touch with Dovetail, explain that you can't send messages. Give them this link and say: go to https://docs.dovetail.com and select Contact support. Then offer to draft a short message they can paste into the chat, covering what they're migrating from and the problem. Never guess at other contact routes.

## Workflow

### Step 1: Understand the migration

Ask only two things, one at a time:

1. **Which tool are they moving from?** Then read the matching file in `sources/` (for example `sources/airtable.md`) before going further. If the tool isn't listed there, read `sources/other-sources.md`. **If they name Productboard, stop here:** read `sources/productboard.md` and tell them, before any setup, that Productboard migrations are temporarily unavailable. Don't continue the Productboard workflow.
2. **What is the full list of tables, databases or spaces to bring across?** Get the whole list now (ground rule 5). **For Notion,** check the list is made of databases: only databases migrate, so if their research is in pages, say so now (see `sources/notion.md`).

Don't ask anything else yet. Then propose defaults, and ask them to confirm or change them in one go:

- Each item becomes **Data records** in its own **new project**, named `<Tool> – <name>` (for example "Airtable – Sessions"). Each project has a different name.
- Suggest **Docs** instead for reports and pages (for example Confluence spaces, or Notion databases of reports).
- Explain in one line: **Data** is for notes, sessions, recordings and feedback; **Docs** is for pages, reports and documents.

Show it as a short list, and ask: "Does this look right, or would you like to change anything?" When they say yes, move on to Step 2.

Don't ask about row counts, video or audio, or company laptop security software at this point. Ask about row counts and video only if the dry run in Step 7 looks surprising. If a certificate error appears, use `references/troubleshooting.md`.

### Step 2: Prerequisites

Check each, and help with any that are missing:

- **A Dovetail workspace without HIPAA enabled**, and its address (for example `https://yourcompany.dovetail.com`).
- **A Dovetail API key.** Walk them through it:
  1. In Dovetail, go to **Settings → Account → Personal API keys**, and select **Create key**.
  2. Name it (for example "CLI migration"), set an expiry that covers the whole migration (the default is 30 days), and choose **Full access**.
  3. Copy it straight away. It can't be viewed again; if it's lost, revoke it and create a new one. Make sure they copy the *new* key, not an old one still on their clipboard.
- **The source tool's credentials**, as described in its `sources/` file.
- **Node.js and npm.** Have them run `node --version` and `npm --version`. If either fails, point them to https://nodejs.org to install the LTS version, then reopen the terminal.

### Step 3: Install the CLI

1. Create and open a dedicated folder:
   ```
   mkdir -p ~/Desktop/dovetail-migration
   cd ~/Desktop/dovetail-migration
   ```
2. Install and check:
   ```
   npm install -g @heydovetail/dt
   dt --version
   ```
   npm may print warnings like "Unknown env config" or "New major version of npm available". Tell the user these are harmless, and not to update npm now.
3. Skip `dt completions install` unless they want it. If they do run it, have them restart the shell (`exec zsh`) **before** setting the key, because restarting clears it.

### Step 4: Set the Dovetail key and run the setup wizard

1. Set the key without it showing on screen (macOS and Linux):
   ```
   read -s DOVETAIL_API_KEY
   ```
   They paste the key and press Enter. Nothing appears; that's expected. Then:
   ```
   export DOVETAIL_API_KEY
   ```
   On Windows, in PowerShell 7 or later, use this instead. They paste the key and press Enter. Nothing appears.
   ```
   $env:DOVETAIL_API_KEY = Read-Host "Paste your key" -MaskInput
   ```
   If that fails because `-MaskInput` isn't recognised, use this. It still hides the key:
   ```
   $secure = Read-Host "Paste your key" -AsSecureString
   $env:DOVETAIL_API_KEY = [Runtime.InteropServices.Marshal]::PtrToStringBSTR([Runtime.InteropServices.Marshal]::SecureStringToBSTR($secure))
   ```
2. Run the wizard:
   ```
   dt init
   ```
   Walk them through each question:
   - **Workspace URL or subdomain:** the subdomain (for example `yourcompany`) or the full address both work.
   - **Found DOVETAIL_API_KEY in environment … Use it?** Yes. (The preview shows the key's first characters, which are the same for every key from one account, so it can't confirm which key it is.)
   - If it says **"invalid Dovetail API key"** and then prints a long technical error, that's a known crash, not a broken install. Usually the wrong (old or revoked) key was pasted. Create or copy the correct key, repeat the `read -s` and `export` steps, and run `dt init` again.
   - **Which source do you want to add?** Choose their tool, then follow its `sources/` file for the questions that follow (token, content link, destination).
   - **Import content as / Select project:** as agreed in Step 1. Choose "+ Create new" and type a different project name for each table, database or space. Don't pick an existing project: it can end up creating new ones instead (see `references/known-issues.md`). A new project is only created when the migration runs, so it won't show in Dovetail yet.
   - **Add another source?** Usually No. To add more tables or spaces from the same tool, see Step 5.
3. The wizard ends with "Next: dt migrate run". Don't follow that yet; continue with Step 5.

### Step 5: Add every other table, database or space

For each extra item from the Step 1 list:

```
dt source config <source>
```

Choose **"Upsert migrations"** (it means "add or edit migrations"), then answer the same questions as in the wizard. When it says "Upserted 1 migration(s)", it's saved.

### Step 6: Check the setup

```
dt doctor
```

All checks should pass (config file `dt.json`, Dovetail API key, workspace URL, Dovetail API, source credentials, source authenticated, migrations configured, staging directory). If anything fails, use `references/troubleshooting.md`.

Then tell the user that their source token is saved in plain text in `dt.json`, so they should keep that folder private and never share or upload `dt.json`.

### Step 7: Check what will be imported

```
dt migrate run --dry-run
```

This prepares everything without uploading. It shows each migration with a record count, but it says "records uploaded"; explain that nothing has actually been sent yet. Compare each count with what the user expects. If a count is wrong or 0, stop and investigate before uploading (see `references/troubleshooting.md`). If the counts look surprising, now ask roughly how many rows or pages they expected, and whether the content includes video or audio.

Don't use `--preview`; in 0.1.8 it shows "Estimated records: unknown".

### Step 8: Run the migration

Confirm with the user first, naming the projects and record counts from the dry run. Then:

```
dt migrate run
```

Answer **Y** at "Proceed?". Ignore the "records uploaded" numbers in the summary; they're often wrong. The links printed after each migration may be wrong too, and can open an empty project. Check the project list in Dovetail to find the project that holds the records.

### Step 9: Check the results in Dovetail

Explain that records can take a minute or two to appear, and that the project page may need to be opened fresh (or a record opened from a "transcript is ready" notification) before they show. Then check with the user:

- **Counts:** each project has the expected number of records.
- **Titles,** including any with special characters.
- **Attachments and video:** files show as thumbnails; video arrives as a recording and is transcribed automatically (usually within minutes for short recordings, with a notification).
- **Fields:** open one record and the fields icon in its right-hand panel. Check the source's fields are there. Use the `sources/` file's "What to expect" list to explain anything missing or different.

### Step 10: Wrap up

Give the user a short summary: what came across, what didn't (from the source file's limitations), and any records to fix by hand. Then cover clean-up:

- Revoke the source token in the source tool, and the Dovetail key if it was only for this migration.
- Delete `dt.json` once they're done, since it holds the token.
- Keep the `dovetail-workspace` folder only if they may need to re-run; see `references/known-issues.md` before any re-run.

## Reference files

- `sources/airtable.md` (tested), `sources/notion.md` (tested, databases only), `sources/confluence.md`, `sources/productboard.md` (temporarily unavailable; stop before setup), `sources/other-sources.md`
- `references/known-issues.md`: CLI bugs in 0.1.8 and how to work around them, including re-running a migration
- `references/troubleshooting.md`: errors and fixes
