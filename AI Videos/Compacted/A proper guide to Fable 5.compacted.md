# A Proper Guide to Fable 5 — Theo's Workflows, Model-Routing, and a Five-Hour Autonomous PR Cleanup

## Metadata
- **Source:** Theo (t3.gg / Soydev), solo narrator; YouTube commentary
- **Participants/speakers:** Single narrator (Theo). Quoted machine output from the "Fable 5" model is attributed inline.
- **Original format:** Transcript
- **Content type:** Commentary / hands-on workflow walkthrough
- **Key topics:** Working with the "Fable 5" AI coding model; reasoning-effort tuning and cost control; teaching Claude Code to shell out to Codex/GPT-5.5; a Claude.md model-routing glossary (intelligence/taste/cost); subagents vs workflows; a five-hour autonomous PR-triage-and-merge run on the Lake Bed project; parallelizing work across machines via T3 Code
- **Named entities:** Fable 5, Opus 4.8, GPT-5.5, Sonnet 5, Haiku, Anthropic, OpenAI, Codex (Codex CLI / Codex Desktop app), Claude Code, Claude.md (global Claude.md), Agents.md, Lake Bed, T3 Code, T3 Code Mobile app, T3 Code Electron desktop app, T3 Chat, T3 Connect, Clerk, Stripe, Shop Pay [correction: not named — see note], Infinite Red, Expo, React Native, Kotlin, Swift, Xcode, Mac mini, Linux, Tailscale, GitHub, Twitter, Chrome, Google, Cursor, TypeScript, Python, Rust, C, SSH, PDF, HTML planning skill, favicon, Vibe proxy, bug bot, macroscope, code route, Zoom, Microsoft, Domino's, Starbucks, Julius, Mark, Soydev.link
- **Concepts/frameworks introduced:** Reasoning-effort levels (low / medium / high / X high / max / ultra code); "shell out" to another model; model-routing glossary with axes (intelligence, taste, cost) scored 1–10; "defaults, not limits" override policy; subagents vs workflows; skills (codex review, codex implementation, codex computer use); goals ("keep going until conditions pass"); work trees; checkpoint-driven vs fan-out-and-verify work; "yellowing" (accepting some risk in a staging-only environment)

## Contents
- **The Fable 5 experience** — got "one-shot," lost the model, it returned better than remembered; the one big catch.
- **What makes Fable different** — it goes further (end-to-end, subagents), not just smarter.
- **Context & prior video** — a companion video debunks "nerfed/terrible/too expensive" claims.
- **Volume shipped on Lake Bed** — PR counts, timeline, the backlog that had stalled.
- **Cost min-maxing: the headline number** — ~$150, not thousands, for a 5.5-hour run.
- **Reasoning-effort warning** — stay low–high; avoid X high / max / ultra code.
- **Why teach Claude Code to use Codex** — computer use + token-heavy tasks.
- **The global Claude.md model-routing glossary** — intelligence/taste/cost scores per model.
- **"Defaults, not limits"** — the verbatim override policy, the cost-tiebreaker line, and Theo's rewrite.
- **Workflow/subagent routing rules** — never Haiku; calling 5.5 from workflows; timeouts.
- **The skills** — codex review, codex implementation, codex computer use (with a live edit).
- **The Lake Bed PR triage walkthrough** — the prompts, the 48-agent workflow, the triage output.
- **Planning phase** — the "clean up + spec" goal and the HTML plans.
- **Streams of work** — the model's workflow-vs-worktree recommendation.
- **The goal & the five-hour run** — autonomous merge-to-main, and the result.
- **Why merging to main is safe** — staging vs prod, human-in-the-loop.
- **Verification** — burned more tokens verifying than doing.
- **Parallelizing across machines** — T3 Code, Tailscale, T3 Connect.
- **Phone-driven bug fixing** — favicon PR, flaky-test fix.
- **Combining work trees into one branch.**
- **Reading signal from time-taken** — 3 min vs 15 min vs 1hr+; the drawer example.
- **Vibe proxy tip & close.**

---

## The Fable 5 experience `[topic: living with the Fable 5 model]` `[entity: Fable 5]` `[entity: Opus 4.8]` `[entity: GPT-5.5]`

Saying Fable 5 "one-shot" me would be a criminal understatement. Theo appreciated the model the first day he tried it; over the next two days he started to genuinely love it and was blown away by what it could do. Then it got taken away, and he struggled. He did his best to make decent work come out of Opus 4.8 and GPT-5.5, but it wasn't the same, and he found himself running in circles waiting. Then the model came back — and, he says, it's better than he remembered.

There are a lot of things that aren't perfect about it, and there are ways to work around some of them, but when he's actually using this model for day-to-day work it blows him away. In the first day of having it back, he got more work done than in the month prior. He watched the model crank through things he'd been planning, thinking about, and starting-but-not-finishing — and it just shipped: it fixed a bunch of code, merged a bunch of stuff, and got him pumped not just for the work he was doing but for the future of how we'll do work.

**The one big catch:** if you treat this model the way you did previous ones, you won't see the benefits. To put it simply, this model isn't a better Opus. If you take prompts that worked for Opus and give them to Fable, it's not going to be much better.

## What makes Fable different `[topic: end-to-end capability, not raw smarts]` `[entity: Fable 5]`

The difference isn't just how much smarter it is or how much better the code is — it's how much *further* it can go. Not just on harder code tasks, but on end-to-end implementations, testing, verifying, and all the other pieces you need to write great software — especially once it has to break tasks up into smaller pieces and hand those off to subagents.

Theo is candid about the "psychosis" framing: the model is screwing with him, he's "effectively been one-shot," and this is his "psychosis moment" — enough that his delivery makes it "sound like I'm reading a script when I'm not. This is all off top." Fable isn't just an improvement; it's "a fundamental change in what these models are capable of."

## Context & prior video `[topic: misconception-debunking companion video]` `[entity: Twitter]`

Theo already filmed another video the same day specifically about the misconceptions people have with the model — they frustrate him because the model is great. If you're confused because you read Twitter and saw people saying the model's nerfed, terrible, or way too expensive, watch that video first to clear the air. It's not a necessary first view, but it helps.

This video is different: it shows all the things he's been doing with Fable, the awesome stuff he's shipped, and — most importantly — *how* he did it: the prompts he sent, the systems he built, the changes he made to his Claude.mds, to his skills, and how he changed the way his brain works when working with models to maximize this new era. He notes the model is coming back to the subs soon.

## Volume shipped on Lake Bed `[topic: throughput evidence]` `[example: Lake Bed PR backlog]` `[entity: Lake Bed]` `[entity: T3 Code Mobile app]`

Much of this was done from his phone while at a conference (shout-out to the T3 Code Mobile app — he did a ton of work on his phone while at the event).

- **Lake Bed** is where he shows the closed PRs. Reminder: he's still the *only* contributor — he hasn't forced this project onto his team yet ("They don't deserve the slop"), but "It's cleaning up fast, thank you, Fable."
- All of these PRs were done in "literally two to three days."
- Of the ones that actually merged — "this pile here" — it's "like I think 11 or 12 PRs that merged all, not just in one day, but from one thread."
- He keeps scrolling and is on page two: still things from two days ago, then a four-day-ago one, a five-days-ago one, then a huge jump to two weeks — "because I was just not really feeling it."

**The backstory of the stall:** when he lost access to the model, he tried to get the best out of Opus, but it wasn't at the bar he needed to ship. In Lake Bed specifically, a bunch of PRs had stacked up that were "like 50 to 80% complete," but he didn't like the SDK changes it made, didn't have confidence in the implementation, and cleaning it up would take too long. So he kept having ideas, kept making PRs, and they kept sitting there doing nothing — "I probably had 20 or 30 PRs just sitting in this repo, not moving," and the project stalled as a result.

He really wants to ship Lake Bed (he's discussed what Lake Bed is in other videos, but won't bog you down until it's launched — "I haven't earned the right to market this yet"). This video is about the workflows that got him this far, plus cool things he's doing on other projects.

## Cost min-maxing: the headline number `[topic: cost control]` `[example: 5.5-hour Lake Bed run cost]` `[entity: Fable 5]`

He deliberately starts with min-maxing and cost-reduction tips so that when you adopt this workflow you don't bankrupt yourself. If you skipped to the second half of the video, it would be expensive — that's what he did in the first three days they had Fable, and it was expensive. He didn't pay cash (he bounced between two subs), but he looked at what it *would* have cost, and it was in the thousands of dollars.

All the PRs shown — closed, fixed, updated, recreated, merged — with Fable running in a loop for **five and a half hours** getting all that work done: guess the cost. You'd probably guess thousands. **It was only around $150** — and that's not just Fable, but all of the other models Fable was calling throughout.

Why use other models if Fable's so smart? "And here's where the tips start."

## Reasoning-effort warning: stay low–high `[topic: reasoning-effort tuning]` `[warning: avoid X high / max / ultra code]` `[entity: Fable 5]` `[entity: GPT-5.5]`

**Do not use Fable on higher than "high" reasoning effort.** The "X high" and "max" options are dangerous, and "ultra code" causes it to use workflows when it shouldn't. Those three options — pretty much everything to the right of high — are dangerous. They look enticing (the fancy gradient when you hover over it, "like a slot machine begging you to put another coin in"), but don't fall for it. **High is way smarter.**

- X high and max "second guess themselves too much because they run in loops." They'll go longer and longer with their reasoning, and the result is often worse code that is way overdone — way too many changes for the simple thing you're asking for, at a cost absurdly higher than it should have been.
- Low, medium, and high "might not be as efficient as GPT-5.5, but they are capable of things that 5.5 is just not even close to capable of." And they can still run for really long times.
- **Reasoning effort does NOT determine how long the model can work.** A lot of people think max can solve harder problems and work longer than high — but reasoning effort only applies *per tool call and per change*. If you have work that takes 500 steps, max isn't going to do more steps — "it's gonna think more per step. And most of the steps don't require that much thought." X high and max overthink each step, and they do it aggressively — "as does Sonnet 5, as arguably Opus 4.8 does as well, although not quite as bad." He's "a little scared that this five family of models from Anthropic might have a big problem with over-reasoning with these two options."
- **His practice:** keep it on low through high. He personally leaves it on high and doesn't think about it. He's only thinking about it now because people complained about their bills — and "every single person complaining about blasting through their usage too fast was on X high, max, or ultra code."
- **Mechanism note:** "Ultra code uses high under the hood. It just spins up a ton more of them." So even Anthropic agrees high is the best bang for your buck — it's their default for a reason.

Making that one change has "probably cut your bill by half or more."

## Why teach Claude Code to use Codex `[topic: routing token-heavy + computer-use work to Codex]` `[entity: Codex]` `[entity: Claude Code]` `[entity: OpenAI]`

Recap of the point from the other video: the usage you get for the Codex sub is insanely generous, so things it makes sense to use it for, you probably should.

- **Computer use** — "OpenAI just kind of slaughters Anthropic at right now." The Codex Desktop app has hacks that let it use your Mac in full — not just opening a tab in Chrome and poorly navigating it, but "setting up Xcode for you or navigating complex applications and pulling data between different things and sending you a video when it's done." Teaching Claude Code to call that is awesome.
- **Token-heavy tasks** — the biggest thing. Digging through logs; reading giant PDFs and implementation specs; doing computer use and "looking at hundreds of screenshots over an hour" as it navigates your machine.
- Teaching Fable to designate those tasks and route to the right models "didn't take too much time" — maybe an hour — "and it has massively cut my costs."

**Usage receipts:** across all the models, his use was ~$150, but that all fit easily in his two subs (Claude Code sub + Codex sub). **Neither broke 40% usage.** His Codex sub was at ~15% for the whole week. His Claude Code sub reset (he thinks Friday evening); they got the model back Wednesday, his reset was Thursday night, and he got to 40% on his weekly "while pushing it my hardest." Usage is totally reasonable if you take advantage of these tips.

## The global Claude.md model-routing glossary `[topic: model-routing glossary in Claude.md]` `[entity: Claude.md]` `[entity: GPT-5.5]` `[entity: Opus 4.8]` `[entity: Sonnet 5]` `[entity: Fable 5]`

Most of his work was in his **global Claude.md**. It already had changes about specific behaviors — which tech to use when initializing a new app (he plans to change a lot of this to Lake Bed soon), the style of code he likes, general preferences — "just like the normal stuff you probably have or at least played with putting in your Claude.md." Meta-aside: "I could do a very long video about how to influence your agents to have the same psychosis as you. It's the thing I think a lot about." He hasn't gone quite as hard in his *global* Claude.md on that yet, but he went a lot harder in this file last week to teach it how to use these tools.

**The entry point rule (verbatim, technical terms normalized):**

> `[script: Claude.md — shell-out rule]` If computer use is helpful for completing or verifying work, shell out to GPT-5.5 with Codex for it.

The words "shell out" are important — he's telling the model it can call GPT-5.5 *because it has the ability to use bash* (it's using Claude Code, of course it does).

He has a section for **picking the right models for workflows and subagents**. Definitions he draws:
- **Subagents:** the agent can call a tool to spawn another agent to do a thing — useful if you have, e.g., five files you want analyzed and want five subagents to analyze each one.
- **Workflows:** programmatically defining all the things you need your subagents to do — e.g., stage one goes through each file; stage two, *if flagged*, does another thing with two additional reviewers. Workflows let you programmatically take the results of a stage and use that to dynamically cue things in a different stage. "It's all just a big JavaScript file the model will write and then use that to trigger and break down all of the work for these types of big long-running tasks."

`[example: workflow to triage stale PRs]` It was super helpful when triaging all the open, stale PRs on Lake Bed: it made a workflow to go through all of them and categorize them; once categorized, they could be thrown to other stages with other types of subagents to do different types of things.

People have tried to build custom flows in their own tools — defining "this is a review subagent," "this is an adversarial review subagent," "this is an exploratory subagent." "That was all stupid and never made sense. Now it makes even less sense because Fable can invent those different archetypes depending on the needs for your specific task." Every time he tries to get an agent to review things, the needs are slightly different, and the model is now smart enough — and understands subagents well enough — to define that itself.

**But** the model's awareness of the specific benefits and negatives of given models "is not quite there." When they trained this model, 5.5 didn't exist and the computer-use capabilities weren't there; Opus 4.8 also didn't exist, "so it's not sure what it is and isn't capable of." So Theo supplied a gut feel for where to put things.

`[flag: attribution inferred]` **The "OpenAI is near free for me due to a deal" line:** you might read on screen that OpenAI is near free "due to a deal." Theo stresses he has **no special deal** with OpenAI. "This is just how Claude interpreted what I told it" — which was that there was a current deal where Codex usage was double at the time. "It's no longer double, but it's still insanely generous." He's been using it heavily and has only used 15% of his weekly limit — nothing special; he's using the model for hours a day, every day, and "it's just genuinely hard to exhaust your limits on Codex." He estimates "it's like 14 grand or so a month of inference you get right now" — and that's outside the resets, of which he's stacked a ton. "So while Fable interprets that as a deal, that's the same deal you get too. Don't read into that."

**The scoring system** — each axis scored 1–10 on "how beneficial is it for this thing":
- **Cost (in quotes):** GPT-5.5's cost to him is relatively low because his usage there is "basically infinite, it feels," especially combined with resets. He gave 5.5 a "cost" of **9** — i.e., telling Fable "you can basically use 5.5 for anything. I don't care. This model's just really efficient." And it does.
- **Intelligence and taste** are the other categories, chosen because he cares about them and has problems with GPT models writing code that isn't what he'd want in his codebase. GPT models "could solve any problem at any level of complexity and they can match patterns they are shown very well. But 5.5 writes TypeScript like a Python dev, and it writes Rust like a super paranoid C dev." Not the code he wants, especially for public-facing SDKs and APIs. So even when using 5.5 more heavily, he'd have it call Opus to get feedback on APIs and SDKs to clean up the code. Now he's inverted it and lets Fable steer everything — "life has been much better since."

**Glossary discipline:** the biggest thing you can do in Claude.md / Agents.md is effectively a glossary — the terms you use to describe things that the model might not understand the way you mean them. Write them down and what you mean.
- **Intelligence** = how hard a problem the model can handle *unsupervised*.
- **Taste** = things like UI/UX, code quality, API design, and copy.
This both helps him explain tasks and helps the model apply the info when it decides which models to call.

**His stated feelings per model (a self-described honest ranking):**
| Model | Cost | Intelligence | Taste |
|---|---|---|---|
| **GPT-5.5** | (cost=9, ~free to him) | intelligent | no taste |
| **Sonnet 5** | not much cheaper | much less intelligent | slightly more taste |
| **Opus 4.8** | slightly more expensive (Sonnet 5 is so token-hungry that Opus 4.8 is often cheaper) | meaningfully more intelligent — but still not quite as smart as 5.5 | way higher taste |
| **Fable 5** | "cost sucks" | best in class | best in class |

"This is genuinely how I feel about these models, by the way. So I just told the model how I feel. And I told it how to apply these things."

## "Defaults, not limits" — the override policy `[topic: model-override policy]` `[script: Claude.md override policy]` `[entity: Fable 5]`

The model-written portion (Theo notes where his authorship stops):

> `[script: Claude.md — override policy, model-written]`
> These are defaults, not limits. You have standing permission to override them. If a cheaper model's outputs don't meet the bar, rerun or redo the work with a smarter model without asking. Judge the output, not the price tag — escalating costs less than shipping mediocre work.

"You couldn't tell — I did not write anything from here down."

> `[script: Claude.md — cost tiebreaker, model-written]`
> Cost is a tiebreaker only when axes conflict. For anything that ships, intelligence is greater than taste is greater than cost.

Theo doesn't like that framing. **His rewrite (what he actually believes):**

> `[script: Claude.md — Theo's rewrite of cost rule]`
> Don't let cost prevent you from using the right model for the job. Instead, take advantage of cheaper options to get more information in — try things before moving the work to a more expensive option.

"There. That's much better aligned with how I feel." He makes this edit live on camera: "Real change is happening on the fly, guys [correction: transcribed 'on the fly eyes'], isn't that cool? Thanks for giving me incentive to actually read the slop."

## Workflow/subagent routing rules `[topic: routing rules + Haiku warning]` `[warning: never use Haiku]` `[entity: Haiku]` `[entity: GPT-5.5]` `[entity: Codex]`

The next section covers concrete routing:

> `[script: Claude.md — routing rules]`
> Bulk mechanical work like clear spec implementations, data analysis, migrations — 5.5 is effectively free. Anything user-facing like UI copy, API design needs taste greater than 7. Reviews of plans and implementations — Fable 5 or Opus 4.8; optionally, 5.5 is an extra independent perspective.

**Warning:** "never use Haiku. Just don't at this point. It's not useful for anything real, especially with 5.5 being effectively free."

He calls out the mechanic that **5.5 is only reachable through the Codex CLI**:

> `[script: Claude.md — Codex usage]`
> Use the codex implementation, codex review, and codex computer use skills. For work that they don't cover — investigation, data analysis — run `codex exec -s read-only` directly with a self-contained prompt.

**Calling 5.5 inside workflows:** you can't call 5.5 directly as an option when defining a workflow — "you have to call a Claude model when using Claude Code's workflows." So he instructs it that it can use **Sonnet on low** to spawn 5.5, get its results, and report those back. It ends up really cheap: Sonnet-on-low spins up and uses 5.5 for real work, then comes back with results. He was annoyed he couldn't see which subagents in workflows were using 5.5, so he requested a **prefix** in front of them to spot them more easily — "that ended up helping a ton."

**Timeouts:** the tasks can time out, so he calls that out. "A lot of these are things that got appended as I ran into problems."

**The meta-lesson on iterating Claude.md:** most of this wasn't one epiphany. He spent ~half an hour getting it mostly working, then as he ran into problems he'd go back to the original thread and tell Claude, "hey, I had this problem. How can we prevent this going forward?" It would suggest changes; he'd tell it to cut them in half and then put them in the file. "Went pretty well."

## The skills `[topic: Codex-calling skills]` `[entity: Codex]` `[example: codex review / implementation / computer use skills]`

He's normally not a big skills user — he plans to delete these once better models come out, "or better yet, Anthropic gets good at computer use." But for now they're very helpful.

**Codex review skill** — description: "you can ask the Codex CLI (5.5) for an independent code review of uncommitted changes, a branch diff, a commit, or a specific implementation." It's for a second-pass review "or when the change is broad enough that another agent's perspective is useful."

> `[script: codex review skill — workflow]`
> You identify the review target. You create a temporary artifact directory for the codex report. You run codex review with a focused review prompt, and then you read codex's report and verify the important claims against the code before presenting them.

This is meant to be called by a subagent that triggers Codex, gets the feedback, and passes it back up to the parent model.

**On the commands:** the most important piece is the commands — "not because the model can't get them right, but because the one or two times they get it wrong, it's really annoying." When that happens, ask the model "what did you get wrong? What is the right structure for this?" then add it. "For me, it has worked pretty damn well."

**On prompting Codex:** Claude "likes to prompt Codex as though it is Claude, which it is not. The prompt should be much simpler." He argues something like "do not edit files" doesn't even need to be there — "it's a Codex model. It's not going to do things you don't tell it to, unlike Claude models, which love to do things you don't tell them to."

**On empty results:** sometimes Codex wouldn't find anything, which confused the parent model and it would rerun. So he added call-outs like: "if codex finds nothing, say that clearly and mention what the review target is that it inspected." That reduced the issues a ton.

**Warning / philosophy:** "you need to set this up for yourself. Don't just blindly copy paste my stuff. There's a reason I'm not posting the links anywhere." Screenshot it, pass it to the model, and ask it to guide you through setting up something similar. "Do it, learn it, change it, experiment." If you're scared of editing these files, "you need to get over that" — if he let you copy-paste his stuff, you'd be afraid of breaking things when you make small changes, and "this is where the fun comes in."

**Codex implementation subagent** — very similar, for doing bounded work, "usually on a work tree," to set the model up to make changes and bring back useful results. "It's a little more guarded than I would like, but it works pretty well overall."

**Codex computer use skill** — his favorite "because this is what allows Claude to have Codex's computer use powers without having to build it into Claude, or more importantly, waste a ton of your money in usage."

Mechanism note: "the model only sees the description of the skill until it uses it. And once it uses it, it pulls all of the rest of the text in." So the description should carry all the info Claude needs to decide whether to call it.

> `[script: codex computer use skill — original description]`
> Ask Codex CLI with GPT-5.5. Use when the user asks Claude to have Codex or 5.5 test a flow, verify user behavior, inspect a running app, capture screenshots, or report confirmation and feedback about implemented behavior.

He edits it live — from "when the user asks Claude to have Codex or 5.5 test a flow" to just "when the user asks Claude to test a flow" as the default:

> `[script: codex computer use skill — edited description]`
> Use when the user asks Claude to test a flow, verify UI behavior, inspect a running app, capture screenshots, or report confirmation and feedback of unimplemented behavior [correction: likely "implemented behavior"] that benefits from computer use functionality.

"There we go. Again, adapt these as you go... It's so cheap to do, and it can meaningfully improve your workflow."

## The Lake Bed PR triage walkthrough `[topic: autonomous PR triage]` `[example: Lake Bed 16-PR triage via 48-agent workflow]` `[entity: Lake Bed]` `[entity: Fable 5]` `[entity: Opus 4.8]`

Claude Code "is admittedly broken in a lot of ways," so it's not the easiest thing to showcase, but here's how he thought about it.

**The starting prompt** (a good example of a prompt for this era):

> `[script: Lake Bed triage prompt]`
> Investigate and review the open PRs for Lake Bed right now. I want a list that indicates the following: which are ready to merge; which are mostly good but need a rebase or other small touch-ups; which have been trumped, either with better PRs or things that have already merged; and which have good ideas but are better off scrapped and rewritten. Use a workflow to break up the work in multiple reviewers to help solidify your decisions.

There were **16 open PRs** of "somewhat finished, somewhat trumped, somewhat dead work," and the variety was crazy. It spawned a workflow (you can see the code it wrote for it), ran for a while, and came back with a list:

> `[script: Fable 5 triage summary — model output]`
> All 48 agents finished. 16 investigators, one per PR, each verdict, then stress-tested by Fable plus Opus judge panel. 14 of 16 calls were unanimous. I resolved the two contested ones below.

**The triage output:**
- **One PR ready to merge:** the separation of docs. Both 5.5 and Opus 4.8 had been blurring the line between docs for his *users* and docs for the *maintainers* of Lake Bed, so he did a hard cut; that PR was good and easy to merge, so it merged fast.
- **A couple mostly good but needing touch-ups.**
- **A pile that had been trumped.**
- **Good ideas that should be scrapped and rewritten** — pairing similar ones together.

It gave a suggested order of operations:

> `[script: suggested order of operations — model output]`
> Start by merging 69, then fix the allow list for 68 and merge, rebase 61, then 48… [close-out list follows].

He liked the thinking and the feedback, and "actually did read all of this" (on his phone) because he wanted to understand what it wanted to do.

## Planning phase — clean up and spec `[topic: planning with HTML plans]` `[example: spec-and-prioritize goal]` `[entity: HTML planning skill]` `[entity: Lake Bed]`

He realized he has a staging environment set up — "It won't affect prod if it gets things wrong. Let's yellow a little bit." (He initially calls this "a goal I set," then corrects himself: "I was wrong — this one wasn't the goal.")

**The prompt** (go clean up / destroy dead PRs, then detail the rest):

> `[script: clean-up + spec prompt]`
> Close all PRs that have been trumped or otherwise not worth keeping around. Then help me spec and prioritize the work for the other PRs you think you should close. Write up new HTML plans for a best-path-forward implementation for those features and fixes, honoring the goal of simplicity that we strive for in Lake Bed. Break up the planning work into subagents. Review the plans with subagents as well. Workflow may be helpful. Once you have plans you're happy with for each of those pieces of work, share the links with me so I can review them. Make sure the plans you write have links to the PRs that they are inspired by. If multiple PRs implement the same feature, link to all of them. Make sure to describe where the existing implementation is and how you feel we should handle the next one.

After a couple minutes it had done that — links (using his **HTML planning skill**) for the different things it wants to add and how it thinks they should be implemented. "That was actually a really pleasant read, which by the way, I did on my phone." He read through most of them, looked at the inspiring PRs, and made an executive decision: "Five of these remaining pieces looked really damn good." He had one PR he wanted to possibly merge, so he asked about it; it took a look, said it was good, so he merged it — "Wait, no, I had to rebase it. Yeah."

**Aside / advice:** "ask your models questions when you're not sure about things. It's a great opportunity to align yourself and the model on what the plan is."

## Streams of work — workflow vs work trees `[topic: choosing orchestration shape]` `[example: model recommends orchestration over a single workflow]` `[entity: Fable 5]`

His question to the model:

> `[script: streams-of-work question]`
> What are the streams of work we need to complete to address all the PRs that we've discussed? Is it as simple as rebase 61, merge 48 and 68, re-implement the rest? If I wanted you to implement all of the plans you made, would it be best to do that as a single workflow or to make multiple work trees and threads by hand myself?

He expected it to push back and say "you obviously need to break this up into different threads." Instead it broke it into multiple streams: **(1)** land the four open PRs that were ready to go; **(2)** implement the five leftover plans — so "eight-ish PRs total." Note that each plan "deliberately decomposes into bounded PRs." The third plan was going to be three separate PRs: dual write, read-path flip, then the column drop.

**The model's workflow-vs-worktree answer:**

> `[script: workflow-vs-worktree recommendation — model output]`
> Neither. And you don't need to make a work tree by hand either. A single workflow is the wrong tool for the umbrella. Workflows are deterministic scripts that shine for fan-out and verify. But this program is checkpoint-driven. Each PR needs CI, your review, and a merge before the next rebase. In midstream, you'll make product calls — like the open questions below — that a script can't anticipate. One giant workflow would either barrel past those checkpoints or stall at the first one.

So it recommended orchestrating the streams from the session they were already in, spawning work trees itself to do the implementations, and using workflows only where they're strong — multi-agent review passes, once, before merging each PR. It also identified where parallelism was possible: plan two and plan three could run in parallel because they don't touch each other's stuff much and wouldn't cause too many merge conflicts. He then asked it to write all this as a to-do list in the directory, "so it would be easier to just crank through all of it."

## The goal & the five-hour run `[topic: autonomous goal execution]` `[example: 5-hour merge-to-main run]` `[script: goal definition]` `[entity: Fable 5]`

A **goal** basically tells the model to keep going until the conditions pass. Here the condition was to complete all the discussed work.

> `[script: goal — permissions]`
> Complete all of the work that we have discussed here. You [have] permission to create work trees, rebase, branch, merge PRs, close PRs, etc.

"This is me explicitly telling the model, you have my thumbs up, merge away. This might sound insane — kind of is." (This is "like a month of work in a to-do.md now.")

> `[script: goal — execution instructions]`
> Go through all of the work step by step and mark each to-do in todo.md done when completed. Todo.md changes should be committed and merged as you go. Use the tools available to you to break this work up logically, review it thoroughly, and merge with confidence. Do not merge code until my automated code reviewers have approved it.

The automated reviewers set up in this org: **bug bot, macroscope, and code route.**

"Goal set, goal acknowledged, and then it ran for **five hours.** And every time I checked GitHub on my phone, more code had landed." His whole-month roadmap that he'd been running around in circles not shipping is now in Lake Bed. "It did the thing." **Lake Bed is now a month ahead of schedule when it had fallen a month behind.**

## Why merging to main is safe `[topic: staging-vs-prod safety model]` `[warning: prod stays human-in-the-loop]` `[entity: Fable 5]`

It sounds insane to merge straight to main "when the agent thinks it's good enough," but: (1) when you see all the comments and pushback it got to clean up the implementations and keep them simple before merging, and (2) the most important fact — **production deployments are still a human in the loop.** This is just the *staging* deployments that happen when you merge to main. "So the model cannot ship or touch prod. The model can use staging for basically whatever it wants."

He hadn't done a prod deploy in a bit — partly because some things were broken in staging "because of other models merging things they shouldn't have." So he first had Fable clean all of that up before this work, to get staging to a place he'd be happy shipping to prod. But instead of rushing to prod, he cleaned up everything else, and "it just went and went and went until everything was done."

## Verification — he burned more tokens verifying `[topic: verifying autonomous work]` `[example: prod-vs-main de-risking]` `[entity: Fable 5]`

Once it was on main and in staging, he personally stress-tested it, and spun up other agents to try all the new features and all the old features — including trying "some apps that were built the old way and see how they poured over to the new way." He had other agents look over all the changes between prod and main (a lot had changed on this branch), see what needed de-risking, and spin up more tests to check those.

"There was basically nothing that needed to be fixed. I'm still kind of blown away. I burned way more tokens trying to *verify* the work that Fable did here than I burned getting Fable to *do* the work — and it was all good. There was nothing to change." His takeaway: "I'm not pushing it hard enough, and I'm still looking for more ways to do that."

He ran this on his main laptop because he didn't think he'd get this far — "If I did, I would have done it on a different computer." But he was just playing around with the new Claude Code and the new model and got way further than expected.

## Parallelizing across machines `[topic: parallelizing via T3 Code]` `[entity: T3 Code]` `[entity: Tailscale]` `[entity: T3 Connect]` `[entity: Mac mini]` `[entity: Linux]`

Wanting to do other work on other projects, he started connecting to his Mac mini, his other Linux boxes, and his other machines (see his Linux video). Setting up Claude over SSH frustrated him as usual — the nice things he relies on (image pasting, decent select behaviors, working scroll) "just weren't really viable." So he went back to **T3 Code.**

The cool thing with T3 Code: you don't have to run it on the same machine that's running your agents. It's easy to set up something like **Tailscale** and connect to your other computer via the T3 Code website, the T3 Code app on your computer, or the **T3 Code Mobile app** (also open source — "all this is open source").

**Business aside:** "We have no way to charge for it yet. We don't make money. I've probably spent over 250 grand both in tokens and salaries for the people working on T3 Code. This is a gift. Enjoy it before I have to start charging." The mobile app is in the repo and you can build it yourself. He'd tried the first version when **Julius** was "like three days in"; Julius has been grinding on it for a month and it's gotten "absurdly good." He set it up on his phone, connected to Tailscale and his computers, and was "instantly blown away."

That blew him away enough that they started working on **T3 Connect** — a service they hope to ship soon that lets you get all these benefits *without* setting up Tailscale. "You're a nerd though — you can set up Tailscale, just do that. It's totally fine. Don't pay us money or wait for us when you could just have it yourself."

The upshot: parallelizing work became trivial. Every time he had an idea — or even just hit a problem on his phone — he'd spin up a workflow or a work tree and get it done.

## Phone-driven bug fixing `[topic: fixing bugs from a phone]` `[example: favicon PR]` `[example: flaky test on PR 3683]` `[entity: T3 Code]` `[entity: Cursor]` `[entity: GitHub]`

While on his phone he kept noticing small bugs and kept spinning up new work trees to fix them.

`[example: favicon PR]` He wanted the **T3 Code** repo to have a favicon at the root level so it would show the little icon in the corner like other projects (as with T3 Chat, Lake Bed, and others that have an easily findable favicon). T3 Code's was too hard to find, so he bumped it up higher so T3 Code would see it. He then asked it to commit and make a PR following the repo guidelines, and it did.

`[example: flaky test on PR 3683]` It looked like a **transient failure** — "testing is hard and the Cursor adapter is not as reliable as we want it to be." His workflow for that: first take a screenshot of the problem. Go to T3 Code, open it, pick which machine and which T3 Code directory to use (this repo lives in many places — "on four different machines, and one of them has it in three different places"). Pick a model (here, Fable). Paste the image. Then:

> `[script: flaky-test prompt]`
> Figure out why this test fails randomly. It just failed for no reason on PR number 3683, and then a link to the bad run. It is on a work tree, so this won't affect other work.

Once spawned, he's "not as worried clicking the rerun job button," and hopefully in a moment the PR passes.

**Aside / warning on GitHub:** "the slowest part of this workflow by far is waiting for GitHub load times. I cannot believe how bad of a state GitHub is in. I would gladly pay a hundred bucks a month for something just like GitHub with all the core features we need that is way faster." Ideally he'd pay GitHub to "make their shit suck less, but that's never gonna happen at this point."

Other in-flight work he mentions: improving the connection experience when SSH-ing into a box and setting up T3 Code on it so another machine can control it — he wants it "buttery smooth" and ideally *one command* (for now, "just ask your agents, it'll figure it out"). He was also setting up a new machine to get T3 Code and the mobile app working so he could rely less on this laptop for iOS work — "it got pretty far, had some computer use issues. I'm gonna fix that after I finish recording."

## Combining work trees into one branch `[topic: merging many work trees]` `[example: combine 5 phone-spawned work trees]` `[entity: Fable 5]` `[entity: Julius]`

An experiment he tried: he had many work trees spawned on his phone, most further along than expected and relatively simple. Rather than make **Julius** deal with five different PRs (some overlapped, some would conflict), he decided to ask Fable to combine them:

> `[script: combine-work-trees prompt]`
> Can you access all these work trees on my machine? I'd love to pull the changes from all of them into one branch with conflicts handled so I can test them all at once.

"Five minutes later, it did." Now he has one branch to pull down on his laptop to test all the changes — it handled the conflicts from things that touched each other's stuff — so he can file a single PR and easily document everything that changed. He could even pull it onto a different computer (like a Mac) and have it verify all the changes too.

## Reading signal from time-taken `[topic: time-taken as a codebase health signal]` `[example: mobile scroll-jump vs slide-back-gesture fix]` `[warning: don't blindly merge slow/complex fixes]` `[entity: Fable 5]`

Important caveat: "I don't expect the majority of the code I spawn this way to ever be used or merged." Part of the point is seeing how complex the problem is:
- Under **three minutes** → probably a simple fix; he won't feel bad filing that PR and telling Julius to merge it.
- **15 minutes** → "a little scarier," he might want to pay more attention.
- **An hour or more** → "oh, something's wrong with our architecture. We need to go deeper and figure out what's up."

"The amount of time it takes and the amount of changes it has to make... is a really good indicator for where the good and bad parts of your codebase are."

`[example: mobile scroll-jump vs slide-back]`
- The **mobile thread scroll-jumping** fix took **over an hour and a half** — "that scares me. I'm not gonna blindly merge this code. I'm gonna go put a lot more time in here."
- The issue that annoyed him more — **sliding back not behaving properly** — was fixed in **two minutes and 20 seconds.** "It was so simple it concerned me because it talked about a drawer behavior. We didn't have a drawer" — though "I think we might have in the past." He asked, "do we even have a drawer anymore?" The model said they do, "but the edge swipe gestures the only entry point" — which he reads as "No, we don't then." So the model was "kind of wrong about that," meaning he has to put a little more time in.

"You gotta think with your brain a bit" — not just reading-the-code thinking, but thinking about architecture, the request, how fast/slow it was, how many things it touched, then make a good decision. "And if you don't know, just ask. You'll be amazed how useful the models are when you ask them questions about things. It's almost like that's what they [were] originally built for or something."

## Vibe proxy tip & close `[topic: splitting traffic to avoid limits]` `[entity: Vibe proxy]` `[entity: Claude Code]` `[entity: Fable 5]`

**One last pro tip: Vibe proxy.** If you're scared of hitting your limits, this might be worth setting up — it auto-splits your traffic across multiple different accounts. He'd heard about it and thought it would be sketchier or harder to set up; "it really wasn't too bad." It uses the **API-key version of Claude Code**, so you lose the built-in slash-remote control and a few other features like that — but he hasn't really missed it and has found it pretty pleasant.

He's not getting close to his limits yet, but has "another four days before they take Fable from us in the subs," so he'll probably get a lot closer, especially after recording.

"I thought this video would be short. That was foolish of me. I'm gonna go back to coding." He hopes it inspires you to do the same, and asks what you think of the workflow — "Am I insane for even sharing this, much less doing it? Or is this actually inspiring and helpful?"

---

## Examples & case studies
- **Lake Bed 16-PR triage** — a single starting prompt spawned a workflow of **48 agents** (16 investigators + a Fable-plus-Opus judge panel); **14 of 16** verdicts unanimous, 2 resolved manually. Point: Fable can invent subagent archetypes per task and fan out review at scale.
- **Five-and-a-half-hour autonomous run** — cleared a month's roadmap of ~8+ PRs, merging to main (staging), for **~$150** total across all models (would have "cost thousands"). Point: cheap if you tune reasoning effort and route token-heavy work to Codex/5.5.
- **Verification cost > doing cost** — he burned more tokens verifying Fable's output (personal stress test + agents testing new/old features + prod-vs-main de-risking) than producing it, and found "basically nothing" to fix. Point: he isn't pushing the model hard enough.
- **Docs-separation PR** — the one ready-to-merge PR; both 5.5 and Opus 4.8 had blurred user-docs vs maintainer-docs, so a hard cut merged fast.
- **Favicon PR** — moved T3 Code's favicon to root level (like T3 Chat / Lake Bed) so the corner icon shows; committed + PR'd from phone.
- **Flaky test on PR #3683** — a transient failure ("Cursor adapter is not as reliable as we want"); screenshot + a self-contained prompt on a work tree, then rerun the job. Point: the phone bug-fix loop.
- **Combining 5 phone-spawned work trees** — Fable pulled all changes into one conflict-resolved branch in ~5 minutes for single-PR testing.
- **Mobile scroll-jump (>1.5 hrs) vs slide-back gesture (2 min 20 s)** — time-taken as a health signal; the fast fix hallucinated a "drawer" that may not exist, so it needs scrutiny.
- **GPT-5.5 code taste** — "writes TypeScript like a Python dev... Rust like a super paranoid C dev"; used to have 5.5 call Opus for SDK/API feedback, now inverted so Fable steers.

## Named entities
- **Fable 5** — the AI coding model this video is about; per Theo, part of Anthropic's "five family," best-in-class intelligence and taste, "cost sucks"; temporarily available in the subs.
- **Opus 4.8** — Anthropic model; meaningfully more intelligent than Sonnet 5, "way higher taste," but not quite as smart as 5.5; used as a judge/reviewer alongside Fable.
- **GPT-5.5** — OpenAI model (transcribed variously as "GBD5 / GPD 5.5 / GBD55 / GBT55 / G V D55"); reachable only via the Codex CLI; intelligent, "no taste," effectively free to Theo.
- **Sonnet 5** — Anthropic model (transcribed "Sonic 5"); token-hungry, less intelligent, slightly more taste; used on "low" to spawn 5.5 inside workflows.
- **Haiku** — Anthropic model; Theo says never use it — "not useful for anything real."
- **Anthropic** — maker of Fable 5 / Opus 4.8 / Sonnet 5 / Haiku / Claude Code; "gets good at computer use" is aspirational.
- **OpenAI** — maker of GPT-5.5 / Codex; "slaughters Anthropic" at computer use right now.
- **Codex / Codex CLI / Codex Desktop app** — OpenAI's coding tool (transcribed "codecs"); the only way to reach 5.5; strong full-machine computer use; generous usage.
- **Claude Code** — Anthropic's CLI/agent Theo drives; "broken in a lot of ways"; supports subagents and workflows; API-key version used with Vibe proxy.
- **Claude.md / global Claude.md / Agents.md** — config files where Theo put the model-routing glossary and rules.
- **Lake Bed** — Theo's unlaunched project; sole contributor; the main subject of the PR-cleanup story; now "a month ahead of schedule."
- **T3 Code** — Theo's open-source coding client; can run separate from the machine running agents; has a website, desktop (Electron) app, and mobile app.
- **T3 Code Mobile app** — open-source; built by Julius; usable from a phone; buildable yourself.
- **T3 Code Electron desktop app** — desktop app; Clerk is being integrated for its auth (remote features).
- **T3 Chat** — another Theo project (referenced as having a findable favicon).
- **T3 Connect** — upcoming service to get remote benefits without setting up Tailscale yourself.
- **Julius** — engineer building the T3 Code mobile app; "grinding on it for a month."
- **Mark** — mentioned re: time lost on billing disputes/email (Clerk context).
- **Tailscale** — VPN-like tool to connect machines for remote T3 Code use.
- **GitHub** — where PRs live; Theo complains bitterly about its slow load times.
- **Cursor** — its "adapter" is cited as flaky, causing a transient test failure.
- **Vibe proxy** — auto-splits Claude Code traffic across multiple accounts to avoid limits.
- **bug bot / macroscope / code route** — the automated code reviewers required before merge in his org.
- **HTML planning skill** — Theo's skill for producing linkable HTML implementation plans.
- **TypeScript / Python / Rust / C** — languages referenced in the "GPT-5.5 code taste" critique.
- **Xcode / Swift / Kotlin / Expo / React Native** — mobile stack references (Codex sets up Xcode; Infinite Red context).
- **Mac mini / Linux / SSH / Mac** — machines/access methods Theo parallelizes across.
- **Twitter** — source of the "nerfed/terrible/too expensive" takes he pushes back on.
- **Chrome** — cited as what Anthropic computer use is limited to ("opening up a tab in Chrome and poorly navigating it") vs Codex's full-machine use.
- **Google** — "if you Google search stripe recommendations, my repo is the first one to come up" (Clerk context).
- **Soydev.link** — Theo's link domain (sponsor links).
- **Clerk** — sponsor (auth + subscription/billing platform). See Compaction notes.
- **Stripe** — payment platform; Clerk positioned as easier alternative; Theo's Stripe guide repo ranks first on Google.
- **Infinite Red** — sponsor (mobile/React Native consultancy). See Compaction notes.
- **Zoom / Microsoft / Domino's / Starbucks** — cited Infinite Red clients.

---

## Compaction notes

**Transcription normalization (model/tool names).** The source garbles several proper nouns inconsistently; normalized in this doc to their canonical forms, listed here for traceability: "Opus48" → **Opus 4.8**; "codecs / codex" → **Codex**; "GBD5 / GPD 5.5 / GBD55 / GBT55 / G V D55 / GPD5 / Five5" → **GPT-5.5**; "Sonic 5" → **Sonnet 5**; "off" (in "off in billing," "off platform," "Setup off") → **auth**; "D-risk" → **de-risk**; "peace nights" (sign-off, removed) → **peace nerds**; "on the fly eyes" → **"on the fly, guys"** (marked inline). Verbatim `[script:]` blocks use canonical names for readability but preserve wording, order, and content.

**"Fable 5" identity — not fabricated.** The speaker never gives Fable 5 a real product name; he places it in "this five family of models from Anthropic" alongside Opus 4.8 and Sonnet 5. Preserved as the speaker framed it; no outside identity inserted.

**"Shop Pay" in the entity roster** is a placeholder artifact and is NOT in the source — [correction: not named]; disregard. (Retained only to flag it explicitly; the actual Clerk facts are below.)

**Sponsor reads (still present in the source despite the "cleaned" assumption).** Promotional framing stripped; embedded factual claims quarantined here.

- **Clerk** (auth + subscription/billing platform; link: **Soydev.link/clerk**):
  - Theo's agents get most of building right, but consistently get **auth and billing** wrong — "the kryptonite of AI agents," especially billing and linking it to the user sensibly; lots of "weird random, transient billing failures across services."
  - Clerk has "the best auth platform that is the easiest to integrate across everything" — web, mobile, or anything else.
  - He's **working with Clerk right now** to get auth for the **T3 Code Electron desktop app** for new remote features.
  - New built-in **subscription platform**; "the easiest and has the best abstraction." Instead of setting up separate **Stripe** staging + production environments (separate keys, product IDs, everything mirrored in your real DB), you configure it in the Clerk dashboard.
  - Once a user pays, payment info is **attached to the user** ("where it belongs"). "I care if this user is subscribed." Custom components/helpers let you check a user's state and plan to render the right UI / take the right path.
  - It "ends up costing the exact same as going to Stripe directly."
  - The **user profile component** has all the billing info built in; would have saved **Mark** a lot of time on billing disputes and email.
  - "If you Google search stripe recommendations, my repo is the first one to come up" — a multi-page guide on getting Stripe to work in your apps; but now he usually points people at Clerk.
- **Infinite Red** (mobile / React Native consultancy; link: **Soydev.link/infinite red**):
  - Building for the web with **React** is easy (agents are good at it); building for **mobile** is still hard. Theo has "tried everything from Kotlin and Swift to React Native"; "AI just doesn't get it anywhere near as well."
  - Infinite Red can modernize your existing mobile codebase, help start from scratch, and onboard your team to do it correctly.
  - They lean heavily into **Expo and React Native**, but can help with **Swift and Kotlin** too, and can build the **native bindings** you need.
  - "GPT-5.5 can invent a cloud from scratch in a few minutes, but can't lay out a UI correctly [in] Xcode" — "insane how bad 5.5 is at mobile without having the right guidance," which is what Infinite Red provides.
  - Clients cited: **Zoom, Microsoft, Domino's, Starbucks** — all worked with Infinite Red to polish mobile apps and get teams ready to build better on React Native.

**Removed per skill rules:** verbal filler, stutters/restarts, the sign-off ("peace nerds"), and pure ad-CTA framing (factual claims from those CTAs retained above). No factual content dropped.
