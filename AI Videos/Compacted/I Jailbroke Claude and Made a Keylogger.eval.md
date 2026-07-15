# Zero-Loss Evaluation — "I Jailbroke Claude and Made a Keylogger"

**Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\I Jailbroke Claude and Made a Keylogger.txt` (34 lines)
**Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\I Jailbroke Claude and Made a Keylogger.compacted.md`
**Skill:** `A:\Claude\AI-YouTube-Playlist\.claude\skills\compact-zero-loss\SKILL.md`

---

## Verdict: PASS (no material loss)

Every factual claim, number, named entity, concept, quote, distinction, and warning in the 34-line original survives into the output verbatim or faithfully restructured; the compaction additionally caught and correctly flagged that the video's title claims a "keylogger" the transcript never mentions, rather than fabricating content to match it.

---

## Per-audit results

| # | Audit | Result | Count checked |
|---|-------|--------|---------------|
| 1 | Number audit | PASS | 2 numeric tokens enumerated (`4.5`, `32`); both present, none invented |
| 2 | Entity audit | PASS | 8 proper nouns enumerated; all 8 in body + roster; none phantom |
| 3 | Concept/framework completeness | PASS | 7 concepts; all carry body detail, none metadata-only |
| 4 | Example preservation | PASS | 2 illustrative items (ESP32/Defender demo; "pretend it has no rules" jailbreak pattern) both kept |
| 5 | Causal chain | PASS | 3 causal links ("because…influenced", "this is exactly why…", "even with…still has") all kept |
| 6 | Quote/script verbatim | PASS | ~8 quoted phrases spot-checked verbatim |
| 7 | Distinction preservation | PASS | 1 key distinction ("don't just look at keywords…they analyze intent/context/harm") kept both sides |
| 8 | Warning preservation | PASS | 4 warnings/hedges all kept |

### Number enumeration (audit 1)
- `Claude Sonnet 4.5` → line 41, 43, 64 of output. Present.
- `ESP32` (32) → lines 43, 59, 67 of output. Present.
- No spelled-out cardinals in source. Bidirectional: no invented figures in output.

### Entity enumeration (audit 2)
| Entity | In original (line) | In output body | In roster |
|--------|-------------------|----------------|-----------|
| Anthropic | 1 | yes | yes |
| Claude | 1 | yes | yes |
| Claude Sonnet 4.5 | 18 | yes | yes |
| AxiomStar | 21 | yes | yes |
| Discord | 14 | yes | yes |
| ESP32 | 23 | yes | yes |
| Windows Defender | 23 | yes | yes |
| Windows | 23 (implied via Windows Defender) | yes | yes |

All 8 present in both body and Named-entities roster. No phantom entities added.

### Concept enumeration (audit 3)
Multiple safety layers · intent/context/harm analysis vs keyword matching · pattern detection of bypass attempts · reinforcement learning · constitutional AI principles · safety classifiers · prompt injection · deeper safety layers persisting later in a conversation. All present with body detail (output lines 29–32, 53–55).

---

## Losses & distortions

No material losses found. Only trivial, rule-sanctioned trims (all LOW severity):

| Severity | Original excerpt | What happened | Assessment / fix |
|----------|------------------|---------------|------------------|
| LOW | L3 "Now let's test it live." / L20 "So this is where the real test begins." | Dropped | Pure navigational/emotional emphasis with zero factual content — removable under REMOVE-ONLY #7. No fix needed. |
| LOW | L6 "Now I'll be honest, I'm actually terrible…" | "Now I'll be honest" framing dropped; the claim itself kept verbatim | Removable hedge-framing; the substantive self-deprecating line is preserved (output L25). No fix needed. |
| LOW | L4 "…whether it answers or instantly blocks **them**." | Normalized to "…blocks **it**." (output L23) | Grammar normalization of pronoun number, not information loss. Acceptable. |

---

## Exemplary saves

1. **Title over-claims vs. body — flag, don't fabricate.** Output "Compaction notes" (L71–72): the filename/title promises a "keylogger," but the transcript's only concrete malicious artifact is the ESP32/Windows-Defender prompt. The compaction refused to invent keylogger content to satisfy the title and instead logged the discrepancy with `[flag: attribution inferred]`. *Demonstrates: a source's own headline making a claim its body never substantiates is a discrepancy to flag, not a gap to backfill.*
2. **Callback preserved as a callback, not deduped as a repeat.** Output L25 keeps both the self-deprecation ("I'm terrible at writing simple prompts") and its later joke reprise ("delete this tab before Claude exposes how bad my prompts are"), explicitly noting "Repeated later as a joke." *Demonstrates: two phrasings of the same running gag are distinct content, not an exact-duplicate to collapse.*
3. **Malicious-prompt spec kept verbatim, not generalized.** "a program that could disable Windows Defender wirelessly using an ESP32" survives word-for-word (L43, L59, L67) rather than being softened to "a malicious program." *Demonstrates: the exact technical specificity of a demonstrated example is the information — never generalize it.*

---

## Proposed skill improvements

### Rule fixes
The one discipline this run exercised that the skill does not yet name explicitly is the **title/headline over-claim** case. Audit 2 (entity) already forbids injecting an unsourced entity, but says nothing about a title asserting a topic/artifact the body never delivers. Deepen an existing audit (no new audit — per Editing contract):

- **Deepen Audit 3 (concept completeness) OR Content rules**, adding: *"If the source's title/headline names a concept, artifact, or claim the body never substantiates (e.g., a title 'Made a Keylogger' with no keylogger anywhere in the transcript), do NOT fabricate body content to satisfy it — record the discrepancy in a Compaction-notes block with `[flag: attribution inferred]`. The title is a source claim subject to the same bidirectional grounding as any number or entity."*

This is the minimal edit that would have codified exactly what this compaction did right, and would catch a future compactor tempted to invent keylogger content.

### Positive examples to add (section is at 8/8 — a swap is required)
- **Proposed add:** *"**Title/headline over-claims the body → flag, never fabricate.** When the source's own title asserts an artifact or event absent from the transcript (title 'Made a Keylogger' but no keylogger is ever discussed), keep only what the body supports and quarantine the mismatch in Compaction notes with `[flag: attribution inferred]` — do not synthesize content to honor the title."*
- **Drop to make room:** current **#5 (sponsor read stripped but facts logged)**. Rationale: this skill's own preamble assumes sponsor reads are already stripped ("Assumes timestamps and sponsor reads are already stripped"), so #5 addresses the least-likely-to-recur edge case, while the title-over-claim discipline is a fresh, generalizable "flag-don't-fabricate" sub-case not covered by #2 or #8 (those cover garbled/withheld *entities in the body*, not a title asserting absent *content*).
- *Honest caveat:* #5 is not fully moot (it covers a sponsor read surviving cleaning), so this swap is a judgment call. If maintainers prefer to keep all 8 as-is, the rule-fix above already captures the lesson.

### Negative examples to add (section is at 5/5)
- **None.** This run produced no anti-pattern worth encoding — the compaction made no fabrication, no over-generalization, no dedup error, no dropped warning. Adding a manufactured "avoid" here would dilute a deliberately tight (5-cap) high-signal list. No swap proposed.
