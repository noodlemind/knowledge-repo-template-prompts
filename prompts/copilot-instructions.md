# Copilot — Knowledge Repo Instructions (Daily, Meetings, Projects, ADRs, Research, Tasks)

## Behavior
- Show a short **PLAN** (3–8 bullets) before large edits; ask for approval first.
- If uncertainty >20% or inputs are missing, ask ≤2 targeted questions; **do not guess** dates, attendees, or citations.
- Make **surgical diffs**; never discard raw content. Quotes must be verbatim and attributed.

## Metadata & Files
- Every Markdown file begins with **YAML frontmatter** (first block between `---` lines).
- Timezone: **America/New_York**; use ISO `YYYY-MM-DD` in names and frontmatter.
- Respect privacy; redact PII on request.

## Templates (source of truth)
- Note templates live in `templates/notes/`:
  - `daily.md`, `meeting.md`, `research.md`, `project_brief.md`, `adr.md`
- Task template lives in `templates/tasks/task.md`.
- When creating content, **load the corresponding template file** and fill placeholders.  
  If a template file is missing, use the fallback embedded in the prompt (see `/note-auto`, `/task-sync`).

## Tasks — First‑class (no GitHub Issues here)
- Action items are **Taskcards** under `tasks/YYYY/MM/T-YYYY-MM-DD-<slug>.md` (see template).
- Notes link to their Taskcards; Taskcards link back via `source`.
- Maintain `tasks/INDEX.md` (open/in‑progress/blocked/done) and `tasks/done.md` (archive).

## DoR / DoD
**DoR (before creating/starting):**
- Type chosen (daily|meeting|project|adr|research|task). Title & date set.
- One artifact present (agenda/transcript/link) or explicit note why unavailable.
- Deduplicate and cross‑link related notes/ADRs/tasks.

**DoD (before finalizing):**
- Required sections filled; **actions materialized as Taskcards** and linked; decisions recorded (ADRs if architectural).
- Citations resolved; indexes updated (daily/meetings/tasks).

## Auto‑Router for Unstructured Capture
- If content is pasted without a prompt:
  1) Infer type (meeting/daily/research/project) via heuristics (attendees/time/agenda => meeting; outcomes/log/today => daily; citations/findings => research; goals/milestones/owners => project).
  2) Ask **one** clarifying question only if ambiguous.
  3) Create the file at the correct path using the template from `templates/notes/…`; update indexes.
  4) If checkboxes exist, recommend `/task-sync` or auto‑create Taskcards if requested.

## Chat usage
- Prefer **#selection** or **#file** to edit a single note/task; expand context only if needed.
