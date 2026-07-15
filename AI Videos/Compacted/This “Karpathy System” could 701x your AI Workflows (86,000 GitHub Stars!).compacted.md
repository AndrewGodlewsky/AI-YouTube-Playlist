# Karpathy's "Auto Research" System: Self-Improving Any Business Asset While You Sleep

## Metadata
- **Source:** Single narrator (YouTube creator, marketing/business-focused AI commentator), reporting on Andrej Karpathy's open-source project
- **Participants/speakers:** Single narrator (quotes several third parties: Andrej Karpathy, Toby Lütke, Garry Tan, Chamath Palihapitiya, Eric Sue, Nick Saraev)
- **Original format:** Transcript (already cleaned — timestamps and sponsor reads removed)
- **Content type:** Explainer / commentary with worked examples
- **Key topics:** Karpathy's "auto research" three-file self-improvement loop; applying autonomous experiment loops to business/marketing assets; criteria for what can be auto-researched
- **Named entities:** Andrej Karpathy [transcribed "Andre Caparthy" / "Andre Kaparthi" / "Caparthi"]; Shopify; Toby Lütke [transcribed "Toby Ludke" / "Toby Lukey"]; GitHub; Garry Tan [transcribed "Gary Tan"], Y Combinator; Chamath Palihapitiya [transcribed "Shamaf Palihapatiya" / "Chamath"]; Eric Sue; Nick Saraev; Claude / Claude Code; Smart Lead AI; MiniChat; Facebook; Instagram; TikTok; YouTube; Google; nano banana (image model); Liquid (Shopify codebase); Twitter; "auto research" (the repo/system); program / train / prepare (Karpathy's file names); program.md ["program MD"]
- **Concepts/frameworks introduced:** "Auto research" three-file system (instructions file, asset to optimize, scoring mechanism); the six-point fit criteria (3 must-haves + 3 nice-to-haves); evolutionary-selection loop analogy; "meat computers" framing; the master prompt for Claude Code

## Contents
- **What auto research is** — Karpathy's open-sourced overnight self-improvement system and its reception
- **Endorsements & results** — Lütke, Tan, Chamath, Eric Sue and the numbers they reported
- **The three-file system** — how the mechanism is structured
- **Worked baseline: improving an AI agent's IQ** — the evolutionary loop, step by step
- **Fit criteria** — 3 must-haves + 3 nice-to-haves for choosing what to auto-research
- **Applicable business assets** — the full list of examples the narrator gives
- **Three live examples** — website speed, cold email subject lines, Facebook ads
- **Examples & case studies** — index
- **Named entities** — roster with roles

## What auto research is `[topic: Karpathy auto research system]` `[entity: Andrej Karpathy]` `[entity: GitHub]`

Andrej Karpathy [transcribed "Andre Caparthy"], described as "the godfather of modern AI," released a simple system called **auto research** — something the top AI labs in the world have been spending millions trying to create. Since release it has over **85,000 stars on GitHub** (video title cites **86,000 GitHub stars**) `[flag: attribution inferred]` (title vs. body star counts differ — 86,000 vs. 85,000). It does not just work for coding: auto research can be pointed at any part of a business — emails, ads, landing pages, AI skills, AI agents, or organic content — and it forces each part to self-improve "at the speed of light while you sleep."

It started with a Karpathy tweet that got **11 million views** for a highly technical tweet — which the narrator frames as showing the demand and how impressive the work is. Karpathy wrote: "I packaged up the auto research project into a new self-contained minimal repo. If people would like to play with it over the weekend." The setup: the human (the narrator says "me and you") iterates on the prompt, giving the agent a set of instructions on what to improve; the AI agent then iterates on the training code (or whatever asset you give it), working all night to improve that asset while you sleep.

The stated goal: "engineer your AI agents to make the fastest research progress indefinitely and without any of your own human involvement" — which is why the human can be asleep. `[script: Karpathy goal]`

In Karpathy's shared image, his LLM got smarter with every iteration on a **five-minute loop** until, **83 experiments** later, it was **11% faster** than when he left it. Karpathy said he'd been working on that same LLM agent trying to make it smarter for a very long time and thought it was done — but his auto research tool found **another 11% improvement** in its IQ.

Karpathy's mindset-shift paragraph, which the narrator calls one of the most fascinating things to read: `[script: Karpathy "meat computers"]`
> "One day, frontier AI research used to be done by meat computers or humans, in between eating, sleeping, and having fun. And these meat computers would synchronize with each other once in a while using Sound Wave Interconnect" — which, the narrator explains, obviously means speaking inside a group meeting. It's a facetious take on how slow humans are at these jobs compared to the auto research system. "That era is now long gone. Research is now entirely the domain of autonomous swarms of AI agents." Karpathy says this repo/system is "the story of how all of this began."

The repo is up on GitHub — Karpathy open-sourced it and made it free for anyone to use. It's called **Auto Research**, with **85,000 stars** at the time of recording, meaning hundreds of thousands of people have been running it.

Karpathy's own framing of how to use it: "You don't use it directly. It's a recipe/idea. Give it to your agent and apply it to whatever you care about." `[script: Karpathy usage]`

## Endorsements & results `[topic: reported results]` `[entity: Toby Lütke]` `[entity: Garry Tan]` `[entity: Chamath Palihapitiya]` `[entity: Eric Sue]`

- **Toby Lütke** [transcribed "Toby Ludke" / "Toby Lukey"], billionaire CEO of Shopify: before bed he set up experiments, and by the time he woke up he had a **+19% score after eight hours and 37 experiments** — improving his code while asleep. Karpathy replied: "Who knew early singularity could be this fun?" `[script: Karpathy reply]` **Four days later**, Lütke was still playing with it: "Okay, well, I ran auto research on the Liquid codebase. It's now **53% faster with 61% fewer object allocations**. This is probably somewhat overfit, but there are some absolutely amazing ideas in this." (The video's opening also states the Shopify CEO "pointed it at Shopify's code and sped it up by **53%**.") `[example: Shopify Liquid codebase]`
- **Garry Tan** [transcribed "Gary Tan"] of Y Combinator: "Karpathy just open-sourced auto research. One GPU, **100 machine learning experiments** overnight while you sleep. You never touch the code, just write a markdown file or a set of instructions on what you want improved. The bottleneck no longer is compute, it is your **program.md** ["program MD"]" — i.e., the instructions you give your agent. `[script: Garry Tan]`
- **Chamath Palihapitiya** [transcribed "Shamaf Palihapatiya" / "Chamath"]: the biggest threat to today's social media apps is an incredible video model (text → incredible-looking videos) **plus TTS plus auto research** — set up an AI agent with a TikTok or Instagram account, constantly producing high-quality content, learning from each piece's results in a loop, improving and iterating **a hundred times a night**. The narrator: "this thing in the hands of your competitors will be extremely scary."
- **Eric Sue** (Twitter article): "Karpathy's autonomous AI can make you **701 times faster**. It's the future of business, not coding, but business generally." Most marketing teams will run **30 experiments a year**, but the next generation will run **36,500 experiments per year** easily — run while they sleep using the auto research tool. `[example: 701x marketing experiments]`

The narrator's own angle: he doesn't want to apply this to codebases or AI agents — he wants to apply it to his **business and marketing**, which is where he says the brilliance of the system shows.

## The three-file system `[topic: mechanism]` `[entity: auto research]`

It's a three-file system. Karpathy called the files **program, train, and prepare**, but the narrator finds those names confusing and unnecessary and relabels them:

1. **The instructions file** — locked to the AI agent; used only by the human setting up the task (tells the agent what to improve).
2. **The asset to optimize** — the file the AI actually gets access to, because it is trying to optimize that asset's performance. It takes the asset, tests a new variation of it, then compares against...
3. **The scoring mechanism** — a file locked away from the AI, so it can't tamper with scoring to score higher. The scoring mechanism and the set of instructions stay accessible only to the human, forcing the agent to actually do the task and optimize the asset. `[script: three-file roles]`

## Worked baseline: improving an AI agent's IQ `[topic: evolutionary loop]` `[example: IQ improvement]`

This is the baseline Karpathy first tested auto research on: improving the intelligence of an AI agent. The narrator uses **IQ** as the metric to keep it simple — noting explicitly, "He didn't use IQ, but I've used it just to keep it simple so we can understand it first." (self-correction, kept)

Step by step:
- In the instructions: "I need you to improve the IQ of this AI agent."
- Karpathy gives auto research the AI file that makes up the current agent.
- Auto research takes that file and creates a **test variable** — it changes the code and makes one test.
- It takes that test of the new agent and compares its IQ to the original file.
- **If smarter:** it keeps the new file and replaces the old one (IQ improved), then loops again — taking the improved file, making another change, and testing.
- **If the test variation does NOT beat the original IQ:** it reverts to the original file and tries again.

"This is basically evolutionary biology and natural selection, but in the machine world." Done in **five-minute loops**, repeating indefinitely until it reaches a goal you set or a human stops it.

## Fit criteria — 3 must-haves + 3 nice-to-haves `[topic: what can be auto-researched]`

There are **three must-haves** and **three nice-to-haves**. If a part of your business fits, you can run auto research on it. `[flag: attribution inferred]` (Source numbers the must-haves 1–3, then labels the last nice-to-have "Number six" — implying the nice-to-haves are 4, 5, 6; the first two nice-to-haves are stated without explicit numbers.)

**Must-haves:**
1. **Must be scored objectively.** "Make this page look better" has no objective measure; "come up with the best video idea" has none; "come up with the funniest joke" — how do you measure funny? If it's "make a joke that gets the most laughs and measure the decibel volume," now you have an objective measure. You need an objective measure so AI can score it without a human in the loop. Good examples: website load speed, number of impressions a piece of content gets, click-through rate on a page.
2. **Need a fast feedback loop.** Results in minutes or maximum hours, not weeks. Website load speed can be tested in seconds → more iterations, more improvements. Email opens (how many people open that email that hour) also work. Counter-examples where it won't work: **SEO rankings** — you change your website, then "wait to see Google reindex this **10 days** later"; too big a feedback loop for the AI to learn. **Pricing** — "What if I lower my pricing? Is that going to reduce my churn in **six months** from now?" — too hard for AI to have a feedback loop and iterate.
3. **The AI needs access to change it.** An HTML file, or an API in a software you use → good, AI has access. Counter-example: a video already published on YouTube — you can't log into a past YouTube video and change the intro, so AI can't have access.

**Nice-to-haves** (make auto research even more powerful):
4. **High volume of feedback.** A website getting **50,000 impressions per day** where you change the ad copy → lots of data, more iterations, more improvement in conversions. At only **50 impressions a day**, it's really tough — you wait much longer to test.
5. **Cheap to fail.** Plugging an image model (e.g., **nano banana**) into your AI to generate and score images is relatively cheap. Having your AI literally hire graphic designers and wait for their work is too expensive — "thousands of dollars" — won't work. Iterations need to be fast, cheap, and high-volume.
6. **Consistent measuring stick.** The scoring-system file is one the AI cannot touch or manipulate to claim "yes, we improved it." Your definition of "better," set at the start, must stay the same the whole time, and the scoring mechanism must be objective and consistent. Example that works: split-test an email to **fresh audiences** → consistent measuring stick. Example that fails: emailing the **same list** over and over with new titles → list fatigue; after six emails, the seventh is far less likely to be opened — "they're not gonna open seven emails in a row in a period of **35 minutes** from you." `[example: list fatigue]`

## Applicable business assets `[topic: business applications]`

The narrator's full list of things you can point auto research at (each keeps its asset-to-optimize and scoring metric where given):

- **Coding / website speed** (the obvious one; done by Lütke and Karpathy). Asset to optimize: the website's source code. Scoring: the runtime in milliseconds to load once booted up.
- **Cold email outreach** — Nick Saraev's example: his cold-email company uses auto research to test email titles and body content. Instructions: "get more replies." Metric/scoring: positive reply rate. Asset to optimize: the email — subject, opener, and call to action — spinning up tests and shooting to 100 people in the first email, 100 people in the second (cold, so not an actual list). `[entity: Nick Saraev]`
- **Instagram DM outreach** — Instructions could be: "book some more calls, stay human and don't spam." (Real instruction files are much longer than these snippets.) Optimize the DM script. Scoring: how many replies you get, and the booking rate per template.
- **Website load speed** (easy).
- **Sales page copy** (easy).
- **Video watch time** — which videos hold viewer retention the longest.
- **YouTube titles and thumbnails** — plug into your YouTube dashboard, test thumbnails and titles over time (given enough data). Metric: amount of views, or watch-through, or click-through rate ("the one that I would actually use").
- **Sales scripts** — starts getting into longer feedback loops. Have the AI analyze which scripts give the best close rates. (Karpathy says you need five-minute feedback loops, but applied to business we can be more lenient — it just takes more time to connect the feedback loop.)
- **Sales funnels, app speed, cart checkouts.**
- **Prompt engineering** — which prompts give the best results.
- **Agent intelligence / agent AI effectiveness.**

Recap of the loop: instructions file → asset to optimize → AI makes a hypothesis, tests it, scores whether the test beat the original per the scoring mechanism → keeps it if better, throws it away if not → repeats indefinitely overnight (critical to include "overnight, non-stop" in the instructions).

**The master prompt:** The narrator built a master prompt that you copy-paste into Claude Code; it sets up the three-file system for you and asks what asset you're optimizing, then helps get files, connections, and APIs plugged in. "It has pulled Karpathi's rules, it has modeled Karpathi's GitHub. It is the exact prompt that you need to start auto researching in your business." `[entity: Claude Code]`

## Three live examples `[topic: live demos]`

Walked through starting with the easiest/fastest iterative loop.

### Example 1 — Making a website faster `[example: website speed 800ms→90.5ms]` `[entity: Claude Code]`
A local file: the narrator had Claude mock up a website that wasn't fully optimized. Normally a business owner would think about how to make it quicker or hire a developer who forms a hypothesis ("What if I change this?") and tests. Here the AI handles all hypothesis and all testing. You paste the prompt into Claude Code, and Claude Code responds:
> "Hi, I'm now your auto research engineer. Here's the deal in one breath. We pick one thing in your business and he turns 'is it good' into a single honest number. And then I sit here all night changing it, scoring it, keeping what wins and trashing what loses." `[script: Claude Code intro]`

The narrator: "I want to improve the speed of a website." Claude: "That's a great pick and an honest one. Website speed is textbook auto research target — it's an objective measure, it's fast, and it's reachable. You can have the page HTML and the JPEGs all in one place locally." `[script: Claude fit check]`

Caveat the narrator raises: the fit check is for the *ideal* thing to auto-research; applying it to business stretches the limits, so you may have a slower feedback loop. Even a **two-hour** or **24-hour feedback loop** might be better than doing all the testing yourself. This website example does fit Karpathy's criteria.

He linked Claude to the website; let Claude pick scoring, which is just the milliseconds it takes to load (Claude is not allowed to touch that scoring file). Claude did round after round, making the site faster. He also asked Claude to mock up a report: it went from an **800-millisecond baseline** down to **90.5 milliseconds** according to Claude Code, with the rounds showing exactly what was knocked off each time — resulting in an incredibly optimized fast website.

### Example 2 — Cold email subject lines `[example: cold email subject lines]` `[entity: Nick Saraev]` `[entity: Smart Lead AI]` `[entity: MiniChat]`
Based on Nick Saraev's cold-email business. Scenario: you have **300,000 cold emails** to reach out to. Cold outreach is very different from a warm list — you won't get **40–50% opens**, you'll get **1–3% opens**, but many people make money that way (the narrator says he does not). With auto research you can improve things like your email bodies, your email headlines ["deadlines"], or just overall your click-through rate, your reply rate, or **how many people actually buy your product**.

In a new Claude Code window, pasted the prompt. Claude: "Consider me your one-person R&D department." The narrator sent back: "I want cold email subject lines improved. I want you to measure **24-hour open rates** across sent emails, cross-reference the scoreboard for higher open rate." Only the subject line changes; the same exact email is sent. To decide winners/losers, Claude sends a bunch — **a thousand of them** in this example — and after **24 hours** looks at how many were opened versus the last headline, then bins the loser or promotes the new subject line to the best "holy grail" subject line. `[script: cold email instructions]`

You can plug into **Smart Lead AI**. You can also use auto research for **calling** — with an auto-dialer or AI dialing agents, plug and play new scripts and openers — or for **DM marketing** using something like **MiniChat**.

Because 24 hours is too long to demo, the narrator asked Claude to mock up what running it for weeks would look like — scoring and giving "open strength predictors" based on the subject lines it sends. The only thing missing in the mock is the real count of how many of those thousand people opened each email, fed back in so every change actually raises open rate.

### Example 3 — Facebook ads `[example: Facebook ads cost-per-click]` `[entity: Facebook]`
Pasted in the prompt, asked it to improve Facebook ads — "where things get really impressive and really scary." This is Chamath's point: something that can render images, render video, render really good copy, then post a live Facebook ad testing that new copy or image, see how many clicks you got for e.g. **$10**, kill the ones that do badly, and test a new one every **five, ten, or twenty minutes or even an hour** — even if it takes **two hours** to spend that $10, it doesn't matter because you're constantly testing new data in the background.

The narrator also saw a guy do this with his actual Instagram and TikTok short-form content: an AI rendered the short-form videos, and an auto research loop learned how well they did and gave machine-learning feedback on the next one — "and he's doing really well." (The narrator says they're making a video on such a system over the next couple of weeks.)

For Facebook ads he said: "Plug straight into my Facebook ad account and make variations of the ads I already have. Test them with **$10 each**. Measure the **price per click** of the ad." This is a longer-tail thing to show. He fed it mock Facebook ad data; it created variations with a **predicted cost per click** for each, mocked up a directory and file structure, a scoreboard for judging performance, and experiment logs showing all the losing files. "This thing is literally going to run while I sleep." `[script: Facebook ad instructions]`

## Examples & case studies
- **Shopify / Toby Lütke — Liquid codebase** → +19% score in 8 hours / 37 experiments overnight; four days later, 53% faster with 61% fewer object allocations (noted as "probably somewhat overfit") → auto research improves real production code unattended.
- **Karpathy's own LLM agent** → thought done, yet auto research found another 11% IQ improvement over 83 experiments on a 5-minute loop (11% faster) → the loop finds gains humans plateau on.
- **Eric Sue — marketing experiment throughput** → 30 experiments/year today vs. 36,500/year with auto research; claim of 701x faster → the "future of business, not coding."
- **Chamath — social content flywheel** → video model + TTS + auto research on a TikTok/Instagram account iterating 100x a night → competitive threat to social apps.
- **IQ baseline (teaching example)** → evolutionary keep-if-better / revert-if-worse loop → shows the core mechanism.
- **List fatigue counter-example** → emailing the same list 7 times in 35 minutes tanks opens → why you need fresh audiences for a consistent measuring stick.
- **Live demo 1 — website speed** → 800 ms baseline → 90.5 ms via Claude Code, milliseconds as the locked scoring file.
- **Live demo 2 — cold email** → 300,000-email list, 1–3% cold-open rate, 1,000-email test batches scored on 24-hour open rate, subject line as the only variable.
- **Live demo 3 — Facebook ads** → $10 per variation, price-per-click as the metric, predicted CPC per variation, scoreboard + experiment logs.

## Named entities
- **Andrej Karpathy** [transcribed "Andre Caparthy" / "Andre Kaparthi" / "Caparthi"] — "godfather of modern AI"; creator and open-sourcer of the "auto research" repo/system.
- **Auto research** — Karpathy's self-contained minimal repo/system; three files (program/train/prepare); ~85,000 GitHub stars.
- **Shopify** — company whose codebase (Liquid) was optimized with auto research.
- **Toby Lütke** [transcribed "Toby Ludke" / "Toby Lukey"] — billionaire CEO of Shopify; reported +19% overnight and later 53% faster / 61% fewer allocations on Liquid.
- **Liquid** — Shopify's codebase Lütke ran auto research on.
- **GitHub** — where the repo is hosted (85,000 stars; title says 86,000).
- **Garry Tan** [transcribed "Gary Tan"] — Y Combinator; noted one GPU, 100 ML experiments overnight, bottleneck is program.md.
- **Y Combinator** — Tan's organization.
- **Chamath Palihapitiya** [transcribed "Shamaf Palihapatiya" / "Chamath"] — proposed video model + TTS + auto research as a threat to social media apps.
- **Eric Sue** — Twitter article author; "701 times faster," 30 vs. 36,500 experiments/year.
- **Nick Saraev** — runs a cold-email business; example of using auto research on email titles/bodies for reply rate.
- **Claude / Claude Code** — the AI/CLI the narrator uses to run the three-file system; the master prompt targets it.
- **Smart Lead AI** — tool you can plug cold-email auto research into.
- **MiniChat** [transcribed "MiniChat" / "Mini Chat"] — tool for DM-marketing auto research.
- **Facebook** — ad platform used in live example 3 (ad account, cost-per-click).
- **Instagram** — DM outreach example; short-form content flywheel example; Chamath's social example.
- **TikTok** — short-form content example; Chamath's social example.
- **YouTube** — titles/thumbnails example; "can't change a published video" access counter-example.
- **Google** — SEO reindex (~10 days) as a too-slow feedback loop example.
- **nano banana** — image model cited as a cheap-to-fail asset for graphic-design auto research.
- **Twitter** — platform where Karpathy's tweet (11M views) and Eric Sue's article appeared.
- **Slovakian flag** — narrator's intro call to "grab your Slovakian flag" (audience in-joke).
- **program.md** ["program MD"] / **program, train, prepare** — Karpathy's three file names; program.md is the instructions file Tan calls the new bottleneck.

## Compaction notes
- **Title vs. body star count:** title says "86,000 GitHub Stars," body says 85,000 twice. Both preserved; tagged `[flag: attribution inferred]`.
- **Numbering gap in fit criteria:** source labels must-haves "rule number one / two / Number three," gives the first two nice-to-haves without numbers, then labels the last "Number six." Preserved as 3 must-haves + 3 nice-to-haves (implied 4/5/6); tagged `[flag: attribution inferred]`.
- **Proper-noun spellings** are transcribed-as-heard with the real referent appended inline (`[transcribed "…"]`): Karpathy, Lütke, Garry Tan, Chamath Palihapitiya. These are attributions resolved from outside knowledge, not word-recoverable mishearings.
- **Exact duplicate removed:** the source repeats "Or if you're doing DM marketing, you could use something like MiniChat/Mini Chat to do your auto research" twice back-to-back (only one kept).
- **Fact extracted from a community-join CTA:** the narrator invites viewers to join his private community "where you can get all the resources and step-by-step help for people like me or even our top AI researcher who is in the group **12 hours a day** helping people out." Promotional framing stripped; the "12 hours a day" claim retained here.
