# How We Automate Design with System Loops and Human Loops (Radar Case Study)

## Metadata
- **Source:** Brian and Ben (two-person conversation / show-and-tell walkthrough of their product "Radar")
- **Participants/speakers:** Two speakers — Brian (host, designer; referred to in third person by Ben) and Ben (engineer). Brian opens with "Jack in with Ben again."
- **Original format:** Transcript (conversational video walkthrough)
- **Content type:** Commentary + live product demo / case study
- **Key topics:** AI "loops" (system closed loops vs. human closed loops), automating a news-aggregator design/content pipeline, human-in-the-loop ranking and QA, iterative "keep moving forward" build philosophy
- **Named entities:** Brian, Ben, Radar (their news-aggregator site), Claude, Slack, Jira, Zurb (forum), ELO/chess ranking system, PRD
- **Concepts/frameworks introduced:** System closed loop; Human closed loop (Ben's proposed alternate name: "human blocked loop"); watch feed / watch loop (link ingestion); link-to-headline grouping loop; head-to-head "arena" ranking loop (ELO/chess); article generation step; UI-improvement feedback loop; bug loop (Jira → PR → rating → human merge)

## Contents
- **Framing: why loops** — websites are living things; loops keep them maintainable and growing.
- **System closed loops** — loops that run without a human; Radar examples.
- **What Radar is** — the news-aggregator test bed.
- **Loop 1 — Watch feed (link ingestion)** — 60+ sources, hourly, AI relevance labeling/filtering.
- **Loop 2 — Grouping links into headlines** — 452 open links → headlines, no human needed.
- **Loop 3 — Human closed loop: headline ranking arena** — ELO/chess, human augments system ranking.
- **Article generation + human QA** — generate draft + image, human checks sources/quality.
- **UI-improvement loop** — feedback → screenshots → Slack/Claude → PRD → code; robot mode & style bugs.
- **The expectation layer & letting go** — dependency on speed; keep moving forward vs. big-bang.
- **Where loops are heading** — smaller loops build to bigger; bug loop example; automation that supports human decisions.
- **Loops create cadence, not less work** — more work, but more consistency and visible progress.
- **Sign-off** — join the conversation in the Zurb forum.

## Framing: why loops `[topic: AI loops as maintenance systems]` `[entity: Brian]` `[entity: Ben]`
Brian opens: "Jack in with Ben again," looking forward to the topic of loops. They've been "doing a lot of work back and forth over the last couple days, starting to get more into a rhythm of what a loop is all about." Framing: "AI loops is the new hotness" (Brian hedges — "Maybe it's not so hot for some people"). The motivation is building **sustainable systems** that let them keep growing, making things better, tweaking, and staying on top of it.

Key aside used as the core justification: "websites are living things, and the worst part about a website sometimes is trying to keep it up to date, and it can be very difficult. So loops are cool ways to keep us in tune."

Brian sets up **two things** to discuss:
1. The **system closed loop** — "which you've been working on and is more defined and maybe more engineering specific at this stage." (transcribed "system clothed loop" [correction: "system closed loop"])
2. The **human loop**, "which we call that human closed loop" — with an open naming debate: "we'll debate whether that's human block loop or whatever that is." (transcribed "human clothes loop" / "human clothed loop" [correction: "human closed loop"])

## System closed loops — definition `[topic: system closed loop]` `[entity: Ben]` `[entity: Radar]`
Ben's definition: system loops "are basically loops that don't necessarily require a human to make them." Caveat from experience: "we've do some upfront thinking typically in order to make these system loops work successfully" — i.e., they require upfront human design even though they then run unattended.

Ben: a good example is "some of the components of Radar. It's not the entire loop that goes through, but there are a lot of smaller loops." Example loops:
- Loops that "pull links from the 40, 60 plus sources that are coming into that Radar is pointing to" — running "at an hourly pace."
- Loops that turn "those links into actual topics and headlines and grouping them together so that they can be surfaced within an article itself."

Ben on the naming debate: "I know we also have the human closed loop, which I was somewhat advocating for the human blocked loop, but we can call it whatever... right now we're just exploring what's possible." `[flag: attribution inferred]` (transcription renders it "human blocked loop" / "human block loop"; Ben appears to genuinely propose "blocked" as an alternate term, distinct from the "closed loop" the pair otherwise use — preserved as a real naming debate, not corrected away.)

## What Radar is `[topic: Radar product]` `[entity: Radar]` `[example: Radar news aggregator]`
Brian's explanation (called out mid-demo — "well, maybe maybe this is explain what the Radar is"):
- Radar is "a site we just launched. It's a news aggregator that helps us create product design and AI-oriented articles that we can surface."
- "We create a summary of four or five from an aggregate of sites, and then we process it so that we're continually putting news articles in front of people."
- "Pretty simple concept. We've built it over a couple weeks in our spare time, and it's really an experiment to see how good we can pull in these ideas to actually make them work."
- Purpose: "when we start talking with customers and all the other people that are trying to use these techniques, we've got a baseline to understand from our experience how this works." It is "a great test bed for us to experiment with some of these ideas."

## Loop 1 — Watch feed (link ingestion) `[topic: link ingestion loop]` `[entity: Radar]` `[example: watch feed]`
The **watch feed** pulls in all URLs "so that we have them for reference for when we're building out our articles."
- "Automatically, these are pulling in from 60 plus sources daily. Actually, it's per hour specifically." (Ben self-corrects daily → per hour.)
- Weekend behavior: "we do slow down over the weekend just because there's typically less activity with articles" — Ben immediately hedges: "which actually I could be wrong there." Brian: "I think it's just it's maybe less creation too, I've noticed."
- Aggregation gating: "not all the articles are getting released when things are being created because we're aggregating them, so there has to be a signal that's also strong too... So if there's a bunch of articles that are unrelated, then there's probably not going to be something that's published."

**AI relevance labeling within the system loop:** "we actually have an AI that goes through and labels how relative or relevant the links are so that we can actually reference them." If links are "not relative or relevant enough. We'll actually just completely filter them out." Important storage detail: "We'll of course still store them from a programmer's perspective... so that we're not re-indexing them, but we have a way to filter them out so that we can actually use them in articles in a more succinct way." This "closes that small system loop... of just being able to pull on these links and curate them so that they're easily usable."

Brian summarizing loop 1's autonomy: "it's happening continuously. It's the system is doing it and it's automating it. We're not actually putting any continuous input in there, but we've predefined it." Brian notes he has "tweeted a couple times after seeing some of the crud that comes in based on what some of these sites are pushing out."

## Loop 2 — Grouping links into headlines `[topic: headline generation loop]` `[entity: Radar]` `[example: link-to-headline grouping]`
"The next loop that comes into place after our watch loop... compacts these links and turns them into headlines."
- Live number: "You can see here that we have **452 links** that are available to group, which means that they're open, not being used, and that we can actually use them to generate a headline."
- The system-loop endpoint "that does not require... any sort of human effort, is these headlines that get produced based off of those content links."

## Loop 3 — Human closed loop: headline ranking arena `[topic: human-in-the-loop ranking]` `[entity: Radar]` `[example: ELO headline arena]`
"Our next loop is actually a human closed loop." To get to a high-quality article, "at least for right now, a person" goes through and says "this topic headline is the most interesting topic."

They built "an arena that's especially good for writing these headlines and doing a head-to-head match." Ranking mechanism (referenced from another of their videos): "we do an ELO slash chess system."
- It "allows them to bump / swap positions if one's a really high performing topic and one's a really low one, and the low one gets selected out of the four, it'll actually bump it up by a lot, and that top one actually gets bumped down by a significant amount."
- "It doesn't mean that they'll swap positions, but it just means our score" changes.

Brian's summary of the division of labor: "the initial ranking is done by the system, and then we're augmenting it based on our input by saying, hey, this reads better, or this is a better topic, or this is interesting." Ben: "exactly."

## Article generation + human QA `[topic: article generation and QA loop]` `[entity: Radar]` `[example: draft generation + human source check]`
Once a high-performing topic is selected, "we actually go through and just generate it." Ben initially questions whether this step is a loop ("I don't think that's necessarily a loop, but I could be wrong, Brian"), then identifies the loop:

"The loop here is actually once we have this draft generated, we have the human element of (1) looking through the sources and making sure that they're actually relevant, and (2) checking out the content and making sure that it's of high quality and that it makes sense." In the human closed loop "we actually have the ability to update the article headlines and content and whatever else."

Process detail: generation "is basically prompting and doing the process of evaluating the inputs and then trying to figure out this output." "It takes a minute or so to generate this, but it's also generating an image." Brian: "This could be part of a system loop that's auto doing it, but we've made this human for right now."

Output observed live: "it's created an image that is based on the summary article topic, and then we've put in our own instructions of how we want this to play out. But this process needs tweaking and continuous making it better."

**Image aside (live):** a generated image of "the bizarro electronics device in the coffee shop from 1929" — they debate the era ("This feels like 1920s almost"), settling on roughly 1920s.

## The expectation layer `[topic: dependency on AI speed]` `[entity: Brian]`
Brian flags "the thing that most people don't talk about with AI. There's an expectation layer where you start going faster in your loops and you start trying to get things done, and then your dependency on it starts forcing you to want to make it go faster. And anytime there's any delay, it's like..." — the point being that speed breeds impatience and dependency.

## UI-improvement feedback loop `[topic: UI improvement loop]` `[entity: Radar]` `[entity: Slack]` `[entity: Claude]` `[example: feedback-to-code loop]`
On the **system/interface side**, once articles exist they work on "the interface itself, the actual display." Radar "goes down some pathways that aren't always what we want, but we're able to tweak."

**Yesterday's release (Ben):** added "smaller items here to help make things a little bit more succinct":
- "a recent feed to provide more actions for a user."
- "a TLDR, which summarizes... It just gives you a good brief with what's happening."

**The feedback-to-code loop.** Brian describes the current human closed loop for improvements: "there's a back and forth... we've outlined specific things that we think could improve the performance... we create a list of updates that we can put into the system." Concretely: "Brian's coming in, he's like this stuff isn't working... He provides a list of feedback, and what we're trying right now is to bring in screenshots to try to provide more context."

Mechanics (Ben): "Brian will drop feedback or even I will have an idea about what's next to add to Radar. And we'll just list them out. We'll dump it in a specific thread and attach screenshots to everything."

Example feedback items in one such thread:
- "Brian was asking for some updates with **robot mode**."
- "some **spacing adjustments** that he also requested."
- "asking for a **summary with the featured article**."

"I actually will have Claude go through in this specific loop." (transcribed "have quad go through" [correction: "have Claude go through"])

**Defining the loop's variables.** They're "trying to define the human closed loop so that we can get to a more succinct system" — "less human interaction, which we're just not there yet, but part of it is the learning exercise of what matters in the system." They are "compiling what our learnings are" by testing which inputs matter:
- "Are screenshots working?"
- "Are more verbose feedback points working?"
- "Do we need the initial agent that summarizes what the feedback is?"
- "Does it need access to the repository?"
- "Does it have to search the site and have more context about the site?"
- "Does it need reference to previous fixes that were already implemented?"

Goal state: "Brian can just go and ask an agent to do some of this work and it's going to come back and actually do something that actually works."

**Deliberate added difficulty (Brian):** "I purposely created more challengingness by creating three different styles to the site by making it so that you can change the visual style." Purpose: "to push the boundaries of how much you can do this through automation and figure out what can be done with the tooling."

**Slack + Claude integration (Ben):** "I've hooked up Slack so that Claude can actually go through and read our specific messages... I'll typically Slack big brother." Jokes about surveillance — Brian reacts: "Big brother, oh no. Ben let them in." `[flag: attribution inferred]` (diarization ambiguous; "Ben let them in" is a third-person reference to Ben, so that line is attributed to Brian, and "Slack big brother" is kept as the tail of Ben's own turn.) Ben: "It's pretty good about just focusing on the specific context." Rationale for using Slack rather than manual copy-paste: "if we're just copying/pasting the threads in... you're pretty much doing the same thing, except you have a little bit more control."

Half-joking aside about AI etiquette (Brian): "the question is if I say something nasty, should I be worried more about Ben or the future robot coming after me. This is why sometimes I say, thank you, please." Ben: "we know that Claude's a little bit of a tattle tale, if anybody's seen." (transcribed "table tail" [correction: "tattle tale"])

**Workflow (Ben):** "I basically just have Claude go through and say, hey, can you summarize some of the stuff that Brian's dropped? Because sometimes he'll also drop them in different channels, so it's helpful to have Claude clean up some of the mess." Then: "I'll actually have it go through and create a bit of a **PRD** that has this list of items, and I'll briefly read through them."

**Translation overhead observed:** "in this human closed loop, we've required a decent amount of translation from my end in order for it to make the right updates."

**Live bug walkthrough (a component update):** "The initial update it had... it had these backwards and also put them at the very top." Brian confirms it's live now ("It's like Christmas every day, you get to see new things"). Then checking **robot mode** (one of Brian's requests): first Ben thinks it failed, then "Oh no, it actually did do it. I lied... We got and fixed it." Then a real remaining bug appears: "in robot mode... it's because the font is — it's horizontally just pushes the button. So this is the fun part about trying to use multiple styles." (I.e., the multi-style system introduces layout bugs — here a font in robot mode pushing a button horizontally out of place.)

Net result of the loop (Ben): "I capture this, I'll go through on the code side, I'll feed it to Radar... I pass it along, and then it'll actually ask sometimes questions about some of the implementations, which is helpful." Outcome: "it did implement the summary here correctly," and it "implemented the tags being aligned here."

## Moving forward vs. big-bang; letting go `[topic: iterative build philosophy]` `[entity: Brian]`
Brian's higher-level framing: they're looking at "the production side... on the tail end where AI is going to be stronger," but the goal is to "take your business objectives and goals and start to put them in these loops so that we're optimizing our experience around what our intent is." The loops shown are "the lower level tasks that help us spend more time on what are we trying to do to make the experience better."

Observed result on the live feed: "those headlines at the beginning now have those summaries on the feed, and they also have the tag metadata below." Brian's self-critique: "our summaries are helpful because they bring context to the headline, but I'm also seeing now that we're missing part of our tone that gets put into that. So we've got to tweak this some more."

**Core philosophy — letting go and continuous forward motion:**
- "This is an exciting way to build because you can keep envisioning how do we make it better for people and it keeps you focused on moving forward through the loop versus getting stuck arguing about things."
- "You have to let go of some pieces of this to keep improving."
- Self-check on user care: "Does that mean that we don't care about the users in the process? Okay, maybe we're a little greedy because we're just trying to experiment... but the idea here is if you're moving continuously forward, you're always going to be creating better experiences **if your intent is based on a user need**."
- **Warning against big-bang:** "if you keep chipping away, it's going to be better longer term than trying to do some big bang where you don't even know if it's working or not."

## Where loops are heading `[topic: future of loops]` `[entity: Ben]` `[entity: Jira]` `[example: bug loop]`
Ben on direction: "we ultimately just have to keep trying to understand what the processes are to get to the high quality outcomes. And the more that we can break down the smaller... like with Radar, it's not just one big loop, but there's many loops... you start with these smaller loops and then build up to something bigger."

Vision: "a world that's more automated, but more automated in ways that support the human decision making behind it."

**Bug loop example (a system loop running against their own products):**
- "take bug fixes that are submitted to **Jira**"
- "it'll actually go through and create a **PR**"
- "and then rate those PRs based on how reliable the items are"
- "so that a human engineer can go in and review them and then determine whether or not they can merge it into production"
- Payoff: "you're doing things a lot faster and you're supporting the user in a quicker fashion."

Ben's takeaway: "people have to keep focusing in on automating in ways that make sense and that actually favor sort of human elements in it."

## Loops create cadence, not less work `[topic: loops and work volume]` `[entity: Brian]`
Prompted by Claude literally interrupting ("your Claude wants to talk to you" — transcribed "your cloud wants to talk to you" [correction: "your Claude"]), Brian reflects on "the manic part of doing this work sometimes."

Key claims:
- "The idea here with the loop is to create less chaos and more consistency in the work."
- **"That doesn't mean that the work goes away. It actually means there's more work to do."**
- **Contrarian point:** "this idea that AI is gonna automate your life away is probably a false assumption."
- "What loops start to do is create more regular cadence in the work and also help other people around you see progress without trying to one-shot it."
- "The more you can get into these workflows, I actually think it's a more healthy way to operate."
- Realism: "of course you're gonna be doing the one-offs... It's just the natural part of doing work for at least a designer. On the engineering front, perhaps there's more ways to create consistency."
- "I don't know if you're gonna completely get to a place where everything is a loop. That in some ways sounds boring. But in some ways it also feels good, because you now have ways to create incremental value if you set it up right."

## Sign-off `[topic: community invite]` `[entity: Zurb]`
Brian: "we'll sign off now. But moving forward, there's more to talk about on the loops and seeing how this thing unfolds." Invitation: "For those that are interested in talking more about loops... You can join us in the forum, **Zurb**, and we are putting more of this content in there so that we can engage in conversations." Closes: "thanks, Ben. Appreciate the show and tell."

---

## Examples & case studies
- **Radar (the product)** — a news aggregator for product-design/AI articles, built over "a couple weeks" in spare time as an experiment and customer-facing baseline; creates summaries of "four or five" from an aggregate of sites and continually surfaces articles.
- **Watch-feed link ingestion (system loop)** — pulls from "60+ sources," "per hour," slows on weekends; an AI labels link relevance and filters irrelevant ones (still stored to avoid re-indexing). The point: a fully automated, predefined loop needing no continuous human input.
- **Link-to-headline grouping (system loop)** — "452 links" open/available to group into headlines with no human effort. The point: the endpoint of a system loop is machine-produced headlines.
- **Headline ranking arena (human closed loop)** — ELO/chess head-to-head match where a human bumps interesting topics up and a selected low topic bumps up "by a lot" while the top gets bumped down "by a significant amount." The point: system does initial ranking, human augments.
- **Article generation + QA (human loop)** — draft + image auto-generated in "a minute or so"; human verifies source relevance and content quality. Kept human "for right now." The point: could be automated but intentionally isn't yet.
- **UI-improvement feedback loop** — Brian dumps feedback + screenshots into a Slack thread (robot mode, spacing, featured-article summary); Claude reads Slack, summarizes across channels, writes a PRD; Ben feeds it to Radar's code. The point: they're still discovering which inputs (screenshots, verbose feedback, repo access, site search, prior-fix references) are required to reduce human translation.
- **Three visual styles / robot-mode bug** — Brian deliberately added three switchable visual styles to stress automation; a robot-mode font bug pushes a button horizontally out of place. The point: multi-style complexity is a deliberate boundary-pushing test.
- **1929 coffee-shop image** — a generated "bizarro electronics device" image dated ~1920s; illustrates that generation "needs tweaking."
- **Bug loop (system loop against their own products)** — Jira bug → auto-created PR → reliability rating → human engineer reviews and merges. The point: automation that speeds delivery while keeping a human gate.

## Named entities
- **Brian** — host/designer; the one who drops feedback, wrote the three visual styles, gives the higher-level "keep moving forward / letting go" philosophy. Referred to in third person by Ben.
- **Ben** — engineer; built/owns the system loops, the Slack↔Claude integration, and the PRD/code workflow; advocated the "human blocked loop" naming.
- **Radar** — their just-launched news-aggregator site for product-design/AI articles; the shared test bed for all the loops.
- **Claude** — the AI agent hooked into Slack to summarize feedback, write PRDs, and make code updates (transcribed variously as "quad" and "cloud").
- **Slack** — messaging tool wired up so Claude can read their feedback threads/channels.
- **Jira** — issue tracker feeding the bug loop (bug submissions → auto PRs).
- **Zurb** — the forum where they invite listeners to continue the loops conversation.
- **ELO / chess system** — the head-to-head ranking method used in the headline arena.
- **PRD** — product requirements doc Claude generates from the captured feedback items.

## Compaction notes
- **"System/human closed loop" vs. transcription.** The transcript renders "closed" as "clothed"/"clothes" throughout; corrected inline to "closed loop." Ben's separately proposed name "human **blocked** loop" is preserved as a genuine naming debate (not treated as a mishearing of "closed"), flagged `[flag: attribution inferred]`.
- **"Claude" transcription variants.** "quad" (line: "have quad go through"), "table tail" ("tattle tale"), and "cloud" ("your cloud wants to talk to you") are all corrected inline as `[correction:]` — recoverable mishearings of Claude / tattle tale.
- **"40, 60 plus sources"** — kept verbatim as spoken (Ben says "40, 60 plus sources" in one place, "60 plus sources" elsewhere); no harmonization.
- **Ben's hedges preserved** — "I could be wrong there," "I don't think that's necessarily a loop, but I could be wrong," and the daily→per-hour self-correction are all kept as spoken rather than smoothed into settled facts.
