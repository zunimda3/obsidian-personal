# Journal

```dataview
TABLE WITHOUT ID
  file.link as "Date",
  file.cday as "Created"
FROM "Journal"
WHERE file.name != "_index"
SORT file.name DESC
```
