# Should You Still Become a Software Engineer in 2026? — Scott Hanselman (GitHub/Microsoft VP) Interview

## Metadata
- **Source:** Scott Hanselman — VP and member of technical staff at Microsoft and GitHub, working on AI coding agents for developers; interviewed on a developer-education YouTube channel
- **Participants/speakers:** Two speakers — Interviewer/host (addressed by Scott as "Terry"); Scott Hanselman (guest)
- **Original format:** Transcript (video interview, includes screen-share demos)
- **Content type:** Commentary / career-advice interview with live product demos
- **Key topics:** AI-augmented software engineering vs "vibe coding"; training junior/early-career developers (preceptor model); software-development lifecycle discipline with AI; portfolio/hiring advice; minimalist web architecture (static sites, no database); AI coding agents (GitHub Copilot app)
- **Named entities:** Scott Hanselman, Microsoft, GitHub, GitHub Copilot (app/product), .NET, ACM, Windows Terminal, Ubuntu, PowerShell, Christine, OpenClaw ("open claw" node / Windows node), Dependabot, Diet Coke, "Hansel Projects Today" (app), Microsoft Research, Copilot Chronicle (feature), SQLite, Minecraft, voxel, Tiny Tool Town (site), GeoCities, Maria, Astro, Git, Postgres, Azure Friday (podcast), Hanselminutes (podcast), Peak Desktop (app), Toasty (app), Baby Smash (app), Mac, Windows, Waymo, HTTP, DNS, JavaScript, Dana Lewis, open-source artificial pancreas project, Terry (interviewer)
- **Concepts/frameworks introduced:** "Fourth decade of panic"; craft-as-the-goal (power-tools analogy); slop-cannon↔AI-augmented spectrum (slider); SDLC "downstream insertion point"; "trust but verify" ingress; AI-as-caffeine / grounding; session multiplexer vs task-based agents; emoji bake (mojibake); adversarial reviews with 3+ models; three-sessions-optimal; emotional-energy project selection; preceptor model (from nursing) / preceptorship program; teaching/training models for juniors; "the basics ×3" + communication/clarity; drive-stick-shift / Waymo analogy; semantic heavy-lifting of words (Minecraft-clone lesson); Copilot Chronicle; make-something-you-care-about (portfolio); GitHub Issues as a database; "you don't need a database" (static/Astro/CDN/JSON/in-memory DOM); T-shaped; software engineering vs computer science vs AI/ML; "English is like JavaScript"; whiteboard interviews as watching-you-think; open-source artificial pancreas / "bionic"

## Contents
- **Cold open (pull-quotes)** — the interview's thesis lines, stated up front.
- **Intro & framing** — who Scott is; the question being asked.
- **Every era panics** — 40 years of tooling panics; craft vs power tools.
- **How much AI in the workflow** — 70% AI-augmented; the SDLC insertion point; trust but verify.
- **AI as caffeine / grounding** — the drug metaphor; the slop cannon; human responsibility.
- **The GitHub Copilot app demo** — task-based sessions; the emoji-bake PR; adversarial reviews; three sessions optimal.
- **Hansel Projects Today** — emotional-energy-based project selection; diabetes context.
- **Training juniors / the preceptor model** — the ACM paper; nursing preceptors; Microsoft preceptorship program; teaching models.
- **Landing a job (12 months)** — the basics ×3 + communication; the Minecraft-clone lesson; Copilot Chronicle.
- **Portfolio advice** — make something you care about, not tic-tac-toe or a Minecraft clone.
- **Tiny Tool Town** — a GeoCities-style catalog of dumb tools, database = GitHub Issues, agent-managed.
- **You don't need a database** — static sites, Astro, CDN, JSON files, in-memory DOM blog.
- **Time management / real projects** — calm management; digitally signed toy apps (Peak Desktop, Toasty, Baby Smash).
- **Rapid fire (7 questions)**
- **Examples & case studies**
- **Named entities**

---

## Cold open — pull-quotes `[topic: interview thesis]` `[script: cold-open]`
Stated as a rapid montage before the interview proper:
> "Every era panics. Now we're in the fourth decade of panic. The craft hasn't changed. AI does not generate architecture. Still on us to do. … The software engineering profession will collapse if we don't keep hiring early-in-career developer[s]. Where are the seniors coming from? … The basics, the basics, the basics. Make something fun, make something interesting, make it real, and care about it. It's more than vibes."

## Intro & framing `[topic: who Scott is]` `[entity: Scott Hanselman]` `[entity: Microsoft]` `[entity: GitHub]`
The host introduces Scott: "This is Scott Hanselman, [V]P and member of technical staff at Microsoft and GitHub, where he works on AI coding agents for developers. He has spent decades as one of the most influential voices in developer education — from helping shape the .NET community to leading Microsoft['s] developer community and open source programs. I asked him how AI coding agents are reshaping software engineering and what actually still matters when AI can write code."

Scott, on being there: "It's absolutely my pleasure. I just love doing this kind of work." Host notes seeing him on the keynote stage the day before; Scott: "We tried to bring a kind of a different energy."

Host frames the opening question: Scott has been a developer through multiple "ships" — web, mobile, cloud, and now AI — how does this transition compare to previous ones?

## Every era panics `[topic: history of tooling panic]` `[example: 40 years of coding panics]`
"I feel like every era panics. And I started coding in 1984."

The sequence of panics Scott has personally lived through:
- **~1989 or 1990:** "someone told me … that I wasn't a real programmer because I wasn't using assembler."
- **Late 90s:** "I got like syntax highlighting and color, and I went from literally coding in black and white to coding with like individual keywords being in color. And then they were like, oh, that's gonna rot your brain. It's gonna make you weak."
- **Auto-complete / IntelliSense** followed.
- **Middle 2000s — Stack Overflow:** "everyone was like, oh, it's over, programming is over, it's the death of coding. We just copy paste from Stack Overflow."

"So now we're in the fourth decade of panic. And I'm just gonna be positive. I just feel like maybe it's toxic positivity, but like another power tool has happened — whether I got color or I got IntelliSense or I got AI — the craft hasn't changed."

**Craft vs power tools (analogy as thesis):** "Just because Power Tools got made doesn't mean that like bespoke really cool furniture can't be created by craftspeople. So I'm choosing to make the craft the goal, regardless of the tool that I'm using." Host: "A lot of the panic sounds very familiar."

## How much AI in the workflow `[topic: AI-augmented SDLC]` `[entity: Dependabot]` `[entity: GitHub]`
Host asks what percentage of his workflow is AI-assisted.

Scott imagines "a spectrum, like a slider bar from like slop cannon vibes [to] AI-augmented software engineering." When he started "maybe a year or two ago, I thought it was vibes … but that falls apart very quickly … AI loves to be a sycophant, it loves to make a feature. **AI does not generate architecture.** So it will create God objects, it'll be large and messy." So having "a good software development lifecycle up front really mattered": everything he does has "code signing and testing and GitHub [actions] and all those kind of things."

**The number:** "Probably 70% of the code that I'm writing right now is AI[-]augmented, but it all flows into the same SDLC, the same software development lifecycle. So the downstream insertion point remains the same."

**Where code can come from** (three sources, same ingress point):
- his own hands,
- an open source PR,
- an AI.

"Now, when open source started happening, it was like all these anonymous people start giving me code. If I treat the AI as this random anonymous person that's giving me code — well, I don't trust the rando on the internet, I'm not gonna trust the AI. And I barely trust myself." Because he has "a good ingress point" — "I have Dependabot and I have a[g]entic workflows checking the code — I can **trust but verify**."

Host's comparison (host-supplied): "I used to be an engineering manager. It's kind of like working with a bunch of engineers — you still want to check their code and help … project manage all that. So AI agents are kind of working for you."

## AI as caffeine / grounding / the slop cannon `[topic: healthy AI use]` `[entity: Diet Coke]`
"There's a dopamine hit, and I don't think that enough people talk about the fact that this is a drug like caffeine. Like I'm having a Diet Coke, and that's fine. If this were my 10th, you might be like, 'whoa, hey, it's nine o'clock, Scott … you need to slow down.' So we see people like kind of vibrating with the caffeine of AI."

The grounding practice: "why am I making this? Am I solving the problem? And am I doing it in a healthy way? … did the AI do the right thing? And then I look at the code. People are just vibrating with AI enthusiasm, and that's when you become a slop cannon. And I reject that. So it's still on us to do the thinking part." [correction: transcript reads "slop canon"; stated twice back-to-back — exact duplicate removed]

**Human responsibility (anonymous-PR analogy):** "let's say that an anonymous … person does a PR and you merge it without looking and it breaks something for your users. Was it the anonymous person's fault or was it your fault for clicking squash merge? It's your fault … because it's your product. So AIs make mistakes. Humans make mistakes. Random internet people make mistakes. So that's why human agency, human in the loop, human responsibility … matters more than ever."

## The GitHub Copilot app demo `[topic: agentic coding workflow]` `[entity: GitHub Copilot]` `[entity: Windows Terminal]` `[entity: Christine]` `[example: emoji-bake PR]`
Scott is "currently using the GitHub app" (GitHub Copilot app). Initially "it felt like it was a session multiplexer." For the prior "six plus months" he'd been using **Windows Terminal**: "I've got like six terminals going doing different stuff — there's Ubuntu and there's a dual-pane … web server that's running. Here's PowerShell, and I've got PowerShell, PowerShell, and Ubuntu. That's terminal jumping around. And that didn't … feel healthy."

The Copilot app "is more task-based. So these are sessions. Here I've got the **open claw** [OpenClaw] node that I'm working on, and within it, I've got three PRs that I'm currently working on."

**The emoji-bake PR** (Christine's): "This was [an] emoji bake problem that Christine was helping me with. **Emoji bake is when emoji gets corrupted because of double encoding.** … the settings connection header … got corrupted, so it got double encoded."
- First reaction: "hang on — 2,000 removes and 2,000 [adds]. That's a lot. That's an aggressive PR."
- Then: "oh, what she's doing is she's fixing the [moji]bake decoding issue. And more importantly, she's adding tests. So she's added a hundred lines of tests." Includes "a test dictionary to watch this for baking … an emoji bake detector."
- His process: "I'm gonna read the code that she presumably used an AI on, and then I could go off and do what I call **adversarial reviews with three or more models**, and then run off to another task, and then this one's gonna pop up and let me know when it's done."

**Session count guidance:** "I can juggle … three to five, or in this case, 10 or more sessions. … I think three is optimal. Again, human beings can handle three things. I don't think more than that is … reasonable, unless one is long running — and then I can send it off for a couple of hours and come back."

## Hansel Projects Today — emotional-energy project selection `[topic: emotional-energy work triage]` `[example: Hansel Projects Today app]`
"I try to use the AI to make me a better human." He built an app for himself called **"Hansel Projects Today"** (named because his last name is Hanselman).

**The overwhelm numbers:** "If you wake up in the morning and you have 125 to-dos, that would probably stress you out. … I have 125 … actionable ones. I've got 111 PRs across my portfolio. So that's overwhelming."

**The emotional lens:** the AI "knows because I've taught it about like, oh, I feel this way … today. I'm also … type[-]one diabetic, so I'm managing my blood sugar, and some days I have good blood sugar days, and some days I have bad blood sugar days. Some people might have … they didn't work out that day, or they're having problems at home." So the app offers "a focused project set based on emotional energy" — pick "the kind of work that I have the energy for": a release day, a day to "fix some builds," or "do the backlog."

It distinguishes **"human PRs versus bot PRs"** ("maybe I want to think about humans today, or maybe I'm gonna go and fix some Dependabot automations"), and has "whole sections explaining why things need attention." Outcome framing: "I might not get a hundred things done today, but I might get 40, and that's pretty productive … it feels like I have an assistant who knows me and set my space up for me."

## Training juniors / the preceptor model `[topic: early-career developer collapse]` `[entity: ACM]` `[entity: Microsoft Research]` `[example: nurse preceptor]`
Host raises the concern: AI tools help experienced engineers "do [things] faster," but how do people new to coding learn with AI tools?

**The ACM paper thesis:** "I wrote a paper that's in the ACM. We believe that the software engineering profession will collapse if we don't keep hiring early in career. Because where are the seniors coming from? And if you have a business and you need to hire a bunch of seniors, the only place you're going to find them is from your competition. And if they train them better, then they'll probably want to stay there because they got good training."

**Intern/apprentice as a status problem:** "when you bring someone into your organization and then you declare that they're an intern or they're an apprentice, you've made them less than. And they're probably just missing context."

**The nursing preceptor model:** "in the world of nursing, rather than having baby nurses and apprentice nurses, we actually take the senior and we name them a **preceptor**. And a nurse preceptor has a name tag that says nurse trainer, nurse preceptor." (Aside: "my wife is a nurse, my son is training to be a nurse.") "That person is a safe person. So if you see another nurse preceptor, you can go to them with questions."

**The DNS power-dynamic example:** if a junior asks a senior "what [does] DNS stand for again?" and "[Jean]'s like, oh my God, [Hanselman] [correction: transcribed "handsome"] doesn't know DNS. … are we hiring these kids? — there's a power dynamic there." The supportive alternative: "nope, I understand why you would get confused about that DNS. … that's [a] supportive kind of environment. It shifts the pressure so that the young person doesn't dig themselves out of a hole that you put them in — the senior person's job is to make more seniors."

**The scoreboard analogy:** "imagine … you and I are both working at Microsoft, we're both senior engineers, and then at the end of maybe a five[-]year period, you've minted 10 new seniors, and I have made none. That's probably a me problem. … then you need to go and change [/] train the trainer."

**Microsoft preceptorship program:** "We are putting together a program at Microsoft that is a preceptor[ship] that formally trains senior engineers on making juniors, make space for them." With Microsoft Research, "actually [with] scientific method … how could we make a model that encourages learning? Could the model stop, … require them to do some coding? Could it make them pause and … explain it to themselves? You could actually have quizzes." Key research question: "should a junior and a senior interact with the same model in the same way? And … we know with the research … that they just don't. So why don't we accelerate their learning with these **teaching models**?"

**Host:** "That's really great to hear, because some companies I hear are really downsizing on junior hirings. It's rare to see companies invest really in cultivating."

**Scott** acknowledges the headwind: "I recognize that we're pushing against this avalanche … maybe we'll win and maybe we won't. But … where is the next generation gonna come from?" He then turns the question on the host: "you were an engineer for a long time. You're not an engineer right now — you're doing this full time. Does that worry you? … You probably mentor people on the side, right? So don't you want to leave 10 more [seniors] [flag: attribution inferred — transcript reads "10 more genes"] or 20? Or actually hundreds of thousands from watching your shows. Like that feeling of … I'm gonna make more people, make them generational wealth, make them comfortable in being able to build." His personal motivation: "for me, AI is an opportunity to take my confidence in my ability to build and transfer it to the next generation." [Note: "hundreds of thousands from watching your shows" is Scott speaking to the host about the host's own YouTube audience — not a remark about Scott's audience.]

## Landing a job in 12 months `[topic: what to learn]` `[example: Minecraft-clone prompt lesson]` `[entity: Copilot Chronicle]` `[entity: Waymo]`
Host: if you were back in your 20s starting over and wanted to land a job — not tomorrow, say in 12 months — what would you do?

**Thing #1 — the basics (×3):** "The basics, the basics, the basics. Like you've got to know HTTP, you've got to know DNS, you gotta know distributed systems, you gotta [know] deadlocks … the basics." Analogy: "You've got to be able to drive stick shift. Because when your Waymo breaks down, who's changing the tire? … Somebody's gotta know the basics." You can learn it "from AI … from people, you can dig in."

**Thing #2 — communication and clarity:** "programming is expressing intent clearly so that it compiles and runs and tests. But … we see people in the way that they do their AI turns, and you can see that they're thrashing — because they fundamentally don't understand. Becoming a clear communicator — one that can look a person in the eye, shake their hands, give a presentation, and explain the code — is important as well."

**How they train this:** "we have our juniors try to do code reviews and justify: this is what the AI made, this is what I pushed back on, here are my turns." They're exploring "maybe they check in the conversation … anonymized … or not anonymized."

**Copilot Chronicle:** "a really cool feature called **Copilot Chronicle** that takes all of your session data — private, local — and puts it into a SQLite. And then you can … query it and … ask for tips. So at the beginning and the end of the week, you can come in with fresh eyes and … say: What could I do to be a more effective user of tokens? How can I save money? And how can I be a better programmer?"

**The Minecraft-clone lesson** `[example: one-shot Minecraft clone]`: A young person said "bro, I one-shot[ted] Minecraft." Scott: "what do you mean you one-shotted Minecraft? … What was the prompt?" — Answer: "make me a clone of Minecraft." Scott's point: "what words are doing the semantic heavy lifting there? It's Minecraft. … There's [a whole spec] hanging off of that [word] as a specification." His challenge: "Do you think you could make me a clone of Minecraft — except you're not allowed to use the word Minecraft? He couldn't do it. He tried using the word voxel … the amount of words required exploded hugely. And he's like, I didn't realize that the weight of these words was such."

## Portfolio advice — make something you care about `[topic: portfolio / hiring signal]` `[example: tic-tac-toe portfolio]`
"So many juniors will … show me their portfolio, and it's like a tic-tac-toe game. That's fine, but it's been done." Don't show tic-tac-toe; don't show "that you can one-shot a clone of Minecraft."

Instead: "make something that you care about that's uniquely you. Make a website for your church or your mosque. Make a website for your kids' little league. Make a website for your Pokemon collection. … Make something that … makes your health better, your family better, your life better, your community better."

Why it works as a hiring signal: "when they bring their portfolio in, it shows that this is a person of high agency who's excited to solve problems for humans. I'm not interested in your clone of Minecraft."

## Tiny Tool Town `[topic: GitHub Issues as a database]` `[entity: Tiny Tool Town]` `[entity: GeoCities]` `[entity: Maria]` `[example: Tiny Tool Town catalog]`
"I made a website called **Tiny Tool Town**. And Tiny Tool Town right now currently has 451 tiny tools [correction: false-started "five 451"] — a place, a catalog like **GeoCities** for dumb tools to live. So if you have made a tool for **an audience of one**, then you could put it up here."

**The database is GitHub itself:** "they are just GitHub issues. So the entire database for the app is GitHub itself. … you can just go and submit an issue to my thing, point me to your GitHub, I'll suck it all in. The whole site is generated."

Example tools listed: "Someone made … a click light that … lights up when they click … on a Mac"; "confetti"; and **Maria's coloring book** — "a coloring book that was super cool … [to] color through your stress. So it's got a GitHub, it's got a license … I can color my list … different [patterns] and stuff. … that's not actually dumb — that's actually amazing. And that was probably just for her, but now it's for everybody."

**Agent-managed governance** ("keep this garden … free of weeds"): a Git pull to fetch new tools, then a **"Tiny Tool Town triage"** skill that "explore[s], see[s] if there's any new issues, any new PRs … that I need to manage." Requirements the agent pre-checks: each tool must "have an image, they have a license, they're made by a human." If not appropriate: "I'll reject them or … I'll say, hey, this is a commercial product, not a tiny tool, or it doesn't have a license." Then "it builds, and … a new tool appears." Modes: light mode, dark mode, and **"GeoCities mode."**

## You don't need a database `[topic: minimalist web architecture]` `[entity: Astro]` `[entity: Postgres]` `[entity: Azure Friday]` `[entity: Hanselminutes]` `[example: 22-year blog in 300 MB of RAM]`
"This is unrelated to … AI, but people use databases too much. You just don't need a database." Tiny Tool Town: GitHub Issues is the database — "do I call the GitHub Issue API? No, of course not. It's a static website. It's generated with **Astro**. And then I just regenerate the site when a new tool comes in. Everything's static, everything's in a CDN, it's infinitely scalable … quick searches … lightning fast."

**Podcast examples:**
- **Azure Friday:** "all of this is run out of a single JSON file and storage."
- **Hanselminutes:** "Almost [1,046] episodes [correction: transcribed "a thousand and forty-six thousand and forty-six," a garbled duplication] over the last 20 plus years. This entire thing is run out of three JSON files." [flag: attribution inferred — episode count reconstructed from the duplicated utterance]
- On Postgres: "Oh, I put a Postgres behind. You don't need Postgres. … It's fast … Static … fast and simple and easy. So why overthink it?" There's "a backend administration site that edits those JSON files."

**On "real-time":** "People get this idea that … it's gotta be real time. Like, what is real time? Once an hour? Cache it all."

**The blog** `[example: blog DOM in memory]`: "I've got a blog that I've been working on since 2002. I ask people: what database do you think my blog runs on? … go back to 2007 and find something that I wrote about in [2012] [self-correction: "2000, I mean 2012, 2007"] — it's instantaneous. That's 22 years of my life. How much memory do you think this takes up?" (Host guesses "Terabyte.") "**300 megs.** It's 300 megs of XML. I hold the entire thing in memory as a DOM. I cache it, and I only invalidate the cache when I write a new blog post. It's effectively a static website, but it's not — I just hold the entire database in memory. Because it's just text."

## Time management / real projects `[topic: calm time management]` `[entity: Peak Desktop]` `[entity: Toasty]` `[entity: Baby Smash]` `[example: stale-release detection]`
Host asks how Scott manages his blog, multiple podcasts, and all his projects.

"I manage it calmly … with things like my Hansel[ ]projects. Like it's okay to not want to work on something today. It's okay to think about: these are the projects I care more about." He stresses the apps are real, not fake demos: "We can actually … rerun the app and refresh it … this is real. This is my real computer. This is not … a demo computer." The maintenance agents send "a daily brief" of his actions.

"You realize that it's okay to not manage it … Like just let stuff go." All his "games … toys" are "digitally signed. They have a proper CI/CD. I do formal releases," and he can see release dates and staleness:
- **A TUI** — "This is a TUI that I'm working on for getting [git-ing?] applications." [flag: attribution inferred — "getting" likely "git-ing"/managing git apps; purpose stated only vaguely]
- **Peak Desktop** — a Windows app he wrote because "Mac has this really cool feature where you click on the desktop and everything runs away … so I wanted that on Windows." (He's also "working on the open claw [OpenClaw] Windows node right now"; "everything I do is in the open … we can go to GitHub and see that.")
- **Toasty** — "an app I wrote … that would pop up the little notification toast when your agent was finished. But … I haven't released — it's been 0.5 for the last hundred days. So maybe I need to go and refresh that."
- **Baby Smash** — "last release was two months ago. So maybe it's time to go and check the PRs and cut a release."

**Takeaway (host + Scott):** if you're working on projects, "make it actually work instead of doing just a clone." Scott: "make something fun, make something interesting, make it real, and … care about it. Like weed your garden."

## Rapid fire — 7 questions `[topic: rapid-fire opinions]` `[entity: GitHub Copilot]` `[entity: Dana Lewis]`
The host counts them out ("One, two, three, four. We have seven questions"), quick one-phrase answers:

1. **Generalist or specialist?** → "**T-shaped.**" — "pick … specialization in one area, but you have to be a Swiss Army knife across the top of the T."
2. **Should we study computer science or AI?** → "You should study **software engineering**. Computer science is the science of computing, and AI is machine learning. But I … have a degree in software engineering, which is the actual shipping part." (Host: "Controversial.")
3. **The one language everyone should learn?** → "**English.**" — "people who don't have English fluency will struggle right now … I think that is unfortunate. I think English is a lot like JavaScript. It's not the language that we deserve, but it is the language that we have."
4. **One AI tool developers should try out?** → "**GitHub Copilot.** Sorry, gotta pay the bills."
5. **Whiteboard interviews — useful or outdated?** → "I love whiteboard interviews because they're personal. I'm not interested in what you put on the whiteboard. I'm interested in **watching you think.** I want to ask you hard questions, and I want you to not know the answer, and that's okay. And communicate your answers." (Host: "100% agree.")
6. **Most exciting thing happening in tech right now?** → "**Medical technology.** I have an insulin pump and … a sensor embedded in my arm, and I have an **open source artificial pancreas** … based on the open artificial pancreas project started by **Dana Lewis** … it has made my life easier. … I've been bionic for so many years."
7. **Will AI replace software engineers?** → "It better not. I hope not, Terry. That would be bad. That is not my goal."

Closing: Host thanks Scott for the conversation; Scott: "Thank you for hanging out with me."

---

## Examples & case studies
- **40 years of coding panics (1984→now)** — assembler snobbery (~1989–90) → syntax highlighting/color (late 90s, "rot your brain") → auto-complete/IntelliSense → Stack Overflow (mid-2000s, "death of coding"). **Point:** every new power tool triggers panic; the craft is unchanged. "Fourth decade of panic."
- **Christine's emoji-bake PR** — a 2,000-remove / 2,000-add PR that *looked* aggressive but was fixing mojibake (double-encoding corruption of a settings connection header) and adding ~100 lines of tests (test dictionary, emoji-bake detector). **Point:** read the code and tests before judging; run adversarial reviews with 3+ models.
- **Hansel Projects Today** — his own app surfacing 125 actionable to-dos and 111 PRs through an "emotional energy" lens (accounting for type-1-diabetes blood-sugar days, workouts, home stress); separates human PRs from bot/Dependabot PRs. **Point:** aim for ~40 meaningful things, not 100; use AI to be a better human.
- **The nurse preceptor** — nursing renames the senior a "preceptor" (a safe person), not the junior an "apprentice." **Point:** the senior's job is to make more seniors; minting 10 seniors in 5 years vs zero is "a me problem."
- **The "one-shot Minecraft" junior** — claimed to clone Minecraft in one shot with the prompt "make me a clone of Minecraft"; couldn't do it once the word "Minecraft" was banned (tried "voxel," word count exploded). **Point:** a single word ("Minecraft") carries an enormous hidden specification — semantic heavy lifting.
- **Tiny Tool Town** — 451 tiny tools, database = GitHub Issues, static site generated with Astro on a CDN, agent-triaged (requires image + license + human author); includes Maria's stress-relief coloring book and a "click light." **Point:** tools "for an audience of one" become useful for everybody; you don't need a database.
- **The 22-year blog in 300 MB** — a blog since 2002, all XML held in memory as a DOM, cache invalidated only on new post; instantaneous. Host guessed a terabyte; actual = 300 MB. **Point:** "you just don't need a database" / Postgres / real-time.
- **Azure Friday & Hanselminutes** — Azure Friday runs from a single JSON file; Hanselminutes (~1,046 episodes over 20+ years) runs from three JSON files. **Point:** static + cached beats over-engineering.
- **Toasty & Baby Smash** — digitally signed toy apps with real CI/CD; staleness spotted via release metadata (Toasty stuck at 0.5 for ~100 days; Baby Smash last released 2 months ago). **Point:** real projects, formally released — "weed your garden."
- **Open-source artificial pancreas** — Scott's insulin pump + arm sensor + open-source artificial pancreas (based on Dana Lewis's project). **Point:** most exciting tech right now is medical; "I've been bionic for so many years."

## Named entities
- **Scott Hanselman** — guest; VP and member of technical staff at Microsoft and GitHub, working on AI coding agents; developer-education figure (.NET community, Microsoft dev community & open-source programs); type-1 diabetic. Started coding in 1984.
- **Terry** — the interviewer/host (named by Scott at the close); a former engineering manager.
- **Microsoft** — Scott's employer; site of the preceptorship program and (via Microsoft Research) the teaching-model research.
- **GitHub** — Scott's employer; also his workflow ingress (GitHub Actions, Issues, PRs).
- **GitHub Copilot** — the "GitHub app," a task-based agentic coding tool Scott demos; also his rapid-fire "one AI tool to try."
- **Copilot Chronicle** — feature that stores session data locally in SQLite for querying/tips.
- **Hansel Projects Today** — Scott's self-built app that surfaces his to-dos/PRs by "emotional energy"; separates human vs bot PRs.
- **Stack Overflow** — cited in the panic history (mid-2000s "death of coding" / copy-paste fear).
- **IntelliSense** — auto-complete tooling cited in the "power tools" progression.
- **Git** — used for the Tiny Tool Town workflow ("Git pull" to fetch new tools).
- **Pokemon** — example subject for a passion-project portfolio site ("a website for your Pokemon collection").
- **.NET** — community Scott helped shape.
- **ACM** — venue of Scott's paper on early-career-hiring collapse.
- **Windows Terminal** — Scott's prior multi-terminal setup (Ubuntu, PowerShell panes).
- **Ubuntu / PowerShell** — shells running in his terminals.
- **OpenClaw** ("open claw") — a node/project Scott works on (also a Windows node in progress).
- **Christine** — colleague; authored the emoji-bake fix PR.
- **Dependabot** — automated dependency PRs; part of his ingress checks; "bot PRs."
- **Microsoft Research** — collaborators on learning-encouraging teaching models.
- **SQLite** — store behind Copilot Chronicle.
- **Minecraft** — subject of the "one-shot clone" lesson.
- **voxel** — word the junior tried when banned from saying "Minecraft."
- **Tiny Tool Town** — Scott's GeoCities-style catalog of 451 "tools for an audience of one"; DB = GitHub Issues; built with Astro; agent-triaged.
- **GeoCities** — the analogy for Tiny Tool Town; also a display "mode."
- **Maria** — creator of the stress-relief coloring-book tool on Tiny Tool Town.
- **Astro** — static-site generator behind Tiny Tool Town.
- **Postgres** — the database Scott argues you don't need.
- **Azure Friday** — Scott's podcast; runs from a single JSON file.
- **Hanselminutes** — Scott's podcast; ~1,046 episodes over 20+ years; runs from three JSON files.
- **Peak Desktop** — Windows app Scott wrote to mimic Mac's "clear the desktop" gesture.
- **Toasty** — app that pops a toast when an agent finishes; stuck at v0.5 for ~100 days.
- **Baby Smash** — Scott's app; last released ~2 months ago.
- **Waymo** — used in the "drive stick shift / who changes the tire" basics analogy.
- **Mac / Windows** — platforms referenced (desktop-peek feature; Peak Desktop; click light).
- **Diet Coke** — the caffeine metaphor for AI enthusiasm.
- **HTTP, DNS, distributed systems, deadlocks** — "the basics" a junior must know.
- **JavaScript** — "English is a lot like JavaScript … not the language we deserve, but the language we have."
- **Dana Lewis** — started the open-source artificial pancreas project Scott's system is based on.
- **Open-source artificial pancreas project** — the medical open-source project Scott depends on.

---

### Compaction notes
- **Two speakers.** The host (Terry) delivers the intro voiceover and all questions, plus the "working with a bunch of engineers / project-manage" comparison and the "make it actually work instead of just a clone" takeaway — attributed to the host, not Scott. Scott's affirmations of the host's framings are preserved without recasting the host's words as Scott's.
- **Garbled figures resolved (all tagged inline):** "five 451 tiny tools" → 451 (false start); "a thousand and forty-six thousand and forty-six episodes" → ~1,046 (duplicated utterance) `[flag: attribution inferred]`; blog-post year "2000, I mean 2012, 2007" kept as the speaker's self-correction.
- **Transcription fixes marked, not silent:** "handsome doesn't know DNS" → `[correction: "Hanselman"]`; "slop canon" → slop cannon (the intended term); "moji bake" / "emoji bake" = mojibake (kept as spoken, defined inline).
- **Uncertain, flagged rather than dropped:** "you've minted 10 new seniors … don't you want to leave 10 more [seniors] or 20" — the transcript renders the second instance as "10 more genes"; read as "10 more [seniors/engineers]" from context `[flag: attribution inferred]`. The hypothetical colleague named "[Jean]" in the DNS anecdote is kept as heard.
