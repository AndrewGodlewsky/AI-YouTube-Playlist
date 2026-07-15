# Everything We Knew About Software Has Changed — Theo Browne (t3dotgg)

## Metadata
- **Source:** Theo Browne (YouTuber, t3dotgg), conference/stage talk
- **Participants/speakers:** Single narrator (Theo Browne), with rhetorical audience call-and-response ("show of hands")
- **Original format:** Transcript (talk)
- **Content type:** Commentary / motivational keynote on AI's effect on software building
- **Key topics:** AI coding-model "eras" (tool-calling → long-running tasks → orchestration); skeuomorphism as a metaphor for current dev tooling; letting go of dev identity/habits; the shrinking of build "tiers" (startup → side project → markdown file); building "wider" (breadth vs depth)
- **Named entities:** Theo Browne / t3dotgg; Sonnet 3.5; Opus 4.5; Mythos; Fable; Apple; iOS 7; iPhone; Vim; Git; JavaScript; Jira; Reddit; Twitter; OBS; Y Combinator; Ping (startup, "Zoom for streamers"); Vercel; AWS; RDS; NPM; Node; Codex; Claude; Amazon S3; GitHub; cron
- **Concepts/frameworks introduced:** The three model "eras" (tool-call era / long-running-task era / orchestration era); skeuomorphism (design + "our skeuomorphic phase as devs"); iOS 7 shift ("stop convincing, start embracing"); build tiers (side project / startup / too big) shifting one level lower; the "markdown file" tier; think **wider** not bigger — breadth vs depth of software

## Contents
- **Opening — "AI psychosis"** — framing the talk around the disorienting feeling of recent AI progress.
- **A personal journey through the models (the three eras)** — Sonnet 3.5, Opus 4.5, Mythos/Fable and what each unlocked.
- **We need to go bigger** — you only benefit if you push the model and yourself further.
- **Skeuomorphism and iOS 7** — the compass and books-app analogy; convincing vs embracing.
- **We're in our skeuomorphic phase as developers** — terminals, natural language, and misplaced reverence for tools.
- **The things we cling to that don't matter** — env files/Git, language-as-identity, fear of deleting code, guilt-merging PRs.
- **Three things Theo built, and the tiers shifting** — Reddit scraper, Ping, full-stack cloud; every tier drops one level.
- **The markdown-file tier** — executing markdown on a cron; the PR-triage example.
- **The "too big" gap** — the full-stack cloud tease and not knowing what "too big" means anymore.
- **Think wider, not bigger** — breadth vs depth; Vercel vs AWS; range is now viable.

## Opening — "AI psychosis" `[topic: framing]` `[entity: Theo Browne]`
Theo opens: "I still can't believe they're letting me take a stage at something like this, a YouTuber apparently." He admits that "if I'm being real," he's "kinda going through some AI psychosis," and asks the audience: "Who here would classify how they feel right now as some form of AI psychosis? I want to see some hands." To those without hands up: "don't worry, we'll get you there by the end of this talk if I do everything right."

He frames the rest as "a bit of a personal journey of my own," told "the way anybody does in modern timelines — with the models."

## A personal journey through the models — the three eras `[topic: model eras]` `[entity: Sonnet 3.5]` `[entity: Opus 4.5]` `[entity: Mythos]` `[entity: Fable]`

**Sonnet 3.5 — the tool-call era.** "Who here used Sonnet 3.5 when it was the crime dealer crime, the cream of the crop [correction: transcribed "crime dealer crime"; "crème de la crème"] model available to us? It was unbelievably better than what we had used before." For Theo it "was a big moment... because it felt like these models could suddenly complete much more end-to-end tasks, like actually get real work done that takes multiple steps."
- He defines the era: "Sonnet 3.5 is the tool-call era. Not that it was the first model that could do tool calls, rather, it was the first one that did them consistently and reliably enough in context of a code base where you could use this for day-to-day coding work."

**Opus 4.5 — longer-running tasks.** "And then we got Opus 4.5. Who *didn't* feel a big jump when they switched over to Opus 4.5? That's a relief. There are not too many hands — because Opus 4.5 is probably when my psychosis started, in November and December of last year." What it unlocked: "a model that couldn't just write the code and call tools, but could go way further. A model that could test the work and actually get it into a good state and complete tasks that take *hours* instead of *minutes*. It was unbelievable."
- Era definition: Opus 4.5 "was able to do much longer running tasks without losing track of what it's working on. It's no longer 'okay, build step one' and then it does it, then you say 'okay, can you build this next part and then the next part?' You can just tell it what you want and it could figure it out a lot of the time."

**Mythos (and Fable) — orchestration.** "And then we got Mythos. Who here's had a chance to play with Mythos and Fable so far? We agree it's a pretty damn good model, right? But why? It's not just better at coding. If you hand it a prompt that you would have handed to these other models before, it's not gonna feel that different."
- Era definition: "Mythos is another jump — to orchestration. It feels to me like it's the first model that doesn't just understand your code base, but it understands *itself*. And it knows how to spawn additional models and break up work in a way where it could be completed more reliably and then verified afterwards. And if you tell the model to do that, it will just do it. You don't need some custom tooling, some custom systems, some fancy software factory. You just need to prompt it to go a little further — I think you'll be surprised how far it can go."

> Theo groups the three as "eras": **Sonnet 3.5 = tool-call era; Opus 4.5 = long-running-task era; Mythos = orchestration era.** `[script: three eras]`

## We need to go bigger `[topic: pushing the model further]`
"What I'm trying to say here is: we need to go bigger. You're not going to see the benefits going forward if you're not pushing the model further, and you're not pushing yourself further with what you're building."

Personal proof point: "Most of the Jira tickets I closed at my previous job could be trivially solved with a model like Opus 4.5. My previous work would not benefit from a model like Mythos." His conclusion — models are going to keep getting better: "at this point I'm confident saying they are."

## Skeuomorphism and iOS 7 `[topic: skeuomorphism]` `[entity: Apple]` `[entity: iOS 7]` `[example: compass + books app]`
> Note: the transcript jumps here from the models straight into a skeuomorphic-design illustration (the setup slide/segue is not in the source). `[flag: attribution inferred]`

Theo uses early-iPhone design to make his point. Skeuomorphic apps had to *look like* the physical objects they replaced:
- "The compass had to look like a compass, because the compass had to replace the physical compass that you relied on."
- "The books app had to look like a bookshelf with real pages that turned, because I had to convince you it was a reasonable alternative to buying a book and reading the paper version."

His thesis about that era: "Apps had to be designed to convince you to use them, not to be useful."

**iOS 7 = the shift.** "iOS 7 represents the shift to not focusing on convincing you anymore. Apple won. By that point, everyone knew their iPhone could do all these different things. The point of iOS 7 was to stop convincing and start embracing — start making a better interface."

Why the flat iOS 7 compass is actually more useful (even if we don't like the look):
- "You have clear indications of the difference between what direction you're walking [correction: transcribed "walked"] on and where you're currently pointing."
- "That red block is a super nice way to know that you're not in the direction you intend."
- "The current direction you're facing is way clearer too, with the giant **228** at the bottom." (compass heading of 228°)
- "You just get way more info here than you did before. It's so much clearer. Even if we don't like it because it's not the thing we're used to — we got over it."

## We're in our skeuomorphic phase as developers `[topic: dev tooling as skeuomorphism]` `[entity: Vim]`
"We're currently in our skeuomorphic phase as software developers." Definition given: "Skeuomorphism is this design aesthetic trying to represent the way things used to look — the physical goods that we relied on — and try to make them digital. We're doing this right now with software."

The terminal as the example: "We're pretending our terminals are the ultimate interface when they're not even good interfaces. And I'm saying this as someone who loves their terminal deeply. Natural language has no place in a terminal, but we pretend it does because the terminal's familiar. It's what we use, it's what we're used to, it's what we love. It's where we like to think of ourselves when we're thinking about coding."

Vim aside: "Who here is an aspiring Vim user that wishes you could use Vim, or even does? I know we've all had that Vim phase where we all tried. This is just how we are as devs — we care so deeply about these things: our tools, the systems we pick, the frameworks, the languages. We like to think it all matters. And we've blinded ourselves in this. We think things that just don't make sense when you take one step back."

## The things we cling to that don't matter `[topic: dev identity & habits]` `[entity: Git]` `[entity: JavaScript]`
Theo lists habits/beliefs devs hold that don't survive "one step back":

**Env files and Git.** "Why can't we commit our environment files? It sounds stupid when I put it on a slide like this, but really think about this for a second. When I have a team of engineers working on a project, why do I have to build another system to share this specific file, but all the other files can go and get [get committed] just fine? It's dumb. It's just how Git was built — because it was built for a very specific thing, and then it took over our industry and it took over our brains, and we aren't letting go of that."
- General principle: "There's a lot of these things in our heads that we have to start fighting. We have to take the step back and think — is this how we do things because it's *right*, or is this how we do things because it's just how we've *always* done it? And as you start to think more about this, you'll realize there are so many things that we do this with."

**Qualifying yourself by the languages you know.** "Why do we qualify ourselves by the languages we know? I used to think this was a junior thing. I can't tell you how many times a junior engineer I was talking to — 'oh, you're a coder, what languages do you write?' 'I write JavaScript.' I thought this was a junior problem. But then you talk to senior engineers: 'oh, he writes JavaScript, he's not a real developer.' We care too much. We pride ourselves in these things — they're our identity, these weird facts, these weird choices, these things that feel essential. They just don't matter that much anymore. And they didn't then, and they matter *less* now."
- Why devs got away with it: "It was so hard to find engineers that we could just tell the company what we were doing, and they couldn't really say no — because the alternative is spend six months trying to hire someone else. They're not gonna do that."

**Fear of deleting code / sunk-cost mindset.** "Why are we so scared of deleting code? I cannot tell you how many times I've been in a conversation where the solution is to just delete it and reset. But we have such a bad sunk-cost mindset in this industry. We care so much about the code we wrote, and about it still being there."
- The guilt-merge: "I feel bad working with my team sometimes when somebody files a PR that isn't quite the right solution, but they spent a week or two on it. Who here has *guilt-merged* a PR before — where you just felt bad because somebody put a lot of work in, it's not quite the right thing, but you merge it anyways, because the alternative was a conversation you didn't want to have? Why do we do this to ourselves?"
- The agent upside: "One of the nice things about agents — you don't have to feel bad when you shut down their work."
- Summary: "We just care too much... and the things we care about are not necessarily the things that matter anymore. I hope we can finally start to challenge some of these."

## Three things Theo built, and the tiers shifting `[topic: build tiers]` `[example: Theo's three projects]` `[entity: Reddit]` `[entity: Ping]` `[entity: OBS]` `[entity: Y Combinator]`
Goal stated: "when you guys go out of this talk, you have a better mindset for coming up with ideas that make sense now — by rejecting the things that made sense before." He shows three things he's built or is working on, bottom-up:

1. **Reddit scraper (side project).** "I built a Reddit scraper because making good memes is hard, and I would rather just steal them from Reddit. It was a side project — me, two to three days — [that] would just scrape Reddit, top posts on programming humor, put them in a nice format for me so I could go copy-paste them onto Twitter."
2. **Ping — "Zoom for streamers" (startup).** "Zoom for streamers was the startup I went through Y Combinator [correction: transcribed "my combinator"] with. It was called Ping [correction: transcribed "pain"; Theo's YC startup Ping.gg] `[flag: attribution inferred]`. I wanted to make it easier for live content creators to do high-quality collaborations in the software they already used — OBS."
3. **Full-stack cloud (too big).** "Let's just imagine Vercel, but it goes further each direction. They have auth [correction: transcribed "off"] built-in, but they also have databases built-in."

"These are all things I've wanted, that I benefit from existing — enough so that I tried to build all of them. The bottom two I built in **2021**; the top one I'm working on right now."

**The tiers.** "If I was to try and categorize them: the bottom one = side project, the middle one = startup, the top one = *too big* — it just doesn't make sense. Well, this is how I would have categorized this even just a year ago. But things have changed. Now that the models are bigger, the tiers have shifted. **Everything is now one tier lower.**"
- "This is a crazy thing for me to process — the fact that what used to be a *startup* is now a *side project*. Some of the startups I've talked to, even at an event like this — their whole startup could arguably have been a side project, or this bottom tier."

## The markdown-file tier `[topic: executable markdown]` `[example: PR-triage markdown on a cron]` `[entity: Codex]` `[entity: Claude]` `[entity: GitHub]` `[entity: Amazon S3]`
Below "side project" there's a new tier: "It's the G-Brain tier [flag: attribution inferred — tier name garbled in transcript]. It's a markdown file. Do you know how many companies are at this event where their whole product could just be a markdown file? It's insane."

"The fact that you can now execute markdown by just piping it to Codex or Claude is unbelievable, and I think most of us haven't fully appreciated how insane that is."

**Worked example — his PR-triage service became a markdown file:**
"I had a service that would triage all of my PRs, have them all get reviewed with AI, and then help me prioritize. That service is a markdown file now." The markdown he wrote, roughly:
> "Go to these four GitHub repos, look at all the open PRs, figure out what the current status of the work is, and then help me prioritize it. And then when you're done, go update the static HTML file and send it to S3 and give me the URL." `[script: PR-triage markdown]`

"Every morning at **9 a.m.** this runs on a cron, and around **9:15 to 9:20**, my markdown file generates me my work for the day. What the hell? How are we actually here now? Try that if you have it, by the way. You'd be amazed how many of these types of things can exist that are literally just a markdown file running on a cron."

## The "too big" gap `[topic: the upper limit]`
Two changes he flags to his own tier chart:

**Full-stack cloud — the tease.** "This is mine. Don't do it. [Product] coming soon — very excited. I wouldn't want to compete with me on this one, trust me. It's gonna be really cool." *(Product name garbled in transcript as "Lake bid.")* `[flag: attribution inferred]`

**The gap above "too big."** "There's still something else. There's a gap here. And I'm gonna be real with you guys — I don't know what goes in this gap. I don't know what *too big* means anymore. Is it training your own model from scratch? Is it building your own operating system? Is it trying to compete with NPM and Node directly? I don't know. And that's scary, but it's also exciting. It means I need to keep pushing myself to go bigger than makes sense in order to find these limits."

## Think wider, not bigger — breadth vs depth `[topic: breadth vs depth]` `[example: Vercel vs AWS]` `[entity: Vercel]` `[entity: AWS]` `[entity: RDS]`
"But what does it mean to think bigger? I'd argue *bigger* is probably the wrong word for most of how I'm thinking here. It's time to think **wider**."

The spectrum ("I'm sorry I have to do a diagram — if you watch my videos, you understand"):
- **Breadth** = "the range of things that your software covers."
- **Depth** = "the number of features in a given area."

**Vercel vs AWS.** "Vercel does not offer all of the features that AWS does. They never will. It doesn't make sense. But Vercel offers *deeper* features in the space they're in — which is full-stack, front-end-leaning servers. If you're a front-end developer and you're not using Vercel, you're feeling some amount of pain, because they're just further ahead with this. So much so that even the agents prefer it."

**How you *used* to have to build startups:** "If you were competing with a company like AWS, you're never gonna have all of the features they have. You're never gonna cover the range that they cover. And it made no sense to try, because you don't have the thousands of engineers they do doing that. At least you didn't."

**What changed:** "Now things have changed. All of a sudden, that range is viable in a way that it never was before. I'm not saying you can build something as reliable as RDS. I'm saying you can build a database platform into your product in a day or two of work — with enough prompting and enough effort."

**The payoff / build-it-right principle:** "If you play your cards correctly and you think about things the right way, you'll realize you can build enough across a spectrum of things you care about to enable most users to at least *start* trying the thing — as long as you build it right. Because they can build the features that are missing themselves. If you architect your systems and your products in such a way that users can do things that you never would have guessed."

*(Transcript ends here.)*

## Examples & case studies
- **Sonnet 3.5 / Opus 4.5 / Mythos "eras"** — three-stage progression of coding-model capability — tool-calling → hours-long tasks → self-orchestration/spawning sub-models — the point: each era unlocks a bigger class of work; push the model further or you won't see the benefit.
- **iOS compass (skeuomorphic vs iOS 7)** — flat iOS 7 compass with the red out-of-direction block and a "giant 228" heading — more information, more useful — Apple stopped "convincing" and started "embracing"; devs are still in the "convincing"/skeuomorphic phase.
- **Books app / physical compass** — skeuomorphic apps mimicked bookshelves and physical compasses — to *convince* users the digital version was a reasonable substitute — apps were "designed to convince you to use them, not to be useful."
- **Env files can't be committed** — Git blocks sharing one specific file while committing everything else "just fine" — it's an artifact of "how Git was built," not a law of nature.
- **Guilt-merged PR** — a teammate spends a week or two on a PR that isn't the right solution; you merge anyway to avoid the conversation — illustrates the industry's sunk-cost mindset; agents remove the guilt.
- **Reddit scraper** — 2 to 3 days, solo — scrapes top r/programminghumor posts, formats them for copy-paste to Twitter — the "side project" tier.
- **Ping ("Zoom for streamers")** — Theo's Y Combinator startup — high-quality collaboration for live creators inside OBS — the "startup" tier (built 2021). `[flag: attribution inferred]` (name transcribed "pain")
- **Full-stack cloud** — "Vercel but further each direction," with auth *and* databases built in — the "too big" tier a year ago, now what he's actively building.
- **PR-triage markdown on a cron** — a former AI PR-review/prioritization *service* reduced to one markdown file — piped to Codex/Claude at 9 a.m. daily, writes an HTML report to S3 by ~9:15–9:20 — demonstrates the new "markdown file" tier.
- **Vercel vs AWS (breadth vs depth)** — Vercel deliberately narrower than AWS but deeper in full-stack front-end — you can't out-breadth AWS the old way, but with AI you can now build a "database platform... in a day or two" — range is finally viable for small builders.

## Named entities
- **Theo Browne / t3dotgg** — speaker; YouTuber; founder of Ping; building a full-stack cloud.
- **Sonnet 3.5** — coding model; "tool-call era"; first to do tool calls reliably enough for day-to-day coding.
- **Opus 4.5** — coding model; "long-running task era"; tests its own work, completes hours-long tasks; where Theo's "psychosis started" (Nov–Dec last year).
- **Mythos** — coding model; "orchestration era"; understands itself, spawns sub-models, breaks up and verifies work.
- **Fable** — coding model mentioned alongside Mythos ("Mythos and Fable... a pretty damn good model").
- **Apple** — maker of iOS/iPhone; "won," then shifted design philosophy with iOS 7.
- **iOS 7** — the OS release that shifted Apple design from skeuomorphic "convincing" to flat "embracing"/usefulness.
- **iPhone** — device users had by then accepted, removing the need to "convince."
- **Vim** — editor cited as an example of devs over-identifying with tools ("Vim phase").
- **Git** — version control; blamed for the "can't commit env files" habit; "built for a very specific thing" then "took over our brains."
- **JavaScript** — language used to illustrate qualifying/judging devs by language ("he writes JavaScript, he's not a real developer").
- **Jira** — issue tracker; most tickets Theo closed at his previous job were trivially solvable by Opus 4.5.
- **Reddit** — source scraped for r/programminghumor memes.
- **Twitter** — where the scraped memes were posted.
- **OBS** — streaming software; the environment Ping targeted.
- **Y Combinator** — accelerator Theo went through with Ping. (transcribed "my combinator")
- **Ping** — Theo's YC startup, "Zoom for streamers," high-quality live-creator collaboration in OBS; built 2021. (transcribed "pain") `[flag: attribution inferred]`
- **Vercel** — full-stack, front-end-leaning cloud; deep not broad; "even the agents prefer it." (transcribed "Vercell")
- **AWS** — the broad, thousands-of-engineers cloud you couldn't out-feature the old way.
- **RDS** — AWS's managed relational database; benchmark of reliability you can't match, but whose *category* you can now approximate quickly.
- **NPM** — package registry named as a possible "too big" target.
- **Node** — runtime named alongside NPM as a possible "too big" target.
- **Codex** — tool you can "pipe markdown to" to execute it.
- **Claude** — tool you can "pipe markdown to" to execute it.
- **Amazon S3** — where the PR-triage markdown uploads its static HTML report.
- **GitHub** — hosts the four repos the PR-triage markdown scans.
- **cron** — scheduler running the daily 9 a.m. markdown job.

## Compaction notes
- **Garbled/uncertain items preserved with the spoken form + marked referent:** "crime dealer crime" → crème de la crème; "my combinator" → Y Combinator; startup "pain" → Ping (Theo's Ping.gg) `[flag: attribution inferred]`; "off built-in" → auth built-in; product tease "Lake bid coming soon" (name garbled, kept as heard) `[flag: attribution inferred]`; the sub-side-project tier called "the G-Brain tier" (name garbled, kept as heard) `[flag: attribution inferred]`; "walked on" → walking.
- **Apparent structural gap:** the transcript jumps abruptly from the models section (confidence that models keep improving) into the skeuomorphic compass/iOS analogy with no transition slide captured; flagged inline. `[flag: attribution inferred]`
- All numbers preserved: Sonnet **3.5**, Opus **4.5**, iOS **7**, compass heading **228**, Reddit scraper **2–3 days**, built in **2021**, cron at **9 a.m.**, report ready **9:15–9:20**, **four** GitHub repos, database platform in **a day or two**, PR effort **a week or two**, hiring alternative **six months**.
