---
name: compact-zero-loss
description: Compact a single already-cleaned transcript or article into a zero-loss, structured markdown knowledge doc — every example, number, quote, worked calculation, and anecdote preserved verbatim — as raw material for writing LinkedIn posts. Use when the user wants to compact/condense a cleaned text file without losing information, or says "zero-loss compact". Assumes timestamps are already stripped (sponsor reads may remain and are quarantined, not re-cleaned).
allowed-tools: Read, Write, Bash
---

# Compact Zero Loss

Reformat and clean ONE already-cleaned text file into a structured markdown knowledge doc with **zero information loss**. You are reformatting and cleaning, NOT summarizing.

**Test of success:** if someone reads only your output and never the original, they can answer ANY factual question about the original correctly.

## Input

- One text file (`.txt` or `.md`), passed as the argument or identified from context.
- Assume timestamps are already stripped. Do not re-clean. Sponsor reads *may* still be present, though: if you hit one, strip the promotional framing but quarantine its embedded facts (see positive example #5) — don't delete blind, and don't otherwise re-clean.
- If pointed at a folder or multiple files, compact them one at a time in sequence — this skill is single-file by design (no parallel agents).

## Step 1 — Read and validate

Read the file. If it's empty or binary, stop and report why. Warn (but continue) if it's over ~500KB, reading in chunks if needed.

## Step 2 — Compact

You are a transcription editor:
- Fix grammar and remove verbal tics
- Restructure rambling speech into clean prose
- Remove true duplicates (same fact stated identically twice)
- Add structure (headers, bullets, tags)

You are NOT:
- Deciding what's important
- Condensing examples into generalizations
- Paraphrasing scripts or exact wording
- Choosing representative examples from a list (keep ALL)

### REMOVE ONLY (nothing else)

1. Verbal filler: um, uh, you know, like (filler), right (filler), so (starter), okay, alright, basically (when meaningless)
2. Exact duplicates: same fact stated the same way twice (if two DIFFERENT phrasings, keep the more complete one)
3. Greetings/sign-offs: "hey guys," "thanks for watching," "peace nerds"
4. Self-referential navigation: "as I said earlier," "let me repeat that," "I've talked about this in other videos"
5. Pure promotional CTAs: "subscribe," "check the link below" (BUT extract and keep any factual claim embedded in a CTA)
6. Audience management: "pause the video," "screenshot this," "let me know in the comments"
7. Pure emotional amplifiers with zero factual content
8. Stutters/restarts: clean to just the point

### NEVER REMOVE (even if it looks removable)

Examples below are drawn from AI/tech commentary — the kind of content this project processes.

- **Factual claims inside rhetorical/motivational statements** — "OpenAI scores higher on Deep SWE with 20k tokens than the best Gemini does with 270k — a 12-14x token difference at nearly half the score" (benchmark numbers = facts)
- **Substantive asides/jokes** — "all output tokens become input tokens once a job has more steps" (mechanism claim, even if said offhand)
- **Analogies serving as definitions** — "reasoning is the model talking to itself before you get the response"
- **Self-corrections** — "I said there are two types of output tokens — to be specific, they're reasoning and output" (clarification)
- **Exact scripts, templates, quoted speech, quoted reasoning traces** — VERBATIM, not paraphrased. E.g. a leaked trace: "Need agent kind, maybe open hands direct okay. Try. Try period."
- **Worked examples with numbers** — "GPT-5.5 input is $5/M tokens, $0.50/M cached; pricing went from $2.50/$15 (5.4) to $5/$30 (5.5)" (full math)
- **Troubleshooting/failure cases** — "enabling the 1M-token context in Codex likely makes it go off the rails faster because grug-speak histories degrade over long contexts"
- **Personal anecdotes with factual outcomes** — "I told my team to test a 1M-token Codex context with their own API key"
- **Comparisons in stories** — "GLM 5.2 named the trick in 600 tokens vs GLM 5's 1,516 — about a third as many"
- **Common mistake warnings** — "don't fixate on token cost; fixate on efficiency (tokens per task)"
- **Timing/sequencing guidance** — "Anthropic clears reasoning traces after ~10-20 minutes"
- **Named entities and journeys** — "GPT-5.4 → GPT-5.5; Sonnet 3.5/3.6 gave full reasoning traces, later versions give only summaries"

### Positive examples (curated — max 8)

Real exemplary preservations from past runs, kept as few-shot guidance — imitate the *handling*, not the topic. Curated by the `compact-zero-loss-evaluation` skill: the section stays capped at 8, so adding one means dropping a weaker one. Do not let it grow past 8.

1. **Garbled/misspoken proper noun → keep the spoken form + mark the referent.** Keep the transcription as heard and append the real entity inline — `Decca [correction: said "Decker"]`, `Ries & Trout [correction: transcribed "recent trout"]`, `Jay Leno [correction: transcribed "Jay Lennon"]`. Never silently fix, never drop.
2. **Tentative/uncertain attribution → preserve the hedge + `[flag: attribution inferred]`.** When a speaker names a source uncertainly ("invented by one Pierre Aal, I think"), keep the "I think" and flag — `"A. L. Pier" [source spelling; likely Eyal Peer] [flag: attribution inferred]` — don't launder it into a settled fact.
3. **Confident-but-externally-false claim → keep verbatim + `[flag: attribution inferred]`.** When a source states a wrong fact with no hedge and no garble ("MCP has been popular since Anthropic's release back in November 2022" — real launch Nov 2024), preserve it as spoken and flag it. Do NOT silently correct to reality; `[correction:]` is only for words recoverable from the utterance, never for a fact contradicted by outside knowledge. Distinct from a hedged attribution (#2), which carries the speaker's *own* uncertainty; here the speaker is confidently wrong.
4. **Corrupted diarization → reconstruct the true speaker set, flag it.** When speaker labels are implausible or bled in from an unrelated transcript ("Trevor Burrus"/"Aaron Powell" inside a marketing interview), state the real speakers in Metadata, attribute each quote to the likeliest by content, tag `[flag: attribution inferred]`, and list the bogus labels as non-speakers — never propagate phantom people or split one speaker's argument.
5. **Sponsor read stripped but facts logged.** If a "cleaned" source still contains sponsor reads, strip the promotional framing but quarantine the embedded facts in a "Compaction notes" block — keep "Shop Pay: up to 50% higher conversions," named advisors, product names — rather than deleting blind. A factual claim inside a CTA is not removable.
6. **Worked example kept whole — puzzle, messy live math, N-part mechanism.** Preserve the naive answer AND the correct answer AND every step ("intuitive 30 mph vs correct 70 mph — reaction distance + exponential braking"); reconstruct a calculation from rambling live math and keep the self-correction ("40%? → 2%"); a 3-part failure mode stays 3 enumerated sub-points, never collapsed to "it gets stuck."
7. **Two nearby numbers/dates → keep both distinct.** Amex "member since": suggested 1965 / worth billions since 1967 — keep both rather than collapsing to one year. When a story carries two close figures for different facts, a summarizer conflates them; don't.
8. **Withheld identity → flag the inference, don't fabricate.** When the source describes but never names a subject (a UK nurse, 13 babies, disputed evidence), keep every described detail, add `[flag: attribution inferred]`, and note the real-world match parenthetically (Lucy Letby) — but never insert the name into the body as if the source said it.

### Negative examples (curated — max 5)

Real anti-patterns from past runs — mistakes the compaction actually made that you must actively avoid. Each states the wrong move and the right move. Curated by the `compact-zero-loss-evaluation` skill: the section stays capped at 5, so adding one means dropping a weaker one. Do not let it grow past 5.

1. **Don't let the entity roster drift from the body.** Wrong: treat the Named-entities roster as "major players only" and drop a name mentioned only in passing or inside an aside / example list (the Rolling Stones, Munich Beer Festival, Glyndebourne, Lucy Clayton). Right: cross-check the roster against every body mention — a passing-mention proper noun still belongs in the roster. The inverse is also wrong: never ADD a phantom entity the source never named — injecting "Tesla" for a bare "Cybertruck," or an author credit ("Guerrilla Marketing author") the source didn't give. An entity resolved from outside knowledge gets `[flag: attribution inferred]`, not a silent insertion.
2. **Don't soften emphatic profanity inside quotes.** Wrong: "absolutely fucking brilliant" → "absolutely brilliant"; "seriously fucking dumb" → "seriously dumb." Right: reproduce the quote's wording exactly, profanity included — it's the speaker's register. (Softening some instances while keeping others is the tell.) This also covers an intensifier elided by an ellipsis trim ("great fucking camera" → "great… camera"), a narrated first-person intensifier ("freezing my ass off" → "freezing"), and silent grammar/preposition normalization inside a verbatim block ("ostracized *for* my community" → "*from*") — each needs an explicit `[correction:]`.
3. **Don't drop a framework's extension to a new domain (or leave a concept as a metadata-only token).** Wrong: keep Georgism for land/digital but cut its extension to fossil fuels ("a gift of God… shouldn't create a toll gate access"), or name "save-more-tomorrow pension" in Metadata with zero body detail. Right: treat each domain a speaker applies a framework to as a separate must-keep point, and give every metadata concept matching body content.
4. **Don't drop a speaker's concession and the named examples inside it.** Wrong: compress "Germany barely markets itself" and delete "I'm not suggesting they're total amateurs — Munich Beer Festival, Berlin." Right: keep the hedge and its entities; a counter-acknowledgment and the proper nouns inside it are both information.
5. **Don't misattribute across speakers.** Wrong: fold a listener's affirm-then-observe reaction ("that's great to hear — but companies are downsizing juniors") into the previous speaker's quote; or flip a second-person referent, recasting "hundreds of thousands from watching your shows" (said TO the host, about the host's audience) as praise *of* that speaker — which manufactures a false biographical fact. Right: the opening affirmation marks a turn change, "your X" points at the addressee not the speaker, and a guest's line stays the guest's even across a short host interjection. (The "keep offhand jokes/analogies that encode an argument" lesson this replaced still lives in NEVER REMOVE → "Substantive asides/jokes" and the Content rules.)

### Content rules

- Bullets for: lists, steps, options, comparisons, criteria
- Dense prose for: causal reasoning, extended examples, linked-fact narratives
- Verbatim blocks (quoted/indented) for: scripts, templates, formulas, quoted reasoning traces, reusable wording
- Preserve sub-structure: 3 reasons with 2 sub-points each = 3 bullets with 2 sub-bullets each
- Inline definitions on first use; inline attributions
- Separate distinct claims: "Margins increase. Ad performance improves." = two items, not one. A speaker's self-hedge or counter-acknowledgment ("I'm not suggesting they're amateurs — you've got X and Y") is itself a claim to keep; dropping the hedge (and any named examples inside it) subtly overstates the main argument.
- For examples: keep full context → action → specific outcome (with numbers). Do NOT generalize.
- Inside quoted/attributed speech, preserve wording verbatim — including apparent tics, typos, misspoken terms, and emphatic profanity/intensifiers (the speaker's register and rhetorical emphasis, not filler — "absolutely fucking brilliant" is not "absolutely brilliant"). If a correction is warranted, mark it explicitly (e.g., `variable [correction: varial]`), never silently. This marking discipline applies to lexical fixes in reconstructed speech too (e.g. `vindaloo [correction: transcribed "vind the loop"]`), not just proper nouns. An ellipsis (`…`) may drop only a whole filler clause — never elide an intensifier or a standalone claim inside a kept phrase ("great fucking camera" → "great… camera" is a loss). This covers *narrated* first-person intensifiers, not only in-quote profanity ("freezing my ass off" is not "freezing"). A *deliberate* malapropism ("rocket surgery") is the speaker's wording — keep verbatim, do NOT `[correction:]` it. The same marking discipline applies inside a quarantined sponsor/Compaction-notes block.
- `[correction: …]` is only for a word recoverable from the utterance itself (a mishearing/typo the audience could reconstruct). When you resolve *who or what* a hedged or garbled attribution actually refers to by supplying an outside-world identity the source never states, use `[flag: attribution inferred]` alone and preserve the speaker's hedge — do not assert the real name via `[correction:]`.
- When the source is garbled or self-contradicting (e.g., a number attributed to the wrong entity), resolve to the likeliest reading AND tag it inline `[flag: attribution inferred]` — never silently disambiguate. This includes dangling pronoun/referent cases ("some of it will be luck…", "this means…") where the antecedent is ambiguous: resolve to the likeliest reading and flag it, never silently. Never silently *delete* a self-contradicting fragment either ("No one came." sitting right before "a thousand people waiting in line") — keep it and flag. And put the `[flag: attribution inferred]` at the body/roster assertion it qualifies, not only in a trailing Compaction-notes block.
- **Multiple speakers:** preserve speaker labels and attribute every quote, claim, and stance to the correct speaker — never merge two speakers' points into one. Losing who-said-what is information loss. The interviewer's turns are not filler: a host-supplied metaphor, aphorism, distinction, question, number, or example is keepable content, and a guest's affirmation ("exactly," "that's it," "yep") does NOT make it redundant — keep the setup AND the affirmation. First-person statements attach to the *utterer*; cross-check against other first-person anchors, since a misattributed "I live in X" becomes a false biographical fact that can self-contradict elsewhere in the doc. A guest ratifying a host's paraphrase keeps its true speaker-of-record — don't recast speaker B's words as speaker A's `[script:]`. Attribution tells: an affirmation that *opens* a turn ("that's a great point, but…") marks a hand-off — the follow-on observation is the new speaker's, not the previous speaker's; a second-person referent inside a quote ("your shows," "you've minted") points at the *other* party, so never flip whose audience/asset is being described; a guest sentence resuming after a short host interjection usually continues the guest's thread; and in rapid banter a self-referential third-person line ("Ben let them in") is almost never spoken by that person — attribute by content and add `[flag: attribution inferred]` when genuinely ambiguous. (For a single narrator, ignore.)

## Step 3 — Output format

Write to `<source_folder>/Compacted/<source_name>.compacted.md` (create the `Compacted/` subfolder if missing). Use real markdown.

```markdown
# <Title — descriptive, derived from content>

## Metadata
- **Source:** <speaker/author, company, platform>
- **Participants/speakers:** <all speakers if multiple — host, guests, panelists; "single narrator" if one>
- **Original format:** <transcript, article, etc.>
- **Content type:** <commentary, explainer, deep dive, etc.>
- **Key topics:** <specific — e.g. "LLM reasoning-token efficiency", not "AI">
- **Named entities:** <ALL people, companies, products, models, tools>
- **Concepts/frameworks introduced:** <names only; detail lives in the body>

## Contents
<TOC: section titles with a one-line description each>

## <Section name> `[topic: ...]` `[entity: ...]` `[example: label]`
<compacted body per the content rules above>

...

## Examples & case studies
<index: entity/subject — what happened — key numbers — the point it makes>

## Named entities
<every person / company / product / model — with role or relationship>
```

Tag each body section inline with the applicable markers so it's mineable for post ideas.

### Tag vocabulary

Use only these inline tags (backtick-wrapped). They make the output searchable and let the evaluation skill locate content.

- `[topic: ...]` — the specific subject of a section (e.g. "reasoning-token efficiency", not "AI").
- `[entity: ...]` — a named person, company, product, model, or tool featured in the section.
- `[example: label]` — a worked example or case study, with a short label.
- `[script: label]` — a verbatim block (quote, script, template, formula, or reasoning trace), with a short label.
- `[flag: attribution inferred]` — a spot where a garbled or self-contradicting source was resolved to the likeliest reading (see Content rules).
- `[correction: ...]` — an explicit fix to a misspoken word or typo recoverable from the utterance itself, inside quoted or reconstructed speech (e.g. `variable [correction: varial]`). NOT for injecting an outside-world identity the source never states — for a hedged/garbled attribution, use `[flag: attribution inferred]` alone and keep the speaker's hedge.

## Step 4 — Mandatory quality audits (do ALL before writing)

1. **Number audit:** scan the original for $, %, digits, and spelled-out numbers. Every one appears in the output. Sweep the interviewer's/host's turns and self-characterizing asides too — durations, tenures, and hedged dates ("I've talked for 20 years," "three years ago, two and a half") hide there. The audit runs *both directions*: every source number survives into the output, AND every number in the output is grounded in the source — never invent, round, or synthesize a figure ("60,000 pruned / 35,000 remaining" is not "pruned from 90,000+"). Numbers also hide in places that read as prose: inside a rhetorical or hypothetical contrast ("maybe $2000, maybe only $200"), every member of a numeric series ("8, 4, 3, 2, 1-bit"; "seven hours or three hours"), a baseline-duration that sets up a payoff ("over the ~20 years that contest ran, there weren't many results"), and inside subscribe/community CTAs ("in the group 12 hours a day" — a figure in a CTA is a fact to extract per REMOVE-ONLY rule 5, not delete). When two speakers give differing figures for the *same* referent ("a year ago" vs "two years ago"; a host's fuller "10, 20, 30 years" vs a guest's "30 years"), keep BOTH and attribute each — never let one absorb the other. An ASR-mangled number-phrase ("feet plus years") is kept in spoken form with `[correction:]`/`[flag:]`, never silently paraphrased into a number-free line ("years of experience").
2. **Entity audit:** scan for every proper noun. Every one appears in the output — and cross-check the final Named-entities roster against proper nouns that appear only as passing mentions in the body (a second band, a place, a one-line foil, a brand named inside a concessive aside, joke, or example list). A name present in a section but missing from the roster is a miss; sweep names buried mid-sentence and inside hedges/lists, not just the main clause. Also sweep proper nouns inside a worked/hypothetical example (a "Shopify" used only to illustrate), idiom-embedded names ("crossed the Rubicon"), and throwaway currency/geography markers. Bidirectional too: every output entity must be grounded in the source — don't inject an unsourced entity or gloss into body or roster; if resolved from outside knowledge, mark `[flag: attribution inferred]`. The "buried" sweep also covers: a comparison/analogy anchor ("like Figma or Claude Code"), an adjectival/attributive tech name ("React state," "a Postgres index"), the trailing name in a coordinated pair ("Claude Code **and Codex**"), an entity inside a self-correction ("Visual Studio — it wasn't Visual Studio, it was JetBrains" — keep both names and the correction), an entity powering a generational/temporal analogy (a platform used to illustrate a cool-then-uncool wave), named protocols/events (TLS, MCP, COVID), the speaker's *own* named app, and — in livestream/AMA transcripts — a tool an audience member names that the host merely reads back. On the fabrication side, sharpen the bidirectional rule with two concrete traps: never append a vendor/parent-org gloss the source never stated ("Anthropic's Claude Code" when the source said only "Claude Code"), and never substitute a concrete brand for a generic noun phrase ("a properly written library" → "Shopify") — resolve from outside knowledge only with `[flag: attribution inferred]`, or omit.
3. **Concept completeness:** every named concept/framework in the original — count its components; they match in the output. A concept named in Metadata must also carry its explanatory detail in the body — a bare metadata token is not preservation. When a speaker *extends* a framework to a second domain (e.g. land-value tax → fossil fuels), the extension is a distinct must-keep claim; don't stop at the first instance. When a source enumerates N−1 of N and flags the gap itself ("systems, games, empathy, and… the fourth one"), keep the count and the acknowledged gap verbatim — never backfill the missing item.
4. **Example preservation:** every "for example," "for instance," "like when," "one time" has its example in the output. Also scan for illustrative content that carries *no* trigger phrase: bare enumerated instance-lists offered as examples (X, Y, Z…) and jokes/analogies stated to make a point. Each named item in such a list is itself an example — keep them all, including any proper noun inside the list. A host's confirming first-person vignette ("I do this too — I once…") is an example, not filler agreement. Sweep transition phrases that carry a domain extension or analogy ("the same thing is true on X," "that didn't work in the Garden of Eden"). And a brand or maxim swept into the roster is NOT preserved as an example — the full instance list ("raise money for a nonprofit, garage sales, sell on eBay") must live in the body, not survive only as a roster gloss.
5. **Causal chain:** every "because," "the reason is," "this causes," "which leads to" is preserved.
6. **Quote/script preservation:** every reusable exact wording or quoted trace is verbatim — including apparent tics/typos/misspoken terms and emphatic profanity/intensifiers *inside* quotes; any correction is marked explicitly (`[correction: …]`), not silent — and marking covers lexical fixes in reconstructed speech, not just proper nouns. Also verify no intensifier or claim was elided by an ellipsis trim, and no grammar/preposition/homophone was silently normalized inside a quote. This discipline covers narrator/single-speaker prose, not only attributed quotes — a garbled idiom normalized ("Russian rule at odds" → "Russian-roulette odds") still needs `[correction:]`, and an orphan fragment is kept-and-flagged, never silently dropped. Inside a `[script:]`/reasoning-trace block, never swap the speaker's words for an editorial paraphrase or bracket gloss ("Nope, that is wrong." → "[Wrong.]" is a loss), and never close a truncated quote with an unmarked inferred word.
7. **Distinction preservation:** every "X vs Y," "not A but B," "the difference between" keeps both sides. A distinction (or "not just X but Y") can live in the interviewer's mouth and be merely ratified by the guest — scan both speakers; don't drop the host's framing because the guest only said "that's it."
8. **Warning preservation:** every "don't," "never," "avoid," "the mistake is," "the risk is" is preserved.

## Step 5 — Report

- Output file location
- Original size vs compacted size, and the ratio
- Any content you were unsure whether to remove (flag it rather than silently dropping)
- Any place you resolved a garbled or self-contradicting source (e.g., an inferred number↔entity attribution) — surface it here and tag it `[flag: attribution inferred]` in the body

## Step 6 — Evaluate independently (auto, unless opted out)

By default, after writing the output and reporting, invoke the **`compact-zero-loss-evaluation`** skill, passing the original file path and the compacted output path. It runs a fresh, independent subagent (no compaction context) to check for information loss and spot exemplary saves, then proposes improvements back to this skill for your approval — this is how the skill improves over time.

**Opt-out (honor it):** if the user asked to skip evaluation for this run — e.g., "don't run the eval", "skip evaluation", "no eval", or a `--no-eval` argument — do NOT invoke it. End instead by noting the evaluation was skipped at the user's request, and that they can run it later with `compact-zero-loss-evaluation <original_path> <compacted_path>`. A user's explicit skip request always wins over the default.

---

## Editing contract (for `compact-zero-loss-evaluation` and human maintainers — NOT a compaction step)

Invariants any edit to this skill must respect. The evaluation skill is wired to obey these when proposing changes.

- **Keep the count of audits in Step 4 stable.** Improve by *deepening* an existing audit, never by adding a new one. The evaluation skill enumerates "the 8 audits" verbatim — a 9th silently desyncs the two skills. If a genuinely new check is unavoidable, update BOTH skills in the same change.
- **Positive examples are capped at 8.** Add one only by dropping a weaker one (net-zero growth). Never exceed 8.
- **Negative examples are capped at 5.** Add one only by dropping a weaker one (net-zero growth). Never exceed 5.
- **Rule fixes land in Content rules or an existing audit** — not in new top-level sections.
- **The pipeline is single-file and inline by design** (see ponytail notes) — don't reintroduce folder/parallel-agent machinery without a real batch need.

<!-- ponytail: single-file, inline. If batch-over-a-folder is ever needed, wrap this in a loop or fan out one subagent per file. -->
<!-- ponytail: Positive examples capped at 8 on purpose — few-shot value decays past that and the compactor prompt gets diluted. -->
<!-- ponytail: Negative examples capped at 5 (tighter than positives) — anti-patterns are higher-signal, and a long "don't" list reads as noise. -->


