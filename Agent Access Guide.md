# Agent Access Guide

This vault can be accessed programmatically from WSL via `notesmd-cli`.

## Setup

The following is already configured in this WSL environment:

- `notesmd-cli` installed via Homebrew (`brew install notesmd-cli`)
- `Z:` drive mapped in Windows to `\\pwdata1.fnz.com\settlements$`
- `Z:` mounted in WSL at `/mnt/z`
- This vault registered as default in `notesmd-cli`

## Commands

| Action | Command |
|---|---|
| Open a note | `notesmd-cli open "Note Name"` |
| Create a note | `notesmd-cli create "Note Name" --content "text"` |
| Append to note | `notesmd-cli create "Note Name" --content "text" --append` |
| Print note contents | `notesmd-cli print "Note Name"` |
| Search notes | `notesmd-cli search` |
| Search note content | `notesmd-cli search-content "term"` |
| Today's daily note | `notesmd-cli daily` |
| Move/rename note | `notesmd-cli move "old" "new"` |
| Delete note | `notesmd-cli delete "Note Name"` |
| List vault contents | `notesmd-cli list ["subfolder"]` |
| List vaults | `notesmd-cli list-vaults` |
| Frontmatter | `notesmd-cli frontmatter "Note" --print` |
| Frontmatter edit | `notesmd-cli frontmatter "Note" --edit --key "status" --value "done"` |

## Scripting

Use `--editor` flag to open in `$EDITOR` instead of Obsidian GUI, or `--open` to auto-open after create.

## Headless / CI

`notesmd-cli` works without Obsidian running. The vault files are read/written directly on disk at:

```
/mnt/z/Custody/Reconciliations/Admin/Naim/obsi/naims_vault
```
