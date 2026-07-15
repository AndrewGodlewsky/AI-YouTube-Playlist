# Zero-Loss Compaction Audit — "Why is OpenAI so much more efficient"

**Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Why is OpenAI so much more efficient.txt` (339 lines)
**Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\Why is OpenAI so much more efficient.compacted.md` (310 lines)
**Skill:** `A:\Claude\AI-YouTube-Playlist\.claude\skills\compact-zero-loss\SKILL.md`

---

## Verdict: MINOR LOSS

Every number, quote, worked example, distinction, and warning survived (all ~38 figures and ~30 entities verified present in-body), but three low-severity gaps exist: two proper nouns (Tailwind, JS) live in the body yet are missing from the Named-entities roster, one causal aside (non-determinism → why traces leak) was dropped, and one reasoning-trace phrase was replaced with an editorial bracket inside a supposedly-verbatim `[script:]` block. No material or high-severity loss.

---

## Per-audit results

| # | Audit | Result | Count checked | Note |
|---|-------|--------|---------------|------|
| 1 | Number audit | **PASS** | ~38 figures (both directions) | All source numbers present; no invented/rounded output numbers. Both flagged garble-resolutions (565/723; 1,516/600) grounded and tagged. |
| 2 | Entity audit | **FAIL (low)** | ~30 proper nouns | All entities present in body, but **Tailwind** (body lines 71, 254) and **JS** (lines 137, 141) never enter the Named-entities roster/Metadata. Roster-completeness miss; no answerability loss. |
| 3 | Concept/framework completeness | **PASS** | 8 frameworks | Two-token taxonomy (each split), compaction, caching, reasoning-as-talking-to-itself, summarization/secret-sauce, grug-speak, code-golf min-maxing, cost-per-intelligence — all carry body detail, not just metadata tokens. |
| 4 | Example preservation | **PASS** | 11 examples/case studies | Deep SWE chart, dark-mode walkthrough, GPT-5.5 pricing, Skatebench, GLM5/Qwen/GPT-5.5 trick-naming, 5.4-vs-5.5 cost, 3 leaked traces, codex self-test, GLM5-vs-5.2, artificial-analysis — all with numbers intact. |
| 5 | Causal chain | **FAIL (low)** | ~12 causal links | One dropped: "there are very few things in the non-deterministic world of LLMs that are as reliable as [OpenAI] would hope… and as a result, some of these reasoning traces have leaked" — the *non-determinism → leak* mechanism. Inevitability is preserved elsewhere; the "why" is not. |
| 6 | Quote/script verbatim | **FAIL (low)** | 6 verbatim blocks | 5 of 6 blocks verbatim. In the GLM5 trace, the model's line "Nope, that is wrong." was rewritten as the editorial gloss "**[Wrong.]**" inside the `[script:]` block, and the fragment "See these weights and actually." was silently dropped under an ellipsis. |
| 7 | Distinction preservation | **PASS** | 7 distinctions | input/output, cached/uncached, reasoning/output-output, short-vs-long-context (kept as explicitly-ignored), paths-vs-histories, reasoning-output vs answer-output, cost-vs-efficiency — both sides kept. |
| 8 | Warning preservation | **PASS** | 3 warnings | "don't fixate on cost, fixate on efficiency"; "reduce thinking, not answer length"; "1M grug-speak context degrades faster" — all present with `[warning:]` tags. |

**Sponsor quarantine (per instruction, judged not penalized):** Correctly handled. Promotional framing stripped, all embedded facts preserved in the Compaction-notes block: the 85% stat, computer-use setup claim, Codex/Google-Cloud example, SDK/infra claim, search+fetch API returning HTML/JSON/Markdown, and the CTA URL. Model handling matches positive-example #5.

---

## Losses & distortions (severity-ranked)

### LOW-1 — Causal aside dropped: non-determinism explains the leaks
- **Original (lines 218–220):** "They've never leaked ever in history. Oh, is there a leak of a reasoning trace on my screen right now? Turns out there are very few things in the non-deterministic world of LLMs that are as reliable as a company like OpenAI would hope. And as a result, some of these reasoning traces have leaked."
- **Output (line 186):** keeps the setup and the "Oh, is there a leak… right now?" reversal, and later states leaks are inevitable ("No matter how hard they try… there will be leaks," line 203) — but **drops the stated cause**: LLM non-determinism is *why* the locked-down traces leak despite OpenAI's efforts.
- **What happened:** dropped (a `because`-class mechanism claim delivered as a rhetorical aside).
- **Fix:** restore the clause, e.g. append to line 186: *"— because in the non-deterministic world of LLMs, very little is as reliable as OpenAI would hope, so some traces leak anyway."*

### LOW-2 — Proper nouns missing from Named-entities roster
- **Original:** "maybe it sees that this is a **tailwind** project" (line 62); "confused as to why it assumed the project was **JS**" (line 169).
- **Output:** both appear in the body (Tailwind lines 71/254; JS lines 137/141) but neither is in the Named-entities roster (lines 266–291) or the Metadata entity line (line 9).
- **What happened:** roster under-population (the audit's own rule: "A name present in a section but missing from the roster is a miss").
- **Fix:** add `**Tailwind** — CSS framework; the example project the model detects from package.json` and `**JS/JavaScript** — the stack the model wrongly assumes in the dark-mode reasoning example` to the roster.

### LOW-3 — Editorial paraphrase + silent fragment-drop inside a verbatim `[script:]` block
- **Original (lines 307, 313):** "Nope, that is wrong." … "See these weights and actually."
- **Output (line 231):** "Nope, that is wrong." → "**[Wrong.]**"; "See these weights and actually." → dropped under "...".
- **What happened:** altered/merged — a verbatim reasoning-trace line was replaced with a reworded bracket gloss, and a fragment was elided without a marked trim, inside a block whose contract is verbatim.
- **Fix:** inside `[script:]` blocks, keep the original words ("Nope, that is wrong.") and use a bare `…` only to skip whole spans; never substitute an editorial paraphrase for the speaker's/model's actual words. (If "Nope, that is wrong." is the narrator interjecting rather than the model, split it out of the quoted block instead of rewording it in place.)

---

## Exemplary saves (things a naive summarizer would have lost)

1. **Bare unlabeled numbers resolved by narrative context, not silently — flagged.** "565 to 723" carried no unit in the source; output resolved them to per-task benchmark cost (5.5 X High = 723, 5.4 X High = 565) and tagged `[flag: attribution inferred]` with the reasoning shown (lines 169, 304). *Demonstrates: numbers with no unit get a context-derived reading + an explicit flag, never a silent guess or a drop.*
2. **Garbled two-figure attribution disentangled, not conflated.** The transcript attributes both "1,516" and "600" tokens to "GLM 5.2" (source line 322); output resolved older GLM5 = 1,516 vs GLM5.2 = 600 from the surrounding rambling-vs-terse narrative and flagged it (lines 236–238, 305). *Demonstrates: when a source misassigns two numbers to one entity, split them by narrative evidence and flag — don't average, pick-one, or repeat the garble.*
3. **Two figures that look contradictory but measure different things — kept both AND annotated as non-contradiction.** GLM5.2 is 600 tokens on skateboard-naming yet ~42,790 tokens/task on artificial-analysis; output kept both and added a note that they describe *different benchmarks*, "not a contradiction" (line 244). *Demonstrates: reconcile apparent number conflicts by identifying the differing scope rather than harmonizing to one figure.*
4. **Transcription errors corrected inline, spoken form + referent both kept.** "Opus48"→Opus 4.8, "GBD55/GBT55"→GPT-5.5, "Quen"→Qwen, "01"→o1, "codecs"→Codex, "switch dance"→switch stance — each via `[correction:]`, logged in Compaction notes (line 307). *Demonstrates: recover the intended entity without erasing what was actually said.*
5. **Exact duplicate collapsed but logged, not silently deleted.** The grug-brain repeat "Like what he had for breakfast, or if put pants on." was collapsed and the removal recorded (line 309). *Demonstrates: even legitimate dedupe leaves an audit trail.*

---

## Proposed skill improvements (PROPOSALS ONLY — not applied)

### A. Rule fixes (land in Content rules / existing audits, per Editing contract)

1. **Deepen Audit 5 (Causal chain)** — currently only lists trigger words ("because," "the reason is," …). Add: *"A cause can be delivered as a rhetorical aside or throwaway line with no trigger word (e.g. 'in the non-deterministic world of LLMs… as a result, traces leak' — non-determinism is the stated cause). Preserve the mechanism even when the outcome/conclusion is stated separately elsewhere."* — catches LOW-1.
2. **Deepen Audit 6 (Quote/script preservation)** — add: *"Inside a verbatim `[script:]`/reasoning-trace block, never substitute an editorial paraphrase or bracket gloss for the speaker's actual words ('Nope, that is wrong.' → '[Wrong.]' is a loss). Intra-block compression uses a bare `…` spanning whole clauses only; a dropped fragment still counts as elision — keep the original words or move a narrator interjection out of the quoted block."* — catches LOW-3.
3. **Entity audit (Audit 2) already covers LOW-2** — it explicitly requires rostering "a brand named inside a concessive aside, joke, or example list" and proper nouns "inside a worked/hypothetical example (a 'Shopify' used only to illustrate)." Tailwind/JS are exactly this case, so **no rule change is needed** — LOW-2 was an execution miss, not a rule gap. (Optional one-word reinforcement: add "framework/library" to the parenthetical list of example-embedded nouns.)

### B. Positive examples to add (section is at 8/8 — a swap is required)

- **Propose adding (1):** *"**Two figures that look contradictory but measure different scopes → keep both AND annotate the difference.** When one entity shows two clashing numbers (600 tokens on task A vs ~42,790/task on task B), don't harmonize or drop one — keep both verbatim and add a one-line note identifying the differing benchmark/scope so it doesn't read as a contradiction."*
- **Drop to make room:** current positive **#3** ("Self-contradicting figure/unit → keep both, tag the discrepancy," the £20bn/19.8bn currency case). Rationale for the swap being *marginal*: #3 covers a genuine unit-mismatch of the *same* fact, which the new example does not; they are adjacent but not identical. **Recommendation: only swap if maintainers judge the new scope-disambiguation pattern higher-frequency than currency mismatch; otherwise keep #3 and hold the new one.** Net-zero either way (never exceed 8).

### C. Negative examples to add (section is at 5/5 — a swap would be required)

- **Candidate:** *"**Don't editorialize inside a verbatim trace block.** Wrong: rewrite a reasoning-trace line into a bracketed gloss or drop a fragment under an ellipsis ('Nope, that is wrong.' → '[Wrong.]'; 'See these weights and actually.' → …). Right: reproduce the words exactly; use `…` only to skip whole spans, and lift a narrator interjection out of the quoted block rather than rewording it in place."*
- **Recommendation: do NOT swap.** All five current negatives are high-signal and broadly applicable; existing negative #2 already covers ellipsis-elision and silent normalization inside verbatim blocks, so this candidate is best folded into **Rule fix A.2 (Audit 6)** above rather than displacing a current negative. Net-zero, cap respected.

---

## Summary
Strong, faithful compaction: numbers, entities, quotes, examples, distinctions, and warnings are essentially complete, and the garble-resolutions/sponsor-quarantine are handled exactly as the skill intends. The only defects are three low-severity items (roster gap for Tailwind/JS, one dropped causal aside, one paraphrase inside a verbatim block). Verdict **MINOR LOSS**.
