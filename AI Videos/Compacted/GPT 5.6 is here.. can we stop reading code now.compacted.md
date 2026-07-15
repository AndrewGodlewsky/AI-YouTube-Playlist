# GPT 5.6 / Fable Era: Can We Stop Reading Code Now?

## Metadata
- **Source:** Single-narrator tech/software-development commentary (YouTube); channel associated with `neatcode.fyi`
- **Participants/speakers:** Single narrator
- **Original format:** Transcript (cleaned; a Cursor sponsor read remained and is quarantined below in Compaction notes)
- **Content type:** Opinion commentary / argument
- **Key topics:** Whether developers should read AI-generated code; the layers-of-trust model of code ownership; the junior→director responsibility spectrum; LLM non-determinism and leaky abstractions; slow-vs-fast build tradeoffs; "loops engineering"/software factories
- **Named entities:** Fable (Anthropic's newest model), Anthropic, GPT 5.6, GPT 5.5, Jonathan Blow, bun (the bun rewrite blog), React, Zig, Rust, Claude Desktop app, Cursor (sponsor), neatcode.fyi, MacBook, Windows, iOS
- **Concepts/frameworks introduced:** Layers of code you're not responsible for (OS, DB engines, runtimes, libraries/frameworks); AI-generated vs human-written code distinction; the role/responsibility spectrum (junior dev → mid-level → senior/tech lead → managers/directors); leaky abstraction (as analogy); LLM non-determinism; loops engineering / software factories; least-privilege permissions; static typing as a safety system; slow-vs-fast tradeoff

## Contents
- **The setup: a new debate** — Fable and GPT 5.6 are public; should we read any code at all?
- **We already don't read most of our code** — layers of trust
- **AI-generated vs human-written code** — and who chooses the frameworks
- **The oversimplified role diagram** — the responsibility spectrum from junior to director
- **Compaction notes (sponsor facts — Cursor)** — quarantined claims from the sponsor read
- **The "build X" disagreement** — vague prompts that produce working output
- **Why the narrator still uses GPT 5.5** — the code-duplication example
- **Leaky abstractions and non-determinism** — the port-conflict example
- **When it might be OK to not read the code** — ownership, scaling, and systems
- **Slow vs fast, and how the narrator actually works**

## The setup: a new debate `[topic: should we read AI-generated code]` `[entity: Fable]` `[entity: GPT 5.6]` `[entity: Anthropic]`
There's a lot going on lately. Fable, the newest model from Anthropic, has been re-released. And now the GPT 5.6 generation of models is public — "the government has allowed that." As always, there's a new debate.

Last year the question was whether we should even be handwriting any code. Now the question is whether we should even be *reading* any of the code at all, now that we have this next generation of models.

The narrator takes the question seriously but is upfront about bias: "I think most serious people at this point would say that the idea of not reading any of your code is just a ridiculous thing to do." He agrees with that — even now, even with models like Fable and GPT 5.6. But that doesn't mean there isn't an interesting discussion to be had.

## We already don't read most of our code `[topic: layers of trust]` `[entity: Jonathan Blow]` `[entity: bun]` `[entity: React]`
First point: most people are *already* not reading most of their code. Unless you're like **Jonathan Blow**, implementing your own game engine to create your own game, there are a lot of layers you are not responsible for:
- **Operating systems and database engines** — generally pretty reliable.
- **Language runtimes** — also usually pretty reliable, but not always. Example: if you look at the **bun rewrite blog**, you'll see they had plenty of issues.
- **Libraries, frameworks, and component libraries for front-end frameworks** — this generally makes up a lot of the code that's actually shipped, but we're only responsible for a pretty small amount of it.

That's one point. But keep in mind: just because *you're* not responsible for this doesn't mean another person isn't.

## AI-generated vs human-written code `[topic: who chooses frameworks]` `[entity: React]`
There is a distinction between **not reading AI-generated code** versus **not reading code that another human has written**.

Also, developers are generally the ones still responsible for *choosing* these things — which framework to use, which library to use. So there's a level of trust established: if you're using a framework like **React**, there are a lot of people responsible for making sure those things are high quality, and there's a lot to lose if those things have a lot of issues.

## The oversimplified role diagram `[topic: responsibility spectrum]` `[example: role diagram]`
The narrator presents a "very oversimplified diagram" — he thinks this is actually where a lot of the disagreement (and a lot of the hype) comes from. He notes he's criticized the hype machine a lot, but doesn't think it's always people being nefarious or trying to manipulate others — "I think it's just that people are approaching things completely differently."

The diagram is oversimplified and highly company-dependent. The roles, from bottom up:

- **Junior dev** — core responsibility is generally to *implement* things, and usually that's code. There are other responsibilities too (learning about the product, being involved in meetings), but the core one is implementing code you may not even be designing.
- **Mid-level** — the roles aren't one-to-one; pretty much everywhere there's a level of working one level up and one level down, with overlap above and below. Once you go one level higher, you're also **designing** your own code — API design or some level of architecture design.
  - Aside on design: "The design part is really always been the most important part of software development." That's why the actual implementation can be delegated to someone else if it's just about implementing some functions — not that that's unimportant, not that it couldn't be done wrong, especially depending on the type of work you're doing. This is extremely important. But design encompasses more than that, and the actual implementation is dependent on the design.
- **Senior / tech lead** (merged together; the narrator is also ignoring higher levels like principal engineers) — core responsibility is to design *and delegate*. It's company- and role-dependent: plenty of seniors don't end up delegating and just design and implement their own big features. These designs are generally bigger and affect the entire team — choosing which frameworks to use, which databases to use, then breaking up and delegating that work.
- **Managers and directors** — things get blurry. At this level you generally don't write code, and most of the time you don't read code either. "That's kind of the point of this section." Depending on company size, you might not even have this (managers/directors) layer — you might just have the level below it.

The idea is that this is sort of a **spectrum**.

## Compaction notes (sponsor facts — Cursor) `[entity: Cursor]` `[entity: neatcode.fyi]`
> The original transcript still contained a sponsor read for **Cursor**. Promotional framing stripped; embedded factual claims quarantined here.
- **Sponsor:** Cursor. Try at `neatcode.fyi/cursor`.
- Narrator's stated thesis (framing the sponsor): "most agentic development is gonna move away from agents running on your machine to agents running in the cloud" — and Cursor is early on this.
- Narrator records on a **Windows** machine but generally develops on his **MacBook**; everything is synced because he's working in his browser.
- Sessions are automatically synced to any device, including his **phone** — Cursor now has an **iOS app**.
- Use case cited: a "bug fixing recurring event" (mentioned in one of his videos a couple weeks earlier) — he called it one of the best use cases of agents. He gets a lot of bug reports and normally tediously copy-pastes each into a prompt for the agent to fix.
- Advantage of cloud agents over machine-scheduled automation: no need to worry about your machine being on and not asleep for the automation to run.
- A barrier to cloud agents is **environment setup** (permissions, etc.); you don't want to manually set things up every time you spawn a new cloud agent. Cursor spent a lot of time making that painless.
- Evidence claimed: he clicked a **single button** and Cursor figured out everything about how to set up and run his app; it **automatically recorded a video** he can watch as proof that it actually ran the app and it works as expected.

## The "build X" disagreement `[topic: vague prompts produce working output]` `[entity: Fable]` `[entity: GPT 5.5]`
Even before the models got really good — which in the narrator's opinion was **November of last year** — people were saying (and are saying now with Fable) that they give a relatively vague prompt like "build X" (could be anything — a calculator, a web app that works end to end, even some kind of video game), and what comes out actually works. That's when they say: "holy crap, all of this stuff, everything below it is no longer necessary."

Counterpoint: on some level this was always kind of possible — you could go to someone's GitHub repo, clone something as close as possible, and claim you delivered a thing that works, even if it didn't do exactly what was asked. But even the LLMs at this point don't exactly do *that*.

The narrator thinks this is also where a lot of the disagreement over *what the best model is* comes from. Example: **Fable** is pretty good at this — "it's actually really good at inferring things and making good assumptions, even if details aren't provided." That's why a lot of people prefer it.

## Why the narrator still uses GPT 5.5 — the duplication example `[topic: LLM steering]` `[entity: GPT 5.5]` `[example: page duplication]`
Even after Fable came out, the narrator still used **GPT 5.5** for most of his work, "because I operate at a different level." He's tried the vague-prompt approach many times and has even been willing to live with imperfect code. But there are certain things that are very hard to ignore — and hard to recognize without an understanding of code.

Quick example: they were duplicating some functionality from one page to another. This involved a few components that aggregated to "like a few thousand lines of code."

To him it showed a key distinction between people and LLMs:
- LLMs are machines; they can write a ton of code very quickly — no human could possibly match that.
- But they also just do dumb things, even with the best models today.

What the LLM did was something no human would do: it **duplicated all of the functionality** rather than making the components reusable for the other page. No human would ever do that, because they know it would involve way more work — and it would be much less maintainable in the future. In this case that mattered, because they were also working on a redesign, so ideally you keep things as simple as possible for the long run. But an LLM isn't going to do that on its own.

You can *tell* it to, and if making the component reusable is trivial, it'll do it — "but I've found that it requires a lot of steering, a lot of steering that only a developer could do." People — even some developers today — who never handwrote code don't know the pain of re-implementing something from scratch when instead you could just make it reusable.

## Leaky abstractions and non-determinism `[topic: leaky abstraction and LLM non-determinism]` `[entity: Claude Desktop app]` `[entity: Fable]` `[example: port conflict]`
The narrator calls this "almost kind of like an analogy of like the concept of a **leaky abstraction**." His example of leaky abstractions elsewhere: **component libraries** for UI frameworks — he doesn't like them, and honestly doesn't even like the idea of frameworks in general, though they're often necessary and he does use them.

The point of an abstraction — like a compiler — is that most of the time (and with compilers this is really true the vast majority of the time) it abstracts something so you don't have to go down a level. Everybody wants to operate at the top level these days and get rid of everything below it. But LLMs don't work one-to-one like a compiler — not just because they haven't gotten good enough, but also because **they are non-deterministic**. This is always clear for anybody who's looking, even with Fable.

Concrete example — running a few different chats with Fable using the **Claude Desktop app**, with his app already running:
- In a different chat it tries to start the app and finds the port's already taken (for a browser use case).
- **Sometimes** it says: okay, the port is taken, let me just test it on that port.
- **Sometimes** it says: okay, the port is taken, let me just start a new instance of the app.

This is even when everything is on the same branch, same work tree — so starting a new instance doesn't make sense. Why does the LLM do that? Because it's non-deterministic.

## When it might be OK to not read the code `[topic: ownership, scaling, and systems]` `[entity: bun]` `[entity: Zig]` `[entity: Rust]`
The narrator's last point — "maybe this is the part that will ruffle some feathers." He thinks most developers operate at the implementation level, and it's because they *want* to. It's not that a good developer can't be a manager if they wanted to — a technical person is probably *more* capable of operating at the manager level than a non-technical person, he believes — "but we don't like to." One reason: giving up control.

So here's his argument that in many cases it might actually be okay to *not* look at the code. Admission: "there actually is plenty of code that I've committed and shipped over the last few months that I did not closely read."

But it's more nuanced. Analogy: somewhere on this responsibility spectrum there is **ownership and responsibility** for what's going on inside the entire org / application / company. But no one person can actually be responsible for all of it. The **CEO** is technically responsible for the code the junior writes — so if there's a massive security issue, or a production database gets dropped, the CEO kind of owns that.

What's the solution? Does the person who owns that have to say "to prevent that in the future, I have to be the one that writes and reads every single line of code"? Of course not. The idea is to **scale the system, the company, the culture** without that micromanagement, because it's just not feasible.

This, he thinks, is where the people saying "we should read less code" and the people saying "we should now be doing **loops engineering** and **software factories**" converge. To prevent things like these, we put **systems** in place:
- Setting **permissions with least privileges** that are needed.
- Systems like **static typing**.
- Example from the **bun rewrite**: one reason they went **from Zig to Rust** — something he thinks he discussed in a podcast episode — is that it's technically possible to do everything in Zig (in terms of the end product they're now doing with Rust), but it's about setting up a *system*. It doesn't just boil down to a "skill issue," because there's always going to be a skill issue. The goal should be setting up a system that **minimizes the risk of things going wrong** and **maximizes the value that can be created**. Even that rewrite wasn't as trivial as "migrate from one language to the other and make no mistakes" — a lot of thought went into it.

What makes it confusing: everybody thinks we should now be operating at the loops-engineering level — setting systems in place so AI can just fill in the blanks of everything. "But we're definitely not quite there yet." There's still so much involved at the implementation level. That doesn't mean we shouldn't try to operate more at the systems level.

## Slow vs fast, and how the narrator actually works `[topic: slow-vs-fast tradeoff]` `[entity: Fable]`
This goes to the tradeoff between **going slow versus going fast**:
- Go too fast: you end up with code that doesn't work, or that just turns into **slop**.
- Go too slow: you would never ship code.

So there has to be a happy medium — "and that's always been the case, not just with AI code, but just building in general." He's seen things moving in the fast direction recently and finds himself trying to force himself to do that too. But there are many times he pushes too far and realizes he's ended up with things that don't work at all, and then has to slow down.

How he actually works, "to this point": he still operates *below* the systems line. When building something to get what he actually wants, he still does **smaller-scoped tasks using a faster model** than something like **Fable**. He doesn't see that changing for most use cases anytime soon — "and I'm not even working on anything that crazy or complex."

Closing: there are a lot of arguments to be made, and the entire industry is figuring it out as we go.

## Examples & case studies
- **Layers of trust** — OS/DB engines/runtimes/libraries — most code shipped isn't code you're responsible for; **bun rewrite blog** cited as a runtime with "plenty of issues." Point: we already don't read most of our code.
- **Jonathan Blow** — the counterexample of someone who *does* go all the way down (implements his own game engine for his own game).
- **Page-duplication example** — LLM duplicated a few components (~a few thousand lines) across two pages instead of making them reusable, during a redesign; shows LLMs do "dumb things" no human would, and need heavy developer steering. Model in use: GPT 5.5.
- **Port-conflict example** — Fable via Claude Desktop app, same branch/work tree: sometimes reuses the taken port, sometimes spins up a new app instance. Demonstrates LLM non-determinism / leaky abstraction.
- **Component libraries for UI frameworks** — the narrator's standing example of a leaky abstraction he dislikes.
- **bun: Zig → Rust rewrite** — cited as system-building over pure skill; possible in Zig but Rust reduces risk. Point: systems minimize risk and maximize value.
- **Cursor (sponsor)** — cloud-agent workflow, single-button setup, auto-recorded proof video (facts quarantined in Compaction notes).

## Named entities
- **Fable** — Anthropic's newest model, "re-released"; good at inferring and making good assumptions from underspecified prompts; used by the narrator via the Claude Desktop app.
- **Anthropic** — maker of Fable.
- **GPT 5.6** — new generation of models, now public ("the government has allowed that").
- **GPT 5.5** — the faster model the narrator still uses for most of his work / smaller-scoped tasks.
- **Jonathan Blow** — cited as the rare developer who implements his own game engine (goes all the way down the stack).
- **bun / the bun rewrite blog** — runtime with documented issues; its Zig→Rust rewrite is used as a system-building example.
- **React** — example framework carrying established trust (many maintainers, high stakes).
- **Zig** — language bun rewrote *from*.
- **Rust** — language bun rewrote *to*.
- **Claude Desktop app** — client the narrator uses to run multiple Fable chats.
- **Cursor** — video sponsor; cloud coding agents. `neatcode.fyi/cursor`.
- **neatcode.fyi** — sponsor link / channel-associated domain.
- **MacBook / Windows / iOS** — narrator records on Windows, develops on MacBook, syncs to phone (Cursor iOS app).
