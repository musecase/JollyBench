# Daily reveal workflow

1. In GitHub, open `entries/` and create a folder named `DD-model-name` (use a unique date/slug for bonus entries).
2. Optionally copy `templates/ENTRY.md` into the folder as `README.md`; fill in only the details you have. Original host notes alone are also fine.
3. Upload the original model submission and any photo, host notes, audio or video. Keep filenames intact when practical. For large videos, use an external video link rather than committing enormous files. GitHub's browser upload limit is 25 MiB per file.
4. Enter scores in **Official JollyBench**. Do not copy numeric scores into the repository. GitHub lists the entry folders automatically; no separate index needs updating.
5. Post your reveal on X.

## Live leaderboard (one-time setup)

- Open the **Official JollyBench** spreadsheet, not the working spreadsheet.
- In Google Sheets use File → Share → Publish to web. Select only the tab containing already revealed scores; ensure no unpublished data is present.
- Choose Embed, enable automatic republishing, and copy the iframe's HTTPS `src` URL.
- Paste that URL into the `publishedEmbedUrl` value in `docs/leaderboard.js`.
- In GitHub Settings → Pages choose Deploy from a branch, `main`, `/docs`, then Save. Once deployed, add the Pages URL to the main README if desired.

The site embeds the published sheet directly; scores remain editable in Sheets only. Google may take a few minutes to republish edits.

## Spoiler protection

Keep working scores, starter materials and unrevealed submissions outside this public repository, including branches, issues, pull requests and commit history. Deleting a public file does not reliably remove previous copies. Do not publish the working spreadsheet.

Before distributing executable printer files, check the target printer, host notes and any personal or sensitive information accidentally included in the submission.
