# Finally, an Open Standard for the Karpathy LLM Wiki (Google's Open Knowledge Format / OKF)

## Metadata
- **Source:** Narrator — "Cole" (referred to in his own example query as "Cole"; creator of the open-source AI coding harness builder Archon and an AI coding YouTube channel) `[flag: attribution inferred]` (only first name "Cole" appears in source)
- **Participants/speakers:** single narrator
- **Original format:** transcript (YouTube video)
- **Content type:** commentary / explainer / walkthrough
- **Key topics:** Google's Open Knowledge Format (OKF) as a standard layered on top of Karpathy's LLM wiki; personal knowledge bases / second brains; agent-to-knowledge-base communication; producing vs consuming knowledge bases; sharing/team wikis
- **Named entities:** Andrej Karpathy (transcribed "Andre Carpathi" / "Carpathi" / "Harpothes" / "Carpathy"); LLM wiki; GitHub; gist; Google; Open Knowledge Format (OKF); Gemini; GPT; Claude; GPT 5.5; Opus 4.8; MCP; RAG; Supabase auth (transcribed "superbase auth"); YAML; spec.md; README; Obsidian; Notion; PostHog (sponsor — transcribed "Posthog"/"Post Hog"/"Posthoc"); Archon; Cole; PIV loop; context engineering; CLI
- **Concepts/frameworks introduced:** LLM wiki (Karpathy); Open Knowledge Format (OKF); bundle (= an OKF wiki); index file; progressive disclosure; knowledge-graph traversal; YAML front matter / metadata fields (type required; title, tags, related videos/concepts optional); producing vs consuming knowledge bases; PIV loop (plan, implement, validate); context engineering; two-layer indexing; the "MCP is to tools what OKF is to knowledge bases" analogy

## Contents
- **Background: Karpathy's LLM wiki** — what it is, why it took off, the sharing problem it can't solve.
- **What OKF is and what it standardizes** — Google's open standard; the two things it standardizes.
- **A traditional Karpathy wiki (example)** — index file, entity docs, metadata, progressive disclosure, graph links, and the non-standardization problem.
- **Getting started with OKF: the spec.md file** — copy-paste spec that teaches an agent to build or refactor a wiki.
- **Compaction notes (residual sponsor read: PostHog)** — facts quarantined from a sponsor segment.
- **Why OKF matters (future of personal agents)** — MCP analogy; produce + consume; value even if you never share.
- **The gift: Cole's AI coding bundle** — pre-packaged OKF wiki of his best AI coding videos; how to import it.
- **How Cole sets up OKF (walkthrough)** — top-level system doc, two-layer indexing, CLI script, the bundle's two sections, the PIV-loop concept page, YAML front matter, the terminal demo.
- **The "OKF is too simple" critique** — the strongest objection, and why the narrator thinks minimalism is a feature.

## Background: Karpathy's LLM wiki `[topic: LLM wiki]` `[entity: Andrej Karpathy]`
A couple of months ago, Andrej Karpathy [correction: transcribed "Andre Carpathi"] released the idea of the **LLM wiki** — a pattern for building personal knowledge bases using LLMs. It took off, for good reason: there's a lot of power in the simplicity.

- The single markdown document on GitHub (called a **gist**) got to **40,000 stars**.
- You can take this file, copy it, paste it into your coding agent, and ask it to build you an LLM wiki — it can basically one-shot it. It's really easy to get started.

**The idea:** when building a personal knowledge base for your second brain, instead of just dumping in a bunch of documents or indexing things for **RAG**, you have the LLM help build something smarter — incrementally building and maintaining a persistent wiki with structured, interlinked collections of markdown files. As you add more sources over time (meeting transcripts, plan documents, articles from online), it doesn't just index them — it reads each file, extracts key information, and integrates it into the existing wiki. It updates things like the **entity pages** it creates over time, so you have a knowledge graph for your agent to traverse and remember all the important information you bring in.

At this point pretty much everybody is building their own LLM wiki in their second brain. **But this isn't enough.**

### The sharing problem `[topic: no standard → can't share wikis]`
The main problem: when you take this gist and build your own version of an LLM wiki, it's structured differently than the next person doing the same thing. **There's no standard, so there's no way to share your LLM wiki with someone else.** That's a bummer, because there are many use cases for curating a knowledge base over time and then sharing it:
- Other people on your team.
- One wiki for the team that everyone's second brains access independently.
- "Maybe I want to create a wiki for my YouTube content and then share that with you."

There are a million reasons — but if your agent doesn't know exactly how I've structured my wiki (the different metadata, my entity files), it won't be able to search through it optimally. **We need a standard so everyone builds wikis the same way and we can share them freely.**

## What OKF is and what it standardizes `[topic: Open Knowledge Format]` `[entity: Google]` `[entity: OKF]`
That is what Google has released: their **Open Knowledge Format (OKF)**. It's a beautifully simple thing, just like Karpathy's LLM wiki idea — a simple standard built on top so you can guarantee you're building your wiki in a way where other people's second brains can understand it, and vice versa.

Goals for the video: (1) why OKF is so powerful — "it really is the future of personal agents"; (2) how easy it is to get started, both for new LLM wikis and for transferring existing ones into this format (very easy). No matter the wiki, and no matter whether you'll share it, this is important **even as an optimization on top of Karpathy's LLM wiki idea.**

**Aside on Google `[topic: Google leveraging LLMs vs building LLMs]`:** "I know that Google is lagging in the AI race right now. Gemini's not as good as GPT and Claude, but they have been releasing some really good stuff on how to leverage LLMs effectively." That's a totally different lane than building LLMs well, so it's worth leaning into. Even if OKF doesn't end up becoming *the* standard for personal agents down the line, there's going to be something like it — so it's good to understand this now.

**The two things OKF standardizes:**
1. **How we organize information** — like entity documents and concepts.
2. **The exact fields in our metadata** — the information tagged at the top of every document to give the agent a richer set of information, so you can query based on the title or the tags. This gives categorization, one of the most important things for letting the agent traverse the wiki like a knowledge graph.

## A traditional Karpathy wiki (example) `[topic: anatomy of a Karpathy wiki]` `[example: narrator's first wiki]` `[entity: Supabase auth]`
To make it concrete, the narrator shows one of the first wikis he built when Karpathy released the idea, then the problems with it.

- **Index file (top of every wiki):** the agent maintains this every time it brings in new information. It reads this first when searching the knowledge base, pretty much every single time. It gives a high-level overview of all documents in the wiki — the article plus a quick summary, so the agent knows whether it's worth looking into based on the user's request. Every time you add new documents, this evolves. The agent reads it and, based on the request, decides to drill into a specific entity document (e.g., **Supabase auth** [correction: transcribed "superbase auth"]).
- **Metadata (title and tags):** lets it also search based on this — e.g., filter to just documents in the **security** category.
- **Full `skill.md`-style document:** this is **progressive disclosure**, like skills — the index tells the agent the knowledge it has, and it can read the full document if appropriate.
- **Links to related concepts (at the bottom):** that link is what gives the **graph view**, showing how all entities and other documents are connected. The agent can sift through this to get a comprehensive set of information if the question calls for it.

**On the effort:** it might feel overwhelming to build up all this knowledge over time, but with an LLM wiki you hand the reins completely over to an LLM. You don't have to be technical or spend a lot of time maintaining it. The whole benefit: until we had LLMs for this, it was way too tedious to create this kind of knowledge base — where you're responsible for understanding related concepts and building that over time as you add new information. There's a lot of tedious work here that LLMs are really, really good at.

**But — the non-standardization problem `[topic: divergent structures compound]`:** as good as LLMs are at this, they won't create the system the same way someone else's LLM will. The way we link related concepts might differ, the way we structure information, even the metadata:
- "What if we don't have tags but we have a field called **categories**?" `[example: tags vs categories field]` Even something that simple: if I gave the knowledge base to another person's agent, it wouldn't know how to search through things categorically. It would have to dive into the metadata first to understand that — and it might not decide to do so.
- All these little problems compound when you don't have the same metadata and don't have the same folders. **That's what OKF is looking to fix.**

## Getting started with OKF: the spec.md file `[topic: spec.md as a copy-paste skill]` `[entity: spec.md]` `[entity: GPT 5.5]` `[entity: Opus 4.8]`
If you want to build with OKF — create a new knowledge base in this format, or refactor an existing one — look no further than their **`spec.md`** file in their repo (linked in the description).

- Just like Karpathy's gist [correction: transcribed "Harpothes GIST"], you copy this document (one button click), put it into your coding agent, and tell it to either build you a wiki following OKF or refactor an existing one. It'll knock either out of the park because **this is kind of like a skill** — it teaches the coding agent everything it needs to know about the standard: the terminology, how to structure the **bundles**, how to build the **YAML front matter**, and the different attributes for each document (like the tags for categorization).
- This single source of truth is all it needs. Because it's such a simple format, it's not going to get confused going through it. It's a pretty long file, but in terms of what LLMs can handle these days — especially with **GPT 5.5** or **Opus 4.8** — this is not much instruction.
- The scale of your current knowledge base doesn't matter for refactoring: you can specifically ask it to **use subagents** to work through the different sections of your knowledge base to refactor it to this format. Really easy to scale, really easy to have the agent rip through the spec.

## Compaction notes (residual sponsor read: PostHog) `[topic: sponsor segment — facts quarantined]` `[entity: PostHog]` `[entity: Archon]`
> The source still contained an unstripped sponsor read for **PostHog** [transcribed "Posthog"/"Post Hog"/"Posthoc"]. Promotional framing/CTAs removed; embedded factual claims preserved below.
- PostHog is a single place to understand how users are actually using your application — to debug and fix issues, and test and roll out changes; a product analytics + observability tool.
- The narrator uses PostHog himself in **Archon**, his **open-source AI coding harness builder** — leaning on its data insights daily to know how to improve Archon in the way users actually need.
- Setup: click the "**install with AI**" button on PostHog's home page → it's a single command you run, a wizard that acts like a senior engineer setting up analytics for your entire application in minutes.
- You can create **custom data views** (e.g., a dashboard showing how people use Archon) and drill down to be very granular — down to **individual runs** of Archon and individual parameters. "It's got the analytics for everything."
- Positioning claim: "production is the time where you can't be flying blind… you need observability, and PostHog is the best for that."

## Why OKF matters — the future of personal agents `[topic: agent-to-knowledge-base standard]` `[entity: MCP]`
- **MCP analogy:** "It's like what MCP did for agent-to-tool communication. This OKF is doing for agent-to-knowledge-base communication."
- **Produce AND consume `[topic: producing vs consuming knowledge bases]`:** one of the most important things in the spec is that it's a standard both for **consuming** knowledge bases (searching through them) and **producing** them — how you evolve the wiki over time and build up the entity pages Karpathy talked about in the initial gist. "We really are building on top of it."
- **Value even if you never share `[topic: shared standard → shared ideas]`:** yes, it's fantastic for sharing knowledge bases or a team-wide knowledge base. But it's also good even if you're never going to share one: if everybody has the same standard for how they build up their own personal knowledge base, everyone can share *ideas* more — e.g., "here are the entity pages that are working really well for me, and this is how I want to organize things under the standard." Because the standard is the foundation, it's easier for others to take those ideas.
- **Prediction:** the narrator doesn't think OKF will in the end be *the* standard, but we'll see something like it, and we'll see the standard evolve over time so it's easier and easier for people to create really rich knowledge bases without spending a lot of time up front designing it with the LLM.

## The gift: Cole's AI coding bundle `[topic: sharing a bundle]` `[example: AI coding knowledge bundle]` `[entity: Obsidian]` `[entity: Notion]`
Sharing wikis with other people is the biggest benefit of OKF, which leads into the narrator's example — which is also a gift he's excited to share.

He built a **bundle** (what you call an OKF wiki) that packages up all his favorite AI coding YouTube videos from his channel.
- Rationale: a lot of viewers don't watch the entire video every time — they sift through, take the transcript, feed it into their second brain, and ask questions. People already do this; now he's making it easier by pre-packaging sets of videos, so you can bring it into your second brain and ask questions about what you actually care about or are working on.

**How to import it (steps):**
1. Take the OKF **spec** and give it to your coding agent — have it teach itself OKF.
2. Go to the repo with his AI coding knowledge bundle (linked in the description).
3. Paste in the provided prompt: give it the link to the repo, tell it to read the **README** and set everything up. Because it already understands OKF, it links the two together, brings the bundle into your local **Obsidian** or **Notion** (or whatever you manage knowledge in), and then you can instantly start asking questions.

You don't have to bring in the transcripts yourself. This is the easiest way for content creators in general to share their knowledge with the world — they can create bundles. "I'm creating bundles for all my videos now." This is just one example of what OKF unlocks.

## How Cole sets up OKF (walkthrough) `[topic: OKF setup in practice]` `[example: Cole's bundle system]`
Something the narrator does for his second brain: for **every system** he builds in, he always has a **top-level document** that explains how it works — e.g., "this is how I'm working with OKF bundles, and here are the different bundles that I have." So he has an index of the different bundles the agent can go into, search, and read the index within. **Two layers of indexing.**

He also built a simple **CLI script** (included in the example bundle you can clone) that makes it easy, from the command line, to:
- list out his bundles,
- view a specific index,
- and (once it finds a file it wants) **read by a specific bundle and concept ID**.

So he's added a bit of organization on top of OKF for managing many bundles, but otherwise he's following the format exactly.

### Inside the bundle `[example: the shared bundle's index]`
Clicking into `bundles` → the one he shared the GitHub for. Looking at the index, there are **two sections** (it's a smaller bundle, so nothing super complicated):
1. **Videos** in this bundle — rather small, only **four videos**, but the best and most up-to-date ones on his channel for AI coding.
2. **Concepts** — different things he talks about across multiple videos that he wants to extract into their own entity page.

The index says "here are the sections," but he does **not** list each individual file, because he'll just have the agent read the files in `concepts` or `videos` (it can list all files, or read the index within `concepts` itself). However you want it to navigate, it can go through these layers of documents or just do a keyword search.

### The PIV-loop concept page `[topic: PIV loop]` `[example: PIV loop concept page]` `[entity: PIV loop]`
Clicking into one, e.g., the **PIV loop** — "the primary mental model that I always teach for AI coding." Very important to have a process for yourself: **plan, implement, and validate** whatever you're creating with a coding agent.
- At the top is the **YAML front matter** and the **`type`** — this is what is **required by OKF**. `type` is the **single required field** in the metadata, because it gives categorization to your documents (here, `type` = concept). On a video, `type` = video — so you can search over just the videos or just the concepts, which is especially powerful once bundles get much bigger than this.
- Then all the **optional** OKF fields: `title`, `tags`, `related videos`. This is how you link things together. Whereas the earlier (Karpathy) wiki just linked things at the bottom, OKF makes it easier to navigate by creating a standard for how we link entities together.
- Each of these is optional; **only `type` is required** in OKF. But missing fields don't mean your agent won't understand it: if your agent is a **consumer** of OKF (you gave it the spec and taught it to be a consumer), it knows how to leverage these fields for better searching and traversing the knowledge graph.
- Then the actual PIV-loop information, kept nice and simple, also linking to **videos** — which is maybe a little redundant with `related videos`. "So I could probably make this bundle a bit better," but he wanted it as an initial example you can immediately bring into your second brain and start asking questions.

### The terminal demo `[topic: progressive disclosure in action]` `[example: "Cole's single biggest idea" query]` `[script: user query + agent commands]`
At the top level of his second brain, he first asked what bundles he has. The agent ran a command using that little CLI tool to list all the bundles, then told him. Then he asked a question **without telling it which bundle to look through**:

> "What's Cole's single biggest idea for getting reliable code out of an AI coding assistant?"

It ran **four commands in total**:
1. Decided to read the **Cole AI coding index** (the GitHub he's sharing).
2. Based on the index, decided to look at the **concepts**.
3. From the concepts, it went for "the single most important thing" — landing on **context engineering** ("I don't know what in the index told it that, but it's like context engineering").
4. Read the **context engineering** concept.

So you can see the **progressive disclosure** as the agent figures out where it needs to look to find the answer, then gives the final answer. "Just beautiful to watch it work." With something structured like this, it's easy for the agent to start with not much context at all and drill down into exactly what's needed. **That's what OKF gives us as a standard.**

## The "OKF is too simple" critique `[topic: strongest objection to OKF]` `[warning: don't dismiss it for being minimal]`
"If you're not sold on the idea of having a standard for the LLM wiki at this point, I don't know what to tell you."

The one critique the narrator thinks is **actually pretty valid**: a lot of people say OKF is **too simple** — there's not a lot of value or substance actually added on top of the Karpathy wiki. He's seen this a few times while researching ("I put a lot of time into prepping for these videos").

He thinks it's kind of valid, because what OKF really does on top of the Karpathy wiki is:
- Speak to **exactly how you organize your files** — specifically **indexes within the folders** plus the **top-level index** (like in his bundle). "That's something I didn't really have in wikis before."
- Define the **specific fields in the metadata** — `type` is required, the others are optional, but these are the ones they recommend.

"That's pretty much it. It's **how we organize** and **what is the metadata**." That's pretty much all that's in the standard. So the argument ("what is it really giving? there's not much there") is kind of valid — **but that's also the point.**
- **Minimally opinionated:** it's the bare-minimum layer needed on top so we can **produce and consume** these wikis in exactly the same way across everyone's agents that lean into OKF.
- The narrator thinks that's a good thing — a benefit, not a downside. "The fact that there's not much substance here might seem counterintuitive, but I think that is actually a good thing."

**Call to try it:** just try the bundle. Give it the spec, give it the prompt, and start asking questions about AI coding — like "how I use subagents," "what is the PIV loop" — and see how easy it is for your agent to grab those things for you.

## Examples & case studies
- **Narrator's first Karpathy wiki** — built when Karpathy released the idea; illustrates index file, a **Supabase auth** entity doc, title/tags metadata, filtering by `security` category, `skill.md`-style progressive disclosure, related-concept links, graph view. Point: shows both the power and the non-standardization problem (e.g., `tags` vs a `categories` field breaks cross-agent search).
- **The AI coding knowledge bundle (gift)** — an OKF bundle of his best AI coding videos; **two sections**, **four videos** + concepts. Import via spec + repo README + provided prompt into Obsidian/Notion. Point: OKF makes creator-to-audience knowledge sharing trivial.
- **PIV-loop concept page** — YAML front matter with required `type: concept`; optional `title`/`tags`/`related videos`; content on plan-implement-validate. Point: concrete OKF document anatomy; only `type` required.
- **Terminal demo** — query "What's Cole's single biggest idea for getting reliable code out of an AI coding assistant?" → **four commands** (list bundles → read index → read concepts → read context engineering). Point: progressive disclosure; agent self-navigates from minimal context.

## Named entities
- **Andrej Karpathy** [transcribed "Andre Carpathi"/"Carpathi"/"Harpothes"/"Carpathy"] — originator of the LLM wiki idea/pattern (a gist with 40,000 GitHub stars).
- **LLM wiki** — Karpathy's pattern for building personal knowledge bases with LLMs.
- **GitHub / gist** — where the LLM wiki gist lives (40,000 stars); also where OKF repo and Cole's bundle repo live.
- **Google** — released the Open Knowledge Format; "lagging in the AI race" but good at leveraging LLMs.
- **Open Knowledge Format (OKF)** — Google's open standard on top of the LLM wiki: standardizes information organization + metadata fields.
- **Gemini** — Google's LLM; "not as good as GPT and Claude."
- **GPT / Claude** — cited as better LLMs than Gemini.
- **GPT 5.5 / Opus 4.8** — current-generation models that easily handle the (long) OKF spec.
- **MCP** — protocol for agent-to-tool communication; used as the analogy for OKF (agent-to-knowledge-base).
- **RAG** — the "just index/dump documents" approach OKF/LLM wiki improves on.
- **Supabase auth** [transcribed "superbase auth"] — example entity document in the narrator's first wiki.
- **YAML** — front-matter format for OKF document metadata.
- **spec.md** — OKF spec file in Google's repo; copy-paste "skill" that teaches an agent OKF.
- **README** — the file the agent reads in Cole's bundle repo to set everything up.
- **Obsidian / Notion** — knowledge-management tools you import an OKF bundle into.
- **PostHog** [transcribed "Posthog"/"Post Hog"/"Posthoc"] — sponsor; product analytics/observability tool used in Archon.
- **Archon** — narrator's open-source AI coding harness builder.
- **Cole** — the narrator (named in his own example query; `[flag: attribution inferred]` that "Cole" is the narrator).
- **PIV loop** — plan/implement/validate; narrator's primary AI-coding mental model; a concept page in the bundle.
- **context engineering** — a concept page; the agent's answer to the "single biggest idea" query.
- **bundle** — the OKF term for a packaged OKF wiki.
- **CLI** — the narrator's script for listing bundles, viewing an index, and reading by bundle + concept ID.
