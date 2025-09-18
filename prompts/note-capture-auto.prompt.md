---
mode: 'edit'
description: 'Auto-detect note type (meeting/daily/research/project), load the correct template from templates/notes, create the file, update indexes, optionally convert checkboxes to Taskcards'
---

# /note-auto — Low-friction capture with template loading

## Inputs (only if needed)
- Title (optional): ${input:title:'(optional) Title; leave blank to infer'}
- Type override (optional): ${input:type:'(optional) meeting|daily|research|project'}
- Auto-create Taskcards from checkboxes? ${input:autoTasks:'yes|no'}

## Heuristics
- **meeting**: attendees list, explicit time (HH:MM), words like Agenda/Minutes/Meeting.
- **daily**: daily log patterns (Outcomes, Highlights/Log, today’s date).
- **research**: sources/quotes/findings/synthesis.
- **project**: goals/non-goals, milestones, owners.
- If ambiguous, ask **one** clarifying question and proceed.

## Steps
1) Decide type via override or heuristics (ask at most one question).
2) Compute date = today (America/New_York). Compute `<slug>` from title (lowercase-hyphen, strip punctuation).
3) Create path:
   - meeting → `notes/meetings/${year}/${month}/YYYY-MM-DD-<slug>.md`
   - daily → `notes/daily/${year}/YYYY-MM-DD.md`
   - research → `notes/research/${year}/${month}/YYYY-MM-DD-<slug>.md`
   - project → `notes/projects/<slug>/BRIEF.md` (create folder if missing)
4) **Load template** file based on type:
   - meeting: `templates/notes/meeting.md`
   - daily: `templates/notes/daily.md`
   - research: `templates/notes/research.md`
   - project: `templates/notes/project_brief.md`
   If the template file is missing, use the corresponding **FALLBACK TEMPLATE** below.
5) Insert the template into the new file, replacing placeholders:
   - `YYYY-MM-DD`, `HH:MM`, `<Meeting Title>`, `<Topic>`, `<Project Name>`, `<slug>`, owners/attendees.
6) Update indexes:
   - daily → append to `notes/daily/${year}/README.md`
   - meetings → append under `${month}` in `notes/meetings/${year}/README.md`
   - research → append under `${month}` in `notes/research/${year}/README.md`
   - project → ensure `notes/projects/README.md` has an entry for `<project-slug>`
7) If `${autoTasks}` == "yes": convert checkboxes under **Actions** to Taskcards using the Task template (`templates/tasks/task.md`); create files under `tasks/YYYY/MM/…`; link both ways; update `tasks/INDEX.md`. Otherwise, recommend `/task-sync`.
8) Minimal diffs; valid YAML; on failure, STOP with the exact path and reason.

---

## FALLBACK TEMPLATES (used only if the file in /templates is missing)

### FALLBACK — daily.md
```md
---
title: "Daily — YYYY-MM-DD"
type: "daily"
date: "YYYY-MM-DD"
tags: ["daily"]
status: "captured" # captured|reviewed
people: []
---
## Top 3 Outcomes
- [ ] …
## Highlights / Log
- HH:MM — …
## Actions
- [ ] OWNER — action (due: YYYY-MM-DD) → (link to tasks/YYYY/MM/T-YYYY-MM-DD-<slug>.md)
## Decisions
- D1 — …
## Links & References
- …
```

### FALLBACK - meeting.md
```md
---
title: "<Meeting Title>"
type: "meeting"
date: "YYYY-MM-DD"
time: "HH:MM ET"
attendees: ["Name (Org)"]
owner: "Name"
tags: ["meeting","<team|project>"]
status: "draft" # draft|final
privacy: "internal" # internal|external
related: []
---
## Agenda
- …
## Notes
- Speaker — point…
## Actions
- [ ] OWNER — action (due: YYYY-MM-DD) → (link to tasks/YYYY/MM/T-YYYY-MM-DD-<slug>.md)
## Decisions
- D1 — …
## Attachments
- …
## Distribution
- …
```

### FALLBACK - research.md
```md
---
title: "<Topic> — Research Note"
type: "research"
date: "YYYY-MM-DD"
tags: ["research","<topic>"]
status: "captured" # captured|synthesized
sources: []
---
## Key Questions
- …
## Findings
- Fact — [source](url or path)
## Evidence & Quotes
> Verbatim excerpt … (source)
## Synthesis / Takeaways
- …
## Next Actions
- [ ] …
```

### FALLBACK - project_brief.md
```md
---
title: "<Project Name> Brief"
type: "project"
date: "YYYY-MM-DD"
owners: ["Name"]
status: "draft" # draft|active|paused|done
tags: ["project","<domain>"]
related: []
---
## Context
…
## Goals / Non-Goals
- Goals: …
- Non-Goals: …
## Milestones & Timeline
- M1 — date — outcome
## Risks & Mitigations
- …
## Architecture / Interfaces
- …
## Dependencies
- …
## Success Metrics
- …
## Open Questions
- …
```
