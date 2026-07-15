# Zero-Loss Compaction Eval — "Your Roadmap Is Why You're Losing to AI-Native Teams"

**Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Your Roadmap Is Why You're Losing to AI-Native Teams..txt` (247 lines)
**Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\Your Roadmap Is Why You're Losing to AI-Native Teams..compacted.md` (226 lines)
**Skill:** `compact-zero-loss` v (8 audits, Positive examples 8/8, Negative examples 5/5)

---

## Verdict: PASS (no material loss)

Every number, named entity, commandment script, example, causal link, distinction, and warning in the source survives into the output verbatim or faithfully reconstructed; the only additions are outside-knowledge inferences ("Nate B. Jones," "GPT-5.6 Ultra-class") that are explicitly hedged and `[flag: attribution inferred]`-marked per the skill's own rules, so they are compliant, not distortions.

---

## Per-audit results

| # | Audit | Result | Count checked |
|---|-------|--------|---------------|
| 1 | Number audit | PASS | ~22 distinct numeric facts (15, 2010s, 24/48, 40,000×2, six, two questions, zero $, 10yr, commandments 1-8/11-14, two days, one hour, a year, 57 drafts/six-page, 1-person billion, quarterly, Monday) — all present both directions; no invented figures |
| 2 | Entity audit | PASS | 9 proper nouns (Nate, Anthropic, OpenAI, Silicon Valley/"the valley", Amazon, 5.6 Ultra, Fable 5, Ringer, Substack) — all in body AND roster; no phantom entity added unflagged |
| 3 | Concept/framework completeness | PASS | 8 frameworks (15 commandments, operator's new job, digital-photography analogy, 3 clusters, documentation-as-code, 2 failure modes, 2 questions, 1 shared intention) — all with body detail, not metadata-only tokens |
| 4 | Example preservation | PASS | 6 examples (digital photography, PM-who-launched-too-late, designed fallback experiences, Amazon writing culture, 1-person billion-$ co., Anthropic/OpenAI culture) — all kept full context→point |
| 5 | Causal chain | PASS | Key "because" links preserved (humans = rate limit; scarce eng capacity stretched bets; cheap execution raises premium; building-together catches mistakes) |
| 6 | Quote/script verbatim | PASS | 12 commandment scripts + tooling quote + AI-slop quote + "troglodytes"/"57 drafts"/"like water over stone"/"You do not build alone" — verbatim; corrections marked, not silent |
| 7 | Distinction preservation | PASS | Trust/Taste-human vs repeatable-to-code; Eng "does it work" vs Product "should it exist"; "removes judgment" vs "removes staying-out-of-code"; cheap output ≠ wanted thing; partial vs system adoption |
| 8 | Warning preservation | PASS | "Thou shalt not slow down engineering"; both failure modes; "no reason to moan or complain"; "teams using AI to slip by"; "do it all at once or it will fail"; AI-slop risk |

**8 / 8 audits pass.**

---

## Losses & distortions (severity-ranked)

No high or medium-severity losses found. Low-severity notes only:

- **[LOW — added inference, compliant] "Nate B. Jones" / "GPT-5.6 Ultra-class."** Original never states either. Output line 4/210 supplies "likely Nate B. Jones" and line 214 supplies "GPT-5.6 Ultra." **What happened:** outside-world identity added, but hedged ("likely," "context implies") and `[flag: attribution inferred]`, and the literal source form ("questions about Nate," "5.6 Ultra") is preserved in the body. **Fix:** none required — this is exactly the rule-compliant handling (resolve with a flag, keep the hedge, don't assert via `[correction:]`). Flagged here only for auditor completeness.
- **[LOW — emphasis trimmed] "And I'm not kidding" (line 89).** Dropped. **What happened:** pure emotional amplifier following the "before the roadmap meeting found a free hour" claim; the factual claim itself is fully preserved (line 110). **Fix:** none — removable under REMOVE-ONLY rule 7.
- **[LOW — sign-off trimmed] "I hope you had fun. I hope you're excited for it." (lines 245-246).** Dropped. **What happened:** sign-off/amplifier with zero factual content. **Fix:** none — removable under REMOVE-ONLY rule 3/7.

---

## Exemplary saves

- **"AI slot" → `AI slop [correction: transcribed "AI slot"]` (twice).** Kept the mis-transcribed homophone as heard and marked the intended word inline, rather than silently fixing or dropping. *Demonstrates:* homophone/mishearing recoverable from the utterance gets `[correction:]`, applied consistently to every occurrence.
- **"troglodietes" → `troglodytes [correction: transcribed "troglodietes"]`.** Same discipline on a garbled common noun inside reconstructed speech, not just proper nouns. *Demonstrates:* lexical-fix marking generalizes beyond named entities.
- **Claimed-count vs. enumerated-count gap surfaced, not backfilled.** Source insists on "15 commandments" but only 12 are numbered (1-8, 11-14) plus an unnumbered "teaching commandment"; 9/10/15 never appear. The Compaction-notes block states the exact set present, the gap, and refuses to invent the missing three. *Demonstrates:* when a source asserts a total it never fully enumerates, keep the claimed total, list precisely what's present, note the shortfall, and never fabricate items to hit the promised count.
- **"I get so many questions about Nate" preserved + flagged as garbled self-reference.** The odd opening line is kept literally with `[flag: attribution inferred]` reading it as a probable name-insertion, rather than deleted as noise or laundered into fact. *Demonstrates:* an implausible/garbled fragment is resolved to the likeliest reading AND flagged, never silently dropped.
- **Two nearby vacation-photo counts kept distinct.** "24 pictures... or 48 pictures" both preserved (line 65) instead of collapsed to one figure. *Demonstrates:* two close numbers offered as alternatives stay separate.
- **Tooling line kept as a verbatim `[script:]` block.** "With tools like 5.6 Ultra, with tools like Fable 5, with a multi-agent system like Ringer... before two days from now" preserved as an indented quote with all three product names and the interval intact. *Demonstrates:* an offhand product-and-number list is reusable material, quoted whole, not generalized to "modern AI tools."

---

## Proposed skill improvements (PROPOSALS ONLY — not applied)

### Rule fixes (deepen an existing audit; per Editing contract)

- **Deepen Audit 3 (Concept completeness).** Add a clause covering the "asserted total vs. enumerated instances" case this run exercised well, so the behavior is codified rather than incidental. Suggested addition to the Audit 3 text:
  > When a source repeatedly asserts a fixed total ("15 commandments," "five laws") but only enumerates fewer, keep the claimed total, list exactly the members actually present, state the shortfall in Compaction notes, and NEVER fabricate the missing members to reach the promised count. This extends the "N−1 of N self-flagged gap" rule to the case where the SOURCE never acknowledges the gap and the compactor detects it by counting.

  This is the correct home under the Editing contract (deepen an existing audit, no 9th audit). It catches nothing that was lost here but hardens the skill against a future run that would silently invent commandments 9/10/15.

- No REMOVE-ONLY / NEVER-REMOVE changes needed — no removable-vs-keep misjudgment occurred in this run.

### Positive examples to add (cap 8 — currently 8/8, so an add requires a drop)

- **ADD (proposed):** *Asserted total > enumerated members → keep the total, list what's present, note the gap, never backfill.* — "Source says '15 commandments' but only 12 are numbered (+1 unnumbered); state the exact set, flag the shortfall, invent nothing." Strong because it is a common, high-damage transcript failure (fabricating to hit a promised count) and is not currently shown by any positive example.
  - **DROP to make room:** Positive example **#3** (self-contradicting "£20 billion / 19.8 billion dollars" — keep both + flag). Rationale: #3's "keep both nearby figures" lesson substantially overlaps with #7 ("two nearby numbers → keep both distinct"), which teaches the same conflation-avoidance more crisply; the proposed count-gap example covers a genuinely distinct failure (fabrication-to-total) that no current example addresses.
  - If the maintainer judges #3 distinct enough to keep, this add can instead be routed entirely into the Audit 3 deepening above and skipped as a positive example (net-zero, cap respected).

### Negative examples to add (cap 5 — currently 5/5)

- **None.** The output produced no clean anti-pattern worth encoding. The only candidate — adding "Nate B. Jones"/"GPT-5.6 Ultra" from outside knowledge — was correctly hedged and flagged, so it is an example of the rule working, not a violation. No drop proposed; keep all 5 current negatives.

---

## Summary

Faithful, audit-clean compaction. 8/8 audits pass, no material loss. Standout handling: consistent `[correction:]` on mis-transcribed words, and a disciplined refusal to backfill the missing commandments 9/10/15. Sole forward-looking improvement is deepening Audit 3 (and optionally adding one positive example, dropping #3) to codify the "asserted-total vs. enumerated" pattern.
