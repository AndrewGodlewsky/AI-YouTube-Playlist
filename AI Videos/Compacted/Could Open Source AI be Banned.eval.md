# Zero-Loss Evaluation — "Could Open Source AI Be Banned"

**Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Could Open Source AI be Banned.txt` (637 lines, single narrator transcript)
**Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\Could Open Source AI be Banned.compacted.md` (336 lines)
**Skill:** `A:\Claude\AI-YouTube-Playlist\.claude\skills\compact-zero-loss\SKILL.md`

---

## Verdict: **MINOR LOSS**

The compaction is exceptionally thorough — every concept, causal chain, quote, distinction, warning, worked calculation, and proper noun survives, with garbled entities correctly resolved-and-flagged rather than laundered or dropped. The only defects are three low-weight dropped numbers (`3-bit`, and the illustrative alternatives `three hours` / `7 p.m.`), which technically fail the bidirectional number audit but carry near-zero informational stakes. Nothing conceptual, causal, or verbatim was lost.

---

## Per-audit results

| # | Audit | Result | Checked | Notes |
|---|-------|--------|---------|-------|
| 1 | Number audit | **FAIL** | ~90 numeric facts | 3 misses: `3-bit` (initial quant he ran, line 19); `three hours` + `7 p.m.` (line 422, kept only "seven hours"); garbled live `~20` tok/s reading (line 562) not surfaced. All other ~90 numbers present and grounded; no invented/rounded figures. |
| 2 | Entity audit | **PASS** | ~55 proper nouns | Every proper noun present in body **and** roster. No phantom entities injected; outside-knowledge additions (Daniela Amodei, Groq) correctly `[flag: attribution inferred]` / `[correction:]`. |
| 3 | Concept/framework completeness | **PASS** | 11 concepts | KV-cache "free context" myth, test-time-compute scaling, low-activated-param MOE, tragedy-of-commons, next-token-predictor-needs-harness, ensemble safety vote (5–6 small models), sleeper-agent triggers, MTP/draft, NVFP4, encryption→AI export analogy — all carry body detail, not just metadata tokens. |
| 4 | Example preservation | **PASS** | 13 examples | All present in body and indexed in the Examples table (NSA tool-call, GPT-2, sleeper-agents, 41-min calc, exploit-bench chart, price comparisons, memory math, Hermes/Minion demo, messenger/screenshot workflow). |
| 5 | Causal chain | **PASS** | ~8 chains | Tragedy-of-commons cycle preserved as a 6-step numbered chain; Open Router uptime-irrelevance, degrade-not-crash, prison→chilling-effect all intact. |
| 6 | Quote/script verbatim | **PASS** | 6 quotes | Rudd "broke into almost all of our classified systems, not in weeks, but in hours"; red-team walk-back; "That is Dario"; "just simply a next token predictor…"; sleeper-agents title — all verbatim. |
| 7 | Distinction preservation | **PASS** | ~7 distinctions | 4-bit/8-bit/full-precision, GGUF vs VLLM/SG Lang, Hermes vs Minion, 900s-timeout vs token-count-timeout, offensive-vs-defensive-tools gloss — both sides kept. |
| 8 | Warning preservation | **PASS** | ~6 warnings | KV-cache trap, Together AI refund complaint, "come and take it → prison" chilling effect, "correct me if I'm wrong" hedges preserved. |

---

## Losses & distortions (severity-ranked)

### MEDIUM
1. **Dropped number: the initial `3-bit` quant.**
   - Original (line 18–19): *"the other day I was running the 2-bit GLM5.2 just to see. …because I initially was running the **3-bit**, and if you've ever run these GGUFs…"*
   - Output: Section 2 discusses 2-bit / 4-bit / 8-bit / 1-bit / 16-bit but **never mentions 3-bit**. Confirmed absent by grep.
   - What happened: **dropped**. A distinct member of his quantization-ladder journey (3-bit → 2-bit) vanished.
   - Fix: add "(he'd initially been running the **3-bit**)" to the quantization-journey sentence in §2.

### LOW
2. **Dropped illustrative alternatives: `three hours` and `7 p.m.`**
   - Original (line 422): *"never be told come back in seven hours or **three hours** or whatever, come back at **7 p.m.**"*
   - Output (line 202): *"never be told come back in seven hours."*
   - What happened: **merged/trimmed** — two of the three rhetorical alternatives dropped. Low stakes (they illustrate the same point) but they are literal numbers, so the number audit fails.
   - Fix: keep the full list — "come back in seven hours or three hours, come back at 7 p.m."

3. **Garbled live tok/s reading `~20` not surfaced.**
   - Original (line 562): *"and then also doing one and one, like the **20**, like normally I'm getting 40 plus on the two-bit."*
   - Output (line 237): renders the "27" as ~2.7s and says "he's surprised," but the `20`-ish live reading itself isn't stated.
   - What happened: **paraphrased away** inside heavily-garbled live demo commentary. Genuinely ambiguous source; very low stakes.
   - Fix: optional — note "(the live readout looked ~20 tok/s, well under his usual 48)".

*(No high-severity losses. No conceptual, causal, quote, distinction, or warning losses found.)*

---

## Exemplary saves (things a naive summarizer would have lost)

1. **Worked wall-clock calculation kept whole with the arithmetic reconstructed.** Output line 173: *"At ~40 tokens/second … 100,000 tokens: '100 divided by 40 … divided by 60. So yeah, 41 minutes.' [100,000 ÷ 40 = 2,500 s ÷ 60 ≈ 41.7 min]."* — *Demonstrates: preserve messy spoken math AND annotate the full computation, don't collapse to the result.*
2. **Rule-of-thumb memory math preserved verbatim as a formula.** Output line 213: *"80 billion parameters … 8-bit precision, you need 80 gigs … at 4-bit … 40 gigabytes."* + roster gloss "bytes ≈ params × bits/8." — *Demonstrates: a speaker's back-of-envelope sizing rule is reusable IP; keep the numbers and the derived rule.*
3. **Live self-correction / misidentification retained instead of silently fixed.** Output line 183: the Fable-vs-OpenAI dark-mode mix-up and "Opus 4.8 and Fable 5 tied" correction. — *Demonstrates: a speaker correcting themselves in real time is information about confidence, not filler to clean away.*
4. **Colloquial numeric shorthand resolved with an inline note.** Output line 239: *"'177 [i.e. 17,700] is not terrible.'"* plus a Compaction-note. — *Demonstrates: when a speaker truncates a figure colloquially ("177" for 17,700), expand it AND flag the expansion rather than keeping a bare wrong-looking number or dropping it.*
5. **Cluster of garbled proper nouns each kept-as-heard + resolved.** `Dario Amade [correction: Amodei]`, `straight horror → Strait of Hormuz`, `Grok [correction: likely Groq]`, `Quen → Qwen`, `he K6 [flag: attribution inferred]`. — *Demonstrates: never silently fix or delete a misheard name; preserve the spoken form and append the referent with the right marker.*
6. **Withheld identity flagged, not fabricated into the body.** "his sister" → Daniela Amodei carried parenthetically with `[flag: attribution inferred]`, hedge preserved. — *Demonstrates: resolve an unnamed subject from outside knowledge only as a flagged aside, never assert it as if the source said it.*

---

## Proposed skill improvements

### Rule fixes (respect Editing contract — deepen an existing audit / Content rules)

**Deepen Audit 1 (Number audit).** It already sweeps host asides and runs bidirectionally, but it missed (a) a single member dropped from an *enumerated technical ladder* (`3-bit` inside a 8/4/3/2/1-bit series) and (b) *illustrative alternative figures* in a rhetorical list ("seven hours or three hours … 7 p.m."). Add one sentence:

> *"When the source enumerates a series of technical settings or a rhetorical list of figures (bit-widths, versions, prices, 'seven hours or three hours'), every member is a distinct number — keep each; dropping one member while retaining its neighbors is a silent loss, even when the members illustrate the same point."*

This is the single edit that would have caught all three losses in this run, and it lands inside an existing audit per the Editing contract.

### Positive examples to add (section is FULL at 8)

- **Candidate:** *"Colloquial numeric shorthand → expand + flag. When a speaker truncates a figure ('177' meaning 17,700, 'a buck forty' meaning $1.40), restore the full number and mark it (`177 [i.e. 17,700]`) rather than keeping the bare shorthand or dropping it."* (from exemplary save #4 — genuinely novel handling not covered by any current positive.)
- **Cap decision:** the current 8 are all strong and this run's other saves duplicate existing coverage (worked math ≈ #6, garbled proper noun ≈ #1, withheld identity ≈ #8). **Net recommendation: 0 additions** unless maintainers want the shorthand pattern in — in which case add the candidate and **drop current #5 (sponsor-read facts-logged)**, which is the weakest fit for this pipeline since the skill explicitly assumes sponsor reads are already stripped before compaction.

### Negative examples to add (section is FULL at 5)

- **Candidate anti-pattern:** *"Don't drop one member of a numeric series or rhetorical figure-list. Wrong: keep 2/4/8-bit but silently omit the 3-bit he also ran; keep 'seven hours' but drop 'three hours … 7 p.m.' Right: every enumerated bit-width, version, or alternative figure is its own number — keep them all."*
- **Cap decision:** the existing 5 negatives are all high-signal and distinct. This anti-pattern is better handled by the Audit-1 deepening above (a rule, not a few-shot). **Net recommendation: 0 additions** — fold it into the number audit instead of consuming a negative-example slot. If maintainers prefer a few-shot, the weakest current negative to swap would be #2's ellipsis-intensifier sub-clause, but that is not recommended.

---

## Summary line

MINOR LOSS: 3 low-weight numbers dropped (`3-bit`, `three hours`/`7 p.m.`, a garbled `~20` tok/s reading); all 55+ entities, 11 concepts, 13 examples, causal chains, verbatim quotes, distinctions, and warnings preserved with exemplary garbled-entity handling. Fix = one deepening sentence in the number audit.
