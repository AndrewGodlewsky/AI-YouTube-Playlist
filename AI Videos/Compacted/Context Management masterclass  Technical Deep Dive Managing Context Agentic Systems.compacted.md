# Context Management: Protecting the Model's Attention in Agentic Systems

## Metadata
- **Source:** Single narrator (harness-engineering deep-dive series creator; runs a personal app called "Stream It")
- **Participants/speakers:** Single narrator
- **Original format:** Transcript (video deep dive)
- **Content type:** Technical explainer / deep dive
- **Key topics:** Context management as a harness primitive; the four context-failure modes; the four context-engineering moves (select, compress, write, isolate); prompt-cache stability; Codex vs. Hermes harness design; observability of the context window
- **Named entities:** Stream It (personal app), WebRTC, Node server, FFmpeg, YouTube, Docker, Drew Brunick [likely Drew Breunig] [flag: attribution inferred], Lance Martin (LangChain), Codex (OpenAI CLI agent), Hermes (research agent), Claude Code, agents.md, SQLite, FTS5, "Lost in the Middle" (finding), Dex Horthy (Human Layer), Dirac (colleague who covered RAG), RAG / retrieval augmented generation, OpenClaw, Langfuse, Langsmith, OpenTelemetry
- **Concepts/frameworks introduced:** Primitive stack of 10 (context management = primitive 3; memory = primitive 6; subagents = primitive 8); four context-failure modes (poisoning, distraction, confusion, clash); four context-engineering moves (write, select, compress, isolate); "Lost in the Middle"; prompt/prefix caching; progressive disclosure; bounded assembly; intentional compaction (research → plan → implement)

## Contents
- **Series framing** — context management as a harness primitive; what the primitive's job is.
- **The Stream It bug (running example)** — the failure that motivates the whole talk.
- **Naming the failure modes** — poisoning, distraction, confusion, clash (Drew Brunick).
- **Where the primitive sits** — primitive 3 of 10; not RAG, not memory.
- **The naive approach** — "put it all in the window" and why it breaks on long-horizon tasks.
- **Move 1 — Select** — pull the right slice; tool selection; selection across time (Codex vs. Hermes); Lost in the Middle / position.
- **Move 2 — Compress** — what to keep in a compaction; Codex vs. Hermes; the two costs; who controls the triggers.
- **Move 3 — Write** — scratch files outside the window; Dex Horthy's research/plan workflow.
- **Move 4 — Isolate** — subagents and sandboxes; capacity vs. coordination.
- **The hidden cost: prompt caching & assembly order** — cache invalidation; Hermes and Codex design around it.
- **The two harnesses side by side** — shared patterns and opposing bets.
- **Observability** — you usually can't see the window; look before you optimize.
- **The workflow: intentional compaction** — research → plan → implement.
- **Closing** — the question to ask when an agent gets "dumb"; what context management is and isn't.

---

## Series framing `[topic: context management as a harness primitive]`
This is another entry in the series on the primitives of harness engineering; today's primitive is context management. The frame from earlier deep dives holds: the model is only one piece, and most of what makes an agent reliable lives in the harness around it. Context management is the piece that decides what actually reaches the model on any given turn. The window is finite, and protecting that finite attention is this primitive's whole job. The talk carries one real bug the whole way through to keep the ideas concrete instead of abstract.

## The Stream It bug — the running example `[topic: a real context-management failure]` `[entity: Stream It]` `[example: stream-it-encoder-bug]`
Stream It is a little app the narrator runs that broadcasts a live cricket match to YouTube straight from a phone. The phone sends video over WebRTC; a Node server re-encodes it with FFmpeg and pushes it to YouTube.

The complaint on the ticket: on a real cellular connection, the video went choppy and low resolution, and the audio came out garbled, almost noise-like. The bug report linked out to a pile of stuff: the server's Docker logs, an earlier session where the video side had already been worked, and a design document from the pipeline work the narrator had done.

The agent started out well. It read the ticket, opened the encoder code, pulled the logs, and started forming a theory about the FFmpeg encoder restarting over and over. Then, maybe around 40 turns in, it started acting weird:
- It reopened a file it had already edited and asked what was in it (visible in its thinking).
- It proposed a fix it had ruled out a few turns earlier.
- At one point it contradicted a decision that had been made together.

It was as if the first half of the conversation had quietly fallen out of its head. The part to sit with: **the model did not get worse — same model, same weights, same settings.** What changed is what was in front of it. The window had filled up with logs, half-read files, and tool outputs, and the stuff that actually mattered got crowded out. That is a context-management failure.

## Naming the failure modes `[topic: how long context goes bad]` `[entity: Drew Brunick]`
People usually describe this as "the prompt got too long" or "it lost the thread." It helps to be more precise, because the fixes differ depending on what actually went wrong. Drew Brunick [likely Drew Breunig; narrator: "I might not be saying the name correctly"] [flag: attribution inferred] has a breakdown of how long context goes bad that the narrator keeps coming back to. The borrowed names:

1. **Poisoning** — a wrong fact or a bad tool result gets into the context and then keeps getting referenced as if it were true.
2. **Distraction** — the context gets so long the model overfocuses on it and leans on what is in the window instead of what it actually learned in training.
3. **Confusion** — superfluous material is in the context and the model uses it to produce a much worse answer.
4. **Clash** — the context accumulates facts or tool results that contradict each other, and that internal conflict ends up degrading the reasoning.

In the Stream It session there were at least two of these:
- **Distraction:** the Docker log ran thousands of lines and ate most of the window.
- **Clash:** the design document described the pipeline as already normalizing every frame to a constant 1080p (which was the fix being aimed at), but the deployed code did not do that yet. Document and reality disagreed, and the agent trusted the document.

"Protect the model's attention" means exactly this: keep these four from happening.

## Where the primitive sits `[topic: primitive boundaries — RAG vs. memory vs. context management]` `[entity: Dirac]`
In the harness-engineering deep dive this was primitive three in a stack of 10. Context management sits right after context delivery and right before the tool layer. The job is to decide what enters the model right now: retrieval, ranking, summarization, compaction, context assembly. The names on the tools change; the job does not.

One boundary drawn up front, because this primitive gets blurred with two neighbors:
- **It is not RAG.** Dirac covered retrieval-augmented generation in his deep dive — that is the layer that asks what knowledge exists that could be pulled in. Context management is the next decision: of all the things we could pull in, what actually goes into this prompt on this turn.
- **It is not memory.** There was a whole deep dive on memory — that is about what survives between runs. Context management is narrower and more immediate: it is about this window right now.

The narrator keeps them separate like this:
- **Delivery** is what is reachable.
- **Memory** is what sticks around.
- **Context management** is what makes it onto the desk in front of the model for the current turn.

## The naive approach: "put it all in the window" `[topic: long-horizon tasks]`
Start with the simplest thing that could work, because it is what most early agents actually do: take everything that looks relevant and put it into the window — the ticket, maybe the linked log, the design document, the file the agent had opened, every tool result so far. Context windows are big now — hundreds of thousands of tokens — and the frontier models run up to a million. So why not?

For a short task this might genuinely work. The trouble shows up exactly in cases like Stream It, where the task runs long. The term used here is **long-horizon tasks.** Tool output piles up turn after turn. The Docker log alone was huge. The design document is partly stale. Now the model is spending its attention reading thousands of lines of historical notes to answer a question about today's behavior. You did not make the agent smarter by giving it more — you gave it more to be distracted by. And you are paying for every one of those tokens on every single turn (returned to later, because it matters more than people think).

The rest of the talk is four moves for doing better than "put it all in." Lance Martin from LangChain frames context engineering as four moves — the cleanest model out there: **write, select, compress, and isolate.** The narrator takes them in the order they tend to bite on a real task — **select, then compress, then write, then isolate** — all on the Stream It bug.

## Move 1 — Select `[topic: selecting the right slice]` `[entity: Codex]` `[entity: Hermes]` `[example: stream-it-encoder-bug]`
Instead of dumping everything, pull the slice that this turn actually needs. For the Stream It agent, good selection looks like: when the work is about the encoder restarting, bring in the encoder code and the recent server logs; do **not** bring in the score-overlay rendering, the YouTube authentication flow, or the parts of the log that are just normal startup noise.

This sounds obvious until you notice how much of it the harness has to do for you. The agent cannot read the whole repository to decide what is relevant — that would defeat the purpose. So selection itself has to be cheap and approximate: e.g. embeddings over files, ranking by recency and relevance, a search index, descriptions it can scan without loading the full thing.

### Tool selection is the clearest example
In the talk, Lance points to research showing that tool selection starts to break down as the tool set grows. He puts the rough edges at:
- **In the tens of tools** — the first sign of trouble.
- **Around a hundred** — where real failures show up.

Those are his approximations from the talk; the underlying papers test much bigger tool sets, so don't quote the exact numbers — but the direction holds: past some point, you cannot just hand the model every tool. Instead your harness retrieves the relevant tools first, the same way you would retrieve relevant documents. If you are building your own harness, this is the first place to reach for retrieval: **do not register all your tools on every call — embed the descriptions and pull in only the handful this task needs.**

General principle: the harness is constantly choosing a slice. Get the slice right and the model looks brilliant; get it wrong and the model looks careless when it really just never saw the right thing.

### Selection across time — Codex vs. Hermes `[topic: cross-session selection]` `[entity: Codex]` `[entity: Hermes]` `[entity: Claude Code]`
Selection gets more interesting than just ranking files. The Stream It ticket linked to an earlier session — the one where the encoder had already been dug into and its behavior learned. That conversation is not in the current window; it happened days ago in a different session. How does the agent get at it? Entirely a harness decision. The narrator uses **Codex** (OpenAI's CLI agent) and **Hermes** (the new research agent) as two anchors because they make opposite choices.

- **Codex** keeps each session's history to itself. There is no built-in way to load another session's conversation into the current one. That was true for the earlier Stream It work too, which actually ran in **Claude Code** [flag: attribution inferred] — Claude Code isolates sessions the same way. The earlier thread is sitting in a file on disk, but the agent cannot reach into it unless the user goes finds it or explicitly asks the agent to read it. The selection Codex *does* do is over the project: it walks `agents.md` files from your working directory up to the repository root and includes those within a small (few-byte) budget.
- **Hermes** makes the opposite choice. It stores every session it has ever run in a **SQLite** database with full message history and **FTS5** full-text search over it, and gives the model a session-search tool. So when a ticket points back to last week's work, the agent can pull the thread using a function/tool it has, select just the part of that old conversation that matters, and drop it into the current window. That is selection across time, not just across files.

Same situation — whether the agent can recall last week is a harness decision, not a model one. This is exactly the boundary from before: **storing** the old session is a memory job (primitive six); **choosing to pull a slice of it back** into this turn is context management (this primitive). Codex and Claude Code, by default, do not.

### Position matters — "Lost in the Middle" `[topic: position in the window]` `[example: encoder-code-buried-in-middle]`
Getting the right material into the window is necessary but not sufficient — where it lands in the window also changes whether the model actually uses it. There is a well-documented finding called **Lost in the Middle**: the model reliably uses information at the very start and the very end of a long context, and gets unreliable about everything in the middle. So you can select the perfect file, bury it in the middle of a huge window, and watch the model act like it was never there. (This was some time back and things might have changed, but it's an interesting point.)

In the Stream It session, the encoder code was actually stuck in the middle behind the log, and the model skimmed right past it. Its position more than its presence is what kept it from getting used. Put that same code near the end next to the question, and the model will eventually lean on it. **So selection is two decisions, not one: what goes in and where it sits.** Most people think only about the first; the second is free attention left on the table.

## Move 2 — Compress `[topic: compaction of running history]` `[entity: Codex]` `[entity: Hermes]` `[example: stream-it-encoder-bug]`
Selection gets you a good slice, but on a long task even a good slice keeps growing — every turn adds to the output. The Stream It session was 40 turns [transcribed "4 40 turns"] and climbing. So the second move is compression: summarize the running history, trim what is no longer load-bearing, replace the raw thousands of lines of log with the handful that actually shows the problem. **A good compaction is not "make it shorter" — it is "make it shorter without losing the things the next turn needs."**

### What the better harnesses keep in a compaction
They tend to preserve the same handful of things:
1. **The goal** we are working toward.
2. **The constraints and decisions** already locked in.
3. **What is done** — the progress, and what is blocked.
4. **The key files and facts** in play.
5. **The next step.**

That is roughly what you would write a teammate before going on vacation — enough that they can pick up the work without rereading the whole thread.

For the Stream It agent, a good compaction at turn 40 would say: the goal is to fix the choppy, low-resolution video; we ruled out the YouTube side; the suspect is the encoder tearing down and respawning every time the WebRTC resolution changes; here are the two files; and the next step is to stop the resolution from collapsing upstream. That is a few hundred tokens standing in for tens of thousands.

### Codex vs. Hermes on compaction `[script: hermes-vs-codex-compaction]`
- **Hermes** checks before each turn whether it is getting close to its compression threshold; when it crosses it, it runs a compression pass and rebuilds its system prompt. The default threshold is **50% of the window**, and you can push it to about **70 or 80%.** One detail worth getting right: when it rebuilds, it does not surgically swap out one section — it rebuilds the whole prompt. What makes this safe for caching is that the stable part (the identity and the tool guidance) is byte-for-byte the same every time, so it comes back identical. What actually refreshes is the volatile part — the memory snapshot and the session metadata.
- **Codex** makes a different bet. Rather than one big compaction event, it enforces hard limits on every piece going in. Its own rules (blunt, and the narrator loves them):
  - No single item larger than **10k tokens** — every fragment has a hard cap.
  - Any new item that could cross **1,000 tokens** gets flagged for manual review.
  - Skills are budgeted at **2% of the context window.**
  
  So Codex arranges things so the context fills more slowly; and it also has a limit at which it will do a Hermes-like compaction. The Stream It log would never get into Codex at full size in the first place — it would be capped or truncated on the way in.

Neither approach is wrong: one trims continuously at the door, the other does a bigger cleanup when the room fills up. But they are different reliability bets, and it is worth knowing which one your harness is making.

### The two costs of compression `[topic: compaction is lossy and costs an LLM call]` `[example: docker-log-flattened]`
1. **It is lossy by definition.** You are throwing away tokens and betting you kept the right ones. In the Stream It session, aggressive compaction might flatten the Docker log down to a single comment like "video quality is unstable" — true, but useless. What it throws away is the actual smoking gun: that the delivered resolution oscillated between **1280×720 down to 904×508**, and the encoder was restarting hundreds of times. The agent then spends turns rediscovering what it already knew.
2. **The compaction is itself an LLM call.** It takes time and tokens, and if you trigger it too aggressively or too often, you are spending tokens to save tokens and thrashing the agent's momentum every time. There is a sweet spot: **compacting more is not the same as better.**

### Who controls the triggers `[topic: compaction as a design surface]` `[entity: Claude Code]`
How much say you get is itself a harness decision:
- **Hermes** has a compression threshold you set in config (defaulting to about half the window), and it will even fence off the first few and last several messages so a compaction never touches them — which lines up with Lost in the Middle: the head and tail of the window are high-value seats worth protecting.
- **Codex** goes further in one direction: it lets you set the token limit where auto-compaction fires, and lets you swap in your own compaction prompt. Sit with that last one — you can hand the harness your own instructions for how to summarize, so the compaction step stops being a black box and becomes something you design. If building your own harness, treat the trigger and the compaction prompt as design surfaces, not defaults to inherit.
- **Claude Code** (the harness the narrator was in for Stream It) is stricter: you can toggle auto-compaction and give a one-time focus on what to keep, but you cannot move the threshold.

The habit the narrator leans on no matter the harness — the one lever that is always yours: **get the things you cannot afford to lose out of the conversation entirely, so a compaction has nothing to delete.** That leads to move three.

## Move 3 — Write `[topic: writing context out to disk]` `[entity: Dex Horthy]` `[example: stream-it-scratch-file]`
If compression is lossy, the fix for the things you cannot afford to lose is to stop keeping them in the conversation at all — write them down somewhere outside the window where you can reload them on demand. This is the move that changed how the narrator actually runs long tasks.

For the Stream It agent, writing context out looks like a scratch file. As the agent confirms things, it writes them to a working note:
- The suspect is the encoder restart storm.
- Here is the log signature with the resolution drops.
- Here is the file where the teardown happens.
- Here is the fix we already ruled out, and why.

That file lives on disk. It is not competing for space in the window at all, and when the conversation gets compacted, the note survives untouched because it was never in the conversation to begin with.

**Dex Horthy from Human Layer** takes this further into a full workflow (the clearest framing the narrator has seen). He has the agent write a **research file** and a **plan file** before it writes the code. (This sounds similar to plan mode but is slightly different.)
- The **research file** lists the relevant files and line numbers so the agent is not searching blindly later.
- The **plan file** spells out the changes.
- Then each implementation step runs in a **fresh context window** seeded by the plan, rather than dragging the whole chat history along.

He reports keeping his working context under **40% of the window** this way, and shipping a lot of code without opening most of the files himself. Those are his numbers from his talk, and they line up with what the narrator has felt on smaller tasks.

One boundary to keep clean: writing a scratch note for the current task is context management; if that note is meant to outlive the task and inform future runs, now it is **memory (primitive six).** Same file on disk, different job, depending on whether you reload it in the next session/month or not.

## Move 4 — Isolate `[topic: splitting work across windows / subagents]` `[example: docker-log-subagent]`
Select, compress, and write all operate on one window. The fourth move admits that sometimes one window is the wrong unit and you should split the work across several. That is isolation: give a piece of the task its own context, let it run, bring back only the result.

The Stream It case has an obvious spot: searching that huge Docker log is exactly what you do not want your main window to do. So you hand it to a subagent. The subagent's whole job would be to find the restart pattern and the resolution changes in the log. It reads the entire log in its own context, burns whatever tokens it needs, and returns the answer to the main agent — something like "**226 restarts**; here is the resolution collapse sequence" — and the main window never sees the other few thousand lines the subagent went through.

That pattern shows up everywhere once you look:
- A sandbox runs and executes something and returns the value, not a 10,000-line print log / stdout.
- A search subagent returns the answer, not the transcript of how it found it.

Sandboxing is its own primitive, and subagents are primitive eight; this is the context angle on both. **Isolation is how you keep one agent's mess out of another agent's window.** What it buys you is total capacity — five windows can hold more than one. What it costs you is coordination, and the moment you are coordinating windows you are handing off to orchestration (a different primitive and a different deep dive).

## The hidden cost: prompt caching & assembly order `[topic: prefix caching and cache invalidation]` `[entity: Hermes]` `[entity: Codex]` `[script: codex-caching-rules]`
Here is the thing most context-engineering talks skip, and the one the narrator would least want you to miss. So far context has been treated as if the only question is *what is in the window*. There is a second question that costs real money: **in what order, and how stable is it.**

Modern models cache the prefix of your prompt. If the first however-many-thousand tokens are byte-for-byte identical to last turn, you do not pay full price to process them again — it is discounted, cheaper, and faster. **This can be up to 90% discounted.** But the moment you change something early in the context, every token after it is now uncached and you pay full price again.

This changes how you think about the four moves: every time you reselect, re-rank, or compress, you are potentially invalidating the cache. A harness that reshuffles its context every turn can be correct and still slow and expensive.

How the two systems design around it:
- **Hermes** builds its system prompt once per session and reuses it across every turn. In normal operation, the thing that triggers a rebuild is compression — a deliberate choice to keep the cached prefix stable. It even keeps volatile stuff (like later having extra memory) out of the cached prompt and injects it into the turn's user message instead, so the prefix stays frozen.
- **Codex** writes it into its rules in plain language: *build context up incrementally, do not rewrite history, and avoid frequent changes that cause cache misses.*

So assembly order is a performance decision, not just a correctness one — which is why both are built to put the stable things first (identity, instructions, tools) and keep the changing things last.

The flip side is a warning for anyone choosing or configuring a harness: if it reshuffles the window every turn to surface the right files, it is quietly blowing the cache and paying full price for the prefix again — a cost that hides in the bill rather than the output, which makes it easy to miss. If building your own harness, get this right before any other clever retrieval: **freeze a stable prefix (identity, tools, instructions) and let only the tail of the context move from turn to turn.** Get that wrong and every other optimization is fighting your own cache.

## The two harnesses side by side `[topic: Codex vs. Hermes summary]` `[entity: Codex]` `[entity: Hermes]`
The narrator held this comparison table until now on purpose — it only makes sense once you've watched both systems make each move. The shared pattern is the takeaway, more than the specific cells. Both harnesses:
- Do **bounded assembly.**
- Keep a **stable cached prefix.**
- Use **progressive disclosure** — loading the lightweight description first and the heavy body only when needed.

Where they differ is the bet:
- **Codex** bets on stricter per-item discipline at the door.
- **Hermes** bets on a flexible window with reach-back across sessions.

Which to prefer:
- If your work is mostly inside one repository and one session, the Codex style feels right.
- If you live across many sessions and want the agent to remember last week's and last month's work, the Hermes style earns its keep.

For anyone building their own harness, these two are reference points rather than a menu:
- **Codex** shows you discipline at the door — hard caps, a configurable compaction trigger, a compaction prompt you control.
- **Hermes** shows you a flexible window with reach-back — session search, protected head and tail, one stable prompt per session.

Most harnesses the narrator would build land somewhere between the two; knowing which knob each reached for makes it easier to pick your own.

## Observability — you usually can't see the window `[topic: verification & observability of context]` `[entity: Codex]` `[example: stream-it-turn-40]`
Everything described assumes you can see what is in the window. Most of the time you cannot — and that is the quiet reason these problems persist. When the Stream It agent got wonky at turn 40, the narrator's first instinct was to rewrite the prompt or change the model. What actually helped was looking at the context: what is in this window right now, and how many tokens is each part eating?

Harnesses that expose this make it much easier. Codex tracks a token budget and can surface window usage. A lot of tools now have some version of a context readout — a way to ask "what am I actually holding." The first time you look, it is usually a surprise: half the window is a log you forgot was there, or three copies of some related comments/notes, or a tool result from 20 turns ago that has no business still being present.

Models are getting better, but this ties back to the last primitive in the stack — verification and observability. You cannot tune selection, compression, or writing if you are doing it blind. The habit to build is simple: **before you think about optimization and fixes, look at the window.** Most "the model got dumb today" complaints you hear everywhere are really "the window is a mess" issues most of the time.

## The workflow: intentional compaction `[topic: research → plan → implement]` `[entity: Dex Horthy]` `[example: stream-it-workflow]`
Separately the four moves are techniques; together they become a workflow. It boils down to what Dex calls **intentional compaction:** research, then plan, then implement.
- **Research phase:** the agent explores and writes out what it found — the relevant files, the suspect code, all the things discussed. That is the write move used early. The output is a research file a human can read, which on the Stream It bug is a one-page note instead of a 40-turn transcript [transcribed "40-ton transcript"].
- **Plan phase:** the agent writes the intended changes to a plan file. You review the plan, not a raw diff of code lines. If the agent misunderstood how the encoder responds, you catch it here — where it costs one comment instead of a day.
- **Implement phase:** the agent works from the plan in a fresh window. It is not dragging the entire research conversation along — it selected what it needed, wrote the rest to disk, and kept the window clean.

The reason this works is the same reason any of this works: **less junk in the window means more attention on the task at hand.** Every step is just the four moves applied on purpose instead of by accident.

If you are building a harness, bake this in as a default rather than leaving it to the user: a research step and a plan step that each write to disk, then an implement step that starts from the fresh plan. You are encoding good context hygiene into the tool itself instead of hoping someone runs it that way. A common good pattern people already use: do a lot of research via subagent (the right move), but **have that subagent write the findings to a file**, so next time the agent just reads that file and it never even comes into context.

## Closing — the question to ask when an agent gets "dumb" `[topic: diagnosing context failures]` `[example: stream-it-resolution]`
Back to where it started: the Stream It agent losing the thread at turn 40. The question the narrator now asks (more useful than "the model is not good enough"): when an agent gets dumb mid-task, walk the four moves and ask which one let you down. Then the meta-question under all four: **could I even see what was in the window when it happened?** If the answer is no, that is where to start, because you are guessing otherwise.

Most of the time, one of those five [note: narrator says "five" but enumerates the four moves below] [flag: attribution inferred] is clearly the culprit:
- **Select** — Did it ever have the right thing, or was the right thing just buried somewhere?
- **Compress** — Did the summary throw away one of the key details?
- **Write** — Did it lose the work it should have parked and written to disk?
- **Isolate** — Did one giant context drown a subtask and dissolve its own window?

In the Stream It session it was **select and compress together:** the Docker log took most of the context and buried the signal, and then a hasty compaction deleted the signal entirely. Once the narrator saw that, the fix was the kind you can actually make — send the log to a subagent and have it write its findings to a file, so neither one can crowd the window or get summarized away. Once the window was clean, the agent got it: it found the real issue, which was upstream of the encoder. Not because the model was different — it was the same model finally looking at the right few hundred tokens where the answer was.

### Why this deserved a whole deep dive
Context management is invisible when it works and looks like stupidity when it fails. A great context setup just feels like a sharp agent; a bad one feels like a model that got worse overnight — which sends you off tuning the wrong thing. A lot of the time when people complain about **OpenClaw** or **Hermes** getting worse (or even a plain agent getting worse), it most likely is a context-management issue — those agents changed something in how they do context management, and it shows up as "getting worse." So watch the changelog of what they change in the agent itself, for anything to do with context management.

The shift to make is in the question you ask: when an agent disappoints you on a long task, don't jump straight to the model — ask **what was in the window, and which of the four moves you got wrong.**

What context management is **not**:
- It will not fix a model that genuinely cannot reason about an encoder pipeline.
- It will not invent knowledge that was never delivered — that is the retriever layer's job.
- It will not remember anything between runs on its own — that is what the memory deep dive was about.

What it does is narrow, and it carries a lot of weight: **it decides what your model is looking at this time.** On a long task, that decision quietly determines almost everything.

### The habit for everyone (build or just use)
Whether you build a harness or just use Claude Code or Codex, the habit that pays off most across all four moves: **look at what actually gets sent to the model** — the real request (system prompt, messages, tool list) in the form the model receives them, not the polished transcript in the UI (which is a great start). Half of the "why did it do that" moments have the same answer once you look: your `agents.md` was never the payload, the skill description was never loaded, or compaction quietly dropped the decision the agent later contradicted. Both Claude Code and Codex will show you a version of what they send if you go looking.

To make it a habit rather than a one-off, tracing tools — **Langfuse, Langsmith,** or any tool that speaks OpenTelemetry conventions — will capture the full prompt, messages, and tools on every call, so you see exactly what reached the model and when. It also makes the ecosystem legible: people build plugins, extensions, and skills that quietly do these four moves for you (one compresses your history, one adds session search, one swaps in a memory file, one trims your tool list). Once you read what reaches the model, you can see what each one is actually injecting and whether it helps or just adds noise. **Understanding the primitive is what lets you judge the thing built on top of it.**

Whether building a harness or just trying to get more out of one, the question is the same: **What is in the window? Which of the four moves put it there?**

---

## Examples & case studies
- **Stream It encoder bug (spine of the whole talk)** — Personal app broadcasting a live cricket match to YouTube from a phone (WebRTC → Node/FFmpeg re-encode → YouTube). On cellular: choppy, low-res video and garbled/noise-like audio. Agent theorized FFmpeg encoder restarting; around **40 turns** in it degraded (reopened an already-edited file, re-proposed a ruled-out fix, contradicted a shared decision). Root cause of the *agent* failure: distraction (thousands of lines of Docker log) + clash (design doc claimed constant-1080p normalization the deployed code lacked). The point: same model, same weights — the window got crowded.
- **Encoder code buried in the middle** — The right file was selected but placed mid-window behind the log; model skimmed past it. Illustrates "Lost in the Middle" — position, not presence, kept it unused.
- **Docker log flattened by compaction** — Aggressive compaction reduced the log to "video quality is unstable" (true but useless), discarding the smoking gun: resolution oscillating **1280×720 → 904×508** and the encoder restarting hundreds of times. Illustrates compression being lossy.
- **Docker-log subagent** — Isolation: subagent reads the whole log in its own context and returns "**226 restarts** + resolution collapse sequence"; main window never sees the thousands of lines.
- **Dex Horthy's research/plan/implement workflow** — Keeps working context under **40% of the window**; ships a lot of code without opening most files himself.
- **The final fix** — Send the log to a subagent that writes findings to a file → clean window → same model finds the real issue (upstream of the encoder) in "the right few hundred tokens."

## Named entities
- **Stream It** — the narrator's personal app; broadcasts a live cricket match to YouTube from a phone. Running example throughout.
- **WebRTC** — protocol the phone uses to send video to the server.
- **Node server / FFmpeg** — re-encodes the incoming video and pushes it to YouTube.
- **YouTube** — the broadcast destination; the "YouTube side" was ruled out as the bug cause.
- **Docker** — the server's Docker logs (thousands of lines) were the main context hog.
- **Drew Brunick** [likely Drew Breunig] [flag: attribution inferred] — author of the breakdown of how long context goes bad (poisoning, distraction, confusion, clash); narrator explicitly unsure of the name spelling/pronunciation.
- **Lance Martin (LangChain)** — frames context engineering as four moves (write, select, compress, isolate); cited on tool-selection breakdown (~tens of tools = first trouble, ~hundred = real failures).
- **Codex** — OpenAI's CLI agent; one of two anchor harnesses. Discipline-at-the-door bets: per-session isolation, walks `agents.md`, hard caps (no item >10k tokens, items >1,000 tokens flagged, skills ≤2% window), configurable compaction trigger and prompt, tracks token budget.
- **Hermes** — a "new research agent"; the other anchor harness. Flexible window with reach-back: SQLite + FTS5 session store, session-search tool, compression threshold default 50% (pushable to ~70–80%), fences off head/tail messages, one stable prompt rebuilt only on compression.
- **Claude Code** — the harness the narrator used for Stream It; isolates sessions like Codex; can toggle auto-compaction and give one-time focus but cannot move the threshold.
- **agents.md** — project files Codex walks from working dir up to repo root (small byte budget).
- **SQLite / FTS5** — the database and full-text-search Hermes uses to store and search all past sessions.
- **"Lost in the Middle"** — documented finding: models use start/end of long context reliably, middle unreliably.
- **Dex Horthy (Human Layer)** — advocate of research-file + plan-file workflow and "intentional compaction" (research → plan → implement); reports keeping context under 40%.
- **Dirac** — colleague who covered RAG / retrieval-augmented generation in his own deep dive.
- **RAG (retrieval-augmented generation)** — the delivery layer ("what knowledge exists that could be pulled in"), distinct from context management.
- **OpenClaw** — an agent people sometimes complain is "getting worse," often actually a context-management change.
- **Langfuse / Langsmith** — tracing tools that capture full prompt/messages/tools per call.
- **OpenTelemetry** — conventions such tracing tools speak; any compliant tool works.

## Compaction notes
- **"Drew Brunick"** kept as spoken (narrator flags own uncertainty: "I might not be saying the name correctly"). The real-world referent is almost certainly Drew Breunig (author of "How Long Contexts Fail"); marked `[flag: attribution inferred]`, not silently corrected.
- **"one of those five"** (closing diagnostic) — the narrator says "five" but immediately enumerates only the four moves (select, compress, write, isolate). Preserved verbatim with a note and `[flag: attribution inferred]` rather than silently changing to "four."
- **"4 40 turns"** / **"40-ton transcript"** — transcription artifacts for "40 turns" and "40-turn transcript"; resolved to 40 with the raw form noted, consistent with "turn 40" used elsewhere.
- **Earlier Stream It work "ran in Claude Code"** — line reads "StreamIt Work 2, which actually ran in Claude Code"; read as "the earlier Stream It work too"; `[flag: attribution inferred]`.
- Minor spoken stutters normalized: "pushes it it pushes it," "choice choices," "makes the opposite chores" → "makes the opposite choice."
