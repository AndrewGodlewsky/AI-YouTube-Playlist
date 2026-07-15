# Matt Pocock's Agentic Engineering Workflow — Harness Over Model, Strategic Programming, and AFK Agents

## Metadata
- **Source:** Interview with Matt Pocock (aihero.dev; creator of the `mattpocock-skills` repo), hosted by David
- **Participants/speakers:** David (host/interviewer) and Matt Pocock (guest). Two speakers throughout.
- **Original format:** Transcript (YouTube interview)
- **Content type:** Interview / commentary on AI-assisted software engineering practice
- **Key topics:** Harness engineering vs. model obsession; tactical vs. strategic programming; agent skills (procedures vs. abilities); the "teach" skill demo; AFK agents, queues vs. loops; human-in-the-loop review; DX vs. AX; hiring juniors vs. seniors in the AI era
- **Named entities:** Matt Pocock, David, John Ousterhout (Philosophy of Software Design), Fable, Opus 4.8, Opus 4.5, Opus 6, GPT-6/7, Claude Code, Codex, Cursor, Claude Max, Rubik's Cube, WhisperFlow, SERP API, Google, Bing, Yahoo, Google Images API, Sandcastle, Docker, Podman, Vercel, GitHub, GitHub Actions, `mattpocock-skills`, npx skills, superpowers (Obra), grill me skill, teach skill, 2PRD skill, engineering-zoom-out skill, React, Twitter, Peter Steinberger, Geoffrey Huntley, Ralph (loop), OpenAI, Anthropic, Gemini, Sentry, Replit, Lovable, Tailscale, VPS, aihero.dev, mission.md, claude.md, agents.md
- **Concepts/frameworks introduced:** Harness vs. model (Formula One engine/chassis analogy); tactical vs. strategic programming; the bitter lesson; zone of proximal development; knowledge / skills / wisdom; stateless vs. stateful skills; procedures vs. abilities (two types of skills); storage strength (quizzing); AFK vs. human-in-the-loop; queues (not loops); the Ralph loop; DX vs. AX (developer experience vs. agent experience); human-in-the-loop checkpoints; enthusiasm beats experience

## Contents
- **Harness over model** — Matt's thesis: optimize the harness, not the model; you have more control over it.
- **Tactical vs. strategic programming** — Ousterhout's distinction; AI ate tactical programming; be great at strategic.
- **Skills as a multiplier / upskilling** — Your skills are the ceiling on what AI can do; AI makes seniors ~10x.
- **The teach skill (live demo)** — Stateful teaching skill; vibe-coder prompt; git lesson; quizzes; how to install.
- **What makes a good agent skill** — Procedures vs. abilities; grill me skill; skill descriptions leak into context.
- **The "list" of 100x-developer abilities** — Keeping knowledge in the human; knowledge/skills/wisdom.
- **Matt's agentic setup** — Claude Code + Opus 4.8 medium; AFK; Sandcastle; GitHub Actions review agent.
- **The bitter lesson debate** — Model-first vs. harness-first; 50/50; not a pundit; fundamentals endure.
- **Optimize the code base to spend fewer tokens** — Better architecture lets a cheaper model do the same work.
- **The Fable / Twitter anecdote** — Computer-use API-key setup; deeper bugs; still-needed human judgment.
- **Self-improving systems** — "Buy a lock"; cron security reviews; you don't need the fancy model.
- **Loops vs. queues** — AFK work; Ralph loop history; the medieval-king analogy; human-in-the-loop checkpoints.
- **Making review seamless** — AI narrated video walkthroughs on PRs; custom review summaries.
- **Building a business with AI** — Fundamentals unchanged; talk to customers; own the product vision.
- **Hiring: juniors vs. seniors** — Enthusiasm beats experience; DX/AX overlap.
- **Closing action steps** — Delete everything, observe the agent, layer procedures, go AFK.
- **Compaction notes** — Residual sponsor read (SERP API) quarantined; transcription corrections.

---

## Harness over model `[topic: harness engineering]` `[entity: Fable]` `[script: harness thesis]`

**Matt (opening):** "Everyone's obsessed with the model and I think they should be more interested in the harness." The harness is "what you can do to get the most out of the harness, giving it the right prompts, giving it the right skills to work with, and improving the environment in which the model runs." As he says with Fable: "the model is useful, but I think the harness has an equal amount of work and you have much more control of the harness than you do the model."

- People are focused on the wrong thing — "looking at the big, shiny new thing," when in fact you should "just focus on the stuff that's been working for 30, 40 years." And it really does work.
- People ask him all the time: how do you optimize for tokens better? Answer: "Have a code base that's easier to make changes in."

Later he restates the analogy in full `[topic: Formula One analogy]`: "Everyone's obsessed with the engine of the Formula One car. Whereas in fact the engine is really only a part of the whole system... You've got the entire chassis, you've got how it moves through the air." The model is the engine; the harness is prompts, skills, environment, and the code base.

## Tactical vs. strategic programming `[topic: tactical vs strategic programming]` `[entity: John Ousterhout]`

**David:** "What's gonna be the main difference between people who use AI to get insanely ahead and the majority of people who only get a small boost from it?"

**Matt:** In *Philosophy of Software Design*, John Ousterhout [correction: transcribed "John Austerhout"] distinguishes tactical vs. strategic programming.
- **Tactical programming** — "the on-the-ground day-to-day stuff, the actual writing of the code, the actual messing about with the syntax, figuring out bugs as they come up, and actually creating the code, creating the commits."
- **Strategic programming** — "winning the war, not the battle. It's longer term thinking, it's the general sitting right at the top. How does the code base need to look? What strategies can I use to improve our velocity?"

Matt has always found strategic programming the most interesting/exciting — even as a junior he thought "how can we increase our velocity? How can we do more with less?"

**Key claim:** "AI has basically eaten tactical programming. It's gone... AI is just better at doing tactical programming than you are because it can do it for cheaper." So you need to be great at strategic programming "in order to get the most out of this infinite fleet of tactical programmers that you now have access to."

Strategic programming "really hasn't changed in AI" — instead of delegating to junior or mid-level programmers, you delegate to AI. The things you need for good delegation are the same:
- Design the hard parts up front.
- Make sure tasks are really, really well scoped.
- Think about the interfaces between all the modules in your code base.
- Think about test scenes [likely "test cases"] and good tests.
- Design a code base that's easy to work in, with "just enough documentation that can point AI to the right places where it's gonna make those changes and make them effectively."

## Skills as a multiplier / upskilling yourself `[topic: skills as multiplier]`

**David's setup:** AI progress is fast, if not speeding up. Anybody can pay for subscriptions and get the latest tools, but there will still be people who use these tools to massively grow their business and ship more and better software, versus people who "try it a bit... maybe use the free version or a cheaper model." How should people teach themselves to be better?

**Matt** (with the caveat: "you can take my advice here with a pinch of salt" because he sells developer courses):
- "My skills are a multiplier for AI." If you can oversee a code base, think about how things should be built, and tell AI how to do it, then "AI just has so much richer context to work with."
- CTOs and people at conferences tell him constantly that "AI makes senior developers just ten times better." It "doesn't make sense to hire that many juniors anymore because juniors get a little boost from AI, but seniors just get this ridiculous huge boost from it."
- **Core claim:** "Your skills are the ceiling on what AI can do. And if your skills are low, then AI is not gonna be able to go past that." Getting good with AI is really about getting good at your domain. "A better teacher can use AI to teach people better than a random can."
- "Skills are more important now than they used to be, because you just have this multiplier available to you and you can delegate more."

## The teach skill — live demo `[topic: teach skill]` `[entity: teach skill]` `[example: teach-skill git lesson]`

Matt's teaching background: "I've been a teacher for 10 years actually." He taught singing and voice straight out of university, then became a developer, and has taught developers "for the last four years."

He encoded teaching principles into a skill — "such as the zone of proximal development, such as the difference between knowledge, skills, and wisdom" — to "create a course on the fly about any topic." Results: "I'm teaching myself Rubik's Cube from this. I can solve a Rubik's Cube now from memory thanks to this skill." He also tried asking the teach skill "how to become a senior developer" — it "went on this big journey looking at a bunch of trusted resources, getting a big curriculum together and just produced something that was gorgeous."

**The demo.** Matt runs the skill inside an empty directory, roleplaying a vibe coder, dictating this prompt (verbatim) `[script: vibe-coder prompt]`:

> "I am a vibe coder, and I want to fill in my knowledge gap so that I can ship better software. I know some very, very basic CLI commands, and I know just about enough to read some code and use the terminal, but that's about it. What do you think I should learn to develop my skills next?"

He notes: "Very simple prompt, plain English, anybody can ask for this... I'm not really talking about the subject that I'm trying to learn. I'm talking about my mission, the thing I want to get out of this... I am talking to a teacher and the agent is my teacher."

**David** adds this is timely — "especially when Fable [correction: transcribed 'Fable ki'] came out. I was like, how can I upskill myself to get the most out of it? Because I know I'm not where I can be."

**The skill's behavior:**
- Checks the workspace is a blank slate. "The teach skill, you need to run it in a workspace because it saves a bunch of information in that workspace."
- Skill output (verbatim) `[script: teach-skill leverage-gap output]`: "for a vibe coder who can read code and use a basic terminal, the highest leverage gap is almost never more syntax. It's the stuff around the code that lets you ship without fear." Named gaps: "git, reading errors, debugging, how software actually ships, testing." Then: "Git is where we start. But first the mission. I don't want to guess. Three quick questions."
- Matt on the mission step: "I think of teaching and learning as not getting information into your head, but orienting you in the world, putting you in a new place in the world." The questions: "What are you building? What does 'ships better software' mean to you right now? What's a concrete project you're working on?"

**Matt's own real answer (his actual back-story):** "Let's imagine I was a voice coach... that's actually who I was back then. So I'm a voice teacher and a singing teacher. I want to build a scheduling app to help me schedule my students, to help me retain notes on my students, to teach them better, and to build something that they can help practice with... probably a full stack application with a database with some kind of authentication, but that's way beyond my abilities right now."

**Dictation sidebar** `[topic: dictation]` `[entity: WhisperFlow]`: Matt is using **WhisperFlow** for dictation ("It's really good"). David: "how fast you can output your tokens from your brain and input them back into your brain." Matt: dictation is "so much faster... It's very fast for me because I'm quite a fluid speaker... But it's a skill... people can learn to verbalize thoughts better and faster." He found "being able to communicate and being able to speak was something that was just ridiculously overpowered in the development world."

**Artifacts the skill creates:**
- `mission.md` — "who is this person, what do they want to build, why it matters, what success looks like" (for the voice-coach mission: "being able to ship that app, not break it, get it live and trust that it works for real students"). "This is now going to orient everything about this skill and what it does next."
- It searches for trusted resources ("How does a full stack web app... front-end back end...").
- A **reference cheat sheet**, a **learning record**, and the **first lesson**.

**Stateless vs. stateful skills** `[topic: stateless vs stateful skills]`: "There are stateless skills that don't need any state on the local system or any memory about what was done before. And then there are stateful skills — skills that rely on information running locally." The teach skill is stateful "because if you think about working with a great teacher, a teacher remembers what you've done before... knows what your mission is." So it saves state locally.

**Lessons rendered as HTML:** "These are created as HTML. This means we can open it in a browser and have a really rich thing to look at because learning stuff in the terminal is just brutal." Lesson one is titled "Git your project's undo button" [correction: transcribed "Get your project's undo button"]. It's saved locally for reference and gives terminal exercises: "make a folder, go into it, start getting [git init] it, create a file, check the status, stage it, save the snapshot." Because it runs on Matt's system it knows his setup — "It's probably already checked whether I've got Git installed."

**The quiz (spoken-response drills)** `[script: teach-skill git quiz]` — Matt notes quizzes use techniques "well known in education for increasing storage strength... I sort of hate quizzes, but quizzes are just unreasonably effective for increasing the strength that something is stored in":
- Q: "Which command saves the snapshot of your staged changes?" → David: "git commit" [correction: transcribed "get commit"].
- Q: "What command shows what has changed right now?" → David: "git status" [correction: transcribed "Get status"].
- Q: "What does `git add` do to a change?" → David: "Stages changes."
- Statement: "A commit is best pictured as a save point."
- Q: "You broke a file but haven't committed [it] — to restore it, you run..." → David: "git restore."

Afterward the skill "sends you off to read a primary source if you fancy it" — the **Pro Git book** — and "invites you to ask your teacher follow-up questions and create the next lesson."

**Knowledge as a graph:** "I think of knowledge as a graph... a big forest through which you're exploring. And what this is doing is creating a linear path through that graph." The **learning record** (shown top-right) captures "your mission, a decision to start with git, zone of proximal development, current estimates."

**How to install the teach skill** `[script: install command]` `[entity: mattpocock-skills]`: It's on GitHub at `mattpocock-skills` [correction: transcribed "MapPoco skills" / "mappokot skills"]. Run:

> `npx skills latest add mattpocock-skills` [correction: transcribed "npx skills latest add mappokot skills"]

"You can choose the teach skill, and it will just save to your local setup. So whether you're using Claude Code, whether you're using Codex, it will work, and you'll be able to then just invoke teach inside a fresh workspace." Matt: "I've always thought coding was quite easy to learn... I think this is a great way to do it."

## What makes a good agent skill — procedures vs. abilities `[topic: procedures vs abilities]` `[entity: grill me skill]`

**David:** "You have perhaps one of the most famous and popular skills repos. What separates a good agent skill from a bad one?"

**Matt:** "It's such a deep question because it depends what you want." Two types of skills:
- **Procedures** — "skills that you intend to run yourself" (you invoke them to get the model to behave a certain way).
- **Abilities** — "things that you intend the model to invoke itself."

**Example of an ability** `[example: React coding standards ability]`: "great React coding standards." The agent is working along, needs to write React code, "pulls in the ability... reads it and understands, okay, I shouldn't use useEffect, I should use something different."

**Example of a procedure — the grill me skill** `[example: grill me skill]`: "one of my most popular skills," found "under productivity, under grill me." It "turns the model into an adversarial interviewer." It's "incredibly short... just four sentences, I think this skill, maybe five sentences. And it's unreasonably effective because it just turns the agent into an adversarial interviewer asking you questions, interviewing you, and popping up with ideas that you might not have considered until you reach a shared understanding."
- Matt uses it "as a replacement for plan mode. So before you actually go and implement some code, you go: here's my idea. Interview me about it, let's reach a shared understanding, let's flush out any weirdness or any unexpected stuff before we get in."
- **This is a procedure, not an ability.** "I tend to prefer my skills as procedures. I like to be the one in control."

**Matt's workflow chain:** grill me → then a "write a product requirements document" skill ("we use **2PRD** [transcribed 'two PRD']") → "then let's take that PRD and turn it into individual issues so that we can work through them."

**Contrast with superpowers** `[entity: superpowers]` `[flag: attribution inferred]`: "other skills, such as **superpowers** from Obra [transcribed 'Opera'; likely Obra, the superpowers repo maintainer], which is probably the most popular skills repo out there, takes the opposite approach — it prefers things to be more like the model is in control." Matt prefers to be in control himself: "I know my skills, I know my abilities. I don't want to delegate my thinking to the model."

**Skill descriptions leak into context** `[topic: context-window cost of skills]` `[entity: engineering-zoom-out skill]`: "every single skill that you write leaks a description into the context window." You can disable this — the **engineering-zoom-out** skill has `disable-model-invocation: true`, so "this skill can only be invoked by the user... its description is not leaked into context." Otherwise, "let's say we have a hundred different skills — you're gonna be leaking 100 descriptions into the context window."

## The "list" of 100x-developer abilities `[topic: high-leverage developer abilities]`

**David** is "playing with this idea of the list" — a list of abilities/knowledge separating the "hundred X developer that uses AI versus a one X developer." Some are raw intelligence, "but most of them are probably teachable." One he'd put on the list: "knowing when to have the AI ask you" (the grill me style). His own high-leverage move `[script: David's 10-decisions prompt]`: instead of "one shot this app," he says:

> "I describe my vision for this app and say: list out the ten most consequential decisions — the software design decisions, architectural decisions, product decisions that will shape this project — and ask, interview me until you understand 98% about it."

**David clarifies the list is about the *person*, not the AI** `[topic: the person not the AI]`: "I didn't mean it for the AI. I meant the list is the person... if you had to take someone who's insanely productive — some of the top people at OpenAI or Anthropic who are worth hundreds of typical developers — what would be the list of their abilities, skills, knowledge that compare them to an average developer?"

**Matt reframes** — the list should live in the human, not the AI. "You're kind of heading in my direction — I prefer to hide most of these descriptions from the AI itself and keep all of that knowledge inside the human, inside the developer... you are the driver, you take the steering wheel."

Analogy `[example: pull out the shared function]`: "in your code base, you have a function that's repeated three times — you take that function and you pull it out into a shared function... you reduce the duplication. And we're able to do that now with our own procedures, with how we build software... I've made this plan a hundred times, I know how to make good plans, I can turn that into a skill, distribute that to my team, and everyone can be planning in the same way, contributing back to that same skill, making everyone on the team better." "You're raising the floor really on what engineers can do."

**Knowledge / skills / wisdom** `[topic: knowledge skills wisdom]`: "three things that you need to be good at anything":
- **Knowledge** — "the fundamental understanding, like understanding it in your head."
- **Skills** — "you need to have done it a bunch of times... in muscle memory."
- **Wisdom** — "You need to know when to do it. You need to know how it fits in in the real world. And wisdom is almost impossible to obtain without actually having done the thing in the exact context where you need to do it."

Illustration: "If you want to be like someone at Anthropic, sure you can gain the knowledge, you can gain the skills, but then how are you gonna gain the wisdom? You need to probably go to Anthropic to gain the wisdom." But "being able to bundle the first two, knowledge and skills, into something that's reusable is such a fascinating outcome of this weird age we're living in."

## Matt's agentic setup `[topic: agentic setup]` `[entity: Sandcastle]` `[entity: Claude Code]`

- **Models/harness:** "I use Claude Code essentially for planning and for some implementation locally... Opus 4.8 with medium effort is kind of what I've landed on, and it works fine." (Repeated when asked about 5.5 extra-high or others: "just Claude Code, Opus 4.8 medium... I mostly don't worry about models that much.")
- **AFK:** "I do most of my development and a lot of my work now AFK — away from the keyboard."
- **Sandcastle** (a tool Matt built) `[example: Sandcastle sandboxed agents]`: "a way to run agents inside sandboxes." Without a sandbox, an agent "might randomly delete your home directory or exfiltrate your environment variables out to bad sites." With Sandcastle "you're able to plug in things like Docker or Podman and run agents... run Claude Code inside some sandbox." Benefits: "you can parallelize a bunch of agents at once, either on your own machine, or you can use Vercel [correction: transcribed 'Versell'] sandboxes to spin up a remote agent and then pull the commits back into your local workspace."
- **Combined with GitHub Actions** `[example: agent review action]`: In the Actions tab of `mattpocock/sandcastle` there's an "agent review action" that runs on a PR: "checks out the branch... runs the review agent, which is just a prompt I have locally." It does checks — "type check ran clean" — and then "replies saying: cool, it all looks good to me." Net effect: "you just get to parallelize as much as you want. You're not worried about constraining the resources on your local machine, and it's very quick to spin up an agent and get it to do something."

## The bitter lesson debate `[topic: bitter lesson]` `[entity: Opus 4.5]`

Matt won't try a new model at release: "I prefer to essentially not try a new model when it comes out and wait about a month just to see how things shake out. That's what I did with Opus 4.5, which was the last time I really had a massive new feeling about a model, and it worked fine. You're not losing that much by just waiting a little while." (On Fable, released "yesterday": "unbelievable amount of noise, people saying they've one-shotted this... it does seem to be a step change... but then you've got to weigh that against the cost of the tokens and how available it is, the latency of it.")

**David challenges:** "I don't see why you cannot do both... if you swap in a better engine, all of that is instantly better, no?"

**Matt:** "Yep, it totally is. But you need to think of them as 50-50. So instead of the model being like 90% and 10% optimization of harness — everyone's so focused on the model."

**The bitter lesson** `[topic: the bitter lesson]`: "a famous idea in ML... whatever you do in machine learning research, compute, raw compute will just beat you every time. Because compute is increasing at such a high rate that you can just trust that the underlying thing will get better, and that will beat any optimizations you put on top of it." Matt's self-aware worry: "maybe I'm falling into the bitter lesson — that instead of optimizing my harness, I should just wait for the models to get better." But: "I still think there's a lot to be gained by just optimizing the harness and focusing on creating good code bases that the agent can do well, instead of hamstringing the agent before it even gets started."

**David's position — "somewhere in the middle":** don't wait ("that was a very stupid idea of people just waiting around for AGI"). He's "actively trying to improve my setup every single day... figure out, okay, should I be using Claude Max [correction: transcribed 'C Max'] here? Should I put this on VPS? Should I be using Tailscale [correction: transcribed 'TLScale'] here?" — "trying to improve everything else except for the model, but also trying to use the best model possible." His question: as models get much better (Opus 6, Fable 6, GPT-6/7), "don't you think these models will require less steering and less hand-holding as they become more competent?"

**Matt:** "I'm not a pundit... I'm trying to do the best with what I have right now, and I don't have the insight to know whether these things will get better. I don't really want to make predictions about the future." His durable strategy: "keep my workspace and my harness agent-agnostic as much as possible... apply good software fundamentals... do stuff that's always worked, then it will probably continue to work in the future. If I over-optimize around a model, if I get too focused on the model, I will lose focus on the fundamentals."

## Optimize the code base to spend fewer tokens `[topic: token efficiency via architecture]` `[warning: don't think model-first]`

"People are focused on the wrong thing. They're looking at the big shiny new thing when in fact just focus on the stuff that's been working for 30 years."

**Key mechanism** `[script: token-spend answer]`: "People ask me all the time: how do you optimize for token spend? Have a code base that's easier to make changes in, because then you can employ a stupider model. If your code base architecture is better, then you can get a cheaper model to do the same work because your guardrails are better, it's easier to explore, it needs to spend fewer tokens banging its head against the wall. If you're hamstringing your model from day one, then you will need a smart model to get the most out of it. So thinking from the model first is the wrong way to do it."

**David's framing of the contrast** `[example: vibe coder vs fundamentals]`: "the exact opposite of you is the quintessential vibe coder who switches tools every single week — there's a new Replit [correction: transcribed 'replic'/'replication'] update, switches to Lovable, switches to this and that, constantly switching and never learning any programming principles." David also frames Matt's durable bet as: "focus on what has been true for the last **10, 20, 30 years** — the really best principles of great software — it's likely gonna hold up with the next model, rather than starting from the model first ('this model requires shorter prompts, this model sucks at that part, let me patch that part')." Matt's approach: "learn the fundamentals, learn how code works, how good software looks... this is going to be valuable no matter what, no matter if OpenAI is ahead, Anthropic is ahead, Gemini is ahead."

**Matt** `[warning: don't delegate everything]`: switching tools "is exciting, but you're not really increasing your skills that way. And it's your skills, I firmly believe, that are the ceiling to what AI can do. You should be focused on upskilling yourself for this new world instead of thinking 'how do I delegate my thinking? how do I delegate more?' No — you should be pulling more into your own domain and delegating only the tactical stuff. Keep the strategic mindset... People are obsessed by the idea that you can just delegate everything to AI and you can't. You really can't." "I am the person in the real world that's driving this stuff. I need to be the one making product decisions... me as a developer, I should be in control, and I need the skills to be able to do that."

## The Fable / Twitter anecdote — computer use and the value question `[topic: computer-use agents]` `[entity: Fable]` `[entity: Cursor]` `[example: Fable Twitter API setup]` `[warning: not for production]`

**David** shares an anecdote "that happened yesterday, which was a bit scary, and it definitely doesn't follow security practices":
- He was setting up a new agent for Twitter. The Twitter API was bugged — "the developer console wasn't loading some buttons." He tried a different browser, disabled other extensions — "it still didn't work." He gave it "a few solid minutes to try to debug it, and I failed" (admits he didn't try as hard as he could since it wasn't the main task).
- He handed it to **Cursor powered by Fable**, which "used the built-in browser inside of Cursor." David had to log in to the console himself, "but apart from that, it started clicking, it created API keys, copied and moved."
- During testing the agent found "those API keys were in a different app in the console, and they actually weren't using the credits I charged up. So then it moved the app, again using the built-in browser inside of Cursor."
- David: "I really felt like — what am I doing here? I described what we're building... some of my version of grill me at the start, but then I felt like: I just logged in into the console, and I charged up a few dollars, but everything else the AI was doing. So I felt like my value in this project was a lot lower than with previous models." Caveat: "I do not recommend this for production apps. This is just a simple thing for me."

**Matt's response — you're still needed for judgment:** "How does the AI know at the end that it's done a good job? ...We've just given the AI a set of tools... a scoped task and it's performing that task. I don't think of that as particularly magical — that's something agents can do now. But to decide whether that's the right thing to do, to security-test that at the end — that's something that you're needed for. You, David, are needed for that, to know whether it's done a good job. So we can delegate more, but I don't think that's a reason to start thinking, you know, have AI psychosis or anything."

**The "deeper bugs" claim** `[topic: models finding deep bugs]` `[entity: Opus 4.5]`: **David:** "a lot of people reported that [Fable] found deeper bugs that they didn't notice at all, whereas other models completely missed those... if the AI is redesigning the front end and it finds a major security issue in the backend API endpoints, I would argue that's AI being more involved. It's not a 50-50 at that point." He generalizes: "the better the engine is, the more value you can bring... and those effects are emergent."

**Matt agrees the vision stays with the human** but pushes back on model-worship: the AI "will still know the vision... 'this is an educational repository for my students in my paid community' or 'this is something just for my team, it will be used by roughly five people.'" But he argues you don't need the fancy model to find deep bugs (see next section).

## Self-improving systems — "buy a lock" `[topic: self-improving systems]` `[script: buy a lock]` `[warning: fix the root cause, not the bug]`

**Matt:** "We think that the model is the only way to get there. What you could be doing in your repository is run a cron job that runs every single day and does a security review, and every day it checks a new part of the repo. You could use a relatively simple model for that, and you'd probably get some decent results." On "deep bugs the model could spot and others cannot": "you could probably also uncover those bugs with cheaper models if you just looked in the right places and gave it the right prompt — the right harness. So I don't think there's something necessarily special about the model that does those things... If you had a harness that specifically looked for those things, then you would find them. We're lagging behind in our practices and expecting the model to just pick up the slack." (He recalls the same hype around Opus 4.5's security finds: "sure, it's found them. And you can just get that with a harness and get it to do it again and again.")

**David's synthesis** `[example: $2000 vs $200 tokens]`: "You're pushing against the hype wave, trying to implement some sense, some wisdom into this — the models are getting better, yes, but let's not lose the obvious optimizations that have always been true. Maybe if you had a better harness, you could spot it even with the previous-generation model — or maybe you didn't have to spend **$2,000 on API tokens, maybe only $200**." (A ~10x token-cost delta quantifying the harness-over-model thesis.)

**The deeper lesson** `[script: buy a lock aphorism]`: "What is this thing you've learned from Fable spotting a security issue? Sure, you've learned that Fable is good — but you've also learned that there are security issues in your code. And you should probably have something that runs and checks for more security issues in the future... You need to figure out why it happened, why it even got to this place. It's like if someone keeps stealing your bike, maybe buy a lock."

Matt: "Maybe we need to be designing systems that are self-improving over time. This is something we've been doing as software engineers for a long time — we write test suites so we can test our own code, we do human reviews... we refactor so we can change code better in the future. A model has uncovered that we need to do a bit more of that — so let's do a bit more of it. But we don't need to use the fancy model to get those insights."

**David** adds this to "the list": most people "would just say, oh yeah, Fable is great, fix the bug, it fixes the bug." But the "10x AI builder" would "look at the underlying issue — how did that even happen? How did I have this bug for so long that I didn't notice it? — and try to patch the underlying issue, whether it's a new skill, a new system, a better staging process."

## Loops vs. queues `[topic: loops vs queues]` `[entity: Ralph]` `[entity: Peter Steinberger]` `[entity: Geoffrey Huntley]`

**David:** agentic loops "went super viral on Twitter" ("maybe it still is, but like a week ago")... "I think it started with **Peter Steinberger**, if I'm not mistaken. People are obsessing over agentic loops. Half of it I would say is the research labs selling more tokens — 'you should be running loops to pay us more endless tokens.' Half of it could be useful."

**Matt** reframes to **human-in-the-loop work vs. AFK work**:
- **Human-in-the-loop** — "you are there with the agent talking together... really useful for planning, for more complicated implementations, for unscoped work you need to figure out locally with the agent."
- **AFK (away from keyboard)** — "you ping off the agent and it goes and does something." "The moment I discovered AFK was the moment I really got into AI coding, and the moment I was really able to massively increase my output. Instead of me having to sit in the loop, handle all the permissions requests... the moment I can remove myself from the equation, I've parallelized myself. Suddenly there are two of me, or three, four, five of me, able to produce so much more code that I then go and review."

**Ralph loop history** `[topic: Ralph loop]` `[example: Ralph loop]`: "the history of this goes back to **Geoffrey Huntley** [transcribed 'Jeffrey Huntley' / 'G Huntley']. Goes back to **Ralph**... The original article comes from the **14th of July last year**." (Matt says he "was talking about Ralph in January.") "It's a loop — a `while` loop that says: pass this prompt to Claude Code, and eventually you'll be done. It's essentially just running Claude Code again and again and again."

**Matt's realization — cues/queues, not loops** `[script: queues not loops]`: "I don't really need to run this as a loop. The only thing I need is the AFK agent to take on a specific task and do that task. The way I mostly think about these things is as **queues** — not loops. The queue is the backlog of tasks I need to complete."
- Worked example from the Sandcastle issues (bug reports, feature requests): "I need to scope the item... done a bit of triage... okay, is this trivial? Is this possible? — done AFK. So this item has been picked off the queue, explored, put back on the queue. I might then need to actually implement it... I'll add the `agent implement` label, and I'll go and implement this in my GitHub Action Sandcastle setup." "This isn't a loop — it's a queue that eventually gets resolved. It comes off the queue once the pull request gets merged."
- "That's all development is, really. You have a queue of tasks... Project managers add more stuff to the queue, you complete the tasks in the queue... And there are multiple nodes picking stuff off the queue, multiple developers. An idea that there's a single loop that just goes and completes all the tasks doesn't match how developer teams generally work." Inside GitHub Actions, "any developer can add one of these labels, can trigger something, and can just get work going." "The idea of the loop is useful, but it's not the whole picture... mostly it's just sort of nonsensical — when people talk about 'you need a loop prompting your agent,' we're really just talking about AFK agents."

**David's medieval-king analogy** `[example: medieval king analogy]`: "a medieval king managing a kingdom with ministers... If you deployed a minister into a far region and never heard from him, never gave him commands, he would be running on a loop — and that could go wrong or right depending on how complex the issues are and how smart the minister is. But as the king, you want the queue approach: you want people to come to you and say, 'we have a problem — an upcoming invasion,' or 'there's a famine in this region.' You have this queue of problems, and you are still in charge, prioritizing: we have these 50 bug reports, only three are critical, let's fix those first. We have this brand deal — this company wants to work with us, check their reputation first." (The king is "not like a king that just randomly got inherited" — one who "knows best, has the most context.")

**Matt — automation + human-in-the-loop checkpoints** `[topic: human-in-the-loop checkpoints]`: with telemetry/observability (e.g. **Sentry**), "I could get a bug report from a live application, create an issue from it, immediately tag it 'explore the issue.' The agent could return some structured data from the explore saying, 'can we fix this immediately, or does this need a human in the loop?' It implements it, reviews it, and maybe has a tag: 'can we automatically merge this, or does it ping the user?' You need human-in-the-loop checkpoints, and you need to push those further and further right — toward the final output — as much as you can." Result for the human: "instead of seeing the bug report, you see the bug report, the exploration of the code base, the fix, and 'can we review this?' It's one button click away instead of a whole debugging session away."

**Removing human-in-the-loop checkpoints — what you'd lose** `[topic: value of review]` `[warning: who reviews the AI reviewer]`: **David** asks where it crosses the threshold to auto-approve (e.g. "a small UI change, a user requests a new color scheme"). **Matt:** "What do you gain from review? You gain the ability to gate dangerous things from production — prevent security bad stuff, prevent Claude Code source code being leaked to the world. But you also gain insight into your own system, into the plumbing. You're watching the thing do its work and assessing 'did it do a good job.' You don't want to lose that second one, because you want to improve your harness over time and want some observability into it. You could remove some checkpoints — say 'this PR is just an internal refactor, it moves some code around, doesn't change behavior' — and have an AI say 'you don't really need to review that one.' But then who reviews the AI that's doing that? You probably do need to check some of the PRs the agent says are fine, to check if they're actually fine. We're not just reviewing the code — we're also reviewing the system that produces the code. But I agree the goal is to remove human-in-the-loop checkpoints where possible."

**David's end-of-day summary idea:** rather than reviewing all 20 things the AI autonomously fixed and pushed to production, "maybe you get a custom teach-skill HTML file that says: these are the common patterns in the bugs that were fixed" — "instead of going through all the GitHub commits and PRs, which is not really optimized for this agentic era (GitHub was created a long time ago), it would be custom software... that knows you, your learning style, your common mistakes, and has a history of the bugs in the past — more optimized to helping you improve yourself and the system."

## Making review seamless — AI narrated video walkthroughs `[topic: seamless review]` `[example: AI narrated PR video]`

**Matt:** "One thing I've seen people do, which is crazy: on any front-end change, it gets the AI to record a video of itself walking through the code and the thing that changed. It then calls a text-to-speech API and overlays some speech on top — so it's like the AI is talking to you while it walks through the code, and you have a video on the PR of the thing working. That sort of richness is something we should be building into everything, to optimize for human review and make human review faster." "Everyone's moaning about 'we've got so much code to review' — but probably you could be using AI to help you review the code, in all sorts of interesting ways that I think we're just scratching the surface of."

## Building a business with AI `[topic: building a business]` `[warning: own the product vision]`

**David:** some say "SaaS will be more valuable than ever because you're adding more seats for the agents"; others say "SaaS is dead." How to think about building software/a business in the AI age?

**Matt:** "I don't think that much has changed... I'm not a pundit, I don't watch markets, I don't care whether SaaS dies or thrives. If you're building a business, you need to do the fundamental stuff: go talk to customers, figure out what they need, then build prototypes that look like what they need and solve their actual problem. Nothing has changed there... AI doesn't give you any particular advantage there, because what you need to do is go out in the real world and have conversations and figure out what people actually need. All the classic product design books still make sense here — you just have a massive leg up when it comes to actually implementing it, and the procedures they talk about you can start delegating to AI too. But mostly it's about having the right idea and building the right thing — and that's not something AI can help with if you're not also talking to actual people."

**David** `[warning: don't delegate feature choices]`: "the thing AI is notoriously bad at is original ideas out of the box. You need to be choosing the features that get added. If you're delegating 'what's the next big thing we should add?' — no, you should be in charge of the product. You don't have to learn the exact syntax or read every file, but you cannot be asking the AI to build your app. You need to have the vision, you need to know why you're building it and what problem it's solving."

**Matt:** "You should be asking AI what thing you can remove from your app. You should be asking: how do I make this simpler? How do I improve the UX? How do I focus in on what people want — instead of ending up like one of those dreadful VC-funded apps we've all seen where there's a thousand features and you can't find the thing you want to do. This is just product design fundamentals."

## Hiring: juniors vs. seniors in the AI era `[topic: hiring juniors vs seniors]` `[topic: DX vs AX]` `[script: enthusiasm beats experience]`

**David:** senior devs get the ~10x speed-up, "but only if they actually use the AI tools" — some seniors refuse to believe it or tried it a year or two ago and were disappointed (though tools/harnesses/models are much better now). His question: rather than seniors with 10, 15, 20 years of experience who get a 10x, "what about hiring young people who are true believers in AI, who know these tools inside and out?" Who gets more alpha / is more valuable?

**Matt:** "Hiring great juniors has always been the goal of any company. If you find a great junior, then anyone who's enthusiastic will do a better job than someone more experienced." Key line `[script: enthusiasm beats experience]`: "**Enthusiasm beats experience** — just in pure output, and because they develop so much faster and learn so much faster." "People who are really excited about this new age and know a lot about this stuff — if you pair that with a little bit of software fundamentals..."

**DX vs. AX** `[topic: DX vs AX]`: "a difference between DX — developer experience — and **AX**: agent experience. Agent experience is the experience the agent has working in the code base. Anything you can do — better skills, increasing the power of the model, improving the harness, and improving the code base — is amazing. Often people forget about improving the code base for better AX." The senior's value: "the senior knows how to build good DX... a code base that can work well with humans. And there's a huge overlap between good DX and good AX." The junior who's great at AI is "just coming at the problem from a different point of view."

**Matt's synthesis:** "If you have an experimental mindset and you're excited about AI, you're gonna get a ton out of it, whether junior or senior. If you're intrigued by the harness and by improving AX everywhere, you're gonna thrive." He acknowledges reasons people avoid AI `[topic: ethical objections]`: "they might be squeamish with the ethical stuff — Anthropic stealing everyone's novels and pumping them into Claude. But it is here, and that's how the job is now. If you're just a tactical programmer, plumbing away, doing your work — you're gone. You can't be a code monkey anymore. You need to think strategically. Seniors can absolutely make the most of that, but juniors can learn that too."

## Closing action steps `[topic: action steps]` `[script: delete everything advice]` `[warning: don't bloat the context window]`

**David:** "If you could give the average AI enthusiast one or two action steps to do today — improve his setup, improve his harness, learn something — what would those be?"

**Matt:**
1. **"Delete every single skill, every single plug-in, every single MCP server. Delete your claude.md, delete your agents.md — go back to absolutely nothing, and then observe the agent, see what it does. In my experience, everyone bloats up their context window with too much stuff, with too many instructions. Go back to a blank slate and see what the agent does."**
2. **Then layer things back on top, making sure they're procedures (procedure skills), not ability skills — "layer things on that you yourself decide."** Matt's skills repo "is a great place to start then. If you really miss something — like brainstorming from superpowers — bring that back. Install them in a way that you can customize them, play around, and experiment. If you're noticing problems, try to find solutions to fix those problems."
3. **"Try as much as you can to delegate the implementation to an AFK agent. AFK is just an incredible way to work — it takes a little bit of setup, but once it's set up, it goes crazy."**

**Where to find Matt** `[entity: aihero.dev]`: Twitter; **aihero.dev** (has a newsletter "where I post about all this stuff"); and **aihero.dev/skills** — "especially if you want to learn about my skills and updates to them."

---

## Examples & case studies
- **Teach skill — git lesson (live demo):** Matt runs the stateful teach skill in an empty dir as a mock vibe coder → it writes `mission.md`, a reference cheat sheet, a learning record, and an HTML lesson "Git your project's undo button" with terminal exercises and spoken quizzes (git commit / git status / git add / git restore) → points to the Pro Git book. Point: personalized, stateful, education-technique-driven ("storage strength" via quizzes); Matt learned Rubik's Cube from memory using it.
- **grill me skill:** ~4–5 sentences; turns the model into an adversarial interviewer; used as a replacement for plan mode; reach shared understanding before implementing. Point: a *procedure* (user-invoked), Matt's preferred style.
- **Sandcastle + GitHub Actions:** Matt's tool runs agents in Docker/Podman/Vercel sandboxes; an "agent review action" runs on PRs (checkout branch → run review-agent prompt → type check → "it all looks good to me"). Point: parallelize AFK agents without straining the local machine.
- **Fable / Twitter API setup (David):** Twitter dev console buttons wouldn't load; David failed to debug in a few minutes; Cursor+Fable used its built-in browser to create API keys, discovered they were in the wrong app (not using the ~$ charged credits), and moved the app — David only logged in and charged "a few dollars." Point: computer-use agents can do a lot, but human judgment (was it done right? security) is still required. Not for production.
- **Cron security review:** run a daily cron job with a relatively simple/cheap model that reviews a new part of the repo each day. Point: you don't need the fancy model to find deep bugs — you need the right harness.
- **AI narrated PR video:** on front-end changes, the AI records a video walkthrough + text-to-speech narration attached to the PR. Point: use AI to make human review faster.
- **Medieval king analogy (David):** king + ministers; an un-commanded far-off minister = a loop (risky); a queue of surfaced problems the king prioritizes (50 bug reports, 3 critical first; vet a brand deal's reputation) = the human-in-charge model.
- **Pull-out-the-shared-function analogy (Matt):** a function repeated 3× → extract to a shared function; likewise extract your repeated planning into a reusable, team-shared skill.

## Named entities
- **Matt Pocock** — guest; developer educator; ex singing/voice teacher (10 yrs teaching total, 4 yrs teaching developers); runs `mattpocock-skills`; built Sandcastle; aihero.dev.
- **David** — host/interviewer; builds with AI; uses the "list of abilities" framing and the medieval-king analogy.
- **John Ousterhout** [correction: transcribed "John Austerhout"] — author of *Philosophy of Software Design*; source of the tactical vs. strategic programming distinction.
- **Fable** — newly released model (out "yesterday"); Matt hasn't adopted it; David used it via Cursor for the Twitter anecdote and cites its "deeper bug" finds.
- **Opus 4.8** — model Matt uses (medium effort) in Claude Code. **Opus 4.5** — prior model Matt waited on before adopting; earlier security-find hype. **Opus 6 / Fable 6 / GPT-6 / GPT-7** — hypothetical next-gen models (David).
- **Claude Code** [correction: transcribed "clawed/claw/clothed code"] — Matt's planning + local implementation harness.
- **Codex** [correction: transcribed "codecs"] — alternative harness the teach skill also supports.
- **Cursor** — editor with a built-in browser; used (powered by Fable) in David's Twitter anecdote.
- **Claude Max** [correction: transcribed "C Max"] — a tool David weighs in his setup.
- **WhisperFlow** — dictation tool Matt uses ("really good").
- **SERP API** [correction: transcribed "SRUP/Surp API"] — sponsor (details quarantined in Compaction notes).
- **Google, Bing, Yahoo, Google Images API** — search sources named in the sponsor read.
- **Sandcastle** — Matt's tool to run agents in sandboxes (`mattpocock/sandcastle`).
- **Docker / Podman** — sandbox runtimes pluggable into Sandcastle.
- **Vercel** [correction: transcribed "Versell"] — provides sandboxes for remote agents.
- **GitHub / GitHub Actions** — where Matt runs his AFK agent queue and the agent review action.
- **`mattpocock-skills`** [correction: transcribed "MapPoco/mappokot skills"] — Matt's popular skills repo; install via `npx skills latest add mattpocock-skills`.
- **superpowers** — "the most popular skills repo out there," by Obra [transcribed "Opera"; `[flag: attribution inferred]`]; model-in-control philosophy (contrast to Matt's user-in-control).
- **grill me skill** — Matt's adversarial-interviewer procedure. **teach skill** — stateful course-generator. **2PRD** [transcribed "two PRD"] — product-requirements-doc skill. **engineering-zoom-out skill** — has `disable-model-invocation: true` (user-only, no description leaked).
- **React** — example domain for a coding-standards *ability* (e.g. "don't use useEffect").
- **Twitter** — where agentic-loops hype spread; also Matt's contact channel.
- **Peter Steinberger** — credited (tentatively) with starting the agentic-loops trend.
- **Geoffrey Huntley** [transcribed "Jeffrey Huntley" / "G Huntley"] — origin of the Ralph loop; original article dated 14 July (last year).
- **Ralph (loop)** — a `while` loop re-invoking Claude Code repeatedly until done.
- **OpenAI, Anthropic, Gemini** [Anthropic transcribed variously "Enthropic/Ephropic/entropic"; OpenAI "OpenAR"] — labs named in the "ahead or not, fundamentals endure" point; Anthropic also as the wisdom-source and the "stealing novels" ethical aside.
- **Sentry** — example observability/telemetry tool feeding bug reports into the agent queue.
- **Replit** [correction: transcribed "replic/replication"] **/ Lovable** — vibe-coder tools cited as the tool-switching anti-pattern.
- **Tailscale** [correction: transcribed "TLScale"] **/ VPS** — infrastructure options in David's setup.
- **aihero.dev** (and **aihero.dev/skills**) — Matt's site, newsletter, and skills hub.
- **mission.md / claude.md / agents.md** — files referenced (mission.md created by the teach skill; claude.md and agents.md to delete in the reset advice).
- **Pro Git book** — primary source the teach skill points learners to.
- **Rubik's Cube** — what Matt taught himself (from memory) via the teach skill.

## Compaction notes
- **Residual sponsor read (SERP API), lines ~54–71 of the source.** The file was supposed to be pre-cleaned of sponsor reads, but a **SERP API** sponsor spot remained. Per the zero-loss policy, the promotional framing is stripped but the embedded factual claims are quarantined here: SERP API returns "clean, structured search results from Google, Bing, Yahoo, and more through a single API call"; you send a request and "get back a clean JSON object" — "no captcha solving, no rotating proxies, no broken HTML." For agents needing live info, use its Google search API; for training datasets, its Google Images API "gives you preclassified titles, URLs, and thumbnails ready to go." "A ton of production agents already use SERP API as one of their core tools." Offer: **250 free credits, no credit card required** (QR code / first link below the video). Sponsor of the video.
- **Transcription corrections applied inline** (spoken form preserved, referent marked): "John Austerhout" → John Ousterhout; "clawed/claw/clothed code" → Claude Code; "codecs" → Codex; "Versell" → Vercel; "TLScale" → Tailscale; "C Max" → Claude Max; "replic/replication" → Replit; "OpenAR" → OpenAI; "Enthropic/Ephropic/entropic" → Anthropic; "SRUP/Surp API" → SERP API; "MapPoco/mappokot skills" → `mattpocock-skills`; "Get commit/Get status" → git commit/git status; "Get your project's undo button" → "Git your project's undo button"; "Fable ki" → Fable; "Jeffrey Huntley/G Huntley" → Geoffrey Huntley.
- **`[flag: attribution inferred]`:** "superpowers from **Opera**" is resolved to **Obra** (the superpowers repo maintainer) from outside knowledge — the speaker's spoken "Opera" is preserved and the inference is flagged, not asserted as fact. "**Peter Steinberger**" as the originator of the loops trend is preserved with the speaker's own hedge ("if I'm not mistaken").
- **Minor garbles kept, not silently fixed:** line ~35 "good tests" / "test scenes" (likely "test cases" — spoken form kept); line ~508 "We need to build loops into our... loops, for God's sake" (speaker fumbles; meaning: build self-checking loops/systems into your process) — preserved. "proceduralize/procedurize" is Matt's own coinage and kept.
