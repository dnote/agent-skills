---
name: dnote
description: Save and look up notes with the dnote CLI. Use when the user asks to remember, note down, or look up something, or when notes from earlier sessions could help with the task, such as past decisions, todos, or project context.
---

# dnote

dnote stores notes in books, in one local SQLite file. Always pass `--json` so the output is easy to read. If `--json` fails with "unknown flag", ask the user to upgrade dnote.

## Look up notes

```bash
dnote view --name-only --json                    # list book names
dnote find "keywords" --json --limit 20          # search all books
dnote find "keywords" -b <book> --json           # search one book
dnote view <book> --sort newest --limit 20 --json
dnote view <id> --json                           # one note
```

`find` returns notes that contain every keyword, best match first. Keep `--limit` on so the output stays small. Use `--since 2026-01-02T00:00:00Z` to see only notes added or edited since a time.

## Add and update notes

```bash
dnote add <book> -c "one line" --json

dnote add <book> --json <<'EOF'
Summary on the first line
More detail below.
EOF

dnote edit <id> -c "new content" --json          # replace the body
dnote edit <id> --append -c "another line" --json
```

- Before adding, search for a note on the same topic. Update it instead of adding a duplicate.
- Use an existing book when one fits. Otherwise, name the book after the project or topic, in lowercase with dashes.
- Keep one topic per note, and put a summary on the first line, since lists show the first line.
- Write absolute dates, not "yesterday" or "next week".
- Never store passwords, tokens, or other secrets.

## Link notes

To point one note to another, use a markdown link with the other note's `uuid` (from `--json` output) as the target:

```markdown
Deploy steps are in [staging setup](5ab7d8bd-11da-42ed-af75-cf1db8f46f8b).
```

- Link by `uuid`, never by `id`. The `id` is a local row number that can change, but the `uuid` stays the same on every device.
- Make the link text say what the other note is about, so the link is clear without opening it.
- To find notes that link to a note, search for its uuid: `dnote find "<uuid>" --json`.
- To follow a link, run `dnote view <book> --json` and find the note with that `uuid`. Start with the book that the link text suggests.
- In the browser view, links between notes open the linked note.

## Open in a browser

When the user wants to read or browse notes, open them in a web browser:

```bash
dnote view --browser            # all books, with search
dnote view <book> --browser     # one book
dnote view <id> --browser       # one note
```

It renders the markdown and serves it on localhost until stopped, so run it in the background. It prints `serving at http://127.0.0.1:<port>/...`. Give that URL to the user. Needs dnote 0.19.0 or later.

## Sync after changes

After you add, edit, or remove notes, run `dnote sync -y` once to push the changes to the server. If it fails with "not logged in", the user does not use sync, so skip it and say nothing. Report any other sync error to the user.

## Ask first

- Run `dnote remove` only when the user asks to remove that note or book.
- Run `dnote login` or `logout` only when the user asks.

Exit codes: `0` success, `1` error, `2` invalid arguments, `3` note or book not found. With `--json`, errors are printed to stderr as `{"error": "..."}`.

Run `dnote --help` or `dnote <command> --help` for all commands and flags.
