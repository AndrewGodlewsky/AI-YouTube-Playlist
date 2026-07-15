# Zero-Loss Audit — Matt Pocock's Agentic Engineering Workflow

**Original:** `Matt Pocock's Agentic Engineering Workflow (just copy him).txt` (66,434 bytes, 752 lines)
**Compacted:** `Compacted/…compacted.md` (56,260 bytes)
**Ratio:** compacted is ~85% of original size (0.85) — a light, near-verbatim compaction as expected for zero-loss.

---

## Verdict: **MINOR LOSS**

The compaction is unusually faithful — every named entity, framework, analogy, and quote survives, with an exemplary transcription-correction and sponsor-quarantine discipline — but it drops two host-side worked figures ($2000-vs-$200 API cost, "worth hundreds of typical developers") and two low-value timing/number markers, none of which is structural but each of which a strict "answer ANY factual question" reader would fail.

---

## Per-audit results

| # | Audit | Result | Checked |
|---|-------|--------|---------|
| 1 | Number audit | **FAIL** | ~30 distinct figures enumerated; 4 missing (2 medium, 2 low) |
| 2 | Entity audit | **PASS** | ~55 proper nouns enumerated; all present in body and/or roster |
| 3 | Concept/framework completeness | **PASS** | 14 frameworks; all carry body detail with component counts intact |
| 4 | Example preservation | **PASS** | 8 examples/anecdotes; all preserved with context→action→outcome |
| 5 | Causal chain | **PASS** | token-spend, bitter-lesson, review-value chains all intact |
| 6 | Quote/script verbatim | **PASS** | quiz drills, prompts, aphorisms verbatim with explicit `[correction:]` |
| 7 | Distinction preservation | **PASS** | tactical/strategic, procedures/abilities, DX/AX, loops/queues all two-sided |
| 8 | Warning preservation | **PASS** | "not for production," "who reviews the AI reviewer," "don't delegate everything" all kept |

**Number audit detail (enumerated both directions).** Present and correct: "30, 40 years"; "ten times better"/"10x"; teacher "10 years"/"four years"; "four…five sentences"; "ten most consequential decisions"/"98%"; "hundred…100 descriptions"; "repeated three times"; "5.5 extra high"; "Opus 4.8 medium"; "Opus 4.5"; "wait about a month"; "50-50"; "90%…10%"; "Opus 6/Fable 6/GPT-6/7"; "roughly five people"; "50 bug reports, only three critical"; "20 things"; "10, 15, 20 years"; "14th of July last year"; "January"; "hundred X…one X developer"; "250 free credits"; "a few dollars." No fabricated/rounded figures in the output (bidirectional check clean). **Missing: 4 (below).**

---

## Losses & distortions (severity-ranked)

### HIGH
*(none)*

### MEDIUM

**M1 — Worked cost figure "$2000 vs $200" dropped.**
Original (line 502, David): *"maybe you didn't have to spend two thousand dollars on API tokens, maybe only two hundred, you know, stuff like that."*
Output: The self-improving-systems section (output ~204–210) keeps David's "better harness / previous-generation model" point in spirit but the concrete **$2000 → $200** contrast pair is **dropped** entirely.
Why it matters: This is a worked number — a 10x cost delta quantifying the harness-over-model thesis, exactly the "worked example with numbers" class the skill protects. A reader asked "what token-cost figures were cited?" cannot answer.
Fix: Restore verbatim in the self-improving-systems section: *David: "maybe you didn't have to spend two thousand dollars on API tokens, maybe only two hundred."*

**M2 — "Worth hundreds of typical developers" + the OpenAI/Anthropic framing dropped.**
Original (lines 307–311, David): *"I meant the list is the person… some of the top people at OpenA[I]/[Anthropic] who are like worth hundreds of typical developers, right? What would be the list of their abilities, skills, knowledge…"*
Output: The "list" section (output 140–148) keeps "hundred X vs one X developer" but **drops** David's clarifying pivot ("the list is the *person*, not the AI") and the concrete magnitude comparison **"worth hundreds of typical developers"** anchored to top OpenAI/Anthropic staff.
Why it matters: Both a number ("hundreds") and a distinct claim (the list is a human-capability inventory, not a skill roster for the model) — and it's the setup Matt explicitly answers ("you're kind of heading in my direction"). Losing the setup weakens the recorded exchange.
Fix: Add to the "list" section: *David clarifies the list describes the human, not the AI — "the top people at OpenAI/Anthropic … worth hundreds of typical developers" — and asks what separates their abilities/skills/knowledge from an average developer's.*

### LOW

**L3 — Host's "10, 20, 30 years" collapsed to guest's "30 years."**
Original (line 403, David): *"what has been true for the last 10, 20, 30 years."* Output keeps only Matt's "working for 30 years" (line 407). David's fuller figure list is absorbed by the guest's single figure.
Fix: Keep David's "10, 20, 30 years" where his paraphrase is rendered (it is a host-side number, and the number audit is bidirectional).

**L4 — "A week ago" timing marker dropped.**
Original (line 534, David): agentic loops "was super viral on Twitter… but like you know, a week ago." Output (line 214) keeps "went super viral on Twitter" but not the **"a week ago"** recency hedge.
Fix: Append the hedge — the number/date audit explicitly sweeps host "hedged dates."

*(Also noted, not scored: David's characterization "you're pushing against the hype wave … implement some sense, some wisdom" (line 500–501) is compressed away. Its factual payload survives via M1's restoration; the phrase itself is rhetorical and non-load-bearing.)*

---

## Exemplary saves (preservation a naive summarizer would have lost)

1. **Spoken quiz drill kept as a verbatim Q&A sequence with per-answer `[correction:]`** (output 104–108): five distinct git questions each with David's spoken answer and its fix (`"get commit"` → git commit; `"Get status"` → git status; …). *Handling demonstrated:* a drill/call-and-response sequence is preserved item-by-item with the misheard spoken form marked, never collapsed to "he quizzed the host on git."

2. **Residual sponsor read stripped but every embedded fact quarantined** (Compaction notes, output 316): SERP API's "clean JSON," "Google/Bing/Yahoo," "Google Images API … preclassified titles, URLs, thumbnails," and the "250 free credits, no credit card" offer are logged despite the file being nominally pre-cleaned. *Handling demonstrated:* a factual claim inside a CTA is not removable — promotional framing goes, facts stay in a labeled block.

3. **Garbled proper nouns kept as-heard with the referent marked, at scale** (output 317 table + inline flags): ~15 corrections (`John Austerhout → Ousterhout`, `Versell → Vercel`, `TLScale → Tailscale`, `C Max → Claude Max`, `mappokot skills → mattpocock-skills`). *Handling demonstrated:* never silently fix, never drop — spoken form + `[correction:]` referent, so both the audio-truth and the entity survive.

4. **Analogy-as-definition preserved whole** (output 40): the Formula One mapping (engine = model; chassis/aerodynamics = harness = prompts, skills, environment, code base). *Handling demonstrated:* an analogy that *defines* the thesis is kept verbatim, not paraphrased into "he compared it to a car."

5. **Two speakers' stances kept distinct across a debate** (medieval-king analogy attributed to David, output 226; bitter-lesson rebuttals to Matt, 170–176). *Handling demonstrated:* who-said-what is preserved through a multi-turn disagreement; the host's metaphor is credited to the host, not merged into the guest's argument.

---

## Proposed skill improvements (PROPOSALS ONLY — not applied)

### Rule fixes (deepen an existing audit; per Editing contract)

**Deepen Audit 1 (Number audit).** The four misses all share one trait: figures that live in the *interviewer's hypothetical or rhetorical contrast*, or a host figure-list that the guest's shorter figure absorbs. Append to Audit 1:

> Also sweep **paired figures inside a host's hypothetical or rhetorical contrast** ("maybe $2000, maybe only $200"; "worth hundreds of typical developers") — the contrast *is* the point and both numbers must survive. When host and guest state **overlapping-but-different number lists** for the same idea ("the last 10, 20, 30 years" vs the guest's "30 years"), keep both — never let the guest's shorter figure absorb the host's fuller list.

This lands in an existing audit (no 9th audit), matching M1/M2/L3/L4 directly.

### Positive examples to add

**None.** The strongest saves this run (quiz-drill verbatim, sponsor quarantine, garbled-noun-at-scale) already map onto existing positives #1 (garbled proper noun + mark referent), #5 (sponsor read stripped but facts logged), and #6 (worked example kept whole). Adding any would duplicate an existing slot; the section stays at 8. *(The quiz-drill case is the only near-miss candidate — a call-and-response sequence with per-answer corrections — but it is a special case of #1+#6 and does not beat any current entry enough to justify a swap.)*

### Negative examples to add

**One proposed — with a swap, since the section is full (5/5).**

Proposed new negative:

> **Don't drop worked numbers that live in the interviewer's hypothetical or rhetorical contrast.** Wrong: cut "maybe $2000 on API tokens, maybe only $200" or "top people worth hundreds of typical developers" because they sit in the host's rhetorical setup, not the guest's answer. Right: keep the host's figures verbatim — a number in a hypothetical is still a number, and a contrast pair carries the claim.

**Recommended handling:** *do NOT force this into the negatives.* The deepened Audit 1 above already covers it, and all five current negatives (roster drift, profanity softening, framework-extension drop, concession drop, joke/analogy drop) are stronger, more general, and non-overlapping. If a maintainer nonetheless wants it in the negatives, the least-costly drop is current **#4 (dropping a speaker's concession + named examples)** — the closest in theme (host-side content being under-weighted) — but #4 is broader (covers named entities inside hedges) and I recommend keeping it. **Net recommendation: apply the Audit-1 deepening only; leave negatives at their current 5.**

---

*Auditor note: This was a strong compaction. The verdict is MINOR (not PASS) solely because M1 and M2 drop host-side quantified content the skill's own success test ("answer ANY factual question") would require.*
