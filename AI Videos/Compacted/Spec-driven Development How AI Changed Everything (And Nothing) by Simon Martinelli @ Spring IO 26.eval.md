# Zero-Loss Audit — "Spec-Driven Development: How AI Changed Everything (And Nothing)" (Simon Martinelli @ Spring I/O 26)

**Original:** 358 lines / ~single-narrator conference transcript
**Compacted:** 309 lines structured markdown
**Auditor stance:** adversarial, loss-until-proven-otherwise. I enumerated numbers and entities directly from the source rather than eyeballing.

---

## Verdict: MINOR LOSS

The compaction is unusually faithful — every number, every proper noun (with garble-resolution discipline), every framework, warning, distinction, and worked walkthrough survived — with exactly **one** genuine substantive omission (an enumerated skill-distribution options list plus its stated benefit) and two trivial navigational drops.

---

## Per-audit results

| # | Audit | Result | Checked |
|---|-------|--------|---------|
| 1 | Number audit | PASS | 24 distinct figures enumerated; all present (2 navigational timing asides dropped, see L-3) |
| 2 | Entity audit | PASS | 58 proper nouns enumerated; all present; no phantom entities injected |
| 3 | Concept/framework completeness | PASS | 8 frameworks; component counts match (3 pillars, 6 use-case parts, CRUD-4, greenfield/brownfield flows, 3-domain artifacts) |
| 4 | Example preservation | PASS w/ 1 miss | 9 examples/case studies; all present. Miss is an options-list, not a "for example" (L-1) |
| 5 | Causal chain | PASS | All "because/reason/so that" links preserved (modernization-reception, vector-store efficiency, split-to-reduce-context) |
| 6 | Quote/script verbatim | PASS | Volunteer-request quote, "responsible for everything AI generates," RUP "same haircut," skill security warning, front-matter behavior — all verbatim |
| 7 | Distinction preservation | PASS | model-driven vs AI; greenfield vs brownfield; white-box vs black-box; MCP vs skills; single-stack vs government-stack; commands vs skills — both sides kept |
| 8 | Warning preservation | PASS | responsibility, prompt-injection/skill-security, "don't use Claude Code to scaffold," review/understand/test-yourself, "no new features" rule, "not model-driven," modernization-reception |

**8/8 audits pass.** The single confirmed content miss surfaces under Example/options preservation.

### Number enumeration (source → output)
100m hurdles ✓; 30 yrs sports-club software ✓; 2004 request ✓; 2024 vibe coding ✓; Christmas 2024 [garbled "2025, 2000 uh 2024" → resolved+flagged] ✓; 3 pillars ✓; >1 yr no code ✓; >20 yrs model-driven ✓; UML 1992 / "I was 20 in 1992" ✓; CRUD-4 ✓; ~7 yrs modernization ✓; 2 current modernization projects ✓; 3 yrs ago started ✓; ~26-page use cases ✓; 1 day/week ✓; 2 full-time RE ✓; Spring Boot 3.7 vs 4.0.5 ✓; use case 002 ✓; ~3 min run ✓; >1,000 DB tables ✓; "double the size" bigger system ✓; recreate in ~10 yrs ✓; 2 separate tests per view ✓; 2-phase gov process ✓. **Dropped:** "for the last like five minutes" and "maybe one question" (navigational timing — see L-3).

### Entity enumeration (all 58 present)
Simon Martinelli, Switzerland, Ditaji Kambundji, AI Native Dev.io, Tessl, Amazon Kiro, GitHub Spec Kit, BMAD, AI Unified Process/unifyprocess.ai, Rational Unified Process, OpenArchitectureWare, UML, Ivar Jacobson, IREB, "AI for RE", DDD, Anthropic, COBOL-to-Java, Eclipse RCP, JBoss, EJBs, Spring Boot, Vaadin, jOOQ, Spring Pet Clinic, PET Store, J2EE/Java EE, Spring Modulith, start.spring.io, mermaid ERD, Claude Code, GitHub Copilot, Figma, MCP, James Ward, JavaDoc MCP, Vaadin MCP, Karibu Testing, Playwright, Testcontainers, IntelliJ, Agent Skill standard, .NET, React/RSC, Angular, Gradle, Maven POM, Daniel, Oliver, Covenant, "timely"/"JT" (transcribed as-heard), Thymeleaf (correctly NOT injected). No phantom entities detected.

---

## Losses & distortions (severity-ranked)

### L-1 (MEDIUM) — Dropped skill-distribution options list + its stated benefit
**Original (line 253):** "you can use that to um have **repeatable skills** to find that **all the people working in the project have the same skills**, so that means either you have **company-wide skills** or you have **[public/'puppet'] skills**, but you can also have **skills that are for the project, then you can just put it to the Git repo and everybody can use it**."
**What happened:** DROPPED. The output's "Skill management (open problem)" paragraph (line 193) instead captures the *different* point from source lines 247–249 (sharing across heterogeneous agents / no perfect solution). The three-way distribution options (company-wide / public / project-committed-to-repo) and the stated benefit ("repeatable skills so everyone on the project has the same skills") are absent. Verified by grep: no "company-wide", "repeatable", or "project skill / Git repo" content survives.
**Fix:** Add a bullet under "Skills, MCP servers, and guidelines," e.g.: *Skills give **repeatability** — so everyone on a project shares the same skills. Distribution options: **company-wide skills**, **public skills**, or **project-specific skills committed to the Git repo** so everybody can use them.*

### L-2 (LOW) — "Simply too big to pick" phrasing lightly altered
**Original (lines 306–307):** "...that's **simply to pick** [≈ 'simply too big']. It's not too big for AI, but it's also too big for humans."
**What happened:** Output (line 237) renders it as "**too big to pick**." The garbled fragment was resolved but neither `[flag: attribution inferred]` nor `[transcribed]` was attached to the resolved phrase. Meaning is preserved; the marking discipline (flag a resolved garble) was skipped here. Low impact.
**Fix:** Tag the resolution: `too big [transcribed "simply to pick"]`.

### L-3 (LOW) — Two navigational timing asides dropped
**Original:** "for **the last like five minutes**, I like to show you the testing part" (line 284) and "I think we have **maybe one question**" (line 350).
**What happened:** The 5-minute framing is gone; "maybe one question" is generalized to "Q&A prompted but no questions" (line 252). Both are audience/timing navigation — defensibly removable under REMOVE-ONLY rule 6, but the number-audit reminder ("durations hide in asides") makes the 5-minute drop worth noting. Acceptable.
**Fix:** None required; borderline-removable by design.

---

## Exemplary saves (things a naive summarizer loses)

1. **Self-contradicting date resolved via *internal* cross-evidence, then flagged.** Output line 41 + note line 306: "around Christmas 2025, 2000 uh 2024" → resolved to **Christmas 2024** because he started vibe coding in 2024, with `[source garbled]` + `[flag: attribution inferred]`. *Demonstrates:* disambiguate a contradictory figure using another fact already in the doc rather than picking arbitrarily or dropping it — and flag the inference.

2. **Conditional qualifier on a claim preserved, not flattened.** Output line 175: "**As long as I stay with the same tool and the same model**, it produces kind of **more or less** deterministic results." A summarizer writes "the results are deterministic." *Demonstrates:* the hedge and its precondition ARE the claim — keep both the qualifier and the "more or less."

3. **One garble, two different resolution tags used correctly.** jOOQ (from "Chulk/JUC/Juke/Truke") and Vaadin/Karibu get `[transcribed/correction:]` (recoverable mishearings) while "unifyprocess.ai," "Covenant," and Ditaji Kambundji get `[flag: attribution inferred]` (outside-world identity the source never states). *Demonstrates:* distinguishing a recoverable mishearing from a supplied external identity — the correction-vs-flag boundary — within the same document.

4. **Two nearby version numbers kept distinct.** Output line 168: Spring Boot **3.7** vs **4.0.5** preserved separately. *Demonstrates:* two close figures attached to different facts must not be collapsed.

5. **Speaker-did-NOT-do-X preserved as information.** Output line 149: "Use cases recreated and **grouped** (Simon did *not* tell AI to group them — it did that itself)." *Demonstrates:* an emergent/unrequested behavior is a distinct claim, not filler.

---

## Proposed skill improvements (PROPOSALS ONLY — not applied)

### Rule fixes (Content rules / existing audit — no new audit; contract-respecting)

1. **Deepen Audit #4 (Example preservation)** to sweep *options/alternatives enumerations* that carry no "for example" trigger. Append: *"Also sweep bare options/alternatives lists — 'you can do A, or B, or C' — and any benefit stated for the mechanism ('repeatable skills so everyone shares the same skills'). Each option and the stated benefit is a must-keep item; collapsing the list into one generalization is loss."* — This is the precise check that would have caught **L-1**.

2. **Content rules, "Separate distinct claims" bullet** — add a clause: *"A distribution/deployment options list (company-wide vs team vs committed-to-repo) is itself an enumerated claim set; keep each option."* Reinforces the same miss from the rules side.

3. **Content rules, garble-marking bullet** — no change needed, but L-2 shows the discipline was skipped once; the existing rule ("never silently disambiguate") already covers it. No edit — a compliance miss, not a rule gap.

### Positive examples to add (section is FULL at 8 → propose 1 add + 1 drop)

- **ADD:** *Conditional qualifier kept, not flattened.* "When a claim carries a precondition or hedge ('as long as I stay with the same tool and model, it's **more or less** deterministic'), keep the precondition AND the hedge — the qualifier is the claim. A summarizer that writes 'the results are deterministic' has changed the fact."
- **DROP:** current **Positive #5 (sponsor read stripped but facts logged)**. Rationale: this skill's own preamble assumes "sponsor reads are already stripped," so #5 guards an edge case outside the skill's stated input contract, whereas the conditional-qualifier pattern applies to virtually every doc. This is a judgment call — if maintainers want to retain sponsor-read handling, decline the add instead (net-zero, cap respected either way).

### Negative examples to add (section is FULL at 5 → propose 0 add)

- **Candidate (NOT recommending a swap):** *"Avoid collapsing an options/alternatives list into a single generalization ('there are ways to share skills'); keep each option (company-wide / public / project-committed-to-repo) and any stated benefit."*
- **Recommendation:** Do **not** add / do **not** drop. The existing 5 negatives are each higher-signal and more general; this run's only anti-pattern (L-1) is better handled by the Audit #4 deepening above (rule fix) than by spending a capped negative-example slot. Cap stays at 5, untouched.

---

## Summary line
8/8 audits pass; one MEDIUM loss (dropped skill-distribution options list + benefit), two LOW navigational/marking nits. Verdict **MINOR LOSS**. Proposed: deepen Audit #4 for options-lists (would have caught the loss), add one positive example (conditional-qualifier preservation) swapping out the sponsor-read example, no negative-example change.
