# Zero-Loss Audit — "How AI Will Change Software Engineering — Martin Fowler"

**Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\How AI will change software engineering – with Martin Fowler.txt` (1,125 lines, 118,550 bytes)
**Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\How AI will change software engineering – with Martin Fowler.compacted.md` (443 lines, 82,349 bytes; ratio ≈ 0.69)

---

## Verdict: **MINOR LOSS**

The compaction is unusually faithful — numbers, worked examples, anecdotes, verbatim quotes, and self-contradictions are preserved with flags — but it fully drops one named entity plus its self-correction ("Visual Studio — it wasn't even Visual Studio, it was JetBrains") and omits one body-mentioned entity (Facebook) from both entity rosters. No conceptual or causal content was lost.

---

## Per-audit table

| # | Audit | Result | Checked | Notes |
|---|-------|--------|---------|-------|
| 1 | Number audit | **PASS** | ~60 figures enumerated both directions | One low: host's restatement "25 years ago or 26 years ago" for the *Refactoring* book (line 660) dropped; 1999 anchor retained. No invented numbers. |
| 2 | Entity audit | **FAIL** | ~90 proper nouns enumerated | "Visual Studio" (line 347) dropped entirely; "Facebook" (line 751) present in body but absent from both the Metadata roster and the Named-entities roster. |
| 3 | Concept/framework completeness | **PASS** | ~20 concepts | Radar rings, Agile 4 values / 12 principles, DSL internal/external, refactoring mechanics all component-complete. |
| 4 | Example preservation | **PASS** | ~18 examples/anecdotes | One low: Fowler's aside "vibe coding, as a consulting company, so many problems to fix" (line 399) dropped. |
| 5 | Causal chain | **PASS** | — | learning-loop, tolerances, cloud-solved-architecture, zero-interest-rate causality all intact. |
| 6 | Quote/script verbatim | **PASS (1 defect)** | — | Verbatim discipline strong; the dropped Visual Studio line is also a lost self-correction (overlaps audit 2). |
| 7 | Distinction preservation | **PASS** | — | abstraction-jump vs determinism-jump, greenfield vs brownfield, smaller-more-frequent vs more-per-slice, banks vs retailers/airlines all kept. |
| 8 | Warning preservation | **PASS** | — | "skate too close to the edge," "don't trust but verify," "cookbook answer → trouble," "gullible and likely to lie" all kept. |

---

## Losses & distortions (severity-ranked)

### MEDIUM — Named entity + self-correction dropped: "Visual Studio"
- **Original (lines 346–347):** "And we actually in IDEs, we actually have functionality… This was probably 20 years ago when Visual Studio uh it wasn't even Visual Studio, it was JetBrains who came out with an extension called ReSharper…"
- **Output (line 135):** "IDEs have had rename-class refactoring for ~20 years (JetBrains' **ReSharper** extension…)."
- **What happened:** The entity "Visual Studio" is dropped, and with it the speaker's explicit self-correction ("it wasn't even Visual Studio, it was JetBrains"). Self-corrections are on the skill's NEVER-REMOVE list, and every proper noun must survive the entity audit. Two audit categories miss the same clause.
- **Fix:** Restore both the entity and the retraction, e.g. "…people had assumed the first mover was **Visual Studio** — self-correction: 'it wasn't even Visual Studio, it was **JetBrains**' — with the **ReSharper** extension."

### MEDIUM — Roster drift: "Facebook" in body, missing from both rosters
- **Original (lines 751–752):** host's generational analogy — Facebook "super cool" when "all scholar students," then "super uncool" once parents/grandparents joined.
- **Output:** body line 246 preserves the analogy ("**Facebook** was 'super cool'…"), but "Facebook" appears in **neither** the Metadata `Named entities` line nor the `Named entities` roster (Companies/organizations).
- **What happened:** Exact match for the skill's Negative example #1 (entity roster drifting from the body). A proper noun powering an analogy still belongs in the roster.
- **Fix:** Add "Facebook — generational adoption analogy (cool when college-only, uncool once parents/grandparents joined)" to the Companies/organizations roster and to the Metadata entity line.

### LOW — Host duration restatement dropped
- **Original (line 660):** "So you published this book 25 years ago or 26 years ago…"
- **Output:** anchored to "1999" only.
- **Fix:** The number audit says to sweep host self-characterizing durations; append "(host: '25 or 26 years ago')" or accept 1999 as sufficient anchor. Marginal.

### LOW — Fowler's consulting aside dropped
- **Original (line 399):** "The other thing I've done occasionally with vibe coding is that, oh, vibe coding, as a consulting company, so many problems to fix."
- **Output:** absent from Section 8.
- **Fix:** Keep the aside — it encodes a claim (vibe-coded messes become billable consulting cleanup), i.e. Negative example #5 territory.

### LOW — Sponsor-bridge factual reinforcement dropped
- **Original (line 237):** "That transition wasn't just about changing the language we use they required entirely new tool chains."
- **Output:** Statsig Compaction-notes (line 378) omit the "new tool chains" reinforcement of Fowler's assembly→high-level point.
- **Fix:** Promotional framing, but the embedded claim ("the assembly→high-level shift required entirely new tool chains") is a keepable fact under the sponsor-quarantine rule. Marginal.

---

## Exemplary saves (a naive summarizer would have lost these)

1. **Self-contradicting volume count kept + flagged** (output line 344): "five-volume biography" then "four volumes so far and he still hasn't finished a fifth," preserved verbatim with `[flag: attribution inferred]` and a note. *Demonstrates: preserve a self-contradicting figure verbatim and flag the discrepancy rather than harmonizing to one number.*
2. **Two-numbers-that-don't-quite-reconcile both kept** (output line 343): Robert Moses "40 years, from about 1923 to 1960." *Demonstrates: keep a round claim and its precise date-range side by side even when they don't perfectly add up.*
3. **Idiosyncratic/charged epithet preserved verbatim** (output line 324): "We have Looney driving the bus in the United States" with `[speaker's wording, kept verbatim]`. *Demonstrates: reproduce a speaker's loaded or nonstandard wording exactly instead of sanitizing or omitting it.*
4. **Two coined metaphors attributed to their true originators** (output line 133): "the genie" → Kent Beck; "dusty, the anthropomorphic donkey" → Birgitta. *Demonstrates: attribute each metaphor to the person who coined it; never merge or misassign across speakers.*
5. **Corrupted diarization reconstructed and quarantined** (output lines 5, 384): bogus "Aaron Ross Powell / Aaron Powell" labels declared non-speakers and mapped to the host with `[flag: attribution inferred]`. *Demonstrates: rebuild the real speaker set and list phantom labels as non-speakers rather than propagating fake participants.*
6. **Worked numbers kept whole inside a story** (output line 135): James Lewis's rename-class run — "an hour and a half," "10% of his monthly allocation of tokens," vs ReSharper "~$200 per year," ~20-year-old tooling. *Demonstrates: keep every number in an anecdote (cost, duration, quota) as the load-bearing point, not a gist.*

---

## Proposed skill improvements (PROPOSAL ONLY — not applied)

### Rule fixes (respecting the Editing contract — deepen an existing audit / Content rules)

1. **Deepen Audit 2 (entity) to cover self-correction/retraction naming.** Add a clause: *"Sweep entities inside a speaker's self-correction or retraction ('X — well, not X, it was Y'): both X and Y are named entities, and the retraction itself is a NEVER-REMOVE self-correction. Dropping the retracted name loses an entity and a self-correction at once."* This single deepening would have caught the Visual Studio loss (both audit 2 and the quote/self-correction rule).
2. **Deepen Audit 2 (entity) roster cross-check to name the analogy-power case explicitly.** The audit already says to sweep names inside asides/analogies; append *"…including a proper noun whose only job is to power a generational/temporal analogy (e.g. a platform used to illustrate a 'cool-then-uncool' wave) — it still earns a roster entry."* Targets the Facebook omission.

### Positive examples to add — **0 (no swap)**
The section is full at 8. This run's exemplary saves (self-contradicting figure, two-nearby-numbers, corrupted diarization, worked-number-in-story) are each already represented by current positives #3, #7, #4, and #6. The one arguably novel candidate — "preserve an idiosyncratic/charged epithet verbatim with `[speaker's wording]`" (the Looney save) — overlaps the profanity/register discipline already in Negative #2 and Content rules, and is not strong enough to justify dropping any current positive. Recommend no change.

### Negative examples to add — **0 (no swap)**
The clearest anti-pattern this run (dropping an entity a speaker self-corrects *away* from) is better handled as the Audit-2 deepening above than as a 6th negative, which keeps the section within its cap of 5. The Facebook miss is already exactly Negative #1 (roster drift from body) — this run validates keeping #1 rather than replacing it. None of the current five is weaker than a new candidate, so recommend no swap.
