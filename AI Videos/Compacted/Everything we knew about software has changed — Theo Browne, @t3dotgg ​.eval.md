# Zero-Loss Compaction Evaluation — "Everything We Knew About Software Has Changed" (Theo Browne / t3dotgg)

**Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Everything we knew about software has changed — Theo Browne, @t3dotgg ​.txt` (14,697 bytes / 2,756 words)
**Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\Everything we knew about software has changed — Theo Browne, @t3dotgg ​.compacted.md` (24,944 bytes / 4,216 words; 1.70x expansion — expected for zero-loss + metadata/roster/index scaffolding)

---

## Verdict: PASS (borderline — near-zero material loss)

Every number, named entity, example, distinction, causal link, warning, and reusable quote in the source survives verbatim or accurately; the only drops are two connective/emphasis fragments and one audience directive, none of which carry a standalone fact — so this is a clean PASS with three low-severity notes logged below for completeness.

---

## Per-audit results

| # | Audit | Result | Count checked |
|---|-------|--------|---------------|
| 1 | Number audit (bidirectional) | PASS | 16 source figures enumerated; all present; 0 invented in output |
| 2 | Entity audit (bidirectional) | PASS | 28 proper nouns enumerated; all present in body + roster; 0 phantom entities |
| 3 | Concept/framework completeness | PASS | 6 named frameworks; all carry body detail (no metadata-only tokens) |
| 4 | Example preservation | PASS | 11 examples; all present + a dedicated "Examples & case studies" index |
| 5 | Causal chain | PASS | 9 "because"/reason links; all preserved |
| 6 | Quote/script verbatim | PASS | Both `[script:]` blocks (three-eras, PR-triage markdown) verbatim; profanity/register n/a |
| 7 | Distinction preservation | PASS | 11 distinctions (hours vs minutes, convince vs embrace, breadth vs depth, bigger vs wider, junior vs senior, Vercel vs AWS, etc.) — both sides kept |
| 8 | Warning preservation | PASS | "Don't do it," "Natural language has no place in a terminal," "I wouldn't want to compete with me" — all kept |

### Audit 1 — Number enumeration (from original)
Sonnet **3.5** ✓ · Opus **4.5** ✓ · psychosis started **November–December** last year ✓ · complete tasks that take **hours** instead of **minutes** ✓ · **iOS 7** ✓ · compass heading **228** ✓ · hire alternative **six months** ✓ · PR effort **a week or two** ✓ · bottom two built in **2021** ✓ · Reddit scraper **two to three days** ✓ · **four** GitHub repos ✓ · cron at **9 a.m.** ✓ · report ready **9:15–9:20** ✓ · everything **one tier lower** ✓ · database platform in **a day or two** ✓ · **three** things built / "**bottom two**" ✓.
Reverse check: no figure in the output is ungrounded in the source. The output's `(compass heading of 228°)` is an interpretive gloss on the source's bare "228," not an invented number — acceptable. Output line 176 even carries an explicit self-audit enumerating every figure.

### Audit 2 — Entity enumeration (from original)
Theo Browne/t3dotgg ✓ · Sonnet 3.5 ✓ · Opus 4.5 ✓ · Mythos ✓ · Fable ✓ · Apple ✓ · iOS 7 ✓ · iPhone ✓ · Vim ✓ · Git ✓ · JavaScript ✓ · Jira ✓ · Reddit ✓ · Twitter ✓ · Y Combinator ("my combinator") ✓ · Ping ("pain") ✓ · OBS ✓ · Vercel ("Vercell") ✓ · AWS ✓ · RDS ✓ · NPM ✓ · Node ✓ · Codex ✓ · Claude ✓ · Amazon S3 ✓ · GitHub ✓ · cron ✓ · plus garbled coinages "G-Brain tier" and "Lake bid" (product tease) kept-as-heard + flagged in body and Compaction notes.
Reverse check: no phantom entity injected. Every outside-knowledge resolution (Ping.gg, Y Combinator) is tagged `[correction:]` or `[flag: attribution inferred]`, never silently asserted.

---

## Losses & distortions (severity-ranked)

**LOW — 1. Dropped scope/prevalence claim ("we have to start fighting").**
- Original (lines 81, 83): "There's a lot of these things in our heads that we have to start fighting." … "And as you start to think more about this, you'll realize there are so many things that we do this with."
- What happened: Dropped/absorbed into section framing ("habits/beliefs devs hold that don't survive 'one step back'"). The quantified breadth claim ("a lot of these," "so many things") and the "fighting" framing are gone as explicit assertions.
- Why it counts: A speaker's claim that a pattern is *widespread* is itself information — it's the argument's scope, not filler.
- Fix: Keep one sentence, e.g. add to the "things we cling to" section: "'There's a lot of these things in our heads that we have to start fighting… you'll realize there are so many things that we do this with.'"

**LOW — 2. Dropped bridging sentence ("we think things that just don't make sense when you take one step back").**
- Original (line 75): "We think things that just don't make sense when you take one step back."
- What happened: Paraphrased into the section-intro gloss "that don't survive 'one step back'." The literal "one step back" test survives (line 75 of output preserves the fuller "take the step back and think…") so the loss is minimal — this is the softest of the three.
- Fix: Covered if fix #1 is applied; otherwise negligible.

**LOW — 3. Dropped audience directive ("try that if you have it, by the way").**
- Original (line 145): "I try that if you have it, by the way." (i.e., "try this yourself if you have the setup").
- What happened: Dropped. Borderline-removable under REMOVE-ONLY rule 6 (audience management), but it leans toward actionable "you should try this" guidance rather than pure "screenshot this" management.
- Fix: Optional — either keep as "(He encourages the audience to try it themselves.)" or accept as legitimate CTA removal. Not a material loss.

No paraphrase-distortions, merged claims, altered numbers, softened quotes, or fabricated entities were found. Garbled-noun handling (crime dealer crime → crème de la crème; my combinator → Y Combinator; pain → Ping; off → auth; Lake bid; G-Brain) is disciplined and correctly split between `[correction:]` and `[flag: attribution inferred]`.

---

## Exemplary saves (things a naive summarizer would have lost)

- **PR-triage service kept as a verbatim `[script:]` block** (output line 104), not paraphrased into "he wrote a prompt to triage PRs." — *Demonstrates: user-authored operational text (prompts/scripts/templates) is reusable raw material and must be quoted, not summarized.*
- **Flagged the source's abrupt topic jump** (models → skeuomorphic compass) inline with `[flag: attribution inferred]` (output line 48) instead of silently smoothing it. — *Demonstrates: a discontinuity/missing segue in the source is surfaced as a source artifact, so a future reader never mistakes it for a compaction gap.*
- **Two close clock times kept distinct** — cron fires **9 a.m.**, output lands **9:15–9:20** (output line 106). — *Demonstrates: nearby figures for different facts are never conflated to one.*
- **Garbled coinages preserved as-heard + flagged** rather than dropped or silently "fixed" ("Lake bid," "G-Brain tier"). — *Demonstrates: an unrecoverable proper noun is retained verbatim with a flag, never deleted for being messy.*
- **Interpretive gloss added without inventing a fact** — bare "228" annotated `(compass heading of 228°)`. — *Demonstrates: clarifying a datum is fine when it adds no new claim and doesn't overwrite the source's literal token.*
- **Built-in self-audit trailer** (output line 176) re-enumerating every figure. — *Demonstrates: an in-document number-audit line makes downstream verification cheap.*

---

## Proposed skill improvements (PROPOSALS ONLY — not applied)

### Rule fixes (respect Editing contract: deepen existing audit / Content rules, no 9th audit)
- **Deepen Content rules** (the "Separate distinct claims" bullet) to name *scope/prevalence* claims as keepable: append —
  "A speaker's claim that a pattern is *widespread* ("there are so many things like this," "a lot of these," "this happens everywhere") is a claim about scope, not connective filler — keep at least one verbatim instance; collapsing it into a section heading silently narrows the argument."
  This is the only edit that would have caught loss #1 (and #2). It generalizes cleanly and doesn't touch the audit count.

### Positive examples to add (section is FULL at 8 — a swap is required)
- **Proposed add:** *"Source discontinuity → flag it, don't smooth it. When the cleaned source has an abrupt topic jump with no captured transition/segue, note the seam inline with `[flag: attribution inferred]` ('the transcript jumps here from X into Y; setup not in source') rather than inventing a bridge or letting the reader assume the compactor dropped it."*
- **Proposed drop:** current Positive example **#3** ("Self-contradicting figure/unit → keep both, tag the discrepancy," £20bn vs $19.8bn). Rationale: #3 is a narrow instance of the self-contradiction discipline already fully stated in Content rules (line 99, "never silently *delete* a self-contradicting fragment… keep it and flag") and echoed in audit 1's bidirectional check — so it is the most redundant of the eight. The discontinuity-flag pattern is *not* covered anywhere else and is a distinct handling. Net-zero at 8.
- (If maintainers judge #3 still worth its slot, keep the section at 8 and treat the discontinuity example as a backlog candidate — the loss it guards against is low-severity here.)

### Negative examples to add (section is FULL at 5 — no swap proposed)
- **None.** This run's only losses are low-severity connective/scope drops. The five existing anti-patterns (roster drift, softened profanity, dropped framework-extension, dropped concession+examples, dropped argument-bearing joke) are each higher-signal than "dropped a 'there are so many things like this' sentence," which is already addressed by the Content-rules deepening above. Adding a weaker negative would dilute a deliberately tight list (cap 5). Recommend no change.

---

## Bottom line
A high-fidelity compaction. Numbers and entities audit clean in both directions; scripts and distinctions are verbatim; garbled items are handled with the correct correction/flag split. The three logged drops are connective/emphasis fragments carrying no standalone fact — hence **PASS**. The single worthwhile skill upgrade is a Content-rules line making *prevalence/scope* claims explicitly keepable.
