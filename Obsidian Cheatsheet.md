# Obsidian Cheatsheet

## Formatting

| Element           | Syntax       |
| ----------------- | ------------ |
| **Bold**          | `**text**`   |
| *Italic*          | `*text*`     |
| ~~Strikethrough~~ | `~~text~~`   |
| ==Highlight==     | `==text==`   |
| `Inline code`     | `` `code` `` |
| Horizontal rule   | `---`        |

## Headings

```markdown
# H1
## H2
### H3
```

## Links

| Type | Syntax |
|---|---|
| Internal note | `[[Note Name]]` |
| Internal with alias | `[[Note Name\|Display Text]]` |
| Heading in note | `[[Note#Heading]]` |
| Block reference | `[[Note#^block-id]]` |
| External URL | `[Text](https://url.com)` |
| Embed note | `![[Note Name]]` |

## Lists

```markdown
- Unordered
- - Nested (two spaces)

1. Ordered
2. Ordered

- [ ] Task (checkbox)
- [x] Done
```

## Callouts

```markdown
> [!note] Title
> Content here

> [!warning] | > [!tip] | > [!info] | > [!danger]
> [!example] | > [!quote] | > [!abstract] | > [!success]
```

## Code Blocks

````markdown
```python
print("hello")
```
````

## Tables

```markdown
| Col 1 | Col 2 |
|-------|-------|
| A     | B     |
```

## Frontmatter

```yaml
---
key: value
tags:
  - tag1
  - tag2
---
```

## Footnotes

```markdown
Sentence with footnote[^1].

[^1]: Footnote text.
```

---

## Dataview

| Query | Description |
|---|---|
| `` `dataview` TABLE ... FROM "folder" `` | List pages from folder |
| `` `dataview` TASK FROM "folder" `` | Show all tasks from folder |
| `` `dataview` LIST FROM #tag `` | List pages with tag |
| `` `dataview` LIST WHERE file.mtime > date(today) - dur(7 days) `` | Recent files |

---

## Hotkeys

| Key | Action |
|---|---|
| `Ctrl+P` | Command palette |
| `Ctrl+O` | Quick switcher |
| `Ctrl+N` | New note |
| `Ctrl+E` | Toggle edit/preview |
| `Ctrl+,` | Settings |
| `Ctrl+Shift+F` | Search all files |
| `Ctrl+Click` | Open link in new pane |

---

## CLI (`notesmd-cli`)

| Action | Command |
|---|---|
| Today's daily note | `notesmd-cli daily` |
| Create note | `notesmd-cli create "Name" --content "text"` |
| Append to note | `notesmd-cli create "Name" --content "text" --append` |
| Print note | `notesmd-cli print "Name"` |
| List folder | `notesmd-cli list ["folder"]` |
| Search notes | `notesmd-cli search "term"` |
| Search content | `notesmd-cli search-content "term"` |
| Edit frontmatter | `notesmd-cli frontmatter "Note" --edit --key "k" --value "v"` |
| Delete note | `notesmd-cli delete "Name"` |

---

## Vault Conventions

| What | Where |
|---|---|
| Daily notes | `Journal/YYYY-MM-DD dddd.md` (`Ctrl+P` → daily, or `notesmd-cli daily`) |
| Projects | `Projects/<Name>/main.md` — see `Projects/README.md` |
| New project | Duplicate `Projects/TEMPLATE/` |
| Templates | `Templates/` |
| Dashboard | `Projects/_index.md` — Dataview-powered |
