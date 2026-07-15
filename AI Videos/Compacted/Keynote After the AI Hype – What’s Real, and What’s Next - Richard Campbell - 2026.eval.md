# Zero-Loss Audit — "After the AI Hype" (Richard Campbell, NDC Copenhagen)

**Original:** `Keynote After the AI Hype – What's Real, and What's Next - Richard Campbell - 2026.txt` (717 lines)
**Compacted:** `Compacted/…compacted.md` (463 lines)
**Audited against:** `compact-zero-loss/SKILL.md` — 8 audits; Positive examples currently 8/8 (full); Negative examples currently 5/5 (full).

---

## Verdict: MINOR LOSS

The compaction is high-fidelity — near-complete number and entity coverage, faithful causal chains, and several genuinely good garble-reconstruction saves — but it drops one number-bearing context passage (the "~20 years" protein-folding contest with poor results) and applies a handful of unmarked in-quote lexical corrections that the skill's own rules require flagging.

---

## Per-audit table

| # | Audit | Result | Checked |
|---|-------|--------|---------|
| 1 | Number audit | **FAIL** (1 miss) | ~98 numbers enumerated; 97 present, 1 dropped ("20 years or so that contest has been going on") |
| 2 | Entity audit | PASS | ~90 proper nouns enumerated; all present in body + roster |
| 3 | Concept/framework completeness | PASS | Hype cycle (all stages), scaling-laws-vs-overfitting, tokenization, RLHF-style ranking, pareidolia, self-dealing, adversarial training — all with body detail |
| 4 | Example preservation | PASS | All ~28 examples present (Eliza, ImageNet, Siri, radiology, ChatGPT, dot-com, Nvidia, Grey Ball, Cambridge Analytica, AlphaFold, etc.) |
| 5 | Causal chain | PASS (1 caveat) | Radiology, Jevons, engagement→deaths, memory-fab reasoning all intact; the "it was hard to build software over 20 yrs" contrast that sets up AlphaFold is dropped (overlaps audit 1) |
| 6 | Quote/script verbatim | PASS (caveat) | Key scripts verbatim ("My baby is back…", Kevin Scott email, Nadella directive); 3 unmarked in-quote lexical fixes (see Low-2) |
| 7 | Distinction preservation | PASS | text-vs-multimodal, Netscape-vs-Google, AlphaGo-vs-AlphaZero, hints-vs-agentic, overfitting-vs-train-on-everything, "not your friend/not your therapist" all kept |
| 8 | Warning preservation | PASS | Don't-anthropomorphize (repeated), "touch some grass," car-wash no-common-sense, AGI skepticism, deepfake/regulation all kept |

**Score: 7 PASS / 1 FAIL.**

---

## Losses & distortions (severity-ranked)

### MEDIUM

**M-1 — Dropped: the "~20 years" contest baseline-difficulty passage.**
- Original (lines 675–678): *"So we've made games. And over the 20 years or so that contest has been going on. There wasn't a lot of results. It was really hard to build software in this space."*
- What happened: **Dropped entirely.** The compacted Foldit section (line 360) jumps from the 10^35-combinations scale straight to "In the middle aughts… Foldit…". The number **"20 years"**, the fact that the protein-folding prediction contest **ran for ~20 years with few results**, and the statement that **it was hard to build software in this space** are all gone.
- Why it matters: this is the contrast that makes AlphaFold's win meaningful — 20 years of meager contest results + a decade for one protein by hand (Kendrew) → AlphaFold solving 200M in ~4 years. Removing the baseline understates the breakthrough. It's also a hard number-audit miss.
- Fix: restore, e.g. *"Over the ~20 years the contest ran there weren't a lot of results — it was really hard to build software in this space."* immediately before the Foldit sentence.

### LOW

**L-1 — Dropped: GPT-4 "hugely computationally expensive."**
- Original (lines 295–297): *"It's still got lots of tuning to go… but we've made the big big model. It's hugely computationally expensive."*
- What happened: The compacted GPT-4 section (lines 215–217) keeps "we kind of peaked at this point" but drops **"hugely computationally expensive"** and "still got lots of tuning to go." Mild characterizations, but "hugely computationally expensive" is a substantive cost claim.
- Fix: append "— and hugely computationally expensive" to the GPT-4 peak sentence.

**L-2 — Unmarked in-quote lexical corrections (marking-discipline miss, not meaning loss).**
- `line 306`: source "always being positive **real enforcement**, always being **syncopatic**" → output "positive **reinforcement**… **sycophantic**" (silent).
- `line 318`: source "the ones who **lose the least** about it" → output "the ones who **know the least** about it" (silent), inside quotation marks.
- What happened: All three are correct mishearing fixes, but they sit inside quoted/near-verbatim narration and the skill (Content rules + Audit 6) says lexical fixes recoverable from the utterance must carry an explicit `[correction:]`, never silent.
- Fix: mark them — e.g. `sycophantic [correction: transcribed "syncopatic"]`, `know [correction: transcribed "lose"]`. No rule gap; this is an application miss of an existing rule.

**L-3 — Garbled proper noun kept but not flagged: "Reed Hoffman."**
- Original (line 109) and output (line 108, 425) both read "Reed Hoffman" (the person is **Reid Hoffman**). The compaction flagged nearly every other garbled name (Weizenbaum, Sutskever, Karpathy, Nadella, Kendrew, Bloomberg, Vercel, Peele) but left this one unmarked — an inconsistency in the flagging discipline.
- Fix: `Reed Hoffman [correction: Reid Hoffman]` or a `[flag: attribution inferred]`.

**L-4 — Outside-knowledge labels injected into topic tags: "Jevons-style" (line 133), "RLHF-style" (lines 10, 165 header).**
- Neither term appears in the source; the speaker described the mechanisms without naming them. As `-style` analytic labels in `[topic:]`/metadata (not roster entries or asserted speaker claims) this is defensible and mineable, but it does introduce vocabulary the source never used. Low-risk; note only. If tightened, either drop the labels or footnote them as editor glosses.

---

## Exemplary saves (things a naive summarizer would have lost)

1. **Garbled sentence-transition reconstructed + flagged, with the garble named.** `line 294`: source audio collapses into *"the lights put to paid"* / *"there's not going to be.com boom."* The compaction reconstructs the likeliest meaning ("the RAM supply can't meet the projected 10-year compute demand"), tags `[flag: attribution inferred]`, and **explicitly states the source garbles the transition** rather than dropping the unintelligible fragment. Demonstrates: resolve-and-flag a whole corrupted clause, don't silently delete it.
2. **True back-to-back duplicate documented, not silently cut.** `line 82`: the source says *"we generally would call it generative AI now"* twice verbatim; the compaction keeps it once **and leaves a note that it was a true duplicate removed.** Demonstrates: transparency about the one removal the skill permits.
3. **Every garbled proper noun kept-as-heard + real referent appended inline.** Sutskever `[correction: transcribed "Ilias Siskovar"]`, Karpathy `[correction: "Kaparthe"]`, Nadella `["Satched Adell"]`, Kendrew `["John Crenshu"]`, Bloomberg `["Bloomder"]`. Demonstrates: never silently fix, never drop — spoken form + referent.
4. **Uncertain attribution preserved with hedge + flag, not laundered.** `line 320` Roy Blatt book and `line 360` "affifloxin protein" both kept with `[flag: attribution inferred]` and "spelling/identity uncertain," rather than promoted to settled fact or dropped.
5. **Two nearby scaling numbers kept distinct across three models.** 1.5B (GPT-2) / 175B (GPT-3) / 1T (GPT-4) preserved separately every time they recur, plus the "~120M smallest GPT-2" and "no 2-trillion model — no more data" — a summarizer conflates or rounds these.

---

## Proposed skill improvements

### Rule fixes (deepen existing audits / Content rules — no new audit)

**RF-1 (covers M-1) — Deepen Audit 1 (Number audit).** Add a sweep for **baseline-duration phrases that set up a breakthrough** — hedged spans like "over the ~20 years the contest ran," "for the previous decade or two," "for years it took X" — which hide in throwaway framing clauses and get deleted together with the adjacent "there weren't many results / it was hard to build software here" statement. Proposed insert after the existing "hedged dates … hide there" sentence:
> *Background-duration phrases that establish how long something stayed hard/unsolved ("over the ~20 years that contest ran," "for the previous decade or two") are numbers too and are frequently dropped along with the "not much progress / it was hard" clause they sit in — keep both.*

**RF-2 (covers M-1's context) — Content rules addition.** Add one bullet:
> *A baseline-difficulty statement that sets up a breakthrough ("for N years there weren't many results; it was hard to build software here") is a keepable claim, not throat-clearing — the duration and the "it was hard" contrast are what make the breakthrough that follows meaningful. Don't drop it just because the breakthrough itself is captured.*

**RF-3 (covers L-2, L-3) — no rule change needed.** The unmarked corrections and the unflagged "Reed Hoffman" are already prohibited by the existing Content-rules marking discipline and Audit 6/positive-example #1 — these were application misses, not rule gaps. No edit; call out in the run report.

### Positive examples to add (section is 8/8 — full)

**Propose adding 1 (net-zero: drop current #5).**
- **ADD:** *"Garbled sentence-transition → reconstruct the likeliest meaning, flag it, and name the garble. When source audio collapses a whole clause into nonsense ('the lights put to paid' / 'there's not going to be.com boom'), don't drop the fragment: state the reconstructed reading, tag `[flag: attribution inferred]`, and note that the source garbles the transition."*
  - Rationale: current positive examples cover garbled **proper nouns** (#1) and corrupted **diarization** (#4) but not a garbled **connective clause** — a distinct, common, high-value save shown twice-over in this run.
- **DROP:** current **#5** (sponsor-read stripped but facts logged). Weakest for *this* skill's scope — the skill explicitly "assumes sponsor reads are already stripped," so this example fires rarely; the general principle it carries ("a fact inside a CTA is not removable") already lives in REMOVE-ONLY rule 5 and Content rules.

### Negative examples to add (section is 5/5 — full)

**Propose adding 1 (borderline — recommend only if maintainers want it; net-zero: drop current #4).**
- **ADD:** *"Don't drop a baseline-difficulty framing just because the breakthrough is already captured. Wrong: cut 'over the ~20 years the contest ran there weren't many results; it was hard to build software here' before the AlphaFold win. Right: keep the duration and the 'it was hard' contrast — they're what make the breakthrough meaningful, and the span is a number."*
  - **DROP candidate:** current **#4** (drop a speaker's concession + named examples inside it — "Munich Beer Festival, Berlin"). Its two ideas already overlap: the *entities-inside-a-concession* half is covered by negative #1 ("brand named inside a concessive aside"), and the *keep-the-hedge* half is covered by the Content-rules "self-hedge/counter-acknowledgment is itself a claim" bullet.
- Honest caveat: this run's loss is minor and single-instance; the new negative mostly restates RF-1/RF-2. If maintainers prefer to keep #4, land RF-1/RF-2 only and skip the negative swap.

---

## Run report notes
- **Original → compacted:** 717 lines → 463 lines. Structure-add + clean, not summarize; density is appropriate for zero-loss.
- **Only hard miss:** the "~20 years" contest passage (M-1). Everything else is present or a low-severity marking/label nit.
- **No fabricated numbers or phantom roster entities** detected (bidirectional check passed) — the only injected outside-knowledge terms are the "-style" topic labels in L-4, which stay out of the roster.
