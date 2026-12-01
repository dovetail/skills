# Troubleshooting

Start with `dt doctor`; it checks the config, the Dovetail connection, source credentials and the staging folder.

| What the user sees | Likely cause | What to do |
| --- | --- | --- |
| `dt: command not found` after installing | npm's global folder isn't on the PATH | Close and reopen the terminal. If it persists, run `npm prefix -g` and help add its `bin` folder to the shell profile. |
| `npm install` fails, or `node`/`npm` not found | Node.js isn't installed | Install the LTS version from https://nodejs.org, then reopen the terminal. |
| npm warnings ("Unknown env config", "New major version of npm") | Laptop settings, or npm suggesting an update | Harmless. Carry on; don't update npm mid-setup. |
| "invalid Dovetail API key" in `dt init`, then a long error | Wrong, old or revoked key | Create or copy the correct key, repeat `read -s DOVETAIL_API_KEY` and `export DOVETAIL_API_KEY`, then `dt init` again. |
| The key "disappears" after restarting the terminal | Keys set with `export` only last for that terminal session | Set it again with `read -s` and `export`. |
| Certificate errors (for example "certificate verify failed") | Company security software such as Cloudflare WARP or Zscaler | Ask the user's IT team. Never turn off certificate checking. |
| `401 Unauthorized` | Key or token invalid or expired | Create a new one, set it again, and re-run `dt source validate <source>`. |
| `403 Forbidden`, "object not found" (Notion), or no records fetched | The token can't see the content | Check sharing: Notion page connected to the connection; Airtable token has the base and both read scopes; Confluence account can read the space. |
| Notion: fewer databases found than expected, or none | The connection can't see them, or the content is pages, not databases | Check the parent page has the connection added (••• → Connections). Pages are never listed; only databases (see `sources/notion.md`). |
| Several projects with the same name after a run, or records in an unexpected project | The CLI created new projects instead of using the chosen one | Open each project (the project list shows no IDs; the address ends in the project ID) and find the one with the records. Tell the user before deleting the empty ones, and check each is empty first. Next time, choose "+ Create new" with a different name for each table, database or space. |
| The link printed after a run opens an empty project | The links printed after a run can point to the wrong project | Check the project list in Dovetail and find the project that holds the records. |
| Notion records are missing emails, dates, consent or links | Those properties aren't imported in 0.1.8 | See "Known limitations" in `sources/notion.md`. They need adding by hand. If the user needs them migrated, say: contact your Dovetail account team, or chat with Dovetail support: go to https://docs.dovetail.com and select Contact support. |
| Dry run shows 0 for a migration that should have records | Already processed from this folder | See "Re-running a migration" in `known-issues.md`. |
| Records don't appear in Dovetail | Still processing, or the page needs reopening | Wait a minute or two, then open the project fresh. |
| Confluence: "confluence API 404" or "Not Found" when connecting | The base URL is missing `/wiki` | Run `dt source config confluence` → **Update credentials**, then re-enter `https://yourcompany.atlassian.net/wiki`, the account email and the API token. ("Upsert migrations" doesn't ask for the base URL.) |
| Confluence: "Workspace: dovetail.com" appears in `dt init`, or the links point to the wrong workspace | The workspace question was left blank | Run `dt init --force`, type the full subdomain (for example `yourcompany.dovetail.com`), and check the "Workspace:" line before continuing. |
| Confluence: a second project with the same name appears after the run | The CLI didn't use the saved project | Check which project holds the records (open each one). Don't delete the empty one until you've checked. |
| Confluence: a PDF or video is missing from a page | Not shown inline in the page, or embedded with a macro | Expected for now. Note the file and add it by hand in Dovetail. |
| Confluence: a page is empty, or shows raw macro settings | The page is built from macros | Expected for now. Delete the leftover settings text and rewrite the empty page by hand. |
| Confluence: a dry run reports 0 pages | The same folder was used for an earlier dry run | Use a fresh folder, or check the existing counts in `dovetail-workspace`. |
| Atlassian token expired mid-migration | Token expiry | Create a new token, update it with `dt source config confluence` → **Update credentials**, and run again (see `known-issues.md` before re-running). |
| Productboard: "no Route matched with those values" when connecting | Productboard retired the API version the CLI uses | Stop. Tell the user Productboard migrations are temporarily unavailable, and say: contact your Dovetail account team, or chat with Dovetail support: go to https://docs.dovetail.com and select Contact support. Don't retry the setup. |
