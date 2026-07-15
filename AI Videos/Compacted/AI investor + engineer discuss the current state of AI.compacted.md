# The Current State of AI: Coding Wars, Infra, Open Models & World Models (Unsupervised Learning × Latent Space)

## Metadata
- **Source:** Unsupervised Learning podcast (Jacob Efron, investor at Redpoint) × Latent Space crossover episode, featuring Swix (Shawn Wang, Latent Space / AI Engineer conferences; joined Cognition)
- **Participants/speakers:** **Jacob Efron** (host, Redpoint investor) and **Swix** (guest). NOTE: the transcript's diarization labels are corrupted — names "Aaron Powell," "Aaron Ross Powell," "Aaron Ross," "Trevor Burrus," and "Trevor Burrus, Jr." are contamination bled in from an unrelated (Cato Institute) podcast and are NOT speakers here. Every turn is attributed by content to Jacob or Swix and tagged `[flag: attribution inferred]` where the bogus label made it ambiguous.
- **Original format:** podcast transcript (already cleaned of timestamps/sponsor reads)
- **Content type:** commentary / wide-ranging AI-ecosystem discussion
- **Key topics:** AI coding wars (Anthropic/OpenAI/Cursor/Cognition), infra stability & harness engineering, vertical vs horizontal AI startups, training your own models & DIY RL, custom inference chips, selling to agents as buyers (AX/GEO/AEO), consumer-AI stickiness, model parameter scaling, open-model market share, "dark factories" (zero-human-review coding), RL multi-turn/synthetic rubrics, world models & spatial intelligence
- **Named entities:** Jacob Efron, Swix (Shawn Wang), Redpoint, Latent Space, Unsupervised Learning, AI Engineer (AIE) / AIE Europe, OpenClaw, Harrison Chase, LangChain, LangGraph, "deep agents," Bret Taylor, Sierra, Maxime Strum, Legora, Cognition, Cursor, Composer 2, SWE-1.6, Thinking Machines (Tinker), Prime Intellect, Cerebras, "Talas," MatX, NVIDIA, Malte Ubl (Vercel CTO), Vercel, Matt Biilmann, Netlify, Supabase, Resend, Claude, Anthropic, Claude Code, OpenAI, Codex, Gemini, Ryan Lopopolo (OpenAI), xAI, Microsoft, GitHub, Copilot, MSL (Meta Superintelligence Labs), Alex Wang, Z.ai, GLM (GLM 5.1), Mike Krieger, Geoffrey Hinton, "Mythos," CoreWeave, Langfuse, ClickHouse, Salesforce, Convex, MongoDB, Postgres, Firebase, Braintrust, Ankur Goyal, Fireworks, Together, Dr. GRPO, Fei-Fei Li, "Moon Lake," General Intuition, Good Will Hunting (Matt Damon, Robin Williams), Brett Taylor/Sierra, GPT-OSS
- **Concepts/frameworks introduced:** "agent lab playbook," reversal of the bitter lesson (bootstrap on big models → distill to small), vertical vs horizontal AI startups, agent experience (AX) = developer experience (DX), AEO / GEO, "capability exploration phase" vs efficiency phase, "token maxing," "living at the edge," "breaking containment" (coding agents → everything else), "software eats the world" syllogism, LM psychosis / cloud-pilled, dark factories (zero human code → zero human review), synthetic rubrics / long-trajectory multi-turn RL, world models / spatial intelligence

## Contents
- **Setup** — the annual crossover episode.
- **Biggest topics right now** — OpenClaw, harness & context engineering, evergreen infra.
- **Infra stability** — Harrison Chase's "stability" tweet; skills as the minimal harness format.
- **Vertical vs horizontal startups** — sticky end customers, picky developers, sandboxes.
- **Train your own models / DIY RL** — agent lab playbook, distillation, reversal of the bitter lesson.
- **Custom chips & open models** — Cerebras/Talas/MatX, tokens-per-second, the 10x unlock.
- **Selling to agents** — Vercel's 60% bot traffic, AX = DX, AEO/GEO, memory & personalization.
- **Compounding advantages / GEO** — Supabase, Resend's 70% default, semantic association.
- **State of the AI coding wars** — ARR numbers, capability-exploration phase, token maxing.
- **Living at the edge** — Ryan Lopopolo's billion tokens/day; exploiting subsidies.
- **Market end state** — status quo of two big players; Microsoft, MSL, Chinese labs.
- **Space left for app companies** — finance vs healthcare, agent-lab last mile.
- **Valuations** — xAI at $1.2T; the widening bands of outcomes.
- **Consumer AI stickiness** — ChatGPT plateau; Claude Code first-mover lock-in.
- **The next product experience** — consumer agent computer-use; breaking containment.
- **Vibes reversion & neolabs** — no neolab broke through; NVIDIA's neo-clouds vs neo-labs.
- **Foundation models eating startups** — small vs mid-size; SaaS-vs-AI; AI-native system of record.
- **Biosafety vs security** — Mike Krieger dinner; "Mythos"; the private-model paradox.
- **Model parameter scaling** — >10T params; Gemini's unreleased Ultra; context length as slowest scaler.
- **Changed my mind #1: open models** — from 5%-and-falling to rising; top 20% vs bottom 80%.
- **Changed my mind #2: coding & dark factories** — zero human code → zero human review.
- **Is RL post-training worth it** — throw out results, keep the data; Dr. GRPO, synthetic rubrics.
- **Next frontiers** — memory, world models, spatial intelligence; the Good Will Hunting analogy.
- **Outro.**

---

## Setup `[topic: crossover episode]` `[entity: Unsupervised Learning, Latent Space, Swix]`
Jacob (intro narration): "We had a fun episode and what's really become an annual tradition, a crossover episode with our friends at Latent Space. Swix and I sat down and we talked about everything happening in the AI ecosystem today, what we thought of the various changes at the model layer, what's happening in the infra world, the coding wars, and a bunch of other things. It's a ton of fun to do this with someone I really respect and another great podcaster in the game."

Jacob frames Swix as being "at the epicenter of this AI engineering movement and community," running events, conferences, and talks, with "a great pulse on the zeitgeist." Opening question: what are the biggest topics people are thinking about right now?

## Biggest topics right now `[topic: AI-ecosystem zeitgeist]` `[entity: AIE Europe, OpenClaw]`
Swix: just back from London, where they ran **AIE Europe** — now running "roughly one per quarter." Jacob notes the pace; Swix: "we're trying to match AI speed." Swix curates the tracks personally — "you can see what I think when you see the track lists and the speakers I invite." Top-of-mind topics, in order:
- **OpenClaw** — "the story of the last four or five months."
- Just below that, **harness engineering** and **context engineering** — "two related topics in agents and RAG."
- A long tail of evergreen stuff: **Evals, observability, GPUs, and LLM infra in general.**
- Other updates on **multimodality** and **generative media**.

Swix: "the first three that I mentioned are top of mind."

## Infra stability — Harrison Chase's tweet `[topic: infra stability]` `[entity: Harrison Chase, LangChain, LangGraph]`
Jacob: harnesses are "so interesting." He cites a recent tweet from **Harrison Chase** (LangChain CEO): "it finally feels like we have stability around the infrastructure for AI." Jacob's read on what Harrison implied: over the past two–three years, being a company at the epicenter of AI infrastructure "was a bit like playing whack-a-mole" — "you were constantly moving around with however the building patterns were evolving." Swix agrees: Harrison "has basically had to reinvent the company every year since he started LangChain" — "it was LangChain, LangGraph, and now deep agents" — and calls him "one of the most nimble, adept, sharp people about this." Now, Jacob notes, Harrison says it's "finally stability."

Swix's take on the "stability" claim: `[topic: skills as minimal harness format]` `[entity: skills]`
- "It's very expensive to say 'this time is different' sometimes. But when you're just writing code, it's actually okay to just try to make a call." And it "may not even matter if this call is right or not... you can be right on the thesis, but if you don't figure out how to monetize the thesis, then who cares if you said something first?"
- Justification for stability: "we went through a lot of different ways of packaging integrations up with agents, and it feels like we've landed at **skills**, which is the minimal viable format — just a markdown file with some scripts attached to it. I don't see how it can be more simple than that."
- Where more change may come: "the real-time elements, or subagents, or memory, or any of those agent disciplines... in agent engineering."
- The consensus thesis: "agents are LLMs with tools in a loop with a file system, [where] they can do retrieval with skills and all these standard tooling that now seems to be relatively consensus."
- Warning against ego on the thesis: "there's no point trying to stake your reputation on this thesis that we're there, because if it changes again, just change with it. It's fine."

## Vertical vs horizontal AI startups `[topic: vertical vs horizontal startups]` `[entity: Sierra, Bret Taylor, Legora, Maxime Strum]`
Jacob: this reinvention is "much more challenging for infrastructure companies" than for application companies. On the application side he cites **Bret Taylor from Sierra** and **Maxime Strum from Legora [correction: transcribed "Lagora"]**: "we build what's ahead of the models and we're willing to throw everything out every three months as the models get better." But app companies "at least have an end customer that's decently sticky... they'll give you a shot at building these things." The harder position: the infra layer, where "developers are definitely a pickier audience than an accounting firm or a bank," so constant reinvention is harder.

Swix: `[flag: attribution inferred]` (labeled "Aaron Powell") "when they churn, it's very complete. They'll leave to the hot new thing because there's no defensibility. Even if you are a database, people can migrate workloads off databases — it's a known thing." He frames it as **the vertical-versus-horizontal debate in AI startups.**
- On verticals: "when you're **Legora**, when you're a bridge, you are the outsource AI team. Your job is to apply whatever state-of-the-art AI methods" — a "translation layer between model capabilities and your own customers... to the end customers." "If they didn't have you, they would have to hire in-house, and they're not gonna hire in-house. So they have you." That's "very robust to whatever trends and discoveries people make in the engineering layer."
- On useful horizontal companies: they're "the reinventions of classic cloud in the AI era, and the primary one being **sandboxes**." Swix: "which is another form of compute, guys. Let's not get too excited about it." But "the workloads are enormous." `[example: sandboxes as horizontal AI infra]`

## Train your own models / DIY RL `[topic: agent lab playbook, own-model training]` `[entity: Cognition, Cursor, Composer 2, SWE-1.6, Thinking Machines, Prime Intellect]`
Jacob asks whether companies should have their own AI teams, train their own models, do RL in-house on their data — takes that "one has to evolve every three months."

Swix: "old [correction: "own"] models have gone up. I'm involved in **Cognition**, and also **Cursor** is doing a lot of own-model training." This is part of the **agent lab playbook**: "you start off with the state-of-the-art models from the big labs and you specialize for your domain. But once you have enough workload and enough high-quality data from your users, then you can train your own models and save a lot on cost and latency." Plus "a marketing bonus of calling it some fancy name and putting out some research."

Jacob (labeled "Aaron Powell") `[flag: attribution inferred]`: "From my seat, I can't tell how much of it is actual value to the end user and how much is that marketing bonus." Swix: "I think it's both. There actually is real value." Evidence:
- "Even when it's not subsidized, people do choose it as one of the top four or five" — this is true of **both Composer 2 and SWE-1.6 [correction: transcribed "Sweet 1.6"]**. "In a fair market, in a free market, in a model switcher, people do choose it. And it's not subsidized. So it's as good as it gets."
- "Domain-specific models, for example for search — which both companies have — absolutely make a ton of sense. Everyone says you should always do this."
- Infrastructure for this is getting easier "with **Thinking Machines' Tinker** thing, as well as **Prime Intellect's** lab stuff."

Jacob frames it as **"reversal of the bitter lesson"**: "you first bootstrap on the large, general-purpose models to get big. And as you get very well-defined workloads that are high quantity but not high variance, you distill down to a smaller model and run that on your own."

Jacob's uncertainty — the **DIY RL use case** (labeled "Aaron Powell") `[flag: attribution inferred]`: "What I'm less clear on is the DIY RL use case, which is mostly around improved quality." He recalls that "two, three years ago, this whole class of companies that were pre-training and claiming better outcomes in their domains got kind of cooked as each model iteration improved," and wonders "whether a similar story plays out in the RL space" — focused on pure outcomes/quality, "not the cost side, which clearly your own models for cost at scale makes a ton of sense."

Swix: "two sides of the same coin. You basically always want to hold quality constant or trade off a little bit of quality for a drastic decrease in cost, and that's true for everyone."

## Custom chips & open models `[topic: custom inference chips]` `[entity: Cerebras, Talas, MatX, NVIDIA, Cognition, OpenAI]`
Swix: "One element very much in favor of open models is **custom chips** — this would be **Cerebras [correction: transcribed "Cerebrus"]**, but also **Talas** `[flag: attribution inferred]` (spoken form kept; specific chip vendor not disambiguated), and a huge range of stuff in between." "This has been a huge story this past year: everything non-NVIDIA is getting bid up, including freaking **MatX** — which I'm working for, which is very rewarding for me." Because "the number of alternative hardware is increasing and the inference you can get is insanely high — we're talking **thousands of tokens per second instead of less than 100**. So the trade-off for quality doesn't hold as much anymore because the speed is so high."

Jacob: has he seen companies go all-in on alternative chips? Swix: "**Cognition** has, on **Cerebras**. And so has **OpenAI**. Beyond that, no, I don't think so." Why it matters (Swix's shift from skeptic): `[topic: the 10x unlock]`
- Old skeptic view: "so what if I get my inference sped up from 100 to 200 tokens per second? It's only 2x faster. Not that big a deal."
- Now: "**every 10x unlocks a different usage pattern.** We have proof in Talas and some of the others that you can drastically improve inference speed, and what happens from there, I don't even really know. It's so hard to predict when entire applications just appear at once."
- "It also isn't that expensive. The investment cycle is gonna be multi-year, and I'd caution people not to dismiss it too quickly."

## Selling to agents as the buyer `[topic: agent experience / selling to agents]` `[entity: Vercel, Malte Ubl, Netlify, Matt Biilmann]`
Jacob: increasingly the cutting-edge infra companies are "building for agents as the buyers or users of their product." What do you do differently selling into agents — "are they just the ultimate rational developers?"

Swix: "No, absolutely not. They are easily prompt-injected and very tuned toward compounding existing winners. Congrats if you won the lottery for getting into the training data before 2023, because now you're installed there for the foreseeable future." Key stat: `[example: Vercel bot traffic]`
> One stat that **Vercel CTO Malte Ubl [correction: transcribed "multa Ubal"]** dropped at my conference: **60% of traffic to Vercel's admin app architecture** (for configuring Vercel applications) **is bots — not human.** "So your primary customer is agents now — mostly coding agents, mostly people using a CLI or MCP."

Guidance:
- "If it doesn't exist as an API that agents can use, it doesn't exist." Making everything an API is "good hygiene anyway, but now it's an extra push on product people to not only work on the UI — you should probably work on the CLI stuff."
- **Agent experience (AX)** — "the term **Matt Biilmann [correction: transcribed "Matt Bilman"] at Netlify** is trying to coin — is the same thing you should have been doing for developer experience (DX): good docs, a consistent, mostly-stateless API, discoverability / progressive disclosure / search."
- On **AEO** (gaming the chatbots): "Do I believe in extending beyond that into something like AEO? Not necessarily — but there's gonna be huge advantages for people who figure out the short-term wins, and short-term wins can compound."

## Compounding advantages & GEO `[topic: GEO / model-default recommendations]` `[entity: Supabase, Resend, Claude]`
Jacob: do these compounding advantages to the pre-training-data-cutoff incumbent persist three–four years out? Swix: "Could be, except that in three, four years we'll probably have much better **memory and personalization**. So then general AEO or GEO doesn't matter as much. Whatever memory/personalization system we end up with will determine what you choose much more than the current case, which is just **frequency of mentions** — so you just spam quantity."

The disruptor exercise: `[example: Supabase vs Resend GEO]`
- "If you start a new disruptor now, there's a big incumbent everyone knows — like **Supabase [correction: transcribed "superbase"]**, the Postgres database incumbent. If you want to start a new Supabase, how would you compete? I don't have the answer."
- **Resend [correction: transcribed "resends"]** — "relatively new, I think 2023" — is the counter-example: "there was a recent survey where people checked what **Claude** recommends by default if you don't prompt it — just 'give me an email provider' — and it says **Resend in like 70% of cases**. The fact that you can get in there with such a relatively short existence is encouraging."
- "You want to get in that very short mentions list, because it's not gonna be 20 of them, it's gonna be like three."

Jacob: "probably more consolidation than ever — a winner-take-most market — than the physics of go-to-market in the past enabled."

Swix, other GEO tactic: **semantic association.** "You want to do the combo articles where you're like 'use my thing with Vercel with blah blah blah,' and that all gets picked up in the corpus." He hedges honestly: "I feel I'm behind. AI is just everyone constantly feeling like they're behind." Jacob: "I want to meet the person that doesn't feel behind." Swix restates his stance: "everything you should do for agents (AX) is something you should have done for humans anyway... it's hard to articulate what new thing apart from more spam you should be doing." He expects "more turns at this — the **personalization turn** that is coming will be big... because we feel kind of tapped out on the memory side of things."

## State of the AI coding wars `[topic: AI coding wars]` `[entity: OpenAI, Anthropic, Claude Code, Cursor, Codex]`
Jacob: coding is "the mother of all markets," a preview of what's to come elsewhere — "agents are most advanced in coding," and the foundation-model-vs-application-company competition "mirrors what we may see in other spaces." He asks Swix to lay out the state of the coding wars.

Swix — the numbers (`[example: coding-wars ARR]`):
- "Both OpenAI and Anthropic have made it their **P-zeros [correction: transcribed "P serials"]** to compete in coding."
- "**Anthropic is at like $2.5 billion in ARR just from Claude Code.** The way they recognize ARR is up for debate."
- "**OpenAI** — I don't think a public number is known, but let's call it **$2 billion** as well."
- "**Cursor** is rumored to be **$2 billion**." "Those are the public numbers that are known — huge markets created in the past one year."
- "**Claude Code just recently celebrated its one-year anniversary.**"

On the "empty space" argument (`[topic: momentum vs mean reversion]`):
- Some people show "the relative penetration of Claude use cases — coding is **50%**, then legal, health, etc." A popular tweet said: "look at the empty space in all these other use cases — if you're a new founder, bet on the other stuff, on a catch-up theory."
- Swix's pushback = "the same pushback I had on Apple versus Google: why is this time different? If it went from **10 to 50% in the past year**, why can't it keep going? Getting that wrong is very painful — you could have done the **momentum bet instead of the mean-reversion bet.**"

On the current phase (`[topic: capability exploration vs efficiency]` `[topic: token maxing]`):
- "People are very much into psychosis. They are getting rewarded for spending more rather than spending less. We're not in that phase of efficiency — we're in a phase of **capability exploration**. So people who are more crazy, more creative, get rewarded comparatively."
- Jacob on **token maxing**: "behind these token-maxing leaderboards is the first phase of the workforce transition — you just gotta show your employer 'hey, I use these tools, here's my number of tokens / cost,' and that's it. They don't care about the quality right now." "It may be distasteful to someone who cares about the craft, but directionally everyone just wants you to go up regardless. It's not very discerning — probably very sloppy — but net fine, because we're still probably underusing AI in general."

## Living at the edge `[topic: compute budget / capability discovery]` `[entity: Ryan Lopopolo, OpenAI]` `[example: billion tokens a day]`
Swix: "We had on the podcast **Ryan Lopopolo from OpenAI, who spends a billion tokens a day.** For those counting at home, that's something like **$10,000 worth a day of API tokens if they did market rates.** Most of us can't afford that. And probably a lot of what he does is slop. But if there were a new capability, he would discover it first before you — because he was trying and you were not. You only do things that work — well, good for you, but the people who discover the next hot thing are **living at the edge.** Increasingly, living at the edge is just having the compute budget to run these experiments."

Jacob: "similar to what living at the edge on the research side has always been — constrained by the amount of compute you had to run experiments. It feels similar on the builder / actualizing side now."

Exploiting subsidies (`[topic: subsidies / pricing]` `[entity: Anthropic, Codex, Gemini]`):
- "**Anthropic** is the high-price-premium player — restricting limits or restricting model releases is the name of the game."
- "**Codex** is like, 'come on in, guys, use our SDK, use our login, we don't care, we're gonna reset limits, whatever.'"
- "You want to exploit the subsidies where you can. **Codex is super subsidized right now. Gemini also very subsidized.** Make hay while that's going on."
- "It's not that bad to be a capabilities explorer on just the **$200-a-month plan from Claude Code or from OpenAI** — and my sense is people aren't even there yet."

## Market end state `[topic: coding-market structure]` `[entity: Microsoft, GitHub, Copilot, MSL, Alex Wang, Z.ai, GLM]`
Jacob: does the coding market end up with room for lots of players, and is that applicable to other markets? Swix:
- "**Status quo is the most likely outcome:** two big players, and a small range of longer-tail people fitting use cases the two big players don't."
- "For the market structure to significantly change, there needs to be significant change in the economics, the brand-building, or the value propositions of the companies — and I haven't seen any in the last six months that materially changed the stories."
- What "something else happens" means: "**Microsoft** wakes up and goes 'guys, we have **GitHub**, we'll do something much bigger here than just **Copilot**' — that would be a big change."
- "**MSL** [Meta Superintelligence Labs] has put out a model now, and I was at a breakfast with **Alex Wang** where they said 'we really want to go after the coding use case.' They haven't done anything yet, but don't underestimate them."
- "Similarly for the Chinese labs — **Z.ai [transcribed "ZAI"]** is doing stuff, **GLM** is the same thing. Everyone's trying to get a piece of that pie."
- "The status quo has been pretty stable for the past almost a year."

## Space left for application companies `[topic: model-lab vs app-company boundary]` `[entity: OpenAI super app, Cognition, Cursor]`
Jacob: is the room for application companies more on the enterprise side — what service area do the model companies leave? Swix ("very much evolving"):
- "OpenAI did not have this level of attention on coding a year ago, so we don't have much history."
- "The big push at OpenAI now is **the super app.** Is that consumer? A product-portfolio-rationalization thing? How much will that take attention away from coding at the time they actually want to put more into coding? Very unclear."
- At both big labs — "**OpenAI [transcribed "OVI"]** and **Anthropic** and **DeepMind [transcribed "D minus"]** and **xAI [transcribed "XAIS"]**" `[flag: attribution inferred]` (garbled lab names resolved) — "they are trying the other time-expansion areas: **Claude Code for finance**, **Claude Cowork**, all those things. Whereas **Cursor** and **Cognition** are comparatively just focused on coding. So they leave space."
- Next verticals the labs are clearly going after: "I'd mark out **finance and healthcare.** Healthcare seems more thorny — there have been some announcements, but I'd respect the finance work a lot more because the path to money is a lot clearer."

Jacob: implementing these tools in enterprises requires a lot "versus just giving model access out of the box." Swix: "the **agent lab** thing is 'we'll do the last mile for you,' whereas the **model labs** tend to trust the model and be minimalist. Both work — I don't think one beats the other for every use case. All I know is the large enterprises do want a dedicated partner that isn't just the model labs."

Jacob (labeled "Aaron Ross Powell") `[flag: attribution inferred]`: "We've been in this phase of pure capability exploration, and nothing has been better for the large labs — they're always at the frontier of capability exploration, so they have a good relationship with these enterprises. But over time, the incentive structure of these labs is always maximal token consumption for the end customers they work with. And so few companies have actually gotten to massive scale — maybe coding again is the most interesting, the first space that's really completely gone."

## Valuations `[topic: late-stage valuations / outcome bands]` `[entity: xAI, Anthropic, OpenAI]`
Swix: "The sheer lift-off of both Anthropic and OpenAI — they have independent valuations. And throw in **xAI**: it's now IPO-ing at **$1.2 trillion. That number is just mind-boggling.** In normal investing there's a kind of ceiling market cap you reach and you're like 'all right, it's gonna be chiller now.' These guys are not slowing down."

Jacob on the dynamics of late-stage companies (`[topic: outcome variance]`):
- "In the past, late-stage growth investors were incredible at valuing a company — it's in some understood band of an outcome, sure with variance, and maybe over time you get surprised to the upside."
- "Whereas any later-stage company now — even the labs themselves — the bands of what that company might be worth right now, even in a year or two, are so massive because of how fast the ecosystem changes that **every three months could be an existential-level event, to the upside or the downside.**"
- Example — **Anthropic**: "for a while it was unclear if they'd have access to enough capital to stay in the race. Then coding hit at the exact right time, they had the perfect model for it, they executed brilliantly — now they're one of the most valuable companies in the world."
- On **OpenAI** (labeled "Aaron Powell") `[flag: attribution inferred]`: "I have zero sympathy for OpenAI because they're crushing it and they're all rich. This is a high-class champagne problem — to have to be number two at coding or whatever. Who cares? You're doing great."

## Consumer-AI stickiness `[topic: consumer AI stickiness / plateau]` `[entity: ChatGPT, Claude, Gemini, Codex, Claude Code]`
Jacob: "a lot of people I talk to think **Codex** is just as good, if not better than **Claude Code**." He contrasts with consumer AI: "**Claude**, **Gemini** — great products; not abundantly clear **ChatGPT** is any better, but people stick with ChatGPT. It's the first thing to introduce them." Swix `[flag: attribution inferred]` (labeled "Trevor Burrus, Jr."): "They stay, but **they're not growing anymore.**"

Jacob's diagnosis: "That's more of a product problem — it's not like they've lost share to someone else. The overall problem with consumer AI is much more: how do you take this tool, which for knowledge workers like us is an incredible magic tool, but it's not necessarily a daily-active-use tool for a lot of people around the world? **It's a category-wide problem.** In coding the entire space has gone parabolic; **consumer AI as a category is not going parabolic.** The larger problem is the category has hit a plateau — people haven't figured out how to bring tons more users on board or increase frequency."

Jacob draws the comparison to coding: "**Claude Code was the first product to introduce people to this magical experience.** By all accounts **Codex** is pretty damn close, if not better. You'd have thought that first-mover surface area would not be super sticky, and it turns out **the first lab to introduce you to an experience really does keep a lot of the focus.**" Swix (labeled "Aaron Powell") `[flag: attribution inferred]`: "Maybe it's still early days — **ChatGPT is three-plus years old and Claude Code only just turned a year.** So give it time. Definitely a lot of people have switched to Codex; maybe that keeps going, it's really hard to tell. Because we're in this high-volatility, high-temperature phase, **the loyalty and stickiness to first movers and category creators is not as high as it might be in some other areas in our careers.**"

Jacob's own surprise (with a self-correction dialogue): "I always worried the consumer business of these companies would be quite sticky, and the enterprise API business was actually your least loyal buyers — they'd move." Swix: "But it worked out that it wasn't the enterprise **API**, it was enterprise **product.** That was the secret. The amount of lock-in or default behavior in that space is more than I'd have imagined with two products that by all accounts are pretty damn similar."

Swix on Codex specifics `[topic: Codex vs Claude Code]`: "Codex is still in catch-up, in terms of personal experience. The only things I like out of Codex are **Spark**, and the **skills integration is a little bit better**, and the **speed is a bit better — maybe because it's written in Rust.** Very minor things — almost like telling yourself rather than objectively assessing between the two." He flags the missing question: "**why is this so concentrated in only two names?** Where is the **Gemini** presence, where's the **xAI** presence? They are trying, they just haven't made much progress yet."

## The next product experience `[topic: next magical product experience]` `[entity: OpenClaw]`
Jacob: the Claude Code moment "makes you a little more bullish on someone else catching up — if you're first to introduce some magical net-new product experience, that might be stickier than one might have imagined." He then asks Swix what that new experience might be, calling his own inability to answer "a failure of imagination... people always say 'the thing that will save us is being first to the next new thing.' What is it?"

Swix: "I don't know. Something around **consumer agent computer-use, like hybrid.** We're scratching the surface on the consumer side. My current theory is that **OpenClaw is a vision of things to come.** Good that OpenAI has the association with OpenClaw, but by no means do they have the rights to win it."

The core thesis (`[script: breaking-containment syllogism]`):
> "The same way that **2025 was the year of coding agents, 2026 is coding agents breaking containment to do everything else.** Coding agents continue to win, but because they generate software, and software eats the world. So it's the transitive property: **software eats the world, coding agents eat software, therefore coding agents eat the world.**"

Jacob: "Breaking containment — always an easier phrase in the consumer context than the enterprise one." He's seen "really cool experiments in people's personal lives." He then offers a vibes counter-argument (`[topic: vibes reversion]`): "People love narratives that everything has completely shifted. OpenAI organizationally — volatility aside — is great products, great team, great models. But everyone else in the world is incentivized for there to be two, three more great model companies. The natural forces of the world revolt when any one company is too much the star of the show — so many people in the ecosystem are incentivized for that not to happen. I'd be shocked if we don't have a **reversion of vibes over the next six, twelve months** — not completely the other way, but at least a bit more equal."

## Vibes reversion & neolabs `[topic: neolabs / neo-clouds]` `[entity: NVIDIA, CoreWeave]`
Swix: "Different stages. When you talk about the world wanting more model companies, I think about the **neolabs.** And — is it fair to say none of them have really broken through in the past year?" Jacob: "Totally fair." Swix: "Which is rough. How are we gonna grow that diversity in choice?"

On **NVIDIA** (`[topic: NVIDIA incentives]`):
- Jacob: "NVIDIA is very incentivized to make sure there's a broader platform of other model providers."
- Swix: "People say this, but I don't think they try that hard. **NVIDIA tries harder to build neo-clouds than neo-labs.**"
- Jacob: "They try pretty damn hard to build neo-clouds." Swix: "The **CoreWeave [transcribed "core weaves"]** of the world — much happier place than any neolab built on top of them."
- Jacob: "One might argue it's easier to enable a neo-cloud to be successful than a neolab — **you can't will a neolab into existence the same way**, but NVIDIA has more direct control over neo-clouds."

## Foundation models eating startups `[topic: foundation models eating startup categories]` `[entity: Langfuse, ClickHouse, Salesforce, Convex]`
Jacob: "the foundation models announce a product and every stock goes down 15%. Do you worry about them eating into a bunch of these startup categories?"

Swix: "Not really." Two points of view — being an investor vs. wanting to start something:
- **Very small startups:** "the downside is so minimal — the worst you do is get acqui-hired into one of these labs anyway. The market for people who just do things and try to execute competently, even if it doesn't work out commercially — that's your job interview to go into one of these things. So I don't feel that from a very small startup's perspective."
- **Mid-sized startups: "yes."** "There's been a lot of dead LLM-infra consolidation — the **Langfuse [transcribed "lang fuses"]** of the world getting absorbed into **ClickHouse.** People have maybe worked out the domain-specific playbook, and that's okay."
- **Most worried about traditional SaaS — low-NPS SaaS.** "This is the whole **AI-versus-SaaS debate.**"

The SaaS-vs-AI debate, "on a very visceral level" (`[example: Swix's own SaaS build decision]`):
- The skeptic side: "**you vibe coders don't appreciate the amount of work that goes into a CRM. You think you can rip out Salesforce? So did the 30 entrepreneurs before you.** You classically underestimate the things you don't deeply know, and its target audience is not you."
- The other side: "we have never been able to build and customize software so easily. **You're not gonna use 90% of the things in Salesforce.**"
- Swix's own case: "We have the main SaaS we use for **event management and sponsor management** — we pay **$200k a year** for that. Not huge, but chunky for my scale. I could probably spend **$2,000** and build a custom version. The trick has been dealing with the rest of my team and getting them on board — I'm the most [cloud-pilled] person on my team, but I can't make that decision myself." `[correction: "ethical" transcribed; context implies "cloud-pilled / AI-forward"]` `[flag: attribution inferred]`

On team dynamics / **LM psychosis** (`[topic: LM psychosis / team rifts]`):
- Swix's advice to CEOs/team leaders: "you can be super cloud-pilled, super LLM-psychosis, but you have to **bring your team with you.** The widening disparity in LM psychosis in companies is causing real rifts."
- Perspective 1: "the less-AI-native people are not getting with the picture — they're actually behind, not waking up to the fact that everything you think is necessary is not actually that necessary. It'd be better if you just held your nose, went in, and came out the other side only talking to agents in natural language — your life would be better, and you're just closed-minded."
- Perspective 2: "**oh, you vibe coder, you did this in a weekend and got the 80% solution, and now the rest of your employees have to pick up the rest of your shit.** You thought you were so hot and amazing at it, but you didn't figure it out — LLMs are still useless at this, blah blah blah."
- Swix: "There's this huge debate in every company right now. I have a small microcosm — it's making me hesitate to pull the trigger, but I will at some point. Maybe I put it off for one year, but not five. **SaaS is definitely getting squeezed.**"

On an **AI-native system of record** (`[topic: AI-native system of record]` `[entity: Convex, MongoDB, Postgres, Firebase]`):
- "There's an opportunity for a more AI-native system of record that is not just **Postgres** or **MongoDB** (although both are very good) — maybe a **Convex**; people bring up Convex a lot."
- "The quote-unquote **Firebase of AI apps** isn't really a thing yet, beyond what we have — which is fine. We could probably start in a more rapid-iteration cycle first before scaling up to a Postgres or MongoDB, which are more old tech."

## Biosafety vs security `[topic: AI safety — biosafety vs security]` `[entity: Mike Krieger, Anthropic, Geoffrey Hinton, "Mythos"]` `[example: Mike Krieger dinner]`
Swix: "I was at a dinner with **Mike Krieger, the CPO of Anthropic.** We went around the room: what are people most worried about? For me — instead of security — I brought up **biosafety.** I said it was cliché and classic, and the rest of the table were like, 'what do you mean someone sitting at home can manufacture a virus that wipes out half of humanity?' — **Geoffrey Hinton [correction: transcribed "Jeffrey Hinton"]**, this is why you should be scared. I said, yeah, the reader/risk reports, this is the thing. And Mike was just sitting there — knowing he was sitting on **Mythos** — going, 'actually it's security.'"

On Anthropic's marketing and the private-model paradox (`[topic: Anthropic marketing / private-model paradox]`):
- "Part of it is very good marketing — like too good. I would actually advise Anthropic to tune down the marketing, because it's just a very good model and you don't have to make so many marketing claims around it."
- "At the same time, **it is not really a private model if you give it to 40 companies, each of whom have 10,000 employees.** It's not private — there's bad actors in there. Hopefully not as bad as releasing it widely."

Jacob: "This might be the first model release that looks like the rest of them from now on. There's an overall **product strategy for Anthropic — bundle, restrict access, bundle product with model** — whereas **OpenAI** has been more philosophically aligned on 'we will just enable access everywhere and we don't know what will come out of it.'" He adds the cynical take: "this current moment ties to **the amount of compute both companies have.**" Swix: "I think that's true."

## Model parameter scaling `[topic: parameter scaling / model sizes]` `[entity: Gemini, Google]`
Swix: "The scale and the dawn of larger-than-**10-trillion-parameter** models is very interesting. I think it's a temporary phenomenon, because we have much larger compute clusters coming online for everyone over the next three-to-five years — this is already written in the cards. Will we have rationing of models **above 10 trillion** in two years? I don't think so — everyone will just have rationing of the next phase."

The Gemini/Ultra distillation example (`[example: Gemini's unreleased Ultra]`):
> "My classic example — just me theorizing, nothing confirmed by Google: when **Google announced Gemini, they announced three sizes — Flash, Pro, Ultra. They never released Ultra.** They only have Pro and Flash. My theory is they have Ultra sitting in the basement and they just distill from it for Flash and Pro. I think that's as it should be for any lab — because those [Flash/Pro] are the models people actually want to use, and it's just cost per [token]. It's not the [quality]; it's just the cost."

On the size ceiling (`[topic: parameter ceiling theories]`):
- "For a while I was considering the theory that **models capped out at two trillion.** That's proving to be wrong. And if I'm wrong, how wrong am I — **do we do 200 trillion? Do we do two quadrillion?** I don't think we have a straight answer."
- "It's interesting we're continuing to scale param count when everyone assumes we're not going to get the next thousand-or-one-million-X from this paradigm. So others — 'the [labs] of the world' — are working on other model-architecture improvements. **We need a different scaling law.** People already feel we're tapped out on this."
- "The end state of this is we turn most of the world into data centers, and I don't know if we want that." Jacob: "If the returns of intelligence are there, maybe not so bad."

On context length (`[topic: context length as slowest scaler]` `[entity: Gemini]`):
> "My classic quote is that **context length is the slowest scaling factor in LLMs.** We took maybe **three years to go from ~4,000 context length to a million**, and that's about it. **Gemini has had a million-token context length for two years now — and no one's using it.** Memory is probably gonna be the biggest limiting constraint on all these things."

## Changed my mind #1: open models `[topic: open-model market share]` `[entity: Braintrust, Ankur Goyal, GPT-OSS, GLM 5.1, "Mythos," Fireworks, Together]`
Jacob asks what Swix has changed his mind on over the past year. Swix: "I was bearish on open models last year." `[example: Braintrust open-source share]`
- "I'd done the podcast with **Ankur Goyal of Braintrust [correction: transcribed "Ankar Goyal of Brain Trust"]** — he has a good cross-section of all the top AI companies — and he said **market share of open source is 5% and going down.** I think that's changed. I think it's going up — even though the capability gap does seem to be increasing, depending on the time. It's really hard to tell."
- Why hard to tell: "capability gap increasing is on public benchmarks — say you're comparing **Mythos** versus **GPT-OSS** or **GLM 5.1.** Even if they were closing, you wouldn't believe they were closing that much, because it's very easy to game the benchmarks. All you know is there are somewhat-objective **OpenRouter** stats on what people choose in the free market, and people do choose some open models in significant volume — except a lot of them are heavily discounted, so you need to price-adjust."

The cohort argument (`[topic: top 20% vs bottom 80%]`):
- "The separation between what the **top-tier agent labs** are doing versus the **average startup / average GPT wrapper** is significant enough that you should not worry about the mean industry number. Cohort things into **the median, the bottom 80%, and the top 20%.** The top 20% acts very differently — and the top 20%, which is all I care about, is definitely going toward more open models."
- "The **Fireworks** and the **Together** are crushing — all the fine-tuners. Last time we even said fine-tuning is a service that doesn't work. Well, now it's gonna work — it's a derivative of the open-models market."

Jacob: "as the workload scales to where people care about cost and speed more — moving from pure use-case discovery of 'what can these models do' to 'we know what they can do at scale, now let's do them cheaper and faster.'"

## Changed my mind #2: coding & dark factories `[topic: dark factories / zero-human-review coding]` `[entity: Cognition, OpenAI, Simon Willison]`
Swix: "The other thing I was wrong on was **coding** — which I've now come full 360 on." `[correction: "three sixty" — colloquial for a full reversal]` "People are not appreciating **dark factories** enough — a kind of a strong **[DHH?] `[flag: attribution inferred]` / Simon Willison** term." The levels of AI-coding "psychosis":
1. **Zero human-written code** — "I encountered this first in **Cognition five months ago.** Seems reasonable now; was less reasonable five months ago."
2. **Zero human review** — "the next frontier that sounds as crazy today as zero coding did in the past. You just check it in without even reviewing it. Very few people are doing that, but **OpenAI is exploring this.** It's definitely the only scalable way to do this — it means you flip the SDLC, or change large amounts of what you normally do: more testing, more automated verification. When you unlock that in your company, you'll produce much more quantity of software than you've ever had — so disposable, so cheap, that you can probably innovate in quality a lot as well. **Quantity helps you get to quality.**"

Jacob: "which people are uncomfortable with, because people associate more quantity with slop." Swix: "You still get rewarded for it, so fuck it, whatever. The people who do most well in 2026 are not the cynics who go 'that's just slop, I'm not gonna participate.' They're the ones who go: **this is happening with or without me — let's bend it the right way.**"

## Is RL post-training worth it `[topic: RL / post-training economics]` `[entity: Dr. GRPO]`
Jacob: "For so long I didn't think it made sense to do RL / post-training / pre-training for overall quality — you just get that for free in the models three-to-six months later. For latency and cost it always made sense. But I'm changing my tune: hearing app companies say 'we build stuff and throw it out three months later as the models improve' — well, capability improvement is just another version of that. Even if your RL/post-train won't give you a better model for years, if the **single best thing** you can do for that three-month period to improve your customers' outcomes is post-training that really improves the output, it still might have been worth doing — even if you throw it out three months later."

Swix: "I'm more open to it. **You throw out the results, but you don't throw out the raw data.** Then you just run it again. At $10 million maybe that's too much, but there's some level of cost where it's not even $10 million. There's some level of investment where it's the equivalent of just staffing four engineers to go build something for three months."

Swix's "droplets of info" for listeners (`[script: RL search terms]`):
> "Look into the **long trajectory**, the **synthetic rubrics** work people are doing — very important — including something called **Dr. GRPO.** I'll leave those key search terms. What it means is that **RL is going much more multi-turn than people think** — you can customize the models in way more specific dimensions than traditional SFT or the shallow RL done a year ago. So, **hundreds of turns.** That leads you down a path of complete domain specificity."

## Next frontiers `[topic: next AI frontiers — memory & world models]` `[entity: Fei-Fei Li, "Moon Lake," General Intuition]`
Jacob asks what unanswered questions Swix is paying close attention to over the next year. Swix's theses:
1. **Memory and personalization** (discussed earlier).
2. **World models** — "we've done a small series on this, with **Fei-Fei Li [correction: transcribed "Fay Feiley"]**, **Moon Lake** `[flag: attribution inferred]` (spoken form kept; entity not disambiguated), and **General Intuition.**"

On the world-models debate (`[topic: world models / spatial intelligence]`):
- "A lot of it manifests as 3D static worlds you inhabit for a bit and walk around — cool, but 'how does this help me with my B2B SaaS?' All the hype now is **robotics.** There's a correlation between world models and embodied vision/experiences, which leads to robotics."
- "But world models are very interesting in **improving intelligence itself from the next-token-prediction paradigm.** One of our top articles this year has been on **adversarial world models.**"
- Recommendation: "If you don't do anything else, read **Fei-Fei Li's essay on spatial intelligence** — on why LLMs don't have it. She may not have the solution yet, but she has the right problem statement, and everyone else is trying to solve that problem statement in their own way."
- "It does you no favor to equate world models to robotics or gaming. **What's at stake is a much more important conception of intelligence than just answering questions** — does the AI understand what a table is, what matter is, what physics is?"

The **Good Will Hunting** analogy (`[script: Good Will Hunting analogy]` `[example: intelligence without experience]`):
> "For movie fans, it's like **Good Will Hunting [correction: transcribed "Google Hunting"]**, where **Matt Damon** knows everything because he read it in a book, but he's never [experienced it] — the great scene with **Robin Williams.** I look at that scene and go: that's exactly the difference between a very intelligent LLM who knows everything but hasn't experienced anything."

Jacob: "That's an awesome note to end on. Have you used that before?" Swix: "One thing I've done with Latent Space is I moved to adding daily write-ups, and one of the times I was doing a daily write-up, I wrote [that analogy]." Jacob: "That's a great one. I love that."

## Outro `[topic: outro]` `[entity: Jacob Efron, Unsupervised Learning, Redpoint]`
Jacob: "I'm **Jacob Efron**, and this has been **Unsupervised Learning** — a podcast where I get to talk to the smartest people in AI and ask them tons of questions about what's happening with models and what it means for businesses in the world. It's a nights-and-weekends project in addition to my day job as **an investor at Redpoint.** Our ability to get these incredible guests really comes from folks subscribing and sharing it with friends."

---

## Examples & case studies
- **Sandboxes as horizontal AI infra** — the primary "reinvention of classic cloud in the AI era"; "another form of compute," but the workloads are enormous. Point: horizontal AI plays are mostly re-skinned cloud primitives.
- **Composer 2 & SWE-1.6** — chosen unsubsidized as top-4/5 models in a free-market model switcher → own-model training delivers real value, not just a marketing bonus.
- **Vercel bot traffic** — Malte Ubl: 60% of traffic to Vercel's admin/config app architecture is bots, not human → "your primary customer is agents now."
- **Resend's 70% Claude default** — a ~2023 company that Claude recommends by default in ~70% of "give me an email provider" prompts → GEO/mention-frequency is winnable even for young entrants; the list is ~3, not 20.
- **Coding-wars ARR** — Anthropic ~$2.5B ARR from Claude Code; OpenAI est. ~$2B; Cursor rumored ~$2B; Claude Code just hit its 1-year anniversary → huge markets created in one year.
- **Claude use-case distribution** — coding 50%, then legal/health/etc.; grew 10%→50% in a year → momentum bet vs mean-reversion bet.
- **Ryan Lopopolo (OpenAI), billion tokens/day** — ~$10,000/day at market rates, much of it slop, but he discovers new capabilities first → "living at the edge" = having the compute budget.
- **Swix's $200k/yr SaaS** — event/sponsor-management SaaS he could rebuild custom for ~$2,000; blocked mainly by team buy-in → SaaS-vs-AI on a visceral level; SaaS is getting squeezed.
- **Mike Krieger dinner / "Mythos"** — Swix raised biosafety; Krieger (sitting on the "Mythos" model) said "actually it's security"; a model given to 40 companies × 10,000 employees isn't private.
- **Gemini's unreleased Ultra** — Google announced Flash/Pro/Ultra, released only Flash/Pro; theory: Ultra sits "in the basement," used to distill the smaller two → "as it should be" for any lab.
- **Gemini's million-token context** — available for two years, "and no one's using it" → context length is the slowest-scaling factor; memory is the real constraint.
- **Braintrust open-source share** — Ankur Goyal: open-source market share "5% and going down" (last year) → Swix now thinks it's going up, driven by the top-20% cohort.
- **Zero human review at OpenAI** — OpenAI exploring checking code in without review ("dark factories") → the only scalable path; flip the SDLC toward testing/automated verification.
- **Good Will Hunting analogy** — Matt Damon knows everything from books but hasn't experienced anything (the Robin Williams scene) → the gap between a knowledgeable LLM and lived/spatial intelligence.

## Named entities
- **Jacob Efron** — host of Unsupervised Learning; investor at **Redpoint**; conducts and narrates the episode.
- **Swix (Shawn Wang)** — guest; runs **Latent Space** podcast and the **AI Engineer (AIE)** conferences (incl. AIE Europe); joined **Cognition**; works for/with **MatX**.
- **Redpoint** — VC firm; Jacob's employer.
- **Latent Space** — Swix's podcast/community; now publishing daily write-ups.
- **Unsupervised Learning** — Jacob's podcast (nights-and-weekends project).
- **AI Engineer / AIE / AIE Europe** — Swix's conference series, ~one per quarter.
- **OpenClaw** — "the story of the last four or five months"; a "vision of things to come" for consumer agents; OpenAI has an association with it but no right to win it.
- **Harrison Chase** — CEO of **LangChain**; tweeted that AI infrastructure "finally feels stable"; reinvented the company yearly (LangChain → LangGraph → deep agents).
- **LangChain / LangGraph / deep agents** — Harrison Chase's successive products.
- **Bret Taylor [transcribed "Brett Taylor"]** — of **Sierra**; example of an app company willing to throw everything out every three months.
- **Sierra** — Bret Taylor's AI company.
- **Maxime Strum** — of **Legora [transcribed "Lagora"]**; "outsource AI team" / translation-layer example.
- **Legora** — legal-AI company; the "bridge" / outsourced-AI-team vertical example.
- **Cognition** — Swix is involved; does own-model training; first place he saw zero-human-written-code (5 months ago); runs on Cerebras; focused on coding.
- **Cursor** — own-model training; rumored ~$2B; focused on coding; makes Composer 2.
- **Composer 2** — Cursor's model.
- **SWE-1.6 [transcribed "Sweet 1.6"]** — a top-tier coding model chosen unsubsidized in a free-market model switcher (named alongside Composer 2).
- **Thinking Machines** — makes **Tinker**, easing own-model infra.
- **Prime Intellect** — "lab stuff" easing own-model infra.
- **Cerebras [transcribed "Cerebrus"]** — custom-chip company; Cognition and OpenAI run on it.
- **"Talas"** `[flag: attribution inferred]` — custom-chip/high-throughput inference vendor (spoken form kept; not disambiguated).
- **MatX** — non-NVIDIA chip startup; Swix works for it.
- **NVIDIA** — incumbent; "tries harder to build neo-clouds than neo-labs."
- **Malte Ubl [transcribed "multa Ubal"]** — Vercel CTO; source of the 60%-bot-traffic stat.
- **Vercel** — infra platform; 60% of admin/config traffic is bots.
- **Matt Biilmann [transcribed "Matt Bilman"]** — of **Netlify**; coining "agent experience (AX)."
- **Netlify** — Matt Biilmann's company.
- **Supabase [transcribed "superbase"]** — the Postgres database incumbent; disruptor thought-experiment.
- **Resend [transcribed "resends"]** — email provider (~2023); Claude's default recommendation ~70% of the time.
- **Anthropic [transcribed variously "endopic/Enthopic/Thropic/Tropic"]** — ~$2.5B ARR from Claude Code; high-price-premium strategy (restrict access, bundle product with model); "Mythos"; Mike Krieger's employer.
- **Claude** — Anthropic's model; recommends Resend by default.
- **Claude Code** — Anthropic's coding product; ~$2.5B ARR; 1-year anniversary; first to the "magical" coding experience; $200/mo plan.
- **OpenAI [transcribed "OVI"]** — est. ~$2B coding ARR; makes Codex; exploring zero-human-review; "super app" push; "enable access everywhere" philosophy; Ryan Lopopolo's employer.
- **Codex** — OpenAI's coding product; super-subsidized; open SDK/login, resets limits; Rust-based (faster); has Spark; slightly better skills integration; still in catch-up.
- **Gemini** — Google's model; very subsidized in coding; million-token context for two years; three announced sizes (Flash/Pro/Ultra), Ultra unreleased.
- **Ryan Lopopolo** — OpenAI; spends a billion tokens/day (~$10k/day at market rates); "living at the edge" exemplar.
- **xAI [transcribed "XAIS"]** — IPO-ing at $1.2 trillion; low coding presence so far.
- **Microsoft** — owns **GitHub** and **Copilot**; the potential "something else happens" disruptor.
- **GitHub / Copilot** — Microsoft's dev assets.
- **MSL** — "put out a model now"; wants the coding use case; Alex Wang involved. (Expanded as Meta Superintelligence Labs `[flag: attribution inferred]` — the source says only "MSL.")
- **Alex Wang** — at MSL; Swix met him at a breakfast. (Likely Alexandr Wang `[flag: attribution inferred]` — the source says only "Alex Wang.")
- **Z.ai [transcribed "ZAI"] / GLM (GLM 5.1)** — Chinese labs going after coding.
- **DeepMind [transcribed "D minus"]** — one of the big labs pursuing time-expansion areas.
- **Mike Krieger** — CPO of Anthropic; said "actually it's security" at the biosafety dinner.
- **Geoffrey Hinton [transcribed "Jeffrey Hinton"]** — invoked re: existential AI risk / "why you should be scared."
- **"Mythos"** — Anthropic model codename Krieger was "sitting on"; benchmark reference point vs open models.
- **CoreWeave [transcribed "core weaves"]** — neo-cloud; "much happier place than any neolab built on top of them."
- **Langfuse [transcribed "lang fuses"]** — LLM-infra company absorbed into ClickHouse (consolidation example).
- **ClickHouse** — acquirer of Langfuse.
- **Salesforce** — the CRM incumbent in the SaaS-vs-AI / "30 entrepreneurs before you" debate; "90% of things you won't use."
- **Convex** — candidate AI-native system of record ("people bring up Convex a lot").
- **MongoDB / Postgres** — "old tech" but "very good" databases; the scale-up targets.
- **Firebase** — the "Firebase of AI apps" that "isn't really a thing yet."
- **Braintrust [transcribed "Brain Trust"] / Ankur Goyal [transcribed "Ankar Goyal"]** — source of the "open source is 5% and going down" stat.
- **Fireworks / Together** — fine-tuner / open-model-serving companies "crushing" it.
- **GPT-OSS** — open model, benchmark comparison point.
- **Dr. GRPO** — RL technique (search term Swix flags); part of multi-turn / synthetic-rubrics RL.
- **Fei-Fei Li [transcribed "Fay Feiley" / "Fei Feel Lee"]** — spatial-intelligence essay; world-models series guest; "has the right problem statement."
- **"Moon Lake"** `[flag: attribution inferred]` — world-models series entity (spoken form kept; not disambiguated).
- **General Intuition** — world-models series company.
- **Good Will Hunting [transcribed "Google Hunting"]** — the film (Matt Damon, Robin Williams) used as the intelligence-without-experience analogy.
- **Simon Willison** — jointly credited (with "[DHH?]") for the "dark factories" term.
- **Apple / Google** — invoked in Swix's "Apple versus Google" analogy for the momentum-vs-mean-reversion pushback ("why is this time different?").
- **OpenRouter [transcribed "open router"]** — source of "somewhat-objective" free-market stats on which (incl. open) models people actually choose.
- **London** — location of the AIE Europe conference Swix just returned from.

## Compaction notes
- **Diarization contamination:** the source's speaker labels are corrupted. Names "Aaron Powell," "Aaron Ross Powell," "Aaron Ross," "Trevor Burrus," and "Trevor Burrus, Jr." are bled-in from an unrelated podcast (they are Cato Institute / Free Thoughts hosts) and are **not** participants here. The only two speakers are **Jacob Efron** (host/investor) and **Swix** (guest/engineer). Turns were attributed by content; the trickiest hand-offs are tagged `[flag: attribution inferred]` in the body.
- **Resolved garbles (kept spoken form + correction where recoverable):** "recognition" → **Cognition**; "Lagora" → **Legora**; "multa Ubal" → **Malte Ubl**; "Matt Bilman" → **Matt Biilmann**; "superbase" → **Supabase**; "resends" → **Resend**; "Cerebrus" → **Cerebras**; "Ankar Goyal / Brain Trust" → **Ankur Goyal / Braintrust**; "Jeffrey Hinton" → **Geoffrey Hinton**; "Fay Feiley / Fei Feel Lee" → **Fei-Fei Li**; "Google Hunting" → **Good Will Hunting**; "Sweet 1.6" → **SWE-1.6**; "P serials" → **P-zeros/P0**; "OVI / D minus / XAIS" → **OpenAI / DeepMind / xAI**; "three sixty" → full 360° reversal; "core weaves" → **CoreWeave**; "lang fuses" → **Langfuse**.
- **Not disambiguated (spoken form preserved, flagged):** **"Talas"** (custom-chip vendor), **"Moon Lake"** (world-models series entity), and the **"strong DM/[DHH?]"** attribution for the "dark factories" coinage — each carries `[flag: attribution inferred]`.
- **"Mythos"** is preserved as-is (an Anthropic model codename referenced but not officially named in the source).
- One ambiguous line — Swix "I'm the most ethical person on my team, but I can't make that decision myself" — reads as "most cloud-pilled/AI-forward" from context (the point is he's most eager to rip out the SaaS); flagged rather than silently rewritten.
