# Zero-Loss Evaluation — Building Great Agent Skills: The Missing Manual

- **Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Building Great Agent Skills The Missing Manual.txt` (214 lines, 22,985 bytes)
- **Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\Building Great Agent Skills The Missing Manual.compacted.md` (196 lines, 26,315 bytes)
- **Size ratio:** 1.14× (compacted is *larger* — expected and correct for an already-tight transcript, where structure, tags, an examples table, and an entity roster are added for zero-loss reformatting rather than summarization)
- **Evaluator:** fresh, independent auditor with no compaction context

## Verdict: **PASS** (no material information loss)

Every number, named skill/tool, concept, worked example, distinction, and warning in the source survives into the output, and every figure/entity in the output is grounded in the source. The single defensible finding is a roster-completeness nit ("JavaScript" appears in the body but not in the Named-entities roster) — the fact itself is still fully recoverable from the output, so no reader-facing information is lost.

## Per-audit results

| # | Audit | Result | Checked |
|---|-------|--------|---------|
| 1 | Number audit (both directions) | PASS | "10 minutes," "100 skills/100 descriptions," "three steps," "two bits of reference," "two/three branches," "two steps" (plan mode), "two-word skill," tips #1/#3, checklist 1–4 — all present; no invented figures |
| 2 | Entity audit (both directions) | PASS w/ 1 low nit | 20+ proper nouns enumerated; all present in body. One (JavaScript) missing from the roster. No phantom entities injected |
| 3 | Concept completeness | PASS | 4-part checklist + steps/reference, context pointer, context vs cognitive load, external reference, branches, leading words, vertical slice, per-step legwork, deletion test, 4 pruning failure modes — all carry body detail, not just metadata tokens |
| 4 | Example preservation | PASS | All 7 worked cases preserved AND re-indexed in an Examples table (codebase-design, grill me, 2PRD, domain-modeling, vertical slice, plan mode→grill-with-docs, commit-message no-op) |
| 5 | Causal chain | PASS | Unpredictability cost, why-small-skills, layer-by-layer cause, eager-plan cause all preserved with "because" logic intact |
| 6 | Quote/script preservation | PASS w/ 1 low note | Leading-words definition kept; "same costs" garbled phrase kept verbatim + flagged; "Lightfurt" kept verbatim + real referent flagged. One stylistic note below |
| 7 | Distinction preservation | PASS | user-vs-model, context-load-vs-cognitive-load, horizontal-vs-vertical-slice, steps-vs-reference — both sides kept |
| 8 | Warning preservation | PASS | don't-code-layer-by-layer, don't-repeat-yourself, no massive skills, no-ops, "really nasty… prefer to avoid" (evals) all present |

## Losses & distortions (severity-ranked)

### LOW — `JavaScript` present in body but absent from the Named-entities roster
- **Original (line 8 / compacted body line 29):** "every other 10 minutes there was a **JavaScript** framework being announced."
- **What happened:** "JavaScript framework" is preserved verbatim in the Framework-hell bullet, but "JavaScript" does not appear in the compacted `## Named entities` roster (lines 180–195) nor in the Metadata `Named entities` line (line 9).
- **Why it counts:** The skill's entity audit (#2) and negative example #1 both require cross-checking the roster against *every* passing-mention proper noun — including bare language/technology names. A name in the body but missing from the roster is a defined miss.
- **Impact:** Minimal. The fact is fully recoverable from the body, so a reader loses nothing; this is a roster-consistency gap, not a content loss.
- **Fix:** Add `JavaScript` to the roster (e.g., "JavaScript — named as the archetype of 'framework hell' (a new framework announced every ~10 minutes)").

### LOW (stylistic, not a loss) — lightly-cleaned narration rendered under a `[script:]` tag + blockquote
- **Original (lines 137–139) vs compacted (lines 116–118):** The leading-words definition is presented as an indented `>` blockquote tagged `[script: leading words definition]`, but it drops in-line hedges/connectives ("or Lightfurt, if you like literary theory, I suppose," "And then") — those are relocated (Lightfurt to line 116) or are removable filler.
- **Why noted:** A `[script:]` tag + blockquote signals *verbatim*; this passage is narration that has been (legitimately, per REMOVE-ONLY) cleaned. No information is lost — "Lightfurt" survives just above with a flag — but the verbatim signal is slightly overstated.
- **Impact:** None on recoverability. Judgment call within the rules.
- **Optional fix:** Reserve `[script:]`/blockquote for genuinely verbatim reusable wording; render lightly-cleaned narration as normal prose, or keep the block truly verbatim.

## Exemplary saves (handling worth imitating)

1. **Two similarly-named entities kept distinct instead of conflated.** "**grill me**" skill (the user-invoked `disable model invocation true` example, line 60/187) and "**grill with docs**" skill (the ask-clarifying-questions phase that runs before 2PRD, line 134/188) are preserved as two separate skills with separate roles. *Handling: near-homonym entities in the same doc are disambiguated and each kept with its own role — a naive summarizer merges them.*
2. **Garbled/transcribed technical term kept + real referent flagged.** "Lightfurt" (line 116) is preserved as heard, with the real concept marked `[the German "leitwort" / leading-word concept]` `[flag: attribution inferred]` — not silently corrected, not dropped. *Handling: keep the spoken form, append the outside-world referent via a flag, never launder.*
3. **Self-garbled phrase preserved verbatim and interpreted transparently.** The source's "both have their **same costs**" (line 85) is kept in quotes with a bracketed interpretation and `[flag: attribution inferred]` (line 74) rather than silently rewritten to "own costs." *Handling: preserve a probably-misspoken phrase verbatim and gloss it rather than harmonize.*
4. **Source's own enumeration gap surfaced, not silently renumbered.** The talk says "tip number one" and "tip number three" with no explicit "tip number two"; the compaction flags this transparently (line 95) instead of renumbering to hide it. *Handling: when a source's own ordinal sequence skips a number, note the gap rather than backfill or renumber — an application of concept-audit #3's "keep the count and the acknowledged gap."*

## Proposed skill improvements

Respecting the Editing contract (8 audits fixed; positives capped 8, currently full; negatives capped 5, currently full; fixes go in Content rules or an existing audit).

### Rule fixes (deepen an existing audit)

- **Entity audit (#2) — add bare language/technology names to the sweep.** This run's only miss (JavaScript) is a generic-sounding technology name that reads as "too common to roster." Append to audit #2 a clause such as: *"…and bare programming-language / technology / framework-family names used as archetypes ("a JavaScript framework," "another Python library") — these read as too-generic to roster but are proper nouns and belong in it."* This directly closes the one gap and generalizes.

### Positive examples to add

- **None recommended for insertion (section is full at 8, and the current 8 are stronger or already cover these).** The strongest candidate from this run is the *near-homonym disambiguation* save (grill me vs grill with docs). It is genuinely useful, but I do not recommend displacing any current positive: examples #1 (garbled proper noun), #4 (corrupted diarization / speaker set) and the multi-speaker Content-rule already push in the "keep who/what-is-what distinct" direction, and this run is single-narrator so the case is narrower. If a future run reproduces near-homonym conflation as an actual *mistake*, revisit — it would then be a candidate to swap for the weakest current positive (#3, self-contradicting currency, which is the most topic-specific).

### Negative examples to add

- **None.** The one anti-pattern this run surfaced (roster drift — a body proper noun missing from the roster) is *already* negative example #1 verbatim ("a passing-mention proper noun still belongs in the roster"). Adding another would duplicate it. The proposed audit-#2 deepening is the right home for the fix, not a new negative example.

## Bottom line

A strong, faithful compaction: all 8 audits pass, with four notable exemplary saves and only one low-severity roster nit that the skill's existing negative example #1 already governs. Recommended action is a single small deepening of entity audit #2 to catch bare technology/language names. No positive/negative example swaps warranted.
