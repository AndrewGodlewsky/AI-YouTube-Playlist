# Zero-Loss Audit — "LIVE The Wayfinder Demo"

**Original:** `A:\Claude\AI-YouTube-Playlist\AI Videos\LIVE The wayfinder Demo.txt` (947 lines)
**Compacted:** `A:\Claude\AI-YouTube-Playlist\AI Videos\Compacted\LIVE The wayfinder Demo.compacted.md` (251 lines)
**Skill:** `A:\Claude\AI-YouTube-Playlist\.claude\skills\compact-zero-loss\SKILL.md` (Positive examples: 8/8 full; Negative examples: 5/5 full; 8 audits)

---

## Verdict: MINOR LOSS

An unusually strong, near-verbatim compaction that survives all substantive audits; the only real defect is one dropped audience-named entity ("OMP") plus a handful of trivially garbled Q&A fragments — nothing that changes a factual answer about the substance.

---

## Per-audit table

| # | Audit | Result | Checked |
|---|-------|--------|---------|
| 1 | Number audit | PASS | ~32 numeric facts enumerated; all present, none invented (bidirectional clean) |
| 2 | Entity audit | **FAIL** | ~52 proper nouns enumerated; 1 genuine miss ("OMP") |
| 3 | Concept/framework completeness | PASS | 6 frameworks; all components intact (boolean-math 3×2=6→3, agent stack 3 layers, decision-vs-impl tickets) |
| 4 | Example preservation | PASS | All worked examples + UI-variant instance-lists kept in full |
| 5 | Causal chain | PASS | "because"/"the reason being" chains preserved (enum expansion, defer-monorepo, audit blocker) |
| 6 | Quote/script verbatim | PASS | Both dictations, destination reframe, render-ticket answers, audit-blocker text all verbatim |
| 7 | Distinction preservation | PASS | boolean-vs-enum, footage-vs-shell, grilling-vs-design ticket, local-vs-lambda all kept |
| 8 | Warning preservation | PASS | "don't need caption editing", "no backfill/migrate", "no dead time", misalignment warning all kept |

### Number audit detail (source → output, all confirmed present)
about an hour (L4) · Opus 4.8 (L48) · 150k smart zone (L101) · medium effort (L136) · GPT 5.6 (L165) · nine-ticket breakdown (L160/192/203) · three open tickets (L208) · four research tasks (L214) · four sessions/workers (L241/258) · three Booleans / 3×2=6 / six states / three states (L302-304) · 45 minutes (L331) · 60k tokens (L335) · 20x max single subscription (L397) · ticket 1266 (L606) · 200k (L672/674) · six out of nine (L701) · 10 minutes (L795) · five minutes (L853/858) · eight out of nine (L863) · 1,000 closed tickets (L889) · six subtasks (L898) · 5,000 lines (L900) · 50/50 (L180) · Fable 5 (L254). **No invented/rounded figures in output.**

### Entity audit detail
~52 proper nouns swept (Wayfinder, Grill Me, CVM, schema.ts, videos table, TikTok/TikTok API/Content Posting API, YouTube Shorts, Instagram, Twitter, Opus 4.8, Fable/Fable 5, GPT 5.6, Sonnet, Claude Code/Claude AI/Claude agents, Codex, ChatGPT, remotion/mycomp/remotion lambda, Total TypeScript Monorepo/Repos.ts, OBS, WhisperFlow, Whisper, Herder, VS Code, WSL, Stream Deck, Buffer, Dropbox, Zapier, GitHub/GitHub Actions, caveman, open code, open spec, Aukra/"Awkward" IDE, prototype skill, domain modeling, to spec/2PRD, to tickets, code review skill, "writing great skills", "improve code-based architecture", ask mat, AI Hero, AFK agent, Twitch, Sky, Powell, fuzzy; geographies Turkey/Pakistan/Germany/Italy/Belgium/Mexico/Uzbekistan). **All present except OMP (L85).**

---

## Losses & distortions (severity-ranked)

### MEDIUM
1. **Dropped entity "OMP".**
   - Original (L85): *"Using it in OMP, nice."*
   - Output: absent from body and Named-entities roster.
   - What happened: **dropped** — an audience member's named tool/environment acronym the streamer acknowledged. Entity audit is strict and bidirectional; a passing proper noun in the live chat still belongs in the roster.
   - Fix: add `OMP` to the Named-entities roster (with `[flag: attribution inferred]` on its role, since the source gives no gloss — "an environment/tool an audience member reported using Wayfinder in").

### LOW
2. **Dropped phrasing "core in-scope pillar."**
   - Original (L144): *"It's definitely a core in scope pillar of this spec, and there's already prior art in the Total TypeScript Monorepo for handling it."*
   - Output: the fact (render pipeline is in-scope + prior art) survives in the render section, but the emphatic "core in-scope pillar" framing is **dropped/merged**.
   - Fix: add the phrase to the render-pipeline section — it's quotable scope-commitment wording.

3. **Dropped Q&A joke/aphorism.**
   - Original (L194-196): *"Why does it seem that my LMs take me for a walk around the houses? … Just stay in your seat, I would say."*
   - Output: **dropped** entirely.
   - What happened: low factual content (dismissive quip), but it is a reusable aphorism ("stay in your seat" ≈ keep the model on task) that the skill's own rules say not to cut as filler.
   - Fix: one bullet in the parallel-sessions/lead-vs-junior area, or accept as trivial.

4. **Garbled audit-blocker tail flattened.**
   - Original (L836): *"Privacy drop down with no default, grade out disable top bloody L."*
   - Output (L172): *"…privacy dropdown with no default, grey-out/disable [certain options]."*
   - What happened: **altered/merged** — "top bloody L" (likely "top-level") was silently reinterpreted to "[certain options]" without a `[flag: attribution inferred]`. Resolving a garbled fragment is fine, but the skill requires flagging it, not silently laundering.
   - Fix: render as `grey-out/disable [flag: attribution inferred — "top bloody L"; likely "top-level"]`.

5. **Dropped garbled fragment "Declarative partial updates."**
   - Original (L913): *"I'm gonna slow you down, Powell. Declarative partial updates."*
   - Output: "Powell" kept; "Declarative partial updates" **dropped**.
   - What happened: an ambiguous read-aloud fragment; low value. Acceptable to drop, but strictly should be kept-and-flagged rather than silently removed.
   - Fix: optional — keep with `[flag: attribution inferred]` or note in Compaction notes.

*Trivial (not counted):* "Much more clear, sorry" (L250 self-correction), "going to Belgium… just for fun not for work" personal aside (geography itself is preserved).

---

## Exemplary saves (things a naive summarizer would have lost)

1. **Never-stated author identity resolved but flagged, not asserted.** Output L4: creator named as *"Matt Pocock [flag: attribution inferred] (name never stated on-stream; inferred from 'ask mat skill', AI Hero, and the Total TypeScript monorepo references)."* — Demonstrates: resolving an outside-world identity via converging clues while keeping it out of the body as fact. Generalizable.
2. **Garbled term kept verbatim AND flagged.** Output L201: *"To spec seal is identified as high risk… [flag: attribution inferred] ('to spec seal' appears garbled… likely refers to the 'to spec' step)."* — Demonstrates: don't guess-and-replace a garbled token; preserve it and annotate the likely referent.
3. **Live typo captured with a correction tag.** Output L112: *"TikTok CreationFlow → corrected to 'TikTok creation flow' [correction: streamer mistyped 'CreationFlow'/'TickTok']."* — Demonstrates: a self-made live typo, not just a transcription mishearing, still earns an explicit `[correction:]`.
4. **Scattered countdown numbers collated without dropping any.** Output L197 gathers the time-boxing (about an hour → 45 min → 10 min → 5 min) and progress (six of nine → eight of nine) into one coherent statement, every figure intact — a summarizer typically keeps only the last.
5. **Full boolean math preserved verbatim.** Output L92 keeps "three Booleans… 3×2 = six possible states… literally three possible states" rather than collapsing to "enums are cleaner."

---

## Proposed skill improvements (PROPOSALS ONLY — not applied)

### Rule fixes (deepen an existing audit / Content rules — no new audit)

- **Deepen Audit 2 (Entity audit)** to explicitly sweep live-chat / Q&A proper nouns. Append to the audit: *"In livestream/AMA transcripts, sweep proper nouns the host merely reads back or acknowledges from audience chat (a tool, editor, or acronym an audience member says they use — e.g. a bare 'OMP') — these sit outside the narrator's own sentences and are the easiest entity to skip. A passing chat-named tool still belongs in the roster; if the source gives no gloss, add it with `[flag: attribution inferred]` on its role rather than dropping it."* This would have caught loss #1.
- **Content rules / Audit 6 reinforcement (garbled-fragment flagging):** the existing rule already says "never silently disambiguate," but loss #4 shows a garbled *sub-clause inside a kept quote* being reinterpreted without a flag. Add to the garbled-source Content rule: *"This applies to garbled sub-clauses inside an otherwise-verbatim block too — replacing 'top bloody L' with a clean gloss still needs an inline `[flag: attribution inferred]`, not a silent swap."* Catches loss #4.

### Positive examples to add
- **None required (section is full at 8).** The strongest saves here (never-stated identity #1, garbled-term-flagged #2) are already well-represented by current positive examples #8 (withheld identity → flag, don't fabricate) and #1 (garbled proper noun → keep + mark). No candidate is strong enough to justify displacing a current entry. If maintainers want the live-typo nuance (save #3) captured, the cleanest option is to *deepen current positive example #1* in place (append: "…and a speaker's own live-typed mistake, e.g. `TikTok creation flow [correction: mistyped 'CreationFlow']`, gets the same `[correction:]`") rather than adding a 9th example.

### Negative examples to add
- **None required (section is full at 5).** The OMP drop (loss #1) is precisely the failure current negative example #1 already prohibits ("drop a name mentioned only in passing or inside an aside / example list"). The gap is coverage of *live-chat* mentions, which is better addressed by deepening Audit 2 (above) than by spending a capped negative-example slot. No existing negative example is weak enough that swapping it for a chat-entity variant would be a net gain — recommend leaving all 5 in place.
