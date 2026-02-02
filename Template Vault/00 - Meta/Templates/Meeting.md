---
date: <% tp.date.now("YYYY-MM-DD") %>
type: meeting
company:
summary:
created: <% tp.file.creation_date() %>
tags:
  - inbox
  - meeting
---
# [[<% tp.file.title %>]]
<% await tp.file.move("/Meetings/" + tp.file.title) %>
## Attendees


## Agenda


## Log


## Next Actions

