# Sierra's Agent Architecture — Zach (Head of Product) on Voice, Payments, Journeys, and Outcome-Based Pricing

## Metadata
- **Source:** Zach Renault Wadeen [transcribed; name as heard], head of product at Sierra — interviewed on the *Max Agency* podcast (produced by LangChain)
- **Participants/speakers:** Host — Harrison [LangChain; addressed as "Harrison" at line 613, "you see this at Langchain as well" at line 668]; Guest — Zach, head of product at Sierra
- **Original format:** Podcast interview transcript (already cleaned of timestamps/sponsor reads)
- **Content type:** Deep-dive practitioner interview on agent engineering
- **Key topics:** Sierra's customer-experience agent platform; no-code "journeys" DSL; multi-model "constellation" orchestration; voice-agent architecture (parallelism, ensembling, voice-to-voice models); PCI-certified agentic payments; memory; RL vs. context engineering; multi-agent skepticism; outcome-based pricing; forward-deployed "agent builder" hiring
- **Named entities:** Sierra, Zach (guest), Harrison (host), LangChain / Max Agency, Fortune 20 / Fortune 50 / Fortune 100, Ghostwriter, Explorer/Explore, Journeys, Agent OS, Agent SDK, Agent Studio, "constellation of models," Linnaeus, Darwin, Deep agents, LangGraph, Redfin, Sirius XM, Hawaiian Airlines, Starlink, Cold Stone Creamery, Figma, Sentry, Shopify, Alexa, ChatGPT / ChatGPT apps, MCP, agent-to-agent (A2A), Claude / Claude Code / Claude Cowork, Codex, Gemini, OpenAI, Anthropic, Google, GPT-4.0 audio, GPT-5.5, GPT-2, GPT-12, Mythos, Opus 4.5, Silero, Thinking Machines Labs, OpenAI Realtime, PCI DSS Level 1, QSA (Qualified Security Assessor), τ-bench (Taubench), τ-voice, τ-knowledge, MuBench, Tau Squared / τ² (SQL), Agent Data Platform, Simulations, Monitors, Hyundai Kona, Formula One, Aria/Arya (head of engineering), Vijay, "Dowdy" [flag: attribution inferred]
- **Concepts/frameworks introduced:** Analyze/Build/Release platform structure; journeys (declarative no-code, isomorphic compile to Agent SDK code); constellation-of-models orchestration; speculative execution in conversation turns; transcription ensembling / multi-homing providers; "think, listen, talk" parallelism; progressive disclosure & lossy-compaction avoidance in context engineering; "solution to all problems with AI is more AI" (monitoring the monitors); three layers of memory storage (implicit/explicit); outcome-based pricing; forward-deployed agent-builder persona rubric; "faster car needs more pit stops" analogy

## Contents
- **Cold open (teaser quotes)** — the episode's pull-quotes stated up front
- **What Sierra is / breadth beyond support** — full engagement platform, outcome-based commissions
- **Platform structure: Analyze / Build / Release** — tools in each; who uses them
- **No-code vs. code: journeys, Ghostwriter, the DSL** — declarative language, isomorphic compile
- **Meeting models where they are vs. teaching them your abstractions** — the 80/20 rule
- **Agent SDK, reinvention, and Git support** — code-based roots, CI/CD
- **The harness vs. a coding-agent harness** — latency constraint, subagents, callbacks
- **Agent-to-agent protocols & ChatGPT apps** — API vs. MCP/A2A; Redfin example
- **Agentic commerce & PCI payments** — the bet, isolated payment infra, "how early are we"
- **Parallelism in the harness** — speculative knowledge lookup; transcription ensembling
- **In-house models & the constellation** — when to build; model-call breakdown per turn
- **Agent Data Platform** — structured + unstructured data; empathy vs. preference
- **Explorer** — deep-research analysis agent; converging shared harness
- **Harness futures: split vs. converge** — latency/cost trade-offs; model-company diversity
- **Model-agnostic switching** — evals, hill-climbing, tools vs. prompts
- **Context engineering** — "everything they need, nothing more"; progressive disclosure
- **Prompt caching** — speed/cost not quality; quality first
- **RL** — two promises; regurgitation risk; agility; capacity-not-cost driver
- **Multi-agent systems** — mostly overrated; "shipping your org chart"; monolith loyalist
- **Voice 101/201** — latency, naturalism, multilingualism, voice-to-voice, think/listen/talk
- **Voice-to-voice timeline** — over/under 24 months
- **Memory** — first-class primitive; authentication risk; three layers
- **Why no breakout memory company** — memory implies authentication/trust
- **Evals & Simulations** — internal vs. customer evals
- **Continual learning** — human-in-the-loop; confidence-gated self-improvement
- **Monitors & "monitoring the monitors"** — verification cascades to N nines
- **Benchmarks (τ-bench family)** — why they publish; used to evaluate providers
- **UX & generative UI** — vertical-dependent multimodal
- **Outcome-based pricing** — the business unlock; customer-specific; why not universal yet
- **Forward-deployed agent builders** — persona, agency, the AI-native interview
- **Examples & case studies**
- **Named entities**

## Cold open — teaser quotes `[topic: episode framing]` `[script: cold-open pull-quotes]`
The episode opens by stitching together lines later spoken in context:
> "Agentic commerce will be bigger than e-commerce."
> "There are cases where the Sierra agent is actually getting paid a commission on a sale."
> "Coding agents are really good at file systems, they're really good at Git, they're really good at grep. Let's materialize everything into those structures so that coding agents can just cook."
> "One of the big unlocks for Sierra agents was how to parallelize thinking, listening, and talking."
> "And if this model says it's silent, you trust it. If this model does not say it's silent, you trust this one."
> "10 or 15 different models might be invoked for a given conversation turn."
> "So sometimes you're classifying and you're responding at the same time."
> "We have isolated infrastructure where payment info doesn't go to an external large language model because none of the LLM providers are PCI certified in that way."

Host intro: "Today I'm talking to Zach Renault Wadeen, head of product at Sierra, the platform powering customer experience agents for most of the Fortune 20." He breaks down how Sierra builds for voice and why the architecture looks nothing like a standard agent harness; why a Sierra conversation is unlike a typical LM call; and why Sierra built an entirely separate infrastructure layer for payments. Podcast tagline: "Welcome to Max Agency, the podcast that goes deep into how the best agents are being built by builders like you."

## What Sierra is — a full engagement platform, not just support `[topic: platform scope]` `[entity: Sierra]`
Most people know Sierra as a customer-support platform, but it goes broader. Zach: this has been the vision since the beginning. Because many companies have an RFP process that's very specific ("we want to solve customer service"), that's often where Sierra *starts* — but Sierra thinks of itself as the full engagement platform across all the moments that matter for a customer.

- **Airline example (full lifecycle):** browsing for a flight → booking → choosing a seat → (in Zach's case, he has a small dog) adding a pet in cabin → the flight gets rescheduled/delayed/canceled → getting your bags there. "There are just so many different things across that process." Some are sales, some service, some loyalty — but they all ladder up to the relationship between a business and its customers, and Sierra agents are present at all these parts of the customer lifecycle.
- Because of Sierra's **outcome-based pricing model**, there are cases where the Sierra agent is actually getting paid a commission on a sale — "quite different from how most people would imagine service." Sierra gets excited about these "more exotic opportunities" because they push the platform forward, and can be packaged into a product for existing and future customers.

**How similar is the platform across use cases?** "Very extensible" — "we try to make the easy things easy and the hard things possible." Out of the box the starting point is pretty similar, but you can take it in any direction. It's not a separate product per company; the *agents* you build (Sierra thinks of agents as "products unto themselves") can be arbitrarily customized.

## Platform structure: Analyze / Build / Release `[topic: platform architecture]` `[entity: Ghostwriter]` `[entity: Explorer]`
It's basically a web app with three main sections:
- **Analyze:**
  - *Explorer* agent — "the long-running ChatGPT deep research for all of your customer conversations and data."
  - *Reports.*
  - *Monitors* — always-on evaluators of conversation data.
- **Build:**
  - *Ghostwriter* — the agent (similar to Codex or Claude Code) for building agents.
  - *Journeys* — the underlying "source code" layer, "although it's not really code, it's more like natural language or standard operating procedures," plus variables etc.
- **Release:** all collaboration, change management, and governance procedures.

Scale/context for why governance matters: "at this point we're working with most of the Fortune 20, something like 40 or 50% of the Fortune 50 or Fortune 100." These largest companies in the world have needs around governance, release processes, and change management that pushed Sierra from the very beginning to develop buttoned-up procedures and collaboration. On the surface it's "probably similar to a lot of other places you go to build things, whether that's Figma or Claude Code," but optimized around no-code agent building.

**Order of Analyze/Build/Release:** It's both. Typically you come in with a resource for how you want the agent structured/architected — transcripts, standard operating procedures, or a conversation with Ghostwriter — and that's how you build. So most people start with **build**. But once the agent is live and production conversations are happening, the daily routine starts more with **analysis**: optimizing the metric you care about (customer satisfaction, resolution rate, or — for the sales customer mentioned — sales converted). You get insights, then improve the agent (fixing an issue or finding a new opportunity to hill-climb [transcribed "heal climb"] a metric), which typically involves Ghostwriter. Ghostwriter will often proactively suggest an improvement from the insights, closing the loop and building the flywheel. Day-to-day is more analyze → build → release.

**Who does the analyzing/iterating?** Primarily people with the most depth and insight about the ideal customer experience — which tends to be **operations people**: customer-experience managers and that department at customer companies. Also a number of **engineering teams** build other agents that interface with the Sierra agent, or extend the platform via tools and packages that you can then see and introspect on Sierra. The goal: the same way you have "the person that knows everything about your knowledge base," Sierra wants them to self-serve on day one and make the perfect instantiation of knowledge; the person who knows the standard operating procedures should do that in the product. "We're constantly trying to sand down all of the barriers between the people with the most context and their ability to contribute directly to the platform."

## No-code vs. code: journeys, Ghostwriter, and the DSL `[topic: no-code journeys DSL]` `[entity: Agent OS]` `[entity: Agent SDK]` `[entity: Journeys]`
Is it truly no-code? Layers of the stack:
- **Agent OS** — the base layer holding the "constellation of models." It translates the tasks that need to be done into prompts and a data injection across **10 or 15 different models** that might be invoked for a given conversation turn. Some are **frontier models** doing top-tier reasoning; some are **in-house models** very good at a specific task; some are **classifier models** that run on something "a little bit cheaper and more performant."
- **Agent SDK** — the code-based layer of agent orchestration and context management. "That's kind of where Sierra started."
- **Journeys (no-code layer)** — over the last **18 months**, "pretty much all of the agent development has shifted" here. Journeys "compiles down to agent SDK code deterministically and isomorphically" — "a fancy word for you can turn it one way and then turn it back, and it's the same." So code ↔ no-code transitions are lossless in both directions. The specification language is **declarative**: "Here's how I want the agent behavior to be. When customers ask about this, we want to unlock these conditions and flow in this direction." It maps to the kind of document you'd write for someone joining a customer-experience or sales role — you explain how to do the job.

**There is a DSL for journeys** — "it's not pure raw text." Why not pure text? You'd have to choose between: (1) non-deterministic compilation — "all of the experiments we've done in that direction, you end up with more harm than good"; or (2) making it a prompt-engineering task — which "puts you in the realm of engineering teams," whereas Sierra is "very proud to be more in the realm of operations teams where a lot of that domain-specific knowledge resides."

**Ghostwriter** "has totally changed the learning curve for building agents." You say "I want to orchestrate order returns," or "flight booking," or "car rental," or "referral from primary care provider to a specialist," and Ghostwriter already knows those concepts and is an expert in journeys. Crucially, Ghostwriter "is using the journey's product" — "it's not writing code, it's writing journeys directly so that you can go inspect that after the fact."

**Teaching the model the journeys format** (not in its training data): "at every point there's this conflict between here are the perfect abstractions for me, and here are the abstractions that the models are most familiar with." Analogy to math, where you reframe one problem as another to do a proof: you decide whether to reframe your problem into something the models understand, or build a skill and inject context so models understand your way of thinking. Sierra does **both**.

## Meeting models where they are vs. teaching them your abstractions `[topic: abstraction strategy]` `[entity: Deep agents]` `[entity: LangGraph]`
- **Meet them on their turf:** "coding agents are really good at file systems, they're really good at Git, they're really good at grep. Let's materialize everything into those structures so that coding agents can just cook."
- **Invest to make models good at your way:** other cases where "our way of thinking about this is the correct way" and there's no way to shoehorn it into what models are already good at — so do the investment.
- **Zach's rule of thumb:** "80% of the time you want to do the first thing and just meet the models where they are on their turf. And you should reserve the second one for that really special case."

**Host (Harrison) agrees and adds:** recently "we see a lot of people using the file system as an abstraction." As the labs talk about RLing models to be really good for their harness, people try to fit everything into a file system or a particular edit-file tool. Models are also "really good at writing certain packages" — "a lot of [LangGraph] is in the training data," so "at least Anthropic models recommend LangGraph for a lot of use cases," which is great. But for newer things like **deep agents** ("a new package we have"), it's "not in the training data at all." LangChain spends "a little bit of time, not maybe not as much as we should," thinking about what makes models good at writing certain things — "we really have no clue how to affect what goes in the training data." Definitely cases "where people choose technology because the models are really good at writing it."

**On the "middle" abstraction danger:** if you use the abstraction models are really good at, it "can be overconfident" or "familiar and successful," so you must be thoughtful about going "either all the way there or just not going there at all." Agent SDK is "somewhere in the middle, and that might actually confuse it." — "Exactly."

## Agent SDK: reinvention, and why Ghostwriter edits no-code `[topic: agent SDK evolution]` `[entity: Git]`
- Sierra has "reinvented the agent SDK two or three times as models improve." It used to require "more deterministic guardrails" to get the behavior you want; now "there's more room for reasoning at each individual step," pushing out "the frontier of that reliability versus reasoning trade-off."
- Ghostwriter primarily/entirely edits **no-code** because "that's where the vast majority of activity is on the platform today" — that's what customers know, so making Ghostwriter good at it "is really where all the payoff is." Trying to do it for code would be "a similarly scoped task, but it would be hard to get it to be really good at both at the same time. There's always going to be some trade-off."
- **Can users still edit Agent SDK code?** Yes — "the core agent SDK is part of the Sierra platform," and building agents in code is "totally something you can do."
  - *Example — CI/CD:* some customers have continuous-integration pipelines their agent must release on, so they need "a Git repository, which is where their agent lives."
  - *Example — complex tools:* "sometimes you have a particularly complex tool that interacts with a streaming API… that is just easier to model in code than in no code."
  - Because no-code compiles down to code, under the hood it imports code files and compiled no-code files "all as though they're the same thing, because they are." Benefit of starting as a code-based platform.
  - Some customers have "dozens or in a few cases, hundred plus developers building on the platform" — they work in Git and release in Git, so "being part of their enterprise change management protocol just means supporting Git."
- **How the SDK's changed:** previously you'd have to specify tool-call ordering in the actual structure of the agent ("very clear to us that you would want to do those things in that order"). Now, given "the way that agents can reason through tool calling," you might just give it context that "in order to call this tool, as a prerequisite, you should have their email and it will know how to ask for it." "Eventually all things end up in prompts," but it would live in the journey as a rule/policy, and "the agent can take care of the rest." It's "a mix of the models getting better and our orchestration platform becoming even more sophisticated and robust" — "equal parts model improvements and platform improvements." (In discussing the constellation, Zach references "Linnaeus and Darwin" — internal systems/models — noting "there's post-training that goes into that… model selection and eval and prompt engineering as well.")

## The harness vs. a coding-agent harness `[topic: harness design]` `[entity: Claude Code]`
- **The one constraint Claude Code doesn't have: latency.** "Majority of Sierra conversations are voice. And if you're not responding in one or two seconds, then people wonder where you went." Sierra is highly optimized for low-latency use cases with "a ton of parallelism."
- At a high level it uses a lot of the same models, has access to tools, and can invoke other agents. "What's best for the core conversation loop isn't typically what's best for software development."
- **Callbacks / long loops:** you might say "let me actually give you a callback in 20 minutes after I figure this out," triggering a loop that "runs more like Claude Code." Those longer background loops can be built either as another Sierra agent, or as a call out to an in-house platform.
  - Because many customers "have their own technology teams and a robust array of different AI projects internally," they might be experts in a particular area — e.g., "they might have document generation handled themselves, and that might be a long-running agent" — and the Sierra agent can call out to it and wait for a response. "Enterprises are varied enough that they appreciate having choice."

## Agent-to-agent protocols & ChatGPT apps `[topic: agent-to-agent + MCP]` `[entity: Redfin]` `[example: Redfin ChatGPT app]`
- **Most common integration:** a plain **API call**. "When you know who you're talking to in advance, oftentimes you can save a lot of tokens and make sure that you're 100% accurate that way."
- Sierra agents also support **MCP** and **agent-to-agent** protocols: install the integration and your agent can be an MCP *client*; you can also set your agent up as an MCP *server*.
- **ChatGPT apps** rely on MCP servers — the agent's tools can be made available to ChatGPT and you can @-reference a Sierra agent.
- **Redfin example:** "if you go to Redfin.com and do their AI search, under the hood it is a Sierra agent that is returning the home listings and having the conversation with you." That agent is also (Zach believes) available in ChatGPT — i.e., Sierra agents can be ChatGPT-apps-based.

## Agentic commerce & PCI-certified payments `[topic: agentic commerce + payments]` `[entity: PCI DSS Level 1]` `[entity: Shopify]` `[entity: Sentry]`
**Hot take:** "Agentic commerce will be bigger than e-commerce." Reasoning: "It used to be that I went to websites and clicked around. Now I ask Codex or Claude to do things for me." Zach expects to manage subscriptions, order home supplies, and make dinner reservations that way — so brands will want to be ready on the other side.

- Sierra "was investing in payments before it made sense." A few months ago they announced they're "fully **PCI DSS Level 1 certified**." Host: "I have no clue what that means." Zach: "Payment card industry… oh man, you stumped me on DSS… it must be like digital secure, I don't know." He knows they "were certified by a **QSA**, which is a qualified security assessor." [flag: attribution inferred — Zach hedges/admits uncertainty on the "DSS" expansion; PCI DSS = Payment Card Industry Data Security Standard, not stated in source.]
- What certification enables: "the only voice payments platform, certainly at launch, where you don't need to transfer to another platform" — "a cohesive experience throughout checkout."
- **Isolated payment infrastructure:** "the payment info doesn't go to a large language model, doesn't go to an external large language model, because none of the LLM providers are PCI certified in that way." Putting it together is "like spinning up a separate cluster, getting certified, making sure all of our operational rituals conform to what the security assessor is looking for."
- Market sizing: "e-commerce is in the hundreds of billions of dollars at this point, a couple percentage points of GDP or something like that, just in the US."
- **What "agentic commerce" means — both:** ChatGPT talking to a Sierra agent that represents Redfin, *and* someone going to a brand's agent wherever it is. "The majority of this will be from personal agents" given user behavior — "we spend so much time in Claude and ChatGPT and Codex."
- **Why agents talk to agents rather than raw APIs:** "the same way that you might want to use Shopify" [transcribed "or U.S."], you'll want a platform that presents your products right, makes checkout easy, and shows up at its best "whether it's for a customer that's browsing or for an agent that's browsing."
- **A key difference — attention:** "our eyeballs are more valuable than an agent just spewing out tokens, assuming no one's ever going to look at it." "At some point it ends up in some future training run and maybe has value, but that's de minimis relative to getting us to look at things."
- **Host's counterpoint (Sentry):** "I've seen some dev tools provider — I think **Sentry** — doing a similar thing where they have a bunch of APIs but also an endpoint to just ask questions of the agent directly." You could argue great brands should care how the platform is used/presented, but "you could do that with skills or some other mechanism." Increasingly companies expose agents *as endpoints to interact with, rather than the endpoints themselves.*
- **Zach on build-vs-partner:** "because there's often tens or hundreds of millions of dollars on the line, in some cases billions of dollars on the line, you really want to make sure you're getting the best solution." "If you're going to be 90% as good at it as you could be partnering with a company like Sierra, it still makes sense to partner and get that extra few billion dollars."

**"How early are we?" (payments)** — "really early." Zach: "I personally still don't order paper towels with Codex." Host: "No, that's why I asked… I'm not close to doing that." Zach: "I also didn't do it with Alexa."
- The one that'll "definitely become a thing": apps that "go through all of your subscriptions and cancel the ones you're not using." "I'm definitely closer to doing that with Codex than I am with an app" — telling an app "all the things and which ones to cancel" is "a very manual process." If he gave Codex or Claude Cowork [transcribed] access to his browser and said "go to all of the streaming apps and the ones I'm not logging into, cancel those and let me know if you need my password" (once you figure out how to make it secure), "I would have demand for that product."

## Parallelism in the harness `[topic: parallelism + ensembling]` `[example: UK-accent transcription ensemble]`
"So many things" run in parallel:
- **Speculative knowledge lookup:** "We will often look up answers before we know if we want them." Before deciding whether a question needs an answer, "you'll at least have the answer ready or in parallel with deciding. So sometimes you're classifying and you're responding at the same time — basically **speculative execution**."
- **Transcription "ensembling" / multi-homing providers:** an early modular-architecture decision "that has totally played out to our advantage." Sierra can, "for any language, for any customer, for any use case," multi-home providers across transcription, synthesis, and native voice-to-voice models. (Zach notes "we might have published a blog post on this today.")
  - **Worked example (northern-UK accent):** "when you have a thick UK accent from northern UK — or at least parts of northern UK, I don't know exactly the region — there is one model that has the highest quality transcription, but it hallucinates during silence more than other models. So we run two models in parallel. And **if this model says it's silent, you trust it. If this model does not say it's silent, you trust this one.**" "We have logic for when you take the right one and it's very specific."
  - Rationale: "if you had all your chips in with one provider or one system, or you weren't doing things in parallel, you would inevitably hit the limits of what that provider can do." Same as using Claude and Gemini and the GPT-class models, Sierra uses "all of the leading players on the transcription and synthesis and speech-to-speech side as well."

## In-house models & the constellation `[topic: in-house models]` `[entity: GPT-5.5]` `[entity: Mythos]` `[example: knowledge retrieval in-house model]`
- Sierra considers building in-house "whenever we are pushing the limits of what's possible" and it's "limiting our ability to deliver more for our customers."
- **Where Sierra is NOT the company:** "these many millions of dollar training runs that produce the **GPT-5.5**-class models and **Mythos**" — "I'm sure [Mythos] is a many, many millions or tens or hundreds of millions of dollars training run." "That's stuff that OpenAI and Anthropic are just the best in the world at."
- **What Sierra is best at:** "going really deep with customers, understanding all of the process knowledge specific to their industry, specific to their company, specific to their customer base."
- **Knowledge example:** "where we were hitting the limits of the retrieval and re-ranking that we could do with out-of-the-box models," Sierra asked whether to create and eval its own models. "We have a research team that's pretty sizable and tightly integrated with our product teams," so "we can flex that muscle when we need to, but we try not to be doing it just for the sake of doing it."

**Breakdown of the ~10–15 model calls per conversation turn** (Zach flags "being precise rather than being accurate," i.e. ballpark):
- "maybe a couple frontier models"
- "a handful of classifiers that probably don't require that [frontier capability]"
- "a handful of speculative execution in the case of voice in particular, to make sure it's low latency"
- "sometimes there will be an interim response… the same way you'd say 'hold on a minute, I'm just pulling up your account.'"
- Rough split: "a third, a third, a third, or a quarter, a quarter, a quarter, a quarter."
- The **frontier models**, "just because they might be slower or more expensive, would probably be doing the bulk of the reasoning, but in **one or two inferences** for a given conversation turn."

**Do you train models specific to a customer?** "Not something that would be out of the question, but I can't think of a specific example." Sierra does have machine-learning models in its **Agent Data Platform** that power *strategies* specific to customers — but not a customer-specific *language/generative* model.

## Agent Data Platform `[topic: agent data platform]` `[entity: Agent Data Platform]` `[example: sales-offer presentation]`
- Insight: "large language models are really good at in-the-moment empathy, oftentimes better than we are" — e.g., "I understand you're having a hard time, I'm really sorry about that." Like great restaurant/hotel service that recognizes "this person just got off a really long flight," or "this person's 10 minutes late to their reservation and they were stuck in traffic… their table is ready."
- But LLMs "don't necessarily know what you care about at a level deeper than that," whereas "the previous generation of AI or recommender systems have a better understanding of some of those things."
- **What ADP does:** integrate with your customer data platform / internal systems (or run just on Sierra, or a **zero-copy integration**), taking *structured data that knows what to recommend* + *unstructured here-and-now conversation data* to "generate better conversations… around how you want customers to feel and what you want to do for them."
- **Sales example:** structured data often "knows the right offer to present," but doing it with just structured data + previous-gen AI "feels very stilted" or "I don't know why you're doing this." LLMs "can really understand how to present an offer, how to attribute it, weigh two different offers based on conversation context and pick the right one for the moment." "We see it a lot with sales, with loyalty and retention."

## Explorer — the deep-research analysis agent `[topic: Explorer analysis agent]` `[entity: Explorer]`
- "ChatGPT deep research for all of your customer context and conversations and all of the data on Sierra." Instead of "spelunking for the specific insight in reports or in monitors, you can just ask the question": "I noticed my resolution rate dipped — why?", "How can I generate more sales?", "I wish more people were converting from trial to full-time paid plan — how come that's not happening?"
- **Automations:** Explorer can proactively ask the same questions daily and partner with Ghostwriter. "We currently think of these as two separate agents, the analysis agent and the authoring agent" — Explorer surfaces suggested fixes, then you chat with Ghostwriter to pick it up.
- **Where it's converging:** "a shared harness that is an expert at using Agent Studio — Sierra's platform" — built by "figuring out the file system architecture that maps to the product." As more tools are exposed (e.g., building knowledge bases), "they get more and more powerful," with "a lot of emergent behavior between both."
- **Does this harness look more like a coding-agent harness than Agent OS/SDK?** "Yes." It's "less of a quick-turn conversational agent and more of a longer-turn deep-analysis agent," so "it ends up looking a lot more like a Claude Code or Codex."

## Harness futures: split vs. converge `[topic: harness convergence]` `[entity: GPT-12]` `[distinction: latency vs. deep-research harness]`
Host's question: in 1–3 years, will there be a split between (a) low-latency, external-facing, voice-heavy customer-experience harnesses and (b) deep-research / coding / sandboxed harnesses — or convergence into one harness that behaves differently by prompt / async background subagents?

Zach: "There will always be latency, performance, cost trade-offs and different architectures that emerge because of that."
- "I've actually been surprised by how many different types of model companies there still are." When AGI-pilled people are asked for "a cool model opportunity that's not flying so close to the sun that the labs will do it," they say "you'll just ask **GPT-12** to make that model," so "it's actually not a big opportunity." "I'll probably look dumb when AGI comes out."
- But up to now, "a lot of success in areas like voice models — from transcription to synthesis — you don't always see leadership from the model labs." Labs focus on specific problems: **Anthropic → coding**; **OpenAI → consumer, now maybe shifting more to enterprise**; **Google → consumer as well."**
- Conclusion: "there will still be multiple architectures up until that event horizon of AGI, [when] all bets are off."

## Model-agnostic switching `[topic: model-agnostic evals]` `[distinction: eval quality reveals when switching]`
Sierra wants to build harnesses model-agnostically. **What changes to go from an OpenAI model to an Anthropic model?**
- "Usually you have the evals that are designed to work across both." With "really good evals and a really good harness or architecture, you should be able to hill-climb toward eval performance without too much effort."
- "Often what will happen is you'll learn the first time you're switching one task from one to another… that your eval wasn't quite as good as you thought. And so then you make your eval better."
- "It's pretty simple for a given intelligence level of a model to run a task on one or the other." Again "that latency, quality, cost trade-off, but not more than that."
- Customers "have very specific requirements around what clouds they can run in, what models they can use," and Sierra's approach is "to meet them on their terms — you don't serve most of the Fortune 20 without that approach. It's not really a choice." So Sierra can "move between models of comparable intelligence without too much heartburn."

**What do you change when hill-climbing — just prompts, or tools too?** Depends. "If you change the tools, it's pretty hard not to have downstream effects." "There might be certain tasks that can only run on certain models," so "there's always a set of eligible models for specific tasks." Definitely part of development: "the eval getting more robust and the prompt conforming to the quirks of each model."

## Context engineering `[topic: context engineering]` `[entity: Dowdy]` `[example: progressive disclosure / lossy compaction]`
Sierra recently wrote a blog calling context engineering "the key to great agent building." Zach's definition: **"showing agents everything they need to do the right thing, but nothing more."** As models get smarter, "you can be a little bit less precise with 'everything they need' and certainly less precise with 'nothing more.'"
- Meal analogy: early on (Agent SDK) it was "only giving the model exactly what it needed and spoon-feeding the context." Now "more like putting out the right dish." In the future, "even less structured."
- **Progressive disclosure** (a concept in that blog post): "when you bring something into the prompt, you don't want to do it before it's relevant. And then you also risk incoherence if you then yank it out of the prompt."
- **Lossy compaction warning:** "when you do things like prompt compaction, you just want to be really thoughtful about not making it lossy, because if you keep something in the history that is incoherent with the rest of the system prompt, it's not gonna end well." When fixing issues or seeing hallucinations, "it's often because one part of the prompt was this and the other part was this."
- **Main learning:** "anytime you think the model's being dumb, it's probably you."
- **Host:** "a lot of people have learned similar lessons from Dowdy [transcribed; likely a named person] [flag: attribution inferred]. Whenever you think the model's too dumb, the model's actually too smart."

## Prompt caching `[topic: prompt caching]` `[distinction: speed/cost vs. quality]`
Host cites two mindsets: (1) maintain the cache aggressively, never invalidate until absolutely necessary; (2) caching's great but performance matters most — sometimes you break the cache to insert the right context / a system reminder.

Zach asks: is prompt caching for **speed, cost, or quality**? Host: "the first two — mostly speed and cost." Zach: "I haven't heard anyone argue that it's for quality, but maybe it works better — it's a nice to have."
- "We definitely don't want to invalidate a cache for no good reason, but **quality comes first**. So we aren't zealots about it at all."
- "When the outcomes your agents are delivering are very valuable, you have the luxury of not being extremely focused on cost." "A conversation with a customer could sell a **$100 product or a $1,000 lifetime value plan** — those are valuable enough that quality almost always comes first."

## RL — when it's good vs. bad `[topic: reinforcement learning]` `[distinction: raise ceiling vs. run task on more models]` `[warning: regurgitation risk]`
Sierra has explored RL "a lot" because it has two promises: (1) increasing the ceiling of model quality; (2) letting you "do a similar task on more models."
- **In practice (enterprise RL):** "a little bit more of the second one" — "taking an open model or open-weights model and saying, how can we get similar performance to a frontier model?"
- **Two things that make it hard:**
  1. Delivery "is non-deterministic," and "you can't include any data that you don't want the model to regurgitate." **"We basically would never fine-tune a model on something when it could lead to regurgitation risk. That's just a non-starter."** Plus you must prepare all that training data.
  2. "The frontier models are improving so fast that you want to remain as agile as possible." RL "makes a ton of sense for something like knowledge where we feel we are pushing the state of the art. But if we're not pushing the state of the art… oftentimes RL is a rounding error against" what'll be true 3–6 months from now.
- **Host adds — cost driver:** hearing about RL more recently "because of cost." People like frontier models when performance is good, "but now whether it's coding or other things, their cost is just going through the roof." "Places we're hearing it most are… performance is good, cost too high. How can I bring it down?… similar performance, fraction of the cost."
- **Zach — capacity, not cost, drove Sierra's progress:** many customers are in retail; going into **Black Friday / Cyber Monday** "you need a lot of capacity to deal with the spikes." Load tests are "on the order of, if you were to have that rate of conversation over a year, it would be **billions of conversations**." That concurrency/spikiness means "we need to be resilient to downtime with a particular provider and ready for using whoever has the capacity to serve us." "A lot of the reason why we have such good support for multiple providers is specifically preparing for Black Friday / Cyber Monday and running load tests for really large customers."

## Multi-agent systems — mostly overrated `[topic: multi-agent skepticism]` `[warning: shipping your org chart]` `[distinction: separable jobs vs. shared context]`
"They are often not as useful as people think." Be really thoughtful about *why* you want one:
- "If you want a multi-agent system so that one team can work on one agent and one team can work on another agent, then **you're shipping your org chart**."
- "If you want a multi-agent system because it just makes you more comfortable to think about this problem over here and this other problem over here, then you're also not optimizing around impact."
- **Triage/task example:** "if you had an agent that does triage and another agent that does a task, by building it as a multi-agent system, you're often depriving the agent doing the task of the information from the triage, and depriving the agent doing the triage of all of the procedural information from the task. And that's typically destructive of value."
- "If you're kicking off even a subagent, you want to make sure it has everything it needs… and that there's no reason why it shouldn't just be part of the main agent."
- **Microservices analogy:** "people are reaching for multi-agent systems the same way you might reach for microservices before you're necessarily ready for that level of optimization."
- "Sierra agents tend to be one agent representing the brand." You *can* build multi-agent systems, "but if you're doing really, really good context engineering, then typically it's just not a problem because you're not exposing the wrong context to the wrong agent."
- **Right time:** "if you have truly separable jobs, where there's not any purpose of the first context being part of the second context."
- **Dated opinion:** "in my personal opinion, with **May 18th, 2026**, there are not a lot of great times for it." There might be times where "the organizational difficulties are worth the quality drop. But if you're doing it specifically for quality, it's pretty rare that you can't just solve it with better context engineering. And I'm kind of a **monolith loyalist** on that."

## Voice 101 / 201 `[topic: voice agent architecture]` `[entity: Sirius XM]` `[entity: Silero]` `[entity: Thinking Machines Labs]` `[example: think/listen/talk parallelism]`
"Voice has been maybe the most fun project I've worked on in my whole career." Context: Zach joined Sierra as an agent PM in a **forward-deployed** role; one of his first customers was **Sirius XM** (the in-car streaming radio service) — he was a big Sirius XM fan before and as a result. "They have a ton of volume over voice, even more than they have over chat… many of their touch points are over the phone." So Sierra got to think "from first principles, from the ground up: what makes a voice experience great? How is that similar to / different from chat?"

Key factors:
1. **Latency** — "the most obvious one." Be thoughtful about **parallelism** and **progress indicators** ("hang on a second while I look up your account").
2. **Naturalism** — a combination of things. "When something sounds a little bit robotic, I'll read what the agent said, and I'm like, wow, I sound robotic too." It's "a combination of what the agent is reading and… the quality of the voice itself."
3. **Multilingualism** — "It's very easy to speak different languages over chat using LLMs. It's a lot harder to be fluent in — I think it's almost about **60 languages** on Sierra platform — than it is on chat." "Each of those languages, sometimes the very best transcription provider might have a **20% word error rate** — I think that's true for a language like **Hungarian**." So Sierra ensembles multiple transcription providers "to get that down and be better than a single model is on its own."
4. **Voice-native (voice-to-voice) models** — "we all believe that a few years from now, most voice agents will be running voice-native models." OpenAI Realtime "might be up to **2.5** at this point" — "they've had like **three big real-time launches at OpenAI this year already**." "The really cool demo from **Thinking Machines Labs** as well." As of a few months ago, Sierra has "production agents live with the voice-to-voice models" — fully end-to-end, "responding with audio as the input" (you "still need the transcript in order to make API calls").
5. **Rebalancing "when to speak" vs. "what to say"** — "Up until now, we basically had like **50 lines of Python** — I think **Silero** is the most popular voice-activity-detection library — deciding *when* to speak, and then **a trillion parameters** deciding *what* to say. And that balance feels very off to me." In a real conversation, "I'm actually using a lot of my brain power to decide *when* to speak in addition to deciding *what* to say — it's probably more like **50/50**." So a big unlock was parallelizing "**thinking, listening, and talking**": "when I'm listening, I'm already thinking about what I might say next. When I'm talking, I'm listening for interruptions."
6. **Modularity** — "no one is the best at everything in this space." With "**100 plus languages** worldwide that really deliver meaningful results" and many global-brand customers, "you need that flexibility to use one provider here and another provider there and to ensemble them together in a specific place."

**How much modularity/parallelism goes away with a native voice-to-voice model?** "In one specific conversation, it goes away." But voice-to-voice models "are just reaching a level of reliability where you would trust them for **English**"; supporting all other languages needs modularity "for the foreseeable future." Also: they're "still almost **an order of magnitude more expensive**," "aren't quite as good at reasoning yet," and "not quite as reliable with tool calling and instruction following." Where they're live in production: "cases where we know in advance that the journey is a little bit simpler and where the naturalism matters even more than usual and the procedure is not as complex." Still "a fraction of our market that we can use voice-to-voice models for."

**Control inside the voice-to-voice loop:** Host's perception — you have less control over tool calling and reasoning inside the loop. Zach: "early on the APIs missed the mark on the ergonomics… they got the integration points wrong. It was 'if you want our model, you need our voice-activity detection and the whole thing.'"
- Historical note: "the **GPT-4.0 audio model** was extremely exciting — it did things that no model before it could do. AI OGs would say this about like **GPT-2**." Sierra wired it up "using the entire Sierra pipeline and then holding on to the input audio and piping that in with all of the prompt context into the audio model to do the last mile" — "still doing everything ourselves and using it for the last mile."
- Over time "there's more and more you can do with the audio model, the same way there's more you can do with the text models." **The fallacy:** "that then you don't need the harness or the orchestration and simulations." Instead you can "either do the same thing a little bit more easily, or set your sights on new and more impressive things." Philosophical aside: "are we all obsolete, or are we going to find new things to do that raise our horizons even farther?"

## Voice-to-voice timeline — the over/under `[topic: voice-to-voice adoption timeline]` `[entity: Opus 4.5]`
**When will >50% of traffic or customers be served by voice-to-voice (vs. speech-to-text → LLM → speech pipeline)?** "I will be surprised if it happens in the next **18 months**." Zach has been surprised before: "surprised by **Opus 4.5** late last year," and "certainly surprised by ChatGPT — vividly remember staying up till **3 a.m.** trying to jailbreak the prompt." Framed as a sports over/under: "over/under **24 months** would be probably my personal guesstimation" [transcribed "domation"] — "like 24 months in one day."

## Memory `[topic: agent memory]` `[entity: Hawaiian Airlines]` `[entity: Cold Stone Creamery]` `[example: Hawaiian Airlines pet-in-cabin recall]`
"Memory is very important to the platform" — "since the **Agent Data Platform** introduction, which we launched back in **early November**, it's been a first-class primitive on Sierra." (First telling: memory "brings together machine-learning/big data about customers, then marries that with in-the-moment context," which requires "a sense of identity" and bringing in past memory. In every Sierra conversation there's the possibility of identifying the customer, saving memories — implicitly/automatically or explicitly — and extracting them at a future date.)

- **Hawaiian Airlines example:** "my wife lived in Hawaii for a year, so I was flying **Hawaiian Airlines** back and forth quite a bit." "For anyone who's brought a dog to Hawaii, there's a lot of paperwork involved" — "I would often add a pet in cabin, not that often, a couple times." When he calls back, "it's nice for them to remember why I'm calling, to know I prefer aisle seats [transcribed 'IELT seats'], [that] I'm a big user of the in-flight internet — **Hawaiian has Starlink** back and forth from Hawaii."
- **Observed effect:** "if you know who someone is, you greet them by name, you remember what's important to them, and you show empathy in the moment, it increases all of the metrics that are most important to businesses, from resolution rate to conversion rate." "We already have a number of cases where **resolution rate has gone up meaningfully from memory** — whether it's greeting you by name, remembering what you called about last time, knowing that yesterday you were on the phone for an hour and it was really frustrating."
- Early on, memory came "through customer systems only," but customers kept asking to have it first-class on the platform — "it's helpful to have both seamless integrations with a CRM as well as on-platform memory that really understands AI better than most CRM software does."
- **Authentication caveat:** "you have to be really thoughtful about authentication, because if someone calls over the phone, you don't necessarily know 100% from their phone number that it is this person. Some office networks all have the same phone number, maybe it's a family line." Every business decides its policy for allowing memory extraction and which memories are sensitive. "Saying 'hey Harrison, thanks for calling again' — that's probably fine. But 'hey Harrison, are you calling about your social security number?' — that's a definitely different standard."

**Three layers of memory storage** (implicit vs. explicit):
1. On a given conversation turn, the agent could decide "I want to save this to memory."
2. At the beginning of a conversation, you (the agent builder) specify "these are the things important to remember" — e.g., "remember their birthday." Zach's aside: "I remember **Cold Stone Creamery** growing up — they would give you a free scoop on your birthday. A great opportunity for brand loyalty." This is done in **journey building** by the agent developer ("I care about birthdays").
3. The customer says "hey, remember for future things that my birthday is on XYZ" / "remember this when I call back" — the "just remember important things" category, decided by the agent in the moment.
- Summary: "whether you're deciding something in the moment, [saying] this is important as an agent builder, or letting the agent decide — those are three ways to structure memory storage."

**Structure of memory itself — knowledge graph, vector store, file system?** "It's not super important. You want to optimize around retrieval." Why it doesn't matter much: "typically your knowledge base is **three orders of magnitude larger** than the memories for an individual customer. So the retrieval-and-ranking problem is pretty simple, and I don't think it matters what structure you use, at least in our system today."

## Why no breakout memory company `[topic: memory startups]` `[distinction: memory vs. authentication/trust]`
Host: memory's a hot topic, "there have been memory startups now for like **two years**, but I don't see any of them being a massive breakout success. Why?"
- Zach asks whether the host has memory on with Claude or ChatGPT — host: "Not on purpose, although I think it is accidentally," and doesn't really find the accidental one useful. Zach finds them useful.
- **Core reason:** "in order to pull off memory, you need to be trusted with something that has higher risk" — i.e., authentication. ChatGPT and Claude "are products you're already trusting, so they have more freedom than a B2B player would have, where 'if I want to buy memory from you, I also need to buy authentication or verification, or identification at least, from you.'" "You're biting off more than you think when you sell memory."

## Evals & Simulations `[topic: evals / simulations]` `[entity: Simulations]` `[distinction: internal agent-OS evals vs. customer conversation evals]`
Sierra has evals for its internal agents / general-purpose Agent SDK, *and* customers want to run their own evals — "typically not exactly the same."
- **Internal (Agent OS):** thinking of it "as a series of tasks," some very complex, some simple — "the eval problem is more similar to the eval problem that any applied AI company has."
- **Customer evals:** "much more complicated" — "what happens when there's background noise in voice," or "what if I have an adversarial user and I want to save these **20 personas** and run all of my simulations against all 20 and make sure it works." "You end up with a more complicated topography because a conversation by nature is very complicated and can go in so many different directions."
- Sierra built a product for customers to eval agents called **Simulations** supporting all of this. "You can tell when someone's building an agent if they have good simulations — it's such a great unlock because you can make changes… being sure you're not regressing, especially as you get into big teams with complex agents." (Host: "I know you see this at **LangChain** as well — having really good evals is such a great unlock.")
- Sierra prides itself on governance/collaboration/review + workspaces ("let Ghostwriter run free but still review it before you make any changes") plus the simulation layer, "so that every change is tested against all the assumptions of the platform across voice and chat and many languages and many personas and this high-dimensional space you're going to experience in production."

## Continual learning `[topic: continual learning]` `[warning: don't get ahead of your skis]`
- **Today:** "you can automatically detect an issue with a **monitor**. Ghostwriter can automatically suggest a fix, and you can review that issue and push it to your agent." "You're still in the loop… but it's as automated as it can be while still giving you authority."
- **Near future:** "the first cases of Sierra agents improving themselves where they have a confidence level to the fix." Example: "if there's an error in a knowledge article and it can tell there's a contradiction, and it can go check the website, and for whatever reason it's very clear what the true answer is — it could give you an **FYI** instead of needing approval." Analogy: "the same way I do some work, I ask for approval, I do some other work, I give FYI." "All of the primitives are there — it's just around the confidence people have and the level of control they want."
- **Warning:** "we also don't want to get ahead of our skis. Most of our customers want to review every change that goes into the agent — this is a really important part of their business. We don't want to pull the future forward too quickly. We want to move at the pace our customers are excited about."

## Monitors & "monitoring the monitors" `[topic: monitors / verification cascades]` `[entity: Monitors]` `[example: read five conversations not 10,000]`
Company saying: **"the solution to all problems with AI is more AI."**
- "Oftentimes you have something that's **90% accurate** and you figure out how to verify it 90% of the time. Figure out how to verify *that* 90% of the time, and so on — and you have something that's **three or four nines of reliability**. With non-deterministic systems, that's quite a bit about how it works."
- **Monitors** "run on every conversation and look out for the things you want to flag either for review or to create issues from." Benefit: "narrows the set of — I don't have to wake up every morning and try to read **10,000 conversations**, I can read **five**… I feel comfortable going on with my day." Frees customers "to think about how do I actually improve customer satisfaction or resolution rate," rather than reviewing everything. "One of our more popular features."

## Benchmarks — the τ-bench family `[topic: open benchmarks]` `[entity: Taubench]` `[entity: MuBench]` `[example: transcription model referred to MuBench]`
Sierra released **τ-bench (Taubench)** — an eval for a few agentic use cases — plus others. Why publish?
- "We have a research team, and it's very exciting when you're building something to also think about how other people could use it." Sierra has "benefited just from all of the contributions to open source — our knowledge engine runs on open models that we've fine-tuned."
- Sierra knows a lot about "what it takes to build a good voice agent… knowledge retrieval… tool calling and following process… transcription."
- **The "τ cinematic universe"** (four areas, maybe another): **τ-voice**, **τ-knowledge**, **τ-bench**, and **MuBench** (the multilingual transcription benchmark). "The first τ-bench was a lot more popular than we expected… people trust us to say what good looks like in this space." Also **Tau Squared** / **τ² (the SQL)** was "a hit." "It's very path-dependent on τ-bench being a hit and then us deciding, okay, let's do more of this."
- Ancillary benefit: "causing us to think about these problems in a very principled way, from the first principles of what good looks like — and then we can evaluate our agents that way."
- **Usage:** "Most of the benchmarks we use to evaluate *providers* more than to evaluate agents." Example: "a really exciting new transcription model came by the office… we were able to say, this looks really exciting, but we'd like you to run it against MuBench." "The reason we discover that this model works really well when there's silence in Northern United Kingdom, but this other model works really well when there's speech, is because of things like MuBench." Internally, **Simulations** "is the main way we eval the actual agents going to production" — "too customer-specific to rely on something as general as a benchmark."
- **How benchmarks are created:** "a mix of all three" — internal work (especially "in the zero-to-one phase, figuring out the right shape of the data"), external companies (who "often want to see some number of examples from you"), and synthesizing data "when scale matters, especially if you can do it in a reliable way." Harder "for something like transcription, where audio synthesis might be already in the training set of the transcription model"; "for things like text, it's easier."

## UX & generative UI `[topic: generative UI / multimodal]` `[distinction: airline input vs. retail discovery UX]` `[example: 12-letter hyphenated name typed during a call]`
"One of the things pretty underrated in building agents is UX."
- **Airlines example:** "when you're checking in for a flight, if you have a hypothetically **12-letter last name with a hyphen** in the middle and a first name that's hard to spell, then it might be helpful to type that in while you're on the phone." "In industries like airlines [there's] appetite for multimodal experiences, especially when there's a lot of reservation retrieval or input."
- **Retail example:** "really polished UI around product discovery and around recommendation moves the needle."
- Sierra's differentiation: going deep with customers to learn "what does it mean to build an amazing retail discovery experience… versus what does it mean to build a great airline check-in experience or flight-disruption experience — to the degree that can be great. It can be not terrible, I guess." "One reason vertical companies have been pretty successful lately is that understanding the contours of each industry and each company really makes a difference."

## Outcome-based pricing `[topic: outcome-based pricing]` `[distinction: high-value outcomes vs. commoditized lookups]` `[example: sell a car / membership vs. knowledge lookup]`
"Maybe the number one operational/business reason Sierra has been successful — it aligns the incentives between our company and our customers."
- Zach's "cheeky" phrase: **"if you don't understand the value of outcome-based pricing, your outcomes are probably not that valuable."** "When you're delivering $100 outcomes and you get to keep a portion of it, everyone wants to row in the same direction. It cuts through all of the prioritization and decision-making and resource allocation that often will cloud enterprise partnerships."
- **Where it applies / doesn't:** "It will become the norm for companies doing differentiated high-value activities. If your product feels more like a commodity, you'll see more usage-based and seat-based pricing because it's simpler." **Knowledge-based lookups** ("just question answering") are "a little bit more that way" — "not an area where you'd have a high premium for an outcome." But "making a sale on a membership or selling someone a car — that's a really big outcome." Sierra sees things going toward "intra-conversation outcomes" and also "the moments that matter across the customer lifecycle… on top of our Agent Data Platform."
- **Is pricing customer-specific? How many templates?** "It really depends on the value… it sort of has to be" customer-specific.
  - Complex case: "troubleshooting very complex setup to a device… you have to try **15 different things**, and the average conversation might take **20 turns**," with very high context-engineering cost.
  - Simple case: "resetting the signal on your TV — very quick and easy — or checking your balance with the bank." "One outcome is very valuable and drives a lot of loyalty, and one outcome is somewhat commoditized."
  - Magnitudes: "some cases where there's an outcome that's **tens of dollars** in terms of the money the agent would earn… and some cases much, much lower."
- **Differentiate within one customer?** "There are cases where we differentiate and we're not dogmatic about it." Often "the benefits of having our incentives aligned are so high that it's not worth negotiating every detail of what counts for what. It evens out over time… contracts aren't infinite and you want a really high renewal rate." "You can get really pedantic about the engineering of specific outcomes… but you're missing the forest for the trees" — "most customers are eager to find something simple that we all understand that feels fair."
- **Why isn't there more outcome-based pricing yet?** "Probably a bit of both" — (1) "a lot of products, as models have improved, find themselves more similar to what you could just buy tokens and create," and (2) "we're very early here." If forced to choose, "the second one is more important and there will be a lot more of this." Analogy: "the same way someone doesn't care how many hours I work as long as I produce good new products — that will become true of agents." Future: "a mix of building agents in-house on platforms like **LangGraph**, and also buying products like Sierra to build agents on."

## Forward-deployed agent builders — the persona `[topic: agent-builder hiring persona]` `[entity: Aria]` `[entity: Vijay]` `[example: Formula One vs. Hyundai Kona]` `[example: AI-native interview]`
Sierra is famous for its **forward-deployed engineering / agent-builder** approach. Zach's own path: joined Sierra "**about two and a half years ago** — my first B2B job ever. I'd only worked in consumer products." He loved building consumer products ("I could imagine my friends or parents using this") but "never really loved growth… figuring out how to drive a couple percentage points of attention or usage." At Sierra "I love enterprise sales. I got a tattoo" [rhetorical emphasis, kept as said]. Caring about each customer individually ("one customer is upset — I'm going to call them right now and find out why") felt empowering "in a way where building for a **billion users on Google search**… you couldn't listen to each user and help them." Sierra customers "have gotten promoted in their organizations — they're building careers because of the agents they built on Sierra."
- What he also loves: "the end user of a Sierra agent is still a consumer in the vast majority of cases." "Pretty rare to have a product that needs to be consumer-grade… but where you have the enterprise sales process of building trust, solving problems, discovering value and delivering it." The people who appreciate both — **"the customer obsession and the craftsmanship"** — do very well.
- **Coding-agents change what matters:** "Deep customer intuition — **GPT-5.5** doesn't really have that agency, the ability to say 'why can't I do this?'" One engineer with high agency has a status message: **"why not today?"**
- **"Faster car needs more pit stops" analogy:** "a **Formula One** car needs to get its tires changed more often than my **Hyundai Kona** — it's driving faster, burning more rubber." Similarly, "coding agents have allowed us to write code a lot faster and even review it faster now. But certain things like **product judgment and customer intuition are therefore actually needed more often, not less often**." People who bring that themselves "are in this amazing loop of moving fast"; where it's "one person's job to bring that and another person's job to do engineering, they need even tighter collaboration, more daily stand-ups." Host agrees: "product is becoming the bottleneck because it's so easy to code… but that doesn't mean you should."
- **Who fits best — product people or engineers?** "We're still figuring it out. People that have done **both** roles are often successful." Head of engineering **Aria** [also transcribed "Arya"] "has been a product manager in the past"; "a number of engineers have been product managers." Important skills: "knowing how to talk to customers — not just what to say in front of a customer, but how to find your way into the right conversations," high agency, strong communication "so product isn't the bottleneck anymore," plus "systems thinking and architecture design." "If you've not been an engineer before, it can be difficult — the multidisciplinary approach is more important than ever."
- **Zach's "very much in beta" rubric** for the role: **customer intuition, agency, product judgment, technical depth, communication, intensity** ("you need to be really locked in when driving a Formula One car"), and **leadership** ("when there's more activity going on, the ability to draw it into the correct direction").
- **How do you interview for agency?** (Host notes the previous episode's guest named the same trait, "agency," and was asked the same question.) The most concrete change: "we have this **AI-native interview**" (Host: "you wrote a great blog on it the other week"). Credit: "it's **Vijay** and **Arya** and our engineering leaders." It "involves building a product end-to-end over the course of **a few hours** and then reviewing it with a team." "You can see what people think is off-limits or what's their job and what's not… and if they're able to find opportunities that you'd have thought were out of scope, bring them into scope, and build great products on top of it — you kind of see agency." "You see they have a sense that a lot is in their control." "Coding agents bring so much more into the locus of control… and if you appreciate that, it comes through in that AI-native interview."

*Sign-off (removed per skill; logged for completeness): "Thanks for listening to Max Agency. If you liked this episode, leave a review and subscribe. Send feedback or questions to MaxAgency@Langchain.dev."*

## Examples & case studies
- **Airline lifecycle (Zach's dog):** browse → book → seat → add pet in cabin → delay/cancel → bags — illustrates Sierra spanning sales/service/loyalty across the customer lifecycle.
- **Redfin:** Redfin.com AI search is a Sierra agent under the hood, returning listings and conversing; also available in ChatGPT — proof Sierra agents can be ChatGPT apps via MCP.
- **Northern-UK accent transcription ensemble:** one model has highest quality but hallucinates during silence; run two in parallel — trust the silence-claiming model on silence, trust the other otherwise. Point: modularity/ensembling beats single-provider.
- **Sales offer presentation (Agent Data Platform):** structured data knows the right offer; LLM makes presenting it natural and context-weighted — vs. stilted previous-gen AI.
- **GPT-4.0 audio "last mile":** Sierra ran its full pipeline, then piped input audio + prompt context into the audio model for the last mile — early voice-to-voice wiring.
- **Silero + trillion-parameter imbalance:** ~50 lines of Python (Silero VAD) deciding *when* to speak vs. a trillion-parameter model deciding *what* — motivates think/listen/talk parallelism (~50/50 in humans).
- **Hawaiian Airlines memory recall:** remembers pet-in-cabin, aisle-seat preference, Starlink in-flight internet usage — memory raised resolution/conversion metrics.
- **Cold Stone Creamery free birthday scoop:** illustrates builder-specified memory ("remember birthdays") as brand-loyalty lever.
- **"Read five, not 10,000" (Monitors):** monitors flag conversations so a CX manager reviews five instead of 10,000; verification cascades yield three-to-four-nines reliability.
- **New transcription model → MuBench:** a vendor pitching in the office was asked to run against MuBench before Sierra got excited — benchmarks used to vet providers.
- **12-letter hyphenated name typed on a call:** motivates multimodal input UX in airlines.
- **Device troubleshooting (15 things / 20 turns) vs. TV signal reset / bank-balance check:** high-value vs. commoditized outcomes justify customer-specific outcome pricing.
- **Formula One vs. Hyundai Kona:** faster car needs more pit stops → faster coding needs more product judgment/customer intuition.
- **AI-native interview:** build a product end-to-end over a few hours, then review with a team — reveals candidate agency and locus of control.
- **Black Friday / Cyber Monday load tests:** retail spikes ("billions of conversations" at annualized rate) drove multi-provider capacity resilience — capacity, not cost, as the RL/multi-provider motivator.

## Named entities
- **Sierra** — customer-experience / full-engagement agent platform; works with most of the Fortune 20, ~40–50% of Fortune 50 / Fortune 100.
- **Zach Renault Wadeen** [name as transcribed] — head of product at Sierra; guest; former consumer-product PM; joined Sierra ~2.5 years ago as a forward-deployed agent PM.
- **Harrison** — host of *Max Agency*; from **LangChain** (self-referenced "at LangChain").
- **Max Agency / LangChain** — podcast ("the best agents… built by builders like you"); contact MaxAgency@Langchain.dev.
- **Ghostwriter** — Sierra's agent-building agent (like Codex/Claude Code); edits journeys directly, proactively suggests fixes.
- **Explorer / Explore** — Sierra's long-running deep-research analysis agent over customer data.
- **Journeys** — Sierra's declarative no-code layer / DSL; compiles isomorphically to Agent SDK code.
- **Agent OS** — base layer holding the model "constellation."
- **Agent SDK** — code-based orchestration/context layer; Sierra's original foundation; reinvented 2–3 times.
- **Agent Studio** — Sierra's platform that the converging shared harness is expert at using.
- **Linnaeus, Darwin** — internal Sierra systems/models referenced re: the constellation / post-training.
- **Deep agents** — a new LangChain package, not in model training data.
- **LangGraph** [transcribed "Lane Graph"/"Langgraph"] — LangChain framework; heavily in training data; Anthropic models recommend it.
- **Redfin** — real-estate site; AI search powered by a Sierra agent; also a ChatGPT app.
- **Sirius XM** — in-car streaming radio; early Sierra voice customer; high phone volume.
- **Hawaiian Airlines** — memory example; offers Starlink in-flight internet.
- **Starlink** — satellite internet used by Hawaiian Airlines.
- **Cold Stone Creamery** — birthday free-scoop brand-loyalty example.
- **Figma** — named (with Claude Code) as a comparison anchor for the kind of place you go to build things.
- **Sentry** — dev-tools provider exposing an "ask the agent" endpoint alongside APIs (host's example).
- **Shopify** — analogy for using a platform to present products well to browsers/agents.
- **Alexa** — prior voice assistant; host/guest didn't shop via it.
- **ChatGPT / ChatGPT apps** — OpenAI product; apps rely on MCP servers; Sierra agents can be ChatGPT apps.
- **MCP** — protocol; Sierra agents can be MCP client and/or server.
- **Agent-to-agent (A2A)** — protocol Sierra agents support.
- **Claude / Claude Code / Claude Cowork** [transcribed "Cloud"] — Anthropic products; Claude Code as harness comparison.
- **Codex** [transcribed "Codecs"] — OpenAI coding agent.
- **Gemini** — Google model class used by Sierra.
- **OpenAI, Anthropic, Google** — model labs; specialties: OpenAI (consumer→enterprise), Anthropic (coding), Google (consumer).
- **GPT-4.0 audio** — early exciting audio model used for "last-mile."
- **GPT-5.5** — frontier model class; example of a huge training run; "doesn't have that agency."
- **GPT-2** — what "AI OGs" felt about earlier.
- **GPT-12** — hypothetical future model ("just ask GPT-12 to make that model").
- **Mythos** — a model produced by a very large training run (tens/hundreds of millions of dollars).
- **Opus 4.5** — Anthropic model that surprised Zach "late last year."
- **Silero** — most popular voice-activity-detection library (~50 lines of Python).
- **Thinking Machines Labs** — did a "really cool" voice demo.
- **OpenAI Realtime** — voice-to-voice; "up to 2.5"; three big real-time launches this year.
- **PCI DSS Level 1** — payment-card certification Sierra achieved.
- **QSA (Qualified Security Assessor)** — certifier for Sierra's PCI compliance.
- **τ-bench (Taubench), τ-voice, τ-knowledge, MuBench, Tau Squared / τ² (SQL)** — Sierra's open benchmarks ("τ cinematic universe").
- **Agent Data Platform** — Sierra's structured+unstructured data / memory platform; launched early November.
- **Simulations** — Sierra's customer-facing agent-eval product (personas, background noise, voice/chat/languages).
- **Monitors** — always-on per-conversation evaluators.
- **Hyundai Kona / Formula One** — pit-stop analogy vehicles.
- **Aria / Arya** [both spellings in source] — Sierra head of engineering; former product manager; helped build the AI-native interview.
- **Vijay** — Sierra engineering leader; co-built the AI-native interview.
- **"Dowdy"** [transcribed; likely a named AI figure] [flag: attribution inferred] — host's source for "whenever you think the model's too dumb, the model's actually too smart."
