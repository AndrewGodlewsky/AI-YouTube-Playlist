# Zero-Loss Audit — "A Proper Guide to Fable 5"

**Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\A proper guide to Fable 5.txt` (605 lines)
**Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\A proper guide to Fable 5.compacted.md`
**Skill:** `A:\Claude\LinkedIn Posts History\.claude\skills\compact-zero-loss\SKILL.md` (Positive examples: 8/8 full; Negative examples: 5/5 full)

---

## Verdict: MINOR LOSS

Numbers, verbatim scripts, frameworks, warnings, and distinctions are preserved with unusual fidelity (including a bidirectional catch of a phantom "Shop Pay" entity), but one substantive first-person content-idea aside plus its factual state-claim was dropped, and two incidental tool/brand names (Chrome, Google) appear in the body yet are missing from the Named-entities roster.

---

## Per-audit results

| # | Audit | Result | Checked |
|---|-------|--------|---------|
| 1 | Number audit | **PASS** | ~50 numeric facts enumerated; all present, none invented/rounded |
| 2 | Entity audit | **FAIL (low)** | ~52 proper nouns; 2 body-only omissions from roster (Chrome, Google); phantom "Shop Pay" correctly flagged-not-in-source |
| 3 | Concept/framework completeness | **PASS** | reasoning-effort ladder (6 levels), intelligence/taste/cost axes, subagents-vs-workflows, defaults-not-limits, goals, work trees, checkpoint-vs-fan-out, "yellowing" — all with body detail |
| 4 | Example preservation | **FAIL (med)** | All case studies kept; dropped the "I could do a whole video about influencing your agents to have the same psychosis as you" content-idea aside |
| 5 | Causal chain | **PASS** | "because it run in loops," "because Sonnet 5 is token-hungry," "because production is human-in-the-loop," etc. all intact |
| 6 | Quote/script verbatim | **PASS** | Every Claude.md rule, skill description, prompt, and model output block preserved verbatim with authorship boundaries |
| 7 | Distinction preservation | **PASS** | subagents vs workflows, high vs X-high/max, staging vs prod, intelligence vs taste, defaults vs limits all kept both-sided |
| 8 | Warning preservation | **PASS** | never-Haiku, avoid-X-high/max/ultra-code, don't-blindly-merge-slow-fixes, prod-stays-human-in-loop, don't-copy-paste-my-stuff all kept |

**Score: 6 pass / 2 fail (both low–medium severity).**

---

## Losses & distortions (severity-ranked)

### MEDIUM — Substantive content-idea aside dropped (+ a factual state-claim)
- **Original (L149–151):** "I could do a very long video about how to influence your agents to have the same psychosis as you. It's the thing I think a lot about. I haven't went quite as hard in my global Claudem D on that yet, but I did go a lot harder in this file last week because again, I wanted to try and teach it how to use these types of things."
- **Output (L103):** "He went harder in this file last week to teach it how to use these tools."
- **What happened:** Dropped. Two things lost: (1) the stated preoccupation / potential-video idea ("influence your agents to have the same psychosis as you… the thing I think a lot about") — a quotable, post-worthy seed; (2) the factual state-claim "I haven't gone as hard in my global Claude.md on that yet." This is the classic trap: the line *looks* like REMOVE-ONLY #4 self-referential navigation ("I've talked about this elsewhere"), but it is a forward-looking content idea plus a factual admission — both NEVER-REMOVE "substantive asides."
- **Fix:** Restore as an aside in the Claude.md-glossary section, e.g. "He notes he could do a whole video on 'how to influence your agents to have the same psychosis as you' — something he thinks about a lot — and admits he hasn't gone hard on that in his *global* Claude.md yet, though he went harder in this file last week."

### LOW — Two incidental entities missing from the roster
- **Original:** "opening up a tab in Chrome" (L131); "if you Google search stripe recommendations" (L51).
- **Output:** Both phrases survive in the body (L95, L431) but **Chrome** and **Google** are absent from the Named-entities roster (L376–410) and Metadata entity list (L9).
- **What happened:** Body-present, roster-absent — a miss under audit #2's own rule ("A name present in a section but missing from the roster is a miss"). They hide inside a dismissive aside and a hypothetical, exactly the spots the audit says to sweep.
- **Fix:** Add "Chrome — browser Codex/Anthropic computer-use navigates (cited as poorly)" and "Google — search where Theo's Stripe guide ranks first" to the roster.

### LOW — Minor nuance trims inside otherwise-faithful passages
- **Original (L572):** "I think we might have [a drawer] in the past though" → **Output (L351):** dropped. Removes his uncertainty about a *past* drawer, which is part of why the model's answer confused him.
- **Original (L148):** "just like the normal stuff you probably have or at least played with putting in your Claude MD" → **Output (L103):** dropped. A relatable audience-state claim, not pure filler.
- **Fix:** Reinstate both as short clauses; neither is filler under the "hedge is a claim" rule.

---

## Exemplary saves (preservation a naive summarizer would have lost)

1. **Phantom entity caught bidirectionally.** The compaction detected "Shop Pay" (never in the source — likely bled in from the skill's own positive-example #5) and, instead of silently dropping or silently keeping it, wrote an explicit note: "'Shop Pay' in the entity roster is a placeholder artifact and is NOT in the source — [correction: not named]; disregard" (L419). *Demonstrates:* running the entity audit in the output→source direction and flagging an unsourced entity rather than laundering it.

2. **Heavily-garbled recurring entity → canonical body + full normalization ledger.** A model name garbled six ways ("GBD5 / GPD 5.5 / GBD55 / GBT55 / G V D55 / GPD5 / Five5") is normalized to "GPT-5.5" for readability but *every spoken variant* is logged in a "Transcription normalization" ledger (L415, L379). *Demonstrates:* how to keep a proper noun readable at high frequency without erasing what was actually said — a scalable alternative to inline `[correction:]` on every instance.

3. **Authorship-boundary of a verbatim block preserved.** The exact meta-statement marking where the human stops writing and the model's text begins — "You couldn't tell — I did not write anything from here down" (L149) — is kept, and the model-written scripts below it are tagged `[script: … model-written]`. *Demonstrates:* when a speaker demarcates who authored a quoted block, the boundary marker is itself load-bearing content; preserve it and attribute the block.

4. **Speaker self-corrections kept verbatim.** "I was wrong — this one wasn't the goal" (L245) and "he merged it — 'Wait, no, I had to rebase it. Yeah.'" (L252). *Demonstrates:* keeping a live self-correction rather than resolving to the corrected fact, which loses the reasoning trail.

5. **Worked cost figure kept whole with its rhetorical frame.** "$150 … five and a half hours … you'd probably guess thousands … not just Fable but all the other models it was calling" (L75). *Demonstrates:* preserving the guess-vs-actual framing and the scope qualifier around a headline number, not just the bare figure.

---

## Proposed skill improvements (PROPOSE ONLY — not applied)

### Rule fixes (deepen existing audits / Content rules per Editing contract)

- **Deepen REMOVE-ONLY #4 boundary (Content rules) — separate forward content-ideas from backward navigation.** Add: *A forward-looking "I could do a whole video about X" or "the thing I think a lot about" is a substantive content idea and stated preoccupation — NEVER-REMOVE — and must not be conflated with removable backward navigation ("I've covered X in other videos"). If such an aside also carries a factual state-claim ("I haven't done X yet"), that claim is separately keepable.* This directly catches the MEDIUM loss.

- **Deepen audit #4 (Example preservation).** Add a sweep line: *first-person meta-intention asides ("I could do a whole video on X," "it's the thing I think a lot about") are keepable content seeds, not nav filler — do not drop them because the surrounding technical point is already stated.*

- **Deepen audit #2 (Entity audit).** Add: *sweep incidental tool/platform names used inside a dismissive aside or hypothetical ("a tab in Chrome," "if you Google search…") into the roster — a brand can be body-present but roster-absent even when it survives verbatim in the prose.* Catches the Chrome/Google LOW loss.

### Positive examples to add (section is FULL at 8 — each add names a drop)

- **ADD:** *"Authorship-boundary of a verbatim block → preserve the demarcation + attribute the block. When a speaker marks where their own words stop and a quoted/model-written block begins ('I did not write anything from here down'), keep that boundary sentence and tag the block `[script: … model-written]` — the boundary is load-bearing, not filler."*
  **DROP #8** (withheld-identity Lucy Letby) — its core lesson ("flag the inference, don't fabricate") is already fully carried by positive #2 and Content-rule L98, making it the most redundant slot; the authorship-boundary save is novel and unrepresented.

- **ADD:** *"Heavily-garbled recurring proper noun → canonical form in the body + a normalization ledger listing every spoken variant. When one entity is mis-transcribed many ways at high frequency, normalize to the canonical name for readability but record all variants in a Compaction-notes ledger for traceability — a scalable alternative to inline `[correction:]` on every instance."*
  **DROP #3** (self-contradicting £20bn/19.8bn currency) — its lesson is already covered by the bidirectional number audit and Content-rule L99 ("never silently delete a self-contradicting fragment"); the ledger technique is a distinct, transcript-specific handling not otherwise captured.

*(If maintainers prefer net-zero churn, add only the authorship-boundary example and drop #8; it is the single strongest and least-redundant.)*

### Negative examples to add (section is FULL at 5 — add names a drop)

- **ADD:** *"Don't drop a forward-looking content-idea aside as navigation filler. Wrong: cut 'I could do a whole video about how to influence your agents to have the same psychosis as you — it's the thing I think a lot about' because it resembles 'I've talked about this elsewhere.' Right: keep it — a stated preoccupation and reusable post seed is content, and any factual state-claim attached to it ('I haven't gone hard on that yet') is separately keepable."*
  **DROP #3** (Georgism-extended-to-fossil-fuels) — audit #3 already spells out the framework-extension rule verbatim in its own body, so the negative example duplicates guidance the audit enforces directly; the content-idea-aside anti-pattern is unrepresented and high-signal for a LinkedIn-mining pipeline.

*(Borderline: if the rule fix in REMOVE-ONLY #4 / audit #4 above is accepted, this negative may be unnecessary — prefer the rule fix and leave negatives at 5.)*
