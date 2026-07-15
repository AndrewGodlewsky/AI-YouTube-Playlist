# Zero-Loss Evaluation — "Where Is the Moat"

**Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Where is the Moat.txt` (446 lines)
**Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\Where is the Moat.compacted.md` (247 lines)
**Evaluator:** independent, no compaction context.

## Verdict

**PASS (no material loss).** Every number, named entity, worked example, article claim, narrator rebuttal, distinction, and warning in the source survives into the output; garbled/uncertain items ("S"→AWS, "Yonita lemma"→Yoneda, "theme chat"→TeamChat, "Tobra tax"→TurboTax) are correctly flagged rather than laundered. The only findings are two low-severity nitpicks, neither of which loses a fact.

## Per-audit results

| # | Audit | Result | Checked |
|---|-------|--------|---------|
| 1 | Number audit (both directions) | PASS | 23 source figures enumerated; all present; no invented/rounded figures in output |
| 2 | Entity audit (both directions) | PASS | 29 proper nouns enumerated; all in body + roster; no phantom entities (AWS flagged inferred) |
| 3 | Concept/framework completeness | PASS | 9 metadata concepts, each with matching body detail; component counts match |
| 4 | Example preservation | PASS | ~28 examples/analogies; all present incl. no-trigger-phrase lists (toy-inventor 4-part, Forza 3-part) |
| 5 | Causal chain | PASS | "squeezed middle," "no moat left," "commitment evaporates," "warm bodies" chains all intact |
| 6 | Quote/script verbatim | PASS (1 nitpick) | Verbatim blocks preserved; profanity/register kept ("ass cheeks," "piece of shit," "goddamn," "150,000 percent") |
| 7 | Distinction preservation | PASS | "entry point vs exit point," "math vs marketing," "tool vs work," "junior tasks vs judgment" all two-sided |
| 8 | Warning preservation | PASS | "never ask an expert's opinion," "worst position is merely competent," "don't discredit the mundane" all kept |

### Number audit detail (source → output)
4,000 Block / half the company ✓; 1,600 Atlassian ✓; 4,000 Salesforce support ✓; 1,000 Snapchat ✓; a third of 1,200 Direct ✓; ~10 years college ✓; 10+ years veteran engineer ✓ (body L88, absent from the "Numbers preserved" summary list — see nitpick 2); $50/mo cited twice ✓; over $500K Meta ✓; top 10% / 2.6× ✓; 10x position ✓; $450K–$800K SF marketing ✓; 80% cut / 20% left ✓; thousands (swipes) ✓; 3 vs 300 PM tools ✓; $1:$6 ✓; $10K/$120K accounting ✓; 200 clients ✓; over $100K ✓; 100% / 150,000% ✓. **No output number is ungrounded.**

### Entity audit detail
Canva, Canvas, Discord, Xfire, TeamChat, TeamSpeak, Block, Atlassian, Salesforce, Snapchat, Czech Republic, Direct, Yoneda lemma, Forza Horizon 6, Stack Overflow, Meta, SF Bay Area, Barry Schwartz, Tinder, Google, WinRAR, 7-Zip, Pi, TurboTax, IRS, India, AWS, Reddit, YouTube, Cars (movie) — all present in body and roster. No phantom entity injected.

## Losses & distortions (severity-ranked)

**LOW — 1. Garbled common noun resolved without a flag.** Original L72: "a lot of people that go into marketing are people that weren't capable of say **four**, you know." Output L56 truncates the quote at "weren't capable" and appends an unquoted gloss: *"of something like **math**."* The resolution is contextually near-certain (the whole passage contrasts marketing with mathematics), but per the skill's own Content rule ("when the source is garbled … resolve to the likeliest reading AND tag it inline `[flag: attribution inferred]`"), this substitution of "four"→"math" should carry a flag or `[correction:]`. It does not. No fact is lost; the marking discipline just wasn't applied here. **Fix:** render as `weren't capable of [say "four" — likely "math"] [flag: attribution inferred]`.

**LOW — 2. One number omitted from the "Numbers preserved" summary (not from the body).** The "10 plus years" (seasoned-veteran engineer, source L160) is preserved verbatim in the body (output L88) but is missing from the Compaction-notes "Numbers preserved" roll-up (output L246). This is a completeness gap in an optional convenience list, not information loss. **Fix:** add "10+ years (veteran engineer)" to that list.

**NITPICK — 3. Dropped visual aside.** Original L63: "this is the lowest quality gift [gif] I could find on the internet" — a narrator aside about the on-screen graphic. Correctly treated as removable visual/navigation chatter; noted only for completeness. No action needed.

## Exemplary saves

- **Retracted example kept with its retraction** (output L28): `Canva — narrator starts to cite it, then self-corrects: "Or no, Canva's good actually." [correction: he pivots off Canva to Canvas]`. A naive summarizer deletes the walked-back item; keeping the retraction preserves the reasoning move. *Handling: a self-corrected/abandoned example is still content — keep the item and mark the pivot.*
- **Inferred entity flagged, spoken form kept** (output L139/238/244): narrator says "go into **S** or whatever cloud provider" → resolved to AWS but tagged `[flag: attribution inferred]` and the literal "S" retained. *Handling: resolve a garbled referent to the likeliest real entity without asserting it as stated.*
- **Duplicate figure logged as duplicate, not silently merged** (output L71 + L134, and the "$50/month cited twice" note): the same $50/mo price appears in two different article beats and both are kept. *Handling: a repeated number in two distinct contexts is two data points, not one — don't dedupe across contexts.*
- **Emphatic hyperbole preserved verbatim** (output L182): "100%. 150,000 percent." kept as the narrator's register rather than normalized to "strongly agree." *Handling: rhetorical intensifiers are the speaker's voice, not filler.*
- **Self-flagged pronunciation uncertainty carried through** (output L58): `Yoneda lemma [as heard: "Yonita lemma" — narrator: "I don't know how to pronounce this"]`. *Handling: keep the speaker's own hedge alongside the corrected referent.*

## Proposed skill improvements (PROPOSALS ONLY)

**Rule fix (deepen existing Content rule / audit 6) — RECOMMENDED, no example-swap needed.**
The one real miss (finding 1) is a *quote-truncation-then-unmarked-inferred-completion*: a verbatim quote is cut mid-sentence and an inferred word is appended as if continuous. The existing garbled-resolution rule (Content rules, "When the source is garbled or self-contradicting…") and audit 6 both already cover the spirit of this, but neither explicitly names the "cut the quote, silently finish it with an inferred word" pattern. Propose one clause appended to the audit-6 line (Step 4, audit 6) or the verbatim Content rule:

> …*and when a garbled word inside an otherwise-verbatim quote is resolved (e.g. "capable of say four" → "math"), keep the spoken token and mark the substitution (`[flag: attribution inferred]` or `[correction:]`) — never close a truncated quote with an unmarked inferred word.*

This lands in an existing audit/Content rule (contract-compliant) and would have caught finding 1.

**Positive examples:** none proposed. The section is **full (8/8)**, and this run's exemplary saves (Canva retraction, "S"→AWS flag, duplicate $50/mo) are already well-represented by existing positives #1 (garbled proper noun + spoken form), #2 (tentative attribution + flag), #3 (self-contradicting figure kept both), and #7 (two nearby numbers kept distinct). Nothing here is strong enough to justify dropping a current example.

**Negative examples:** none proposed. The section is **full (5/5)**. Finding 1 is a near-certain resolution that was merely under-marked, not a substantive distortion — too low-signal to displace any of the current five negatives, which are all higher-severity, generalizable anti-patterns. The rule-fix above is the better home for it.

---
*Net: a high-quality, effectively zero-loss compaction. One optional rule-deepening proposed; no example add/drop warranted.*
