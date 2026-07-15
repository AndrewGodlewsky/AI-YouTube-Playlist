# Forget Loop Engineering — Agentic Engineering Is About Building AI Developer Workflows

## Metadata
- **Source:** Dan Isler, aka Indie Dev Dan (Indy Dev Dan), software engineer / content creator; his site AgenticEngineer.com; YouTube channel (weekly, Mondays)
- **Participants/speakers:** single narrator
- **Original format:** transcript (YouTube video)
- **Content type:** opinion commentary / conceptual explainer with practical advice
- **Key topics:** why "loop engineering" is the wrong frame; AI developer workflows (ADWs); the three actors of value creation (engineers, agents, code); building a "software factory"; agentic-layer meta-engineering; practical rules for building ADWs
- **Named entities:** Dan Isler / Indie Dev Dan; Boris Cherney [correction: Boris Cherny] (Anthropic); Peter Steinberg (now OpenAI); Blizzard; Adobe Flash; ActionScript 2 and 3; C; TypeScript; Python; React; Evan U [correction: Evan You]; View [correction: Vue]; Ader [correction: Aider]; GPT-3.5 Turbo; GPT-4; Sonnet 3; AgenticEngineer.com; GitHub; YouTube; Codex; Claude Code (said "clawed code"); "pie coding agent"; Kanban; Slack; Teams; CI/CD; Mermaid / Mermaid.live; Tactical Agentic Coding (course); Agentic Horizon (upgrade); Agent experts; ZTE; Thinking in Threads (blog)
- **Concepts/frameworks introduced:** Loop engineering (the term he rejects); AI developer workflows (ADWs); Three actors of value creation (engineers, agents, code); Software factory; The agentic layer (AL) vs the app layer; Building the system that builds the system; The two constraints of agentic engineering (prompting/planning at the start, reviewing/validation at the end); KISS ("keep it simple, stupid"); Work trees; Agent sandboxes; Factory router agent; Specialized agents (scout, plan, build, test, hotfix); Agent experts; ZTE; Vibe coding (contrasted against)

## Contents
- **Thesis: kill "loop engineering"** — why the term is a bad rebrand of the SDLC, and what to focus on instead.
- **Speaker credentials** — Dan Isler's background and why he makes this content.
- **The three actors of value creation** — engineers, agents, code; their costs and reliability ranking.
- **Scaling up the workflow, step by step** — from a single LLM prompt to lint/format/typecheck/test loops to a test agent.
- **The two constraints: plan and review** — where the engineer shows up.
- **Work trees, then sandboxes** — parallelism, isolation, and why sandboxes beat work trees.
- **Kanban / ticketing pipeline** — the agentic layer, scout+plan+build+test agents, CI/CD, skipping the engineer prompt.
- **Production-crash hotfix workflow** — a worked scenario with racing sandboxes and human-in-the-loop.
- **The software factory** — a full routing system of specialized workflows.
- **Why the agentic layer is where all effort goes** — meta-engineering, specialization, templating expertise.
- **Practical advice for building ADWs** — three big tips: keep it simple; do the work yourself first; use agents AND code.
- **Closing / course pitch** — Tactical Agentic Coding, Agentic Horizon, Thinking in Threads blog.

## Thesis: kill "loop engineering" `[topic: why "loop engineering" is the wrong frame]` `[entity: Boris Cherney]` `[entity: Peter Steinberg]`

It's time to talk about loop engineering. The speaker hoped this would blow over after a couple weeks, and hoped a cracked engineer would call this "stupid phrase" what it really is — but no one has, so he'll do it himself.

Forget about loop engineering. It's the wrong way to think about building valuable software with agents at scale consistently. **Loop engineering is a terrible rebrand of the software development life cycle. It's as unclear as it is hype filled.** If you understand the concept broken down here properly, you'll accelerate far ahead of the AI industry. Clarity and simplicity of information gives you speed and performance in your work.

It's much more valuable to think about building with agents as if you're building developer workflows inside your **software factory**:
- Your prompts go into your software factory.
- A specific workflow runs.
- Each workflow is a combination of **code plus agents**.
- Then your results come out.

Forget about loop engineering. Focus your valuable engineering time and tokens on building **AI developer workflows**.

Who is he to go up against big ideas from AI engineers like **Boris Cherney [correction: Boris Cherny] from Anthropic** and **Peter Steinberg now from OpenAI**? `[flag: attribution inferred]` (spoken names transcribed as heard; "Boris Cherney" is almost certainly Boris Cherny of Anthropic/Claude Code; "Peter Steinberg" kept as heard.)

## Speaker credentials `[topic: speaker background]` `[entity: Dan Isler / Indie Dev Dan]` `[example: Dan's career]`

- Name: **Dan Isler, aka Indie Dev Dan.** A software engineer with **over 15 years of EXP** (experience).
- Started out building **Adobe Flash games with ActionScript 2 and 3** with his brothers.
- Interned at **Blizzard**, then quickly moved into the **finance and accounting space**.
- Programmed in **C, TypeScript, Python, "God Awful React,"** and — "God bless **Evan U** [correction: Evan You] for creating **View** [correction: Vue]."
- Was AI coding before anyone had a name for it, with tools like **Ader [correction: Aider]** and classic models like **GPT-3.5 Turbo, GPT-4, and Sonnet 3** — "tools and models you've probably never heard of or used."
- Owns the domain **AgenticEngineer.com**, where thousands of engineers "you've heard of from companies you know" have improved their agentic engineering thanks to information products he's built by hand.
- Self-aware aside: "anyone can pick up a domain name and create a course though, right? Sure." He counters that he also has an "irrefutable trail of code and content for engineers on **GitHub** and this **YouTube** channel every single week for years."
- Claim: he and engineers who follow the channel are consistently ahead of the curve of the AI industry. "I don't just farm news for views like every other tech content creator. On this channel, we think, plan, and build."
- Positioning statement (repeated every few months): **"I'm not a content creator. I'm a software engineer that does content creation on the side."** Why? "Because this technology is too valuable to fall into the hands of a lucky few."
- On selling courses: "And yes, I sell courses, and yes, I benefit from it. Big whoop. Don't do anything you're great at for free. Welcome to capitalism."
- Mission: "I show up here to give engineers like you an advantage you can use to accelerate your career, your work, your business, your engineering in the age of AI, no hype."

## The three actors of value creation `[topic: three actors of value creation]`

**There are now three actors of value creation for engineering work:**
1. **The engineers** (like you and I)
2. **The agents**
3. **The code**

"Knowing when and where to place each of these is the name of the game of agentic engineering." If you master the fundamentals, you'll master the compositions.

On **code**, "the unsung hero of all of this":
- "Everyone in their AI psychosis seems to forget code is fast, always runs the same way unless you tell it not to."
- "It costs nothing. There are no token costs associated with code, the thing that truly moves at light speed."
- There's a hidden cost to implementing every one of these actors. "Everyone's talking about agents. We're all well aware of the cost of engineers, but code is the unsung hero."

**Reliability ranking (most to least reliable): code is the most reliable by miles, followed by engineers, and then agents.** Consistent value creation creates consistent business value.

## Scaling up the workflow, step by step `[topic: building up an AI developer workflow]` `[example: workflow evolution diagram]`

**The most basic developer workflow:** an engineer prompts an LLM, and the engineer reviews the result. "This is the simple foundation that makes up every single loop, every single workflow, every single piece of work moving forward."

- Now it's not just an LLM — in the central node you have **an agent**. "Search your favorite agent and search your favorite model. It doesn't matter anymore. It's about the workflow that you and I execute every single day."
- Scale it up: now **code, agents, and engineers** are all involved. First we add **code** — in this case, just running a **linter**. Add a **condition**: if the linter fails, results go back into the **build agent**; if successful, it passes. "This condition and this routing back to our build agent creates our first loop. Hence the term loop engineering." But loop engineering is too simple, too inaccurate, and there's a lot more to the story.
- Add more **deterministic code**: now multiple pass/fail statements route back into the build agent — "your Codex, your clawed code [correction: Claude Code], your pie coding agent, whatever your agent harness is."
- Add a **code formatter**. "It doesn't matter what language you're in — linting your code, formatting your code, type check your code, and then keep scaling up the validation loops to run back into your agents." These conditions are "what makes up what is called the loop. But there's a lot more going on here. This is really a workflow of how information travels within a system."
- Add **testing**: "A very valuable piece of code here is testing your code." Take all these results, feed them back into the build agent over and over until the results all pass, giving the **final engineering review**.

The full set of validation steps named: **linting, formatting, type checking, testing** (all feeding failures back into the build agent).

## The two constraints: plan and review `[topic: where the engineer shows up]`

"You and I always show up at the ends. **These are the two constraints of agentic engineering: prompting, also known as planning, and reviewing, also known as validation.** If you're agentic engineering at scale properly, you're showing up at the beginning and the end — with a few exceptions."

Next scaling step: collapse all testing, validation, linting, and type checking into a **single test agent**. "So now we're scaling our compute to scale our impact. **We're adding compute to add confidence.**" You've handed this test agent everything you want to test; if something goes wrong, send the context back to the build agent; if it passes, the engineer reviews, and then you ship the deliverable / ship the code.

Themes as you scale up developer workflows:
- You **add agents** and you **add code**.
- "But what you don't want to add is more engineering effort outside of building the system that builds the system."

Add **planning** to the workflow. "These are all steps that you and I, the engineer, used to take and execute ourselves." The old human sequence: **plan the work → build the work → test the work → have another engineer review → finally ship it into production.** "It's a developer workflow, and all we've done here is added AI to it. The loops is just one piece of it."

Warning against the naming spiral: "If we have loop engineering, we need to have **condition engineering**, and then **function engineering**, and then a **WordPlus [word plus?] engineering** for every type of control flow inside the software development lifecycle, which is going to go on forever." `[flag: attribution inferred]` ("WordPlus" transcribed as heard; likely a stand-in for "for-loop / while-loop / etc." control-flow names.)

## Work trees, then sandboxes `[topic: parallelism and isolation]` `[example: work-tree vs sandbox]`

A very popular pattern: **push each of your agents into their own work tree.** This creates isolation and parallelism, lets you do more work in parallel, and has a nice side effect — "the agents don't trip over each other."

- Write a prompt into a **piece of code that builds your work trees**: a deterministic piece of code kicks off multiple work trees based on the prompt, then executes several different agents running in line.
- You now have multiple work trees running the **plan → build → test → review → merge → ship** pipeline — "the workflow you and I used to go through as engineers, building by hand. Now we have AI, hence AI developer workflows."
- "This is where you should focus your engineering time. How can I combine the three actors of value creation — engineers, agents, and code — to create workflows that execute large amounts of work on my behalf, on behalf of my company, on behalf of your users and products. That's the name of the game."

**Work trees are "a great place to start, not a great place to end. There are a lot of problems with work trees."** Do one better by giving each agent its own **sandbox**:
- Instead of spinning up work trees, give every single agent its own computer / its own **agent sandbox** to operate in.
- "Once you do this, you have full isolation." You yourself can jump into the sandbox to look at the work, the result, the web page, the tests, the application — whatever you need for your review. Once all the work comes back in, you **merge and ship**.
- "It's designing these AI developer workflows that is the most value-creative thing an engineer can do." Hence the recurring line: **"You want to be building the system that builds the system."**

## Kanban / ticketing pipeline `[topic: the agentic layer and ticket-driven workflows]` `[entity: Kanban]` `[example: Kanban-to-ship pipeline]`

A common next step: set up a **Kanban board** / ticket system. Input comes from all over your organization — **support, product, and engineers.**

Key delineation from **Tactical Agentic Coding**: the idea of the **agentic layer**. "The agents, the prompts, the skills, the system prompts that wrap your application are the thing to be focused on right now. Because when you put those together with your code, your system, your entire team and organization, you are agentic engineering."

**"Agentic engineering is not just about the agents. Spoiler alert, it's about your team and most importantly your users — and putting together the most valuable stack of the actors of value creation."**

The Kanban pipeline:
- For most teams: tickets are analyzed by an **engineer who actually knows what's going on**, who translates the ticket into a **mid-to-low-level prompt** passed into a full workflow / agent sandbox.
- For **advanced teams**: "if you're teaching your organization how to write prompts well enough, and as models become more capable, you can **skip your engineer input prompt** — because your engineer's job should be building the system. We act on the meta layer, the layer that can compound across our organization." Advanced teams can skip the engineering prompt **if this step is done properly.**
- Kanban boards are "just code — there are no agents there." Then run code to move the ticket into **planning**.
- **Agents take over the pipeline:** a **scout agent** looks for all the code, tickets, documentation, and previous spec files, then hands to a **plan agent**. "So we're splitting up our searching and our planning between two agents here. Once again, scaling compute, scaling impact."
- Plan phase complete → run code to **update the ticket**, move context, do specific work inside the sandbox → the **build agent** kicks off.
- Build agent moves it into **testing** after it's done → the **test agent** tests. "This individual loop, which is just one part of the developer workflow, executes until the result passes."
- Then run **CI/CD**: it can pass, or it can fail and go right back to the build agent to resolve the issues.
- Outside the sandbox, **engineer reviews the code**. Fail, pass, ship.

"This is much more than just prompt engineering. It's much more than context engineering, harness engineering, loop engineering. This is about how teams move as an organism with all the actors inside." And for a small solo dev shop, "same deal — it's about how you and your agents work together with code to generate valuable results."

## Production-crash hotfix workflow `[topic: agentic incident response]` `[example: production-down hotfix]`

Scenario: **a support crisis — production is down / has crashed.** The question posed: "What AI developer workflow do you have planned in your organization right now when production goes down? How are you leveraging engineers, agents, and code to resolve this and stop your business from leaking cash while your production system is down?"

The designed/architected workflow:
- **Support files a ticket** → it goes right to **Slack / Teams** / your communication channel → **one of your cracked engineers picks it up immediately.**
- They **prompt a scout agent** that routes right into a **hotfix agent.**
- The hotfix agent "has a specialized set of mental memory. It's an agent expert that knows and is prioritized to get things fixed. It's not doing things the right way, it's not doing things the fancy way, it's not optimizing anything — it's getting the fix out ASAP and nothing else. This is a surgical hotfix agent, a custom agent that you've specialized, that you've templated your engineering into."
- **Human in the loop:** "This is a hotfix. We need to know the solution is gonna work. So you put in human effort — you use engineering effort to approve or reject. This creates a single loop."
- If approved: **build up a bunch of sandboxes to run the solution in parallel.** "I want the first fastest agent that has a solution to win. Whatever your compute budget is, you'll scale this up or down. If you're in a complex production system, you might want **three, five, ten agents** running and racing toward a solution in their own agent sandbox. You don't care — you have the compute, you've done the agentic engineering to scale your impact."
- Each runs its individual loop in its sandbox → passes or fails. If it fails, it goes right back to the hotfix agent and to you to resolve. If successful, you the engineer validate it and get the hotfix shipped ASAP.

Direct challenge to the audience: **"Do you have an agentic workflow for production crashes? Can you get that resolved in record time using the three actors of value creation in the age of agents — engineers, agents, and code, all three?"**

## The software factory `[topic: software factory as a routing system]` `[example: full software factory]` `[entity: CPU]`

Push the workflows further and eventually you get a structure that "really starts turning into a **software factory**." You have **many different types of specialized agent-sandbox workflows** — some for chores, one for a bug, one for a feature, one for the hotfix just walked through. "Any specialized AI developer workflow you need can be built and routed to thanks to your **routing system**." The loops are just one small piece of this picture.

"In all this is a great level of prompt, context, harness engineering. There are a million ways to do this, a million different **multi-agent orchestration patterns** to build into this. The key is that you have the right combination at the right time to push engineering work through end-to-end with the agents, with code, with engineers."

Aside on repetition: "I know I'm repeating myself. I'm doing it on purpose. Most success in any domain is about doing a few things and saying a few things and focusing on a few things over and over and over."

**Full software factory walkthrough (Kanban example):**
- **Anyone can file a ticket** — a feature, a bug, a chore.
- Advanced teams **skip wasting engineering time** transferring the Kanban ticket into a low/mid-level engineering breakdown; they go right to **kicking off a software factory the moment the ticket lands.**
- Once the factory starts, it **marks the ticket "in progress"** and moves it.
- A **factory router agent** — "this could just be a simple LLM call, or some deterministic code. The exact nodes are up to you." A **factory agent** intakes the results, does a quick look at the codebase, and understands what AI developer workflow to execute.
- **Set up a sandbox** first. "We're not limiting our agents anymore."

**CPU aside:** "This is what the **CPU crunch** is all about. CPUs are getting wiped off the board. Outside of scaling **RL** and other **ML engineering** related work, **agent sandboxes** are going to — I can guarantee you this — be the majority of computers out there in the world. You and I will be using fewer and fewer devices while our agents continue to scale up and use more sandboxes." `[flag: attribution inferred]` ("CPU crunch / CPUs getting wiped off the board" — likely means GPU/compute demand; kept as spoken.)

- The agent decides **what type of workflow** gets the job done "at the best price, at the best performance, and at the right speed." You won't run your hotfix or feature workflow scaling out your very best agents for everything: "Maybe your **build agent is a workhorse model**, but your **planner and your scouters are going to be state-of-the-art models** so nothing gets missed."
- **Don't deploy heavy workflows for a chore.** "For your chore, throw a single agent at this with a workhorse model, maybe even a lightweight model — build it, run the lint, run the CI/CD, engineer reviews it, and ship it out."
- **"We'll talk about ZTE in a second, but the best teams are going to start dropping off engineering review because they've built the best system possible that they know is going to execute for them."** `[flag: attribution inferred]` ("ZTE" is left undefined in the transcript; in context it denotes dropping the human engineering-review step — plausibly "zero-touch engineering.")
- "Every single unique workflow is unique for a reason. There are multiple workflows you want to build out here — multiple AI developer workflows you should be building out, not just one." General rule of thumb: **start simple.**
- Scaled up, you end up with a **software factory that can operate your application as well as — and if you're doing it right, better than — you and your engineering team.**

## Why the agentic layer is where all effort goes `[topic: agentic-layer meta-engineering vs the app layer]`

"This is why all your effort goes into this now: the **agentic layer** — the **AL, the agentic layer, not the app layer. The app layer is for your agents. The best engineering teams never touch the product themselves.**"

- "I know this might be controversial. Some engineers are gonna hate hearing this, but the best teams are doing meta work on the agentic layer. They're **building the system that builds the system.** That is the central thesis inside **Tactical Agentic Coding.** Thousands of engineers know that."
- Caveat: "That doesn't mean you can't jump into the app to do work. But when you have a successful product scaled with users, the name of the game is building a software factory that operates everything **better than you alone could, better than code alone could, and better than agents alone could** — three actors of value creation: agents, engineers, code."

**Conclusion of the frame:** "It's not a loop you're after, it's an **AI developer workflow.**" Rebuttal to the obvious objection: "You might be thinking, but you drew a million loops — isn't this a loop? Fine. If you want to call it a loop, I don't care. I think a loop is too constrained. If you're gonna call it a loop, we're gonna need **if engineering**, **throw engineering**, **exception engineering** — name all these things engineering. This is a developer workflow." "Engineers used to decide if something was a chore or a bug, we used to write the plan, execute it, and so forth. But now we have a new tool — that's all it is. We have agents to work with. That gives us AI developer workflows."

**Highest levels / organizational scaling:**
- "At the highest levels of agentic engineering, you're building **software factories that execute the right work and the right combination of engineers, agents, and code across your organization.** Once you really start to scale it up, you're gonna **add your other teammates** — your other team members from other **cross-cutting concerns** inside your business. But at the core of it, **the engineers are responsible for the code.**"
- "I think a lot of orgs are gonna have a problem with this once they start scaling in and adding other team members — especially ones that **can't write clear tickets for the life of them.** You've seen this a million times. **It's the most painful thing when your product manager, your CTO, your tech lead just writes a shit ticket and you have to translate it.** So there's a lot of **people, organizational-level work to be done here.**"
- "But at the end of the day: you the engineer, plus the agents, plus the code, making up the AI developer workflow [said 'AA developer workflow']. This is what it's all about. **This is where value is going to be created at absurd levels, at absurd scales.**"

**Specialization argument:**
- "I've been pushing against out-of-the-box agents for a long time. Specialization is the name of the game."
- "What is a product? What is a company? Unless you're a big tech giant, a product or company is a set of people and technology that solve a **specific problem for a specific avatar, for a specific user, for a specific customer.** By very definition, [it] is specialization."
- **"Your expertise is the most valuable thing you have now. And you can template that into your engineering — into your AI developer workflows. This is the greatest leverage point of agentic coding."**

**Vibe coding contrast:** "This is not vibe coding. **Vibe coding is not knowing how the system works and not looking at how the system works. Agentic engineering is knowing your system so well you don't have to look.**" That's because you the engineer "have moved up a layer — meta engineering — compounding an advantage by optimizing the three actors (engineer, code, agents) into the right developer workflow at the right time, at the right performance, at the right price, with the right speed."

**Where it leads:** "You'll be building AI developer workflows into your products for your customers — with your customers as nodes — and with your companies, every user that can prompt into the system and receive results out of the system. You have to design this system. It's just another system."

**The dirty secret / payoff:** "Once you get this right, you set up the right guardrails, the right harness (prompt, context, harness engineering, all of it) — you have a **repeatable workflow that you can run tens, hundreds, and thousands of times, delivering consistent results** over and over again, **if you template your engineering into the fabric of your AI developer workflows.**"

## Practical advice for building ADWs `[topic: how to build AI developer workflows]` `[entity: Mermaid]` `[example: anime app one-shot]`

"I've written **hundreds and probably thousands** of these AI developer workflows by now." Distilled advice ("the oil of everything I've learned"):

**Tip 1 — Keep it simple (KISS: "keep it simple, stupid").**
- Start with the simplest workflow you can think of. After you get an agent running, you prompt back and forth and babysit your agent — "just let it lint your code."
- **Critical separation:** "I'm not saying write a skill, have your agent build, and at the bottom of the skill run lint. **Separate this out.** Use an **agent SDK**, run a build agent, do work, then run a linter. When the linter fails, pass that back into the build agent **with the same session ID.** You have to separate your code and your agents — otherwise you just have an agent calling code. That's not what we want. We want **separation of concerns** all the way through."
- "This is **not** a big skill where you run a hundred different nodes of workflows. There are massive testing, massive validation problems with doing that."
- Then add a couple nodes and start solving real problems: run your type checker, run your linter; if things go wrong, funnel it back into your build agent. "You're starting to build a larger unit, a larger system that operates without you. You show up at the beginning and the end — the two constraints of agentic coding, planning and reviewing — and your system does everything else."
- Then start **separating out and specializing your agents** — "maybe separate your front end and your back end, maybe building and testing. The key is that you separate the context out so your context can move between individual agents and code."
- "You can absolutely start with **pure skill-based workflows**, where it's all one skill outside of the prompt and the review. But **as soon as you start productionizing / getting serious about your ADWs, you must separate code out of the skills** — because that's still your agent running it. You have to be super clear about those steps so you can set up the proper guardrails and information flows."

**Tip 2 — Design your ADWs by doing the work yourself first.**
- "For a lot of engineers this will sound insanely painful." You can still use your agent in the terminal — run the build workflow, do the testing. "I'm not saying do it by hand. That would be a waste of time now."
- "But whatever workflow you're setting up, **run it end to end, step into each node yourself, run the paths, run the condition, watch the functions get executed, do the review, do the ship to production** — and then start writing this all as a combination of agents, engineers, and code."
- Recommendation: use **Mermaid**. "This is like an adaptation of a Mermaid diagram I had an agent create using a plan-build-test AI developer workflow in one shot. I created an **anime application**, which is of course based on a Mermaid diagram. Shout out to Mermaid, shout out to **Mermaid.live**."
- "Sit down with a pencil and a piece of paper, or use Mermaid, or whatever. Really sit down and write out your workflow."

**Tip 3 — Use agents AND code (not just agents).**
- "You can always start with agents and skills. But as soon as you hit production / want to get serious, **move some of that skill work into code.**"
- "This is not just about token costs. This is about **performance, reliability, and speed.** Everyone in their AI psychosis has forgotten that **speed costs zero tokens. There's no hallucination. It does the exact same thing every time, and it literally runs at the speed of light.** So don't over-leverage on agents. Balance it out with actual code / code execution."
- "There is **information orchestration** — this is what context engineering is. You're gonna need a place for all the results in between each step. Yes, it's gonna take time, it's gonna be a little annoying, and during the process you'll wonder, 'I should just throw this all in the skill.' **You'll be wrong down the road. I can guarantee it. I've been there. Don't waste your time doing shit other engineers have already done wrong. Separate it out as you scale.**"
- "Agents plus code beats either alone, especially when you start really scaling these into legitimately large AI developer workflows." Why? "Because you're gonna need to test this node — test plan into build, test plan into build and update the status into testing and to fail. This is all still a system you, the engineer, are responsible for."
- **Keep using classic engineering patterns: isolatable, decoupled, single interface.** "All that stuff matters probably even **more** now — because once you do it right and set up your AI developer workflow, it gets multiplied hundreds and thousands of times, and your agents plus your code can drive the outcomes for you."
- "Step away from the vibes and the AI psychosis a little bit — because if you're gonna do serious agentic engineering, you need to know what's gonna happen in your system."

## Closing / course pitch `[topic: course pitch]` `[entity: Tactical Agentic Coding]` `[entity: Agentic Horizon]` `[entity: Thinking in Threads]`

- Thanks the audience for trusting him and following "this massive journey of agentic engineering."
- Recommends **AgenticEngineer.com**, specifically **Tactical Agentic Coding**: "You're gonna hear a lot of what I just said, really broken down step by step across **eight lessons**, and then **six additional upgradable lessons** if you're interested."
- Restates the big idea: **AI developer workflows — building systems that build systems. "We're not touching the application layer anymore. We're touching the agentic system, the agentic layer that builds it on our behalf."**
- The pitch: **Tactical Agentic Coding is the first eight lessons; you can upgrade to Agentic Horizon** for upgradable ideas. "The really big idea there is, of course, **multi-agent orchestration**, but **agent experts** is turning out to be a massively banger idea, a massively important idea for engineering in the age of agents — if you want to build **true specialists** that outperform out-of-the-box agents."
- Refund policy: **"a very clear 30-day refund before you start lesson four."** "If you don't like my style or you're not getting the core of it, it's fine. I don't want you in here if you don't want to be. 30-day refund before you start lesson four." Linked in the description.
- Free alternative: the blog **Thinking in Threads** — "if you vibe with the ideas here and don't want to jump into Tactical Agentic Coding right away." "It covers a lot of the same ideas." Linked in the description.
- **"99% of everything I do here on this channel — it's all free. It's out there for you to understand and master agentic engineering."**
- Sign-off theme: "You know where to find me every single Monday. Stay focused and keep building."

## Examples & case studies

- **Dan Isler's career** — Adobe Flash games (ActionScript 2/3) with his brothers → intern at Blizzard → finance/accounting → C, TypeScript, Python, React, Vue → early AI coding with Aider, GPT-3.5 Turbo, GPT-4, Sonnet 3. Point: 15+ years' experience and an early, "irrefutable" track record justify his authority to critique "loop engineering."
- **Workflow-evolution diagram** — step-by-step buildup: engineer→LLM→review, then add agent, then lint + condition (first "loop"), then formatter, then type check, then test, then a single test agent, then planning. Point: the "loop" is just one node in a broader **AI developer workflow**; naming it "loop engineering" misses the whole picture.
- **Work trees → sandboxes** — deterministic code kicks off multiple work trees running plan→build→test→review→merge→ship; sandboxes go further with full per-agent isolation. Numbers: none, but "work trees are a great place to start, not a great place to end." Point: scale compute to scale impact while keeping isolation.
- **Kanban ticket pipeline** — support/product/engineer files ticket → (advanced teams skip the engineer prompt) → scout agent + plan agent → build agent → test agent (loops until pass) → CI/CD (pass or fail back to build) → engineer review → ship. Point: the agentic layer wrapping your code/team/org is agentic engineering.
- **Production-crash hotfix** — support ticket → Slack/Teams → cracked engineer → scout agent → surgical hotfix agent (an "agent expert") → human approve/reject (single loop) → **3, 5, or 10 sandboxes racing**, fastest solution wins → validate → ship ASAP. Point: you should have a pre-designed agentic incident-response workflow.
- **Software factory** — routing system dispatching many specialized workflows (chore, bug, feature, hotfix); a factory router agent (simple LLM call or deterministic code) picks the right workflow at the right price/performance/speed; cheap workhorse/lightweight models for chores, SOTA models for planners/scouts. Point: build the system that operates your product better than engineers, code, or agents alone.
- **Anime application (one-shot)** — Dan had an agent create an anime application in one shot using a plan-build-test AI developer workflow, based on a Mermaid diagram. Point: demonstrates ADWs in action and endorses Mermaid / Mermaid.live for diagramming workflows.

## Named entities

- **Dan Isler / Indie Dev Dan (Indy Dev Dan)** — the narrator; software engineer (15+ yrs), course seller, YouTuber; owns AgenticEngineer.com.
- **Boris Cherney [correction: Boris Cherny]** — AI engineer at **Anthropic**; cited as a source of "big ideas" the speaker is pushing back on.
- **Peter Steinberg** — AI engineer "now from **OpenAI**"; cited alongside Cherny as a source of big ideas being pushed back on. `[flag: attribution inferred]` (name kept as heard).
- **Anthropic** — company; Boris Cherny's employer.
- **OpenAI** — company; Peter Steinberg's current employer.
- **Blizzard** — game company where Dan interned.
- **Adobe Flash** — platform for the games Dan built early on.
- **ActionScript 2 and 3** — languages used for the Flash games.
- **C, TypeScript, Python, React** — languages/frameworks Dan programmed in ("God Awful React").
- **Evan U [correction: Evan You]** — creator of **View [correction: Vue]**; "God bless" him.
- **Vue** — framework created by Evan You.
- **Ader [correction: Aider]** — early AI coding tool Dan used.
- **GPT-3.5 Turbo, GPT-4, Sonnet 3** — classic models Dan AI-coded with early.
- **AgenticEngineer.com** — Dan's site / product hub.
- **GitHub** — where Dan's code/content track record lives.
- **YouTube** — Dan's weekly channel (Mondays).
- **Codex** — an agent harness example.
- **Claude Code (said "clawed code")** — an agent harness example.
- **"pie coding agent"** — an agent harness example (transcribed as heard).
- **Kanban** — ticketing/board system used in the pipeline examples.
- **Slack / Teams** — communication channels where a production-down ticket lands.
- **CI/CD** — continuous integration/deployment step in the pipeline.
- **Mermaid / Mermaid.live** — diagramming tool recommended for mapping out workflows.
- **Tactical Agentic Coding** — Dan's course (eight lessons + six upgradable); central thesis "build the system that builds the system."
- **Agentic Horizon** — the upgrade path from Tactical Agentic Coding; covers multi-agent orchestration and agent experts.
- **Agent experts** — concept/feature within Agentic Horizon; building true specialist agents that outperform out-of-the-box agents.
- **ZTE** — undefined acronym referenced in the context of dropping engineering review; `[flag: attribution inferred]` (plausibly "zero-touch engineering").
- **Thinking in Threads** — Dan's free blog covering the same ideas.
- **CPU / CPUs, RL, ML engineering** — referenced in the "CPU crunch" aside about agent sandboxes becoming most of the world's computers.
