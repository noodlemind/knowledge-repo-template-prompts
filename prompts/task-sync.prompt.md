---
mode: 'edit'
description: 'Scan current note; create/link missing Taskcards using templates/tasks/task.md (fallback included); refresh tasks/INDEX.md'
---

# /task-sync — Materialize & link tasks

## Steps
1) Parse current note for `- [ ]` or `- [x]` under **Actions** (and elsewhere if present).
2) For each unchecked item **without** a link to `tasks/...`:
   - Prompt for missing fields (Owner, Priority, optional Due) only if absent.
   - Compute today (America/New_York) and `<slug>` from the task text.
   - **Load** `templates/tasks/task.md`; if not found, use **FALLBACK — task.md** below.
   - Create `tasks/${year}/${month}/T-${today}-${slug}.md`:
     - Fill frontmatter (`id`, `title`, `status=open`, `priority`, `owner`, `created=${today}`, `due`, `tags`, `source` = relative path of the note).
   - Replace the original checkbox line with a link to the Taskcard.
3) For any linked task that is `[x]`, set `status: done`, add `completed: ${today}`, move it to **Done (recent)** in `tasks/INDEX.md`, and mark the checkbox `[x] (…)`.
4) Rebuild `tasks/INDEX.md` grouping by status/priority (Open, In Progress, Blocked, Done).
5) Minimal diffs; do not alter unrelated content.

---

## FALLBACK — task.md (used only if /templates/tasks/task.md is missing)
```md
---
id: "T-YYYY-MM-DD-<task-slug>"
title: "<imperative task title>"
status: "open"
priority: "P1"
owner: "Chai"
created: "YYYY-MM-DD"
due: "YYYY-MM-DD"
tags: []
source: "notes/<path-to-note>.md"
related: []
---
## Context
…
## Acceptance Criteria
- [ ] …
## Plan / Steps
- [ ] …
- [ ] …
## Evidence / Artifacts
- …
## Status Log
- YYYY-MM-DD — created
```
