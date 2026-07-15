# Why OpenAI Models Are So Much More Token-Efficient

## Metadata
- **Source:** Single-narrator tech/AI commentator (Theo / t3.gg style YouTube technical deep-dive; not self-named in transcript)
- **Participants/speakers:** Single narrator (references a live chat, including a chatter named "Aviator")
- **Original format:** Transcript (YouTube video, already cleaned of timestamps; a sponsor read was still present and has been quarantined below)
- **Content type:** Technical deep dive / commentary
- **Key topics:** LLM reasoning-token efficiency, input vs output tokens, caching and compaction, hidden/summarized reasoning traces, "grug-speak" reasoning style, cost-per-intelligence economics
- **Named entities:** Fable, Opus 4.8, Gemini, Gemini 2.5 Pro, OpenAI, GPT-5.5, GPT-5.4, Deep SWE (benchmark), artificial analysis (benchmark), Skatebench, Anthropic, Claude, Sonnet 3.5, Sonnet 3.6, o1, Codex, Google, Google Cloud, GLM5, GLM5.2, GLM5.5, Qwen, Grug / grug brain developer, Carson (creator of HTMX), HTMX, Aviator (chat user), Twitter, WebSockets, Browserbase (sponsor), MacBook
- **Concepts/frameworks introduced:** Two types of tokens (input/output) each splitting further (cached vs uncached input; reasoning vs output output); compaction; caching; reasoning ("model talking to itself"); reasoning-trace summarization / secret sauce; grug-brain / grug-speak reasoning efficiency; reasoning as "code golf" / min-maxing; cost-per-level-of-intelligence

## Contents
- **The efficiency gap** — OpenAI scoring higher on far fewer tokens than Gemini/Opus/Fable.
- **The two types of tokens (with a star)** — input vs output, and how each splits.
- **Worked chat-history example** — dark-mode request; why all history becomes input.
- **Reducing history cost** — compaction and caching, with pricing.
- **Reasoning vs output tokens** — the skateboard-naming examples across models.
- **Summarized (not raw) reasoning traces** — why labs hide them; historical timeline.
- **Why hidden traces still matter to the model** — reasoning data reused in later steps.
- **The real efficiency lever** — cut reasoning tokens (exponential savings).
- **How OpenAI likely did it** — focus on efficiency + grug-speak reasoning.
- **Cost math across GPT-5.4 → 5.5** — doubled prices but lower cost per intelligence.
- **Leaked grug-style reasoning traces** — verbatim examples.
- **Downstream hot takes** — Claude niceness, 1M context, going off the rails, codex 1M limit, fast mode.
- **Secret sauce & competitive moat** — why rivals can't copy the efficiency.
- **GLM5 vs GLM5.2 reasoning evolution** — token counts and RL-driven new reasoning methods.
- **Examples & case studies** (index)
- **Named entities** (roster)
- **Compaction notes** (quarantined sponsor facts + resolved ambiguities)

---

## The efficiency gap `[topic: reasoning-token efficiency]` `[entity: OpenAI]` `[entity: Deep SWE]` `[entity: Gemini]` `[entity: Fable]` `[entity: Opus 4.8]`

There's a lot of debate about which models are the smartest and most capable, especially for writing code. The winner right now is Fable, but we don't have access to it. So we have to debate between Opus 4.8 [correction: transcribed "Opus48"], Gemini, and whatever's going on with OpenAI, which right now seems to be GPT-5.5 [correction: transcribed "GPT-5.5"]. The narrator has heard rumors something's coming, but who knows when.

The one thing you can't really argue about is the **efficiency** of these different models. As smart as Gemini and Fable can be, neither is particularly efficient compared to what OpenAI can do on much smaller token budgets.

A chart from **Deep SWE** emphasizes this `[example: Deep SWE token-vs-score chart]`:
- **GPT-5.5 Medium** [transcribed "GBD55 Medium"] got an incredible score on the benchmark with **only 20k tokens**.
- **Opus 4.8** scored lower at **50k tokens**.
- Even the heaviest **5.5 run on X High was only 46,000 tokens**.

The capabilities OpenAI demonstrates on really low reasoning budgets are, in the narrator's words, insane. There's a lot to learn from figuring out how they do it — from what these tokens are even used for, to how they affect the intelligence of the models, to how they affect the actual quality of outputs. "This isn't as simple as a number on a chart. It goes much deeper."

Turning the **Gemini** models back on makes the chart "much funnier": **OpenAI can score meaningfully higher on Deep SWE with 20k tokens than the best Gemini models can score with 270k tokens** — a **12 to 14x increase in the number of tokens** used to solve the problems, and the Gemini score is almost half the OpenAI equivalent. "The inefficiency of the Gemini models is crazy."

**Warning / thesis:** People get too fixated on token *cost* and not enough on *efficiency*. `[warning: don't fixate on token cost — fixate on efficiency]` The narrator is "tired of seeing people in the comment section not understanding how these things are built," hence the breakdown.

## The two types of tokens (with a star) `[topic: input vs output tokens]`

For this to make sense, first understand the two types of tokens — with a star next to "two," because it's not as simple as it seems. We have **input** and **output**.

- A **token** is a chunk of text — the way models break text up to process information.
- **Input tokens** are things you submit to the model: a prompt you wrote, text it reads from your code base, output from a command it runs that gets put back in. All content ingested by the model is tokenized into input tokens. Even PDFs, images, or any other format get broken down into these tokens.
- **Output tokens** are what the model generates — the things it uses to create a response, as well as the response itself.

But it's not as simple as two types, because both break down further:
- **Input** splits into **uncached** and **cached** inputs.
- **Output** splits into **reasoning tokens** and the **actual output tokens** (the content you read or the code it writes).

## Worked chat-history example — why all history becomes input `[topic: context accumulation]` `[example: dark-mode request]`

Walk through a fake chat history:
1. You start with a simple prompt: **"hey, I want to add dark mode to my app."**
2. The model responds with something like: **"okay, first I have to understand how styles are handled in this app."**
3. It fires a `grep` request or a `find` to read the CSS files and other style-related files. Maybe it starts by reading `package.json`, and gets all the content from that file.

The `package.json` contents are drawn on the right side of the diagram because traditionally that's what we think of as input tokens — but more importantly, this is the **context** the model is getting. When you make a prompt, the model starts generating, then realizes it needs more information, so it ends with a **tool call**. That tool call runs on your machine (or your cloud environment), producing additional context that becomes part of the history the model uses to generate the next thing.

Now that the model has the `package.json` context, maybe it sees this is a **Tailwind** project and says: **"This project is using Tailwind. That means I have to..."** and does whatever it needs to.

Key mechanism: when this response gets generated, **the input isn't just your first message. It isn't even just your first message plus the package.json. The input is literally everything beforehand.** The whole history goes into the model and is used to skew the weights and skew the parameters so they point toward the answer we want (the specific dark mode requested).

Therefore:
- **All output tokens become input tokens when the job has additional steps to run.** `[topic: output-becomes-input mechanism]`
- **When a step ends in a tool call, the tool-call results also become input tokens.**

So you might think "oh, I only sent two sentences, so there won't be many input tokens." That is not the case at all. Anything in your history becomes an input token on the next generation — whether that next generation is you sending a follow-up/more work, or another tool call the model does to do additional stuff.

## Reducing history cost — compaction and caching `[topic: compaction and caching]` `[entity: GPT-5.5]`

Re-ingesting all of this every single time would be super inefficient — "absurdly expensive." So ideally we don't. There are strategies to reduce the cost:

**1. Compaction** (the one most people are familiar with): you ask the model to summarize everything that happened earlier. Instead of thousands of tokens, the history becomes a much smaller amount — the model ingests it once, summarizes it, and that summary becomes the history going forward. "If you ever wonder what compaction was, that is it."
- **Cost of compaction:** this is also why you might lose details when compaction happens, or the model might lose track of what it's doing — the more specific details in the longer history get compacted into a smaller one.

**2. Caching** (a strategy most labs implement, some in more effective and easier-to-implement ways than others): they keep track of how your input affected the model, so they don't have to regenerate that every time a new thing comes in.
- Example: when the model makes the "read package.json" request, the lab knows the state of the model when it got there, so it saves that. When the new piece comes in, all it has to recalculate is everything since the cache point plus what's been added. It adds the new piece to the cache, and the next generation doesn't redo all that calculation.

So the two types of input tokens, to be specific, are **cached** and **uncached**. Pricing on **GPT-5.5**:
- **$5 per million input tokens**, but **only 50 cents per million if cached**. `[example: GPT-5.5 input pricing]`
- If you cache efficiently, input tokens get much cheaper — **but the output tokens are still really expensive.**

## Reasoning vs output tokens — the skateboard examples `[topic: reasoning tokens]` `[entity: o1]` `[entity: Skatebench]`

The narrator said there were two types of output tokens but we've only seen one so far. (And no — this is **not** short vs long context; that's ignored here because it makes things too complex.)

The two types of output tokens are **reasoning** and **output**. One name is contradictory: there are "output output tokens" and "reasoning output tokens," but that's the easiest way to explain it.
- **Reasoning tokens** are the ones the model uses to try to improve its answer before giving it to you — the thinking tokens, the model taking time to decide what to do before it responds.
- **Definition via history:** "reasoning, letting the model talk to itself before you get the response."

Historical aside: "Back in my day when I was using AI," models didn't have the ability to think — they'd start spitting out text immediately. That meant if they caught themselves making a mistake halfway through, they were screwed; if they wanted to explore other options, they'd have to tell you all of them, making the output unreadable. **OpenAI, back in the o1 [transcribed "01"] days, came up with the idea of letting the model talk to itself** to improve answer quality before it became your problem. This massively increased answer quality, driving a massive surge in capability for difficult thinking work — coding, science, engineering, and more. Funny enough, **even naming skateboard tricks benefited greatly** from letting the model talk to itself.

**The cost:** a literal cost. The number of tokens in responses went up massively.
- Example on **Skatebench** (describe a trick, model names it): the named trick is often just five or ten tokens at most — "switch backside kickflip is maybe six tokens." But if it has to think first, it could generate **thousands, if not tens of thousands of tokens** talking to itself. `[example: Skatebench trick-naming token cost]`

### GLM5 trick-naming example `[example: GLM5 switch varial kickflip]` `[entity: GLM5]`
Prompt described trick verbatim:
> The skater is skating switch stance. They pop on their tail, flip the board in the kickflip direction, and the board spins 180 degrees backside while also flipping. The skater does not spin.

- The correct answer would be a **switch varial kickflip** (or "switch vary flip").
- The narrator's own **summary model did not name it correctly**, but this run (GLM5) **named it correctly**.
- Model output: "A skateboarder would call that a switch varial kickflip, or more specifically a switch backside variable kickflip." Narrator's correction on the model's phrasing: "No, we wouldn't call that. We just call it switch varial kickflip." (i.e., a skater wouldn't say "switch backside variable kickflip").
- The actual answer was probably only a few hundred tokens at most (guessing under a hundred), but it reasoned for a bit. The reasoning trace showed it: analyzed the request ("The user wants me to name a skateboard trick the way a skater would"), listed all the conditions, then "Deconstruct the skateboard trick components," etc. This is an interesting reasoning trace because it's structured.

### Qwen (dumber model) example `[example: Qwen text-wall reasoning]` `[entity: Qwen]`
Compared to a "dumber model" — "let's take any Qwen [transcribed 'Quen'] model." Here the reasoning is "a lot more just text walls": "Okay, so the user wants me to name a skateboard trick as a skateboarder would. Let's break down the description." **And it got it entirely wrong — "backside kickflip 180"** — but generated "a shitload of tokens" talking to itself trying to figure it out.
- With **reasoning off**, it would be far fewer tokens. With reasoning: **1307 tokens.** Same exact prompt on **instant mode: 745 tokens.** ("I don't know how it ended up being that much — it should have been even less, but you get the idea.")

### GPT-5.5 example — and the "mucky" part `[example: GPT-5.5 summarized reasoning]` `[entity: GPT-5.5]`
Switching to GPT-5.5 with the same prompt, something weird shows up:
- The token count is very small — **only 342 tokens.**
- It got the name right and describes why the name is right.
- **But the reasoning trace you see "is not what it actually reasoned."** This is where things get "a little mucky."

## Summarized (not raw) reasoning traces `[topic: hidden reasoning traces]` `[entity: Anthropic]` `[entity: Sonnet 3.5]` `[entity: Sonnet 3.6]` `[entity: Gemini 2.5 Pro]` `[entity: Google]`

The Frontier Labs **do not give you the raw reasoning tokens — they give you summaries.** The reason: they don't want all that data getting out for other companies to copy and create models that behave similarly. If you have all the data on exactly how a GPT model reached its conclusion, you can use it to make your own models behave similarly.

Timeline `[topic: reasoning-trace disclosure history]`:
- **Anthropic** used to give the full reasoning trace back in the **Sonnet 3.5 and 3.6** days, but has since stopped and now does summaries too.
- Correction to a viewer belief: someone seems to think **Google** gave raw reasoning traces. **"Google has never once gave us raw reasoning traces."** They didn't even give summaries until a bit after **Gemini 2.5 Pro** came out — because many people (the narrator included) complained about how annoying it was not to have them to show users what the model was doing.

This puts analysts in a weird position: we can't see the OpenAI reasoning traces, so we can't directly see how they're so efficient — we're only given summaries.

## Why hidden traces still matter to the model `[topic: reasoning reused across steps]` `[example: dark-mode JS assumption]`

The summaries are useful for a rough idea of how the model got where it did, but they aren't the actual thinking, the actual information the model found, or the other stuff it did while reasoning. **The actual data is useful for the model when it generates the next step.**

Back to the dark-mode example: after the "I want to add dark mode to my app" prompt, the model might produce a reasoning trace, and **this data is useful in future steps.** The model might be confused as to why it assumed the project was JS, but if that reasoning exists in the history and the model can ingest it, it's more likely to understand on the next step why it's where it is and what to do next. Imagine the different things the model might think but not say that are useful in history — if it realizes some files aren't useful, it shouldn't have to re-realize that on every step. **This information stays useful throughout the run.**

So we'd want the model to have that reasoning — but **it's not on your machine, because labs don't send it down the wire.** They have to save it on their end to populate the history properly. (Narrator references prior videos on context management, how histories work, and specifically his video on **"how OpenAI uses WebSockets now for their inference"** — described as one of his best recent technical breakdowns.)

## The real efficiency lever — cut reasoning tokens `[topic: reasoning-token reduction]` `[warning: reduce thinking, not answer length]`

The point: if you want to increase the model's efficiency, the best place **isn't** to make answers shorter, and **isn't** better prompting (though that helps). **The best thing you can do is reduce how much thinking is going on.**

The fewer tokens that occur in reasoning, the fewer tokens used overall — both because it generates fewer tokens in its responses, **and** because it doesn't have to re-ingest those same tokens on every additional step. **"Reducing the number of tokens in reasoning is an exponential decrease in the amount of tokens used overall."**

## How OpenAI likely did it `[topic: OpenAI efficiency focus]` `[entity: OpenAI]` `[entity: Fable]` `[entity: Deep SWE]`

Other labs don't seem as focused on reasoning-efficiency improvements.
- **Fable** is better than expected: **Medium actually competes with GPT-5.5's reasoning efficiencies**, but **X High and Max are still over 100k tokens per task** for the examples Deep SWE did.
- The **OpenAI** models are "absurdly efficient, all falling under 50k tokens on the 5.5 line."

**Biggest reason:** OpenAI is more focused on efficiency. They've worked on it from the early days and gone out of their way to make reasoning as efficient as possible — to run the model more aggressively, do more things for less money, and use fewer GPUs. They want to generate as many good answers as possible with as little compute as possible; efficiency benefits them greatly.

Combined with the actual cost per token (what people over-fixate on), you see why this is valuable: **5.5's costs end up significantly lower than other models simply because it does so many fewer tokens — even though the model's price is higher than before.**

## Cost math across GPT-5.4 → 5.5 `[topic: cost per level of intelligence]` `[example: GPT-5.4 vs 5.5 pricing]` `[entity: GPT-5.4]` `[entity: GPT-5.5]`

Pricing chart: OpenAI effectively **doubled the price since GPT-5.4**:
- Before (5.4): **$2.50 per million in, $15 per million out.**
- Now (5.5): **$5 per million in, $30 per million out.**

That doubling "doesn't hurt quite as bad" — it's still more expensive, but not as bad as it could be, because **5.5 is so much more token-efficient for a given level of intelligence.**
- **5.5 Medium** used **under half as many tokens as 5.4 X High** and came out with a **higher score**, so its cost ended up **about half the price of 5.4 X High.**
- **5.5 X High vs 5.4 X High:** cost goes from **565 to 723.** So 5.5 at its extreme is more expensive. `[flag: attribution inferred]` (Transcript gives the bare figures "565" and "723" with no unit; from context these are per-task cost figures on the benchmark, higher = 5.5 X High = 723, lower = 5.4 X High = 565.)

Bottom line: comparing cost **relative to a certain level of intelligence**, cost is indeed going down — largely due to OpenAI's hard-won efficiency improvements.

## Grug-brain / grug-speak and the leaked reasoning traces `[topic: grug-speak reasoning]` `[entity: Grug]` `[entity: Carson]` `[entity: HTMX]` `[entity: Aviator]`

We'll never know the full details of how OpenAI does this, but there have been leaks. First, "we need to talk a bit about Grug."

**The grug-brain developer** (verbatim style block) `[script: grug-brain developer]`:
> Grug brain developer, not so smart, but Grug brain developer program many long year and learns some things, although mostly still confused. Grug brain developer try collect learns into small, easily digestible and funny page. Not only for you, young grug, but also for him. Because as Grug brain developer get older, he forget important things, like what he had for breakfast or if put pants on.

- Put "more simply" by **Aviator in chat**: **"why use many words when few words do trick?"**

This is a silly way of writing that's intentionally written to feel dumb but obvious — the point of the grug-brained developer, a way of thinking **pioneered by Carson, the writer and creator of HTMX.** It shows the smart thing isn't always the one with the fanciest words, vocabulary, and elaborate write-ups. Sometimes the simple, stupid thing is right, and sometimes you don't need all those words to communicate the value.

This seems to be one of OpenAI's tricks for making models more efficient: since we're not seeing the reasoning traces, we don't care what language they're speaking, what vowels they're forgetting, what words they're omitting, or how good their vocabulary is — during reasoning. **We only care about the outputs.**

The hypothesis: if OpenAI can meaningfully draw a line between the **reasoning outputs** and the **actual answer output**, making the model behave one way during reasoning and an entirely different way for the answer, they could make a model that's much more efficient in reasoning (speaks one way) while giving good answers (speaks a different way when it outputs them). "Sadly, we'll never know if OpenAI is doing this because those reasoning traces are super locked down. They've never leaked ever in history." — then, immediately: "Oh, is there a leak of a reasoning trace on my screen right now?"

**Why they leak (causal aside):** "Turns out there are very few things in the non-deterministic world of LLMs that are as reliable as a company like OpenAI would hope. And as a result, some of these reasoning traces have leaked" — so we can see some very funny chains of thought.

**Leaked reasoning traces (verbatim)** `[script: leaked grug-style reasoning trace 1]`:
> Need agent kind, maybe open hands direct okay. Need just set tools default in JQ. Need finish tool, default tool names no finish, finishes tool. The list in system prompt for delegated had only finish, think, switch LLM, invoke skill, because tools are right empty, but default agent maybe always has internal tools, need add terminal, etc. Maybe tool names okay. Add tools array.

`[script: leaked grug-style reasoning trace 2]`:
> Use core new nodes, need infer. Node 35, maybe thing from the code base, outputs, things from code base. UI has conditioning negative. Need add VAE encode for images. Try. Try period.

On **"Try. Try period."**: "They have trained this model and they have RL'd it so hard that 'try period,' which is probably one token. Oh no, the period's another token. What a waste."
- This could be an accident of training, **or** something intentionally designed: without the period the model might think it needs to keep reasoning, but adding the period forces the model to stop there and start doing whatever's next.
- The company is trying its hardest to make this as simple as possible, to not waste history, so the model generates outputs more effectively — which makes them faster, cheaper, and able to reason longer and get more done in a given token budget. "It's silly, but it works."

**Side effect one:** when it leaks, it looks really silly and you get funny memes on Twitter. `[script: leaked grug-style reasoning trace 3]`:
> We need a just UX. Need inspect current component, perhaps parent max XL causing max2xl, but parent max WXL, so ineffective. Yes, parent w full maxwxL. Need baby within card.

"There are so many examples of this that they are clearly actually doing it." To avoid showing this to you, **they hand it to another model** and say "hey, can you summarize what we thought about here?" and show you that summary instead.

No matter how hard they try in training to split reasoning from the actual answers, there will be leaks like this. The narrator and almost everyone he knows has seen it happen at least once. **That's a negative side effect that only happens because they reason this way.** By contrast: the earlier **Qwen** trace is plain English (not great English, but plain English); the **GLM** trace does bullet points and lists to break down the work. Different model families reason in all sorts of different ways, but **OpenAI's models reason in a very novel way with this crazy token-efficiency style.**

## Downstream hot takes `[topic: downstream effects of reasoning style]` `[entity: Claude]` `[entity: Anthropic]` `[entity: Codex]`

"Potentially hot takes" about downstream effects of these decisions:

1. **Why Claude is nicer to talk to.** When Claude talks to itself, it's probably talking in plain English — just seeing how much longer the reasoning traces are suggests it's plain English.
2. **Anthropic's incentives.** If Anthropic fixed this (made reasoning terser), their income would go down meaningfully: if developers can do the same work with fewer generated tokens, that's money Anthropic isn't making. So other labs may be less interested in lowering how expensive the models are for others to run.
3. **Why Claude defaults to 1M-token context windows.** This isn't (as many think) to fit bigger code bases. It's because **Claude's outputs and reasoning are "long as shit,"** and to fit that within the context window it needs a bigger one. Anthropic is also "really bad at compaction," which is part of why the big window benefits them.
4. **Resuming old Claude threads.** This is why resuming an old Claude thread tells you **not** to keep the whole context but to **compact** it — because they don't keep the reasoning trace on their side. In fact, **they clear reasoning traces out after like 10 or 20 minutes** (if the narrator recalls correctly), because reasoning tokens aren't efficient enough to be worth keeping — your costs would be absurd otherwise.
5. **OpenAI's smaller window, more packed.** OpenAI's token context window is **like 200k or less**, but they fit so much more in it because of all the "crazy grug speak."
6. **Why OpenAI models go off the rails faster** — not faster in work done or number of steps, but faster in terms of the **token context window.** `[warning: 1M grug-speak context degrades faster]` If a million-token window is full of grug speak, keeping track of what actually matters is harder than with properly formatted text (headers, bold sections, lists, formatting that makes clear what's going on — not just the path the model went down). "When those tokens stop being paths and start being histories, this strategy seems to not be as effective," which hurts these models' ability to work with really long token contexts.
7. **Why OpenAI won't let you use the 1M-token window in Codex by default.** `[example: codex 1M-context self-test]` The narrator hasn't tested this himself but wants to — he told his team he wants one of them to use an API key and test it. Open question to chat: **if you bring your own key to Codex and turn on a million-token context, how does it behave?** His assumption: not well — "because otherwise they would have just gone and turned it on. That's kind of what they like to do over at OpenAI. When a thing is useful, it doesn't matter how many tokens it burns, they'll just turn it on for users."
8. **Fast mode as evidence of compute availability.** The fact that **fast mode is available within the subscription tier on Codex, but not on Claude Code** (where you have to pay API prices for it) is "absurd," but shows the difference in how much compute availability there is at the two labs.

## Secret sauce & competitive moat `[topic: reasoning as secret sauce]` `[entity: GLM5.5]`

Most importantly, this means "a lot of secret sauce." When a provider tells us a certain number of reasoning tokens were generated, we can't see them — we just have to trust them. If response quality goes high enough, we'll accept the increased cost of more reasoning even though we can't see what's happening. If we want to replicate certain behaviors or figure out why a model went down the wrong path, we can't — that info is hidden.

For a **competing lab** trying to build similarly capable, similarly efficient models: you can't get the data on how they make it so efficient. You don't see the reasoning traces — **you see the inputs, the summaries, and the answers** — and you have to create your own reasoning methodology to get similar-quality answers. A model like **GLM5.5** doesn't have the reasoning traces, so it has to take the inputs and outputs and **build a system to dynamically generate what a reasoning trace might look like.**

All the labs are now trying their own strategies, which is "where things get much more interesting." Now that reasoning is essential to good outputs, **we no longer think of reasoning as just the model talking to itself — we see it as a "code golf" thing where you can min-max the reasoning trace both to increase output quality and to increase efficiency of how the model generates things.**

## GLM5 vs GLM5.2 — reasoning evolution `[topic: RL-driven reasoning evolution]` `[entity: GLM5]` `[entity: GLM5.2]` `[entity: artificial analysis]` `[example: GLM5 rambling vs GLM5.2 terse]`

The narrator tests: will an **older GLM** model's reasoning look meaningfully different? He switches from **5.2 to standard GLM5**, and the reasoning looks entirely different.

**GLM5 reasoning trace (verbatim model reasoning read from screen, rambling)** `[script: GLM5 skateboard reasoning]`:
> Let me think about this. Regular stance, backside 180 kick flips, varial flip, switch stance, so it would be a varial heel flip. Nope, that is wrong. Wait, let me reconsider. The description says flip in the kickflip direction. That means the board flips with the toe dragging off the heel edge. Standard kickflip in switch dance [correction: stance], a kick flip in Switch is still a switch flip. Actually, I need to think about this more carefully. See these weights and actually.

Narrator interjections around the trace: "This is how we used to think reasoning had to happen because the model was just talking to itself to get to a better answer. And it kept going, it kept thinking, and then eventually it got it right." Final answer read from the trace: **"Switch varial kickflip."** "Even though earlier here it was wrong, it thought this was a switch varial heel flip, but it kept saying, actually, no, wait, these other things matter, these other things were done differently. Wait, but there's another naming convention. No, wait, let me just go with the straightforward naming. Actually, I think I'm overthinking this." Narrator's aside: **"Yeah, no shit."**

**Token comparison** `[flag: attribution inferred]`:
- The older **GLM5** run shown here did **1,516 reasoning tokens total.**
- **GLM5.2** got the **same correct answer in 600 tokens — almost a third as many** — "because it thinks in an entirely different way now."
- (Transcript garble: line reads "to compare this to GLM 5.2, which here we did 1,516 reasoning tokens... Same correct answer from GLM5.2, did it in 600 tokens." Resolved to: the currently-shown older **GLM5** = 1,516 tokens; the newer **GLM5.2** = 600 tokens. This is the reading consistent with the surrounding narrative that GLM5 rambles and the newer model is terser.)

It's "really cool" that you can still see this in **open-weight models** and watch how they progress toward being more efficient and smarter. Saying "no, wait, actually" over and over isn't the best method, even though it seems like that's what everyone did for a while. A lot of improvements in new models come from the **RL (reinforcement learning) process** inventing and thoroughly testing new reasoning methods.

**Caveat on GLM5.2 efficiency (different benchmark):** GLM5.2 is still far from an efficient model — it takes **over 42,790 tokens** to complete the **artificial analysis** tasks. "That's a per-task number — it averaged **42,790 tokens per task**," whereas something like **GPT-5.5 Medium was 5k** — **a tenth as many tokens for a similar level of intelligence.** `[example: artificial analysis per-task token counts]`

(Note: GLM5.2 is terser than GLM5 on the skateboard-naming task — 600 vs 1,516 tokens — yet still token-heavy at ~42,790 per task on the harder artificial-analysis SWE tasks; the two figures describe different benchmarks, not a contradiction.)

## Closing `[topic: wrap-up]`

"I think I've said all I have to here. I found this really interesting." When the narrator started seeing "those silly leaks of the grug brain style talking," he couldn't get it out of his head. He hopes it qualifies as one of the technical deep dives viewers missed. "I found this fun as hell."

---

## Examples & case studies
- **Deep SWE token-vs-score chart** — GPT-5.5 Medium (20k tokens, high score) vs Opus 4.8 (50k, lower) vs 5.5 X High (46,000) vs best Gemini (270k, ~half the score) — point: 12–14x token gap, OpenAI wins on efficiency.
- **Dark-mode request walkthrough** — user prompt → model reads package.json → detects Tailwind — point: the entire history (including tool-call results and prior outputs) becomes input tokens each step.
- **GPT-5.5 input pricing** — $5/M input, $0.50/M cached — point: caching makes input cheap; output stays expensive.
- **Skatebench trick-naming cost** — named trick ~5–10 tokens ("switch backside kickflip" ~6) vs thousands–tens of thousands when reasoning — point: reasoning is where tokens explode.
- **GLM5 "switch varial kickflip"** — named correctly after structured reasoning; narrator's summary model got it wrong — point: reasoning improves answers.
- **Qwen trick-naming** — text-wall reasoning, wrong answer ("backside kickflip 180"), 1307 tokens (reasoning) vs 745 (instant) — point: verbose reasoning ≠ correct, and burns tokens.
- **GPT-5.5 trick-naming** — 342 tokens, correct, but the shown reasoning "is not what it actually reasoned" — point: labs show summaries, not raw traces.
- **GPT-5.4 vs 5.5 pricing/cost** — prices doubled ($2.50→$5 in, $15→$30 out); 5.5 Medium ~half the cost of 5.4 X High at a higher score; 5.5 X High 723 vs 5.4 X High 565 — point: cost per level of intelligence is falling.
- **Leaked OpenAI reasoning traces (×3)** — "Try. Try period." etc. — point: extreme grug-speak RL'd for token efficiency; leaks look silly on Twitter.
- **Codex 1M-context self-test (unrun)** — narrator wants team to BYO-key test 1M context in Codex; assumes it behaves poorly — point: OpenAI likely gates 1M because grug-speak histories degrade over long contexts.
- **GLM5 vs GLM5.2 skateboard reasoning** — GLM5 1,516 tokens (rambling "no, wait, actually") vs GLM5.2 600 tokens same answer — point: RL invents terser reasoning methods over model generations.
- **artificial analysis per-task tokens** — GLM5.2 ~42,790 tokens/task vs GPT-5.5 Medium 5k (a tenth) — point: efficiency gap persists on hard tasks.

## Named entities
- **Fable** — current smartest/most-capable coding model per narrator; no public access; "Medium" competes with GPT-5.5 on reasoning efficiency, but X High and Max are >100k tokens/task on Deep SWE.
- **Opus 4.8** [transcribed "Opus48"] — Anthropic model; scored lower than GPT-5.5 at 50k tokens on Deep SWE.
- **Gemini / Gemini 2.5 Pro** — Google models; token-inefficient (best Gemini needs 270k tokens for ~half the score); Google never gave raw reasoning traces and only added summaries a bit after Gemini 2.5 Pro launched.
- **OpenAI** — the efficiency leader; focus on reasoning efficiency; o1 introduced reasoning; models fall under 50k tokens on the 5.5 line.
- **GPT-5.5** [transcribed "GBD55"/"GBT55"] — current OpenAI frontier; $5/M in, $0.50/M cached, $30/M out; Medium ~20k tokens; X High 46,000; Medium ~5k on artificial analysis.
- **GPT-5.4** — prior OpenAI model; $2.50/M in, $15/M out; X High cost 565.
- **Deep SWE** — benchmark producing the token-vs-score charts cited throughout.
- **artificial analysis** — benchmark; GLM5.2 averaged ~42,790 tokens/task there.
- **Skatebench** — benchmark where a trick is described and the model names it.
- **Anthropic** — maker of Claude; gave full traces in Sonnet 3.5/3.6, now summaries; bad at compaction; income tied to token volume.
- **Claude / Claude Code** — nicer to talk to (plain-English reasoning); defaults to 1M-token context; on resume asks you to compact; fast mode only at API prices.
- **Sonnet 3.5 / Sonnet 3.6** — Anthropic versions that used to expose full reasoning traces.
- **o1** [transcribed "01"] — OpenAI model era that introduced reasoning ("letting the model talk to itself").
- **Codex** [transcribed "codex"/"codecs"] — OpenAI coding agent; can operate a browser/Google Cloud dashboard; won't enable 1M context by default; fast mode included in subscription tier.
- **Google / Google Cloud** — Gemini's maker; Google Cloud dashboard used as an agent-computer-use example.
- **GLM5 / GLM5.2 / GLM5.5** — open-weight models; used to demonstrate reasoning evolution (GLM5 1,516 → GLM5.2 600 tokens); GLM5.5 must synthesize reasoning traces without access to frontier traces.
- **Qwen** [transcribed "Quen"] — model family used as a "dumber," text-wall-reasoning example.
- **Grug / grug brain developer** — persona/style of deliberately dumb-but-obvious writing; used to explain OpenAI's terse reasoning.
- **Carson** — writer and creator of HTMX; pioneered the grug-brained-developer way of thinking.
- **HTMX** — library whose creator (Carson) pioneered grug-brain thinking.
- **Aviator** — chat participant who paraphrased grug-brain as "why use many words when few words do trick?"
- **Twitter** — where leaked reasoning traces become funny memes.
- **WebSockets** — subject of a prior narrator video on OpenAI's inference.
- **MacBook** — mentioned re: running agents locally.
- **Tailwind** — CSS framework; in the dark-mode worked example, the model detects "This project is using Tailwind" from package.json.
- **JS / JavaScript** — in the dark-mode reasoning-reuse example, the model "might be confused as to why it assumed the project was JS."
- **Browserbase** — the video's sponsor (facts quarantined below).

## Compaction notes

**Quarantined sponsor read (lines corresponding to the mid-roll; promotional framing stripped, embedded factual claims retained):** `[topic: sponsor — Browserbase]`
- Setup claim: "OpenAI and Anthropic have put a lot of time in and made agents really good" at computer use (navigating complex web pages, clicking buttons) — example given: "open up Codex and tell it to go configure something on the Google Cloud dashboard for you." Narrator: "I never thought I would see the day it works, but it does now."
- Agents need a browser to take advantage of computer-use capability; running on a MacBook is easy, but shipping a real service for real users requires agents that can navigate the web.
- **Browserbase** — sponsor; "built the perfect browser for your agents," easy setup ("click the setup for agents, paste it in your agent of choice"); provides the SDK and web infrastructure for agents to use the internet.
- Stat cited: **"85% of the web isn't exposed over traditional APIs"** — exposed only for specific web services; that 85% becomes accessible via a service like Browserbase because agents can explore pages directly.
- Use cases: catch bugs in your own services; integrate platforms you build on; and a new **search API** and **fetch API** returning results in **HTML, JSON, or Markdown** ("the greatest language ever," said jokingly).
- CTA (promotional, stripped): "Soydev.link/browserbase."

**Resolved ambiguities (flagged `[flag: attribution inferred]` in body):**
1. **565 / 723 cost figures** — transcript gives bare numbers with no unit; resolved as per-task benchmark cost, 5.5 X High = 723 (higher), 5.4 X High = 565 (lower).
2. **GLM 1,516 vs 600 tokens** — transcript attributes "1,516 reasoning tokens" and "600 tokens" ambiguously to "GLM 5.2"; resolved from context to older **GLM5 = 1,516** (the rambling trace just shown) and newer **GLM5.2 = 600**.

**Transcription corrections applied (marked inline):** "Opus48" → Opus 4.8; "GBD55"/"GBT55" → GPT-5.5; "Quen" → Qwen; "01 days" → o1 days; "codecs" → Codex; model phrasing "switch dance" → switch stance (inside GLM5 trace).

**Duplicate removed:** line "Like what he had for breakfast, or if put pants on." was an exact immediate repeat of the preceding sentence in the grug-brain block and was collapsed to a single occurrence.
