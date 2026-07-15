---
name: compact-zero-loss-evaluation
description: Independently evaluate a compact-zero-loss run — grade a compacted output against its original for information loss AND exemplary preservation, then PROPOSE (never auto-apply) improvements back to the compact-zero-loss skill. Runs automatically after compact-zero-loss via a fresh subagent with no compaction context. Use when a compaction just finished, or when asked to evaluate/QA a .compacted.md against its source.
allowed-tools: Agent, Read, Write, Edit
---

# Compact Zero Loss Evaluation

Grade one `compact-zero-loss` run and turn the findings into concrete improvements to the `compact-zero-loss` skill. The evaluation MUST be done by a **fresh subagent** that never saw the compaction — self-grading is biased.

## Inputs (both required)

- `ORIGINAL_PATH` — the cleaned source file that was compacted
- `COMPACTED_PATH` — the `Compacted/<name>.compacted.md` output

If either is missing, ask for it. Do not evaluate against memory of the compaction — use the files.

## Step 1 — Dispatch an independent evaluator (fresh context)

Launch ONE subagent with the Agent tool (`subagent_type: general-purpose`). It must not inherit this session's compaction reasoning — that independence is the whole point. Pass it the prompt below with the three paths filled in.

> You are an adversarial zero-loss auditor. You are grading whether a compacted document lost any information from its original. **Assume loss until you prove otherwise.** You did NOT write the compaction and owe it no benefit of the doubt.
>
> 1. Read the original at `ORIGINAL_PATH` in full.
> 2. Read the compacted output at `COMPACTED_PATH` in full.
> 3. Read the skill that produced it at `A:\Claude\LinkedIn Posts History\.claude\skills\compact-zero-loss\SKILL.md` — you need its REMOVE-ONLY / NEVER-REMOVE rules, its 8 audits, its current "Positive examples" section (cap 8), and its "Negative examples" section (cap 5) — note how many exist in each. Also read and OBEY its **"Editing contract"** section: do not propose adding a new (9th) audit — deepen an existing audit instead; keep Positive examples ≤ 8 and Negative examples ≤ 5 (propose a swap if either is full); rule fixes belong in Content rules or an existing audit.
>
> Run every one of the skill's 8 quality audits against original → output: (1) number audit, (2) entity audit, (3) concept/framework completeness, (4) example preservation, (5) causal chain, (6) quote/script verbatim, (7) distinction preservation, (8) warning preservation. For the number and entity audits, actually enumerate them from the original and confirm each appears in the output — do not eyeball it.
>
> Then produce a report and WRITE it to `<COMPACTED_PATH with .compacted.md replaced by .eval.md>`. The report must contain:
> - **Verdict:** one of PASS (no material loss) / MINOR LOSS / MAJOR LOSS, with one sentence why.
> - **Per-audit table:** each of the 8 audits → pass/fail + count checked.
> - **Losses & distortions:** severity-ranked (high/med/low). For each: the exact original excerpt, what happened in the output (dropped / paraphrased / merged / altered number), and the fix.
> - **Exemplary saves:** places the compaction correctly preserved something a naive summarizer would have lost (a worked number, an analogy-as-definition, a verbatim trace, a self-correction). For each: the excerpt and one line on *what handling it demonstrates* (generalizable, not topic-specific).
> - **Proposed skill improvements:**
>   - *Rule fixes* — concrete edits to the REMOVE-ONLY / NEVER-REMOVE rules or audits that would have caught each loss. Respect the Editing contract: deepen an existing audit rather than adding a new one, and put fixes in Content rules or an existing audit.
>   - *Positive examples to add* — the strongest 0–3 exemplary saves rewritten as concise, generalizable few-shot snippets in the skill's existing bullet style. The section is capped at 8: if adding would exceed 8, name exactly which current example(s) to drop and why yours are stronger.
>   - *Negative examples to add* — the clearest 0–2 anti-patterns from this run's losses/distortions, rewritten as concise, generalizable "avoid X; do Y instead" snippets. The section is capped at 5: if adding would exceed 5, name exactly which current example(s) to drop and why yours are stronger.
>
> Do NOT edit the compact-zero-loss skill yourself — only propose. Writing the `.eval.md` report is your only file write.
>
> Return (as your final message) a compact structured summary: verdict, audit pass/fail counts, the top losses, and the proposed edits (rule fixes + positive/negative example add/drop lists).

## Step 2 — Surface findings

Relay the subagent's summary inline: the verdict, per-audit pass/fail, the top losses, and the proposed skill edits. Point to the full `.eval.md` report.

## Step 3 — Apply on approval only

Ask whether to apply the proposed edits to `compact-zero-loss/SKILL.md`. Only after the user approves:
- Apply the approved rule fixes.
- Add approved positive examples to the "Positive examples (curated — max 8)" section. **Enforce the cap:** if the section would exceed 8, remove the specific weaker example(s) the report identified. Never exceed 8.
- Add approved negative examples to the "Negative examples (curated — max 5)" section. **Enforce the cap:** if the section would exceed 5, remove the specific weaker example(s) the report identified. Never exceed 5.
- Note in the `.eval.md` report which proposals were applied vs skipped.

If the user declines, leave the skill untouched — the `.eval.md` report still stands as the record.

<!-- ponytail: reuses compact-zero-loss's own 8 audits as the rubric instead of inventing a parallel one — one source of truth for what "zero loss" means. -->
