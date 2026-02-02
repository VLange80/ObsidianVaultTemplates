---
type: daily
date: "{{date:YYYY-MM-DD}}"
day: "{{date:dddd}}"
week: "{{date:gggg-ww}}"
created: <% tp.file.creation_date() %>
tags:
  - Daily_Notes
---
# <% tp.date.now("dddd MMM DD, YYYY") %>

## Log
- 

## Tasks due today:

```dataviewjs
const cutoff = dv.date("{{date:YYYY-MM-DD}}");

dv.taskList(
  dv.pages()
    .file.tasks
    .where(t => !t.completed)
    .where(t => t.due && t.due <= cutoff)
);
```
## Wins:
 -  

## What I learned today:
- 

## Gratitude:
- 


## End of Day Checklist
- [ ] Update All notes 📅 {{date:YYYY-MM-DD}}
- [ ] Do Journal Entry 📅 {{date:YYYY-MM-DD}}
- [ ] Save and commit all work 📅 {{date:YYYY-MM-DD}}