# Zero-Loss Audit — "AI investor + engineer discuss the current state of AI"

**Original:** `AI Videos/AI investor + engineer discuss the current state of AI.txt` (62,377 bytes)
**Compacted:** `AI Videos/Compacted/AI investor + engineer discuss the current state of AI.compacted.md` (62,231 bytes)
**Size ratio:** ~1.00 (reformat, not summary — expected for a dense interview; removed filler is offset by roster + compaction notes)

---

## Verdict: MINOR LOSS

Every number, quote, worked figure, example, distinction, and warning survives in the body, and the diarization corruption was reconstructed exemplarily — but the **Named-entities roster is incomplete** (Apple, Google-as-analogy, OpenRouter, Simon Willison, London appear in the body but not the roster) and one roster entry **injects an unsourced gloss** ("SWE-1.6 … Cognition/**Windsurf** lineage") that the source never states and that is not flagged.

---

## Per-audit results

| # | Audit | Result | Checked |
|---|-------|--------|---------|
| 1 | Number audit | **PASS** | ~55 distinct figures enumerated from source; all present in output, none invented |
| 2 | Entity audit | **FAIL** | ~90 proper nouns; 4 real entities absent from roster (present in body), 1 unsourced entity injected into roster |
| 3 | Concept/framework completeness | **PASS** | agent-lab playbook, reversal-of-bitter-lesson, AX=DX, momentum-vs-mean-reversion, dark-factories (2 levels), syllogism (3 parts), world-models — all components intact |
| 4 | Example preservation | **PASS** | 13 examples/case studies, each with full context→outcome→numbers |
| 5 | Causal chain | **PASS** | "because/leads to" links preserved (software-eats-world syllogism, 10x-unlock, distillation rationale) |
| 6 | Quote/script verbatim | **PASS** | syllogism, Good Will Hunting, RL search-terms, Gemini/Ultra, context-length quote all verbatim in `[script:]` blocks |
| 7 | Distinction preservation | **PASS** | vertical/horizontal, AX/DX, momentum/mean-reversion, agent-lab/model-lab, API/product, biosafety/security, top-20%/bottom-80% — both sides kept |
| 8 | Warning preservation | **PASS** | "don't stake your reputation," "don't underestimate them," "don't dismiss too quickly," "let's not get too excited" all kept |

**Number audit detail (enumerated, both directions):** 2025/2026; one-per-quarter; "four or five months" (OpenClaw); two–three years; every-three-months; thousands-of-tokens/sec vs <100; 100→200 tok/s + 2x; every-10x; before-2023; 60% Vercel bots; 70% Resend + 2023; "not 20 … like three"; ARR $2.5B / $2B / $2B; 1-year anniversary; coding 50%; 10→50%; billion tokens/day + $10,000/day; $200/mo; last-six-months; almost-a-year; xAI $1.2T; three-plus-years / turned-a-year; six–twelve months; $200k/yr vs $2,000; one-year-not-five; 40 companies × 10,000 employees; >10T params / two-years / three-to-five years; Flash-Pro-Ultra (3); two-trillion cap / 200-trillion / two-quadrillion; thousand-or-million-X; 4,000→million context over three years / two-years unused; 5% open-source; GLM 5.1; top-20%/bottom-80%; five-months-ago; three-to-six months; $10M; four-engineers-three-months; hundreds-of-turns; top-four-or-five. **All located in output; no figure invented, rounded, or synthesized.** (The garbled "100 to 100 … sped up to 200" was correctly resolved to 100→200; "two two trillion" → "two trillion" — both clean.)

---

## Losses & distortions (severity-ranked)

### MEDIUM — 1. Unsourced entity/gloss injected into roster ("Windsurf")
- **Original:** line 104 — *"This is both Composer 2 and uh Sweet 1.6."* The source names only Composer 2 and SWE-1.6; **"Windsurf" never appears anywhere in the transcript.**
- **Output:** roster line 332 — *"**SWE-1.6** … — a top-tier model (Cognition/**Windsurf** lineage)."*
- **What happened:** outside-knowledge vendor lineage appended to a roster entry **as fact, unflagged**. Violates entity audit #2 bidirectional clause and Negative-example 1 ("never ADD a phantom entity … an entity resolved from outside knowledge gets `[flag: attribution inferred]`, not a silent insertion").
- **Fix:** drop "Windsurf," or write `(Cognition/Windsurf lineage) [flag: attribution inferred]`.

### MEDIUM — 2. Named person dropped from roster (Simon Willison)
- **Original:** line 579 — *"this is a kind of a strong DM slash **Simon Willison** term."*
- **Output:** present in body (line 264) and the section `[entity:]` tag (line 263), **but absent from the Named-entities roster** (lines 315–376).
- **What happened:** roster/body drift — a real named person indexed nowhere in the roster.
- **Fix:** add a roster line — *"**Simon Willison** — credited (with "DM"/[DHH?]) for the 'dark factories' term."*

### LOW — 3. Analogy-pair proper nouns dropped from roster (Apple, Google)
- **Original:** line 229 — *"the same pushback that … I had on **Apple versus Google**."*
- **Output:** in body (line 130); "Apple" is **not** in the roster (Google appears only via the Gemini/Google entries).
- **What happened:** comparison-pair names not swept into roster (entity audit #2 requires idiom/analogy names).
- **Fix:** add "Apple (mean-reversion analogy, 'Apple vs Google')" to the roster; ensure Google is rostered in its own right.

### LOW — 4. Platform name dropped from roster (OpenRouter)
- **Original:** line 559 — *"somewhat objective **open router** stats on … what people choose in the free market."*
- **Output:** in body (line 255) as "OpenRouter," **not in roster.**
- **Fix:** add "**OpenRouter** — free-market model-usage stats source (price-adjust needed)."

### LOW — 5. Geography marker dropped from roster (London)
- **Original:** line 20 — *"I just came back from **London**, where we did AIE Europe."*
- **Output:** in body (line 46), not in roster (entity audit #2 says sweep "throwaway … geography markers").
- **Fix:** note London under the AIE Europe roster entry.

### LOW — 6. Unflagged outside-knowledge expansions (MSL, Alex Wang)
- **Original:** "MSL" (line 279), "Alex Wang" (line 279).
- **Output:** "MSL **(Meta Superintelligence Labs)**" (line 152/355) and "Alex Wang **[Alexandr Wang]**" (line 356) — plausible resolutions, but supplied from outside knowledge without `[flag: attribution inferred]`.
- **Fix:** append the flag, or keep the expansion in brackets and flag once in Compaction notes.

**No substantive claim, number, quote, worked figure, causal link, distinction, warning, or example was dropped or paraphrased away.** All five body-level items above are recoverable from the body, so the "answer any factual question" test still passes; the failures are roster-index completeness + one injection.

---

## Exemplary saves (what a naive summarizer would have lost)

1. **Diarization reconstruction.** The source is polluted with "Aaron Powell," "Trevor Burrus," etc. bled in from an unrelated (Cato Institute) podcast. The compaction identified the true two-speaker set, attributed every turn by content, tagged the hand-offs `[flag: attribution inferred]`, and quarantined the bogus labels in Metadata + Compaction notes. *Demonstrates: reconstruct the real speaker set from corrupted diarization; never propagate phantom people or split one speaker's argument (generalizable).*
2. **Contextual (non-lexical) mis-transcription flagged, not silently rewritten.** Line 466 *"I'm the most **ethical** person on my team"* reads as "most cloud-pilled/AI-forward" from context; the output kept the spoken word and added `[correction: … context implies "cloud-pilled/AI-forward"]` + flag rather than laundering it. *Demonstrates: when a correctly-heard word is contextually wrong (not a phonetic mishearing), preserve it and flag the semantic reading — don't overwrite (generalizable).*
3. **Garbled proper-noun table with spoken-form + correction.** "recognition→Cognition," "Lagora→Legora," "multa Ubal→Malte Ubl," "Cerebrus→Cerebras," "Fay Feiley→Fei-Fei Li," "Google Hunting→Good Will Hunting," etc. — each kept as heard with an inline `[correction:]`. *Demonstrates: never silently fix or drop a misheard name; keep both forms (generalizable).*
4. **Live-garble arithmetic reconstructed.** "100 to 100 … sped up to 200 tokens per second … only 2x faster" → cleanly rendered 100→200 = 2x, with the 10x-unlock point intact. *Demonstrates: repair obviously-corrupted live math to the only coherent reading while keeping the speaker's numeric point (generalizable).*
5. **Cluster of nearby-but-distinct figures kept separate.** ARR trio ($2.5B / $2B / $2B for three companies), $200k-vs-$2,000 SaaS build, 60% bot traffic, 70% Resend default, 10→50% penetration — none conflated. *Demonstrates: adjacent figures for different facts stay distinct, never merged (generalizable).*
6. **Argument-bearing analogy preserved verbatim as a `[script:]` block.** The "software eats the world → coding agents eat software → therefore coding agents eat the world" syllogism and the Good Will Hunting analogy kept word-for-word. *Demonstrates: quotable reasoning that encodes the thesis is verbatim material, not filler (generalizable).*

---

## Proposed skill improvements (PROPOSALS ONLY — not applied)

### Rule fixes (deepen existing audits / Content rules; no new audit)

Both failure types are **already governed** by existing rules (entity audit #2 bidirectional clause; Negative-example 1). These are adherence gaps, so the fix is to make audit #2 harder to skip by naming the exact shapes that were missed:

- **Deepen Entity audit (#2), roster-completeness sweep** — extend the list of "buried" mention sites to include: *comparison/analogy pairs (e.g. "Apple vs Google"), platform/stat-source names cited in passing (e.g. "OpenRouter stats"), and a person credited jointly with a garbled co-name (e.g. "DM / Simon Willison").* Add the concrete miss to the existing enumeration so the compactor pattern-matches it.
- **Deepen Entity audit (#2), bidirectional clause** — add a concrete counter-example to the existing "don't inject an unsourced entity or gloss" sentence: *"e.g. do not append a vendor/lineage gloss to a roster entry ('SWE-1.6 → Cognition/Windsurf lineage') when the source named only the model; if added from outside knowledge, mark `[flag: attribution inferred]`."* This mirrors the existing "Guerrilla Marketing author" example in Negative-example 1 and reinforces it at the audit step where roster entries are written.
- **Content rules (`[flag:]` discipline)** — add a one-liner: *an outside-knowledge expansion of an acronym or short name (MSL → "Meta Superintelligence Labs," Alex Wang → "Alexandr Wang") is an inferred resolution — bracket it AND flag it once, don't state it bare.*

### Positive examples to add — **0 (section is full at 8; no swap warranted)**

The strongest novel candidate this run is save #2 (contextual mis-transcription kept-and-flagged, "ethical" → "cloud-pilled"). It is genuinely good, but it overlaps the existing Positive-example 1 (garbled-noun handling) and the Content-rules marking discipline, and none of the current 8 is weaker enough to justify a swap. Recommend **no change**; hold #2 as the first candidate if a future run frees a slot.

### Negative examples to add — **0 (section is full at 5; both anti-patterns already covered)**

- The "Windsurf" injection is already covered by **Negative-example 1** ("never ADD a phantom entity … 'Guerrilla Marketing author' the source didn't give … outside knowledge gets `[flag: attribution inferred]`, not a silent insertion").
- The roster-drift misses (Apple/OpenRouter/Simon Willison/London) are already covered by **Negative-example 1** ("cross-check the roster against every body mention — a passing-mention proper noun still belongs in the roster").

Adding either would duplicate an existing entry. Recommend **no change**; the leverage is in the audit-deepening above, not a 6th negative example.
