# Graphify: Turning a Repository into a Queryable Knowledge Graph for Claude Code

## Metadata
- **Source:** Chase (AI/coding YouTube creator; promotes "Chase AI Plus" and the "Claude Code Masterclass")
- **Participants/speakers:** single narrator
- **Original format:** transcript (YouTube video)
- **Content type:** tool explainer + live demo/commentary
- **Key topics:** code-to-knowledge-graph tooling, Claude Code token-cost reduction, Graphify vs GraphRAG, AST/tree-sitter parsing, three-pass graph construction, persistent/living repo memory
- **Named entities:** Graphify, Claude Code (transcribed several times as "Cloud Code"), Codex, tree-sitter, faster-whisper (transcribed "faster whisper"), RAG, GraphRAG, LightRag, RagAnything, Microsoft Graph Rag, Obsidian, Open Design (demo repo), Claude Design, Chase AI Plus, Claude Code Masterclass, Codex Masterclass, Claude OS Masterclass
- **Concepts/frameworks introduced:** knowledge graph (nodes / edges / communities), "God nodes," three-pass extraction pipeline, deterministic AST pass, "RAG light," always-on hook, auto-rebuild on commit, Obsidian-vault export

## Contents
- **What Graphify is & why it matters** — the pitch, star count, memory/token problem it solves.
- **How it works: three passes** — code structure, audio/video, docs/papers/images.
- **Graph building: nodes, edges, communities** — the output structure.
- **FAQ: no-code repos & Graphify vs GraphRAG** — Obsidian export, embeddings, use-case split.
- **Compaction notes (self-sponsor)** — quarantined course/webinar facts.
- **Install & commands** — how to install; key commands and flags.
- **Demo: running Graphify on Open Design** — build stats and the graph visualization.
- **Demo: with vs without Graphify (token comparison)** — same question, two tabs, token counts.
- **Living repo memory & team setup** — auto-rebuild hook, parallel devs.
- **Closing positioning** — where Graphify sits between Obsidian and RAG.
- **Examples & case studies**
- **Named entities**

## What Graphify is & why it matters `[topic: code-to-knowledge-graph tooling]` `[entity: Graphify]` `[entity: Claude Code]`

Graphify "just solved Claude Code's memory problem." It takes any repository and turns it into a knowledge graph. In doing so, it lets Claude Code give more accurate answers at a fraction of the token cost. It achieves this by traversing your entire codebase, mapping all the connections, and discerning the *why* behind the connections. It is also open source and completely free.

Graphify came out a couple of months ago and is at nearly 60,000 stars. It lets your AI coding assistant — it doesn't have to be Claude Code, but that's what's used here — map your entire project (code, docs, PDFs, images, and videos) into a knowledge graph you can query instead of grepping through the files. You can point Graphify at any repo you want and it creates the knowledge graph.

Why care: once a knowledge graph exists, Claude Code can more easily answer questions about that repository because everything is already mapped out. It's clear how A connects to B, how B connects to C, and why those connections matter. This contrasts with grepping through files, which is how AI coding assistants like Claude Code normally work.

- Simplistic analogy: grepping is "just doing control-F and trying to search for it," versus having a clearly mapped-out path of how everything's connected.
- Graphify gives Claude Code a map; grepping through files doesn't at all.
- Because of that, it costs fewer tokens to get more accurate answers with Graphify.

**Token savings claim:** some people claim up to 70x, which the narrator found "a little on the high side." As the demo shows, it's a bit lower than 70x, but still significant.

## How it works: three passes `[topic: three-pass extraction pipeline]` `[entity: tree-sitter]` `[entity: faster-whisper]`

The process runs in three different passes.

- **Pass one — code structure (free, deterministic).** Everything in the initial graph comes from pass one alone. It is deterministic — described as "an AI doing a guessing game" [flag: attribution inferred] (the narrator says "This is an AI doing a guessing game" immediately after calling it deterministic — the surrounding claim is that it is *not* guessing; it literally reads the code and states "this piece of code relates to this second piece of code," which is how the codebase is written out — these are established connections). A tree-sitter parses your code files and extracts **classes, functions, imports, call graphs, and inline comments.** This runs locally with no LLM involved.
- **Pass two — video and audio** (only if those files exist). If they exist, they are transcribed with faster-whisper. Once broken down into text, they are injected into the knowledge graph.
- **Pass three — docs, papers, and images.** If the codebase includes things that aren't true code — PDF files, documentation, images, whatever — they're handled on pass three. This is where the large language model comes in and does semantic analysis: what does this document actually mean, and where should it fit in the larger knowledge graph? This third pass is similar — *without true embedding* — to what a RAG system does.

## Graph building: nodes, edges, communities `[topic: knowledge-graph structure]`

After the passes, Graphify creates the actual knowledge graph. The README goes into more technical detail, but the essentials:

- **Nodes** — the little circles; each circle is a node.
- **Edges** — the line between two nodes (two things that are connected).
- **Communities** — large groupings of nodes that are similar in nature. The example graph shown has **486 communities.**

We care about turning a repo into a graph because, for all intents and purposes, it's a map for Claude Code so it can more quickly answer questions.

## FAQ: no-code repos & Graphify vs GraphRAG `[topic: Graphify vs GraphRAG]` `[entity: Obsidian]` `[entity: GraphRAG]`

**Q1 — What if there's no code structure (e.g., a repo full of markdown files) and I don't want to go full RAG? Can I still build a knowledge graph?** Yes. You can even turn it into an Obsidian vault through Graphify (covered more at the end).

**Q2 — This looks very similar to GraphRAG. What's the difference, and when should I use one or the other?**

- **Biggest difference — embeddings.** The difference between Graphify and a graph-RAG system like LightRag, RagAnything, or Microsoft Graph Rag is really the embeddings: Graphify isn't using any embedding system whatsoever.
- **Second difference — use cases:**
  - **Graphify** is best for codebases. If you see a huge repo — new or one you've worked on — and want to figure out how it's wired, Graphify is perfect for that.
  - **GraphRAG (any RAG system)** is great for something more unstructured. Example: tens of thousands of documents, all PDFs or markdown, that you just want to ask about — imagine they're all policy documents and you're asking "what does the policy say about X?" The answer could be anywhere among the documents; they aren't necessarily connected; it's very unstructured. That's where GraphRAG shines.
- The division is murky, because on that third pass Graphify can do some of that too — "it's almost like a RAG light system in that sense."

## Compaction notes (self-sponsor) `[topic: creator's paid offerings]` `[entity: Chase AI Plus]`

The following came from a self-sponsor / CTA segment; promotional framing stripped, embedded factual claims retained:

- The narrator released the **Claude Code Masterclass**, positioned as "the number one way to go from zero to AI dev, no matter your technical background."
- The course gets updated **weekly**.
- It also includes additional masterclasses: the **Codex Masterclass** and the **Claude OS Masterclass**.
- It is found inside **Chase AI Plus** (link in the pinned comment).
- Closing mention: a **free live webinar next week about Obsidian and Claude Code** (link to be provided).

## Install & commands `[topic: installation and commands]` `[entity: Graphify]` `[script: commands]`

Installing Graphify is relatively simple — there are a few prerequisites plus install instructions. Easiest path with Claude Code: go to the Graphify GitHub link, copy it, paste it into Claude Code, and tell it "install Graphify for me." To do it manually, follow the steps as laid out. Graphify is platform-agnostic and works with any coding agent.

There are a lot of commands — too many to remember. When you install Graphify, it comes with a **Graphify skill** that teaches Claude Code how to use Graphify and when to use which commands, depending on the natural language you use. So you don't need them memorized; Claude Code understands what to do. Still, a few worth knowing:

- **`/graphify .`** (forward slash graphify, then a dot) — runs the whole thing on whatever directory you're currently in.
- **`graphify query`** and **`graphify explain`** — querying commands that explicitly tell Claude Code (or whatever agent) to consult the knowledge graph when answering: "Don't be lazy and just try to answer it on your own."
- **`graphify claude install`** — makes Graphify always-on so you don't have to be explicit; "it literally becomes a hook," always using Graphify to answer questions.
- **Obsidian flag** — with one command, creates an entire Obsidian vault and fills it with whatever Graphify comes up with.
- **`graphify hook install`** — auto-rebuilds the graph after each commit (see Living repo memory below).

Suggestion: look at the GitHub repo and familiarize yourself with what's possible (there's a lot), but you don't have to memorize it — if confused about what makes sense, just ask Claude Code.

## Demo: running Graphify on Open Design `[topic: live build stats]` `[entity: Open Design]` `[example: open-design-build]`

For the demo, Claude Code is pointed at **Open Design**, a relatively large codebase — described as "essentially Claude Design, but open sourced." The repo was cloned locally and Claude Code opened inside that directory. The only action: `/graphify .`, which runs Graphify on the entire folder.

**After running for six minutes**, the result:
- **203 files** examined
- **197 nodes**
- **3,447 edges**
- **109 communities**
- **Output tokens: just under 120K**

The output lists:
- **God nodes** — pretty much the most prominent nodes / most prominent connections inside whatever it traversed.
- **Surprising connections** it didn't expect.
- **Suggested questions.**

Bringing up the graph shows the communities; scrolling in reveals the nodes (the actual dots) and the edges (connections between them). Clicking a node shows, in the top right, its **type** (e.g., a "code node"), its **community**, its **source**, and its **neighbors.** But the real value isn't the visualization (cool as it looks) — it's that Claude Code now has a map to the Open Design repository and can answer questions about it accurately.

## Demo: with vs without Graphify (token comparison) `[topic: token-cost comparison]` `[entity: Claude Code]` `[example: with-vs-without-graphify]`

To compare token cost, the **same question** is asked to Claude Code about the repo in two tabs:

- **The question:** "Trace how a design request flows from the web app to a coding agent and back." (Trying to understand how the application actually works.)
- **Tab 1:** "use Graphify."
- **Tab 2:** same question, "do not use Graphify."

What happens:
- **Graphify side:** the Graphify skill loads right away, then commands like `graphify query` run, asking the question just given to Claude Code.
- **Non-Graphify side:** Claude Code spawns **two Explore agents** to look at the codebase, and "right off the rip" has already used **100,000 tokens** between them.

**Answers:** both were the same — both correctly identified how the app works.

**Token totals:**
- **Non-Graphify:** needed the Explore agents — about **150,000 tokens** with the Explore agents, plus an additional **50,000 tokens** on the main session ≈ **200,000 tokens total.**
- **Graphify:** only about **80,000 tokens.** [flag: attribution inferred] (The transcript says "versus over here on the non-graphify version, we only used about 80,000" — a misspeak; the 80,000 figure is the *Graphify* version, since the following line calls it "about 40% of the total cost of the non-graphify," and 80,000 ÷ 200,000 = 40%.)
- **Result:** about **40%** of the total cost of the non-Graphify run — significant savings (though less than the claimed 70x).

**Follow-up nuance:** since the non-Graphify version has now crawled the repo itself, asking additional questions won't be as costly the next time. But once the knowledge graph is built, querying it via Graphify avoids paying that traversal token cost again and again — which leans into the whole memory piece: it's built out already and can always be queried cheaply.

## Living repo memory & team setup `[topic: auto-rebuild and team use]` `[entity: Graphify]`

If the repo is living and breathing, does the knowledge graph update when you make changes? Yes.

- Per the workflow in the README, running **`graphify hook install`** auto-rebuilds after each commit.
- That rebuild is **AST-only — no API cost.** It just looks at what actually changed and what it's now connected to, and rebuilds that tree, at no cost to you, done in a deterministic way.
- **Team setup:** it also works when two devs work on the same repo in parallel — it deals with that situation.

The end result: a persistent yet living map of whatever repo you want, which you can give to Claude Code for more efficient answers.

## Closing positioning `[topic: where Graphify fits]` `[entity: Obsidian]` `[entity: Codex]`

Graphify isn't limited to code — the same can be done with a non-code-based repo (hinted at via the Obsidian flag). That's "a little bit different" and will be covered in a separate video drilling down on Graphify and Obsidian; the point is you're not pigeonholed into code only — it's a flexible tool.

On the spectrum of memory-adjacent applications/plugins used alongside tools like Claude Code and Codex, Graphify "falls somewhere in between Obsidian and a true RAG system." The more options and tools available, the better you can choose the right one for the job: you don't have to only use Obsidian (not everything is markdown), and you don't have to go crazy generating huge RAG infrastructure. Graphify is "a cool little middle ground worth exploring."

## Examples & case studies

- **Open Design build** — `/graphify .` run on the cloned Open Design repo (an open-sourced equivalent of Claude Design). In 6 minutes: 203 files → 197 nodes, 3,447 edges, 109 communities, just under 120K output tokens. Output surfaced God nodes, surprising connections, and suggested questions. Point: Graphify hands Claude Code a queryable map of a large repo.
- **With-vs-without-Graphify token test** — same question ("trace how a design request flows from the web app to a coding agent and back") asked in two tabs. Non-Graphify spawned 2 Explore agents (~100K tokens immediately; ~150K with agents + ~50K main ≈ 200K total); Graphify version ~80K tokens. Same correct answer both ways. Point: ~40% of the cost via Graphify — real savings, but below the claimed 70x.
- **First example graph** — an earlier/illustrative graph shown with 486 communities, used to explain nodes/edges/communities.

## Named entities

- **Graphify** — open-source, free tool that turns any repository into a queryable knowledge graph for AI coding assistants; ~60,000 GitHub stars; released a couple of months ago; platform-agnostic. Central subject.
- **Claude Code** — the AI coding assistant used as the agent in the demo (transcribed several times as "Cloud Code"; e.g., in the command `graphify claude install`). [correction: "Cloud Code" → Claude Code]
- **Codex** — named alongside Claude Code as a coding tool in the memory-adjacent landscape; also has its own "Codex Masterclass."
- **tree-sitter** — parser used in pass one to extract classes, functions, imports, call graphs, and inline comments locally (no LLM).
- **faster-whisper** — transcription engine used in pass two for audio/video (transcribed "faster whisper").
- **RAG** — retrieval-augmented generation; baseline comparison.
- **GraphRAG** — graph-based RAG category; contrasted with Graphify (Graphify uses no embeddings).
- **LightRag** — example of a graph-RAG system.
- **RagAnything** — example of a graph-RAG system.
- **Microsoft Graph Rag** — example of a graph-RAG system.
- **Obsidian** — markdown knowledge-base app; Graphify can export a repo into an Obsidian vault; positioned at one end of the memory spectrum.
- **Open Design** — relatively large open-source codebase used for the demo; "essentially Claude Design, but open sourced."
- **Claude Design** — design tool that Open Design is the open-sourced equivalent of.
- **Chase AI Plus** — the creator's platform hosting the Claude Code Masterclass (link in pinned comment).
- **Claude Code Masterclass** — the creator's course; updated weekly; "number one way to go from zero to AI dev."
- **Codex Masterclass** — additional masterclass included with the offering.
- **Claude OS Masterclass** — additional masterclass included with the offering.
