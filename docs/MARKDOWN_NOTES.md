# Keep a Confluence page alongside your local notes

Want to reread a wiki page and keep your own decisions when it changes?
Use one generated snapshot and one handwritten note. This is a one-way
workflow: the commands below read Confluence and write local files. They
don't sync your notes back to the wiki.

After [setup](../README.md#set-up-in-about-5-minutes), start in a private notes folder outside
the CLI checkout. Use a configured Confluence account that can read the page.
The CLI looks for `local/agent.env` under the **current directory**, not the
checkout. If you used that file during setup, replace `/path/to/local/agent.env`
below with its absolute path. Leave the file in place, outside your notes.
If you configured the shell environment instead, omit `--env-file` and its path.

Replace `123456` with the page ID. Keep the same working directory throughout.

## 1. Export a snapshot

```sh
conjira --env-file "/path/to/local/agent.env" export-page-md --page-id 123456 --output-file wiki/123456.md
```

Check `output_file` and any conversion `warnings` in the result. Compare
complex content with the source page. A stable ID in the filename keeps
links working even if a title changes. For multiple sites, put each site's
files in its own folder: different sites can use the same ID.

Leave the generated frontmatter intact. In particular:

- `confluence_page_id` identifies the page to fetch.
- `source_url` links to the original page when available.
- `confluence_version` is the exported revision. `exported_at` is when
  you exported it, not when someone last edited the wiki.

## 2. Review without editing the snapshot

Create `notes/123456.md` yourself and link to
`[Wiki snapshot](../wiki/123456.md)`. Record decisions and the revision
you reviewed there. A plain editor works; in Obsidian, open the common parent
folder as a vault and keep templates or automatic frontmatter edits out of
`wiki/`.

To review open inline discussions, export a separate summary:

```sh
conjira --env-file "/path/to/local/agent.env" export-inline-comments-md --page-id 123456 --status open --output-file review/123456-open.md
```

This command replaces the file at that path. Never point it at the page
or your notes. Rerun it separately when you need current discussions;
refreshing the page doesn't refresh this summary.

## 3. Check and refresh

```sh
conjira --env-file "/path/to/local/agent.env" check-page-md-freshness --file wiki/123456.md
```

Compare `local_version` and `remote_version`. For example, 7 locally and
8 remotely gives `is_stale: true`. If it's `false`, the local revision
isn't older. If it's `null`, the comparison is inconclusive; check the
source before proceeding. This is a version check, not a local edit check.

When the wiki is newer, refresh the snapshot and verify the revision:

```sh
conjira --env-file "/path/to/local/agent.env" refresh-page-md --file wiki/123456.md
conjira --env-file "/path/to/local/agent.env" check-page-md-freshness --file wiki/123456.md
```

The refresh result includes `backup_file` for the previous snapshot.
Compare it with the updated file, then revisit the decisions in your note.
If refresh refuses a modified or legacy export, preserve your edits first.
Export to a **new** filename to compare versions instead of overwriting
your work. If the source doesn't match, check the configured site.
