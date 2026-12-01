# Other sources

Google Drive, local files, Marvin, Condens and EnjoyHQ use the same workflow in `SKILL.md`. Setup for each is below, from the help centre (https://docs.dovetail.com/integrations/dovetail-CLI). Then check the import in Dovetail.

## Google Drive

- Google Docs come across as records, with their formatting. Sheets come across as CSV. PDFs, images and other files come across as attachments. Folder structure is kept.
- Most people sign in with **OAuth**: `dt source add gdrive` opens the browser. No key file.
- For a shared company drive, use a service account. Share the folder with the service account email, then:
  ```
  export GOOGLE_APPLICATION_CREDENTIALS="/path/to/key.json"
  dt source add gdrive
  ```
- This setup is the most technical of the sources. Offer to go slowly. If they get stuck, say: contact your Dovetail account team, or chat with Dovetail support: go to https://docs.dovetail.com and select Contact support.

## Local files

- No key. `dt source add local`, then give the folder path.
- Markdown and text files become the record body. PDFs, images, video and Word files become attachments. The folder structure is kept.
- The wizard asks which file types to include. To import only some types, type a list such as `.md,.pdf,.mp4`. Leave it blank otherwise.

## Marvin

- Marvin has no API, so export first, then run `dt source add marvin`.
- **Export by hand:** in Marvin, for each project go to **All Actions → Download Video**. Then copy each doc's text into a `content.md` file in the folder structure below.
- Recordings become data records and are transcribed. Insights become docs.
- The export folder looks like this:
  ```
  marvin-export/
    Project Name/
      files/
        Interview 1.mp4
      insights/
        My Report/
          content.md
          metadata.json
  ```
- Only if the user already has the `marvin-download` skill installed in Claude Code, they can run `/marvin-download` to do the export automatically. Don't suggest installing it.

## Condens

- No API key. Export a ZIP from the project: **Settings → Export data**.
- `dt source add condens`, and give the path to the ZIP when asked.
- Sessions become data records, with video. Artifacts become docs.

## EnjoyHQ

- Create a workspace API token in EnjoyHQ settings.
  ```
  read -s ENJOYHQ_API_TOKEN
  export ENJOYHQ_API_TOKEN
  dt source add enjoyhq
  ```
- Stories and documents become data records. Projects become docs. Labels, state and customer info come across.
