# Zero-Loss Evaluation — "Why Vibe Coding Will Break Your 2026 Projects  #NEWIT"

**Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Why Vibe Coding Will Break Your 2026 Projects  #NEWIT.txt` (341 lines, single narrator lecture)
**Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\Why Vibe Coding Will Break Your 2026 Projects  #NEWIT.compacted.md`
**Skill:** `A:\Claude\AI-YouTube-Playlist\.claude\skills\compact-zero-loss\SKILL.md` (8 audits; Positive examples 8/8 full; Negative examples 5/5 full)

---

## Verdict: MINOR LOSS

The compaction is unusually thorough — every example, quote, causal chain, distinction, and warning survives, and the ASR-correction handling is exemplary — but two enumerable items slipped: the proper noun **React** never made it into the Named-entities roster (it survives only in the body), and one garbled number ("feet plus years") was silently dropped instead of preserved-and-flagged.

---

## Per-audit results

| # | Audit | Result | Checked | Note |
|---|-------|--------|---------|------|
| 1 | Number audit | **FAIL** | ~31 numeric items | All survive except line 259 "feet plus years" (garbled number-phrase dropped, not flagged). Reverse direction clean — no invented/rounded figures. |
| 2 | Entity audit | **FAIL** | ~28 proper nouns | All survive in body + roster except **React** — present in body (compacted L28, L231) but absent from Metadata entities (L9) and the Named-entities roster (L244–267). Reverse direction clean — no phantom entities; "ADR" correctly flagged not fabricated. |
| 3 | Concept/framework completeness | PASS | ~25 concepts | Component counts match: agentic loop (4: plan/execute/test/correct), tiered context (3: global/feature/task), spec-operator (3 areas), spec→test→code cycle, ontology+taxonomy, hard/soft constraints all intact. |
| 4 | Example preservation | PASS | 11 examples | All 11 case studies preserved with full context→action→numeric outcome, and re-indexed in "Examples & case studies." |
| 5 | Causal chain | PASS | — | "because the scale wall," lost-in-the-middle → agent forgets spec, soft-tool-for-hard-requirement → security leaks, etc. all retained. |
| 6 | Quote/script verbatim | PASS | 4 quoted spans | Karpathy "sent shockwaves…", "throw text at an LLM and hope for the best," "not an engineer. You are a hobbyist," spec→test→code cycle all verbatim. |
| 7 | Distinction preservation | PASS | ~7 distinctions | vibe vs spec, hard vs soft, chat- vs orchestration-centric, code-as-truth vs spec-as-truth, writer vs architect, syntax vs architectural alignment, prompt-engineer vs agentic-systems-engineer — both sides kept. |
| 8 | Warning preservation | PASS | ~8 warnings | "manually editing… you've already lost," "don't just dump the whole codebase," "if your tool can't tell you why… not a true SDD tool," "don't fall for the AI-magic trap," spec-drift/overspecifying all kept. |

**Audits passed: 6/8.**

---

## Losses & distortions (severity-ranked)

### MEDIUM — React missing from the entity roster
- **Original excerpt (line 4):** "The agent hallucinated a legacy library version, broke your **React** state synchronization, and introduced a race condition that wasn't there before."
- **What happened:** React is correctly **preserved in the body** (compacted L28 and example-index L231), so no factual answer is lost — but it is **absent from the Metadata "Named entities" line (L9) and from the Named-entities roster (L244–267)**, which list every other framework/library (Zod, Pydantic, Terraform, Python, TypeScript, etc.). This is precisely the "roster drifts from the body" miss the entity audit exists to catch. React reads as a modifier ("React state synchronization"), so it was swept past.
- **Fix:** Add to Metadata entities and the roster, e.g. `**React** — frontend library; the agent broke "React state synchronization" in the opening disaster.`

### LOW — garbled number-phrase "feet plus years" dropped
- **Original excerpt (line 259):** "they use their **feet plus years** of experience to define the constraints, edge cases, and data contracts that the agent must respect."
- **What happened:** Output (L184) keeps "they use their **years of experience**," dropping the quantity. "feet plus" is a plausible ASR corruption of an "X-plus years" figure. The number audit is bidirectional and requires every source number to survive; a garbled one should be preserved in spoken form and flagged, not silently normalized away. It is also not listed in the Compaction-notes correction log.
- **Fix:** Preserve as `their [correction: transcribed "feet plus"] years of experience` with a `[flag: attribution inferred]` noting the quantity is unrecoverable — rather than deleting it.

---

## Exemplary saves (handling a naive summarizer would lose)

- **Dense ASR-correction discipline at scale.** Every misheard proper noun is kept in spoken form with the referent supplied inline — `Andrej Karpathy [correction: transcribed "Andred Carthy"]`, `Claude Code [correction: transcribed "Clog Code"]`, `AWS Kiro [correction: transcribed "a WS Kiro"]` — and a consolidated correction log sits in Compaction notes. *Demonstrates: fix-and-flag, never silently launder or drop a garbled entity.*
- **Unresolvable tool name flagged, not guessed.** Line 282's "Claude Code or ADR" is kept as `ADR [flag: attribution inferred]` with an explicit note that the intended tool is unclear. *Demonstrates: an ambiguous named entity is preserved with a hedge rather than fabricated or deleted.*
- **Garbled quantified spec-values recovered with the spoken form retained.** "reduce CLS to unjure.1" → `"reduce CLS to under 0.1" [correction: transcribed "unjure.1"]`; "CA 2.1AA" → `WCAG 2.1 AA`. *Demonstrates: numeric/standard tokens buried in ASR noise are reconstructed, not skipped.*
- **Two same-valued but distinct 40% figures kept separate.** The opening "rewrote 40% of core middleware" and the trenches "rewritten 40% of the codebase" are preserved as two separate events rather than merged. *Demonstrates: identical numbers attached to different facts stay distinct.*

---

## Proposed skill improvements (PROPOSALS ONLY — not applied)

### Rule fixes (deepen existing audits / Content rules — no new audit)

1. **Entity audit (#2) — deepen to catch framework/library names used attributively.** Current text sweeps "names buried mid-sentence and inside hedges/lists" but a reader still missed **React** because it functions as a *modifier* ("React state synchronization"), not a noun in its own clause. Append to audit #2: *"Sweep technology names used attributively/as adjectives (e.g. 'React state', 'Redux store', 'a Postgres index') — the head noun hides the entity. A framework named only as a qualifier still belongs in the roster."*

2. **Number audit (#1) — deepen to cover garbled/partially-transcribed quantities.** Append: *"A number-phrase mangled by ASR ('feet plus years' for a plausible 'X-plus years', 'a couple hunge') must be preserved in spoken form with `[correction:]`/`[flag: attribution inferred]` — never silently normalized to a number-free paraphrase ('years of experience'). If the quantity is unrecoverable, keep the spoken token and flag it; do not drop it."*

### Positive examples to add — **0 of 3**
The section is full (8/8) and both candidate saves from this run (garbled-proper-noun correction; uncertain-attribution flag) are already directly covered by existing Positive #1 ("Garbled/misspoken proper noun → keep the spoken form + mark the referent") and #2 ("Tentative/uncertain attribution → preserve the hedge + `[flag: attribution inferred]`"). None of this run's saves is stronger or more general than an existing entry, so **no swap is warranted.**

### Negative examples to add — **0 of 2**
The section is full (5/5). The React roster-drift miss is already squarely covered by existing Negative #1 ("Don't let the entity roster drift from the body… a passing-mention proper noun still belongs in the roster") — this run is evidence the rule needs enforcement, not a new anti-pattern. The dropped-number miss is better handled by the number-audit deepening above than by consuming a capped negative slot. None of this run's anti-patterns is stronger than the current 5 (roster drift, softened profanity, dropped framework-extension, dropped concession, dropped argument-bearing joke), so **no swap is warranted.**

---

*Evaluation performed against the skill's 8 mandatory audits with full enumeration of numbers and proper nouns in both directions (source→output and output→source).*
