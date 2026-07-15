---
name: compact-zero-loss-skill
description: The compact-zero-loss project skill and the design decisions behind it
metadata:
  node_type: memory
  type: project
---

`.claude/skills/compact-zero-loss/SKILL.md` compacts ONE already-cleaned transcript/article into a zero-loss structured markdown doc (every number, quote, example, anecdote preserved), written to `<folder>/Compacted/<name>.compacted.md`. It's raw material for writing LinkedIn posts.

**Why these choices** (from a grilling session with the user):
- Single-file + inline (no folder validation, no parallel background agents) — user works one transcript at a time.
- Assumes input is already cleaned — timestamp/sponsor stripping stays a separate step, see [[transcript-cleaning]].
- Output is trimmed from the original spec: kept metadata + tagged body + Examples/Entities indexes; dropped the sales-oriented Frameworks/KPIs/Scripts appendices.
- The zero-loss guarantee lives in the REMOVE-ONLY / NEVER-REMOVE rules + 8 quality audits — do not weaken those. Illustrative snippets were swapped from sales content to AI/tech.
- Has two curated few-shot banks populated on approval by [[compact-zero-loss-evaluation-skill]]: "Positive examples" (max 8, imitate) and "Negative examples" (max 5, anti-patterns to avoid). Plus a Step 6 that auto-invokes that evaluation after each run by default — skippable per-run with "no eval" / `--no-eval` (explicit skip wins over the default).
- Ends with an **"Editing contract"** section stating the real invariants (keep audit count stable — deepen don't add, since the eval hardcodes "8 audits"; cap examples at 8; rule fixes go in Content rules or an existing audit). The eval skill is wired to obey it. Chosen over a separate `structure.md` (rejected as speculative + drift-prone — the skill's own headers already document its layout).

**How to apply:** point the skill at a cleaned .txt/.md file. Built from the root `compact-zero-loss.md` draft (which can be deleted once no longer needed as reference).

**Batch hardening (2026-07-03):** Ran the skill on all 23 `Seth Godin/*.txt` transcripts via one subagent per file (parallel, single-file each), then 23 independent adversarial evaluators. Result: **0 MAJOR loss, 5 PASS, 18 MINOR loss** (per-file reports in `Seth Godin/Compacted/*.eval.md`). Evals converged on systemic weaknesses; **Tier 1+2 fixes applied** (deepenings only — audit count stayed 8, examples 8/5):
- **Multi-speaker "affirmation collapse"** (the dominant miss): host turns dropped when the guest merely affirms ("that's it"); first-person misattribution even fabricated *"Godin lives in California"* from the host's "I live in California". Fixed in the "Multiple speakers" Content rule + audits #1/#4/#7 host-turn sweeps.
- **Audits #1/#2 made bidirectional** — they only checked source→output survival, so *invented* numbers ("pruned from 90,000+") and *phantom* entities ("Tesla" for a bare "Cybertruck") slipped through ungrounded.
- **Verbatim marking**: ellipsis-elided intensifiers ("great fucking camera" → "great… camera"), narrated first-person intensifiers ("freezing my ass off"), silent grammar/homophone normalization — all now need `[correction:]`. Plus roster-≠-body (audit #4), named-gap (audit #3), self-contradiction-don't-*delete*, flag-at-the-claim.
- **Deferred (Tier 3, NOT applied):** a `[garbled:]` 7th tag, REMOVE-rule #2/#6 tweaks, pronoun-preservation, and all example-bank add/drop swaps. Auditors kept proposing to drop positive #5 (sponsor-quarantine) as "redundant since sponsor reads are pre-stripped" — **rejected**, because 12/23 files still had live sponsor reads (see [[transcript-cleaning]]).
