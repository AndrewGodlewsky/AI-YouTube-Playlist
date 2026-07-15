# Zero-Loss Compaction Evaluation

**Original:** `New Skills! v1.1 brings wayfinder, research, implement, to-spec, to-tickets.txt` (175 lines)
**Compacted:** `Compacted/New Skills! v1.1 brings wayfinder, research, implement, to-spec, to-tickets.compacted.md`
**Evaluator stance:** adversarial zero-loss audit (loss assumed until disproven)

---

## Verdict: MINOR LOSS (borderline PASS)

Every number, entity, concept, example, quote/script, distinction, and warning survived; the only losses are two low-severity register/hedge drops (a narrator intensifier and one self-contradicting summary line), neither of which changes any fact a reader could reconstruct.

---

## Per-audit results

| # | Audit | Result | Checked |
|---|-------|--------|---------|
| 1 | Number audit | PASS | 10 figures enumerated, all present |
| 2 | Entity audit | PASS | 26 proper nouns enumerated, all present |
| 3 | Concept/framework completeness | PASS | 7 frameworks, all component-complete |
| 4 | Example preservation | PASS (1 low-sev hedge dropped) | 5 examples |
| 5 | Causal chain | PASS | ~6 because/reason links |
| 6 | Quote/script verbatim | PASS (1 low-sev intensifier dropped) | 5 verbatim blocks |
| 7 | Distinction preservation | PASS | 8 distinctions |
| 8 | Warning preservation | PASS | 5 warnings/instructions |

### Audit 1 — Numbers (enumerated from original → confirmed in output)
- `1.1` (version) — title + metadata ✓
- `2` in "2PRD" — ✓
- `~10 lines` (code-review add, L94) — output L109 ✓
- `160k stars` (L171) — output L161 ✓
- `7 million downloads` (L172) — output L161 ✓
- `August` (L167) — output L160 ✓
- `couple of weeks` / `~2 weeks` (L93) — output L109, L166 ✓
- `two axes` (L75) — ✓
- `version one` / v1 (L73) — output L89 ✓
- `two skills` renamed / `two main flow skills` (L4, L10) — output L13, L30 ✓

### Audit 2 — Entities (enumerated → confirmed)
Matt Pocock [inferred, flagged] ✓ · skills repo v1.1 ✓ · skills.sh ✓ · npx skills ✓ · 2PRD/to-spec ✓ · to-issues/to-tickets ✓ · grill me ✓ · grill with docs ✓ · grilling (reference skill) ✓ · Fable ✓ · implement skill ✓ · code review skill ✓ · Martin Fowler ✓ · *Refactoring* ✓ · Wayfinder ✓ · Sandcastle repo ✓ · AI SDK/AISDK ✓ · GitHub ✓ · Linear ✓ · research skill ✓ · prototype skill ✓ · TDD skill ✓ · Discord ✓ · AI coding crash course ✓ · release notes ✓ · agents.md / coding standards.md (file refs) ✓. No phantom entities injected; the one outside-knowledge resolution (Matt Pocock) carries `[flag: attribution inferred]`.

### Audit 3 — Concepts (component counts match)
Two-axis code review (standards + spec) ✓ · Fowler smells — all 10 named including recovered `message chains` and `middleman` ✓ · SDLC flow (5 steps) ✓ · Wayfinder maps = GitHub issues w/ blocking sub-issues ✓ · ticket types (research/grilling/prototype/tasks — all 4) ✓ · facts-vs-decisions ✓ · red-green with refactor split out ✓.

---

## Losses & distortions (severity-ranked)

**LOW — 1. Narrator intensifier dropped during first→third-person restructure**
- Original (L7): *"Let's actually frickin' merge this thing."*
- Output (L28): *"…the PR is literally ready to merge, so **he merges it**…"* — the emphatic "frickin'" is gone; the verb was rewritten so the intensifier had nowhere to land.
- What happened: intensifier elided (register loss). Comparable to the skill's own negative example #2 ("freezing my ass off" → "freezing") but here triggered by first→third-person narration rewrite rather than an ellipsis trim.
- Fix: keep the intensifier when restructuring — e.g. "…so he just **frickin' merges it**," or retain as a short quoted fragment.

**LOW — 2. Self-contradicting summary line silently deleted**
- Original (L117): after labeling the sub-issues research/research/research/grilling, the narrator adds *"I think these are all grillers."*
- Output (L122): lists "research; another research; another research; another a grilling task" but drops the contradictory *"I think these are all grillers"* hedge entirely.
- What happened: a self-contradicting fragment dropped rather than kept-and-flagged. The skill's Content rules explicitly say never to silently delete a self-contradicting fragment ("No one came." before "a thousand people waiting").
- Fix: keep it with a flag, e.g. *"(he then says 'I think these are all grillers' — contradicts the per-ticket labels above) `[flag: attribution inferred]`."*

**LOW — 3. Minor aside trim**
- Original (L3): *"…deserves its own video, **but I'll try and squeeze it in here.**"*
- Output (L13): keeps "deserves its own video" but drops "I'll try and squeeze it in here." Borderline self-referential navigation (legitimately removable), noted only for completeness. No fix required.

No high- or medium-severity losses found. Numbers, entities, all verbatim scripts (implement, research, Wayfinder, grilling lines, TDD ordering, standards/spec questions), and every distinction survived intact.

---

## Exemplary saves (preservation a naive summarizer would have lost)

1. **List member recovered from a later illustrative sentence.** The Fowler smell **"middleman"** never appears in the main enumerated list (L88) — it surfaces only inside a downstream example utterance, *"I found a middleman situation, I need to fix that"* (L92). The output added it to the smell list as `middleman [from "I found a middleman situation"]`. *Demonstrates: an enumeration can be completed by a member that only appears embedded in a later example clause — mine the examples for missing set members, don't trust the headline list.*

2. **Misspoken list item corrected in place, not silently fixed or dropped.** *"message change"* (L88) → `message chains [correction: transcribed "message change"]`. *Demonstrates: recover the intended term inside a list while leaving an audit trail.*

3. **Never-spoken identity resolved but flagged, not asserted.** The narrator is never named; the output infers "Matt Pocock" from the `npx skills add mattpocock` command and marks it `[flag: attribution inferred]` in metadata and roster rather than stating it as spoken fact. *Demonstrates: resolve identity from in-text artifacts (a command, a URL) without laundering the inference into a claim the source made.*

4. **Idiosyncratic coinage kept verbatim.** *"point your **clanker** at my repo"* (L154) preserved as-is in quotes rather than normalized to "AI agent." *Demonstrates: a speaker's coined slang is register and quotable material — never smooth it to a generic synonym.*

5. **Inline aside split out of a verbatim script block.** In the implement-skill quote, the narrator's interjection *"That's a nice one"* (L63) was lifted out of the `[script:]` block and kept separately (L84), leaving the script clean AND retaining the aside. *Demonstrates: keep verbatim blocks pure while still preserving interruptions as adjacent prose.*

---

## Proposed skill improvements (PROPOSE ONLY — not applied)

### Rule fixes (deepen existing audits / Content rules — no new audit)

- **Audit 6 (quote/script) or the Content-rules verbatim bullet — add first→third-person restructure clause.** Current text covers ellipsis trims and narrated first-person intensifiers, but not the case where the intensifier is lost because the verb it modified was rewritten. Proposed addition: *"When restructuring a first-person line into third-person narration, the intensifier must survive the rewrite ('Let's actually frickin' merge this' → 'he frickin' merges it', not 'he merges it'); a dropped verb is not a licence to drop its intensifier."* Would have caught Loss 1.
- **Content rules — self-contradiction bullet — extend to summary-vs-enumeration mismatch.** Current example is two adjacent contradictory statements. Add: *"This includes a summary/closing line that contradicts the list it caps ('…research, research, grilling' followed by 'I think these are all grillers') — keep the summary and flag the mismatch, don't drop it to make the list tidy."* Would have caught Loss 2.

### Positive examples to add (section is FULL at 8 — proposing 1 add + 1 drop)

- **ADD (proposed #):** *"**List member hiding in a later example sentence → recover it into the set.** When a speaker enumerates a list (Fowler smells: mysterious name, duplicated code…) but one member appears only inside a downstream illustrative clause ('I found a middleman situation'), fold it back into the list and cite the source — `middleman [from "I found a middleman situation"]`. Don't trust the headline enumeration as complete."*
- **DROP:** current Positive #4 (corrupted diarization / phantom speakers). Rationale: it is the most niche of the eight (requires multi-transcript label bleed, rare in single-narrator source material this project mostly processes) AND its guidance is already fully carried by the Content-rules "Multiple speakers" bullet, making it partly redundant as a few-shot. The proposed replacement covers a common enumeration-completeness pattern not represented anywhere in the current eight.

### Negative examples to add (section is FULL at 5 — proposing 0 new)

The two anti-patterns this run surfaced (intensifier drop on restructure; deleted self-contradicting summary) are already substantially covered by current Negative #2 (intensifier/profanity elision) and the Content-rules self-contradiction bullet respectively. Adding either would duplicate existing guidance rather than displace a weaker entry, so no swap is justified. The rule-fix deepenings above are the higher-leverage change.
