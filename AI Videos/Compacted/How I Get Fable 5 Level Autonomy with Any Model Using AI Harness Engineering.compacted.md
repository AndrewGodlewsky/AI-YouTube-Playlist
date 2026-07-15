# How I Get Fable 5-Level Autonomy With Any Model Using AI Harness Engineering

## Metadata
- **Source:** Jordan Erb [correction: transcribed variously "Jordan Herbs," "Jordan Herb's," "Jordan Erb's"] [flag: attribution inferred] — creator behind the "sovereignpreneur" brand and the AI Captain's Academy; YouTube commentary channel on sovereign AI usage
- **Participants/speakers:** Single narrator (the creator); includes quoted output from his AI agents (Claude Code / Opus) presented as on-screen text
- **Original format:** Transcript (video walkthrough / screen demo)
- **Content type:** Explainer + live demo (build-along)
- **Key topics:** Agentic harnesses ("rigs"), the AI agent loop, model-vs-harness separation, multi-agent orchestration in the `.claude/` folder, sub-agent context isolation, frontier-build/open-source-run strategy, AI sovereignty against "rug pulls"
- **Named entities:** Fable 5, Opus, Opus 4.8, GPT, GPT 5.5, Gemini, Claude, Claude Code (also said "Cloud Code" / "Claude app"), Codex, Anthropic, LLM, MCP/MCPs, goose, Odysseus, Venice API, Cheddar Fox / Scott Graham, Safe Agentic Workflow, SAFe (scaled agile framework), Hardik Punja [correction: transcribed "hardic punja"] (stop slop skill, GitHub), GitHub, Substack, ConvertKit / Kit, VS Code, open code (OpenCode), Cursor, Apify, Netlify, Supabase [correction: transcribed "superbase"], DataForSEO [correction: transcribed "data for SEO" / "data CO"], Archives.gov, Coldcard wallet [correction: transcribed "code card wallet"], Tommy (ghostwriter), El Salvador, sovereigntyatlas.com (Sovereignty Atlas / sovereignty directory), AI Captain's Academy (also said "ACT's Academy") [flag: attribution inferred]
- **Concepts/frameworks introduced:** Agentic harness (a.k.a. "rig"); the AI agent loop; "an agent = a model + a harness"; brain (intelligence) vs body (harness); "build with frontier, run with open source"; teacher mode (Odysseus); the sovereignty filter ("swap the brain, keep the body"); the four-tier sovereignty stack / sovereignty ladder; harness anatomy (context / tools / verification / done-check / memory); `.claude/` folder anatomy (agents, skills, commands, hooks, CLAUDE.md); sub-agent context isolation

## Contents
- **Hook & premise** — Fable 5 got pulled; own the harness so you never depend on any one model.
- **The Fable directory anecdote** — what he built hours before Fable was pulled.
- **What an agentic harness is** — the rig that keeps the building loop going.
- **The AI agent loop** — read, pick tool, run, check, done?
- **Model vs harness (brain vs body)** — agent = model + harness.
- **Two problems with the model hiding inside the harness** — you rented it; you have no leverage.
- **Build with frontier, run with open source** — cost/quality/privacy strategy; Venice API.
- **Your job moved up** — strategist/director, AI does the labor.
- **Stealing a good harness** — Scott Graham's Safe Agentic Workflow, 11 agents, SAFe.
- **Live harness #1: the content repurposing forge** — anatomy walkthrough inside Claude Code.
- **The `.claude/` folder + knowledge base** — context, agents, skills, commands, CLAUDE.md.
- **Sub-agent context isolation** — why fresh context windows and token limits matter.
- **Swapping the brain (OpenCode + Venice)** — running the same rig on open source.
- **CTA: AI Captain's Academy harnesses** — lead getter, funnel builder, content forge.
- **The forge's output** — Substack, newsletter, X thread, blog, ghostwriter UI.
- **Live build #2: building a harness for the Sovereignty Atlas directory** — from scratch, interview, autonomy choice.
- **Running the new harness** — handoff prompt, refresh research, FAQ seeding, guide writing, reviewer strictness.
- **Results & verification** — new guides live, FAQs added, voice standard.
- **TLDR / recap.**

## Hook & premise `[topic: owning the harness vs the model]` `[entity: Fable 5]`
Fable 5 was "one heck of a model." Then it got pulled. The pitch: if you know how to build a system that makes any LLM perform at that level, you never have to worry about chasing the next AI breakthrough, or a company or government "rug pulling" you, ever again.

He encourages subscribing because "this type of sovereign AI usage, like the real foundations of AI," is his channel's focus. His stance: no one should be dependent on "the shiny objects, the next big hyped tool, the next big hype model." You should know how to use this intelligence from the ground up — so "when the rug gets inevitably pulled out from under us and we lose the best model ever, we're not completely screwed."

Video roadmap: (1) introduce what an agentic harness is; (2) show one of his in action live; (3) build one from a template or by simply prompting the AI to do it; (4) tips on getting started. Goal: "long horizon creative autonomy without Fable 5 — plug in any model you want."

## The Fable directory anecdote `[topic: what Fable built before it was pulled]` `[entity: Fable]` `[example: 240-listing directory]`
"Just a few hours before Fable was pulled," he built a **240-listing directory**. Fable:
- came up with the SEO/AEO strategy,
- scraped the whole web,
- created the entire architecture and infrastructure of this "sovereign individual-minded directory,"
- categorized things, and made an "LLMs" [i.e., an LLMs.txt file].

His point: "we don't actually need Fable to do long horizon autonomous work. Opus, other models are all intelligent enough. What you need is a good harness."

## What an agentic harness is `[topic: harness definition]`
"An agentic harness is the rig that keeps the building loop for an AI going." When you can build your own harnesses, you're less vulnerable to rug pulls "due to a government or a company or whatever it might be next." He'll set one up in this video to keep building his directory, "because I can't use Fable anymore."

## The AI agent loop `[topic: the agent loop]` `[script: agent loop]`
What an AI does when building/acting as an agent:
> Read what the prompt is → pick a tool → run the tool → check it → find out if it's done or not → either start over or move on to the next thing.

"That is what the AI agent loop looks like." Later restated as the core loop every sub-agent runs: **"Read, pick tool, run, check. Are we done? Yes or no?"** — and it just keeps going.

## Model vs harness (brain vs body) `[topic: agent = model + harness]`
Unpacking the pieces:
- **The AI / the LLM = the brain** (the intelligence), sitting "in the middle."
- **The harness = the body, the fingers, the arms** — what it needs to actually get good work done.

Harness components:
- **Context** — like a knowledge base.
- **Tools** — MCPs or using the terminal.
- **Verification systems** — for checking that the work is good.
- **Done-determination** — systems for deciding whether the work is done.
- **Memory** — what actually happened and what needs to be next.

"In essence, an AI agent is really a model plus a harness." This matters because **Fable was the model**. The reason Fable was so good is that **Claude Code (or the Claude app) is the harness** that makes the agent so good. So when you don't have Fable, you can recreate this yourself — "and in some cases even make it better."

A good harness runs with any model: GPT, Gemini, Claude, and — "perhaps most importantly" — open source models. The model probably won't run on your local machine yet, "though it might be able to, especially maybe a year from now it might be completely normal that we run harnesses on our machine." He's been using **goose** a bit with local models and **Odysseus**, "and we're getting to a point where this is gonna be a thing." For now: "while we're renting the intelligence, probably, we can own the harness" — which he also calls a **rig** ("that's what we call in the ACT's Academy" [i.e., AI Captain's Academy] [flag: attribution inferred]). "You can own the rig, which is like the software, the body, the robot that you can plug the intelligence into. And if you can own that, then you're not as fucked when the government tells Anthropic to shut down its model."

Restated later: "You can still plug a weaker brain into a great harness, and it'll still ship and it'll still do a pretty good job the better your harnesses. You could have a genius brain, but no harness, and it's still just gonna be a chatbot. It's not gonna do anything." It needs agentic capabilities to do stuff.

## Two problems with the model hiding inside the harness `[topic: rented model risk]` `[entity: Opus 4.8]`
Framing caveat: letting the model "hide inside the harness" isn't exactly what Fable was, "but for the sake of the metaphor, let's go with it."

1. **You rented it.** Maybe it's not Fable 5's intelligence that made it impressive — "obviously, **Opus 4.8** could have made that directory." The harness, **Claude Code** (which Fable 5 "was designed to really use and maximize"), was the body for Fable. Opus can still use Claude Code, "it's just not gonna be as good with it unless you set it up to be as good as it can be." If the model lived inside Fable and you rented all that, then once it's no longer available, "it's gone."
2. **You have no leverage when it's not yours** (the main point). You want to know how to build these things to plug in any model — local, remote, whatever — "so the next time a big black swan event happens, you're not screwed over." "The agentic harness is your ticket to running powerful AIs without worrying about where the intelligence is coming from."

Aside: In a previous video he mentioned **Odysseus** — "a great workspace. It's not quite a harness in the same sense we're talking about here." Here he means being able to "one-shot entire projects, long horizon autonomous creative work."

## Build with frontier, run with open source `[topic: frontier-build / open-source-run]` `[entity: Venice API]` `[entity: Odysseus teacher mode]`
His long-standing advice in the AI Captain's Academy: **build your tools, workflows, pipelines, and harnesses with frontier models, then execute with open source.**

Why: with frontier models (Opus, GPT, Gemini) "it's gonna cost more, but it's gonna do a great job." Example: in **Odysseus** there's a **teacher mode** that "will call a frontier model to create a skill or procedure that the open source model just doesn't do well." Once you have a quality harness built by frontier models, "not only is it yours, but now you can run cheaper, more economical open source models, either local or remote, and get better privacy and save money and get really good results because the harness is really good."

He uses the **Venice API** for his harnesses "because I can call frontier models and I can call open source models, and I can choose for which task am I gonna need which model" — either to save money or to get the best performance for that specific task.

## Your job moved up `[topic: human role shift]`
"AI writes the code now, it makes the things for you... Your job has moved up. You are now the strategizer, you are the director. The AI does the labor." The rig/harness is what makes that labor produce consistently: "You want good quality, you want to make sure you don't have to babysit it." Once the harnesses are created, "you plug in whatever the input is, in my case, like a transcript."

## Stealing a good harness `[topic: don't start from scratch]` `[entity: Scott Graham]` `[entity: Safe Agentic Workflow]` `[example: SAFe 11-agent dev harness]`
You don't really need to start a rig from scratch. Claude Code and Codex know how to do it, "but I actually recommend stealing a good one."

His example is from **Cheddar Fox — Scott Graham**, who "was on the channel a while back to introduce these and changed my whole life learning about these." It's the **Safe Agentic Workflow**, for development. "We're not gonna need something for all cases that is this crazy, but you could use a harness like this to build software." It's the **SAFe (scaled agile framework) methodology adapted for AI agent teams** — "you could use it for any kind of team."

Inside this harness: **multiple agents in a team — in this case, 11 agents.** "They all do different things, they all have skills, they all are triggered based on hooks or the main orchestrator agent calling them." He disclaims: "I am not a full-on developer... so I'm not gonna get too deep into this." Mental model: "you have all these skilled agents on your team that know what they're doing and have a full fresh context window to do it."

## Live harness #1: the content repurposing forge `[topic: harness in action]` `[entity: Claude Code]` `[entity: Opus]` `[entity: GPT 5.5]` `[example: content forge run]`
He shows a harness running live inside **Claude Code**, in his brand knowledge base. It had been running for **seven and a half minutes**. It has "a bunch of phases" — it takes a transcript from a video or conversation and turns it into all kinds of content:
- makes images,
- makes a Substack draft,
- makes a ConvertKit draft,
- reviews it all,
- calls different models to do it: "it uses **Opus** to write, but then uses **GPT 5.5** to review what was written and make sure it fits all the brand guidelines,"
- and then makes videos.

"This just goes on for as long as it needs to, and it creates whatever I set it up to create. You don't have to be a developer or a fancy engineer person to be able to use something like this."

**The accidental-close moment:** He accidentally closed it. "It was at about 21, 22 minutes. So it's gonna keep going now — it's gonna start over. But if I hadn't closed it by accident, we'd be at over 22 minutes now without needing any input by me."

**Send-message / spawn-agent detail:** "Send message isn't available as a tool here. I'll spawn a fresh agent for the cycle." For the next part, the sub-step needs the **send message tool**, but the main agent can't use it — "it has to spawn a new agent that does get access to that tool." The spawned sub-agent's brief (quoted on screen):
> "You are the repurpose threads agent, revision cycle two on the standalone tweets only. Read this file and then reread the skills — thread writer, voice standard, and stop slop — and make sure that it's good."

"So it's got its constraints here, it has its job."

## The `.claude/` folder + knowledge base `[topic: harness anatomy in the .claude folder]` `[script: agent system prompts]`
His workspace is the **"Jordan Herbs brand workspace"** [flag: attribution inferred — brand name transcribed inconsistently]. Part 1 is the **knowledge base (the context)**: it contains everything about "who you are, who I'm making videos and content for, how I talk about things, my glossary (**sovereignpreneur**), the **sovereignty ladder** (which you saw in the directory), my brand positioning, what is my brand, who do I speak to, what am I writing about, the thesis, my voice and tone" — plus frameworks, sub-projects, and his domain. "So whenever I open up an agent in this folder, I can literally just say, 'hey, update my website with this,' and it has everything it needs and it knows what to do." "That is a crucial part of a solid harness and AI agent. It needs to have its knowledge base."

Then the **`.claude` folder**, where agents get spawned. Main agents include **blog writer, content ideator** — each with a system prompt. The **content ideator** system prompt (quoted):
> "You generate content ideas for the sovereignpreneur brand across all formats and map them to the four-tier sovereignty stack. First, read the thesis, then read the four tiers, then read the positioning document."

Nested structure: inside the **content folder** there's *another* `.claude` folder with `agents/repurpose threads`. That agent "produces X content from a transcript analysis." So the main folder has its agent system prompts, and the content-repurposing folder has its own.

**Skills:** a **newsletter writer skill** that "knows how to write like me" and says to check the voice-and-tone document "to write like Jordan." A **stop slop skill** — "props to **Hardik Punja** on GitHub for creating this" — essentially "make sure it doesn't look like AI." The content folder itself has no skills ("it's actually pulling the skills from" the parent) but does have **commands**. The **repurpose command** (quoted):
> "Repurpose a transcript into a full Jordan Herb's brand content package."

"This is basically what the whole orchestrator agent is following in this harness workflow, and that's what keeps it on track."

**Hooks + CLAUDE.md:** In the Safe Agentic Workflow you also have hooks, commands, agent skills, and even a CLAUDE.md. "It's also called agents.md in Cursor." The CLAUDE.md "gives the context for the conversation to your main agent." His CLAUDE.md (quoted intent):
> "This is the Jordan Herbs brand workspace. Open this folder when working on anything related to the brand."

It lists all the folders and points to files (visual generation workflow, plain language standard, voice rules) so the agent "doesn't actually have to load every single file. It already knows in the beginning... when you're looking for brand-specific skills, go here; when you're looking for the content repurposing harness, open this." So when Claude Code opens on the command line in **VS Code**, it automatically knows: "Jordan provided a transcript, so let's run the multi-format content repurposing harness."

**Timing update:** "Like I mentioned earlier, we're at 21 minutes. We're now approaching 30 minutes here with no interaction from me, aside from when I closed it by accident."

It runs code and touches skills — e.g., an **`image gen.sh`** script. The image-gen prompt uses "my colors based on the brand," which live in "Jordan Herb's KB" under design → design system ("the Jordan Herb's visual design system").

## Sub-agent context isolation `[topic: why fresh context windows]` `[topic: token limits]`
"This whole harness knows where to look for all the data without having to overwhelm a single agent. Because if one agent were to load all these documents, it would take **hundreds of thousands of tokens**. And you only have a **million token context limit**, and your quality gets worse the more tokens that are used."

So the main agent only loads what it needs. Otherwise it spawns an agent, gives it the system prompt ("hey, you're the content ideator, start doing this; here's what you do, and here are the documents you're gonna need"). Example: the **content ideator** needs to read the thesis file, the sovereignty stack file, the positioning file, the glossary file, and the ideation protocols — "quite a bit. But at least it takes place in a subagent conversation, a fresh new context window, so it doesn't clog up the main one," which is just ensuring quality.

**Reviewer handoff example:** After (say) the **image generator agent** generates assets, another agent comes through. If a thread was written, the **voice reviewer agent** comes through "in a new conversation, doesn't know anything about the past," and the main agent gives it a system prompt (quoted):
> "You're the voice reviewer. First steps: check out the voice standard skill, the stop slop skill, the messaging document, voice and tone."

So it learns Jordan's brand — "how you write, how to not write" — then checks what the last sub-agent wrote (a conversation it has no context of) and makes sure it's good. "And then here is the return format. You're gonna give a report." That report goes back to the main agent, which decides whether to continue. **"And that brings us back to the loop. Read, pick tool, run, check. Are we done? Yes or no? And then it just keeps going."** "Essentially, every sub-agent is running in this loop in some way, shape, or form."

## Swapping the brain (OpenCode + Venice) `[topic: swap brain, keep body]` `[entity: open code]` `[entity: Venice]` `[example: same workflow, open-source model]`
"We're running everything right now through Claude Code in Opus. But the great part is, once this is built... I can open this folder in **open code** using an **open source model via Venice**, and I can run the same workflow, and it will do pretty much the same job — just with a different intelligence model behind it. So if Claude Code ever rugs me and I can't use Opus anymore, I have a rig that I can just plug in my custom intelligence to. So the model is rented, but the rig itself — the harness — is owned."

"This is the **sovereignty filter**... it's in the framework in my knowledge base. **You can swap the brain but keep the body. You own the body. You are the sovereignpreneur here.**"

## CTA: AI Captain's Academy harnesses `[topic: prebuilt harnesses]` `[entity: AI Captain's Academy]` `[entity: Apify]` `[example: lead getter]` `[example: funnel builder]`
In the **AI Captain's Academy** there are "a bunch of agentic harnesses for solopreneurs to kickstart your next venture, especially if you're trying to sell AI":
- **Lead getter** — uses **Apify** to scrape the web and find leads; verifies contact info; finds specific pain signals; even creates a hook for your cold email.
- **Funnel builder** — helps build a funnel (with a short explainer video, step-by-step). "In this case, it'll help you with a client. You could also use it for yourself." You run an audit on a website and it runs a **10-agent pipeline**: web crawler; API caller (to call free APIs for metrics about the website); finds competitors; analyzes AEO; strategizes for SEO; writes a report; designs the report; builds the report; reviews the whole design; writes a cover letter; then validates everything with quality review. Then you email the client: "I made you this AEO audit. This is free, but if you want the big one, it's **a few thousand bucks**."

"We have all these rigs in here, they're all harnesses, and they're free. It's a **seven-day free trial** — come in here and steal them, and then you can leave. It's all good."

## The forge's output `[topic: content forge deliverables]` `[entity: Substack]` `[entity: ConvertKit / Kit]` `[example: "Premature freedom" content package]`
Back to his **personal content forge** (the same harness). It finished:
- **Substack draft** created — titled **"Premature freedom."** Tagline: **"I built the dream, then gave it up on purpose."**
- A **newsletter draft** — but "it sent it to the wrong place. That's interesting."
- It "baked for **16 more minutes**." Total run: "about **35, 37 minutes** to run through everything."
- **YouTube metadata** — titles, description, chapters — "even though this is not a YouTube video yet." (He normally runs it with the YouTube transcript; "this time I ran it with the transcript from before.")
- An **X thread with images** — "images that weren't generated. Oh, there were images. Okay — generated images on brand."
- The **blog post**, the **emails**, the **newsletter**.

His follow-up action: "I'm just gonna say 'fix that part of the harness so it doesn't happen again.' And then **git push**. The harness is fixed." It sent the newsletter to **ConvertKit** — with the (mis-)variant title **"I built the dream, then move to a suburb on purpose."** "Yeah, it is kind of weird what I did with my life."

**Ghostwriter UI (the coolest bit):** On the web, "premature freedom" appears. "Oh, it didn't pass the test." This is the UI for his **ghostwriter** (another channel video) — "because I like making the content, but I don't like posting it." It surfaces: the X thread (copy or edit), the blog post, an on-brand image, the newsletter (the one just seen in Kit), and all YouTube metadata (inaccurate "because this isn't actually a YouTube video like it normally is"), plus a checklist of everything. The ghostwriter, **Tommy**, "can mark things as posted, and it all syncs to GitHub." "That's the Jordan Erb's content repurposing system — a harness in action... repurposing your content without needing a hundred different subscription platforms or a big team."

## Live build #2: building a harness for the Sovereignty Atlas directory `[topic: building a harness from scratch]` `[entity: sovereigntyatlas.com]` `[entity: DataForSEO]` `[example: directory content harness build]`
How to get started: **first, copy something already made.** With the Safe Agentic Workflow, "you could copy the URL (there's a link below), and then in your IDE or even **open code** (the desktop app I've been becoming a fan of lately), start a new session and say: 'let's build a harness based on that URL. I want it to do X and Y and Z. Let's talk about it.' Then shift into **plan mode**, and get started." The AI will then advise whether to duplicate/clone it or "just take the ideas and build our own thing — every model is probably gonna have a different opinion on that."

**His actual build (no GitHub URL this time):** On **sovereigntyatlas.com**, he noticed his **DataForSEO API key** wasn't being called as expected. He asked: "Run an audit. What's going on with our SEO? Was the strategy made correctly or not?" It said it basically was, but **Opus** came back with fixes "to fix the schema and make it better." His recommendation options from the AI: "(a) seed the listing facts, (b) deploy the schema fixes now, or (c) build." He wanted all of it, "but efficiently — build a harness for these common tasks of adding new content and ensuring that the schema and everything matches and fits the directory's strategy most optimally." Then plan mode: "Let's talk about it. Sub-agents, skills, etc."

Claude's response (quoted):
> "That's a great instinct. The work I just did by hand is exactly the type of repeatable workflow that should be a harness."

Rationale: this saves tokens and time long-term — "next time I want to add new FAQs or new pages, like the homesteading/libertarian pages, it'll just run through the harness and won't need to ask me any questions, and won't need to waste a bunch of tokens figuring it all out."

**The interview (Claude's questions → his answers):**
- "Which content workflow should the harness cover? This determines how many commands and agents we build."
  - Seed frequently asked questions on listings → **yes**
  - Add a new listing → **yes**
  - Write a new guide → **yes**
  - Refresh research and audit → "**Sure, why not?**"
- "How autonomous should the pipeline be? Where does a human gate it?" The recommended option: "the agent researches, drafts, and reviews the voice; the orchestrator presents the final artifact for my approval before it touches seed files or the DB." His choice: **"fully autonomous, because I'm pretty confident with Fable's original work."**
- "Where should the harness live and how should content reach production?" → answered.

Because he skipped human approval, it uses "automated quality bars that make autonomy safe, which is probably smart." Aside: "Even this safe agency workflow — this is enterprise-grade AI stuff. These harnesses are how you go from novice amateur AI slop to really good quality." He notes he reviews before posting: "Even the atlas, I went through most of it before I put it online, and I was like, 'holy moly, this is so good'... I know most of it's accurate because I'm familiar with most of it." Caveat: he still hasn't reached that point with blog posts, "and that's probably a good thing because they're supposed to be coming from me, a human, but they are a good starting point."

**Build result:** "A fully autonomous content harness at `Sovereign Directory` plus Claude." The `.claude` folder has **agents** and **commands** to: add an FAQ page (schemas to listing/pages); add a listing "with the correct running [correction: transcribed "running"; likely "ranking"] and trust label" [flag: attribution inferred]; write a guide in Jordan's voice targeting a keyword cluster; refresh demand data; run the SEO/AEO audit. **Two open items** flagged for the human:
1. Populate the **Netlify build hook URL**.
2. Confirm the harness can reach the **Supabase production connection**.

"So want me to commit the harness or take it for a real spin?" → "Yes, let's do that." To make sure it does it right: "write a handoff prompt to start in a fresh conversation."

## Running the new harness `[topic: running the harness in a fresh session]` `[topic: reviewer strictness]` `[script: handoff prompt]` `[example: refresh research + FAQ seeding run]`
**Why fresh conversation:** "When you run a harness, you generally want to make sure it's in a new conversation so there's no leftover residual context and tokens. And when you start fresh, you're gonna get better results anyway."

The generated **handoff prompt** (quoted):
> "You're in this directory. It has an autonomous content harness that I built and verified end to end. Read claudemd first."

He trims it: "Actually, I don't even want to say all that." He sets **state / what I want to do in this session: run refresh research**, copies the constraints too ("because I haven't fixed whatever that is"), clears the session, and pastes. **Key point:** "Now I'm not telling it that it's in a harness. That's the real point here — because it should automatically open up CLAUDE.md, which says: 'this is the sovereignty atlas directory harness. Here's everything you need to know about it. Here are your commands, your agents, your skills, reference files.'" Also: **"You really want to make sure you have auto mode on too — but be careful with auto mode."**

**Execution trace:** It runs the **refresh research** skill. He's momentarily confused where the skill lives ("Where is it finding that skill?") — it turns out **refresh research is a forward-slash command** that "it loaded as a skill, basically, to get the pipeline," using the **directory strategy** skill and spawning the **researcher sub-agent**. The **researcher.md** system prompt (quoted, garbled): 
> "Cache-first [correction: transcribed "Cash first"] demand competitive research for sovereignty atlas content. Map a target to PAA questions, volumes, and competitive signal; runs live for DataForSEO [correction: transcribed "runs life for data CO"]. You produce a research brief." [flag: attribution inferred — line garbled in transcript]

**Timing:** "We're five and a half minutes in now." Scrolling up: the **researcher** went, then the **SEO/AEO auditor** (phase B), then that agent gave the report to the **orchestrator agent**, which "reads it to decide what's next. The report is good. So let's set up task tracking and seed the first batch." Then it looks at the commands: "Now I understand the pipeline." Then **phase A** — the research brief for the FAQ batch — "and it's just gonna keep going."

**Completion (first run):**
- Step 1: refreshed the research — "it didn't spend any money for the SEO stuff."
- Step 2: seeded the FAQs — "new stuff to the database" — via a "full gate chain." "Half the stuff I don't even understand, but it understands and it knows why this is necessary, and that's what's important here."
- Two caveats the agent surfaced: "This is not a clean net-new batch — committed mid-session" (because in another conversation he was testing it); and "the auditor report only through the Synth FX" [flag: attribution inferred — "Synth FX" unclear in transcript]; "the deploy path changed mid-session." Explanation: "The issues came because I had a testing agent checking everything out, and it didn't know you were working. So it said 'make sure everything was ready to go and commit and push and deploy everything.'"
- **"That cooked for 22 minutes."** Then the comparison: **"Fable did such a better job though. Didn't need to ask questions, didn't even need to think."**

**Parallel task:** In a new conversation he splits off: "Run Claude. Add a recently added section on the landing page. And push." Context: a listing "was submitted with the form a few days ago" — "I had a friend actually submit his community in **El Salvador**." Once done, new ones should appear, confirming it works.

**Guide-writing run + reviewer strictness:** It finished the first thing; then he set it to write **two more pages** ("two guides") that "were easy pickings for the SEO" — running the full pipeline. The **voice reviewer agent** came through ("Claude had to look somewhere else to find that agent, so we're gonna have to fix that after") and **found problems: "Uncited historical claims."** The reviewer output: "the reviewer is being appropriately strict, and adding a source is the honest move. These are falsifiable claims. Let me revise **homesteading cycle one** to add a citation." His commentary: "This is what's cool about a properly created harness — it's not just gonna write something and make it up to make you happy, because another agent's gonna catch it. That reviewer agent's job is to make sure nothing that's not real gets through. This goes back to why I said I want it fully autonomous: I don't want to read it myself, but I want to make sure it's good." Hedge: **"Now, do I recommend you do that? No — I think we should read these things ourselves. But this whole project is more of an experiment for me than anything else. I am gonna check it later."**

**Reviewer scores:** **Homesteading — 34 out of 50 → ship. Libertarian — 45 out of 50 → ship.** "It had to run through the loop again because it decided that it wasn't good enough." He also "added a recently modified section, but nothing can show up there yet because it's like a new field in the database."

## Results & verification `[topic: verifying the harness output]` `[entity: Archives.gov]` `[entity: Coldcard wallet]` `[example: live guides + FAQs]`
"And it's done. We have these new guides." On the main page he doesn't yet see the "recently added" thing, but the actual guide pages "are here. Great — just made this, posted today." The guides include **sources (e.g., Archives.gov)** — "Killing the free land myth, plainly." Frequently asked questions were actually added; e.g. a "What is a libertarian?" FAQ. "A lot of this is written in my voice — that has my voice standards. This isn't just AI-written, so that's why it looks not like most AI slop."

It also took, for example, the **Coldcard wallet** listing and "added facts after frequently asked questions... and that's all for more SEO stuff. So it just ran all that through the harness. And it also tells me, 'oh, there's things we can fix.'"

"So that is a harness that we just built in action with instant results, working on its own for — I don't know, we probably went on over an hour here, in and out with the different tasks."

## TLDR / recap `[topic: recap]` `[script: recap principles]`
- **Models / intelligence are essentially rented.** "Let's just say Fable 5 vanished in three days and disappeared — couldn't use it anymore. We have to keep this in mind if we want to be sovereignpreneurs."
- **The harness is the rig around the model — the body for the agent — and this is the part you own.** Keep it open source, on your computer. "It doesn't matter if intelligence disappears; you can plug different intelligence into it."
- **Build with frontier, run with open source.** "Save money on running it, but make sure you get the best quality when you build."
- **Start by stealing a good one** (you're not really stealing). "Shout out to **Scott Graham** — thank you for providing this to the world. Safe Agentic Workflow, the link is below."
- **Or just tell Claude Code to start building it** — "and believe it or not, it'll do a really good job."
- **"Swap the brain, keep the body. That is a durable asset."**

Closing invite: say hi in the **AI Captain's Academy** to explore harnesses and rigs; questions welcome; "we host **two calls a week** in there," and he'll be there.

## Examples & case studies
- **240-listing sovereignty directory (built by Fable, hours before it was pulled)** — Fable made the SEO/AEO strategy, scraped the web, built the full architecture/infrastructure, categorized listings, generated an LLMs.txt. Point: you don't need Fable; you need a good harness.
- **Safe Agentic Workflow (Scott Graham / Cheddar Fox)** — SAFe adapted for AI agent teams; 11 skilled agents triggered by hooks or an orchestrator; enterprise-grade dev harness to "steal."
- **Content repurposing forge (live run)** — ran ~35–37 min unattended (seven and a half min shown, +16 min bake); Opus writes, GPT 5.5 reviews to brand guidelines; produced Substack draft ("Premature freedom"), newsletter (sent to ConvertKit), X thread + on-brand images, blog post, YouTube metadata, all fed to the ghostwriter UI (Tommy marks as posted, syncs to GitHub). Point: full multi-format repurposing with no big team.
- **Academy prebuilt harnesses** — lead getter (Apify scrape → verify contact → pain signals → cold-email hook); funnel builder = 10-agent website-audit pipeline (crawl → free-API metrics → competitors → AEO → SEO → write/design/build/review report → cover letter → QA), upsold as a "few thousand bucks" service; seven-day free trial.
- **Sovereignty Atlas directory harness (built live, from scratch)** — motivated by a DataForSEO key not being called; interview-driven build (FAQ seeding, add listing, write guide, refresh research/audit; fully autonomous); Netlify + Supabase open items. First run "cooked for 22 min," seeded FAQs + refreshed research (spent no money on SEO), hit mid-session commit/deploy issues from a parallel testing agent. Guides run: reviewer flagged uncited historical claims and forced a citation on "homesteading cycle one"; scores Homesteading 34/50 ship, Libertarian 45/50 ship. Verified live: new guides posted today with sources (Archives.gov), FAQs added (incl. Coldcard wallet listing, "What is a libertarian?"), written in his voice. Verdict inside the demo: works, but **"Fable did such a better job — didn't need to ask questions, didn't even need to think."**

## Named entities
- **Fable 5 / Fable** — the pulled model the whole video is framed around; built the 240-listing directory; "was the model," made great by the Claude Code harness.
- **Opus / Opus 4.8** — frontier model used to write; "could have made that directory"; runs his harnesses via Claude Code.
- **GPT / GPT 5.5** — frontier model used as the reviewer against brand guidelines; also a model you can run a harness with.
- **Gemini** — named as another model a good harness can run.
- **Claude / Claude Code (also "Cloud Code" / "Claude app")** — the harness that made Fable so good; his primary runtime.
- **Codex** — named alongside Claude Code as a tool that "know[s] how to" build a harness from scratch.
- **Anthropic** — the company that could be told by government to "shut down its model."
- **LLM** — the intelligence/brain in the model+harness formula.
- **MCP / MCPs** — a tool type available to a harness.
- **goose** — tool he's been using with local models.
- **Odysseus** — "a great workspace," not quite a harness; has "teacher mode" that calls a frontier model to create skills for open-source models.
- **Venice API** — his harness API for calling both frontier and open-source models per task.
- **open code (OpenCode)** — IDE/desktop app he's become a fan of; used to run the same rig on an open-source model.
- **Cursor** — where CLAUDE.md is called agents.md.
- **VS Code** — where he runs Claude Code on the command line.
- **GitHub** — hosts templates and the stop slop skill; his content syncs there.
- **Cheddar Fox / Scott Graham** — creator of the Safe Agentic Workflow; prior channel guest.
- **Safe Agentic Workflow** — the SAFe-adapted, 11-agent development harness template (link below the video).
- **SAFe (scaled agile framework)** — the methodology the workflow adapts.
- **Hardik Punja** [correction: transcribed "hardic punja"] — GitHub creator of the "stop slop" skill.
- **Substack** — target for the auto-generated draft ("Premature freedom").
- **ConvertKit / Kit** — target for the auto-generated newsletter.
- **Apify** — web-scraping tool used by the lead-getter harness.
- **Netlify** — build hook URL is an open item for the directory harness.
- **Supabase** [correction: transcribed "superbase"] — production DB connection to confirm for the directory harness.
- **DataForSEO** [correction: transcribed "data for SEO" / "data CO"] — SEO data API whose key wasn't being called correctly.
- **Archives.gov** — a source cited in a generated guide.
- **Coldcard wallet** [correction: transcribed "code card wallet"] — a directory listing to which FAQ facts were added for SEO.
- **Tommy** — the "ghostwriter" who marks content as posted in the ghostwriter UI.
- **El Salvador** — location of a friend's community submitted to the directory.
- **sovereigntyatlas.com / Sovereignty Atlas / sovereignty directory** — his directory project.
- **AI Captain's Academy (also "ACT's Academy")** [flag: attribution inferred] — his community/course; hosts prebuilt harnesses and two calls a week.
- **Jordan Erb** [correction: transcribed "Jordan Herbs" / "Jordan Herb's" / "Jordan Erb's"] [flag: attribution inferred] — the creator/speaker; "sovereignpreneur" brand.
- **sovereignpreneur** — his brand/glossary term and audience identity.
- **sovereignty ladder / four-tier sovereignty stack** — his framework, mapped to in content ideation.
- **sovereignty filter** — his framework ("swap the brain, keep the body"), stored in his knowledge base.

## Compaction notes
- The speaker/brand name is transcribed inconsistently as "Jordan Herbs," "Jordan Herb's," and "Jordan Erb's." Resolved to **Jordan Erb** as the likeliest single referent and flagged `[flag: attribution inferred]`; kept the variant spellings where they appear in quoted UI/text.
- "ACT's Academy" (once) vs "AI Captain's Academy" (twice) resolved to the same community; flagged `[flag: attribution inferred]`.
- The researcher.md system prompt line ("Cash first... runs life for data CO") is garbled; reconstructed as "Cache-first... runs live for DataForSEO" with `[correction:]` and `[flag: attribution inferred]`.
- "code card wallet" → **Coldcard wallet**; "superbase" → **Supabase**; "data for SEO"/"data CO" → **DataForSEO**; "hardic punja" → **Hardik Punja** — all marked `[correction:]` (recoverable mishearings).
- Two variant Substack/newsletter titles preserved verbatim as distinct outputs: **"I built the dream, then gave it up on purpose"** (Substack) and **"I built the dream, then move to a suburb on purpose"** (ConvertKit) — the source shows both; not harmonized.
- "the auditor report only through the Synth FX" is unclear in the source; preserved and flagged.
- The line "add the listing with the correct running and trust label" — "running" is likely a mishearing of "ranking"; noted inline, flagged.
