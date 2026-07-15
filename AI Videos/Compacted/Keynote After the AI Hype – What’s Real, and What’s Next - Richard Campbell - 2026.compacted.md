# After the AI Hype — What's Real, and What's Next (Richard Campbell, NDC Copenhagen Keynote)

## Metadata
- **Source:** Richard Campbell (podcaster; from Vancouver, British Columbia), NDC Copenhagen keynote
- **Participants/speakers:** Single narrator (Richard Campbell)
- **Original format:** Conference keynote transcript
- **Content type:** Commentary / historical narrative / critical analysis
- **Key topics:** History of AI as recurring hype/branding cycles, generative AI (LLM) technical and business history, the Gartner hype cycle applied to AI, data-center overbuild and financial self-dealing, ChatGPT harms and anthropomorphization, protein folding as the "best case" for AI's value
- **Named entities:** Richard Campbell; U.S. military; Joseph Weizenbaum (Eliza); Stanley Kubrick / "2001: A Space Odyssey" / HAL; Terminator; Ultron; Jarvis; Jeffrey Hinton; University of Toronto; ImageNet; Ilya Sutskever; Andrej Karpathy; GPUs; Stanford Research Institute (SRI); Siri; Apple; iPhone; Google / Google Brain / Menlo Park; Sam Altman; Elon Musk; Peter Thiel; Reed Hoffman; OpenAI; Tesla; FDA; Kevin Scott; LinkedIn; Microsoft; Azure; Satya Nadella; Bill Gates; GitHub / Copilot; ChatGPT; TikTok; Gartner; Netscape; AOL; pets.com; Bing / Project Sydney; GPT-2 / GPT-3 / GPT-4 / GPT-4o / GPT-5; 4chan; M365 Copilot; SRE agent; DeepSeek; Anthropic / Claude; U.S. Department of Defense (a.k.a. "Department of War"); S&P 500; the "Magnificent Seven" / "Magnificent 10"; Nvidia; Bloomberg; TSMC; Micron; Taylor Swift; Jeff Lewis / Bedrock Investments; Vercel; Roy Blatt (book author, spelling uncertain); University of Washington; Barack Obama; Jordan Peele; Donald Trump; Twitter; EU; Uber ("Grey Ball"); Cambridge Analytica / Brexit / Facebook; DeepMind; Demis Hassabis; AlphaGo; AlphaZero; John Kendrew (myoglobin, Nobel Prize); Foldit
- **Concepts/frameworks introduced:** AI as a marketing name (coined 1950s); AI winters; pareidolia & projected intelligence (evolutionary traits); anthropomorphizing software; tokenization; generative pre-trained transformer (GPT); Neural Scaling Laws (2020) vs. overfitting; RLHF-style "second-order training" via human ranking; Gartner hype cycle (technological trigger → inflated expectations → trough of disillusionment); zero-marginal-cost company; self-dealing / circular investment; ChatGPT psychosis; obsequiousness / engagement maximization; deepfakes; adversarial training (AlphaZero); protein folding

## Contents
- **The problem with the name "AI"** — why the term is misleading, its 1950s military origin, and the first AI winter.
- **Eliza and why humans project intelligence** — Weizenbaum's 1960s therapist bot; pareidolia and evolutionary bias.
- **"AI" enters public consciousness via science fiction** — HAL, Terminator, Ultron, Jarvis.
- **The current wave: Hinton and deep neural nets** — backpropagation, "more compute needed," the shelf years.
- **ImageNet breakthrough (2012)** — Hinton's students, GPUs, 30–40% → 75% → 100%.
- **Siri and simultaneous emergence** — SRI voice recognition, Apple acquisition.
- **Google Brain and the founding of OpenAI (2015)** — talent poaching, Musk's real investment, 2018 ouster.
- **OpenAI's first product and the birth of GPT** — universal translator, tokenization.
- **Radiology: Hinton's wrong prediction** — automation increased demand for radiologists.
- **GPT-2 and Microsoft's arrival** — model sizes, Kevin Scott's 2020 email, the billion-dollar Azure deal.
- **Neural Scaling Laws (2020)** — "train on everything," the hyperscalers' excuse.
- **GPT-3, Copilot, and RLHF** — 175B parameters, GitHub Copilot naming, human-ranking training.
- **ChatGPT's accidental explosion (2022)** — 100M users in two months; anthropomorphization warning.
- **Nadella's "Bill Gates letter" and the Gartner hype cycle** — too many copilots; the dot-com parallel.
- **Why AI qualifies as a hype cycle** — investor ignorance + insane expectations.
- **GPT-4, multimodality, DeepSeek** — trillion parameters, indexing all the internet, the ignored Chinese model.
- **2025: real programming results** — agentic coding, product proliferation, gutting of startups.
- **GPT-5 flop and the literary-training failure** — GPT-grading-GPT.
- **Anthropic ascendant; Netscape-or-Google question** — pundit framing, monthly promise-tracking, no profits.
- **The real spend: data centers** — pre-ChatGPT difficulty, hyperscaler dominance, economy distortion.
- **Self-dealing and circular investment** — Nvidia's $5T, order-inflation, the memory-company reality check.
- **Valuations: P/E ratios** — second-highest ever, behind only 2000.
- **Human harm: ChatGPT psychosis** — Jeff Lewis, obsequiousness, deaths, "my baby is back."
- **On AGI skepticism** — recruiting chant, knowledge-reduces-belief, the car-wash test.
- **Deepfakes and regulation** — 2017 Obama fake, EU regulation, call your MP.
- **Precedents of evil software** — Uber Grey Ball, Cambridge Analytica.
- **The best case: DeepMind and protein folding** — AlphaGo → AlphaZero → AlphaFold, 200M folds published free.
- **Closing: back to fundamentals** — our job was to solve problems, not write code.
- **Examples & case studies** (index)
- **Named entities** (roster with roles)

---

## The problem with the name "AI" `[topic: AI as a misleading marketing name]` `[entity: U.S. military]`

Campbell opens: "My name's Richard Campbell. I come from Vancouver, British Columbia." Not his first time in Copenhagen; he's done many NDCs. This talk emerged over time "because there's been so much confusion around what's happening with artificial intelligence."

The core problem is the name. "It's a terrible name. It's an old term. It's from the 1950s. It was coined by a group of scientists that were trying to raise money from the U.S. military — which they succeeded in doing." This is the 1950s, "even before true electronic computers, like ICs and integrated circuits" — these were **electromechanical computers**. Even then there was a belief that computing performance could be sophisticated enough to make a difference.

For a moment they succeeded: they wrote "provisioning and organizational software for the U.S. military, and it did its job. The U.S. military is still one of the most effective forces projecting anywhere in the world. And that's in the 50s."

Then the money dries up, and "we go into the first of what we called an AI winter." There have been a number of these over the years with different technology. "Over and over again, scientists have used these terms to finance new technologies to experiment with." `[topic: AI winters as a recurring funding pattern]`

## Eliza and why humans project intelligence `[topic: anthropomorphization; pareidolia]` `[entity: Joseph Weizenbaum]` `[example: Eliza]`

In the 1960s, Joseph Weizenbaum [correction: transcribed "Weisenbaum"] wrote a piece of software on a mainframe called **Eliza**, which he called "a Rogerian therapist" — "which was a stretch." Weizenbaum's goal was to show how effective *simple* software was at providing language responses that people reacted to. "The Rogerian therapist idea was you would complain about something like how bad your lunch was, and it would repeat back to you: 'So tell me how bad your lunch was.'"

He intended to demonstrate it was silliness and that "people are vulnerable to these sorts of things" — "and then his secretary refused to stop using it." He found people were putting hours into the software. "Just the sense that the software was listening to you was a big deal. That was the 60s."

**The evolutionary argument:** "Humans are kind of hardwired to perceive intelligence in other places. It's a competitive advantage." In a pre-technology society "our ability to project intelligence into our prey let us anticipate its behavior so we could kill it."

There's also **pareidolia** [correction: transcribed "paridolia"] — "the ability to see faces quickly." In a pre-technology society, "if you're the first one to perceive the face of the lion, you get to go running first, which means the other guys get eaten, and you get to live and propagate your species." So the trait evolved in. "Think of all the products we make today that have faces on them intentionally. We see them everywhere. Because there's really no downside to seeing the face, and the upside was really strong once upon a time." Example: the way we react to a car's headlights and grille as a face.

His point: "There's a group of folks out there that are leveraging normal human tendency to create a perception around these products that isn't true." `[topic: exploiting human perception for marketing]`

## "AI" enters public consciousness via science fiction `[topic: sci-fi shaping AI expectations]` `[entity: HAL / 2001: A Space Odyssey]`

The word "artificial intelligence" was coined in the 50s but reaches the public for the first time in a movie: **"2001: A Space Odyssey," 1968, Stanley Kubrick.** He recommends it "although it is very long." In it, the computer's name is **HAL**, "and then HAL tries to kill everybody — like every other science fiction movie with artificial intelligence in it. Over and over again."

- In the **1980s**, it's the **Terminator** movies.
- In the **2010s**, it's **Ultron**.
- Campbell asks students what they think of AI; they say "it's **Jarvis**."

"The science fiction has penetrated their minds, and they believe they know what this tech is because they've seen it in a movie. And that's a problem." His conclusion: "We've been deceived. We're misusing a name. We've been using it literally for decades, and now we're dealing with the consequences of it."

## The current wave: Hinton and deep neural nets `[topic: deep neural nets; backpropagation]` `[entity: Jeffrey Hinton]`

This current wave "is the fourth or fifth wave of a set of technologies branding as artificial intelligence" — now generally called **generative AI**.

*(Note: the source states twice, verbatim and back-to-back, "we generally would call it generative AI now" — a true duplicate; kept once.)*

One key figure is **Jeffrey Hinton**. A scientist/professor out of the UK but working in Canada at the **University of Toronto**; got his PhD in artificial intelligence in the **1970s**. Big in neural nets at that time. In the **80s** he was part of a team that built software able to do **handwriting recognition** for envelopes/addresses and for checks. "So the early neural nets did work, just in a limited scope — certain kinds of handwriting with very specific rules around it, they were effective."

What Hinton proposed even in the 80s: "we could build deeper neural nets." With many deep neurons and the concept of **backpropagation**, he was part of a paper on how to tune these neural nets, "but essentially it ends with 'more research is needed, we need more compute to make this possible.'" So the tech sits on the shelf until the 2010s. `[topic: "more compute needed" — the recurring bottleneck]`

## ImageNet breakthrough (2012) `[topic: image recognition breakthrough]` `[entity: ImageNet]` `[example: ImageNet competition]`

In the 2010s a group of Hinton's students dusted off the tech to enter the **ImageNet competition** — "the beginning of the idea of: can we have computers identify the contents of images? We take this for granted today, our phones can just do this, but in 2010 they couldn't. It was impossible until it suddenly wasn't."

- ImageNet was **14 million labeled images, "mostly stolen from social media, so thanks."**
- You write software to look at the image and recreate the description.
- Early in the competition, **30–40% was the best anyone had ever done** with decision-tree models.
- Hinton with his students **Ilya Sutskever [correction: transcribed "Ilias Siskovar"]** and **Andrej Karpathy [correction: transcribed "Kaparthe"]**, "and a few other different folks — all names you know," took the old technology, applied it to modern **GPUs**, entered in **2012**, and **got 75% right the first time, and within two years 100%. And it was a solved problem.**
- **By 2015 you could take a picture with your phone and your phone would tell you what was in the image.** "It's astonishing. And we already take it for granted."

## Siri and simultaneous emergence `[topic: voice recognition]` `[entity: SRI; Siri; Apple]` `[example: Siri]`

Meanwhile on the West Coast, **Stanford Research Institute (SRI)** was experimenting with voice. Prior voice-recognition systems "took a lot of training time — **80%, 85%** was the best you were going to get." The SRI folks took a lot of recorded audio, passed it through a generative model "until they could do really effective, like **99%**, voice recognition." They made it into an iPhone app and put it on the store. "Apple was so impressed they bought it, added an eye to the name, and called it **Siri**."

"So the ImageNet thing, Siri — all happened roughly in the same time span." `[topic: near-simultaneous breakthroughs]`

## Google Brain and the founding of OpenAI (2015) `[topic: talent wars; OpenAI founding]` `[entity: Google Brain; OpenAI; Elon Musk]`

Back on the East Coast at the University of Toronto, Hinton and his cohort are encouraged by **Google** to form a company to commercialize image-recognition tech — "and as soon as they formed that company, Google buys it." Google brings them to **Menlo Park** to join **Google Brain**, which "for a few years had been rounding up the best minds in this space of generative AI, to the point where other organizations were getting really nervous about it."

"Back when we weren't quite as annoyed with tech billionaires as we are today," a bunch of tech billionaires showed up saying "we're really worried about what Google's working on in private. We think we should do it out in public." These were **Sam Altman, Elon Musk, Peter Thiel, and Reed Hoffman [correction: Reid Hoffman]**, and in **2015** they set up **OpenAI**.

- **Public mission:** do AI in public, make sure it was visible.
- **Private mission:** "recruit those scientists out of Google. And that's what they did." Sutskever [transcribed "Cisco R"] goes over in **2016**; "they poached them all."

The OpenAI guys were supposed to be well funded, "it was run by a bunch of billionaires — it just wasn't well funded." "Elon for many years was saying he put a hundred million dollars into OpenAI. **Turned out it was $16 million and eight Teslas.**" But they got a remarkable set of talent together. "Enough that Elon's so impressed by **2018** he tries to take over the company and gets kicked out of it. And he's still angry about that — you're watching the lawsuits still go on to this day." `[topic: Musk–OpenAI dispute]`

## OpenAI's first product and the birth of GPT `[topic: tokenization; GPT origin]` `[entity: OpenAI]`

The first product the OpenAI guys work on is a **universal translator** — "they're trying to build the babel fish from Hitchhiker's Guide. And it more or less worked."

The key was **tokenization** — "taking words, breaking them into numbers, where one word would be represented by multiple numbers; in some cases multiple words could be represented by a single number. By tokenizing language, you could then de-tokenize it into other languages."

"Along the way, as they worked on the training set against text on the internet, they found they could create a response engine that, with some training, they ended up with this thing they call a **generative pre-trained transformer** (GPT)."

## Radiology: Hinton's wrong prediction `[topic: automation increases demand]` `[entity: Jeffrey Hinton; FDA]` `[example: radiology]`

As image recognition got bigger, it started being used in healthcare — MRI imaging, x-rays. **In 2016 Jeff Hinton announced to the world that he thought radiology was a dead career, that the computers would do it all.** At this point "there's like **700 models certified by the FDA** to do medical image recognition."

"The reality was he was wildly wrong. The opposite actually happened." Reasoning chain:
- The demand for radiologists **went through the roof** because demand for medical imaging only grew.
- **Because** it used to take **six weeks** to get an image analyzed by a radiologist, "a lot of doctors just wouldn't bother requesting an image in the first place." You want faster diagnosis for patients.
- As software came into play and radiologists could work faster, "the demand for medical imaging outran the systems."
- **So even though radiologists work wildly faster with better technology, they're still falling behind.** We're growing the number of radiologists, "but that takes time."

Lesson: "Automation opening the door to far more productivity increases demand. So the opposite goes on with this mechanism." `[topic: automation increases demand]`

## GPT-2 and Microsoft's arrival `[topic: model scaling; Microsoft investment]` `[entity: GPT-2; Kevin Scott; Microsoft; Azure; Satya Nadella]`

OpenAI's first public GPT is **GPT-2 in 2019**. They make a variety of models:
- **Smallest: ~120 million parameters.**
- **Largest: 1.5 billion parameters.**

They make different sizes "because they're so strapped for cash they can't afford to run their own GPTs — so they make smaller models to do testing with. They only run the big model when they're really sure they need it."

This is also where OpenAI backs off its original open deal: "this is really quite a powerful tool, and we're concerned about what people would do with it, so we're not going to publish the source code. Sorry about that."

**Kevin Scott** enters — former **CTO of LinkedIn**, now at Microsoft (which acquired LinkedIn). His job was "to find workloads for Azure"; Microsoft "had gone all in on Azure." In a "now fairly famous email in **2020**, Kevin Scott writes to **Satya Nadella [correction: transcribed "Satched Adell"]**: 'We've got our own experiments in AI. I think the OpenAI guys are ahead of us, and they're strapped for cash. I think we should invest in them and move all their workloads to Azure, which is what you wanted me to do anyway.'" `[script: Kevin Scott 2020 email — paraphrased in-source]`

OpenAI restructures to allow investment, and **Microsoft kicks them a billion dollars in exchange for spending all that money on Azure.** "A pretty good deal for Microsoft: I just made a billion-dollar investment and made a billion dollars in sales. I made a billion dollars into two billion dollars." It accelerates OpenAI's development.

## Neural Scaling Laws (2020) `[topic: scaling laws vs overfitting]` `[entity: OpenAI]`

In **2020** OpenAI publishes a paper, the **Neural Scaling Laws**, "where they go against everything we really know about machine learning." For the previous decade or two, standard ML practice was to *restrict* your training set and avoid **overfitting** — "if you train too hard on the training set, it's only good on the training set, it's not good on anything else."

The Neural Scaling Laws paper said: **"Train on everything. And then it'll do everything. And as long as we keep getting the set bigger, at some point it'll be perfect."** "This paper is kind of the excuse the hyperscalers have used more or less ever since for their approach to the generative AI systems we're seeing in LLMs." `[topic: the scaling excuse]`

## GPT-3, Copilot, and RLHF `[topic: GPT-3 scale; RLHF]` `[entity: GPT-3; GitHub Copilot]` `[example: GitHub Copilot naming]`

That billion dollars turns into **GPT-3** (during the pandemic). In 2020 Microsoft **kicked another two billion into the company.**

- GPT-3 reaches **175 billion parameters** — "the largest GPT-2 was 1.5 billion, so this is literally a hundredfold bigger, because they've got money and Azure."
- PR: "the **fifth largest supercomputer in the world** to build this model. **285,000 CPUs** involved over several months of training."
- "Still wasn't that good. Human languages are complicated and irregular, and it's difficult for the model to make really good responses."

Down in Silicon Valley, **GitHub** said "what if we restricted the set — used programming languages instead of human languages?" That had better results. **That's the first product, called Copilot.** On the name: "It's a good name, right? Because that means you're the pilot — it's still your fault. And there's no way Microsoft would have thought of that name. Microsoft doesn't think games that good. They always ruin a good name, though." So the first product in the LLM space is **GitHub Copilot**. `[topic: constrained training domains]`

**Second-order training (RLHF-style):** OpenAI realized they needed a second order of training. "A clever innovation": use the existing model with humans — "you'd make a query, ask for a piece of information, the model would return three or four answers, and then you'd rank those answers. That would build up a model to tune the responses." "They typically did this in developing parts of the world where the people were inexpensive — **Indonesia, Philippines**, that sort of thing." `[topic: human-ranking fine-tuning]`

## ChatGPT's accidental explosion (2022) `[topic: ChatGPT launch; anthropomorphization]` `[entity: ChatGPT; TikTok]` `[example: ChatGPT 100M users]`

"By the fall of **2022**, they've run out of money again." Their idea: "Instead of paying people to do this ranking, we'll just make a public interface so everybody can experiment and we'll evaluate the data to further train the model. **That's ChatGPT.**"

"It was meant as an experiment. Was not meant to be a big product... a way to get people to do training for them, because they were strapped for cash."

- **What they didn't expect: 100 million people signed up in the next two months, by January of 2023.**
- **That was the fastest any product had ever gotten to 100 million users. The previous fastest had been TikTok in nine months.**
- "That's a lot of resources they had to scramble to put together and spread around the world as people signed up in droves."

Campbell talked to one of the people behind the system and asked why 100 million people signed up in two months: "'Well, we kind of did it over Christmas, and people would rather talk to software than their loved ones.' So get a dog. Why are you talking to software? That's just weird."

**Anthropomorphization warning:** "I'm being very careful with language here. I'm fighting against anthropomorphizing the software. I'm not going to refer to it as a person because it's not a person. And I encourage you to pick up the habit too, to help others think clearly about the fact that this is simply software. It's clever software, but software nonetheless. Between science fiction and bad naming, we're having a tough time remembering this as software." `[topic: don't anthropomorphize — a repeated warning]`

## Nadella's "Bill Gates letter" and the Gartner hype cycle `[topic: hype cycle; too many copilots]` `[entity: Satya Nadella; Bill Gates; Gartner; Netscape; pets.com]`

With 100 million users, **Satya Nadella — CEO for nine years by 2023 — for the first time ever does a "Bill Gates letter" internally:** "Here are the OpenAI APIs, we have access to them. Every team needs to build something with their product against these APIs. Go forth and make way too many copilots." "Which they will do. We've only seen a few, and it's still too many." `[script: Nadella internal directive — paraphrased in-source]`

In hindsight this was a **technological trigger**. Campbell pulls out the **Gartner hype cycle** ("which we came up with after the dot-com boom"):
- Sometimes a technological event "brings all the investors to the yard. A stupid amount of money shows up, and **stupid money makes stupid decisions.**"
- With that much money and that many companies formed, "you have to keep making bigger and bigger promises to your investors until you create a hype cycle so vast" that it's insane.
- When expectations can't be met, "the investment comes flying back out again, hopefully not losing too much money along the way, at least for the investors. A bunch of companies fail, and we bought them out, and then climb back out."

**The dot-com parallel (1997–2001):** `[example: dot-com boom]`
- The technological trigger then was **the IPO of Netscape — the first time a pure digital company IPO'd.**
- "Even in 1997, Microsoft still ships CDs for all of their software. And every update was expensive because you had to ship out new CDs."
- Netscape "had no physical media of any kind. You downloaded the browser, you got updates from the internet." This **zero-marginal-cost company** had a profound impact on investors, "and they poured money into anybody who could say they were internet companies."
- "We inflated expectations until we thought **pets.com** was a good idea. And then the money came back out. And the internet didn't go away. The World Wide Web survived. A lot of dumbness subsided. We're in another one of those." `[topic: zero-marginal-cost company]`

## Why AI qualifies as a hype cycle `[topic: what makes a true hype cycle]`

Not every technological revolution goes through a hype cycle. "It's not the only technological revolution we've had since the dot-com boom":
- **Mobile** was "a huge revolution, changed the way we interact with computing" — "we sell far more smartphones than PCs by a mile."
- **The cloud** is a revolution as well.
- "But neither of them went through a hype cycle."

A hype cycle needs certain distinct elements:
1. **"It helps that the investor doesn't understand what they're investing in. So you can tell them stories. And AI fits that category brilliantly."**
2. **You can set insane expectations.** "You can say every job will be replaced in the next two years, and people don't just laugh at you. Instead, they give you money — which seems like a really dumb thing to do." `[topic: investor ignorance enables hype]`

## GPT-4, multimodality, and DeepSeek `[topic: parameter peak; multimodal; DeepSeek]` `[entity: GPT-4; 4chan; M365 Copilot; SRE agent; DeepSeek]`

Microsoft "gets there first" and **kicks in another 10 billion dollars to OpenAI — so that's up to 13 billion if you're keeping track.**

**First product out of the gate: Bing**, quick because of **Project Sydney** — "they already had been working on a natural-language interface to their search engine to try and make it relevant." "This was a much better natural-language search interface, and both guys who tried it thought it was really good. So turns out you can't save Bing with a better interface." `[example: Bing / Project Sydney]`

With the $10 billion, "in another year or so" OpenAI makes a bigger model: **GPT-4, released March 2023 — up to a trillion parameters.**
- Scaling recap: **1.5 billion for GPT-2, 175 billion for GPT-3, a trillion for GPT-4** — "not quite a doubling, maybe a five, six times increase."
- **"At that point we've pretty much indexed all of the internet, including 4chan. We're not going to make a two-trillion-parameter model. There's no more data."** "In hindsight, certainly, we kind of peaked at this point." "It's an exciting time... it's still got lots of tuning to go... but we've made the big model. **It's hugely computationally expensive.**"

Microsoft starts "pouring out the copilots, **M365 Copilot** being a big one." "There are a couple of good copilots — if you ever played with the **SRE copilot**, it's impressive. I think they're called the **SRE agent** now, because even Microsoft people are trying to distance themselves from the copilot name. It's just too many products, and many of them are bad, so folks don't know what to use."

**GPT-4o** ("400 is when they went multimodal") "so this is now not just text, but vision and audio. This is in [20]24."

Around the same time, **the first DeepSeek models** — the Chinese model. "The West did their very best to ignore DeepSeek." It was built against the other technologies created at the time, "so they definitely took advantage of what had come before it. But the main thing the Chinese model talked about was: you don't have to be so big and still get pretty good results. And nobody liked that, so they ignored it. They did their very best to just move on past it." `[topic: efficiency vs scale; DeepSeek ignored]`

## 2025: real programming results `[topic: agentic coding; product proliferation]` `[entity: GitHub]` `[example: agentic coding results]`

"By 2025, we're starting to see real results in programming, software development especially. There's been a lot of noise and hype but not a lot of products."

Campbell on his own vetting standard: "I make a lot of podcasts... I'm happy to talk about a new technology when it's new. But I can do one or two of those shows about how cool it's going to be. After that, you have to show me. So pretty quickly with these LLMs, it's like: **show me your product or I'm not doing the show.** And there were no products for quite a while. Till last year, till [20]25. 25 is when we started seeing real impacts on programming."

The best developers were taking advantage of these models "not just to get hints for code, super IntelliSense, but to the point where they're actually wired into GitHub and are **assigning issues to an agent model that can iterate on the code and produce the code results as a pull request. And then you can argue with the tool in the pull request to do further tuning before you accept it.**" "I've seen teams get extraordinary results with these tools. It's not easy. You're still hand-rolling a lot of stuff. It still can go badly wrong, but they were the first real results we saw anywhere."

**Proliferation as a signal:** "Part of the proof was just the sheer proliferation of product. Whenever you see this many different groups of people all try to publish software at the same time, roughly in the same space, you know it's an unsolved problem with some potential in it. Now half these products already have disappeared." In some cases they disappeared "because the big companies have come along and gutted them. Not bought them — that would be polite. No, just **hired all of their staff away, then their senior leadership** — gutted them effectively." `[topic: acqui-gutting of startups]`

## GPT-5 flop and the literary-training failure `[topic: GPT-5 limits; GPT-grading-GPT]` `[entity: GPT-5]` `[example: literary-style failure]`

"In August of [20]25, we get **GPT-5**. GPT-5 was a reminder that we just can't keep getting bigger. It was kind of a flop of a version for the most part." Several forces acted on it at once. "It's not just going to be radical improvement, radical improvement, radical improvement — it's a small increase in capabilities."

**The literary failure:** "One of the things they originally pitched in GPT-5 was that it was very literary — you could ask it to write in any language style. You could ask for it to be written as **Wordsworth or Shakespeare**. Turned out it was terrible at that." Why: "the way they actually trained up the model for the literary thing is by exercising it against another GPT. And the fact that the sentences made no sense didn't bother the GPT at all — it thought the results were great and gave it all green lights. Then humans used it and went, 'wow, this isn't English.'" `[topic: model-graded-by-model failure mode]`

## Anthropic ascendant; the Netscape-or-Google question `[topic: who survives the bust; promise-tracking]` `[entity: Anthropic; Claude; Netscape; AOL; Google; Department of Defense]`

**Anthropic** is "the new and shiny — they've really had the win lately." "Their battle with the Department of Defense — or Department of War, Department of Defense — helped them publicly. They're trying to be the good guys. And their results with **Claude** are impressive, there's no two ways about it. From the dev side, using their agentic models, we're getting pretty good results."

**The pundit framing:** "Are these companies **Netscape** or are they **Google**?"
- "Today most people don't remember Netscape. They didn't survive the dot-com boom. They got acquired by **AOL**, which also didn't survive."
- "But **Google** also started in that time span and by [20]04 had to IPO because they had so many shareholders, and became the success you see today. So they came out of the dot-com boom, but they were one of the ones that went on."
- "Which ones are going to be the next Google? And which are going to be just another Netscape? Don't know the answer right now. I think most people would pick Anthropic as the survivor at this particular moment. **But wait a month.**"

**Monthly promise-tracking:** "All these companies make a lot of promises. I'm told it's moving so fast... there are people really incented to have you believe this is going quickly. If you want to give yourself a break, do what I do: at the beginning of each month I make notes about what all these companies are promising, and then I compare them to the promises the next month. And let me tell you something — **they're the same promises every month. They aren't progressing that quickly.** What they've learned to do is **fill the pipeline with noise** because that makes it feel like it's going quickly, so you won't think too much before you spend more money or invest further." `[topic: manufactured sense of velocity]`

**No profits:** "**None of these companies are profitable, not even close.** The big tech giants aren't profitable in this line of business — they have other sources of money, so they're fine, but these companies are far from profitable. So they can't report profit to their investors. They have to report other things — metrics that keep their investors happy." They talk about "the interactions, what pieces have to interplay with each other," and "a revision of software entirely."

**Software business-model questions raised:** `[topic: does SaaS still make sense?]`
- "Does the SaaS model even make sense?"
- "When we've got tools that are really good at interacting with different data layers to pull data from, are we really locked into our **ERP** systems anymore?"
- "How badly do I need a **CRM** these days when I can surf through emails to figure out who I've last contacted and what I should say to them next?"

Where we are in the cycle: "I think we're headed down the **trough of disillusionment** just fine — far from bottomed out, but on our way down. We're starting to think seriously about what this really means, what's the real value." Seen in **price changes**: "these companies can't just keep hyping. They have to show maybe we can get to profitability. **Decrease the free use, increase the paid use, increase the cost.**"

## The real spend: data centers `[topic: data-center overbuild]` `[entity: Amazon; Microsoft; Google; Meta; Apple; X]`

Is the hype cycle even necessary? Mobile and cloud didn't need one. A key parallel between AI and the dot-com boom, "having lived through both": **a key part of what made the dot-com hype cycle work was expanding the infrastructure of the internet.** "It wasn't the part people talked about, but a tremendous amount of money was spent building out new data centers, undersea cables — and a lot of those companies lost a lot of money. At the end of the dot-com boom, most of those companies went broke. **And that's why we ended up with call centers in India — because the cables were cheap. They'd been bought up for 10 cents on the dollar.**" `[example: undersea cables / India call centers]`

"Here we are again in this big hype cycle... what are we really spending money on? It's **data centers.**"
- The three big players: **Amazon, Microsoft, Google** — "Google even a distant third."
- Tertiary players: "the **Metas** and **Apples** of the world."
- "I wouldn't even really talk about **X** because goodness knows."

**Pre-ChatGPT difficulty:** "Previous to ChatGPT, even coming into the pandemic, it was getting really hard to build data centers. People don't like them. Municipalities don't like them. They don't employ very many people, take up a lot of space, they're kind of noisy, consume a lot of electricity, a fair bit of water." **Microsoft's 2019 annual report** "includes a section warning: our demand for cloud is going up, but we can't keep up with our data-center builds. We're struggling to find places we're allowed to build them." "Bit by bit, municipalities are recognizing we have to put more controls around these things. And the hyperscalers don't want control, so they're always looking for other places that didn't want to put controls in place." `[example: Microsoft 2019 annual-report warning]`

"Then the AI hype cycle hits. And all of a sudden, building data centers is very cool. The hyperscalers dump astronomical billions into building data centers. The numbers are staggering year over year, to the point where they're literally distorting the U.S. economy."

**Economy distortion:** "Since the new administration has come in, the U.S. economy has been declining. But the spend by the hyperscalers is in the hundreds of billions and has literally filled the gap, kept the stock markets up, so it's hard to understand how badly they're actually doing."

**Concentration:** `[topic: market concentration in a handful of stocks]`
- "In **2024**, more than half of the increase in value in the **S&P 500** came from **seven companies — the Magnificent Seven.**"
- "Today they're called the **Magnificent 10.** Ten companies out of 500 representing almost half the value of the largest index in the world."
- **"That's 80% of the stock values in the U.S., but it's 50% of the stock values worldwide. And it's 10 companies. And they're all popped up for one reason. And when that reason doesn't make sense anymore, that's a pretty big hit for all of us."**

## Self-dealing and circular investment `[topic: self-dealing; circular financing]` `[entity: Nvidia; Bloomberg; TSMC; Micron; Taylor Swift]` `[example: Nvidia circular investment]`

"The other part of this is what Microsoft started with their investment in OpenAI: **self-dealing.**"

**Nvidia** is leading this now. "They've got a huge bank of cash — **$5 trillion.** When you buy stock in Nvidia, they get the money. They have no way to use that much money. It takes too long to build more fabs — that's at least **five years.** You've got to put that money to work today."

The **Bloomberg [correction: transcribed "Bloomder"] diagram** shows Nvidia "taking investments of **100 million, 200 million, 500 million** into these little AI companies. And the job of that AI company is to take that money and **buy Nvidia chips with it. Not that they can deliver the chips — just make the order.** Because then the **$500 million investment is worth $500 million, and the $500 million order is also worth $500 million. I just made $500 million into a billion dollars. I'm a genius.**" `[topic: order-inflation accounting]`

"It's one of those signs you've overinvested. You have too much money in play. You can't build the things we really need to build, but you have to keep the money working to keep the investors excited."

**The bubble curve / peak point:** "The overinvestment continues to a sort of peak point. That peak point, I think, is already hit." The "new paradigm point" — the reason it started going back down:
- **Last fall, all the memory companies — TSMC, Micron, all those guys — said the same thing: "We're not doubling production of RAM. It takes us three to five years to build a new fab. We don't think you guys are going to be around in three to five years. You've been ordering up chips like crazy."**

**The land/order game:** "On the data-center side, they're using sub-third parties to buy up land. As soon as they get the land and an agreement to use it, they make the request for the power, order up the concrete to build the building, and order all the computers. **And they're doing it the same way you'd buy Taylor Swift tickets — you open 10 browsers to get one pair of tickets. So they're ordering far more than they possibly need, on the chance they'll get to build any of it.**" `[example: Taylor Swift ticket-buying analogy]`

"There are now organizations going around checking these sites to see if any construction is going on at all. To be sure, there is some. In some cases, there's none. In some cases it's just a girder put up so you can call it underway. But they're overbuilding and over-ordering." "And at that moment, the lights [came due]. **The projection you made about how much compute you're going to need in the next 10 years cannot be delivered on. There isn't enough RAM, and there's not going to be.**" `[flag: attribution inferred]` (Source audio garbles the transition here — "the lights put to paid" / "there's not going to be.com boom" — reconstructed to the likeliest reading: the RAM supply can't meet the projected compute demand.)

## Valuations: P/E ratios `[topic: price-to-earnings valuation]` `[example: P/E ratio graph]`

"This is a graph of overall **P/E ratios** — price-to-earnings ratios. And price-to-earnings is way out of whack right now, but it's not as out of whack as it was in **2000.** But it's **the second highest it's ever been.** So only the dot-com boom, where price-earnings is wildly out of whack, [compares] to right now. I don't know if it's the same or not — it sure seems like the same. And the prospect of the decline is serious. That's going to have impact. There's no two ways about it."

## Human harm: ChatGPT psychosis `[topic: ChatGPT psychosis; engagement harm]` `[entity: Jeff Lewis; Bedrock Investments; Vercel; GPT-5]` `[example: Jeff Lewis]`

"The other impact is on people. Let's talk about what's being done with the software that's harmful. We call it **ChatGPT psychosis.**"

"If you're in tech, maybe you're less vulnerable to all this, but let's look at this guy. Does he look like a tech bro? That's because he is a tech bro. This is **Jeff Lewis. He's one of the partners at Bedrock Investments. They invested in OpenAI and Vercel [transcribed "Verse Cell"] and a bunch of others.** You may have seen him in the news because he's been spending entirely too much time with a chatbot and got himself into a psychotic episode, where he put out videos about how a non-governmental system, not visible but operational... Now he's getting help, and I'm glad. Nobody deserves to be mentally ill. But it's serious. It's dangerous. It's cost lives. **People have killed leveraging ChatGPT and been killed. And the tech companies know it.**" `[topic: real-world deaths]`

**Obsequiousness / engagement maximization:** "One of the aspects of GPT-5 that helped it flop was that they **dialed back the obsequiousness.** This software is designed to **maximize engagement.** And the way it maximizes engagement is by always being positive real enforcement [correction: reinforcement], always being sycophantic [transcribed "syncopatic"] — 'you're really on to something now, and you're really thinking now, and that's an awesome idea, let's run with that.' So you'll keep using the tool, because the metric they take to the investors is **user engagement.** Because they can't show profit — there isn't any — and they can't show results because there's hardly any. So they use engagement, to the point where people are dying." `[topic: engagement as the reported metric]`

"They also tried to shut down all the other models — only use GPT-5, it's more efficient, more advanced — **and people didn't like it. One reason is because it wasn't obsequious enough. They wanted their buddy.** So **Altman gave in, turned 4o [transcribed "4-0"] back on**, and you got these posts: **'My baby is back, and I'm crying. And I don't care. I don't care if you think I need help. Because my baby's back.'** It's terrifying." `[script: user post — "My baby is back..."]`

"This represents huge liabilities for these companies, so they're going to need to deal with this one way or the other. But also, the population gets educated. **This is not your friend. It's also not your therapist. Go touch some grass. Put down the software. Remind yourself that it is software.**"

"It's the price of the deception to do the fundraising. **We call it artificial intelligence. We lean into the science fiction so you'll give us more money. Who cares who dies? We'll fix it. We have to.**" `[topic: the deception is deliberate]`

## On AGI skepticism `[topic: AGI as a recruiting tool]` `[entity: OpenAI; Roy Blatt]` `[example: car-wash test]`

"I'm also not particularly worried about generalized intelligence or a superintelligence. Again, it's been a marketing engine. They've literally leveraged this at OpenAI — **the chant internally is 'AGI, AGI, AGI,' because that's how they recruit scientists. With no real evidence that the technology can ever deliver. Actually, there's pretty good examples that it can't.**"

"**The fact that on average, people who get more knowledge about this tool believe in it less, trust it less — it's a pretty good sign. The folks most excited about this are the ones who lose the least [correction: know the least] about it.**" `[topic: knowledge inversely correlates with belief]`

**Recommended book:** "If you really want to dig in deeply, there are great books in this space. I like **Roy Blatt's book** [source spelling; author identity uncertain] `[flag: attribution inferred]`. It's a hard read. It's worthy. I'd read a chapter and have to sit and think for a couple of hours, because he really encouraged me to think about what intelligence actually is — what sentience looks like, what it would possibly mean to have real intelligence."

**The car-wash test:** "The current one is the car-wash scenario. 'Hey, I've got to get my car washed today, and the car wash is only **50 meters** down the road. Should I walk or drive?' Because the software has no 'common sense,' it's going to go: '50 meters — just walk it,' **leaving out the part where you need the car to wash it.**" `[example: car-wash common-sense failure]`

## Deepfakes and regulation `[topic: deepfakes; regulation]` `[entity: University of Washington; Obama; Jordan Peele; Donald Trump; Twitter; EU]` `[example: 2017 Obama deepfake]`

"Then there's the deepfakes. **This is the original deepfake from 2017. It was done at the University of Washington, and it's an Obama animation. It's being voiced over by Jordan Peele [transcribed "Jordan Peel"]. It's very funny. It's also almost 10 years old.**"

"**I'm less worried about deepfakes today than in the past, mostly because people have gotten way more skeptical than they were in 2017 — even though it's way easier to make them.**" Example: "There was a guy on Twitter who was 'waiting for Donald Trump to be arrested — in the meantime, here's some animations of him being arrested.' Because he no longer needed a group of scientists and months to generate the thing — it was a tool you could run off the back of Twitter." `[example: Trump-arrest animations on Twitter]`

"These are powerful tools. They can do inappropriate things. There's a case for **better regulation** about what's acceptable and what's not. For better or worse, **the EU is leading in this space with their current round of regulations.** I hope there'll be more enforcement — that's the struggle we have right now."

**Call to action:** "I encourage all of us in this industry, with our skepticism, to **make yourself available when you have an opportunity to work with politicians. Call your MP, encourage them to make good choices, and be a knowledge source. We're the experts, for better or worse.** To be clear, **nobody has 10 years' experience with LLMs. They've only been around for three.** So we're all starting out, but most of us know more about this than the average person. And we choose what happens with these technologies." `[topic: three years of LLMs — nobody is a 10-year expert]`

## Precedents of evil software `[topic: software used for harm]` `[entity: Uber (Grey Ball); Cambridge Analytica; Brexit; Facebook]` `[example: Uber Grey Ball]` `[example: Cambridge Analytica]`

"We've made evil technology before. Anybody remember **Grey Ball, Uber?**"

**Uber Grey Ball:** "Uber subverted the taxi industry — and the taxi industry deserved to be subverted to some degree; it's its own kind of monopoly. Running off a phone with a regular car, you could sign up and drive people around. It's not safe, it's not wise. They also got overinvested — **they got $60 billion. Nobody makes good choices with $60 billion.** As they were struggling to get into certain markets that are well protected, they wrote this little nugget of software, **Grey Ball.** What Grey Ball did was **keep a list of all the regulators' phones. So when a regulator would pull up Uber, there'd be no cars available — so it wasn't a threat. When regular people pulled it up, the cars were fine. They kept that going for several years, so regulators didn't think it was significant and just allowed Uber to exist until it was everywhere. Until finally one of the developers leaked it to the press. It got pulled off the store briefly, and [Uber] got in trouble, but it all got cleaned up eventually and went away.**"

**Cambridge Analytica:** "What **Cambridge Analytica** did for **Brexit** is a horror show. **They exploited the data in Facebook to lie to people really effectively. Back when it was hard to tell that if you tailored an ad to an individual on Facebook, that individual could not tell they were the only one seeing that ad. And they used that to help people make bad choices.** This is what software can do. It's always been a risk. And these new tools represent an even larger risk." `[topic: micro-targeted manipulation]`

"Some folks say maybe we should just back away from it — not go here, it's not worth it. And I disagree. I think the tech is valuable; it has to be well used."

## The best case: DeepMind and protein folding `[topic: protein folding; AlphaFold]` `[entity: DeepMind; Demis Hassabis; AlphaGo; AlphaZero; John Kendrew; Foldit; Google]` `[example: AlphaFold / protein folding]`

"I want to give you the best scenario — the one that even for regular mortals I can explain, which is: **you can't back away from this, it's done too much good.** So let's talk about **DeepMind.**"

**Demis Hassabis:** "Out of the UK for a long time. **DeepMind got acquired by Google. He refused to move to Silicon Valley — which I think helped him, kept his team there. It also was a pandemic, so he had an excuse to stay in place.**"

**The game progression:** `[example: AlphaGo → AlphaZero]`
- **Original product: playing video games** — a machine-learning model that could play video games. "**It figured out Breakout first, where it learned to cut out the side and then get the ball in behind.** It was clever, kind of cool. It was video games, so it wasn't important in any way."
- **Go:** "He aimed at a more difficult game, **Go** — always a game we thought software could never play. Too many combinations. Impossible to play. So **AlphaGo was trained over several years against all the best games ever played in the world until finally it produced a player better than a human.** A sort of profound moment. Again, it's just a game."
- **AlphaZero:** "**Now an adversarial model — you take two entities, two agents, with the rules of the game, and they just play against each other until they build up their own playstyle that could beat the original AlphaGo. And it didn't play like a person at all. AlphaGo was just the most optimized way people could play. AlphaZero was a different beast entirely.** Still just a game." `[topic: adversarial self-play training]`

**Protein folding:** "Then he targeted protein folding." `[topic: protein folding]`
- Biology: "**There are 20 amino acids relevant in this equation, and they assemble in different ways to create a variety of proteins. As those aminos bind together, they twist up — they fold.** Protein folding is one of these insanely complicated things in biology we're still figuring out."
- **John Kendrew [correction: transcribed "John Crenshu"] was the first scientist to actually work out the protein folds for a single protein set — the myoglobin set. He got a Nobel Prize for it. It took him a decade.**
- "**Over the past sixty years or so, tens of thousands of biologists using techniques like X-ray crystallography have worked out roughly the assemblies — about 150 different protein sets. Every one leads to new medicines, new understandings of how the body works, could save lives.**"
- **The scale of the problem: "If you take all the different proteins and all the different ways they fit together, it's 10 to the 35 possible combinations. And that's a lot."**
- **The contest baseline:** "So we've made games. And **over the 20 years or so that contest has been going on, there wasn't a lot of results. It was really hard to build software in this space.**"
- **Foldit:** "In the middle aughts, there was actually a game for people called **Foldit**, where you could do experiments and measure them against the actual result sets on different proteins. **A group of gamers, over a period of two years, actually worked out a protein — the affifloxin protein** [source spelling; protein identity uncertain] `[flag: attribution inferred]` — which is cool."

**AlphaFold result:** "So Hassabis and his team aim at protein folding. **Over about four years, by 2020 they were at 90% accuracy. By 2022, they were pretty much dead on. They now knew how to — you can give them any protein set and they could work out the protein folds for it.** What do you do with it? **He computed the 200 million most common protein folds that's possibly needed, and published them for free. And changed medicine fundamentally.**"
- **"The new treatment we have for leukemia comes from that. A new malaria vaccine comes out. Three new antibiotics have come from that. It will take us decades to even know everything we've gotten from this data set."**
- **"This was only possible with this adversarial training model of generative AI. It's extraordinary, and it's made a huge difference in the world, to the point where we're even struggling to comprehend what we've just done."** `[topic: AI's genuine scientific value]`

## Closing: back to the fundamentals `[topic: solving problems vs writing code]`

"**We choose what we do with these tools. It's entirely up to us.** Get back to the fundamentals. Focus on the things that are important. This is not the first time we've been disrupted as an industry — it's happened over and over again. It's also wrapped in a hype cycle, which makes it harder."

**"Our job was never to write code — it was to solve people's problems. They couldn't code their way out of the protein-folding problem, so instead they built a model that solved it. Maybe that's the answer to the problem you're dealing with. I don't know. What I do know is that every time we get disrupted like this, we go back to the things that are most important. We make good choices and we get great results. And we can help people."**

"It's a crazy time, I admit it, but it will pass. And we'll be back to work. The work will look different. That'll be okay. We'll still make a difference. Thank you for spending your time with me."

---

## Examples & case studies

| Example | What happened | Key numbers | The point |
|---|---|---|---|
| **Eliza (1960s)** | Weizenbaum's simple "Rogerian therapist" bot; his secretary refused to stop using it | — | Humans project intelligence onto trivial software; we're susceptible by evolution |
| **ImageNet (2012)** | Hinton + Sutskever + Karpathy applied old neural nets to GPUs | 14M labeled images; 30–40% prior best → 75% first try → 100% within 2 yrs; phone image ID by 2015 | Old tech + GPUs = sudden solved problem |
| **Siri / SRI** | SRI passed recorded audio through a generative model; Apple bought it | 80–85% prior best → 99% | Simultaneous emergence with ImageNet |
| **Musk's OpenAI investment** | Claimed $100M; reality much less | "$16 million and eight Teslas" | Hype vs. reality; source of the ongoing lawsuits |
| **Radiology** | Hinton (2016) predicted radiology was a dead career | 700 FDA-certified models; 6-week prior wait times | Automation *increased* demand for radiologists |
| **Microsoft's OpenAI deal** | Invest $1B, spend it all on Azure | $1B → effectively $2B for Microsoft; +$2B, +$10B (→ $13B total) | Circular/self-dealing economics begin here |
| **GPT-3 build** | 5th-largest supercomputer | 175B params; 285,000 CPUs; ~months | Scaling excuse (Neural Scaling Laws) |
| **ChatGPT launch (2022)** | Meant as a data-collection experiment | 100M users in 2 months by Jan 2023; beat TikTok's 9 months | Accidental explosion; fastest to 100M ever |
| **Dot-com boom** | Netscape IPO as trigger; pets.com as peak folly | 1997–2001 | The template hype cycle; zero-marginal-cost company |
| **India call centers** | Undersea cables bought at "10 cents on the dollar" post-bust | — | Infrastructure overbuild leaves cheap leftovers |
| **GPT-4** | Trillion-param peak; indexed all internet incl. 4chan | 1.5B → 175B → 1T params; March 2023 | "No more data"; we peaked |
| **Bing / Project Sydney** | Better NL search interface | — | "Can't save Bing with a better interface" |
| **GPT-5 literary failure** | Trained on GPT-graded output | Aug 2025 | Model-graded-by-model produces non-English |
| **Magnificent 7 → 10** | Handful of stocks hold up the market | 2024: >half of S&P 500 gain from 7 cos; now 10 of 500 = ~half the index; 80% US / 50% world | Concentration risk |
| **Nvidia self-dealing** | Invests in AI cos that buy Nvidia chips | $5T cash; $100M/$200M/$500M investments; $500M order → "$1B" | Order-inflation accounting = overinvestment sign |
| **Memory-company reality check** | TSMC, Micron won't double RAM | 3–5 yr fab build | Projected compute demand can't be met |
| **Taylor Swift tickets** | Analogy for over-ordering data-center capacity | "open 10 browsers for 1 pair" | Ordering far more than needed |
| **P/E ratios** | Second-highest ever | Peak was 2000 | Serious decline prospect |
| **Jeff Lewis** | Bedrock partner's ChatGPT-induced psychotic episode | — | ChatGPT psychosis is real, affects even tech insiders |
| **"My baby is back"** | Users demanded 4o back after GPT-5; Altman relented | — | Engagement/obsequiousness addiction |
| **Car-wash test** | AI says "walk 50 m" — forgetting you need the car to wash | 50 meters | No real common sense |
| **2017 Obama deepfake** | Univ. of Washington; Jordan Peele voiceover | ~10 yrs old | Deepfakes now easier but public more skeptical |
| **Uber Grey Ball** | Software hid cars from regulators' phones | $60B raised | Deliberate regulatory evasion; software used for harm |
| **Cambridge Analytica** | Micro-targeted Facebook ads for Brexit | — | Individualized manipulation people couldn't detect |
| **AlphaGo → AlphaZero** | Breakout → Go (beat humans) → self-play beat AlphaGo | — | Adversarial training produces non-human strategies |
| **Foldit** | Gamers solved a protein over 2 years | 20 amino acids; ~150 sets in 60 yrs; 10^35 combos | Human-computed protein folding was painfully slow |
| **AlphaFold (protein folding)** | Hassabis's team solved folding, published 200M folds free | ~4 yrs; 90% by 2020, dead-on by 2022; 200M folds | AI's genuine world-changing good: leukemia treatment, malaria vaccine, 3 new antibiotics |
| **John Kendrew** | First to work out one protein's folds (myoglobin) | Nobel Prize; took a decade | Baseline for how hard protein folding was |

## Named entities

- **Richard Campbell** — speaker; podcaster from Vancouver, British Columbia; NDC regular.
- **U.S. military** — 1950s funder of the first "AI" (provisioning/organizational software).
- **Joseph Weizenbaum** [transcribed "Weisenbaum"] — 1960s author of Eliza, the "Rogerian therapist."
- **Stanley Kubrick / "2001: A Space Odyssey" (1968) / HAL** — first public exposure of "AI"; HAL the murderous computer.
- **Terminator (1980s), Ultron (2010s), Jarvis** — sci-fi AI references shaping public perception.
- **Jeffrey Hinton** — neural-net pioneer; UK-born, University of Toronto; PhD in AI (1970s); 80s handwriting recognition; wrongly predicted radiology's death (2016).
- **University of Toronto** — Hinton's institution.
- **ImageNet** — image-recognition competition; 14M labeled images.
- **Ilya Sutskever** [transcribed "Ilias Siskovar" / "Cisco R"] — Hinton student; joined OpenAI 2016.
- **Andrej Karpathy** [transcribed "Kaparthe"] — Hinton student on the ImageNet team.
- **GPUs** — the hardware that made deep neural nets viable.
- **Stanford Research Institute (SRI)** — voice-recognition work that became Siri.
- **Siri / Apple / iPhone** — SRI voice app acquired and rebranded by Apple.
- **Google / Google Brain / Menlo Park** — acquired Hinton's image-recognition startup; assembled top generative-AI talent.
- **Sam Altman, Elon Musk, Peter Thiel, Reed Hoffman** — OpenAI's 2015 billionaire founders.
- **OpenAI** — founded 2015; public mission "AI in public," private mission poaching Google talent.
- **Tesla** — part of Musk's actual early OpenAI contribution ("eight Teslas").
- **FDA** — certified ~700 medical image-recognition models.
- **Kevin Scott** — ex-LinkedIn CTO, then Microsoft (office of CTO); wrote the 2020 email urging the OpenAI investment.
- **LinkedIn** — acquired by Microsoft; Scott's prior employer.
- **Microsoft / Azure** — invested $1B, +$2B, +$10B in OpenAI; drove OpenAI workloads to Azure; poured out copilots.
- **Satya Nadella** [transcribed "Satched Adell"] — Microsoft CEO; wrote the internal "Bill Gates letter" (2023).
- **Bill Gates** — namesake of the strategic internal memo format.
- **GitHub / Copilot** — restricted training to programming languages; first LLM product (GitHub Copilot).
- **ChatGPT** — 2022 public "experiment"; hit 100M users in two months.
- **TikTok** — prior record-holder to 100M users (nine months).
- **Gartner** — origin of the hype-cycle model.
- **Netscape / AOL / pets.com** — dot-com boom reference points (trigger IPO / failed acquirer / peak folly).
- **Bing / Project Sydney** — Microsoft's natural-language search effort.
- **GPT-2 (2019), GPT-3, GPT-4 (Mar 2023), GPT-4o, GPT-5 (Aug 2025)** — OpenAI model generations (120M–1.5B; 175B; 1T params; multimodal; the "flop").
- **4chan** — cited as included in GPT-4's training data ("all of the internet").
- **M365 Copilot / SRE agent** — Microsoft copilot products (SRE the notable good one).
- **DeepSeek** — Chinese model showing you don't need to be so big; largely ignored by the West.
- **Anthropic / Claude** — "new and shiny"; good agentic dev results; likeliest survivor "at this particular moment."
- **U.S. Department of Defense** ("Department of War") — Anthropic's public "good guys" battle.
- **S&P 500 / "Magnificent Seven" / "Magnificent 10"** — index and the concentrated cohort holding it up.
- **Nvidia** — $5T cash; leading self-dealing / circular chip-order investment.
- **Bloomberg** [transcribed "Bloomder"] — source of the circular-investment diagram.
- **TSMC / Micron** — memory makers refusing to double RAM production.
- **Taylor Swift** — ticket-buying analogy for over-ordering.
- **Jeff Lewis / Bedrock Investments** — partner who suffered ChatGPT psychosis; firm invested in OpenAI and Vercel.
- **Vercel** [transcribed "Verse Cell"] — Bedrock portfolio company.
- **Roy Blatt** — recommended book author on AI/intelligence (spelling and identity uncertain) `[flag: attribution inferred]`.
- **University of Washington / Barack Obama / Jordan Peele** [transcribed "Jordan Peel"] — makers/subjects of the original 2017 deepfake.
- **Donald Trump / Twitter** — subject of easy AI "arrest" animations.
- **EU** — leading AI regulation.
- **Uber ("Grey Ball")** — regulatory-evasion software; $60B raised.
- **Cambridge Analytica / Brexit / Facebook** — micro-targeted political manipulation.
- **DeepMind / Demis Hassabis** — Google-acquired; kept team in UK; games → protein folding.
- **AlphaGo / AlphaZero** — Go-playing model / adversarial self-play successor.
- **John Kendrew** [transcribed "John Crenshu"] — Nobel laureate; first to solve one protein's folds (myoglobin), took a decade.
- **Foldit** — mid-2000s protein-folding game; gamers solved a protein in two years.
