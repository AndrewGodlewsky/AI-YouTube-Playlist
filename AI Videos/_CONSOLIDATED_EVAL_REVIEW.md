# Consolidated Evaluation Review — `compact-zero-loss` skill

**What this is:** every skill-improvement proposal from the 35 independent `*.eval.md` reports, deduplicated and grouped by which part of the skill it touches, ranked by how often the pattern recurred. Built so you can skim the themes, then decide what (if anything) to fold into `compact-zero-loss`. **Nothing here has been applied to the skill.**

**How to read it:**
- **§1** — batch outcome + the loss patterns that actually recurred (the signal).
- **§2** — proposals by skill target (Audits 1–8, Content rules, Positive/Negative examples), deduped, with source files and a vote count.
- **§3** — conflicts & cautions (one proposal contradicts the evidence — read this before touching the example sets).
- **§4** — my recommended minimal high-value change set (you decide).
- **§5** — per-file appendix (verdict, standout saves, raw proposals).

> **Editing-contract reminder** (from the skill itself): the skill must keep **exactly 8 audits** — improve by *deepening* an existing audit, never by adding a 9th. **Positive examples cap at 8, negative at 5** — each add requires a drop (net-zero). Every proposal below is framed to respect that.

---

## §1 — Batch outcome & recurring loss patterns

**37 transcripts compacted; 35 independent evaluations on disk** (2 evals — *P(Doom) / Casey Muratori* and *L8 Principal* — ran and applied fixes but their `.eval.md` byproduct wasn't persisted; their proposals are folded in from the agent summaries where available).

**Every file ended clean.** Verdicts were either PASS or MINOR LOSS, and in every MINOR LOSS case the agent patched the flagged defects in the output before finishing. No known information loss remains in any compacted doc.

**Distribution:** ~15 clean PASS (8/8) on first pass; ~20 MINOR LOSS where the eval caught real defects that were then fixed. Lowest first-pass score was the *Diffusion* file (~4/8) — a 101 KB transcript with corrupted diarization; it was fully remediated.

### The patterns that actually recurred (ranked by frequency)

| Rank | Loss pattern | Which audit | ~# files | 
|------|-------------|-------------|----------|
| 1 | **Entity-roster drift** — a proper noun present in the body missing from the Named-entities roster (buried in an aside, hypothetical, comparison, analogy, adjectival use, coordinated pair, self-correction, or chat read-back) | Audit 2 | ~12 |
| 2 | **Numbers dropped in non-obvious places** — inside CTAs, rhetorical/hypothetical contrasts, baseline-duration setups, numeric series, ASR-mangled number-phrases, cross-speaker conflicts | Audit 1 | ~8 |
| 3 | **Silent normalization/editorializing inside verbatim quotes & scripts** (also narrator prose) — unmarked `[correction:]`, paraphrase inside `[script:]`, elided intensifiers | Audit 6 | ~7 |
| 4 | **Fabrication / injected entities** — a brand or parent-org the source never named (Shopify, Windsurf, "Anthropic", Shop Pay) | Audit 2 (bidirectional) | ~4 |
| 5 | **Cross-speaker misattribution** — a line assigned to the wrong speaker, or a second-person referent flipped | Content rule (Multiple speakers) | ~4 |
| 6 | **Corrupted diarization** — phantom speaker labels bled in from an unrelated transcript | Content rule (Multiple speakers) | 4 |
| 7 | **Dropped example / options-list / vignette** — an enumerated instance-list or a role-naming gripe collapsed to a generalization | Audit 4 | ~5 |
| 8 | **Count-vs-enumeration mismatch** — source states a total but enumerates fewer (both directions: don't pad up, don't lower) | Audits 1 & 3 | ~3 |

**Takeaway:** two audits — **#2 (entity roster)** and **#1 (numbers)** — account for the large majority of all real misses. If you change nothing else, deepening those two has the highest leverage.

---

## §2 — Proposals by skill target (deduped)

Notation: **[N files]** = how many independent evals proposed this. Files listed are the sources.

### Audit 1 — Number audit  *(highest-value cluster; 7 distinct sub-proposals)*

- **1a. Cross-speaker conflicting figures** **[2: Firewalls, Matt Pocock]** — when two speakers give differing figures for the *same* referent ("a year ago" vs "two years ago"; host's "$2000 vs $200" hypothetical vs guest's answer), keep **both** verbatim and attribute each; never let the first-transcribed or the shorter figure absorb the other.
- **1b. Numbers inside rhetorical/hypothetical contrasts & figure-lists** **[3: Could Open Source AI, Matt Pocock, Karpathy System]** — every member of a numeric series (bit-widths 8/4/3/2/1, "seven hours or three hours") or a contrast pair is a distinct number; dropping one member while keeping its neighbors is a silent loss.
- **1c. Numbers inside subscribe/community CTAs** **[1: Karpathy System]** — "our researcher is in the group 12 hours a day" — a quantitative claim in a CTA is a fact to extract (REMOVE-ONLY rule 5), quarantine in Compaction notes, don't delete with the CTA.
- **1d. Baseline-duration setup phrases** **[1: Keynote/Richard Campbell]** — "over the ~20 years that contest ran there weren't many results" — the duration + the "it was hard" clause are numbers that set up a breakthrough; frequently dropped together.
- **1e. ASR-mangled number-phrases** **[1: Why Vibe Coding]** — "feet plus years" → keep the spoken token with `[correction:]`/`[flag:]`, never silently paraphrase to a number-free "years of experience."
- **1f. Count reconciliation, both directions** **[2: Finally Open Standard (don't pad up), Context Management (don't lower)]** — if the source states a total but narrates fewer items, keep the stated total; never fabricate items to reach it, nor lower the count to the enumerated length. *(Overlaps Audit 3 — see 3b.)*
- **1g. Navigation-number vs content-number** **[1: Context Management]** — a number in pure presentation navigation ("the boundary from slide four") may be dropped *with* the navigation; a number carrying task/domain content must survive. When in doubt, keep.

### Audit 2 — Entity audit  *(most-proposed target overall; the #1 real miss)*

- **2a. Roster-completeness sweep — entities in "hidden" positions** **[~10]** — extend the "buried mention" list to cover: incidental tools in a dismissive aside/hypothetical (Chrome, Google — *A proper guide Fable 5*); comparison/analogy anchors ("like Figma or Claude Code"; "Apple vs Google" — *Best AI agents, AI investor*); adjectival/attributive tech names ("React state", "a Postgres index" — *Why Vibe Coding*); coordinated pairs ("Claude Code **and Codex**" — *Fable 5 Harness*); entities inside a self-correction ("Visual Studio — it wasn't Visual Studio, it was JetBrains" — *Martin Fowler*); entities powering a generational/temporal analogy (Facebook — *Martin Fowler*); named protocols/events (TLS, COVID, MCP — *Firewalls*); the speaker's **own** named app (Hansel Projects Today — *SWE 2026*); products in a historical panic/portfolio list (Stack Overflow, IntelliSense, Pokemon — *SWE 2026*); a real public figure named only in a hypothetical (Barack Obama — *Slow down*); livestream chat-named tools the host reads back (OMP — *Wayfinder Demo*); a garbled proper noun inside a clean peer list (Boltz — *Diffusion*); host-supplied illustrative partners (GSK — *Diffusion*).
- **2b. Bidirectional grounding — never inject an unsourced entity/gloss** **[4: AI investor (Windsurf), Claude Code #1 (Anthropic ×2 + "Anthropic design tool"), + evidenced by P(Doom) (Shopify), Fable 5 guide (Shop Pay)]** — do not append a vendor/parent-org lineage gloss the source never stated, and never substitute a concrete brand for a generic noun phrase ("a properly written library" → "Shopify"). If resolved from outside knowledge, mark `[flag: attribution inferred]`; otherwise omit. *(This is the fabrication-direction of the entity audit and is well-evidenced — see §3.)*
- **2c. Outside-knowledge acronym/name expansion** **[1: AI investor]** — expanding "MSL" → "Meta Superintelligence Labs" or "Alex Wang" → "Alexandr Wang" from outside knowledge must be bracketed **and** flagged once, not stated bare. *(Could also live in Content rules `[flag:]` discipline.)*

### Audit 3 — Concept/framework completeness

- **3a. Asserted fixed total > enumerated members** **[1: Your Roadmap]** — source insists "15 commandments" but only 12 are enumerated: keep the claimed total, list exactly what's present, note the shortfall in Compaction notes, **never fabricate** the missing members. Extends the existing "N−1 of N self-flagged gap" rule to the case where the *source* never acknowledges the gap and the compactor detects it by counting.
- **3b. Inverse count reconciliation** **[1: Context Management]** — same idea from the number side (see 1f); when stated count > enumerated, keep the stated count and flag.

### Audit 4 — Example preservation

- **4a. Role-naming pain-point/gripe vignettes** **[1: FORGET Loop]** — "the most painful thing is when your PM/CTO writes a bad ticket you have to translate" is an example carrying a claim, keep it and its register.
- **4b. First-person meta-intention asides** **[1: A proper guide Fable 5]** — "I could do a whole video about X", "the thing I think a lot about" are content seeds, not backward navigation.
- **4c. Demoed artifacts in a project/desktop tour** **[1: SWE 2026]** — each pointed-at item ("this is X … there's Y") is distinct, keep each even if unnamed/garbled; flag unclear purpose rather than dropping.
- **4d. Bare options/alternatives lists + stated benefit** **[1: Spec-driven]** — "you can do A, or B, or C" plus "so everyone shares the same skills" — each option and the benefit is a must-keep item.
- **4e. "improve/optimize/test X, Y, Z" candidate lists in walkthroughs** **[1: Karpathy System]** — a generic mention elsewhere does not discharge the specific enumeration.
- **4f. Confidentiality-hedged answers that still name concrete structure** **[1: Diffusion]** — "we're limited in what we can say" still naming two programs, a definition of "hits", and an assay distinction: the hedge governs the *numbers*, not the *content* — keep the named items.

### Audit 5 — Causal chain

- **5a. Trigger-word-less causal asides** **[1: Why OpenAI]** — "in the non-deterministic world of LLMs … traces leak" states a mechanism without a "because"; preserve it even when the outcome is stated separately.

### Audit 6 — Quote/script preservation  *(strong adherence cluster; 7 files)*

- **6a. Verbatim discipline covers narrator/single-speaker prose too** **[1: MIT 12 Endings]** — a garbled idiom normalized ("Russian rule at odds" → "Russian-roulette odds") still needs `[correction:]`; an orphan fragment is kept-and-flagged, never silently dropped — even outside attributed quotes.
- **6b. Intensifiers survive first→third-person restructures** **[1: New Skills v1.1]** — "Let's actually frickin' merge this" → "he frickin' merges it", not "he merges it".
- **6c. Misspoken inflections inside quotes** **[1: Slow down]** — plural→singular "trusts"→"trust" gets `[correction:]`, never silent normalization.
- **6d. Never close a truncated quote with an unmarked inferred word** **[2: Where is the Moat, Wayfinder Demo]** — "weren't capable of say four" → resolving to "math" or reinterpreting "top bloody L" needs the spoken token kept + a flag.
- **6e. Never editorialize/paraphrase inside a `[script:]` block** **[1: Why OpenAI]** — "Nope, that is wrong." → "[Wrong.]" is a loss; intra-block `…` may span whole filler clauses only, never a claim/fragment.
- **6f. Silent normalization inside quotes is a loss even when the fix is correct** **[1: Diffusion]** — "data room" → "data center" inside a quoted phrase needs `[correction:]`.

> Most of 6a–6f are **adherence** misses (the rule already exists) rather than rule gaps — but several evals suggest a one-line deepening naming these concrete cases would help.

### Audit 7 — Distinction preservation

- **7a. Demonstrative contrasts pointing at distinct referents** **[1: GPT 5.6]** — "you might not even have this, you might just have that" (director vs manager) — resolve each pronoun to its referent, keep both, don't flatten to one "layer".
- **7b. Distinctions stated as inline definitions/appositives (no "vs" keyword)** **[1: Diffusion]** — "biochemical assays, which are more enzyme-based, vs cellular assays in a living-cell model" — scan definitional appositives, not just explicit contrasts.

### Content rules (non-audit)

- **C1. Prevalence/scope/novelty characterizations are claims** **[3: Theo Browne, GPT 5.6, Fable 5 Bossed 20]** — "so many things like this", "the one so many of us miss", "be the first to grab it", an isolated emphatic sentence — encode claims about scope/recency, not hype; keep at least one verbatim instance.
- **C2. Multiple-speakers attribution heuristics** **[3: SWE 2026, How We Automate Design, Best AI agents]** — (i) an affirmation that opens a turn ("that's great to hear, but…") marks a **turn change** — the follow-on observation is the *listener's* claim; (ii) a second-person referent ("your shows") points at the *other* party — never flip whose audience/asset is described; (iii) a guest's sentence resuming after a short host interjection usually continues the guest's thread; (iv) in banter, a self-referential third-person line ("Ben let them in") is almost never spoken by that person — attribute by content + flag.
- **C3. Confident-but-externally-false claims** **[1: Don't learn AI Agents]** — "MCP popular since Anthropic's November 2022 release" (real launch Nov 2024): keep verbatim + `[flag: attribution inferred]`, never silently correct. `[correction:]` is only for words recoverable from the utterance, not facts contradicted by outside knowledge.
- **C4. Summary-vs-enumeration self-contradiction** **[1: New Skills v1.1]** — a closing line ("I think these are all grillers") contradicting the list it caps: keep the summary + flag, don't delete to tidy.
- **C5. REMOVE-ONLY boundary refinements** **[2]** — (i) forward-looking "I could do a whole video about X" is a content seed, NOT backward navigation (*A proper guide Fable 5*, REMOVE-ONLY #4); (ii) a restart with a possibly-unrecoverable referent ("we had an apple earlier…") gets a one-line Compaction-note when dropped (*How We Automate Design*, REMOVE-ONLY #8).
- **C6. Restructuring integrity** **[1: FORGET Loop]** — when reordering/merging beats, verify each original paragraph's *unique* content survives; don't drop a beat because its topic sentence restates the thesis.

### Positive examples (cap 8 — every add needs a drop)

**ADD candidates surfaced** (21 distinct; the strongest, most-generalizable first):
1. **Cross-speaker / turn-boundary misattribution handling** — *(pairs with negative below; recurring high-severity)*
2. **Confident-but-externally-false claim → keep + flag** *(Don't learn AI Agents)*
3. **Asserted total > enumerated → keep total, note gap, never backfill** *(Your Roadmap)*
4. **Misspeak between two labels → resolve via a downstream number** *(Claude Code #1 — 80K÷200K=40%)*
5. **Title/headline over-claims the body → flag, never fabricate** *(Jailbroke Keylogger)*
6. **Two figures, different scopes → keep both + annotate the difference** *(Why OpenAI)*
7. **Repeated passage across distant positions → keep once, cross-reference** *(Diffusion)*
8. **Coined term vs adjacent mishearing → separate them** *(How We Automate Design)*
9. **Source discontinuity → flag the seam, don't smooth** *(Theo Browne)*
10. **Speaker's likely-wrong technical term → keep + flag, don't `[correction:]`** *(FORGET Loop — "CPU crunch")*
11. Heavily-garbled recurring proper noun → canonical form + normalization ledger *(Fable 5 guide)*
12. Garbled sentence-transition → reconstruct + flag + name the garble *(Keynote)*
13. Cited statistic + speaker's precision-hedge → keep both *(Pinecone)*
14. Conditional qualifier kept, not flattened *(Spec-driven)*
15. Cold-open/teaser montage → verbatim block flagged as stitched from later context *(Best AI agents)*
16. Authorship-boundary of a verbatim block → preserve demarcation + attribute *(Fable 5 guide)*
17. Count-vs-enumeration → keep both, flag *(Context Management)*
18. Colloquial numeric shorthand → expand + flag ("177" → 17,700) *(Could Open Source AI)*
19. List member hiding in a later example sentence → recover into the set *(New Skills v1.1)*
20. Disfluent/duplicated lead-in to a figure → resolve to the single number *(SWE 2026)*
21. Inline definition given late → hoist to first mention *(Is RAG — author did NOT recommend)*

**DROP candidates nominated:**
- **#5 "sponsor-read stripped but facts logged"** — nominated by ~9 files. ⚠️ **See §3 — the evidence contradicts this.**
- **#3 "self-contradicting figure/unit (£20bn vs $19.8bn)"** — nominated by ~5 files (Claude Code #1, Why OpenAI, Your Roadmap, Fable 5 guide, Context Management), rationale: overlaps #7 ("two nearby numbers → keep both") and the bidirectional number audit. **This is the most defensible drop.**
- #4 "corrupted diarization" — nominated by 1 (New Skills), rationale "rare in single-narrator sources." ⚠️ Contradicted: corrupted diarization hit **4 files** this batch.
- #8 "withheld identity (Lucy Letby)" — nominated by 1 (Fable 5 guide).

### Negative examples (cap 5 — every add needs a drop)

Most evals **explicitly declined** a negative swap (preferring to fix via an audit deepening). The genuine ADD candidates:
- **Cross-speaker misattribution** *(SWE 2026)* — ADD; proposed DROP #5 (offhand-joke). Highest-severity uncovered failure mode; recurs across SWE 2026 / How We Automate Design / Best AI agents / Martin Fowler.
- **Beat-dropping during a reorder** *(FORGET Loop)* — ADD; proposed DROP #5.
- **Confidentiality-hedged answer dropped** *(Diffusion)* — ADD; proposed DROP #4.

---

## §3 — Conflicts & cautions (read before touching the example sets)

**⚠️ Do NOT drop positive example #5 ("sponsor-read stripped but facts logged").** Nine evals independently nominated it for removal on the theory that "the skill's input contract assumes sponsor reads are already stripped, so #5 rarely fires." **The batch evidence directly contradicts that theory:** sponsor reads survived into supposedly-cleaned transcripts in **at least 8 files** — Cursor (*GPT 5.6*), PostHog (*Karpathy Wiki*), SERP API (*Matt Pocock*), Clerk + Infinite Red (*A proper guide Fable 5*), Statsig + Linear (*Martin Fowler*), Browserbase (*Why OpenAI*). In each case the #5 pattern is exactly what saved the embedded facts. Example #5 is **load-bearing for this corpus** — keep it. *(This is a good illustration of why the eval PROPOSES rather than auto-applies: each evaluator saw only its own transcript and couldn't see that sponsor-read leakage was systemic.)*

**⚠️ Do NOT drop positive example #4 ("corrupted diarization").** Nominated for removal as "rare," but phantom speaker-label bleed hit **4 files** (Diffusion, P(Doom)/Casey Muratori, AI investor, Martin Fowler) — the same unrelated-podcast labels ("Aaron Powell", "Trevor Burrus") recurring. Also keep.

**Most "rule fix" proposals are adherence deepenings, not new rules.** Many evaluators explicitly noted their finding was "an application miss, not a rule gap" (e.g. the Audit 6 verbatim-discipline cases already prohibited). Deepening the audit with a named concrete case is still useful (it makes the rule harder to skip), but it's lower urgency than a genuine coverage gap.

**Example-cap arithmetic.** Positives are at 8/8 and negatives at 5/5. There are ~21 positive ADD candidates competing for at most a couple of net-zero swaps. Pick by generalizability to *this* corpus (AI/tech commentary + multi-speaker interviews), not by novelty.

---

## §4 — My recommended minimal high-value set (you decide)

Ranked by leverage, all contract-compliant. This is a recommendation, not an application.

**Tier 1 — highest leverage (deepen the two audits that caught most misses):**
1. **Deepen Audit 2 (entity roster)** with the "hidden-position sweep" (2a) *and* the bidirectional "never inject an unsourced entity/gloss" case (2b). This single audit is the #1 source of real misses (~12 files) *and* the fabrication vector (Shopify/Windsurf/Anthropic). Best ROI in the whole set.
2. **Deepen Audit 1 (number audit)** with 1a–1e (cross-speaker figures, rhetorical/hypothetical figures, CTA-embedded numbers, baseline-durations, ASR-mangled number-phrases). Second-biggest miss cluster.

**Tier 2 — strong, cheap:**
3. **Deepen Audit 6** with a one-liner that names the concrete verbatim-discipline cases (narrator prose 6a; intensifiers through restructures 6b; no editorializing inside `[script:]` 6e). Mostly adherence, but high frequency.
4. **Add the Multiple-speakers heuristics (C2)** to Content rules — affirm-then-observe turn changes + second-person referents. Motivated by the most severe recurring failure (false biographical facts from flipped attribution).

**Tier 3 — worthwhile if you're editing anyway:**
5. **Audit 3 / Content-rule 3a** — "asserted total > enumerated → keep total, never backfill" (guards against fabrication under count pressure).
6. **One negative-example swap:** ADD "cross-speaker misattribution" → this is the one negative slot genuinely worth spending; DROP candidate is #5 (offhand-joke) *only if* you accept that its lesson is already covered by Content rules + Audit 4. **(Your call — several evals wanted to protect #5.)**

**On the example sets:** if you want to touch positives at all, the single defensible net-zero swap is **DROP #3 (currency) → ADD one of** {confident-but-false claim (#2 above), asserted-total-vs-enumerated (#3 above), or cross-speaker handling}. Otherwise **leave positives and negatives as-is** — and **keep #5 and #4 regardless** (§3).

**What I would NOT do:** add a 9th audit (violates the contract); drop #5 or #4; or apply the long tail of single-file positive-example candidates (they're real but low-frequency for this corpus and the cap forces hard trades).

---

## §5 — Per-file appendix

Format: **Verdict** · standout save(s) · proposal targets. (Files without a persisted `.eval.md` are marked.)

1. **A proper guide to Fable 5** — MINOR LOSS (6 pass/2 fail). *Save: caught phantom "Shop Pay"; 6-way-garbled model name → canonical + ledger.* Proposals: Content rule (REMOVE-ONLY #4 forward-looking asides), Audit 4, Audit 2 (incidental brands), Positive swaps (authorship-boundary; garbled-noun ledger; DROP #8/#3), Negative swap (declined-preferred).
2. **AI investor + engineer** — MINOR LOSS (7/8, Audit 2 fail). *Save: reconstructed corrupted diarization (Cato-podcast phantom labels); flagged contextual mis-transcription.* Proposals: Audit 2 (roster sweep + don't-inject Windsurf gloss), Content rule (`[flag:]` for outside-knowledge expansions). 0 example changes.
3. **Building Great Agent Skills** — PASS 8/8. *Save: near-homonym skills kept distinct; "Lightfurt"→leitwort flagged; tip-numbering gap surfaced.* Proposal: Audit 2 (roster bare language/framework names — "JavaScript"). *(Roster gap fixed post-hoc.)*
4. **Claude Fable 5 Bossed 20 Agents** — MINOR LOSS (8/8, 2 rhetorical clauses). *Save: "Knit 2026"→mid-2026 via source's own earlier statement.* Proposal: Content rule (prevalence/rarity/novelty characterizations are claims).
5. **Context Management masterclass** — PASS 8/8. *Save: "one of those five" vs four enumerated moves kept + flagged.* Proposals: Audit 1 (nav-vs-content number), Audit 3 (inverse count), Positive swap (count-vs-enumeration; DROP #5 — see §3).
6. **Could Open Source AI be Banned** — MINOR LOSS (7/8, Audit 1 fail). *Save: reconstructed 41-min wall-clock calc; "177"→17,700.* Proposal: Audit 1 (don't drop a member of a numeric series/figure-list).
7. **Don't learn AI Agents** — PASS 8/8. *Save: confident-but-false "MCP since Nov 2022" kept + flagged; spoken pseudocode → typed block.* Proposals: Content rule (confident-but-false; `[correction:]` vs `[flag:]` for valid-word swaps), Positive swap (confident-but-false; DROP #5 — see §3).
8. **Everything we knew — Theo Browne** — PASS (8/8 borderline). *Save: PR-triage kept as `[script:]`; flagged an abrupt topic jump.* Proposals: Content rule (scope/prevalence claims), Positive swap (discontinuity-flag; DROP #3).
9. **FORGET Loop Engineering** — MINOR LOSS (7/8, Audit 4 fail). *Save: "ZTE"/"CPU crunch" kept+flagged not corrected.* Proposals: Audit 4 (gripe vignettes), Content rule (restructuring integrity), Positive swap (likely-wrong term; DROP #5 — see §3), Negative swap (beat-dropping; DROP #5).
10. **Finally, an Open Standard (Karpathy Wiki)** — PASS 8/8. *Save: PostHog sponsor read quarantined.* Proposal: Audit 1 (don't pad an enumeration to hit a stated total).
11. **GPT 5.6 is here** — PASS 8/8. *Save: Cursor sponsor read quarantined; kept both branches of a non-deterministic behavior.* Proposals: Audit 7 (demonstrative contrasts), Content rule (isolated emphatic beat).
12. **Have Firewalls changed** — MINOR LOSS (7/8, Audit 1 fail). *Save: "good high G"→good hygiene; "$20 bill I was lit up" garbled idiom kept+flagged.* Proposals: Audit 1 (cross-speaker figures), Audit 2 (protocols/events in roster).
13. **How AI will change SWE — Martin Fowler** — MINOR LOSS (7/8, Audit 2 fail). *Save: five-vs-four-volume self-contradiction kept+flagged; reconstructed diarization; Statsig/Linear sponsor reads quarantined.* Proposals: Audit 2 (entities in self-corrections; entities in generational analogies).
14. **How I Get Fable 5 Autonomy (Harness)** — PASS 8/8. *Save: two near-identical variant titles kept distinct; thesis-undermining concession kept.* Proposals: Audit 2 (coordinated pair "Claude Code and Codex"), Positive reword/swap (variant strings).
15. **How We Automate Design** — PASS 8/8. *Save: daily→per-hour self-correction kept both; coined "human blocked loop" vs mistranscribed "closed loop".* Proposals: Content rule (banter attribution; restart Compaction-note), Positive swap (coined-term-vs-mishearing; DROP #5 — see §3).
16. **I Jailbroke Claude and Made a Keylogger** — PASS 8/8. *Save: flagged the title over-claims (no keylogger in transcript).* Proposals: Audit 3/Content rule (title/headline over-claim), Positive swap (title over-claim; DROP #5 — see §3).
17. **Is RAG Still Needed** — PASS 8/8. *Save: hoisted vector definition to first use; kept all 3 chunking strategies.* Proposal: Positive swap candidate (definition-hoist) — author did NOT recommend. 0 changes.
18. **Keynote: After the AI Hype (Richard Campbell)** — MINOR LOSS (7/8, Audit 1 fail). *Save: reconstructed garbled transition; 3 scaling numbers kept distinct.* Proposals: Audit 1 (baseline-duration phrases), Content rule (baseline-difficulty framing), Positive swap (garbled-transition; DROP #5 — see §3), Negative swap (leaned against).
19. **LIVE The wayfinder Demo** — MINOR LOSS (7/8, Audit 2 fail). *Save: never-stated author flagged not asserted; boolean 3×2=6 math kept.* Proposals: Audit 2 (livestream chat read-back entities — "OMP"), Audit 6/Content rule (garbled sub-clause flag).
20. **MIT Explains the 12 Endings** — PASS 8/8. *Save: 60,000 vs 63,000 warheads kept distinct; 12+ garbled names repaired.* Proposal: Audit 6 (narrator prose in verbatim scope). Mostly adherence.
21. **Matt Pocock's Agentic Workflow** — MINOR LOSS (7/8, Audit 1 fail). *Save: git quiz kept as verbatim Q&A; SERP API sponsor read quarantined.* Proposals: Audit 1 (host-hypothetical paired figures; host-list vs guest-shorter-figure), Negative swap (not recommended).
22. **My OpenCode Multi-Agent Workflow** — PASS 8/8. *Save: batch transcription-artifact ledger.* **No skill changes proposed.**
23. **New Skills! v1.1** — MINOR LOSS (8/8, 2 low). *Save: recovered "middleman" smell from a later sentence; author inferred+flagged.* Proposals: Audit 6 (intensifier through first→third-person), Content rule (summary-vs-enumeration), Positive swap (list-member recovery; DROP #4 — ⚠️ see §3).
24. **Pinecone Just Demoted Vector Search** — PASS 8/8. *Save: cited 85% stat + precision-hedge kept both; 98.7% welded to "no embeddings" method.* Proposal: Positive swap (stat+hedge; DROP #5 — see §3), marginal. Rule fix deferred.
25. **Should You Still Become a SWE 2026 (Hanselman)** — MINOR LOSS (6/8, Audits 2 & 4 fail + 2 speaker losses). *Save: garbled "~1,046" collapsed+flagged; "2000, I mean 2012, 2007" kept.* Proposals: Content rule (affirm-then-observe; second-person referent), Audit 4 (demoed artifacts), Audit 2 (speaker's own apps), Positive swap (disfluent figure lead-in), Negative swap (cross-speaker misattribution; DROP #5).
26. **Slow down to speed up** — MINOR LOSS (8/8 content, cosmetic). *Save: per-company internal-tool name lists kept verbatim; "6× combined" arithmetic kept.* Proposals: Audit 2 (public figure in hypothetical — Obama), Audit 6 (misspoken "trusts"→"trust"), Negative #1 in-place deepening.
27. **Even 0.1% P(Doom) (Casey Muratori)** — PASS (fixed). ⚠️ **No `.eval.md` persisted.** *Save: reconstructed corrupted diarization (Liron/Casey); removed fabricated "Shopify".* Proposals (from agent summary): Audit 2 bidirectional (output entities must trace to source; never substitute a brand for a generic noun) + a corrupted-diarization positive & negative example.
28. **L8 Principal's Agentic Workflow** — MINOR LOSS (8/8, 1 low). ⚠️ **No `.eval.md` persisted.** *Save: WezTerm/Neovim garbles kept+corrected; Karpathy resolved with both `[correction:]` and `[flag:]`.* Proposals: unspecified in agent summary.
29. **This Open Source Repo (Claude Code #1 Problem)** — PASS 8/8. *Save: 80K/200K misspeak resolved via 40% arithmetic; "deterministic/guessing game" contradiction kept.* Proposals: Audit 2 (don't inject "Anthropic" gloss), Positive swap (misspeak-via-downstream-number; DROP #3).
30. **This "Karpathy System" 701x** — MINOR LOSS (6/8, Audits 1 & 4 fail). *Save: 86,000 vs 85,000 kept+flagged; must-have numbering gap reconstructed.* Proposals: Audit 4 (candidate-target lists), Audit 1 (numbers in community CTAs).
31. **Where is the Moat** — PASS 8/8. *Save: Canva retraction kept; "S"→AWS flagged; $50/mo logged as 2 data points; "150,000 percent" kept.* Proposal: Audit 6/Content rule (don't close a truncated quote with an unmarked inferred word).
32. **Why Vibe Coding Will Break 2026** — MINOR LOSS (6/8, Audits 1 & 2 fail). *Save: dense ASR-correction log; "ADR" flagged not guessed.* Proposals: Audit 2 (attributive tech names — "React"), Audit 1 (ASR-mangled number-phrase).
33. **Why is OpenAI so much more efficient** — MINOR LOSS (5/8, Audits 2/5/6 fail). *Save: bare "565/723" resolved to per-task cost; GLM5 vs GLM5.2 token traces disentangled.* Proposals: Audit 5 (trigger-word-less causal aside), Audit 6 (no editorializing inside `[script:]`), Positive swap (two-figures-different-scopes; DROP #3), Negative swap (declined).
34. **Your Roadmap Is Why You're Losing** — PASS 8/8. *Save: "15 commandments" but 12 enumerated — kept total, noted shortfall, invented nothing.* Proposals: Audit 3 (asserted-total > enumerated, never backfill), Positive swap (same; DROP #3).
35. **The best AI agents are simpler** — MINOR LOSS (7/8, Audit 2 fail). *Save: PCI-DSS supplied but flagged as not-in-source; cold-open kept as stitched `[script:]`.* Proposals: Audit 2 (offhand comparison anchors — Figma), Content rule (guest continuation after host interjection), Positive swap (cold-open montage; DROP #5 — see §3). *(Figma roster + Alexa attribution fixed post-hoc.)*
36. **Diffusion Research in Drug Discovery** — MINOR LOSS (~4/8, Audits 2/4/7 fail). *Save: reconstructed corrupted diarization; kept 0.6-angstrom self-check calc; "that's slop" benchmark kept.* Proposals: Audit 4 (confidentiality-hedged answers), Audit 7 (appositive distinctions), Audit 2 (garbled noun in peer list; host example partners), Content rule (quote normalization), Positive swap (repeated-passage cross-ref; DROP #5 — ⚠️ see §3), Negative swap (hedged-answer; DROP #4).
37. **My OpenCode / others** — see above.

---

*Generated from the 35 `*.eval.md` reports in `AI Videos\Compacted\`. No changes have been made to the `compact-zero-loss` skill.*
