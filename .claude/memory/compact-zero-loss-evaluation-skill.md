---
name: compact-zero-loss-evaluation-skill
description: The compact-zero-loss-evaluation skill — independent QA of a compaction that feeds improvements back into the compactor
metadata:
  node_type: memory
  type: project
---

`.claude/skills/compact-zero-loss-evaluation/SKILL.md` grades one [[compact-zero-loss-skill]] run and turns findings into proposed skill improvements. It auto-runs as compact-zero-loss's Step 6.

**Design decisions** (from a grilling session):
- **Fresh subagent, not self-grading** — the eval dispatches a `general-purpose` subagent with no compaction context, given ORIGINAL_PATH + COMPACTED_PATH + the compactor's SKILL.md path. Independence is the point; the compactor grading itself is biased.
- **Rubric = the compactor's own 8 audits** — one source of truth for "zero loss," no parallel rubric.
- **Finds losses AND exemplary saves** — good handling is captured as generalizable few-shot examples and fed back into the skill.
- **Propose, never auto-apply** — subagent only writes `Compacted/<name>.eval.md` and proposes; the main agent edits `compact-zero-loss/SKILL.md` only on user approval.
- **Positive examples capped at 8** — adding one when full requires dropping a weaker one (net-zero growth); prevents prompt-dilution bloat.

**How to apply:** runs automatically after a compaction; can also be invoked manually with both paths to QA an existing `.compacted.md`.
