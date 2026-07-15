# Building Great Agent Skills: The Missing Manual — How to Write Great Skills

## Metadata
- **Source:** Matt Pocock (creator of the "Matt Pocock skills" repo; runs the AIHero.dev newsletter). Talk prepared for the AI Engineer World's Fair (San Francisco) but delivered remotely because family matters prevented attendance.
- **Participants/speakers:** Single narrator (Matt Pocock)
- **Original format:** Transcript (conference talk / screen-share presentation)
- **Content type:** Framework / checklist explainer with worked examples
- **Key topics:** Writing high-quality agent skills; the 4-part skill checklist (trigger, structure, steering, pruning); user-invoked vs model-invoked skills; context load vs cognitive load; leading words; increasing per-step legwork; skill pruning failure modes
- **Named entities:** Matt Pocock; AI Engineer World's Fair; San Francisco; "Matt Pocock skills" repo (Matpok.skills); superpowers (rival skill set); "writing great skills" skill; codebase-design skill ("code-based design"); "grill me" skill / "grill with docs" skill; 2PRD skill; domain-modeling skill; context.md (glossary file); ADR / architectural decision records; plan mode; AIHero.dev; "AI coding crash course" (planned); JavaScript
- **Concepts/frameworks introduced:** The Missing Manual skill checklist (4 items: trigger, structure, steering, pruning); user-invoked vs model-invoked skills; context pointer; context load vs cognitive load; steps + reference (the two units of a skill); external reference; branches of a skill; leading words (a.k.a. "Lightfurt" / leitwort); vertical slice; legwork per step; deletion test; pruning failure modes (don't-repeat-yourself/duplication, sediment, no-ops, massive skills)

## Contents
- **Intro — "Skill Hell":** The problem the talk solves and why a shared rubric for skills is missing.
- **The checklist (overview):** The four parts — trigger, structure, steering, pruning — plus the companion "writing great skills" skill.
- **1. Trigger:** User-invoked vs model-invoked skills; context pointers; context load vs cognitive load; the unpredictability cost.
- **2. Structure:** Steps + reference as the two units; keeping skill.md as small as possible; branches and hiding branch-specific reference behind context pointers.
- **3. Steering:** Leading words; increasing legwork per step by splitting skills so the agent sees one step at a time.
- **4. Pruning:** Failure modes that bloat skills — duplication, sediment, no-ops — and the deletion test.
- **Full sweep recap & outro:** The complete pass over all four parts; where to get the skill and the newsletter.
- **Examples & case studies**
- **Named entities**

## Intro — "Skill Hell" `[topic: why a skill-quality rubric is missing]` `[entity: Matt Pocock skills]`

The talk is titled **"The Missing Manual, How to Write Great Skills."** The ability to distinguish good skills from bad skills is only getting more important.

Developers keep finding new forms of "hell":
- **Tutorial hell** (a few years ago) — going into a bunch of tutorials trying to learn something, not being able to piece it together, and getting stuck in a cycle you couldn't get out of.
- **Framework hell** — "every other 10 minutes there was a JavaScript framework being announced," and you had to learn the hot new thing all the time.
- **Skill Hell** (now) — you have all these freely available skills you can download, contribute to, or figure out on your own, but you don't really know how the pieces work together. You can't tell a good skill from a bad skill.

Consequences: people try to piece together these frameworks and try everything out there all at once, but they can't — or rather, they don't get the results the skills themselves promise. This is true at an individual level and at an organization level: organizations have no understanding of how to build good skills, how to take their operating procedures and turn them into things an agent can do. If you don't do that, it's hard to get the bounty that skills can offer. The prevailing attitude is captured as "Just one more skill, bro."

Matt expresses guilt because he maintains **Matt Pocock skills**, "one of the most popular engineering skill sets out there," and wants to help the people who use his skills get out of skill hell.

**The thing that's missing:** we don't know what makes a skill great. We can't yet look at a skill and say "this skill is doing these good things and these bad things." There's no shared rubric, no framework for looking at a skill and making it better. The talk's remedy is **a skill checklist** — a checklist of things to look at inside a skill to make sure it's doing what it says, plus ways to improve it.

## The checklist (overview) `[topic: the 4-part skill checklist]` `[entity: writing great skills skill]`

The checklist has four parts:
1. **The trigger** — how the skill is invoked, and the decisions you need to design there.
2. **The internal structure** — how the skill is actually composed and laid out internally.
3. **Steering** — how you get the skill to tell the agent what to do.
4. **Making the skill as small as possible** — once you have a working skill, you "maximize" it: prune out all the irrelevant stuff and all the no-ops.

Advantage of not being in the room: viewers can try this immediately, because Matt has encoded all of this into a new skill in his repo called **"writing great skills."** If you have an immediate use case, go to the Matt Pocock skills repo and use that skill either to improve your existing skills or to write great new ones. (Aside, said to the audience: "just close this browser, get out of here, and go and use this skill.")

## 1. Trigger — how the skill gets invoked `[topic: user-invoked vs model-invoked skills]` `[entity: superpowers]` `[entity: codebase-design skill]` `[entity: grill me skill]`

Matt's skills are often compared to another set of extremely popular engineering skills called **superpowers**, and he's often asked how his skills compare. To understand the difference you need to understand **user-invoked vs model-invoked skills.**

**Two ways a skill can be invoked:**
- **User-invoked (manual):** The skill sits on your file system; the agent can pull it up and understand what's in there, and you can always trigger it by communicating that to the agent. It doesn't always look like a forward slash — it depends on the harness — but you can always user-invoke your skills.
- **Model-invoked (a.k.a. model-invocable):** The skill's **description** always ends up in the agent's context. The agent reads that description and decides, "based on that description, I'm going to invoke the skill," which causes it to read the **skill.md file** (where the meat of the skill is) into its context window.

**Context pointer:** The description serves as a **context pointer** — it sits in the agent's context, pointing to another file the agent can go to if it wants more context. That context pointer is optional; you don't have to put it into the agent's context. When it's absent, the skill can only be invoked by the user — that is a **user-invocable skill**. So some skills can only be invoked by the user because they don't have this context pointer.

**Concrete examples from Matt's repo:**
- His **codebase-design skill** (spoken as "code-based design") is a **model-invocable** skill — it has a description that ends up in the agent's context window. `[example: codebase-design is model-invocable]`
- His **"grill me" skill** has `disable model invocation true`, meaning its description shows only to the user and is not visible to the agent. `[example: grill me is user-only]`

**Tip #1: Decide if your skill is user-invoked or model-invoked.**

You might think model-invoked skills are strictly better because either the model can invoke it itself or the user can — it's more flexible. But every model-invoked skill you add increases what Matt calls the **context load** on the agent: it adds a new description that costs you tokens on every request, and adds a different thing for the agent to think about. If you have 100 model-invoked skills, that's 100 descriptions inside the context for your agent. So it seems to make sense to either tamp down the number of model-invoked skills or just use all user-invoked skills.

But **user-invoked skills have a different load:** the more user-invoked skills you have, the higher the **cognitive load on the user** — the more things the user needs to keep in their head, "the more skill you require from the pilot."

**The comparison:**
- **superpowers** is primarily **model-invoked** skills — "it gives the agent superpowers."
- **Matt Pocock skills** prefers user-invoked, because Matt prefers to be in full control. That keeps the context load on the agent as small as possible, but imposes more cognitive load on him — he needs to understand the skills really deeply to get the most use out of them.

**Why Matt prefers user-invoked — the unpredictability cost:** Every model-invoked skill gives you "a cost in unpredictability." Every time you have a context pointer pointing from one resource to another, the model may just choose not to follow it — even if it's absolutely perfect for the task, it may choose not to invoke the skill. Matt prefers removing that unpredictability, imposing a bit more cognitive load on the user, so that "you're removing a class of problem from even being a problem." This unpredictability forces people to **eval their skills** to make sure they're being called at the right time, "which is really nasty and it's a problem that I prefer to avoid."

**Key balance:** Model-invoked and user-invoked skills both have their "same costs" [i.e., each has a real cost] `[flag: attribution inferred]` — so it's not an easy decision which one you choose.

## 2. Structure — the internal layout of the skill `[topic: steps and reference; keeping skill.md small; branches]` `[entity: 2PRD skill]` `[entity: domain-modeling skill]`

**The two main units of most skills:**
- **Steps** — the step-by-step procedure the skill walks through.
- **Reference** — any supporting information that helps it walk through those steps.

You can have skills that have **no steps and are only reference**, and skills that have **no reference and only a set of simple steps** to walk through. Thinking of skills as composed of these two units helps break them down a lot more.

**Worked example — the 2PRD skill** (creates a product requirements document out of the current context window). It has **three steps**: `[example: 2PRD structure]`
1. Find the relevant context.
2. Confirm the test seams with the user — a little human-in-the-loop checkpoint, "just to make sure we're not doing anything weird with the testing," which Matt finds really important.
3. Write the product requirements document.

To handle those three steps, 2PRD has **two bits of reference material**:
- A little bit of reference on **what is a test seam**.
- A **product requirements document template** — a literal markdown template used to write the PRD.

**How to write a skill from scratch (the recommended method):** Work out if you need some steps; write those steps; work out what reference material those steps need; and put it in a separate little spot in the skill for reference material.

**Tip #3: Make the main skill.md file as small as possible.** [The talk labels this "tip number three"; a distinct "tip number two" is not separately numbered in the source — Tip #1 is the user-vs-model decision.] `[flag: attribution inferred]`

Every skill is composed of its description, then a skill.md file, then any reference material that branches off it. Making skill.md small saves you in several ways: smaller skills are easier to maintain, easier to audit, have fewer words to think about, and "every time you shave off a word that is a token shaved" — multiple tokens shaved from your skill's cost. Small skills matter both for maintainers and for users.

**Making the skill smaller via branches:** Think about the different **branches** of the skill — the different ways the skill can be used. If you have reference material that's only used in one branch, that's a candidate for being removed from the main skill.md.

- **2PRD has only one branch:** You need the PRD template every single time (you're always creating a PRD), and you probably need the "what is a test seam" info every time too (you're always asking about the test seams). All the reference material belongs on that one branch, so it probably also belongs in the skill.md file. `[example: 2PRD — single branch, reference stays in skill.md]`
- **domain-modeling has two (maybe three) branches:** `[example: domain-modeling — multi-branch, reference externalized]` It does two things — (1) it updates a local glossary called **context.md**, and (2) it creates **architectural decision records (ADRs)**. It might also choose to do neither, in which case it needs neither the template nor the ADR template. Because it has two or maybe three branches, you don't need to include the ADR template or the context.md template in the main skill.

**External reference technique:** Take the branch-specific reference material out and put it **behind a context pointer** — point to a separate markdown file inside the skill's folder. That context pointer "literally just says if you need the template or if you need to update the context.md file, go to this file." Matt calls this an **external reference** — a reference external to the skill.md that the agent can pull in very easily because it's bundled along with the skill.

**Tip: Hide branching reference material behind context pointers.** If a skill is going to be used in lots of different ways, take the reference material relevant for those branches and hide it behind context pointers.

**Structure recap:** make skill.md super small; think about the branches and move branch-specific material out behind context pointers; and think in terms of steps and reference, the two main units inside a skill.

## 3. Steering — getting the agent to do what you want `[topic: leading words; per-step legwork]` `[entity: plan mode]` `[entity: grill with docs skill]`

Steering comes down to one core technique — "the kind of main thing I want you to get from this talk." It fixes the issue where "the agent doesn't do what I want": you specify something in the skill, you think you've been clear, and it just doesn't do the thing.

### Leading words `[topic: leading words]` `[script: leading words definition]`

The main reason the agent doesn't comply is you're not using **leading words** (a.k.a. **"Lightfurt," if you like literary theory** [the German "leitwort" / leading-word concept] `[flag: attribution inferred]`).

> The idea of leading words is that there are certain words that pack in a bunch of meaning into a very small space. These leading words are really powerful with agents because you put the leading word in the skill itself in the text, and then the agent will repeat the leading word back to itself as part of its operations — as part of its thinking tokens and as part of its output to you. Because it's re-emphasizing that word, and that word hopefully describes what you want from the agent, that changes its behavior.

**Worked example — "vertical slice":** `[example: vertical slice leading word]`
- **The problem:** Agents "code layer by layer." Give them a big tranche of work and they'll generally code up all of the database layer, then all of the schemas, then all of the API endpoints, then all of the front end. They don't do the typical human thing of seeking feedback early, getting something small working, and expanding from there.
- **Naive fix:** Just say "don't code layer by layer, make sure that you create a small slice first and then go from there."
- **Leading-word fix:** Use **"vertical slice"** as the leading word — slice the work into vertical slices instead of horizontal slices. "Vertical slice" is well-known development terminology, so it triggers the agent's priors and it understands what you mean. You don't have to have a two-word skill that just says "vertical slice"; you pack lots of meaning into a relatively short phrase and repeat it throughout the skill.
- **How you know it worked:** You say "vertical slice" in your skill, and then you'll notice in the reasoning traces the agent saying "okay, we're going to do this as a thin vertical slice" — and you should get better implementation plans.

Almost everyone Matt explains this to feels "oh yeah, I've been doing that for a while" — using little phrases to encourage the agent. His ask: use them **consistently** within your skills and watch the thinking traces as the agent adopts your way of doing it. If the agent isn't doing what you want, make your leading words more consistent, more powerful, and look for others — "English is a pretty wide API in terms of different functions you can call," there are many leading-word candidates, and agents are actually pretty good at helping you think of them.

### Increasing legwork per step `[topic: per-step legwork; splitting skills]` `[example: plan mode vs grill with docs]`

Another lever: sometimes the agent "just doesn't do enough legwork" on a step — e.g., the step is to ask clarifying questions or explore the codebase, and the agent doesn't put enough effort into it.

**Classic case — plan mode.** Plan mode has two steps: (1) ask clarifying questions, then (2) create a plan. In every implementation of plan mode Matt has tried, "ask clarifying questions just doesn't ever do enough legwork." The agent sees that its ultimate goal is to create a plan, so it does only a small amount of legwork on Ask Clarifying Questions — asks you a couple of things — and then eagerly creates the plan.

**Matt's solution — split the steps into separate skills:** Instead of plan mode, he has a skill called **grill with docs** (his "ask clarifying questions" phase), and he split the planning into its own skill. Grill with docs is now its own skill where the agent only sees that part of the process; after Grill with Docs completes, you then go and do **2PRD**. So there's a step one and a step two, but **the agent only sees one step at a time.**

This is a technique for increasing legwork on the current step by **hiding the future goal / hiding the future steps.** It's not always necessary to split skills into individual steps, but in cases where you really want an extra chunk of legwork, "there's no technique like it — it works very, very well."

**Steering recap:** use leading words to capture what you want in small reusable tokens, and make sure the skill is doing the right amount of legwork per step.

## 4. Pruning — quick-fire failure modes `[topic: skill pruning failure modes]` `[topic: deletion test]`

Pruning is a quick-fire set of failure modes — different things you can get wrong. The overarching one: **we do not want massive skills.** Massive skills are usually a symptom of one of the other failure modes.

**Failure mode — Don't repeat yourself (duplication).** Watch out for duplication. Every part of the skill should have a **single source of truth**. If you have reference material like the PRD template — or something even smaller, like "what is a test seam" — don't repeat it in several places or cover the same step in multiple places. Make sure you're not repeating yourself, even across reference material.

**Failure mode — Sediment.** A classic thing when people work on the same set of docs: everyone contributes to a shared markdown file, adds their own stuff, doesn't feel brave enough to delete or modify anyone else's, and you end up with a huge amount of sediment — often irrelevant material, especially stuff that hasn't been laid out properly. Fix: **look at structure first.** Make sure added stuff is relevant for all branches; if not, move it into the correct branches; if it's totally irrelevant, remove/kill it; if it's totally stale, "kill it dead."

**Failure mode — No-ops.** Very common when an agent writes your skills: things inside the skill that appear to do something but don't actually influence the agent's behavior within the skill's context. `[example: commit-message no-op]` Imagine an "implement" skill with an entire paragraph telling the agent to write a long, detailed commit message. What happens if you just delete that paragraph? The agent would probably still write a decent, long commit message anyway — so the paragraph is a no-op.

**The deletion test:** People ask a lot how Matt gets his skills so small. The answer is these techniques: using **deletion tests**, compacting things into leading words, not having anything irrelevant, and not having any sediment.

## Full sweep recap & outro `[topic: complete pass over the checklist]` `[entity: AIHero.dev]` `[entity: AI coding crash course]`

The full sweep over the four parts:
1. **Trigger** — check that it's firing at the right times; check whether you're imposing **context load** (model-invoked) or **cognitive load** (user-invoked).
2. **Structure** — think about branches; structure things into **steps and reference**; make sure material relevant to only one branch is outside the main skill.md.
3. **Steering** — condense text down into **leading words** and watch them appear in the reasoning traces; think about **legwork** — should you break the skill down further to increase its focus on the current phase by hiding the future phase from it?
4. **Pruning** — do a final pruning pass over the entire skill, watching out for **sediment**, **crud**, and especially **no-ops**.

**Where to get it:** The best way to start with this framework is inside the **"writing great skills"** skill. Check it out from **Matpok.skills**, download it, use it to improve your own skills, and even run it over some community-authored skills to check that the skills you're pulling in are any good.

**Follow-ups:** Matt has a newsletter at **AIHero.dev**. His plans for the next few months are to release an **AI coding crash course** — an intro to a lot of this material and how you get off the ground working with engineering and AI.

Closing: he hopes this is enough to help you "escape from skill hell, or at least try to make the bitter journey out of there," apologizes for not attending in person, and signs off ("thanks for watching, I'll see you very soon").

## Examples & case studies

| Example | What it illustrates | Key specifics | The point it makes |
|---|---|---|---|
| **codebase-design skill** ("code-based design") | A model-invocable skill | Has a description that ends up in the agent's context window | Model-invoked = description lives in agent context |
| **"grill me" skill** | A user-only skill | Configured with `disable model invocation true`; description shows only to the user, invisible to the agent | You opt out of model invocation to keep the description off the agent |
| **2PRD skill** | Steps + reference structure; single-branch reference | 3 steps (find context → confirm test seams with user → write PRD); 2 reference pieces ("what is a test seam" + PRD markdown template); one branch, so reference belongs in skill.md | Steps + reference is the core unit; single-branch reference stays inline |
| **domain-modeling skill** | Branches → externalized reference | Does 2 (maybe 3) things: updates context.md glossary; creates ADRs; may do neither. ADR template + context.md template moved behind context pointers | Multi-branch skills should hide branch-specific reference behind external references |
| **"vertical slice" leading word** | Leading words in action | Agents code layer-by-layer (DB → schemas → API → front end); "vertical slice" packs meaning, triggers priors, appears in reasoning traces ("a thin vertical slice") | A consistent leading word changes agent behavior and is verifiable in traces |
| **plan mode → grill with docs + 2PRD** | Increasing per-step legwork by splitting | Plan mode's "ask clarifying questions" step under-invests because it eagerly rushes to "create a plan"; splitting into separate skills makes the agent see one step at a time | Hiding future steps forces more legwork on the current step |
| **Commit-message paragraph** | A no-op | In an "implement" skill, a paragraph telling the agent to write a long detailed commit message; deleting it changes nothing (agent writes a good commit message anyway) | The deletion test finds no-ops |

## Named entities

- **Matt Pocock** — speaker; creator/maintainer of the "Matt Pocock skills" repo; runs the AIHero.dev newsletter.
- **AI Engineer World's Fair** — conference in San Francisco where the talk was to be given in person.
- **San Francisco** — location of the conference.
- **Matt Pocock skills / Matpok.skills** — Matt's skills repo; "one of the most popular engineering skill sets out there."
- **superpowers** — a rival set of extremely popular engineering skills; primarily model-invoked ("gives the agent superpowers").
- **"writing great skills" skill** — the new skill in Matt's repo that encodes the entire checklist from this talk.
- **codebase-design skill** (spoken "code-based design") — Matt's model-invocable skill; used as the model-invoked example.
- **"grill me" skill** — Matt's user-only skill (`disable model invocation true`); used as the user-invoked example.
- **grill with docs skill** — Matt's "ask clarifying questions" phase, split into its own skill (runs before 2PRD).
- **2PRD skill** — creates a product requirements document from the current context window; 3 steps, 2 reference pieces.
- **domain-modeling skill** — updates a context.md glossary and creates ADRs; used as the multi-branch example.
- **context.md** — a local glossary file that domain-modeling updates.
- **ADR / architectural decision records** — records that domain-modeling creates; has its own template.
- **plan mode** — an agent mode (ask clarifying questions → create a plan) used as the under-legwork example.
- **AIHero.dev** — Matt's newsletter.
- **"AI coding crash course"** — a planned release: an intro to the material and getting started with engineering + AI.
- **JavaScript** — referenced in the "framework hell" aside ("every other 10 minutes there was a JavaScript framework being announced").
