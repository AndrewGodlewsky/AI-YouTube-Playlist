# Zero-Loss Evaluation — "Karpathy System could 701x your AI Workflows"

**Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\This “Karpathy System” could 701x your AI Workflows (86,000 GitHub Stars!).txt` (24,841 bytes)
**Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\This “Karpathy System” could 701x your AI Workflows (86,000 GitHub Stars!).compacted.md` (25,810 bytes; ratio ≈ 1.04× — a short transcript, structure/tags add bulk)

---

## Verdict: **MINOR LOSS**

Every core number, entity, quote, framework, and worked example survives verbatim, but one enumerated options-list inside live-example 2 (five improvable cold-email targets, including "how many people actually buying your product") was dropped, plus one quantitative claim ("12 hours a day") buried in a community CTA.

---

## Per-audit table

| # | Audit | Result | Count checked |
|---|-------|--------|---------------|
| 1 | Number audit | **FAIL (low)** | 30 distinct figures enumerated; 29 present, 1 dropped ("12 hours a day") |
| 2 | Entity audit | **PASS** | 24 proper nouns enumerated; all present in body + roster |
| 3 | Concept/framework completeness | **PASS** | 3-file system (3/3 roles), 6-point fit criteria (3+3), evolutionary loop, meat-computers framing, master prompt — all complete |
| 4 | Example preservation | **FAIL (med)** | Applicable-assets list (13 items) ✓, 3 live examples ✓, IQ baseline ✓ — but the example-2 "improve X, Y, or Z" targets list dropped |
| 5 | Causal chain | **PASS** | "because," feedback-loop rationale, keep-if-better/revert logic all preserved |
| 6 | Quote/script verbatim | **PASS** | meat-computers, Karpathy goal/usage/reply, Tan, Lütke, Claude intro/fit-check, cold-email + Facebook instructions — all verbatim |
| 7 | Distinction preservation | **PASS** | cold vs warm list, must-have vs nice-to-have, smarter→keep vs worse→revert, objective-vs-no-measure all intact |
| 8 | Warning preservation | **PASS** | "stay human and don't spam," scoring file locked so AI can't tamper, list-fatigue caution all kept |

---

## Losses & distortions (severity-ranked)

### 1. MEDIUM — dropped enumerated options list in live-example 2
- **Original (line 226):** "you can now use auto research to improve something like your **email bodies**, your **email deadlines** [likely "headlines"], or just overall your **click-through rate**, your **reply rate**, or **how many people actually buying your product**."
- **What happened:** Dropped. The compacted example 2 (lines 119–126) covers only *subject-line* testing on 24-hour open rate. The generic "test email titles and body content… reply rate" appears in the separate applicable-assets bullet (line 90), but this distinct five-item enumeration of improvable targets — and specifically the **purchase-count metric** ("how many people actually buying your product") — appears **nowhere** in the output. Per audit 4, each named item in a bare instance-list is itself an example to keep.
- **Fix:** In Example 2, restore the list: "auto research can improve email bodies, email headlines [transcribed "deadlines"], click-through rate, reply rate, or purchase count."

### 2. LOW — dropped number inside a community CTA
- **Original (line 240):** "come and join our private community… for people like me or even our top AI researcher who is in the group **12 hours a day** helping people out."
- **What happened:** The whole line was removed as a promotional CTA. Legitimate under REMOVE-ONLY rule 5 — *except* that rule and the number audit both say to **extract any factual/quantitative claim embedded in a CTA**. "12 hours a day" is a specific figure and was not preserved; the number audit is bidirectional and demands every source number survive.
- **Fix:** Either keep the figure in a Compaction-notes line ("community pitch claims their lead researcher is present 12 hours/day") or consciously log it as an intentionally-dropped promo number. Silent deletion of a number is the tell.

*(Minor, non-loss note: "bidding the ones that do bad" (line 246) rendered as "kill the ones that do badly" — a reasonable reconstruction of "binning," not a loss.)*

---

## Exemplary saves (generalizable handling a naive summarizer would lose)

- **Title-vs-body figure conflict kept + flagged.** "86,000 GitHub Stars" (title) vs "85,000" (body, twice) → both preserved, `[flag: attribution inferred]`, logged in Compaction notes. → *Two conflicting figures for the same fact: keep both, never harmonize.*
- **Two same-valued but distinct numbers kept apart.** "11% faster" (image result) AND "another 11% improvement in its IQ" both retained rather than collapsed to one 11%. → *Repeated identical values for different framings are separate facts.*
- **Garbled proper nouns kept as-heard + real referent appended.** `Andrej Karpathy [transcribed "Andre Caparthy" / "Andre Kaparthi"]`, Lütke, Garry Tan, Chamath — never silently corrected, never dropped. → *Transcription-error proper-noun discipline.*
- **Audience in-joke preserved as an entity.** "grab your Slovakian flag" survives in the roster. → *A throwaway proper noun in an intro still belongs in the entity roster.*
- **Self-numbering gap resolved and flagged.** Source labels must-haves 1–3 then jumps to "Number six"; output reconstructs 3 must-haves + 3 nice-to-haves as 4/5/6 with `[flag: attribution inferred]`. → *Reconstruct an implied enumeration; flag rather than silently renumber.*
- **True back-to-back duplicate removed with a note.** The repeated "MiniChat/Mini Chat for DM marketing" line (lines 238–239) collapsed to one, logged in Compaction notes. → *Exact duplicate removal is documented, not silent.*
- **Speaker's self-correction kept verbatim.** "He didn't use IQ, but I've used it just to keep it simple." → *A clarifying self-correction is content, not filler.*

---

## Proposed skill improvements (PROPOSALS ONLY — not applied)

### Rule fixes (deepen existing audits / Content rules)

1. **Deepen Audit 4 (Example preservation)** to catch *option/target* lists in demo narration, not only "for example" lists: add — *"An 'improve/optimize/test X, Y, or Z' list of candidate targets or metrics inside a walkthrough is an instance-list; keep every item even when similar items appear generically elsewhere in the doc — a generic mention in another section does not discharge the specific enumeration (e.g. an example-2 'email bodies, headlines, CTR, reply rate, purchase count' list)."* This is the check that would have caught Loss #1.

2. **Deepen Audit 1 (Number audit)** to sweep numbers inside self-promotional CTAs: add — *"Numbers hide inside subscribe/community/join CTAs ('our researcher is in the group 12 hours a day'). A quantitative claim in a CTA is a fact to extract per REMOVE-ONLY rule 5 — quarantine it in Compaction notes rather than deleting it with the CTA."* This would have caught Loss #2. (Fits the existing bidirectional/hidden-number framing of Audit 1; no new audit needed.)

### Positive examples to add
**None.** The strongest saves here (title-vs-body conflict, transcribed proper nouns, passing-mention entity) are already covered by current positive examples #3 (self-contradicting figure/unit → keep both + tag), #1 (garbled proper noun → keep spoken form + mark referent) and #7 (two nearby numbers → keep both), and by negative #1 (roster drift). Section stays at 8; no swap justified.

### Negative examples to add
**None (handle via the Audit 4 rule fix instead).** Loss #1 ("dropped an options list because the items appear generically elsewhere") is real, but the Negatives section is full at 5 and every current entry is high-signal and generalizable; this anti-pattern is better lodged as the Audit 4 deepening above than by evicting an existing negative. If a swap were forced, the weakest candidate is negative #5 (offhand-joke/analogy) — but it remains broadly useful, so no swap is recommended.
