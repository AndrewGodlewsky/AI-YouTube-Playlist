# Skills Repo v1.1 — Rename to to-spec/to-tickets, plus Wayfinder, research, implement, prototype, TDD & code-review changes

## Metadata
- **Source:** Matt Pocock [correction: transcribed "mappocock" in `npx skills add mappocock skills`; author is Matt Pocock] [flag: attribution inferred], creator of the skills repo / skills.sh
- **Participants/speakers:** single narrator
- **Original format:** transcript (YouTube video)
- **Content type:** product-update / release-notes commentary
- **Key topics:** skills repo v1.1 release; skill renames (2PRD→to-spec, to-issues→to-tickets); the main SDLC flow with skills; grilling-skill bug fixes; implement skill; code-review skill (two-axis + Martin Fowler smells); Wayfinder; research skill; prototype skill; TDD skill change
- **Named entities:** Matt Pocock (skills repo author), skills repo (v1.1), skills.sh, 2PRD / to-spec, to-issues / to-tickets, grill me, grill with docs, grilling (central reference skill), Fable, implement skill, code review skill, Martin Fowler, *Refactoring* (book), Wayfinder, Sandcastle repo, AI SDK (AISDK), GitHub, Linear, research skill, prototype skill, TDD skill, Discord, AI coding crash course, npx skills (installer)
- **Concepts/frameworks introduced:** two-axis code review (standards axis + spec axis); Martin Fowler code smells invoked by name; the main "software development lifecycle" flow with skills; Wayfinder maps as GitHub issues with blocking sub-issue tickets; ticket types (research, grilling, prototype, tasks); facts-vs-decisions distinction in grilling; red-green (refactoring split out of the loop)

## Contents
- **Intro / v1.1 merged** — first video in a while; v1.1 has an astonishing amount of stuff, including a new grilling approach.
- **Rename 1: 2PRD → to-spec** — why "PRD" was wrong; "spec" is broader.
- **Rename 2: to-issues → to-tickets** — "issues" biased toward GitHub/Linear; wanted "tickets."
- **Re-adding renamed skills** — installer won't pick up the rename; run npx skills add and prune.
- **Grilling bug fixes** — one-question-at-a-time rationale, confirmation gate, facts-vs-decisions, self-grilling fix (esp. Fable).
- **The main flow / SDLC** — grill → spec → tickets → implement → code review.
- **implement skill** — the full verbatim skill text.
- **code review skill** — two axes (standards, spec) as parallel subagents + Martin Fowler smells.
- **Wayfinder** — pre-spec planning for work too big for one session; maps as GitHub issues.
- **research skill** — small skill, background agent, primary sources, markdown notes.
- **prototype skill** — now model-invoked; logic vs UI.
- **TDD skill change** — now reference-only; red-green, refactoring moved to code review.
- **Wrap-up + AI coding crash course + stats** — 160k stars, 7M downloads; new self-paced course.

## Intro — v1.1 merged `[topic: v1.1 release]` `[entity: skills repo]`
First video in a while, because the speaker has been working on version 1.1 of his skills repo. It has an astonishing amount of stuff in it. There is an entire new approach to grilling, which probably deserves its own video. There is a bunch of changes to existing skills, including a rename of two main flow skills. There is too much to summarize in the intro. The PR is literally ready to merge, so — *"Let's actually frickin' merge this thing."* And just like that, version 1.1 is ready to go. `[script: merge aside]`

He starts with the two changes probably most annoying to users ("why did he do this?"): two skills have been renamed.

## Rename 1: 2PRD → to-spec `[topic: skill rename]` `[entity: to-spec]`
2PRD has been renamed to **to-spec**. The reason: it had been bugging him for a long time. The thing being created into a PRD wasn't actually a PRD — it was a spec. A product requirements document describes more things about the actual product itself, whereas they were allowing things to leak into the PRD that weren't necessarily PRDs.

- For a long time he wanted to rename it to to-spec, because that's what was actually being created — a specification.
- "Specification" is a much broader term that entails what they were building: a specification for a thing you want to build.
- It can be technical, it can be non-technical, and it can blend the two — it doesn't matter.

## Rename 2: to-issues → to-tickets `[topic: skill rename]` `[entity: to-tickets]`
Going up one level, **to-issues has been renamed to to-tickets**. "to-issues" always felt biased toward GitHub and Linear, which use "issues," but really this should be tickets.

- You have a spec, and underneath the spec you have the tickets — the journey you take to actually enact the spec and create it.
- This had annoyed him for a long time; finally it no longer annoys him — it brings him joy.

## Re-adding the renamed skills `[topic: install / migration]` `[entity: npx skills]` `[script: install command]`
One irritating thing about the rename: you will probably need to delete those skills and re-add them.

- You'll need to run:

```
npx skills add mappocock skills   [correction: transcribed "mappocock"; intended "mattpocock skills"]
```

- He's pretty sure the skills installer won't pick up the rename — it won't try to update to-PRD to turn it into to-spec.
- Running this command is the safest way to grab all the new skills, because you get to pick and choose which ones you want.
- Once done, do a pass through your skills folder and check that no bad ones are still in there — make sure you're intentionally grabbing all the right skills.

## Grilling bug fixes `[topic: grilling skill]` `[entity: grill me]` `[entity: grill with docs]` `[entity: grilling]`
He's fixed a couple of bugs people were having with **grill me** and **grill with docs**. Both rely on a central reference **grilling** skill that shows the LLM how to grill a person.

- **Sharpened the "one question at a time" line** to: *"asking multiple questions at once is bewildering."* Even with the existing direction to ask questions one at a time, it was still occasionally asking multiple questions at once — so he told it *why* they don't want that. `[script: grilling line]`
- **Added a confirmation gate at the end:** *"Do not enact the plan until I confirm we've reached a shared understanding."* Lots of people on different models reported the grilling session would just end and then go straight into implementation, so this is an extra gate. `[script: confirmation gate]`
- **Self-grilling fix:** in some situations it would just grill *itself*, which is very odd — not something he'd personally noticed (he only sees a small subset of how the skills are used). This was **especially happening with Fable**. He used a couple of leading words to indicate the difference between **facts** and **decisions**: `[entity: Fable]`
  - **Facts** = things you find yourself by exploring the code base.
  - **Decisions** = things that need to be made by the user.
  - The previous phrasing had it "exploring the code base and grilling itself." Just a couple of sentences added/changed made it a lot more consistent — definitely getting far fewer complaints about those weird issues.

## The main flow / software development lifecycle `[topic: main flow / SDLC]` `[example: the flow]`
He added a couple of skills that take the process (previously primarily a *planning* process that didn't hold your hand into implementation) and turn it into a proper software development lifecycle. Many folks asked what the main flow with the skills is supposed to be. This is it:

1. Instead of using plan mode, you get an agent to **grill you**. It uses a couple of docs to add a **glossary** (to understand you better as you go) and **architectural decision records** (to capture the non-obvious stuff).
2. The stuff that goes into grill-with-docs then goes into a **spec** (as above). The spec defines the destination — where you're going.
3. You turn that spec into individual **tickets**, so you can spread development out over multiple agent sessions. That's the purpose of to-tickets.
4. You **implement** each ticket with the implement skill.
5. Implement itself calls **code review**.

Implement earns its place here: once you've got to-tickets, you just implement each ticket in a separate coding session.

## implement skill `[topic: implement skill]` `[entity: implement skill]` `[script: implement skill body]`
The implement skill is very simple. It just looks like this:

> Implement the work described by the user in the spec or tickets. Use TDD where possible at pre-agreed seams. And run type checking regularly, single test files regularly, full test sweep once at the end. Once done, use code review to review the work and then commit your work to the current branch.

("Use TDD where possible at pre-agreed seams" — he calls that "a nice one.")

He almost didn't make a skill for this because it's really simple — mostly relying on the agent's priors, on the harness, teaching it what to do. He honestly didn't think a skill was needed here, but folks kept asking "what's the flow?" So he figured: just an implement skill, nice and simple. At each stage of the process, call this skill.

## code review skill — two axes + Martin Fowler smells `[topic: code review skill]` `[entity: code review skill]` `[entity: Martin Fowler]`
Code review was graduated out of "in progress" in version 1 (so it's been around a little while), with some updates in this version too.

The theory: it reviews code on **two axes**, running a **subagent for each** (both run as parallel subagents), walking through each part:

1. **Standards axis** — *"Does the code conform to this repo's documented coding standards?"* If you have a `coding standards.md` file somewhere in your repo, it reads that and checks against it. `[script: standards question]`
   - He generally thinks coding standards belong *outside* your `agents.md` file — somewhere separate — and the code-review point is where they're most useful.
2. **Spec axis** — *"Does the code faithfully implement the originating issue or PRD or spec?"* `[script: spec question]`

**New/cool part — Martin Fowler smells.** He's been reading Martin Fowler's *Refactoring* again. Fowler names a bunch of different **smells** the agent can identify in bad code. *Refactoring* is such an old, well-cited book that these smells are deep in the agent's priors. So all you need to do is invoke the idea — describe each in a sentence — and the agent repeats the word back to you (e.g. "yes, I found some message chains, I need to remove them"; "I found a middleman situation, I need to fix that"). The smells he lists: `[example: Fowler smells]`
- a mysterious name
- duplicated code
- feature envy
- data clumps
- primitive obsession
- repeated switches
- divergent change
- speculative generality
- message chains [correction: transcribed "message change"]
- middleman [from "I found a middleman situation"]

He tested this for a couple of weeks and it was outrageously useful — really nice at improving the quality of his code, and really cheap to add (just ~10 lines).

## Wayfinder — pre-spec planning for big work `[topic: Wayfinder]` `[entity: Wayfinder]` `[entity: grill with docs]`
The change he's really excited about: a whole new way to kick off and shape specs — the **pre-spec** bit. It goes where it may, in some situations, replace grill-with-docs. It's called **Wayfinder**. (He'll make an entire post/video about Wayfinder.) He'd love for people, in situations where they're thinking about using grill-with-docs, to **default to Wayfinder instead.**

Wayfinder is designed for when you have a ton of stuff to plan that's too big for one agent session — you're going to blow out of the **smart zone** of the agent, or even out of its **context window**. You need to split it into multiple parts to figure out where you're going. Its self-description: `[script: Wayfinder description]`

> A loose idea has arrived, too big for one agent session and wrapped in fog. The way from here to the destination isn't visible yet. This skill charts the way as a shared map on the repo's issue tracker, then works its tickets one at a time until the route is clear.

**Maps are saved as GitHub issues.** Example: one on the **Sandcastle repo**, doing a spike to think about maybe pulling in the **AI SDK** as a dependency — a big change. `[example: Sandcastle AI SDK spike]` `[entity: Sandcastle repo]` `[entity: AI SDK]`
- No decisions have been made so far; all decisions that need to be made are saved as **sub-issues**.
- Sub-issues have **blocking relationships** — no decision can be made before a key decision at the start.
- Each decision is **scoped to the size of an agent session**.
- Sub-issues are **labeled as different types**: e.g., one is a research task (an AFK task for the agent to go off, do research, and come back); another research; another research; another a grilling task (needs a grilling session). He then adds, *"I think these are all grillers"* — a hedged summary that partly contradicts his own preceding per-issue labeling (research/research/research/grilling). [flag: attribution inferred]

**Ticket types** (defined in the ticket types section): `[example: Wayfinder ticket types]`
- **research** — go off, do research, come back.
- **grilling** — needs a grilling decision session.
- **prototype** — "doing more prototyping before you get to a spec." *The idea is you raise the fidelity of the discussion by making a cheap, rough, concrete artifact to react to — an outline, rough take, stub, UI logic code — via the prototype skill. Links to the prototype as an asset. Use when "how should it look" or "how should it behave" is a key question.* This is essential for almost anything that touches front-end code — he'd definitely recommend using Wayfinder for anything touching the front end. `[script: prototype ticket type]`
- **tasks** — the final type: config that needs to be set up, provisioning access, moving data into shape — the boring stuff that doesn't need a grilling decision and can't really be automated by AI.

**Outcome:** after all tickets are closed, all that information gets saved onto the map, with the original tickets as **primary sources** for what was captured. You then take the map and turn it into a spec in the regular way.

**Why he prefers it:** instead of the anxiety of managing a grill-with-docs session — having to hand off, worry about the smart zone — with Wayfinder it's all managed for him. He just closes a session and opens the next Wayfinder ticket. It's all saved in GitHub, so it's collaborative and shareable across a team. Once the map is complete, you go to to-spec and you're good to go.

## research skill `[topic: research skill]` `[entity: research skill]` `[script: research skill body]`
To support Wayfinder, there's a new **research skill** — very small, very handy when you just need a research session; it influences the model to research in the right way (at least the way he likes). Its behavior:

> Spins up a background agent to do the research so you keep working while it reads, investigate the question against primary sources, write the findings to a simple markdown file, and save it where the repo already keeps such notes — match the existing convention.

Useful whenever you need to do any research — just invoke the research skill.

## prototype skill `[topic: prototype skill]` `[entity: prototype skill]`
The prototype skill (shown off a little before, but no full video yet) is **now model-invoked**, so **Wayfinder can invoke it itself**. It gives you a choice between **logic or state** — either a **logic prototype** or a **UI prototype** — and they react quite differently.

## TDD skill change — reference-only, red-green `[topic: TDD skill]` `[entity: TDD skill]`
The final change is something people had been asking for. Before, the **TDD skill** would recommend a set of steps to follow, which was a bit awkward: it would confirm what tests it wanted to write with you, then walk you through — and that didn't fit most people's idea of how TDD should work, which is: you should be able to pass an AFK agent the TDD skill and it should just work.

- So the TDD skill is now **reference material only**. It doesn't specify any particular steps, apart from the **order** in which you should write tests: red-green-refactor → *"red before green, one slice at a time."* `[script: TDD ordering]`
- It also **splits refactoring out** as not part of the loop — so it's **no longer a red-green-refactor loop, just red-green**.
- He tends to think putting the refactoring in the **code review** part is more productive, because then you don't overload the implementation.

## Wrap-up, migration advice, course & stats `[topic: wrap-up]` `[entity: AI coding crash course]` `[entity: Discord]`
That's all the changes on the skills — a lot of changes.

- **Migration advice:** if you're nervous about missing updates, clear out all your skills and run **NPX skills update** and grab all the new ones. If you've made updates to your skills in the meantime, point your "clanker" at his repo and say "pull down all of the good new stuff," especially pointing at the **release notes**.
- **What the release will be remembered for:** to-spec and to-tickets changing — a little friction, but good friction because it names things properly. He hopes it's the start of people getting obsessed with **Wayfinder**. He's using Wayfinder for literally everything, even non-coding stuff.
- **Course teaser:** he's been planning his next course with Wayfinder — it's really good. The course is the **AI coding crash course**: `[example: AI coding crash course]`
  - Different from the cohorts he usually runs — much, much cheaper, and **self-paced**, so you can purchase it any time.
  - You get help from the **Discord** in the usual way, but it's not gated like a normal cohort.
  - The perfect intro for anyone looking to get into AI coding, whether you're a developer or not: for **senior engineers** a conversion course; for folks **new to development**, the way to get productive with these new tools.
  - Price not yet announced. He's adding signups now; it'll be available once he's finished filming — **maybe around August**.
- **Stats:** everyone tells him he shouldn't show the star count, but it's up to about **160k stars** now, and **7 million downloads on skills.sh**. It's bonkers. `[entity: skills.sh]`

## Examples & case studies
- **The main flow (SDLC)** — grill you → spec → tickets → implement (each ticket in its own session) → code review. Shows how the new skills stitch into one lifecycle; implement "earns its place" as the per-ticket step.
- **Sandcastle repo AI SDK spike (Wayfinder map)** — a Wayfinder map saved as a GitHub issue on the Sandcastle repo, spiking whether to pull in the AI SDK as a dependency. No decisions made yet; decisions live in blocking sub-issues (research/grilling tasks), each scoped to one agent session. The point: Wayfinder charts big, foggy work as a shared, collaborative map.
- **Martin Fowler smells in code review** — invoking Fowler's named smells (mysterious name, duplicated code, feature envy, data clumps, primitive obsession, repeated switches, divergent change, speculative generality, message chains, middleman) makes the agent name and fix them ("I found some message chains, I need to remove them"). Tested ~2 weeks, "outrageously useful," ~10 lines to add.
- **Fable self-grilling bug** — the grilling skill would sometimes grill itself, especially with Fable; fixed by distinguishing facts (found by exploring the code base) from decisions (made by the user). The point: precise leading words fix cross-model misbehavior.
- **Stats as social proof** — ~160k GitHub stars, 7M downloads on skills.sh. Shows the scale/usage of the skills repo.

## Named entities
- **Matt Pocock** — author of the skills repo / skills.sh; the narrator [name inferred from `mappocock`/`mattpocock skills` install command; not spoken outright] [flag: attribution inferred].
- **skills repo (v1.1)** — the repository of skills being updated; this video is its v1.1 release.
- **skills.sh** — distribution site for the skills; 7 million downloads cited.
- **npx skills** — the installer CLI (`npx skills add …`, `NPX skills update`).
- **2PRD / to-spec** — renamed skill; produces a specification (broader than a PRD).
- **to-issues / to-tickets** — renamed skill; produces tickets under a spec.
- **grill me** — skill; had bugs fixed this release.
- **grill with docs** — skill; adds glossary + architectural decision records; Wayfinder may replace it in some situations.
- **grilling** — central reference skill that teaches the LLM how to grill a person; shared by grill me and grill with docs.
- **Fable** — a model; the self-grilling bug especially happened with it.
- **implement skill** — very simple skill that implements work from spec/tickets, uses TDD at pre-agreed seams, runs type checks/tests, then calls code review and commits.
- **code review skill** — reviews code on two axes (standards, spec) as parallel subagents; now invokes Martin Fowler smells; graduated from "in progress" in v1.
- **Martin Fowler** — author of *Refactoring*.
- **Refactoring (book)** — old, well-cited book whose named code smells are deep in the agent's priors.
- **Wayfinder** — new pre-spec planning skill for work too big for one agent session; charts a shared map as GitHub issues with blocking sub-issue tickets.
- **Sandcastle repo** — example repo hosting a Wayfinder map (AI SDK spike).
- **AI SDK (AISDK)** — dependency being considered in the Sandcastle Wayfinder spike.
- **GitHub** — where Wayfinder maps/issues are saved; also (with Linear) associated with the term "issues."
- **Linear** — issue tracker; part of why "issues" felt biased, motivating the to-tickets rename.
- **research skill** — small skill; spins up a background agent to research primary sources and write markdown notes matching repo convention; supports Wayfinder.
- **prototype skill** — now model-invoked (Wayfinder can call it); choice between logic and UI (logic/state) prototypes.
- **TDD skill** — now reference-only; red before green, one slice at a time; refactoring split out (red-green, not red-green-refactor).
- **Discord** — community support channel for the upcoming course.
- **AI coding crash course** — new self-paced, cheaper course planned with Wayfinder; conversion course for senior engineers, on-ramp for non-developers; ~August availability, price TBA.
