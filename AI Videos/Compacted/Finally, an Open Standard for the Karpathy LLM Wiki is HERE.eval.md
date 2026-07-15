# Zero-Loss Audit — "Finally, an Open Standard for the Karpathy LLM Wiki is HERE"

**Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Finally, an Open Standard for the Karpathy LLM Wiki is HERE.txt` (212 lines, single narrator)
**Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\Finally, an Open Standard for the Karpathy LLM Wiki is HERE.compacted.md` (181 lines)
**Auditor stance:** adversarial, loss-until-proven-otherwise.

---

## Verdict: PASS (no material loss)

Every number, named entity, quote, example, distinction, and warning in the source survives into the output; the only defect is one low-severity over-specification (the terminal demo's "four commands" was enumerated as four discrete steps when the source clearly narrates only three), which preserves the stated count and is a defensible reading — not information loss.

---

## Per-audit results

| # | Audit | Result | Checked |
|---|-------|--------|---------|
| 1 | Number audit | PASS | 10 distinct numeric facts enumerated, all present, none invented |
| 2 | Entity audit | PASS | 25 proper nouns enumerated, all present in body + roster, none injected unsourced |
| 3 | Concept/framework completeness | PASS | 12+ named concepts, all carry body detail (no metadata-only tokens) |
| 4 | Example preservation | PASS | 6 examples/case studies, all preserved with full context |
| 5 | Causal chain | PASS | All "because"/"for good reason"/"so that" links preserved |
| 6 | Quote/script verbatim | PASS | Key quotes reproduced verbatim (query, MCP analogy, "counterintuitive" line) |
| 7 | Distinction preservation | PASS | 7 distinctions, both sides kept |
| 8 | Warning preservation | PASS | "But this isn't enough" + "don't dismiss it for being minimal" flagged |

### Number audit — enumeration (original → output)
1. "A couple of months ago" (L1) → L24 ✓
2. "40,000 stars" (L5) → L26 ✓
3. "two things" standardized (L34) → L48 ✓
4. "a million reasons" (L19) → L39 ✓
5. "GPT 5.5" (L79) → L70/L166 ✓
6. "Opus 4.8" (L79) → L70/L166 ✓
7. "two layers of indexing" (L136) → L101 ✓
8. "two [different] sections" (L142/144) → L111 ✓
9. "four videos" (L146) → L112 ✓
10. "four commands in total" (L177) → L129 ✓
Reverse check: no number in the output is ungrounded in the source.

### Entity audit — enumeration (all present in body + Named-entities roster)
Andrej Karpathy (all 4 garbled forms preserved) · LLM wiki · GitHub · gist · Google · Open Knowledge Format/OKF · Gemini · GPT · Claude · GPT 5.5 · Opus 4.8 · MCP · RAG · Supabase auth ("superbase auth") · YAML · spec.md · README · Obsidian · Notion · PostHog (all 3 misspellings) · Archon · Cole · PIV loop · context engineering · CLI. **25/25 present.** Reverse check: no phantom entity injected; the two inferred glosses ("Cole" = narrator; "product analytics" descriptor for PostHog) are handled — the first carries `[flag: attribution inferred]`, the second is a fair paraphrase of "analytics for everything."

### Sponsor-read handling (original L81–96, PostHog) — judged PRESERVED
The compaction did NOT delete the unstripped sponsor read; it quarantined every embedded fact into a "Compaction notes" block (L73–79) with promotional framing/CTAs stripped. All ten factual claims survive: analytics/debug/test-rollout purpose; used in Archon (open-source AI coding harness builder); daily reliance; "install with AI" button; single-command wizard = "senior engineer" in minutes; custom data views; Archon dashboard; drill-down to individual runs + individual parameters; "analytics for everything"; "production is the time where you can't be flying blind… observability… PostHog is the best." This is a correct application of the skill's "factual claim inside a CTA is not removable" rule.

---

## Losses & distortions (severity-ranked)

**LOW — terminal-demo command count over-enumerated (distortion, not loss)**
- Original (L177–184): "it ran **four commands in total**. So, first of all, it decided to read the Cole AI coding index… based on the index… let's take a look at the concepts here. And then from the concepts… it's like context engineering. Let's read the concept of context engineering." → three discrete drill actions are narrated (read index → read concepts → read context engineering), yet the narrator states "four."
- Output (L129–133): enumerates **four** discrete steps by splitting "landing on context engineering" (a decision) from "read the context engineering concept" (an action).
- What happened: structure *added* to reconcile the stated count with the narrated actions — the source never enumerates a fourth command.
- Fix: keep the stated total ("four commands") but do not fabricate a discrete sub-step the source didn't enumerate; present the three narrated actions and note that the source states four total without itemizing the fourth. Preserves both the number and the acknowledged gap.

**LOW — "product analytics" gloss on PostHog (minor added descriptor)**
- Output L75 labels PostHog "a product analytics + observability tool." The source says "understand how users are actually using your application," "analytics for everything," and "observability" but never the phrase "product analytics."
- Verdict: acceptable paraphrase, grounded in source; noted only for completeness. No fix required.

No high- or medium-severity losses were found.

---

## Exemplary saves (preservation a naive summarizer would have lost)

1. **Sponsor read quarantined, not deleted** (L73–79). A naive summarizer drops sponsor segments wholesale; this one stripped the pitch but logged all ten embedded factual claims in a labeled Compaction-notes block. *Demonstrates: a factual claim inside a CTA is not removable — strip framing, keep facts.*
2. **One entity, many garbled spellings → normalized once, variants preserved** (L159 "Andrej Karpathy [transcribed 'Andre Carpathi'/'Carpathi'/'Harpothes'/'Carpathy']"; L174 same for PostHog's 3 forms). *Demonstrates: when a transcript mangles the same proper noun repeatedly, resolve to the true entity and list every spoken variant once — never silently fix, never drop.*
3. **Inferred narrator identity flagged, not asserted** (L4, L176: "Cole" resolved as the narrator with `[flag: attribution inferred]` because only the first name appears, inside his own example query). *Demonstrates: when identity is implied but never stated outright, keep the described detail and flag the inference rather than presenting it as source-stated fact.*
4. **Exact-duplicate collapse done correctly** (source L149–150 repeat verbatim "I don't actually have a list of each one of the individual files because I'm just gonna have the agent"). The output states it once. *Demonstrates: true verbatim duplicates are the one thing safe to merge — distinct from paraphrase-merging, which loses information.*

---

## Proposed skill improvements (PROPOSALS ONLY — not applied)

### Rule fixes (deepen an existing audit / Content rules; no new audit)

**Deepen Audit #1 (Number audit).** Append a clause covering stated-total-vs-enumerated-items:
> …never invent, round, or synthesize a figure — **and when the source states a total ("four commands," "three reasons") but narrates fewer discrete items than the total, preserve the stated total as-is; do NOT pad or split the enumeration to reconcile the count. Keep the items actually described and let the count stand (mirror Audit #3's "keep the count and the acknowledged gap, never backfill").**

This is the single rule that would have caught the one distortion in this run. It lands in an existing audit, respecting the Editing contract (no 9th audit).

### Positive examples to add — **0 of 0–3**
The section is **full at 8/8**. This run's strongest saves each duplicate an existing entry's *handling*: the sponsor quarantine → current #5; the multi-spelling proper-noun normalization → current #1; the inferred-narrator flag → current #8. None is stronger than the example it mirrors, so no add and no swap is warranted. (Candidate considered and rejected: "same entity misspelled ≥3 different ways → normalize once, list all variants" — a marginal generalization of #1, not a distinct enough win to displace anything.)

### Negative examples to add — **0 of 0–2**
The section is **full at 5/5**, and every current entry targets a *dropping/softening* failure. The only anti-pattern this run surfaced — "don't pad an enumerated demo to hit a stated count" — is (a) low-severity, (b) an *additive/fabrication* failure class rather than a dropping one, and (c) already fully addressed by the proposed Audit #1 deepening above. It is not strong enough to displace any of the five current high-signal "don't drop X" anti-patterns, so no swap is proposed. Encoding it as a rule (above) rather than a negative example is the higher-leverage placement.
