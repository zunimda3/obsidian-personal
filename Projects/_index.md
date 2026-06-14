# Projects Dashboard

## Active

```dataview
TABLE WITHOUT ID
  link(file.link, regexreplace(file.folder, "^.*/", "")) as "Project",
  type as "Type",
  started as "Started",
  description as "Description"
FROM "Projects"
WHERE file.name = "main" AND status = "active" AND file.folder != "Projects/TEMPLATE"
SORT started DESC
```

## Completed

```dataview
TABLE WITHOUT ID
  link(file.link, regexreplace(file.folder, "^.*/", "")) as "Project",
  type as "Type",
  started as "Started",
  completed as "Completed",
  description as "Description"
FROM "Projects"
WHERE file.name = "main" AND status = "done"
SORT completed DESC
```
