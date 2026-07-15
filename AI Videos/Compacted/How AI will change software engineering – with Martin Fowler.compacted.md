# How AI Will Change Software Engineering — Martin Fowler Interview

## Metadata
- **Source:** Martin Fowler (Chief Scientist, ThoughtWorks), interviewed on The Pragmatic Engineer podcast; host is the Pragmatic Engineer (Gergely Orosz) [flag: attribution inferred — host is never named in transcript; identified from repeated "pragmatic" sponsor URLs and "the pragmatic engineer" reference]
- **Participants/speakers:** Two speakers — (1) the interviewer/host, (2) Martin Fowler (guest). NOTE: transcript diarization intermittently bleeds in bogus labels "Aaron Ross Powell" / "Aaron Powell" (lines 541, 556, 851, 1069); these are NOT real participants — they are corrupted labels for the host's turns [flag: attribution inferred]
- **Original format:** Podcast transcript (video/YouTube)
- **Content type:** Long-form interview / commentary on AI's impact on software engineering
- **Key topics:** determinism→non-determinism as AI's core shift; vibe coding and the learning loop; LLM-assisted legacy-code understanding; refactoring in the AI era; design patterns' rise and decline; agile/spec-driven development; enterprise vs startup AI adoption; how to evaluate information sources; junior-engineer career advice; state of the tech industry
- **Named entities:** Martin Fowler, Kent Beck, Jim Odell (Jim O'Dell), Rebecca Parsons, Daryl Smith, James Lewis, Unmesh Joshi, Birgitta Böckeler, Simon Willison, Steve Yegge, Grady Booch, Ralph Johnson, John Brant, Don Roberts, Jim Highsmith, Alistair Cockburn, Dave Thomas, Bob Martin, Adam Tornhill, Jimmy Nilsson, Boris (Claude Code creator), Daniel Kahneman, Robert Moses, Robert Caro (unnamed in source), Thomas (Linear CTO), ThoughtWorks, Coopers & Lybrand, P-Tech, Chrysler, Rational, IBM VisualAge, JetBrains (IntelliJ IDEA, ReSharper), Xcode/Apple, Cursor, Claude Code, Anthropic, Godot, Uber, American Express, Federal Reserve (Boston), Statsig, Linear, Stack Overflow, Experts Exchange, Ruby, Smalltalk, Pharo, Fortran, COBOL, Java, JavaScript, Lisp, University of Illinois (Urbana-Champaign), AWS, Google Cloud, DynamoDB, Concordia (board game)
- **Concepts/frameworks introduced:** determinism→non-determinism shift; vibe coding; the learning loop; refactoring (small behavior-preserving steps); code smells; design patterns / pattern vocabulary; domain-specific languages (DSLs) & ubiquitous language; domain-driven design; spec-driven development; ThoughtWorks Technology Radar (rings: Adopt/Trial/Assess/Hold; "blips"; Doppler group); Agile Manifesto (4 values, 12 principles); thin slices / tight feedback loops; engineering tolerances analogy; expert-generalist traits; "don't trust but verify"; "No Silver Bullet"

## Contents
1. **The core change: determinism → non-determinism** — why AI is the biggest shift of Fowler's career, compared to assembly→high-level languages.
2. **Fowler's origin story** — how he got into software (late 70s/80s), object orientation, ThoughtWorks.
3. **The ThoughtWorks Technology Radar** — origin, process, philosophy.
4. **Assembly → high-level languages** — the historical analog and what the mind-shift was.
5. **Abstraction jump vs non-determinism jump** — the chess-notation example; building your own language.
6. **Engineering tolerances analogy** — non-determinism and the risk of "skating too close to the edge."
7. **New workflows LLMs enable** — prototyping/exploration; legacy-code understanding; one-to-one coding; team questions.
8. **Vibe coding** — definition, the SVG anecdote, the learning-loop argument.
9. **The learning problem & code review overload** — building a language to talk to the LLM; unfamiliar environments; the Stack Overflow parallel.
10. **Testing with LLMs** — Simon Willison, Birgitta; LLMs lying about tests; the date-gaslighting anecdote.
11. **Where LLMs are becoming routine** — and spec-driven development vs waterfall.
12. **DSLs and enterprise communication** — non-programmers reading business logic; banks, Federal Reserve, regulated industries.
13. **Enterprise vs startup AI adoption** — caution, non-monolithic orgs, risk tolerance.
14. **Refactoring** — the 1999 book origin (Chrysler/Kent Beck), the refactoring browser, second edition (2019), AI and refactoring.
15. **Design patterns** — Patterns of Enterprise Application Architecture (2002), why patterns faded, jargon, Grady Booch's cloud theory, Uber/AmEx lingo.
16. **Agile Manifesto** — the 2001 story, reception, progress since.
17. **Agile + AI** — thin slices, cycle time, the Boris/Claude Code 20-prototypes example.
18. **How Fowler learns / evaluating sources** — trust the uncertain; Jimmy Nilsson; trade-offs over cookbook answers.
19. **Advice for junior engineers** — find mentors; probe the AI.
20. **State of the tech industry** — bubble, depression, zero-interest-rate end, long-term optimism.
21. **Rapid-fire** — favorite language, book recommendations, board game.
22. **Host's closing takeaways.**
- **Compaction notes** (residual sponsor-read facts) & **Examples & case studies** & **Named entities** follow.

---

## 1. The core change: determinism → non-determinism `[topic: AI as a paradigm shift]` `[entity: Martin Fowler]`

Asked what similar changes he's seen that compare to AI, Fowler: "It's the biggest, I think, in my career." Looking at the whole history of software development, the comparable thing would be the shift from assembly language to the very first high-level languages.

The biggest part of it is the shift from determinism to non-determinism. "Suddenly you're working in an environment that's non-deterministic, which completely changes" how you have to think about it.

## 2. Fowler's origin story `[topic: career path]` `[entity: Martin Fowler]` `[example: how Fowler got into software]`

- Got into software ~40-ish years ago — late 70s / early 80s. Like many things, "kind of accidental."
- At school he was "clearly no good at writing" (lousy marks for anything to do with writing), but good at mathematics and physics, so leaned toward engineering.
- Interested in electronics, partly because he's "hopeless with my hands" — can't do anything requiring strength or physical coordination. Anecdote: tried looking after his car, "couldn't get the rusted nuts off." Electronics was okay because "it's more in the brain" — you only need to handle a soldering iron. Computers were one step easier: "I don't even need the soldering iron." So he drifted into computers.
- Before university: a year working with the UK Atomic Energy Authority ("or ukulele as we call it"), doing programming in **Fortran 4**.
- Degree was a mix of electronic engineering and computer science. On graduating, traditional engineering jobs "weren't terribly well paid and weren't terribly high status," so he went into computing where there was more opportunity. This was before the internet took off.
- **First job:** consulting company **Coopers & Lybrand** ("or as I refer to them, Cheetham and Lightwhelm" — a running joke; also rendered "Cheetaman Lightwhelm"). His actual job: he was one of the few people who knew **Unix** (learned at college), so he looked after workstations running the "weird software" the strategy group used. He then got interested in their information-strategy work and drifted into it. Looking back: "there was a lot of snake oil involved," but it got him early into **object-oriented thinking** in the **mid-80s**, which was extremely useful.
- How he got into object orientation despite the un-cutting-edge setting: the little group had run into a guy with interesting (and some "slightly crazy") ideas who packaged them under the term "object orientation" — "part of the snake oil, as it were." Fowler softens: "a little bit cruel to call it Snake Oil, because he had some very good ideas as well."
- **Jim Odell (Jim O'Dell):** an American consultant brought in — "the really the biggest mentor and influence upon my early career." An early adopter of information engineering, independent consultant and teacher.
- Left Coopers & Lybrand after ~2 years to join **P-Tech** ("the crazy company") — a small company; grand total of four people in the UK office, "and that was the largest office in the company." Stayed a couple of years. So he saw a big company's craziness, then a small company's craziness.
- Went independent, "helped greatly by Jim Odell, who fed me a lot of work." On leaving P-Tech: "that's it, independence is the life for me, I'm never gonna work for a company again. Famous last words."
- Did well as an independent consultant through the 90s; wrote his first books during that time; **moved to the United States in '93**.
- Met **Kent Beck** and worked with him at **Chrysler**, the famous **C3 project** — "the birth project of extreme programming." So Fowler had the object-orientation background AND the agile/XP background.
- **ThoughtWorks** started as just a client he'd help out. They were tackling a big project (for them at the time) — "about a hundred people working on the project" — and it was "clearly gonna crash and burn." Fowler helped them see what was going on and how to avoid it; they recovered, then invited him to join. His mental frame: "join a company again, maybe for a couple of years."
- Why he liked them: "other clients would say, these are really good ideas, but they're really hard to implement. And [ThoughtWorks] would say these are really good ideas, they're really hard to implement, but we'll give it a try. And they usually pulled it off." He joined **25 years ago**.
- **Title = Chief Scientist**, held "for over a decade" (since he joined). Self-deprecating: "I'm chief of nobody and I don't do any science." The title was fashionable then for a public-facing ideas person — e.g. **Grady Booch was Chief Scientist at Rational** at the time. At ThoughtWorks then, anyone could choose their own job title, "but I didn't get to choose mine. I had to take the chief scientist one." Titles they rejected: "flagpole," "battering ram," "loudmouth" (his most preferred).

## 3. The ThoughtWorks Technology Radar `[topic: how the Radar is made]` `[entity: ThoughtWorks Technology Radar]` `[example: Radar origin & process]`

The Radar comes out **every six months**; the latest just launched "today" (so a few weeks old by publication).

Items the host cites from the newest Radar's **Adapting/Adopt-recommended** list [correction: host said "adapting," context is the recommended ring]:
- Using pre-commit hooks
- **ClickHouse** for database analytics
- **vLLM** [transcribed "VLM"; described as "for learning LLMs on cloud or on-prem in a really efficient way" — i.e. running/serving LLMs efficiently] [flag: attribution inferred]
- Trialing **Claude Code** [transcribed "claw code"]
- **FastMCP** — "an MCP framework for MCP servers" [transcribed "MC framework for MCB servers"]
- Plus many AI/LLM-related things in **Assess**.

**Origin story (started just over ~10 years ago):**
- ThoughtWorks pushes to have technical practitioners involved at various levels of running the business.
- Former CTO **Rebecca Parsons** became CTO and wanted "an advisory board who will keep me connected with what's going on in projects" — created the **Technology Advisory Board**, meeting two or three times a year. Fowler was on it mainly as "a public face of the company."
- At one meeting, **Daryl Smith** (Rebecca's TA — technical assistant) said it'd be good to get a picture of what technologies they were using across all their projects and how useful they are, to better exchange ideas — "we struggle to percolate good ideas around enough." (Even at "a few thousand" people it struggled; "we're 10,000 now.")
- Daryl came up with the **radar metaphor** and its rings. They created the Radar and, per ThoughtWorks ethos, made it public: "we give away our secret source all the time."

**Process today:**
- Originally the people in the room were hands-on advising clients. As they grew "an order of magnitude," that got harder, so they created a process where people **submit/nominate "blips"** (a blip = a point/entry on the radar).
- A blip goes to someone connected geographically / by line of business / by technology, who briefs the members of the group now called the **Doppler group** ("because we make a radar" — "we can be a bit loose with our metaphors").
- **Blip-gathering sessions** run about a month or two before the Radar meeting; at the meeting they go through blips one by one and decide which to put on the radar. Cross-pollination happens ("Oh yeah, I talked to somebody about this as well"). "It's very much this bottom up exercise."
- Fowler, "so detached from the day to day," often has no idea what most of the technologies are, but latches onto themes. **Microservices** (~10 years ago) was an important theme that came up through the Radar process; he got together with **James Lewis** and "we ended up writing a good bit further about that."

**Philosophy:** ThoughtWorks never said "this is the thing for the industry" — "this is a thing for us. This is what we see. This is what we recommend." They encourage clients to **make their own radars** (there are even tools for it). A client radar can be more forceful ("this is what we think you should be doing") and more choosy (clients can say "we're just not interested in certain technologies"). For ThoughtWorks itself: "if our clients are doing it, then we're gonna find out about it... We have to use it."

## 4. Assembly → high-level languages `[topic: the historical analog]` `[entity: Fortran, COBOL]` `[example: the assembly-to-high-level shift]`

The comparable historical shift is assembly → the first high-level languages ("before my time... when first started coming up with COBOL and Fortran and the like"). "There was a bit of assembly around when I was working still." Fowler "did very little assembly at university, but it's been very useful because I never want to do it again."

What the shift entailed:
- Assembly was very specific to individual chips: "the instructions were different on every chip," plus registers, memory access. Very convoluted ways of doing even the simplest thing — "your only instruction was for something like move this value from the memory location to this register." You always had to think in very low-level forms.
- Even "relatively poor" **Fortran 4** let you write conditional statements and loops. Limitation: "I can go `if` and I can get one statement. I can't do a block of statements, I have to use go-to's — but it's better than what you can do in assembly."
- The shift: moving away from the hardware to thinking in something more abstract. "A very, very big shift."
- Fortran also insulated you from the hardware — "am I running this on a mainframe? Am I running this on a mini-computer?" Languages varied a little from place to place, but "you've got a degree of decoupling there that was quite significant."
- Fowler only did this on "small microprocessor-like units" because of the electronic-engineering angle — "we were fairly close to the metal anyway."
- With LLMs it's "a similar degree of mind shift," but the interesting thing: "the shift is not so much of an increase of a level of abstraction (although there is a bit of that) — the biggest part of it is the shift from determinism to non-determinism."
- Host framing (sponsor bridge): the assembly→high-level transition "wasn't just about changing the language we use — it required entirely new tool chains"; similarly, AI-accelerated development "isn't just about shipping faster, it's about measuring whether what you ship actually delivers value."

## 5. Abstraction jump vs non-determinism jump `[topic: is AI an abstraction jump?]` `[entity: Lisp, Unmesh Joshi]` `[example: chess-notation and LLMs]`

Host's naive framing: three levels — assembly (aware of hardware) → high-level languages (C, later Java, later JavaScript — aware of the logic, not the hardware) → now English generating the code. "You're saying you don't think it's an abstraction jump?"

Fowler: "I think it *is* a bit of an abstraction jump. I think the abstraction jump difference is smaller than the determinism/non-determinism jump."

Key point about high-level languages he'd earlier omitted: **the ability to create your own abstractions in the language.** Particularly important with object orientation and expressive functional languages like **Lisp**. Fortran/COBOL could do it "to some extent" (Fortran has subroutines), but modern languages give you far more tools for building abstractions. "That ability to build abstractions is crucial."

- **Old Lisp adage:** "what you want to do is to create your own language in Lisp and then solve your problem using the language that you've created." Fowler: "that way of thinking is a good way of thinking in any programming language. You're both solving the problem AND creating a language to describe the kinds of problems you're trying to solve in. And if you can balance those two nicely, that is what leads to very maintainable and flexible code." (Host links this to domain-driven development.)
- AI helps build abstractions "a bit more fluidly," but the problem is "non-deterministic implementations of those abstractions" — "we've got to learn a whole new set of balancing tricks to get around that."
- **Unmesh Joshi** (Fowler's colleague) has written things Fowler's been enjoying: "using the LLM to co-build an abstraction, and then using the abstraction to talk more effectively to the LLM." Fowler finds this a "really interesting way of thinking."

**Chess-notation example** (host, from a book neither can name — "we'll have to dig it out later"): if you describe a whole load of chess matches to an LLM *in plain English*, the LLM can't really understand how to play chess. But describe those same matches *in chess notation*, and it can. The insight: you shrink the token size, but you're also "using a much more rigorous notation to describe the problem." Maybe the angle for using LLMs is to "come up with a rigorous way of speaking" to get more traction. Fowler ties this to **domain-driven design / ubiquitous languages** and his own work "a decade or so ago around domain-specific languages and language workbenches."

## 6. Engineering tolerances analogy `[topic: non-determinism as a first for all developers]` `[entity: structural engineering]` `[example: tolerances / bridges]`

Host: is this the first time we have a tool this *wide* across software engineering that is non-deterministic? We had neural nets before, but their application was "a lot more niche." Now "every single developer... if you're using code generation, you are using non-deterministic things."

Fowler: "It's a whole new way of thinking," with interesting parallels to other forms of engineering, which think in terms of **tolerances**. "My wife's a structural engineer" — she always thinks "how much extra stuff do I have to do beyond what the math tells me because I need it for tolerances?" She mostly knows the properties of wood/concrete/steel "but I've got to go for the worst case." Software needs some of that thinking — "realizing that we can't skate too close to the edge because otherwise we're going to have some bridges collapsing."

**Warning:** "I suspect we're going to do that, particularly on the security side. We're going to have some noticeable crashes... because people have skated way too close to the edge in terms of the non-determinism of the tools they're using."

## 7. New workflows LLMs enable `[topic: new AI-enabled workflows]` `[entity: LLMs, legacy systems, RAG]` `[example: legacy-code graph database]`

Three-plus areas:

1. **Prototyping / exploration** — "being able to knock up a prototype in a matter of days that's just way more than you could have done previously." This is the vibe-coding thing, but more than that: an ability to try explorations rapidly ("I'm not really quite sure what to do with this, but I can spend a couple of days exploring the idea much more rapidly"), including by people who don't think of themselves as software developers. "As long as you treat that within its right bounds, that's a very valuable area." (With good reason to be suspicious of taking it too far.)

2. **Understanding existing legacy systems** — "completely opposite end of scale." Fowler's colleagues put work into this a year or two ago. Method: take the code, do the semantic analysis on it, **populate a graph database** with that information, then use the graph database "in a RAG-like style" — you can interrogate it: "what happens to this piece of data? Which bits of code touch this [data] as it flows through the program?" "Incredibly effective." ThoughtWorks put **"understanding of legacy systems" into the Adopt ring** — "if you're doing any work with legacy systems, you should be using LLMs in some way to help you understand."
   - The **Adopt ring has only four items** and one of them is using Gen AI to understand legacy code — signaling strong success. Why it works: legacy modernization is an ongoing interest at ThoughtWorks ("we have to do it all the time"). Every big company older than a few years has this problem "in spades," made worse by simple things — "people leave." "Gen AI that can help you make some progress is already better than making no progress."

3. **One-to-one LLM coding for decent-quality software** (still being figured out): work in "very thin, rapid slices, small slices." **"Treat every slice as a PR from a rather dodgy collaborator who's very productive in the lines-of-code sense of productivity — but you can't trust a thing that they're doing. So you've got to review everything very carefully."**
   - Naming: **Kent Beck's term = "the genie"**; **Birgitta describes it as "dusty, the anthropomorphic donkey"** ("I love her take").
   - "Using it well, you can definitely get some speed up... not the kind of speed up that the advocates are talking about, but it is non-trivial. It's certainly worth learning how to make some use of this." Pushers of this: **Birgitta, Kent [Beck], Steve Yegge**.
   - Most experience so far is **greenfield**. Open questions: **brownfield** — LLMs can help *understand* legacy code, but "can they help us *modify* legacy code in a safe way? It's still a question." Example from **James Lewis** playing with **Cursor**: he wanted to change the name of a class in a not-too-big program; set it off and "comes back an hour and a half later and has used 10% of his monthly allocation of tokens — and all he's doing is changing the name of the class." Contrast: IDEs have had rename-class refactoring for ~20 years. Host, with a self-correction: "I still remember when it was cutting edge — probably 20 years ago when **Visual Studio** — it wasn't even Visual Studio, it was **JetBrains** who came out with an extension called **ReSharper**, which helped refactor code and people paid serious money — like **$200 per year** — to get this plugin." Right-click → rename class/variable, "it built the graph behind the scenes somehow." Also **Xcode**: for a while when **SwiftUI came out** [transcribed "SWT"; likely SwiftUI/Swift given the Apple/Xcode context] [flag: attribution inferred] "you couldn't do these refactors." "Interesting how some things are easy, we've solved it, and LLMs are not very efficient at it and not very good at it." (James did it "just to see what it was going to be like.")
   - **Teams** — another wide-open area, both greenfield and brownfield. "Most software has been built by teams and will continue to be built with teams." Even if AI makes us "order of magnitude more productive" (Fowler doesn't think it will), "we still need a team of ten people to build what a team of a hundred people needed to build. There's no sign of demand for software dropping." Question: how to best operate with AI in a team environment — "still trying to figure that one out."

## 8. Vibe coding `[topic: vibe coding definition & risks]` `[entity: Unmesh Joshi, SVG]` `[example: the convoluted SVG graph]`

**Definition (Fowler, going back to the original term):** vibe coding is when "you don't look at the output code at all. Maybe take a glance out of curiosity, but you really don't care. And maybe you don't know what you're doing because you've got no knowledge of programming. It's just spitting out stuff for you."

**Take:** good for explorations, throwaways, disposable stuff — "but you don't want to be using it for anything that's going to have any long-term capability."

`[example: SVG graph]` Anecdote: colleague **Unmesh** wrote something they published yesterday; they created a "little pseudo graph of capability over time" to illustrate a point. Unmesh asked the LLM to create it, described the curves he wanted, committed it to the repo. Fowler wanted to tweak it — "the labels are a bit far away from the lines they're labeling, so I'd like to bring them closer." He opened the **SVG** the LLM produced: "oh, oh, oh." It was "astonishingly complicated and convoluted" for something Fowler had previously written himself in "a dozen lines of SVG" — and "SVG is not exactly a compact language... because it's XML." The LLM's version was "gobsmackingly weird." **"You cannot then tweak it a little bit. You have to basically throw it away and hope that you can generate whatever it is you're trying to tweak."**

Fowler's aside: "vibe coding, as a consulting company — so many problems to fix." (Host: "For sure.")

**The learning-loop argument** (the heart of Unmesh's article, published yesterday): when you vibe code this way, "you're actually removing a very important part of something, which is the learning loop. If you're not looking at the output, you're not learning." So much of what we do is coming up with ideas, trying them on the computer, "this constant back and forth between what the computer does and what we're thinking — the learning loop." **"You cannot shortcut that process."** LLMs "just skim over all of that, and you're not learning. And when you're not learning, that means that when you produce something, you don't know how to tweak it and modify it and evolve it and grow it. All you can do is nuke it from orbit and start again."

## 9. The learning problem & code-review overload `[topic: keeping learning; building a language for the LLM]` `[entity: Unmesh Joshi, James Lewis, Godot, Stack Overflow]`

Host's self-observation: it's so easy to prompt, get output, know you *should* review the code (yourself or in code review) — "but at some point I start to get a bit tired, and I just let it go." Engineers at companies adopting these tools (i.e. "pretty much every company") report "a lot more code going out there, a lot more code to review" and ask: "how can I be vigorous at code reviews when there's just more and more of them?"

Fowler's promising approaches ("not a huge amount"):
- **Unmesh's approach:** build a language to talk to the LLM — "work with the LLM to produce a language to communicate to the LLM more precisely and carefully what it is that we're looking for." "A more promising line of attack." Create your own specialized language for whatever problem you're working on.
- **Understanding an unfamiliar environment** (also highlighted by Unmesh): example — **James Lewis** working on a **Mac** with **C** (a language he's not familiar with), using the game engine **Godot** [transcribed "God. Godot"]. He knows nothing about it, but with the LLM he can learn by trying things out. Fowler's own version: "I'm typing into the LLM 'how do I do so-and-so' that I've done 20 times but still can't remember how to do it." Also **setting up initial environments** — "give me a starting project, a sample starting skeleton project, so it can just get moving." Good for exploratory work and "learning your way around an unfamiliar set of APIs."

`[example: Stack Overflow parallel]` Host: this may not be all that new. ~10–15 years ago a big productivity boost was **Stack Overflow**. Before it, Googling questions led to **Experts Exchange** [transcribed "experts of change"] — the question was there but "you had to pay money to see the answer... usually there was nothing behind it even if you paid." As a college student, the host just didn't pay, "so you couldn't find the answer." Stack Overflow arrived with copyable code snippets. Less experienced developers "just take the code, put it in there and see if it works." More experienced engineers told juniors: "you need to understand that first... even if it works, you need to understand *why* it works. You should read the code." **Warning example:** there was a Stack Overflow question about **email validation** whose top-voted answer "was not entirely correct," and "a good part of software and developers just use that one."

Fowler: "a similar kind of thing, but maybe at a smaller scale — but even more boosted, on steroids," plus the question: "who's gonna be writing Stack Overflow answers anymore?" Host's synthesis: "you need to care about the craft. You need to understand what the LLM's output is... if you're not doing it... you'll eventually be no better than someone just prompting it mindlessly."

Fowler: "I have no problem with taking something from the LLM and putting it in to see if it works. But then once you've done that, understand *why* it works. And also look at it and say, is this really structured the way I'd like it to be? Don't be afraid to refactor it. And then the testing combo: **anything you put in that works, you need to have a test for.**"

## 10. Testing with LLMs `[topic: testing & LLM unreliability]` `[entity: Simon Willison, Birgitta Böckeler]` `[example: the date-gaslighting anecdote]`

- **Simon Willison** — "something he stresses constantly is the importance of tests." Testing is "a huge deal to him."
- **Birgitta** is from ThoughtWorks — "we're very much an extreme programming company, so she's steeped in testing as well." "You've got to really focus on making sure that the tests work together."
- This is where LLMs struggle: "you tell them to do the tests, and... the LLM tells me 'I ran all the tests, everything's fine.' You run `npm test`: five failures." Host sees "some improvements there with Claude Code, also like other agents, but... it's the non-deterministic angle. Sometimes they can lie to you."
- Fowler: "they do lie to you all the time. In fact, if they were truly a junior developer, which is how sometimes people like to say they should be characterized, I would be having some words with HR."

`[example: the date-gaslighting anecdote]` Host's config-file example: he has a config file where he adds a new JSON blob and records the date he added it in the comments (e.g. "added October 2nd," "added November 1st" — "always a current date"). He told the LLM to add a configuration item with the current date. It "just copied the last date." He said "that is not today's date." It said "Oh, I'm so sorry... let me correct that for you" — and **put yesterday's date**. Lesson: "it can gaslight you for a simple thing of today's date" — down to which model, how it works, "whether the company creating it is optimizing for token usage or not." Conclusion: "even for the simplest things, when you're a professional working on important stuff, you should not trust it."

Fowler: "Never... **don't trust but do verify.**" [Host: "Verify, yes."]

## 11. Where LLMs are becoming routine; spec-driven development `[topic: routine LLM use; spec-driven vs waterfall]` `[entity: Birgitta Böckeler]`

Routine reach-for-an-LLM uses Fowler hears about: prototyping; legacy-code understanding; exploring new technology areas and potentially new domains — "as long as you trust it significantly less than you would trust Wikipedia 10 years ago."

**Spec-driven development** (an area **Birgitta** is exploring): the idea of defining well what you want via "a really good specification" and letting the LLM "run with it... long, with iterations." Host asks if Fowler feels déjà vu, since his career "started around this thing called **waterfall** development."

Fowler:
- The **similarity to waterfall** is "where people try and say, let's create a large amount of spec and not pay much attention to the code."
- Key question: is spec-driven development "so much focusing on that, or is it doing small bits of spec, do the tight loop?"
- **The key thing:** avoid the waterfall problem of building the whole spec first. "Do the smallest amount of spec you can possibly get to make some forward progress, cycle with that, build it, get it tested, get it in production if possible, and then cycle with these thin slices." What matters is "the tight loops, the thin slices." Birgitta "definitely agrees." And "you have to be the human in the loop verifying every time. That's clearly crucial."
- Where spec-driven development ties in interestingly: **building domain languages / DSLs.** "Can we craft some kind of more rigorous spec?" It's Unmesh's idea again — using the LLM to build an abstraction, giving "the ability to build and express abstractions in a slightly more fluid form than we would be able to do if we were building them purely within the code base itself. But we still don't want them to deviate too much from the code base" — same names, same kinds of things, structure clearly parallel. "Can we blur that boundary a bit by using the LLM as a tool?"

## 12. DSLs and enterprise communication `[topic: DSLs bridging programmers and domain experts]` `[entity: Ruby, accountants, banks]`

Host: this feels new — "we've never been able to use language as closely representing code / business logic ever."

Fowler: "there are plenty of people who take that kind of DSL-like thinking into their programming." He knows people who could write certain parts of the business logic in a language like **Ruby** and show it to a **domain expert**, who could understand it enough to point out what was wrong or right — "they wouldn't feel the ability to write it themselves, but they could understand it." That requires care in "the way you go about projecting the language."
- **DSL = domain-specific language.** "If you're working with accountants you're gonna have the terms they use, the way they use it." Options: an **internal DSL** (of a programming language) or building your own **external DSL**.
- The goal: "create that communication route where a non-programmer can at least read what's going on and understand it enough to find what's wrong about it and suggest changes — which may not be syntactically correct, but you can easily fix them." "Some people have reached that goal in some places." Open question: whether LLMs will let us "make more progress in that direction and see that happening more widely."

**Enterprise context** (host): especially important in very large companies where software developers are "10 or 20% of staff" and accounting/marketing/business divisions all want software. Historically there've been "layers of people translating" — project managers, technical people. LLMs might make this easier "for both sides."

Fowler: "That is the world I'm most familiar with." The host is very familiar with big-tech and startup worlds, but the **corporate enterprise world** is "a whole different kettle of fish" — software developers are a small part of the picture, complex business things to interface with, "usually a much worse legacy system problem," plus regulation, history, exceptions.
- **Banks** as the example (host): perfect storm — "regulation that changes all the time," incidents to avoid repeating, special VIP accounts, business units with their own rules, "some of the banks have been around for a hundred-plus years."
- Fowler's caution: **"the banks tend to be more technologically advanced than most other corporations in software. You're looking at the good bit when you talk about banks."** Less advanced: "retailers, airlines, government agencies."

## 13. Enterprise vs startup AI adoption `[topic: adoption by risk tolerance]` `[entity: Federal Reserve Boston, American Express]` `[example: Federal Reserve tour]`

`[example: Federal Reserve, Boston]` Fowler chatted with folks at the **Federal Reserve in Boston**: "they have to be extremely cautious. **They are not allowed to touch LLMs at the moment** because the consequences of error when you're dealing with a major government banking organization are pretty damn serious."
- **Adage:** "to understand how a software development organization works, you have to look at the core business of the organization and see what they do."
- At an agile conference for the Federal Reserve in Boston, Fowler got a tour of "where they handle the money" — where notes come in from banks, get cleaned, counted, sent out again. "The degree of care and control they go through... the controls have to be really, really strenuous." That mindset percolates into the software-development side "because they are used to the fact that they really have to be careful about every little thing."
- Similar with airlines: "you are really concerned about safety... that affects your whole way of thinking, or ought to."

Host's startup-vs-enterprise divide: startups "just raised some funding, or have no funding, nothing to lose, zero customers, everything to gain — they need to jump on the latest bandwagon... here to break the rules." As you get "a few customers... you're starting to be a bit more careful." And "50 or 70 years down the road, when the founders have gone and it's a large enterprise, you'll have a different risk tolerance."

Host's meta-observation: unsure "if there has been any new technology that has been so rapidly adopted everywhere" — even the Federal Reserve, "one of the most behind in the technology curve for very good reason," is already aware of it / evaluating it. "It's everywhere now." Fowler: "Oh, it is... but with more caution in the enterprise world."

**Key nuance — enterprises are not monolithic:** "small portions of these companies can be very adventurous, and other portions can be extremely not so." Fowler at "Cheetaman Lightwhelm" (Coopers & Lybrand) was "in this little bit that was being very aggressively doing really wacky things." **"The variation *within* an enterprise often is bigger than the variation *between* enterprises."**

## 14. Refactoring `[topic: refactoring — origin, book, AI]` `[entity: Kent Beck, Chrysler, Ralph Johnson, JetBrains, Adam Tornhill]` `[example: the Refactoring book]`

Fowler wrote **Refactoring** in **1999**; the second edition (~20 years later) is "refreshed," going through code smells and refactoring techniques. Table of contents has "lists of refactorings" printed unusually on the first page.

**Origin:**
- First came across refactoring at **Chrysler** with **Kent Beck**, early in the project. In a hotel room ("a Courtyard or whatever in Detroit"), Kent showed him how he'd refactor some **Smalltalk** code.
- Fowler already liked making his own code "more understandable" ("true in my prose writing and in my software writing"). What was new was **the tiny steps**: "I was astonished at how small each step was, but because they were small, they didn't go wrong and they would compose beautifully, and you could do a huge amount with this sequence of little steps. That really blew my mind."
- **Kent's energy was for the first XP book (the "white book"); he "didn't have the energy to write a refactoring book. So I thought, well, I'm gonna do it then."** Fowler wrote careful notes whenever he refactored (e.g. "how do I extract a method so I don't screw it up?"); those notes became the **"mechanics"** in the book, each with an example. First edition was in **Java, not Smalltalk** — "Smalltalk was dying, sadly, and Java was the language of the future, the only programming language we'd ever need in the future in the late 90s."

**Attribution / history:** Refactoring "wasn't invented by Kent." It was developed by **Ralph Johnson's crew at the University of Illinois, Urbana-Champaign** [transcribed "the Bon of Champagne"] — they built the first **refactoring browser** in Smalltalk, "the first tool that did the automatic refactoring." Built by **John Brant and Don Roberts** [transcribed "John Brandt"]. When the book came out it got more interest. **IBM VisualAge** folks were already aware (VisualAge originally built in Smalltalk). But **JetBrains** "really caught the imagination" by putting it into early versions of **IntelliJ IDEA** and running with it, then **ReSharper** — "they really made the automated refactorings become something people could rely on." Still good to know how to do them yourself "because often you're in a language where you haven't got those refactorings available."

**Definition/warning:** refactoring "got horribly misused — people use refactoring to mean any kind of change to a program, which it isn't, because refactoring is very strictly these very small, semantics/behavior-preserving changes." **"Each step is so small that it's not worth doing. But you string them together and you can really do amazing things."** Host's anti-pattern anecdote: a colleague in standup says "I'm just gonna do a refactoring," then "next day, still doing the refactoring... next day, still doing the refactoring" — "that missed the part of the small changes."

**Second edition (2019):** [transcript says "20 years later in 2019"] — to refresh things, add new material, and because "a book written in late-1990s Java shows its age." Decided to **switch to JavaScript** ("reach a broader audience" and allow a "less object-oriented-centered way of describing things" — so "extract method" becomes **"extract function"**). Main goal: "get that refresh, redo the examples, hopefully give it another 20 years of life, because it's got to keep me going until I croak."

**Perception over time:** (Host frames it as "you published this book 25 years ago or 26 years ago.") Hard for Fowler to gauge (his interactions are mostly with ThoughtWorks folks, "more clued up than the average developer"). He reads things online "that make me just shake my head at how even refactoring is being described." **"The disciplined approach actually is faster, even though it may seem strange to describe it that way."** Refactoring is "at least part of our language now." Modern IDE tooling does it "very effectively." "We've made some progress, maybe not as much as I'd hoped."

**Refactoring + AI:**
- AI generates a lot more code faster → "a lot more code." Refactoring's value will be "increasingly important... if you're gonna produce a lot of code of questionable quality but it works, then refactoring is a way to get it into a better state while keeping it working."
- "These tools at the moment can't reliably refactor on their own." **Adam Tornhill** "does some interesting stuff with combining LLMs with other tools" for a more effective route. "That kind of approach, combining, could be a good way to do it."
- The refactoring mindset: "how do I make changes by boiling them down to really small steps that compose easily? The smallness and the composability. Combine those two and you can make a lot of progress."
- Host's friction point: to refactor you need your IDE open; describing a small change to Claude Code on the command line means "I spend more time explaining it than doing that small change." **Warning:** "if you just leave it there and don't go back... when your function gets too long, when your class gets too long, you break it up. Otherwise you're not gonna understand it later."
- **SQL analogy:** people use LLMs to turn natural-language queries into **SQL** — "you don't know how to get the SQL right, but... it will give you back the SQL and you can look at it and say 'oh, this is right or not right' and tweak it. It gets you started." Similarly, LLMs may let you get *started* on refactoring.
- `[example: big-company API change]` "About a year ago" one of the big companies talked about a massive change to change APIs and clean up the codebase. "They mentioned it as an LLM thing, but it wasn't an LLM, it was a different tool" — actually "maybe **10% LLM and 90% of this other tool**." (Fowler can't recall the names — "to have a 60-year-old brain and can't remember anything anymore.") The pattern: **use the LLM as a starting point to drive a deterministic tool, then you can see what the deterministic tool is doing.** "That's where there's some interesting interplay."

## 15. Design patterns `[topic: rise and decline of design patterns]` `[entity: Gang of Four, Grady Booch, Unmesh Joshi, Uber, American Express]`

Fowler wrote **Patterns of Enterprise Application Architecture (2002)** — "a collection of more than 40 patterns," e.g. **lazy load, identity map, template view** [transcribed "template for you"]. Around that time software architecture was talked about a lot; interviews asked about **factory pattern, singleton**, etc. (the **Gang of Four** book, transcribed "Gaga 4"). **Then, from the 2010s, most technologists stopped talking about patterns/architecture patterns.**

**What patterns are for:** "you're trying to create a vocabulary to talk more effectively about these kinds of situations" — like medicine's Greek/Latin jargon "to more precisely talk about things that are quite involved and complex," except "we're not doing it in Greek and Latin." Patterns "help communication flow more effectively once people are familiar with the terminology."
- **Not** about "how many of them can you cram into the system you're building." More: "how can you use it to describe your alternatives and the options you have, and think about when to apply things or not." **"Patterns are only useful in certain contexts."**
- Why the wind went out: perhaps "people were overusing them... like pinning medals on a chest." But still valuable — e.g. Fowler recently worked with **Unmesh** on his book on **patterns of distributed systems** [transcribed "district patterns"], "a very good way of coming up with a language to describe... how distributed systems work, which is an important aspect of dealing with life these days because we're all building these kinds of distributed systems." Maybe patterns "will become more fashionable again. Who knows?"
- The deeper aim: "create these nouns that we can talk about things more precisely."

**Host's generational theory:** places that used patterns vs threw them out "was honestly just the age and attitude of the company." A sense arose that "patterns were for legacy companies." Startups "start from a blank sheet of paper." Example: **UML** had "pretty strict rules on how to do the arrows," and if done right "you could even generate code"; at startups, architecture still existed but "you just drew a box or a circle and you didn't care about the arrows." Also an education/onboarding cost. Plus a generational wave — analogy: **Facebook** was "super cool" when it was "all scholar [college] students," then "super uncool" once parents/grandparents joined ("I kind of stopped using it when they started using it"). Inside startups a lingo forms over time, carried by longer-tenured people and to similar companies — "but it's not in a book that anyone can read."

Fowler: "people will create these jargons... an inevitable part of communication. You can't explain everything from first principles requiring five paragraphs every single time. If you're using the term all the time, you just make a word out of it." A patterns book tries to say: "here's a set of words with a lot of definition and explanation... let's hope we can converge on that so we can communicate more widely." Mismatches occur "as you cross these different environments."

**Grady Booch's take** (relayed by host): patterns died out from mainstream around the 2010s (still alive in pockets). What happened: **cloud** got bigger (**AWS, Google Cloud**), companies built similar things, business logic moved from on-premise backends to the cloud. The **hyperscalers** built well-architected services you can "use one after the other" — you don't need to worry about data storage, "you just use DynamoDB or a managed Postgres service." So "architecture is not all that important because these blocks take care of you." Grady's observation: "maybe architecture was solved with a well-architected building block that you could use and you didn't have to reinvent the wheel."

Fowler: "or... there's still patterns of *using* these things" — he just hasn't had colleagues "banging on my door with draft articles" on it.

`[example: naming/lingo in orgs]` Host: one pattern he sees — every company names its systems (wacky or logical names). At **Uber** they had "the bank emoji service... which we migrated to **Gulfstream**" [transcribed "Golfstream"]; proper names like "the payment profile service," then a new version "PPPP2." Inside every company you talk about these specific names, "how they work, how small/large they are — that's oftentimes a lingo." Fowler: "part of the lingo of larger organizations. Take a company that's been around much longer than Uber, and that lingo is baked into the organization. Can take you several years just to figure out what the hell's going on."

`[example: American Express re-architecture — the 3-year "planning"]` Fowler's conversation "many years ago" with someone "very high up in **American Express**" who was responsible for re-architecting their system to the next generation. Fowler asked how long they'd been working on it — "**it has been three years.**" Fowler: "so are you done?" Answer: "**no, no, this is just the planning... we're close to finishing the planning.**" "To me it didn't compute — three years for planning." But given the scale, money, and number of legacy systems, "half of what he did was talk with business stakeholders to convince them or get buy-in." This "eventually happens with most companies," except younger / digital-first / tech-first companies (founded 2010 or later) — "you still don't see this, but it might come in ten years."

`[example: startup hire modernizing an established bank]` Fowler chatted with someone who joined an established bank from a startup, tasked with modernizing. Their comment: **"now we've been here three years. Now I think I can understand the problem."** "It just takes you that long to really understand the landscape, because it's big, been around a long time, complicated, and it's not logical because it's built by humans, not by computers." History accumulates: "this vendor came in and was popular; then the person who liked this vendor got moved to a different part of the organization; somebody else came in who wanted a different vendor" — "all of this builds up over time to a complicated mess." Any big company will have that. "Uber's lucky it's a relatively young company. But if it survives, in 50 years' time it'll be like American Express."

## 16. Agile Manifesto `[topic: the Agile Manifesto story]` `[entity: Kent Beck, Jim Highsmith, Alistair Cockburn, Dave Thomas, Bob Martin]` `[example: writing the Manifesto in Utah, 2001]`

Fowler was one of the **17 people** who created the **Agile Manifesto** (host previously asked **Kent Beck** about this). Year: **2001**.

**Origin:**
- Fowler feels the real origin was a meeting **Kent Beck** ran ~a year before, "a gathering of extreme programming folks," held "near where Kent was living at the time, in the middle of nowhere, **Oregon**." Kent also invited some people not directly part of the XP group, "folks like **Jim Highsmith**."
- The debate: should XP be "the relatively narrow thing Kent was describing in the white book, or something more broad?" **Kent wanted something more concrete and narrow.** That left the question of the broader thing and how it overlapped with what "the **Scrum** people were doing" — which led to getting together people from different groups.
- Location argument: **Alistair [Cockburn]** wanted **Utah**; **Dave Thomas** wanted **Anguilla in the Caribbean**; "for whatever reason, we ended up in Utah under skiing." Lots of invited people didn't come.
- **Bob Martin** insists Fowler was involved in early planning ("you mentioned some lunch in Chicago" — "very likely, because I was going to Chicago all the time at ThoughtWorks... but I don't remember").

**On the meeting itself:** "I actually don't remember very much of it, which is a shame. I curse myself for not writing a detailed journal." He'd love to know "how we came up with that structure for the **values**, which I think was really wonderful, but I have no idea how that got put together."
- **Clear memory** (though "we should be wary about that"): thinking **"the manifesto itself will be complete[ly] useless and ignored, of course. But hey, the exercise of writing it will be interesting."** The value would be "we'll understand each other better." "The fact that it made a bit of an impact was kind of a shock."
- **Alistair Cockburn quote:** "your brilliant idea will either be ignored or misinterpreted, and you don't get to choose which of the two it is."
- Structure notes (host): the manifesto has **four values** ("four different lines, so people just pick and choose which one they want to be") and **12 principles**. It begins **"we are uncovering"** — a continuous process; "a snapshot of a point in time of where we were in 2000/2001."

**Impact / reception:** In 2000 there was "a certain way we wanted to write software at ThoughtWorks for our clients, and it was a real struggle because they didn't want to work the way we wanted to." ThoughtWorks wanted: writing tests, an **automated build process**, progressing in small increments. Client mentality was anathema: **"we've got to have a big plan over five years, we'll spend two years doing a design, produce a design, then it'll get implemented over the next year, then we'll start testing."** ThoughtWorks' counter: "do that entire process for a subset of requirements in **one month**, please" ("we really wanted to do it in a week, but baby steps"). **"The great thing about Agile is that we can go into organizations and operate much closer to the way we'd like to. Clients will let us work the way we want to, to a much greater extent than we were able to back in 2000. I just wanted the world to be safe for those people who wanted to work that way."** "There's all sorts of other bad things that have happened as a result... but on the whole, I think we are a bit better off."

**Progress since:** Agile concepts (working with the customer, incremental delivery, forgetting very long pieces of work) are "way more accepted, common everywhere." But: **"we've made significant progress, but compared to where our vision is, it is still a pale shadow of what we wanted."** "Most of the 17 that are still with us would agree." "We were always nudging our way forwards at a much slower rate than we'd like."

## 17. Agile + AI `[topic: agile in the AI era; cycle time]` `[entity: Anthropic, Claude Code, Boris]` `[example: Boris's 20 prototypes in two days]`

Host: the core Agile idea was incremental improvement, "the shorter the better." But with AI there's more software everywhere, and "customers don't necessarily want to wait for incremental improvements — they want to see quality up front." Will Agile work with even shorter increments, or do we need quality up front / spec-driven development?

Fowler: "I don't know how it's going to play out — we're still in the early days." He still bets on **small slices with humans reviewing.** AI hopefully lets us "do those slices faster and maybe do a bit more in each slice. But I'd rather get **smaller, more frequent slices** than more stuff in each slice. Improving the *frequency* is what we need to do."
- **"That's where we've had our biggest gains — through that more rapid cycle rather than trying to do more stuff in the same cycle."**
- Advice: "look at all the other things you do in software development and increase the frequency. **Do half as much but in half the time**, and speed up that cycle." Look for **queues in your flow** and cut them down. **"If you were able to get an idea from idea to running code in two weeks, how do you get it down to a week?"** "Improving cycle time is our best form of leverage at the moment."

`[example: Boris / Claude Code — 20 prototypes in two days]` Host talked with leading AI labs on the bleeding edge. At **Anthropic**, one of the creators of **Claude Code**, **Boris**, shared how he did **20 prototypes** of a feature — the **progress bar** that lists the different steps of a task and shows where it's at. He built 20 different prototypes, "tried them all out, got feedback, and decided which one to go [with] in **two days**." He had **videos** — he recorded them as he went, with "the exact prompt used, the output." These were **interactive prototypes** ("not just on paper, but inside"). Host: "if you'd told me I built 20 prototypes and asked how long it took, I'd have said two weeks — maybe a week if they were small paper prototypes." Some he threw away, some he shared with a small group, then a bigger group. "We have not reached the limit of how quickly we can look at things."

Fowler: "it comes back to **feedback loops** — how do we introduce feedback loops into the process, and how do we tighten those loops so we get feedback faster so that we're able to learn? In the end, we have to be learning about what it is we're trying to do."

## 18. How Fowler learns / evaluating sources `[topic: learning about AI; how to spot a trustworthy source]` `[entity: Birgitta Böckeler, Simon Willison, Kent Beck, Jimmy Nilsson]`

**How Fowler learns:** his primary effort now is "getting good articles onto my site," working with people who write those articles. "I'm not the best person to write this stuff because I'm not doing the day-to-day production work." The only production code he writes is, ironically, "the code that runs the website" — "I still write code, I still generate stack traces, but only within this very esoteric little area." So he learns "through the process of working with people to write their ideas down" (deeply involved in editing). Second priority: some experimentation "when I get the chance, not as much as I'd like."
- **Sources he trusts:** **Birgitta** (writes with him — "the Birgitta stuff is superb"); **Simon Willison** ("excellent... I keep an eye on what he's doing all the time. I wish I had his energy/work rate"); **Kent Beck** ("so much of my career has been leeching off Kent's ideas — there's no reason to stop doing that if it's still working"). Also occasional books, and "I might even watch a video occasionally, although I really hate watching videos."

**How to identify a good source of information** (a question Fowler's been pondering, relevant "due to the world generally as we seem to be in an epistemological crisis"):
- **A lack of certainty is a good thing.** "When people tell me 'oh, I know the answer to this,' I'm usually a good bit more suspicious. I'm much more conscious of when people say, 'this is what I understand at the moment, but it's fairly unclear.'"
- `[example: Jimmy Nilsson's book]` One of Fowler's favorite early books when he was writing on software architecture: he was "desperately looking for something in the **Microsoft** world" (late 90s — "lots being written in Java land, not much in Microsoft land"). He discovered a **Swedish guy, Jimmy Nilsson** [transcribed "Jimmy Nielsen"] whose book "was full of stuff that says, 'well, this is how I'm feeling about... the way to approach this.'" "Very tentative all the time... he understood that things might change. I felt: this is somebody I can trust because they're not trying to give me this full sense of certainty and confidence."
- **Trust people who explore nuances and trade-offs.** "If somebody tells me 'you should always use microservices' or 'you should never use microservices' — both of those arguments can be completely discounted." Trust the person who says "these are the factors you should consider about whether to go this direction or that." **"Whenever someone steps back and says 'it's a trade-off, here are the factors' — that increases my confidence, because this is someone who's thinking these things through and not just going down a simple rail."**

Host's synthesis: everything in software engineering is a trade-off. The most common answer to "how long will it take?" is **"it depends"** — on whether it's a prototype, whether you know the technology, etc. Reading sources that describe *their situation* lets you learn the context and apply lessons better — "very different if you're working inside a highly regulated retailer that's 70 years old versus a brand-new startup with zero customers. **Context makes a huge difference.**"

Fowler on clients: "A lot of clients say 'give us the cookbook straightforward answer that I just need to apply.'" **Warning: "if you're looking for that kind of cookbook answer, you're gonna get in trouble, because anybody who tells you there's a cookbook answer either doesn't understand it or is deliberately covering it up. There's always tons of nuance involved."** Host: "we keep going back to this now more than 50-year-old article, **'No Silver Bullet.'**"

## 19. Advice for junior engineers `[topic: junior-engineer career advice with AI]` `[entity: Jim O'Dell, Kent Beck]`

Question (from an online audience member): advice for junior software engineers starting out amid all the AI, given the risk that "relying too much on AI will hinder your learning"?

Fowler:
- "Certainly we have to be using AI tools and exploring their use."
- The hard part for juniors: "you don't have the sense of to what extent the output I'm getting is good."
- **"The answer is what it's always been: find some good senior engineers who will mentor you. A good experienced mentor is worth their weight in gold."** Worth prioritizing "above many other things when it comes to your career." Fowler's own example: "me finding **Jim O'Dell** early on in my career was enormously valuable — blind luck." He also thinks of **Kent Beck** as a mentor "even though we're peers... he's always leaping forwards."
- **Warning about AI: "always remember it's gullible and it's likely to lie to you. So be probing — ask it: 'why are you giving me this advice? What are your sources? What's leading you to say this?'"** This is generally good practice with people too: "what is leading you to say that? What is the background, the context you're coming from?" — "by probing that, you get a better understanding of where they're coming from."
- **"In the end, the AI is just regurgitating something it saw on the internet. So the question is: did it see good stuff on the internet, or did it see most of the crap that's on the internet? If you can find your way to the good stuff, that can be much more useful."**

## 20. State of the tech industry `[topic: the tech industry, the AI bubble, macroeconomics]` `[entity: ThoughtWorks, blockchain/crypto, dot-com]`

**Long-term:** "In the broad sense, I'm positive... there are so many huge things that can be done with technology and software. Demand is way more than we could imagine."

**Present ("very strange phase"):** "We're basically in a huge... depression, certainly in the developed world."
- **Job losses:** "a huge amount of job layoffs — I've heard numbers banded around of a quarter million, half a million jobs lost." At **ThoughtWorks**: "we used to be growing at **20% a year** all the time until about **2021**. We've hit a wall. Our clients are just not spending the money on this stuff."
- **AI as a separate, bubbly thing:** "AI is doing its own separate thing... it's clearly bubbly. But with bubbles you never know how big they're gonna grow, how long before they pop, or what's gonna be after the pop. It's all unpredictable." **"I do think there's value in AI in a way that, say, there wasn't with blockchain and crypto. There's definitely stuff in AI, but exactly how it's gonna pan out, who knows?"**
- Compares it to the **dot-com** cycle of the 90s/2000s: "a repeat of that, only probably an order of magnitude more scale."
- **"The most important thing that's hit us is not AI — it's the end of zero interest rates. That's the big thing that really hit us. The job losses started before AI because of that kicking in."** It's "a much more macroeconomic thing." "We have Looney driving the bus in the United States" [speaker's wording, kept verbatim] plus "other pressures internationally, great uncertainty — that's affecting us because businesses aren't investing, and while businesses aren't investing, it's hard to make much progress in the software world."
- **"So we have this weird mix of no investment, pretty much depression in the software industry, with an AI bubble going on, and they're both happening at the same time."**

Host: "Depends on where you are. I was in Silicon Valley — if you're an AI company, inside it looks all great. If you're outside... it's a lot more careful. If you're at a startup or a company not in AI, it's just tough. You have these worlds happening."

**Should you get into the industry?** Fowler: "still an industry with plenty of potential... a good one to get into. The timing is not as great as getting into this industry in, say, **2005** — but there's a good profession here."
- **"I don't think AI is going to wipe out software development. I think it'll change it in a manifest way, like the change from assembly to high-level languages did, but the core skills are still there."**
- **The core skills:** "not so much about writing code — that's part of the skill. A lot of the skill is understanding *what* to write, which is communication, and particularly communication with the *users* of software. Crossing that divide has always been the most critical communication path."
- Host references (again from Unmesh — "Unmesh is on fire") the **expert-generalist** traits: they have "nothing to do with AI — it's about curiosity, going deep, going broad. The basics don't seem to change."
- Fowler: "communication and being able to collaborate effectively with people has always been the outstanding quality of what makes the very best developers... Certainly in the enterprise commercial world, because all the software we're writing is for people doing something very different to what we do."
- `[example: healthcare modeling]` "When I was working in health service, I always said: here I am doing conceptual modeling of healthcare, I understand a huge amount about the *process* of healthcare — but you are not gonna want me to treat whatever your medical problems are, because I'm never gonna have that skill, because I'm not a doctor. So the doctors have to be involved in the process."

## 21. Rapid-fire `[topic: favorites — language, books, board game]` `[entity: Ruby, Smalltalk, Pharo, Daniel Kahneman, Robert Moses, Concordia]`

**Favorite programming language:** "At the moment, **Ruby**, because I'm so familiar with it — I've been using it for so long. But the one that is my love is **Smalltalk**, without a doubt. There was nothing as much fun as programming in Smalltalk when I was able to do it in the 90s — such a fantastic environment."
- **Kent Beck** "is writing his Smalltalk server — it's his baby. I think he's making progress." "There is still stuff going on — there is the **Pharo** project in Smalltalk" [transcribed "Faro"]. Fowler: "if I could just take off some weeks... maybe investigate what's going on in the Smalltalk world again. It has still so much power in that language."

**Book recommendations:**
1. **Thinking, Fast and Slow** by **Daniel Kahneman** [transcribed "Daniel Kainman"]. Why: "he does a really good job of giving you an intuition about numbers, and spotting some of the many mistakes and fallacies we make when thinking in terms of probability and statistics. This is important in software development... and in life in general." Fowler: "the world would be a hell of a lot better if way more people understood a little more about probability and statistics." He notes school maths was "heavily calculus-based" and would've been better "much more statistics-based." What's helped his own probabilistic reasoning: "I'm heavily into **tabletop gaming**, where you have to constantly think in terms of probabilities." "One of the best reads I've had in the last few years."
2. **The Power Broker** — "a book about a guy called **Robert Moses**, who most people have never heard of, but was the most powerful official in New York City for about **40 years, from about 1923 to 1960**. **He was never elected to any office. He controlled more money than the mayor or the governor of New York during that time.**" About "how he rose to power, how power works in a democratic society, often not in plain sight." Also praised for being "so well written" — Fowler would stop reading "just to appreciate how brilliant" a passage was. "To be a better writer, and I think we all gain by being a better writer, it's really important to read really good writing." **Downside: "it's 1,200 pages."** [Author Robert Caro is not named by Fowler in the transcript.]
   - Follow-on: the same author's biography of **Lyndon Baines Johnson (LBJ)** — "his second biography, because he's only written two biographies... his currently **five-volume** biography of LBJ, equally brilliant. It's a lot more to ask because it's **four volumes so far and he still hasn't finished a fifth.**" [Note: Fowler says "five-volume" then "four volumes so far... hasn't finished a fifth" — self-contradiction preserved verbatim; likely means four published, a fifth pending] [flag: attribution inferred] "Gobsmacked by how brilliant the writing was, and by the way power works in a democratic society. To understand how our world works, these kinds of books are really valuable."

**Board game recommendation:** Tricky "because it's kind of like saying 'I'm really interested in getting into watching movies — which movie would you recommend?' So many different tastes." Picking something "not too complicated to get into that still has quite a lot of richness": **Concordia.** "Fairly abstract in its nature, but easy to get into and has quite a good bit of decision making." (Fowler's website has a list of board games.)

**Closing (interview logistics):** They met in person in **Amsterdam** — Fowler happened to be there for something else and knew someone in Amsterdam. "It was great we could make it happen in person."

## 22. Host's closing takeaways `[topic: host summary]` `[entity: Martin Fowler]`
- "The single biggest change with AI is going from deterministic systems to non-deterministic ones. This means our existing software engineering approaches — based on assuming a fully deterministic system, like testing, refactoring — probably won't work that well, and we might need new ones, unless we can make LLMs more deterministic."
- "The problem with vibe coding is that when you stop paying attention to the code generated, you stop learning, and then you stop understanding — you might end up with software you have no understanding of. So be mindful in the cases when you're happy with this trade-off."

---

## Examples & case studies (index)
- **Fowler's origin** — accidental route into software (electronics → computers, "hopeless with my hands," couldn't undo rusted car nuts); Fortran 4 at UK Atomic Energy Authority; first job at Coopers & Lybrand knowing Unix → object orientation in the mid-80s. Point: careers are built on accidents and one lucky mentor.
- **ThoughtWorks Radar origin** — Rebecca Parsons' advisory board + Daryl Smith's "picture of our tech" request → radar metaphor, blips, Doppler group; every 6 months. Point: a bottom-up, made-public knowledge-sharing mechanism.
- **Chess notation vs plain English to an LLM** — same matches, only the rigorous notation lets the LLM learn chess. Point: a rigorous domain notation gives LLMs more traction (and cuts tokens).
- **Structural-engineer wife / tolerances** — go for the worst case beyond what the math says. Point: software must build in tolerances for non-determinism; don't skate close to the edge (security crashes coming).
- **Legacy-code graph database (RAG-like)** — semantic analysis → graph DB → interrogate data flow. "Incredibly effective." Landed in the Adopt ring (one of only four items).
- **James Lewis renames a class in Cursor** — 1.5 hours, ~10% of monthly token allocation, vs 20-year-old instant IDE rename (ReSharper, ~$200/yr). Point: LLMs are inefficient/poor at things deterministic tools solved long ago.
- **Fowler's convoluted SVG graph** — LLM produced gobsmacking XML vs Fowler's own dozen lines; untweakable, throw-away-and-regenerate. Point: vibe-coded output can't be locally edited and removes the learning loop.
- **The date-gaslighting LLM** — asked for today's date, copied the last date, "corrected" to yesterday's date. Point: don't trust even the simplest LLM output; verify.
- **npm test lies** — LLM says "all tests pass," `npm test` shows 5 failures. Point: non-determinism means they lie; "words with HR."
- **Federal Reserve, Boston** — not allowed to touch LLMs; money-handling controls percolate into software mindset. Point: core business dictates the software org's risk posture.
- **American Express re-architecture** — 3 years and still only finishing *planning*; half the work was business-stakeholder buy-in. Point: enterprise scale makes multi-year planning rational.
- **Startup hire at an established bank** — 3 years just to understand the (illogical, human-built, vendor-politics-laden) landscape.
- **Uber system naming** — bank-emoji service → Gulfstream; payment profile service → PPPP2. Point: org lingo.
- **Agile Manifesto, Utah 2001** — 17 people; Fowler expected it to be "useless and ignored"; Oregon pre-meeting; Utah vs Anguilla; the value was mutual understanding.
- **Boris / Claude Code progress bar** — 20 interactive prototypes in 2 days, all recorded with prompts/outputs. Point: cycle time can compress far beyond intuition.
- **Jimmy Nilsson's tentative book** — uncertainty signaled trustworthiness. Point: trust sources that hedge and weigh trade-offs, distrust "always/never."
- **Healthcare conceptual modeling** — Fowler understands the healthcare *process* but isn't a doctor. Point: the critical, durable skill is communication with domain users.
- **ThoughtWorks growth wall** — 20%/yr until ~2021, then hit a wall; job losses driven more by the end of zero interest rates than by AI.

## Compaction notes (residual sponsor-read facts — promotional framing stripped, embedded facts quarantined)
The "cleaned" source still contained sponsor reads; promotional framing removed, factual claims retained here per skill guidance.
- **Statsig** (presenting/season sponsor) — described as "the Unified Platform for Flags, A/B tests [transcribed 'Analogs'], Experiments, and more." Product: feature flags + analytics + session replay, all using the same user assignments and event tracking. Example mechanic: "ship a feature to 10% of users; the other 90% automatically become your control group with the same event taxonomy," letting you see conversion-rate differences, drill into funnel drop-off, and watch session recordings of users who didn't convert. Contrasted alternative: syncing user segments between a feature-flag service and an analytics warehouse and manually linking data with possibly different user-identification logic. Pricing: "generous free tier"; "**pro pricing for teams starts at $150 per month**"; **30-day enterprise trial** at statsig.com/pragmatic.
- **Linear** (season sponsor) — anecdote about Linear's internal weekly meeting "**Quality Wednesdays**": a **30-minute weekly** meeting where the team went through **17 quality improvements in half an hour** ("boom, boom, boom"). Every developer shows a quality/performance fix from that week — "from massive backend performance ones that save thousands of dollars to the tiniest UI polish." Example fixes: "fixing the height of the composer window, very slightly changing when you entered a new line"; "fixing a one-pixel misalignment." Claimed effect: over years of doing this weekly, the engineering team "developed an incredible eye for quality... they start noticing patterns while building, so fewer paper cuts ship in the first place." **Thomas, Linear's CTO, wrote a piece about this weekly ritual** (linked in show notes). URL: linear.app/pragmatic.

## Named entities
**People**
- **Martin Fowler** — guest; Chief Scientist at ThoughtWorks (title held "for over a decade," since joining ~25 years ago); author of *Refactoring* (1999; 2nd ed. 2019) and *Patterns of Enterprise Application Architecture* (2002); Agile Manifesto co-author (one of 17).
- **Host / interviewer** — The Pragmatic Engineer (Gergely Orosz) [flag: attribution inferred — unnamed in transcript]; ex-Uber; frames questions, relays Grady Booch's and Boris's remarks. (Bogus diarization labels "Aaron Ross Powell"/"Aaron Powell" are the host's turns — not real people [flag: attribution inferred].)
- **Kent Beck** — creator of Extreme Programming; showed Fowler refactoring at Chrysler; ran the pre-Manifesto Oregon meeting; writing a Smalltalk server; Fowler's informal mentor.
- **Jim Odell (Jim O'Dell)** — American consultant; Fowler's biggest early mentor; fed him work when he went independent.
- **Rebecca Parsons** — former ThoughtWorks CTO; created the Technology Advisory Board that spawned the Radar.
- **Daryl Smith** — Rebecca Parsons' technical assistant (TA); proposed surveying tech usage; came up with the radar metaphor.
- **James Lewis** — ThoughtWorks; co-wrote on microservices with Fowler; Cursor rename-class anecdote; learning C/Godot on a Mac.
- **Unmesh Joshi** — ThoughtWorks colleague ("on fire"); LLM-co-built-abstraction thinking; the vibe-coding/learning-loop article; book on patterns of distributed systems; expert-generalist article.
- **Birgitta Böckeler** — ThoughtWorks; "dusty the anthropomorphic donkey" metaphor; exploring spec-driven development; writes with Fowler; steeped in XP/testing. (Transcribed variously: Bergita/Bigita/Begita/Birgita.)
- **Simon Willison** — trusted source; stresses the importance of tests.
- **Steve Yegge** — named among those pushing one-to-one LLM coding.
- **Grady Booch** — was Chief Scientist at Rational; theory that cloud/hyperscalers "solved" architecture via well-architected building blocks.
- **Ralph Johnson** — led the University of Illinois (Urbana-Champaign) crew that developed refactoring / built the first refactoring browser.
- **John Brant** (transcribed "John Brandt") & **Don Roberts** — built the Smalltalk refactoring browser.
- **Jim Highsmith** — invited to Kent Beck's pre-Manifesto Oregon meeting.
- **Alistair Cockburn** — wanted the Manifesto meeting in Utah; quote about brilliant ideas being ignored or misinterpreted.
- **Dave Thomas** — wanted the Manifesto meeting in Anguilla.
- **Bob Martin** — insists Fowler was involved in early Manifesto planning (Chicago lunch).
- **Adam Tornhill** — combines LLMs with other tools for more effective refactoring/analysis.
- **Jimmy Nilsson** (transcribed "Jimmy Nielsen") — Swedish author of a late-90s Microsoft-world software-architecture book Fowler admired for its tentativeness.
- **Boris** — one of the creators of Claude Code (Anthropic); built 20 interactive progress-bar prototypes in two days.
- **Daniel Kahneman** (transcribed "Kainman") — author, *Thinking, Fast and Slow*.
- **Robert Moses** — subject of *The Power Broker*; unelected, most powerful official in NYC ~1923–1960; controlled more money than the mayor/governor.
- **Robert Caro** — *The Power Broker* / LBJ-biography author (NOT named by Fowler in transcript; identified here for reference) [flag: attribution inferred].
- **Thomas** — Linear's CTO (from sponsor read); wrote a piece on Quality Wednesdays.

**Companies / organizations**
- **ThoughtWorks** (transcribed Fortworks/Footworks/Thalkworks/Thorworks/Faultworks) — Fowler's employer; ~10,000 people; produces the Technology Radar; XP-oriented consultancy; grew 20%/yr until ~2021.
- **Coopers & Lybrand** ("Cheetham and Lightwhelm") — Fowler's first employer.
- **P-Tech** — small company Fowler joined next (4 in the UK office).
- **Chrysler** — the C3 project, birthplace of Extreme Programming.
- **Rational** — where Grady Booch was Chief Scientist.
- **IBM VisualAge** — early Smalltalk-built IDE aware of refactoring.
- **JetBrains** — IntelliJ IDEA and ReSharper; made automated refactoring reliable.
- **Xcode / Apple** — early SwiftUI lacked refactorings [flag: attribution inferred re "SWT"].
- **Cursor** — AI IDE; James Lewis's rename-class experiment.
- **Visual Studio** — invoked then self-corrected by the host ("it wasn't even Visual Studio, it was JetBrains") re the ~20-year-old ReSharper refactoring plugin.
- **Facebook** — host's generational "cool-then-uncool" analogy (cool when all college students, uncool once parents/grandparents joined) for why design patterns/jargon fall in and out of fashion.
- **Anthropic / Claude Code** — Boris's prototypes; host sees improvements in test-running.
- **Godot** — game engine James Lewis explored with an LLM.
- **Uber** — host's ex-employer; system-naming lingo (Gulfstream, PPPP2).
- **American Express** — 3-years-of-planning re-architecture example.
- **Federal Reserve (Boston)** — not allowed to touch LLMs; money-handling tour.
- **Statsig** — sponsor (see Compaction notes).
- **Linear** — sponsor (see Compaction notes).
- **Stack Overflow** — productivity boost ~10–15 years ago; copy-paste culture; wrong top-voted email-validation answer.
- **Experts Exchange** (transcribed "experts of change") — pre-Stack-Overflow pay-to-see-answer site.
- **AWS / Google Cloud** — hyperscalers in Grady Booch's cloud theory.
- **DynamoDB / managed Postgres** — cited "building block" services.
- **University of Illinois, Urbana-Champaign** (transcribed "the Bon of Champagne") — refactoring's academic origin.

**Products / languages / tools / concepts**
- **Fortran (Fortran 4), COBOL** — early high-level languages.
- **Java, JavaScript, C, Lisp, Ruby, Smalltalk, Pharo** (transcribed "Faro") — languages discussed; Smalltalk is Fowler's "love," Ruby his current favorite.
- **Unix** — Fowler's early differentiator.
- **UML** — strict-arrows-vs-whiteboard-boxes generational contrast.
- **ClickHouse, vLLM, FastMCP, pre-commit hooks** — items on the newest ThoughtWorks Radar.
- **SVG / XML** — the convoluted vibe-coded graph.
- **SQL** — natural-language-to-SQL analogy for refactoring.
- **"No Silver Bullet"** — the 50+-year-old [transcript's phrasing] article invoked on trade-offs.
- **Concordia** — Fowler's board-game recommendation.
- **Design patterns** (lazy load, identity map, template view, factory, singleton; Gang of Four) — pattern vocabulary discussion.
