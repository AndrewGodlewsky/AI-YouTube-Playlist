# Zero-Loss Evaluation — "How We Automate Design with System and Human Loops"

**Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\How We Automate Design with System and Human Loops.txt` (236 lines)
**Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\How We Automate Design with System and Human Loops.compacted.md` (200 lines)
**Skill:** `A:\Claude\AI-YouTube-Playlist\.claude\skills\compact-zero-loss\SKILL.md`

---

## Verdict: PASS (no material loss)

Every number, named entity, loop/framework, worked example, self-correction, warning, and reusable quote survives verbatim into the output; the only drops are pure banter/false-starts that the REMOVE-ONLY rules explicitly permit, and the one real distortion (a mis-attributed two-person joke line) is trivial in substance.

---

## Per-audit results

| # | Audit | Result | Checked |
|---|-------|--------|---------|
| 1 | Number audit | PASS | 11 distinct number-facts enumerated from source; all present, both directions (no invented figures) |
| 2 | Entity audit | PASS | 9 roster entities + 2 transcription variants ("quad","cloud") + idiom "Christmas"; all present, none phantom |
| 3 | Concept/framework completeness | PASS | 8 loops/concepts (system closed, human closed/"blocked", watch feed, headline grouping, ELO arena, article-gen+QA, UI-feedback, bug loop) — each carries body detail, not just a metadata token |
| 4 | Example preservation | PASS | 8 case studies indexed; the 6-item variables list and 3-item feedback list kept complete |
| 5 | Causal chain | PASS | aggregation-signal gating, filter/re-index rationale, speed→dependency, chip-away>big-bang all preserved with "because"/"so that" links |
| 6 | Quote/script verbatim | PASS | live quotes ("It's like Christmas every day," "I lied... We got and fixed it," "false assumption") verbatim; corrections marked, not silent |
| 7 | Distinction preservation | PASS | system-ranking-vs-human-augment, "more work not less," contrarian "AI automates your life away = false" all keep both sides |
| 8 | Warning preservation | PASS | big-bang warning, "automate in ways that favor human elements," letting-go caveat preserved |

---

## Losses & distortions (severity-ranked)

### MEDIUM
**1. Mis-attributed two-person banter — "Slack big brother" / "Ben let them in."**
- Original (L133–137): Ben — "I've hooked up Slack so that Claude can... read our specific messages. And so I'll typically Slack big brother." / "Big brother, oh no. Ben let them in." / "It's pretty good about just focusing on the specific context."
- Output (L119): `Jokes about surveillance — Brian: "Slack big brother," Ben: "Big brother, oh no. Ben let them in."`
- What happened: attribution **altered**. "Slack big brother" is Ben's line (continuation of his own "I've hooked up Slack" turn — he coins the joke), rendered as Brian's. And "Ben let them in" is given to Ben, but a self-referential "Ben let them in" is far more likely spoken *by Brian about Ben*. The output also dropped Ben's framing "I'll typically Slack" (that he does this routinely). This is exactly the who-said-what error the skill's Content-rules "Multiple speakers" bullet warns against.
- Fix: attribute by content logic — a self-referential third-person "Ben let them in" cannot plausibly be Ben; give it to Brian and keep "Slack big brother" with Ben. Where the swap is genuinely ambiguous, add `[flag: attribution inferred]` rather than committing silently.

### LOW
**2. Dropped self-interrupted fragment — "we had an apple earlier."**
- Original (L150): "So I think we had an apple earlier, but it put actually going back to this."
- Output: dropped.
- What happened: **dropped** as a restart. Defensible under REMOVE rule 8 (stutters/restarts), but "an apple earlier" may point at a real earlier demo item, so it is a borderline silent delete rather than a pure tic. Low impact.
- Fix: none required; if retained-for-safety, a one-line Compaction-note ("ambiguous back-reference to an earlier 'apple' example, unrecoverable") would fully satisfy the never-silently-delete discipline.

**3. Dropped closing banter — "Keep it going. If the present stuff's coming, you people can see it." (L156–157) and "Can it hold? Yep. Can it hold?" (L187–190).**
- What happened: **dropped** as emotional amplifier / filler (REMOVE rule 7). Permitted; carries no factual content. Listed only for completeness.
- Fix: none.

---

## Exemplary saves (things a naive summarizer would have lost)

1. **daily → per-hour self-correction kept with BOTH values.** Output L53: `"Automatically, these are pulling in from 60 plus sources daily. Actually, it's per hour specifically." (Ben self-corrects daily → per hour.)` — Demonstrates: preserve a speaker's live figure revision as *both* stated values plus the correction, never silently adopting only the final one.
2. **Live reversal self-correction preserved intact.** Output L127: Ben thinks a fix failed, then `"Oh no, it actually did do it. I lied... We got and fixed it."` — Demonstrates: keep a real-time "I was wrong → actually it worked" reversal verbatim; the wrong belief AND the correction are both information.
3. **Genuine coined term distinguished from a transcription slip.** Output L42/L196: the pair's mis-transcribed "clothed/clothes loop" is corrected to "closed loop," but Ben's separately proposed **"human blocked loop"** is preserved as a *real naming debate* with `[flag: attribution inferred]`, not laundered into "closed." — Demonstrates: a speaker's deliberate neologism sitting next to a repeatedly-mistranscribed homophone must not be auto-corrected away; separate the coinage from the mishearing.
4. **Two nearby source figures kept distinct, no harmonization.** Output L198: `"40, 60 plus sources" ... "60 plus sources" elsewhere; no harmonization.` — Demonstrates: when a speaker gives two close numbers for the same thing, keep both verbatim rather than collapsing to one.
5. **Transcription mishearings fixed with explicit inline `[correction:]`.** `quad → Claude`, `table tail → tattle tale`, `cloud → Claude` (L105, L121, L157, L197) — Demonstrates: recoverable mishearings are marked, never silently normalized.

---

## Proposed skill improvements (PROPOSALS ONLY — not applied)

### Rule fixes (deepen existing rules/audits; no new audit)
- **Content rules → "Multiple speakers" bullet:** append a self-reference/banter heuristic. Suggested addition: *"In rapid two-person banter, don't commit attribution by turn-order alone — use content logic: a self-referential third-person line ('Ben let them in') is almost never spoken by that same person. Where the speaker is genuinely ambiguous, attribute to the likeliest by content and add `[flag: attribution inferred]` rather than assigning silently."* This is the rule that would have caught Loss #1, and it belongs in an existing bullet (contract-compliant — no new top-level section, no 9th audit).
- **REMOVE-ONLY rule 8 (stutters/restarts):** add a half-clause noting that a restart carrying a *possible unrecoverable referent* ("we had an apple earlier…") should get a one-line Compaction-note when dropped, so the delete isn't fully silent. Small deepening, would cover Loss #2.

### Positive examples to add (section is FULL at 8 — proposing a swap)
- **ADD (1):** *"**Coined term vs. adjacent mishearing → separate them.** When a speaker deliberately proposes a term that sits next to a repeatedly-mistranscribed homophone, correct the mis-transcription (`clothed loop [correction: closed loop]`) but preserve the coinage as a genuine alternate — `human blocked loop [flag: attribution inferred]` — never fold the neologism into the corrected word."*
- **DROP:** current Positive example **#5 (sponsor read stripped but facts logged)** — this project's inputs are assumed already sponsor-stripped (per the skill's own Input section), making #5 the least-load-bearing of the eight here; the coined-term-vs-mishearing lesson is novel (none of the other 7 covers deliberate-neologism disambiguation) and directly generalizable. Net-zero: stays at 8.
- *(If maintainers prefer to keep #5, treat this add as optional — it is the strongest net-new lesson from this run but not a correctness gap.)*

### Negative examples to add (section is FULL at 5)
- **Recommend 0 additions.** The one distortion (banter mis-attribution) is already governed by the Content-rules "Multiple speakers" bullet; the proposed rule-fix above is the higher-leverage home for it, and none of the current 5 negatives is weak enough to displace. Adding here would dilute a tighter, higher-signal list.
- *(If a swap is nonetheless wanted: ADD "**Don't guess a banter line's speaker by turn order** — a self-referential 'Ben let them in' can't be Ben; attribute by content + `[flag: attribution inferred]`," and DROP current Negative #2's ellipsis sub-clause is NOT recommended — #2 is strong. Better to leave negatives untouched.)*
