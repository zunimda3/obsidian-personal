# Projects

A workspace for tracking active and completed projects. Each project is a folder containing `main.md`, `tasks.md`, and `log.md`.

## Quick Start

1. Duplicate `TEMPLATE/` and rename the folder to your project name
2. Fill in the frontmatter in `main.md`
3. Use `tasks.md` for your to-do list and `log.md` for progress entries

## Frontmatter (`main.md`)

```yaml
---
status: active      # active | done
started: YYYY-MM-DD
completed:           # set when done
type: code           # code | personal | mixed
tags:
  - ...
description: One-liner summary
---
```

## Conventions

- **Status:** `active` → `done` to archive (no folder movement)
- **Log:** newest entries first, under `## YYYY-MM-DD` headings
- **Dashboard:** `_index.md` auto-populates via Dataview — requires the Dataview plugin
