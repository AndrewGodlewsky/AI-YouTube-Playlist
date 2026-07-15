# Wayfinder Live Demo — Building a TikTok Creator Spec Inside the Course Video Manager

## Metadata
- **Source:** AI Hero creator — Matt Pocock [flag: attribution inferred] (name never stated on-stream; inferred from "ask mat skill", AI Hero, and the Total TypeScript monorepo references)
- **Participants/speakers:** Single narrator (livestreamer) + live chat audience asking questions (chat handles referenced: "Powell", "fuzzy"); audience geography called out: Turkey, Pakistan, Germany, Italy, Belgium, Mexico, Uzbekistan
- **Original format:** Live stream transcript (already cleaned)
- **Content type:** Live tool demo + Q&A commentary
- **Key topics:** Wayfinder skill (pre-spec grilling orchestrator), agentic spec-creation workflow, decision vs implementation tickets, prototype-driven UI decisions, model/effort selection, TikTok/YouTube-Shorts posting pipeline design
- **Named entities:** Wayfinder, Grill Me (GrillMe) skill, CVM (Course Video Manager), TikTok, TikTok API, TikTok Content Posting API, YouTube Shorts, Instagram, Twitter, schema.ts, videos table, Opus 4.8, Fable / Fable 5, GPT 5.6, Claude Code, Claude AI, Codex, ChatGPT, remotion, remotion lambda, Total TypeScript Monorepo (Repos.ts), mycomp remotion project, OBS, WhisperFlow, Herder, VS Code, WSL, prototype skill, domain modeling skill, "to spec" (a.k.a. "2PRD"), "to tickets", code review skill, "improve code-based architecture" skill, "writing great skills" skill, "ask mat" skill, AI Hero, Buffer, Dropbox, Zapier, Stream Deck, GitHub, GitHub Actions, caveman (skill), open code (OpenCode), open spec, Aukra/"Awkward" IDE, Whisper (transcriptions), Twitch, Sky
- **Concepts/frameworks introduced:** Wayfinder ("charting the map" / finding the way through the fog); the agent stack model (model → harness → environment); decision tickets vs implementation tickets; progressive disclosure of context; enums-over-booleans convention; effort trade-off (quality vs latency); format enum (standard vs short) / form-factor intent

## Contents
- **What Wayfinder is** — evolution of Grill Me; a pre-spec orchestrator over grilling sessions.
- **The dictated feature request** — TikTok creator inside CVM; verbatim dictation.
- **The map & destination** — locking decisions into a spec, not building; nine-ticket breakdown.
- **What is a "TikTok video"?** — data-model grilling; same videos table + new attribute.
- **Boolean vs enum decision** — worked reasoning; the `format` enum (standard vs short).
- **The agent stack model** — model / harness / environment; 50/50.
- **Running four parallel grilling sessions** — spawning agents per decision ticket.
- **Research tickets auto-run** — platform upload APIs; findings committed to tickets.
- **Prototype tickets** — raising fidelity; press-to-talk, grid, editor variants.
- **Render/caption pipeline decisions** — remotion prior art; extract standalone repo, shell out.
- **Posting lifecycle & the TikTok audit blocker** — unaudited-app requirements; Buffer/Dropbox/Zapier workaround.
- **Model & effort choices; Q&A asides** — Opus medium, agents-vs-skills, code review, tokens.
- **Wrap-up & the full workflow** — map → to spec → to tickets → implement → code review → human review.

---

## What Wayfinder is `[topic: Wayfinder overview]` `[entity: Wayfinder]` `[entity: Grill Me]`

The streamer has about an hour to demo Wayfinder ("an absolute banger… the tool's really fun"). Wayfinder is "a sort of evolution of the Grill Me skill" — "a way of figuring out huge chunks of work all together and all in one piece."

- Wayfinder is all about the **pre-spec stage**. "The idea of Wayfinder is we're gonna use it to create a spec that we're then going to implement." Goal for the session: reach the spec stage.
- Mechanism: "it's gonna run a grilling session and it's going to find the way from where I am now to where we're going. So it's essentially charting the map." It first looks through the codebase — "see what's around, see what's available in the code base" — then starts quizzing the user.
- Wayfinder infrastructure exists on GitHub. Before starting, the streamer checks that no environment variables are exposed and checks existing agents.
- **TLDR (stated later, line 422):** "Wayfinder… helps you find your way. It's an update on Grill Me that… instead of having a single grilling session, it's an orchestrator over grilling sessions."
- Wayfinder degrades gracefully: "Wayfinder will sort of just degrade down to grill with docs instead" — usable for smaller-scope specs too.
- The new flow diagram (verbatim, line 133): "You either do grill with docs, if that's what you're more comfortable with, or you can do Wayfinder, then you do to spec to turn it into a specification, because probably if you're using Wayfinder, it's going to be more than one coding session to get there. Then you do to tickets, then implements, then code review."
- **Confusing point flagged (line 909):** "the idea that you use Wayfinder for everything. You don't use any of the sub skills."
- **Q (audience):** Really like it better than Grill Me? → "Good. That's what I want to hear."
- **Q:** Would you use Wayfinder for smaller-scope specs? → Yes (degrades to grill-with-docs).
- **Q:** Wayfinder is connected to domain modeling → affirmed ("Yep").
- **Q:** "Used it wrong to make one of your projects instead of using the Wayfinder skill — always use the skill the issue says to." → "Okay, yeah. Whenever you pick up a decision ticket, you've got to use Wayfinder."
- Agent renamed for the run: "Wayfinder — TikTok player." Model choice: **Opus 4.8** — "I've found that Opus 4.8 is perfectly fine for grilling. I don't necessarily need Fable for this bit."
- On session persistence / picking up work later (line 65): "Mostly the way I do it is I just stream and then I just make the video unlisted so that people who tuned in can find it again, but I like to keep my main thread pretty tight."

## The dictated feature request `[topic: feature dictation]` `[entity: CVM]` `[entity: TikTok]` `[script: opening dictation]`

Dictated via WhisperFlow (confirmed line 113 "this is Whisperflow"; line 810 "I'm using WhisperFlow to dictate"). Verbatim dictation:

> "Now I would like to extend my existing video app that we're in right now, the course video manager, to have a TikTok creator. The way this should work is we should use the normal videos, and I think I need like a new style of video player, or you reusing the same logic in the video player, but it should look slightly differently. And I want to investigate what the TikTok API exposes so that we can potentially upload from the CVM and also upload from YouTube as well."

Second dictated addition (the remotion prior art), verbatim:

> "The other thing we need to bear in mind here is that there is a repo on this computer called Repos.ts total TypeScript Monorepo. This is from a previous iteration of this workflow where I used a CLI to just take the most recently updated OBS video and add subtitles to it. So there is a remotion repo inside here, which I think we might need to extract out into its own repository."

Context on the Total TypeScript monorepo: "there's definitely too much in the Total TypeScript monorepo, which is now deprecated. I don't really want to keep it around… I'm not quite sure what to do there." This uncertainty is the point: "Notice how much fog there is in this. Like we don't know the way yet. This is what Wayfinder is doing. It's helping us find the way."

## The map & destination — decisions, not building `[topic: map & destination]` `[entity: Wayfinder]` `[script: Wayfinder destination]`

Wayfinder reframes the request (verbatim, line 56–59): "So you've described a fairly big idea. TikTok creator inside CVM that reuses your normal videos, has a new but similar video player styled differently. Because this is a Wayfinder effort, the map's job is to find a way, resolve the open decisions, not to build the thing."

- The destination = "a locked set of decisions, a spec that I can hand over to an implementation agent, not working upload code." Confirmed: "We want a spec to be created, we don't want to start implementing."
- Wayfinder "chunks a broad requirement into more focused, smaller grilling sessions… It tries to figure out the frontier of decisions and then charts your way through them."
- Proposed map (verbatim, line 156–157): "a decision-complete spec for a TikTok creator in the course video manager… subtitled vertical render pipeline using the remotion prior art… posting to TikTok and YouTube Shorts, execution is out of scope."
- The map proposes a **nine-ticket breakdown**. The streamer approves without reading each ("I'm just going to say, yeah, looks good, bro"), then has it create **real GitHub issues** in a **public repo**. Note on style: "Usually I might do a little pass at this, but we're on live stream, so I'm not going to."
- The map itself is terse: "A lot of what it does is it delegates out to subtasks and these decision tickets."
- Ticket breakdown observed (line 208–219): three open tickets to grab — one **grilling session** ("we need to have a conversation about something"), one **prototype** ("we need to actually have a play and mess around with some code"), another **grilling session**; **four research tasks** (Wayfinder "is going to actually just start spawning agents to tackle those research tasks now… done and reported back"); plus **blocked** tickets (behind other decisions) and **not-yet-specified** items (verbatim examples: "How do we have the set of ideas backlog for TikToks? How do we do caption styling? How do we tie this to the deliverables calendar?").
- Blocking relationships: "The way it generally works is that it generally gets the blocking relationships really nicely."
- **Not GitHub-dependent:** "you don't have to use GitHub for this… It just works [for non-public repos], right? Because you've got a GitHub auth token, it's authenticated as you." Later: "It is not dependent on GitHub, you can set it up any way you like."
- **In-ticket scheduling (line 477):** "when you're in a ticket, you can schedule other tickets… You can put more tickets onto the map." This solved a Grill Me pain: "if I found something that I knew I couldn't tackle in this session, how would I handle it? I would probably just hand off to another grilling session… but there was nowhere tracking all of it."
- Config for the run: "This is on Opus 4.8, Claude Code, medium effort."

## What is a "TikTok video"? — data-model grilling `[topic: data model]` `[entity: schema.ts]` `[entity: videos table]`

Wayfinder asks what a TikTok video is relative to existing videos. Answer, grounded in the schema:

- "Inside our schema, so schema.ts, there is a concept of videos here. So it's a videos table. It's got ID, lesson ID, pitch ID. There's already a concept, I think, that is good enough for this."
- "TikTok video shorts are vertical portrait clips."
- Wayfinder initially recommended reusing "the normal videos" loosely; the streamer rejects it ("it's got this wrong, this recommendation. I don't want to do that"). Decision: **"make it an existing video using the same videos table. It's just a different attribute on it."** Different attribute → "different ways that we then post it, different ways that we then turn it into a real thing."
- **Explicit attribute needed:** "I think we need an explicit attribute here because it needs to show up in tables properly."
- UI placement uncertain: "Not sure whether this is going to be a new top-level list of videos — that probably does make sense. I don't know whether they relate to pitches as well. Because potentially you could make a TikTok video from a pitch."
- **Low friction to create:** "There should be extremely low friction to create. So low friction, no required pitch link, I think is correct."
- Later refinement (line 269–276): the attribute's axis. Wayfinder notes the ticket "floats kind with values short and lesson, but those two aren't opposites. A standalone pitch video is neither a lesson nor a short, it's a long-form landscape video." Resolution: "form factor intent only… This video is a short-form vertical thing. I'll post [to] TikTok shorts. I think this is a standalone video… with a new attribute and might need to be filtered and shown differently in that same UI."
- Footage-first vs shell-first (line 316–328): Wayfinder asks whether TikTok creation should be "footage first, shell first, or both" ("Ooh, great question"). Context: "OBS import appends clips to an already-existing video." Decision: **"I think what I want is to press a button and then to start talking."** Plus: "I would love to then use AI to generate from the transcript the name of the video and any description metadata that needs to come with it."

## Boolean vs enum — worked reasoning `[topic: enums over booleans]` `[example: format enum]` `[entity: Wayfinder]`

Research agent surfaces "the tension": "The repo has a stated convention for picking enums over booleans (pause type, silence length)." The streamer agrees strongly and works through *why*:

- "I generally much prefer enums over Booleans, especially in categories where it could expand outwards. So I think a type makes most sense here."
- Full reasoning (verbatim math, line 298–304): "It would be very easy for a junior… to just say, yeah, let's use a Boolean here… because the Boolean is like, okay, is it a short or is it not? But what happens if we add a third type here? Then you would need a Boolean to represent… it's not a short, it's not a video, it's something else. **You've got three Booleans there, and three times two is six** — so you've got **six possible states** of all of those different Booleans. Whereas if you use an enum, it means that you've got literally **three possible states**, because that single enumerated value can either be one thing or another thing or another thing."
- Naming: "I feel like the type might need a qualifier of some kind, like destination type… But definitely an enum." Final enum name decision: **"I think `format` makes sense… I like `format` with standard versus short."**
- Derivation: "Is there any auto-derivation? Format [is] human… I think `format` is purely human set. So this makes the migration easy because we just default to landscape." On migration: "We can run a migration script, I suppose. Because having a default in future is a little bit awkward. I don't know. It's up to you on that one." Also: "I don't want to do a backfill here. I don't want to migrate any existing videos… Let's assume that all videos are landscape for now."

## The agent stack model — model / harness / environment `[topic: agent stack]` `[example: model-harness-environment]` `[entity: Opus]` `[entity: GPT 5.6]`

Prompted by an audience comment ("Please use GPT 5.6, Opus is less intelligence"), the streamer draws his worldview of what an agent is:

- **Model** — in the middle (e.g. Opus, GPT 5.6).
- **Harness** — wraps the model (Claude Code, Claude AI, Codex, ChatGPT). "Model + harness = the agent."
- **Environment** — "the thing that the agent operates inside… That might be the file system, might be the code base, might be something else."
- Argument: "Everyone talks about swapping out the model… It's just a small part of the picture. You can make the model better, sure. But you can also — and **this is free** — you can make the harness better. Or you can try to make the environment in which the agent is acting better… there's so much more you can get from focusing on the environment and the harness. **I would say 50/50.**"
- Audience metaphor ratified (line 193): "the model is the core… but the engine is only a part of the car." (Streamer's later sign-off ties to this: "I better go and fix my son's car.")

## Running four parallel grilling sessions `[topic: parallel sessions]` `[entity: Claude Code]` `[entity: Wayfinder]`

To tackle decision tickets, the streamer spawns a new Wayfinder session per ticket by copying each issue's link into a fresh "Wayfinder" invocation. Sessions opened/renamed:

- "How videos [are] marketed [to] TikTok" / "Short-form attribute for TikTok"
- "Portrait creator view"
- "TikTok CreationFlow" → corrected to **"TikTok creation flow"** [correction: streamer mistyped "CreationFlow"/"TickTok"]

"So now I've got four sessions running at the same time, grilling about different things… I'll just sort of manage them as we go" (plus one from before going live). "I do want to make this less manual, but this is the way I'm doing it for now, and it seems fine."

- **Four-workers-in-one-window** is "a Claude Code feature… it allows me to view it from the top level. I've really, really enjoyed using this. It's excellent." Comparison: "I've tried other stuff like Herder, but Herder's a little bit buggy. I have some reports that I need to give to the guy who makes it."
- Working style: "I just wait until all of these are running, kind of figuring things out. And I just wait until one is ready for me." "Constantly trying to kill dead time here." On being active: "when I'm in the planning phase, it's my responsibility to keep the model on task. So many people are really passive with the agents when they're in this phase. You need to be on top of them, driving it. **You're the lead, they're the junior.**" Also: "No dead time. Obviously you can have a cup of tea if you like, but while I'm working, no dead time."
- Claude Code recap feature praised: "it says charting the TikTok creator Wayfinder map. I've claimed [a ticket]. I'm grilling short-form attribute — how a video is marked as a TikTok short."
- Cross-session dependency handling (line 704–708): "In general, I haven't found that to be a problem. It can happen, and when it does, you just point the sessions at each other and figure out which one needs to be done first, then finish that grilling session… hand off one to the other. You do a bit of inter-agent communication."
- Audience adoption aside (line 85): a viewer reports "Using it in OMP" [flag: attribution inferred] ("OMP" is an audience-named tool/environment, not identified on-stream) → "nice."
- Passivity aside (line 194–196): audience — "the model is the core… but the engine is only a part of the car. Why does it seem that my LLMs take me for a walk around the houses?" → "No idea. Just **stay in your seat**, I would say."
- Platforms decision: "I think TikTok plus YouTube Shorts is good. But I don't have any following on Instagram, so that would be a little bit pointless — but I would be interested in doing some research on what is possible on those platforms and how easy it would be to integrate. Because once we have it in a database, it's **extremely cheap to just start smashing it out to loads of different platforms.**"

## Research tickets auto-run — platform upload APIs `[topic: research tickets]` `[entity: TikTok]` `[entity: Twitter]` `[entity: YouTube Shorts]`

The four research agents report back into their tickets. "Now all the research decisions are resolved… all four of those research tickets are now closed." Findings (verbatim fragments):

- "Fully decoupled. Every platform has a usable upload API. Chunked."
- "It's pretty cheap actually to post to Twitter. Infers short from the file, that's fine."
- "Already short-capable with no landscape assumptions. Awesome."
- Findings are committed to a local file on a separate branch (the work-tree branch): "created on this work tree branch." This makes rich context: "the map… indicates where the decisions are and points towards the research. The research ticket itself contains a link to the actual [TikTok] docs page that was created… essentially a summary here. This is **progressive disclosure at its best.** We're pointing down the chain until we actually get to the thing that we need."
- Caveat: "One thing is I don't really like the fact that we can't really read these very easily. I suppose we could if we just asked an agent to find it for us."
- Note on volatility (line 472): "I changed the way research worked this morning, so you're probably seeing something different to how it works in real life now."
- After research resolves, the original map thread is closed: "I can close the original map thread because that is all done."

## Prototype tickets — raising fidelity `[topic: prototyping]` `[entity: prototype skill]` `[example: TikTok creator UI variants]`

A prototype ticket kicks off using the prototype skill in the repo ("I've got a video coming out about this this week"). The prototype lives on a work tree; Wayfinder gives exact run commands. Token note: "we're on only 60k tokens, which is nice."

- **What prototype does:** "it helps you raise the fidelity of the discussion… instead of just talking about text, you actually look and see some proper UI." Run flow: "CD into this repo and then run this dev server… run dev react router." Env friction: "prototype will give you 'database URL not set in environment variables'" — required env-variable fiddling. A stray SIM link / `npm install` bug appeared ("Removing non-directory… It's done a SIM link, I think").
- **First round of creation-screen variants** (line 526–553): Variant with "Press to talk / Hit record and start talking" — "very friendly… doesn't really fit the rest of the UI." Variant B: "Press a new TikTok. A grid." — "this is actually nice. I actually really like this… this is stuff that I would not have put time into or invested in. But it's just nice." **Chosen: B.** ("delightful.")
- **Feedback discipline (line 556):** "when you're in a prototyping phase with Wayfinder, you really need to hone in on detail. This is the moment that you really start hammering it." Specific feedback: "The new TikTok button in the top right is not needed since we've already got a duplicate on the page." And a schema concern: "There is some UI there that I'm not sure that we can represent in database state — the rendered versus posted. Currently we store that stuff in local storage… I wonder whether we need a grilling session to figure out how that hits the schema."
- **Editor-view prototype variants** (line 580–597, 651–678): the "top-level list experience" vs the "editing experience." Wayfinder: "Fully drop-in, tab contained, no context read. That's a clean seam. Lift as-is." Open taste question: "what actually lives in that new panel? TikTok-specific concerns… caption, vertical render trigger, posted TikTok shorts." Decision: "a separate right column that replaces the player-heavy right side" (rejecting "a third tab inside editor side panel").
  - Variant B "overlaid tab to edit captions" — "I can literally click on the captions to edit them. That's pretty wild. I don't need that, because I can usually just right-click on these to edit them."
  - **Key decision: caption editing is unnecessary** — "I don't need caption editing at all… Because the remotion workflow that we're pushing out to does its own captioning anyway. So we just don't need it."
  - Layout preference: "I like the full-screen-ish version of the player on the right. The stuff on the left is great, don't need to touch it. What I want is an action menu for the actions that are in the B section… The current video editor has an action menu, and I would like to copy that as much as possible."
- **Redirect toward reuse (line 427–430):** "The one I really want to focus on is the studio, because I want to reuse most of the video creation logic and UI that I've already got, but I just need a different view on the right-hand side… I need you to explore the real video editing code so that we maybe take the reducer that's already there, take the UI parts that are already there. We could maybe even componentize some of that stuff and pull some shared code out into this new view."
- **New-route vs integrated (line 499–523):** one prototype "stuck it on a new route" ("TikToks prototype" → "Page you're looking for doesn't exist"). Preference: "I usually find these prototypes work way better when it's integrated into the actual code — it's going to be genuinely integrating in."
- **Later posting-flow prototype** (line 741–766): "Rename shorts… press post. God, that's gorgeous." Feedback: "The video is slightly too long vertically, so it's cut off at the bottom — you need some CSS adjustment there." On the post button: "I'm intrigued by what the post button should look like, or whether it should open a modal, and what should be in that modal, but I think that's a **grilling ticket, not a design ticket.** We're already pretty deep in our context window, so let's not worry about that yet." Options placement A vs B: "On the video is quite nice. I know, I think above is just great… **A is the one I'm picking.** Doing it above the video, it looks really nice."
- **Prototyping is context-heavy:** "Prototyping is always super heavy on context, always burns a ton of context because it's having to read a bunch of files, write a bunch of files, and you're often editing stuff. So I'm used to things going to like **200k**."
- The prototype phase "produces really high-quality assets."
- **Explicit "vibe coding" framing (line 792–794):** "Note that we are vibe coding here. We're just vibe coding within prototypes. Those prototypes are then going to feed into a spec, and that spec is going to be the thing that gets shipped."
- On the work-tree pain (line 514–523): "The painful part is still the work trees — handling all of the state between the different work trees, making sure they've got dependencies installed. One thing I really want to do is put a lot of this on a remote server or use sandboxes, because it's just brutal the way it's working right now. I need to go up and copy the environments… having them on separate virtual machines or machines in the cloud would be really nice."
- On misalignment (line 695): "So much of misalignment from AI is AI not asking these questions, not understanding what your values are, what you prioritize over other stuff."

## Render/caption pipeline decisions `[topic: render pipeline]` `[entity: remotion]` `[entity: CVM]` `[example: extract standalone repo]`

- Sequencing note: closing decision ticket **1266** opened the render/caption-pipeline ticket next ("now 1266 is closed… Very cool. And that has opened up a new ticket").
- "How should the render pipeline live?" — the decision about the separate remotion repo. Decision: **defer pulling it into CVM.** Reasoning: "the thing that's in its separate repo works right now as a bridge. So I think we should probably defer this work to pull it into this repo. The reason being that we're not really set up to be a monorepo in this repo anyway. And that thing has some pretty old dependencies. So I want to keep it at arm's length for now with the idea that we might pull it in at some point."
- Wayfinder's recommended answers to the whole render ticket (verbatim, line 714–723), all approved:
  - "Extract just the mycomp remotion project into its clean standalone repo." → Yes
  - "CVM invokes it via local shell out." → Yes
  - "CVM owns the surrounding glue natively. Transcribe audio file." → "Yeah, that seems fine."
  - "Defer the eventual pull into CVM [to a] later optional step." → "Yes, yes, yes. That looks freaking great. I love it."
- Scope commitment on "turn it into a real thing" (line 141–144): "It's definitely a **core in-scope pillar of this spec**, and there's already prior art in the Total TypeScript Monorepo for handling it" — i.e. rendering a vertical video with burned-in subtitles/captions.
- Render contract: "CVM passes props explicitly. Yeah, if that's possible, then great."
- **Render executes locally, not remotion lambda** (line 808): "What does the render actually execute — locally or remotion lambda? It executes locally."
- **Attachment to caption look (line 680–694):** "How attached are you to the exact remotion caption look?" → "I am actually very attached to the exact remotion caption look. It took a long time to get it right, and I think it's really pretty. So I don't want to get rid of it." Note (line 595): "the previous TikTok implementation I had rendered its own captions, but we're now actually rendering captions ourselves, but slightly lossier."
- CVM described (line 494): "this is infra behind my course creation… the course I'm currently putting together, which is an **AI coding crash course**. And it's a video editor, it's a thumbnail creator, it's a writer, it's a pitch storer, it does everything." CVM is "unambiguously a local desktop tool, Stream Deck → OBS."

## Posting lifecycle & the TikTok audit blocker `[topic: posting lifecycle]` `[entity: TikTok Content Posting API]` `[entity: Buffer]` `[example: TikTok audit blocker + Buffer workaround]`

- What to track: "what platforms the video has been posted to. And from there we can figure out in the UI whether it has been posted to all of them. We can figure out from the videos on file system status whether it has been exported or not."
- Record shape: **"Platform, remote ID… remote URL is nice. Each post carries more than a boolean."** Lifecycle framed as "one linear status or a spine [with] orthogonal facets."
- **The TikTok audit blocker (verbatim, line 828–838):** "TikTok's Content Posting API — treat every app as unaudited until TikTok reviews and approves it. That review is called **the audit.** What unaudited costs you: every post is forced to… you must build TikTok's full mandated content-sharing guidelines UX inside CVM before they'll even review you — privacy dropdown with no default, grade out [correction: "grey out"] disable, top bloody L [flag: attribution inferred] (garbled transcription tail; exact required control unclear)." Reaction: "Damn, this is brutal… TikTok needs to audit every post I send, or there's some onerous requirement to do this. Ouch. So this is something that we've hit now that is a real blocker for us."
- **Workaround via Buffer (line 841–848):** "I did have an implementation of this before, and it used **Buffer** to queue up videos, which is kind of nice. I want to make a decision ticket to figure out whether we can use Buffer here instead, because the Buffer API is easy to use. Although actually the way I did it was I **uploaded it into a Dropbox, then Zapier detected that [and] uploaded it to Buffer.** And that's fine. I can do that again. That makes our flow a lot easier. We don't actually need to look at any existing APIs, but I will need to pay for Buffer, of course. But paying for Buffer is a small price to pay compared to having to do this crazy TikTok stuff."
- Final posting step: "What does 'post it' mean for the final version? TikTok's apps draft — so you finish posting by hand in the TikTok app." (Streamer lacked context on the public-posting audit gate and asked the agent to explain it.)
- Sidebar/UI decision (line 618–631): "Should it create a TikToks thing here? I think that probably is cleanest because this is pretty sparse right now… Let's go **dedicated TikToks sidebar item.**"
- Grilling vs prototype tickets: when a "what should it look like" question arises, "raise the level of fidelity so that I can actually see what this might genuinely look like" → spawn a prototype. When it's about behavior/schema, it's a grilling ticket. On surfacing format in lists/tables: "I think both a filter makes sense and a visual marker. I think maybe even tabs might make sense here."

## Model & effort choices; Q&A asides `[topic: model/effort & workflow Q&A]` `[entity: Opus 4.8]` `[entity: Fable 5]`

- **Effort trade-off (verbatim, line 778–782):** "Why do I do medium over high? There's a trade-off with effort. What you're trading with effort is quality versus latency. The higher you go, the more tokens are spent, and the higher latency you get, for **diminishing returns** in terms of quality. I've found that medium fits the way I like to work best. I feel like I don't need a very smart model, and Opus medium is perfectly smart enough for me." ("I'm just using Opus 4.8 medium for pretty much all steps in the workflow.")
- **Why not Fable 5:** "Because I'm really happy with Opus. It's doing good for me." (Tried caveman skill: "I tried it out in my repo, but I didn't end up using it." "I do not use open spec." "I do not use caveman.")
- **Agents vs skills (line 600–604):** "Agents are just a new context window plus skill. That's all they are. So there's no reason to use agents when you can just manage that yourself with skills."
- **Tokens per daily task:** "I usually try to keep things below the smart zone, so **150k.**"
- **Best skill for finding bugs:** "You just need a code review skill, basically. Mine is fine, there are a bunch of others. Essentially just a review stage where you have the spec, then you do the review and compare it against the spec — a great way of catching bugs. **Just literally a second pass is really good.**" On code review generally: "I tend to find that with code review **the harness matters more than the model.**"
- **Keeping the model on task / Opus ping-pong with Sonnet:** answered under the agent stack section (lead-vs-junior). On delegating Opus↔Sonnet via skills: two different questions; the planning-phase answer given.
- **Composing a big skill referencing child skills for controlled-loop workflows:** "It's tricky. I would say look at my **writing great skills** skill — it's got a little bit of advice in there for that."
- **Where to run code-based design (line 811–813):** "Code-based design should be part of 'improve code-based architecture,' which is something you run every so often on your code. And maybe as part of review — but review has its own baked-in concept of what it's looking for. So maybe during planning is a good one."
- **Shared kernel of knowledge → "you're talking about a knowledge base. Yes."**
- **Setup / OS:** "Which OS am I on? I'm on **WSL.**" To set the whole thing up: "just follow the install steps in my GitHub repo." Subscription: "This is 20x max. I have a single 20x max subscription." Editor: "I'm using VS Code." Compatible harnesses: "this workflow should work in **open code**" / "For back end, yes… front end… middle end, you can use it."
- Q "Aukra IDE?" → "I've not heard of Aukra IDE. Awkward IDE. Okay." Not on Twitch; not on Twitch schedule.
- **UI/browser testing:** "I mostly [find] this prototyping phase produces really high-quality assets. I haven't done a ton of browser testing. I have done in my career, but I'm not doing it now. I probably should. This is a really complicated setup locally, and I don't have the energy to give it its entire set of microservices that make that work."
- **"You often have to ask if you're done yet or not. That is annoying, and I agree. What I do is I just watch the map… look at the sub issues, and I can see visually what's needed and what isn't."**
- On breaks (line 731): "you get a little bit of a break sometimes, where you're at maximum agent working, and you just get to have a cup of tea. This is Claude agents. It's really good."

## Wrap-up & the full workflow `[topic: full workflow]` `[entity: to spec]` `[entity: to tickets]` `[script: end-to-end workflow]`

Time-boxed throughout: opened with "about an hour," then live countdown checks — "about **45 minutes** left" (before prototyping), "about **10 minutes** left," "about **five minutes** left" ("I might need to go fairly soon… I've got five minutes"). Ran out of time before finishing the map: "This is a big chunky feature. We've done pretty well. We've got **eight out of nine tasks done.**" (Progress noted earlier: "six out of nine.") Decisions recorded in the map, each linking out to a sub-issue and to research. "We've been able to get a huge amount of work done in pretty little time."

- The feeling: "I love the feeling that Wayfinder gives me that **I'm always in control**, that it's figuring out the way for me, and I just have to handle the tickets as we go."
- The end product: "when I get to the end of a Wayfinder map, I end up with a spec that's incredibly detailed and links back to all of the decisions that I made, and all of the decisions are in minute detail."
- **Flagged risk:** "To spec seal is identified as high risk. I need to figure that out." [flag: attribution inferred] ("to spec seal" appears garbled in transcript; likely refers to the "to spec" step being flagged high-risk)
- **"To spec" naming (line 246):** "To spec is the new name for 2PRD."
- **Decision tickets vs implementation tickets (verbatim, line 938–940):** "There's a difference between the decision tickets that Wayfinder makes and the implementation tickets that 'to tickets' creates. The decision tickets can only be resolved by resolving the decision — by making the decision. Whereas the implementation tickets are when those decisions are reified in the code, or represented in the code."
- **A past Wayfinder-derived example (line 889–904):** "I've got wow, 1,000 closed tickets here." One spec example: "Diagram content search on the diagrams page. This was from a Wayfinder thing… all these little links out are Wayfinder grilling tickets — context pointers that the agent can walk down to find more information. It had **six subtasks**, each a step it's going to take. And then it produced this PR — and this PR is about **5,000 lines of code.** A GitHub Action just worked through each ticket in a separate session and produced all this code."
- **Full end-to-end workflow (verbatim, line 924–930):** "After this I would try to get the map to completion — complete all the tickets. Once that's done, I would turn it into a spec with **to spec**, and then close the Wayfinder map because I don't need it anymore. Then **to tickets**, so I turn that into subtasks. Then I would implement each subtask in a separate context window, usually with an **AFK agent**, because I'm not needed for that. And then I do a **code review** on the whole diff and fix any problems. And then it goes to **human review.**" (Also line 936: "You just give the map ticket to spec, fresh session, get it to explore the map and turn it into a big spec.") With the orchestrator, "we don't have to manually invoke other skills."
- **Content cadence philosophy (line 914–918):** "I don't have a schedule for going live. I try not to have any schedule for content creation because I hate the feeling of being on a treadmill. What I like is producing courses, producing good stuff, working on the skills. My open-source work always feels like the highest-priority thing, because everything else flows from there. If I'm not shipping stuff, then I don't have anything to create content about." (Remote/GitHub-Actions execution of tickets: "I haven't implemented it yet.")
- Unresolved audience fragment near the close (line 913): "Declarative partial updates" [flag: attribution inferred] (standalone garbled chat fragment; no substantive response given on-stream).
- **For questions/feedback:** "use my **ask mat** skill — that's the place to go for feedback. And to keep up to date, go to **AI Hero**, subscribe to my skills." PR/issue habit: "Usually I create a PR that references the issue, and then when the PR gets merged, the issue just gets closed."
- Sign-off: "I better go and fix my son's car."

---

## Examples & case studies
- **TikTok-creator-in-CVM (the whole session)** — extend the Course Video Manager with a TikTok creator; reuse the `videos` table + new `format` enum; nine-ticket Wayfinder map; reached 8/9 decisions in ~1 hour. Point: Wayfinder charts a path through a foggy, multi-session feature by resolving decisions before any implementation.
- **Boolean vs enum math** — a 3rd video type → 3 booleans → 3×2 = 6 possible states vs an enum's 3 states. Point: enums-over-booleans convention, justified concretely; chose `format` = standard/short.
- **Model/harness/environment** — agent = model + harness, operating inside an environment; improving harness/environment is "free" and roughly 50/50 with model quality. Point: don't over-index on swapping models.
- **Research auto-run** — 4 research agents resolved platform upload APIs (TikTok, YouTube Shorts, Twitter "cheap… infers short from the file"), committing findings to a work-tree branch file. Point: progressive disclosure — map → ticket → docs page.
- **TikTok audit blocker → Buffer workaround** — TikTok Content Posting API keeps apps "unaudited," forcing full mandated content-sharing UX inside CVM. Prior fix: upload → Dropbox → Zapier → Buffer (paid). Point: a paid intermediary beats onerous native-API compliance.
- **Prototype-driven UI decisions** — press-to-talk vs grid (chose grid/B); options above vs on video (chose above/A); dropped click-to-edit captions entirely (remotion captions elsewhere). Point: raise fidelity to make taste decisions visible.
- **Past 5,000-line PR** — a prior Wayfinder map ("diagram content search") → to spec → 6 subtasks → GitHub Action ran each ticket in a separate session → ~5,000-line PR. Point: the full map→spec→tickets→implement pipeline scales to large, mostly-AFK builds.

## Named entities
- **Wayfinder** — the demoed skill; pre-spec orchestrator over grilling sessions; evolution of Grill Me; lives on GitHub.
- **Grill Me (GrillMe)** — predecessor single grilling-session skill; Wayfinder degrades to "grill with docs."
- **CVM / Course Video Manager** — the streamer's local desktop app (video editor, thumbnail creator, writer, pitch storer) powering an AI coding crash course.
- **schema.ts / videos table** — the data model (ID, lesson ID, pitch ID); target for the new `format` attribute.
- **`format` enum** — new attribute, values standard vs short; human-set; the session's key data decision.
- **remotion / mycomp remotion project / remotion lambda** — the vertical-subtitle render tech; extracted to a standalone repo, invoked via local shell-out; renders locally (not lambda).
- **Total TypeScript Monorepo (Repos.ts)** — deprecated monorepo holding the remotion prior art; kept "at arm's length."
- **OBS** — recording source; import appends clips to an existing video; Stream Deck → OBS.
- **WhisperFlow** — dictation tool used to drive the session; **Whisper** — transcriptions used for captions/metadata.
- **Opus 4.8 (medium effort)** — model used for the whole workflow; "perfectly smart enough."
- **Fable / Fable 5** — higher-tier model; not needed here.
- **GPT 5.6** — alternative model an audience member advocated.
- **Claude Code / Claude AI / Claude agents** — harness; four-workers-in-one-window feature; recap feature.
- **Codex / ChatGPT** — cited as other harnesses.
- **Herder** — alternative multi-agent viewer; "a little bit buggy."
- **Buffer** — social post-queueing service; easy API; the TikTok-blocker workaround (paid).
- **Dropbox + Zapier** — prior pipeline: upload to Dropbox → Zapier → Buffer.
- **TikTok / TikTok API / TikTok Content Posting API** — target platform; "audit" gate for unaudited apps.
- **YouTube Shorts / Instagram / Twitter** — other/candidate posting platforms.
- **prototype skill** — raises discussion fidelity with real UI; context-heavy (~200k).
- **domain modeling skill / "improve code-based architecture" skill / "writing great skills" skill / code review skill / caveman skill / open spec** — other skills referenced.
- **"to spec"** — turns a map into a specification; new name for "2PRD"; flagged high-risk.
- **"to tickets"** — turns a spec into implementation subtasks.
- **ask mat skill** — feedback channel. **AI Hero** — where the skills are published/subscribed.
- **GitHub / GitHub Actions** — hosts issues/maps; Actions run tickets in separate sessions to produce PRs.
- **VS Code / WSL / Stream Deck** — editor / OS / hardware controller.
- **open code (OpenCode) / Aukra ("Awkward") IDE** — compatible harness / an IDE the streamer hadn't heard of.
- **OMP** — audience-named tool/environment a viewer said they use Wayfinder in [flag: attribution inferred]; not identified on-stream.
- **AFK agent** — unattended agent that implements each subtask.
- **Twitch / Sky** — not-streaming-there / an audience "Sky" reference. **"Powell", "fuzzy"** — chat handles addressed.
