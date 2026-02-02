---
type: weekly
week: "{{date:gggg-ww}}"
created: <% tp.file.creation_date() %>
tags:
  - inbox
  - weekly_notes
---
# <% tp.file.title %>

## Weekly Wins:

```dataviewjs
// --- Determine target week (YYYY-ww) ---
var fname = String(dv.current().file.name);
var m = fname.match(/^(\d{4}-\d{2})$/);
var targetWeek = m ? m[1] : String(dv.current().week || "");

// Normalize Dataview-coerced week values
function normalizeWeek(w) {
  if (w === null || w === undefined) return "";
  var s = String(w);
  var mm = s.match(/^(\d{4}-\d{2})/);
  return mm ? mm[1] : s;
}
targetWeek = normalizeWeek(targetWeek);

// Sunday-first ordering (from daily template frontmatter)
var dayOrder = {
  Sunday: 0, Monday: 1, Tuesday: 2, Wednesday: 3,
  Thursday: 4, Friday: 5, Saturday: 6
};

// Match "Wins" and "Wins:"
function isWins(l) {
  if (!l || !l.section || !l.section.subpath) return false;
  var sp = String(l.section.subpath).trim();
  return sp === "Wins" || sp === "Wins:" || sp.indexOf("Wins") === 0;
}

// Collect weekly wins
var rows = dv.pages()
  .where(p => p.file.name !== dv.current().file.name) // exclude weekly note
  .map(function(p) {
    var wk = normalizeWeek(p.week);
    var idx = (p.day && dayOrder[String(p.day)] !== undefined)
      ? dayOrder[String(p.day)]
      : 99;
    var wins = p.file.lists.where(isWins).map(x => x.text).array();
    return { p, wk, idx, wins };
  })
  .where(r => r.wk === targetWeek && r.wins.length > 0)
  .sort(r => r.idx, "asc");

// Render
dv.header(3, "Weekly Wins (" + targetWeek + ")");

for (var i = 0; i < rows.length; i++) {
  dv.header(4, rows[i].p.day);
  dv.list(rows[i].wins);
}

```

## Weekly Gratitude:

```dataviewjs
// --- Determine target week (YYYY-ww) ---
var fname = String(dv.current().file.name);
var m = fname.match(/^(\d{4}-\d{2})$/);
var targetWeek = m ? m[1] : String(dv.current().week || "");

// Normalize Dataview-coerced week values
function normalizeWeek(w) {
  if (w === null || w === undefined) return "";
  var s = String(w);
  var mm = s.match(/^(\d{4}-\d{2})/);
  return mm ? mm[1] : s;
}
targetWeek = normalizeWeek(targetWeek);

// Sunday-first ordering (from daily template frontmatter) :contentReference[oaicite:0]{index=0}
var dayOrder = {
  Sunday: 0, Monday: 1, Tuesday: 2, Wednesday: 3,
  Thursday: 4, Friday: 5, Saturday: 6
};

// Match "Gratitude" and "Gratitude:"
function isGratitude(l) {
  if (!l || !l.section || !l.section.subpath) return false;
  var sp = String(l.section.subpath).trim();
  return sp === "Gratitude" || sp === "Gratitude:" || sp.indexOf("Gratitude") === 0;
}

// Collect weekly gratitude
var rows = dv.pages()
  .where(p => p.file.name !== dv.current().file.name) // exclude weekly note
  .map(function(p) {
    var wk = normalizeWeek(p.week);
    var idx = (p.day && dayOrder[String(p.day)] !== undefined)
      ? dayOrder[String(p.day)]
      : 99;
    var items = p.file.lists.where(isGratitude).map(x => x.text).array();
    return { p: p, wk: wk, idx: idx, items: items };
  })
  .where(r => r.wk === targetWeek && r.items.length > 0)
  .sort(r => r.idx, "asc");

// Render
dv.header(3, "Weekly Gratitude (" + targetWeek + ")");

for (var i = 0; i < rows.length; i++) {
  dv.header(4, String(rows[i].p.day || rows[i].p.file.name));
  dv.list(rows[i].items);
}

```
## Weekly Log:

```dataviewjs
// --- Determine target week (YYYY-ww) ---
var fname = String(dv.current().file.name);
var m = fname.match(/^(\d{4}-\d{2})$/);
var targetWeek = m ? m[1] : String(dv.current().week || "");

// Normalize Dataview-coerced week values
function normalizeWeek(w) {
  if (w === null || w === undefined) return "";
  var s = String(w);
  var mm = s.match(/^(\d{4}-\d{2})/);
  return mm ? mm[1] : s;
}
targetWeek = normalizeWeek(targetWeek);

// Sunday-first ordering (from daily template frontmatter) :contentReference[oaicite:0]{index=0}
var dayOrder = {
  Sunday: 0, Monday: 1, Tuesday: 2, Wednesday: 3,
  Thursday: 4, Friday: 5, Saturday: 6
};

// Match "Log" (your template uses "## Log") :contentReference[oaicite:1]{index=1}
function isLog(l) {
  if (!l || !l.section || !l.section.subpath) return false;
  var sp = String(l.section.subpath).trim();
  return sp === "Log" || sp === "Log:" || sp.indexOf("Log") === 0;
}

// Collect weekly log entries
var rows = dv.pages()
  .where(p => p.file.name !== dv.current().file.name) // exclude weekly note
  .map(function(p) {
    var wk = normalizeWeek(p.week);
    var idx = (p.day && dayOrder[String(p.day)] !== undefined)
      ? dayOrder[String(p.day)]
      : 99;
    var items = p.file.lists.where(isLog).map(x => x.text).array();
    return { p: p, wk: wk, idx: idx, items: items };
  })
  .where(r => r.wk === targetWeek && r.items.length > 0)
  .sort(r => r.idx, "asc");

// Render
dv.header(3, "Weekly Log (" + targetWeek + ")");

for (var i = 0; i < rows.length; i++) {
  dv.header(4, String(rows[i].p.day || rows[i].p.file.name));
  dv.list(rows[i].items);
}

```
