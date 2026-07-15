# Zero-Loss Evaluation — "How I Get Fable 5-Level Autonomy With Any Model Using AI Harness Engineering"

- **Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\How I Get Fable 5 Level Autonomy with Any Model Using AI Harness Engineering.txt` (36,896 bytes, 532 lines)
- **Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\How I Get Fable 5 Level Autonomy with Any Model Using AI Harness Engineering.compacted.md` (42,880 bytes, 297 lines)
- **Size ratio:** 1.16× (compacted is larger than source — expected for zero-loss: added structure, tags, entity roster, correction/flag annotations)

## Verdict: PASS

No material information loss. Every number, worked figure, quote, script, example, distinction, and warning in the original is recoverable from the output; the sole defect is one passing-mention entity (**Codex**) that survives in the body but was omitted from the Named-entities roster — a low-severity index inconsistency, not lost content.

## Per-audit results

| # | Audit | Result | Checked |
|---|-------|--------|---------|
| 1 | Number audit | PASS | 24 distinct figures enumerated; all present, none invented |
| 2 | Entity audit | PASS* | ~40 proper nouns enumerated; all present in body; **1 roster omission (Codex)** |
| 3 | Concept/framework completeness | PASS | 12+ named frameworks; component counts (harness anatomy 5-part, .claude folder 5-part, loop 5-step) intact |
| 4 | Example preservation | PASS | 5 case studies + all inline instance-lists (10-agent pipeline, forge outputs) preserved |
| 5 | Causal chain | PASS | Token/context-limit reasoning, "no leverage," reviewer-strictness rationale all kept |
| 6 | Quote/script verbatim | PASS | 8 quoted agent prompts/UI strings verbatim; garbled researcher.md reconstructed with markers |
| 7 | Distinction preservation | PASS | brain/body, rented/owned, frontier-build/open-run, "Fable did better" all kept both-sided |
| 8 | Warning preservation | PASS | "be careful with auto mode," "do I recommend you do that? No" preserved |

\* Entity audit passes on factual recoverability but fails its own bidirectional roster cross-check on one entity (see High/Low findings).

### Number audit — enumerated (original → output)
240-listing directory ✓; "a year from now" ✓; Opus 4.8 ✓; 11 agents ✓; seven and a half minutes ✓; GPT 5.5 ✓; "21, 22 minutes" ✓; "over 22 minutes" ✓; "21 minutes... approaching 30 minutes" ✓; hundreds of thousands of tokens ✓; million-token context limit ✓; 10-agent pipeline ✓; "a few thousand bucks" ✓; seven-day free trial ✓; baked 16 more minutes ✓; "35, 37 minutes" ✓; a/b/c options ✓; five and a half minutes ✓; "cooked for 22 minutes" ✓; Homesteading 34/50, Libertarian 45/50 ✓; "vanished in three days" ✓; two calls a week ✓; four-tier/four tiers ✓; "over an hour" ✓. No output figure is ungrounded (bidirectional clean).

### Entity audit — enumerated
Fable 5, Opus, Opus 4.8, GPT, GPT 5.5, Gemini, Claude, Claude Code (Cloud Code/Claude app), Anthropic, LLM, MCP/MCPs, goose, Odysseus, Venice API, AI Captain's Academy (ACT's Academy), Cheddar Fox/Scott Graham, Safe Agentic Workflow, SAFe, Hardik Punja, GitHub, Substack, ConvertKit/Kit, VS Code, Cursor, open code/OpenCode, Apify, Netlify, Supabase, DataForSEO, Archives.gov, Coldcard wallet, Tommy, El Salvador, sovereigntyatlas.com, Jordan Erb, sovereignpreneur, sovereignty ladder / four-tier stack, sovereignty filter — **all present in body and roster.** **Codex** (original line 88 "Cloud code and codex know how to do it" → output line 95 "Claude Code and Codex know how to do it") — present in body, **absent from the Named-entities roster.**

## Losses & distortions (severity-ranked)

### LOW — Codex omitted from Named-entities roster
- **Original excerpt (line 88):** "Cloud code and codex know how to do it, but I actually recommend stealing a good one."
- **What happened:** Correctly carried into the body (output line 95, "Claude Code and Codex know how to do it") but **not added to the Named entities roster** (output lines 252–287). Per the skill's entity audit rule — "A name present in a section but missing from the roster is a miss" — this is a roster-drift miss. No factual content is lost (a reader can still answer "which tools know how to build a harness? Claude Code and Codex"); only the index is incomplete.
- **Fix:** Add to the roster: `**Codex** — named alongside Claude Code as a tool that "knows how to" build a harness from scratch.`

### LOW — "elephant in the room" restatement dropped
- **Original excerpt (line 69–70):** "So to me, this is like the elephant in the room. Fable 5 was amazing because of how it works with Cloud Code."
- **What happened:** Paraphrased/merged into the model-vs-harness section (output line 70 already states "Fable was the model... Claude Code is the harness that makes the agent so good"). The distinctive "elephant in the room" framing phrase is gone, but the underlying claim is fully preserved as a near-duplicate of an already-stated point.
- **Fix:** Optional — none required (legitimate duplicate-collapse). If the quotable phrase is wanted, append `He calls this "the elephant in the room."`

No high- or medium-severity losses found.

## Exemplary saves

1. **Two near-identical variant strings kept as DISTINCT outputs, not harmonized.** Excerpt: Substack title "I built the dream, then gave it up on purpose" vs ConvertKit title "I built the dream, then move to a suburb on purpose." The compaction preserved both verbatim as separate artifacts and explicitly logged the divergence in Compaction notes. *Demonstrates:* when a near-duplicate phrase reappears attached to a different artifact/output, it is a distinct fact — resist the summarizer reflex to collapse to one canonical string.

2. **A speaker's thesis-undermining concession kept verbatim.** Excerpt: "Fable did such a better job though. Didn't need to ask questions, didn't even need to think." (also "Now, do I recommend you do that? No — I think we should read these things ourselves.") *Demonstrates:* preserve admissions that cut against the author's own argument — the honest counter-evidence is exactly what a persuasive summary tends to sand off.

3. **Garbled proper-noun-in-quote reconstructed, not silently fixed or dropped.** Excerpt: researcher.md system prompt "Cash first... competitive signal runs life for data CO" → kept as spoken with `[correction: transcribed "Cash first"]` → Cache-first and `runs live for DataForSEO`, plus `[flag: attribution inferred]` on the garbled line. *Demonstrates:* a mangled verbatim block gets a best-reading reconstruction with explicit correction/flag markers rather than a silent rewrite or a deletion.

4. **Two nearby scores for different items kept distinct.** Excerpt: "Homesteading 34 out of 50 ship. Libertarian 45 out of 50 ship." Both preserved with their referents, not merged or averaged. *Demonstrates:* adjacent numbers describing different subjects must stay individually attributed.

5. **Emphatic profanity retained in register.** Excerpt: "you're not as fucked when the government tells Anthropic to shut down its model." Kept verbatim rather than softened. *Demonstrates:* profanity is the speaker's register, not filler.

## Proposed skill improvements

### Rule fixes (respecting the Editing contract — deepen an existing audit; land in Content rules or an existing audit)

- **Deepen Audit #2 (entity audit)** to name the coordinated-pair drop pattern, which is exactly what let Codex slip: when two entities are conjoined as jointly doing one thing ("X and Y both know how to do it," "X and Y support this"), the trailing, less-salient entity is a roster-drop risk because the reader's attention anchors on the first. Proposed insertion into audit #2, after the existing "sweep names buried mid-sentence and inside hedges/lists" clause:
  > "...including a second entity coordinated with a more salient one ('Claude Code **and Codex** know how to do it') — the trailing name in an 'X and Y' pair is a roster-drop risk; add both."
  This is a deepening of an existing audit, not a new audit, and requires no count change.

### Positive examples to add (section is at cap 8)

- **Preferred (net-zero, no swap):** reword existing positive #7 to generalize from numbers/dates to any near-duplicate token — including variant strings/titles emitted as separate artifacts. Current #7: *"Two nearby numbers/dates → keep both distinct."* Proposed reword: *"Two nearby numbers/dates/near-identical strings → keep both distinct. Amex 1965/1967; two output titles 'I built the dream, then gave it up on purpose' (Substack) vs '...then move to a suburb on purpose' (newsletter) — a summarizer collapses close variants; don't, when they attach to different facts or artifacts."* This absorbs this run's strongest new save without exceeding 8.
- **If a discrete bullet is preferred instead:** add the variant-output-strings save as a new positive and **drop current #3** ("Self-contradicting figure/unit → keep both, tag the discrepancy"). Rationale: #3's "keep both values" lesson overlaps heavily with #7, and its currency-mismatch tagging discipline is already fully covered by the Content-rules clause on self-contradicting sources. The variant-string case teaches a genuinely distinct trap (identical-looking strings, different artifacts) not otherwise represented. Net count stays 8.

### Negative examples to add (section is at cap 5)

- **None.** The only loss this run (Codex roster omission) is a fresh instance of existing negative #1 ("Don't let the entity roster drift from the body"), not a new anti-pattern — adding a near-duplicate would dilute, not sharpen. Optional (net-zero): sharpen negative #1 by appending the coordinated-pair tell to its "Right" clause: *"...a passing-mention proper noun still belongs in the roster — including the trailing name in an 'X and Y' pair (e.g. 'Claude Code and Codex')."* This keeps the section at 5.
