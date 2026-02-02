---
Company:
location:
title:
email:
aliases:
languages:
publish: "false"
date_last_spoken:
follow_up:
summary: person
created: <% tp.file.creation_date() %>
tags:
  - inbox
  - person
---
# [[<% tp.file.title %>]]
<% await tp.file.move("/People/" + tp.file.title) %>

## Meetings
```dataview
TABLE summary as "Summary" from [[<% tp.file.title %>]]
where contains(type, "meeting")
sort date desc
```
