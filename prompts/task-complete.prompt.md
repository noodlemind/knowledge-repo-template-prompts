---
mode: 'edit'
description: 'Mark a Taskcard done; update source note checkbox; refresh tasks index'
---

# /task-complete — Resolve task end-to-end

## Inputs
- Task ID or path: ${input:task:'T-YYYY-MM-DD-<slug> or tasks/YYYY/MM/T-...md'}

## Steps
1) Open the Taskcard; set `status: "done"`, add `completed: ${today}`, and append a Status Log entry.
2) Open the `source:` note; toggle the matching checkbox to `[x] … (completed: ${today})`.
3) Update `tasks/INDEX.md`: move entry to **Done (recent)** (or remove from Open/In Progress).
4) Minimal diffs; verify relative links.
