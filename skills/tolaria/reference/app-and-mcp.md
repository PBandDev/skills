# The MCP Server and the Running App

You work on a vault from your own harness, or from inside Tolaria's AI panel. This file covers Tolaria's MCP server, when your harness has it, the AI panel, and the app the user has open. The tool-per-job table lives in `SKILL.md`; this file holds the detail behind it.

## The MCP server

The server is optional. It adds vault search, guarded writes, and a way to bring a note up in the app. Everything else works with file tools alone. A user who wants it registers it from Tolaria's AI settings (<https://tolaria.md/concepts/ai>).

It exposes tools only: `list_vaults`, `get_vault_context`, `search_notes`, `get_note`, `create_note`, `update_note`, `append_to_note`, `open_note`, `refresh_vault`, `highlight_editor`, `attach_vault`, `clone_vault`. Your harness may show them under a prefix.

**`search_notes(query, limit)`**

- Matches the whole query as one case-insensitive substring. `billing rewrite` finds only that exact phrase, so search one distinctive word or phrase at a time.
- Searches the raw file, frontmatter included, so `type: Project` or `"[[q3-goals]]"` are valid queries.
- Results are unranked and stop at `limit` (default 10) in folder-walk order. Raise `limit` when a miss would matter, such as a duplicate check.
- Covers `.md` files only, archived notes included. It has no type or property filter.
- With several vaults active, the first vault can fill the limit before later vaults are searched.

**`get_note(path)`**

- Needs the exact path with extension. It does not look up titles.
- Reads any text file in the vault, so it also reads `views/*.yml`.
- Returns `frontmatter` (keys as written on disk), `content` (the body), `mtimeMs`, `vaultPath`, and `vaultLabel`. `search_notes` results carry `vaultPath` and `vaultLabel` too.
- The frontmatter values are parsed, not raw: `due: 2026-11-15` comes back as `2026-11-15T00:00:00.000Z`. When you rebuild a note for `update_note`, write each value back in the form the file had: `due: 2026-11-15`, wikilinks quoted. With file tools available, read the raw file instead.

**`create_note(path, content)`**

- Accepts `.md` paths only and creates missing folders.
- Writes `content` exactly as given, so it also creates sheet notes.
- `content` is optional. Without it the server writes `type` (from `type` or `is_a`, default `Note`), the type's valued defaults with JSON-quoted keys and values, and an H1 from `title` or the filename, with no template. Send full `content` so the note carries the template and the vault's own formats.
- Fails with `EEXIST` when the file exists. Treat that as "found a duplicate" and read the existing note.
- Refreshes the app and opens the new note as a tab by itself.

**`update_note(path, content, expectedMtime)`**

- Replaces the whole file. Send frontmatter and body together.
- With `expectedMtime` from `get_note`, a concurrent edit fails the write with "Note was modified since read". Re-read, re-apply your change, retry.
- Works on any existing file in the vault, so it can edit an existing `views/*.yml`.
- Refreshes the app without opening a tab. Follow with `open_note`.

**`append_to_note(path, content)`**

- Writes your text straight onto the end of the file with no separator. Start `content` with a blank line.
- Keep it for prose notes. On a sheet note the text becomes CSV rows.

**`open_note`, `refresh_vault`, `highlight_editor`**

- They act on the running app, and report success even when the app is closed. A success message is not proof the user saw anything.
- `highlight_editor` pulses an area (`editor`, `tab`, `properties`, `notelist`) for under a second, to draw the eye to what you changed.

**`get_vault_context`**

- `types` lists type values found on notes in use. A type definition with no notes yet is missing from it, so also read the `type: Type` notes.
- `agentInstructions.content` is the vault's `AGENTS.md`.
- `recentNotes` holds the 20 most recently changed notes.
- With several vaults active the result is `{ "vaults": [...] }`, one entry per vault.

**`attach_vault(path, label)`** registers an existing folder as a vault. It does not run `git init` and does not switch the active vault. The vault lists under its folder name, whatever `label` says. It rejects a folder inside a registered vault or containing one.

**`vaultPath`** must equal an active vault root character for character. Copy it from `list_vaults`. Pass it whenever more than one vault is active. On Windows the root may carry a `\\?\` prefix (a vault added with `attach_vault` has none): keep it as listed for `vaultPath`, and drop it for file tools. In place of a relative `path`, the write tools also take an absolute path inside an active vault; results carry `vaultPath` and `absolutePath`.

**Several vaults.** When the user has "Use multiple vaults at the same time" on, a wikilink into another vault starts with that vault's alias: `[[team/projects/alpha]]`. Links inside one vault stay plain.

**Jobs MCP has no tool for:** delete, rename or move, archive, mark organized, favorite, create a non-Markdown file (a new view, an `.html` report, an attachment), list notes by type or property, read backlinks, git. Use file tools for these.

The read and write tools work with the app closed. The server reaches the vaults named in its `VAULT_PATH` env var, or the JSON list in `VAULT_PATHS`. Without either, it reaches the app's active vault plus every saved vault whose `mounted` is not `false` (in `vaults.json`), so `list_vaults` can show more than the vault you work in.

## Inside the AI panel

Tolaria's AI panel runs local CLI agents such as Claude Code and Codex inside the app. Claude Code loads Skills there, so this skill can run in the panel.

- **Tools.** In Vault Safe mode Claude Code gets `Read,Edit,MultiEdit,Write,Glob,Grep,LS,Skill`; Power User mode adds `Bash`. Without `Bash`, do the work with file tools and leave git and scripts to the user.
- **Context.** Tolaria puts the active note, the open tabs, and the visible note list in your context, so there "this note" means the active note. Its body there can be truncated: read the file before an edit.
- **Links in replies.** The panel's own prompt asks for `[[Note Title]]` when you name a note in a reply, so the user can click it. Inside files keep linking by filename: a filename survives a retitle.

## The running app

- **You cannot see it.** From your own harness you do not know which note the user has open; when "this note" is unclear, ask. You do not see how a note renders; `SKILL.md` covers asking the user to check.
- **It watches the vault.** It picks up a file change within about a second and reloads lists and views. An open note with unsaved edits is left alone. `refresh_vault` is a fallback for a change the user says did not appear.
- **AutoGit.** A user can turn on automatic commits. It is off by default and invisible from inside the vault. When on, it commits every pending change after an idle pause (90 seconds by default) or once the app has been in the background past its threshold (30 seconds by default), and pushes if a remote exists. Both thresholds are user settings. So leave every file valid after each write, and finish a multi-file change in one go.
- **Renames.** The app rewrites wikilinks only for renames done in its own UI. In a git vault it may later offer the user a link fix for a file renamed on disk; fix the links yourself anyway, as `SKILL.md` describes.
- **Delete is permanent.** There is no trash. Only git history can bring a file back.
- **`AGENTS.md` belongs to the user once edited.** Tolaria replaces it only when it is missing, empty, or still an untouched old template. Vault-level preferences added to it are safe. Tolaria may also seed `CLAUDE.md` and `GEMINI.md`, short shims that point to `AGENTS.md`. `CLAUDE.md` is optional, so a vault without one is healthy.

## Deep links

`tolaria://<vault-slug>/<relative-path-with-extension>` opens a file in the app. The slug is the vault's alias, else its label, else its folder name, in lower case with non-alphanumerics as `-`; when two vaults share a slug, each gets `-` plus a 6-character hash. Each path segment is URL-encoded. A link opens existing files only.

Give the user a deep link when you have no `open_note` and they want to jump to a note, and use one for links placed outside the vault, such as in an email or an HTML report. Inside notes, use wikilinks.
