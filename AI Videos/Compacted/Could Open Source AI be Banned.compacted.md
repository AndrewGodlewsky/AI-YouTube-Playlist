# Could Open Source AI Be Banned? — Local Frontier AI, GLM5.2 Quantization, and Anthropic's Lobbying

## Metadata
- **Source:** Single narrator, "Santex" YouTube channel [channel name as transcribed]
- **Participants/speakers:** Single narrator
- **Original format:** Transcript (cleaned — timestamps and sponsor reads already removed)
- **Content type:** Commentary / follow-up video with live screen-share benchmark walkthrough
- **Key topics:** Running frontier AI locally on consumer/prosumer GPUs; GLM5.2 quantization and KV-cache precision; the political push to ban open-source AI; test-time-compute scaling; model/API price comparisons; local coding harnesses
- **Named entities:** Santex (channel); GLM5.2, GLM5 (prior); Anthropic; Dario Amodei ("Dario Amade" as transcribed); his sister (Daniela Amodei [flag: attribution inferred]); OpenAI; XAI; Fable, Fable 5 (model); Opus 4.8, Opus 4.8 Fast; GPT-5.5, GPT-5.6 ("GPD5.6"/"GBD5.6"/"GP5.6"), GPT-2; Mythos, Mythos 5, "GBD5.6 soul"/"soul ultra"; Joshua Rudd (head of NSA and US Cyber Command); Warner (reporter); NSA, US Cyber Command; Tom's Hardware; Washington DC; Congress; CCP / China; Minimax M3, Minimax M27; Terminal Bench (V2 / 2.1); Wolfram (benchmark); Deep Seek V4 Flash; Quen3 Coder Next (Qwen), Quen3.6 35B A3B (Qwen); Hermes, Minion, OpenClaw (harnesses); Open Router; Together AI; Novita; Grok [correction: likely Groq]; Weights and Biases (provider); ZAI API; llama.cpp, VLLM, SG Lang; NVFP4; GGUF; MOE; MTP; RTX Pro 6000, RTX 4090, RTX 3090, RTX 5090; DGX Spark, Mac Mini, Dell GB10; Tesla; Trump; Strait of Hormuz ("straight horror" as transcribed); "K6" [flag: attribution inferred]
- **Concepts/frameworks introduced:** KV-cache quantization (8-bit "free context" myth vs required 16-bit for GLM5.2); test-time-compute / reasoning-token scaling; MOE with low activated parameters for high-memory/low-bandwidth hardware; "tragedy of the commons" of subsidized subscriptions; next-token-predictor (models don't act without a harness); ensemble safety checks against triggered/"sleeper" behavior; sleeper-agent trigger phrases (Anthropic 2024 paper); MTP / draft models; NVFP4 four-bit precision; export-restriction-of-math analogy (encryption → AI)

## Contents
1. **You don't need a $50,000 computer** — most needs run on a single 4090/3090; APIs cover the rest.
2. **GLM5.2 quantization & the KV-cache trap** — 2-bit vs 4-bit vs 8-bit, the 16-bit KV-cache fix, benchmarking on Terminal Bench V2.
3. **Four RTX Pro 6000s: 2-bit at 1M context** — why big context enables batching.
4. **The Tesla-vs-computer aside** — social double standard on spending.
5. **Anthropic is lobbying to ban open-source AI** — enterprise demand for on-prem frontier AI.
6. **The NSA / Mythos "hack" story** — what actually happened (a tool call), and the walk-back.
7. **Models are next-token predictors** — they output text, they don't do things.
8. **The fear-mongering playbook** — GPT-2 (2019), the "sleeper agents" paper (2024), and how to defend.
9. **Should open source be banned?** — the encryption analogy, chilling effects, an anti-AI public.
10. **Stop sending Anthropic your money** — the subsidized-subscription tragedy of the commons; true inference cost.
11. **GPT-5.6 released & export-restricted** — Terminal Bench ~92%, and the test-time-compute chart.
12. **Test-time compute: the reasoning-token charts** — how weak models are made to look good.
13. **GLM5.2 vs Opus 4.8 on Terminal Bench 2.1** — ~78%, and the 900-second-timeout fairness problem.
14. **Price comparisons on Open Router** — GLM5.2, Opus 4.8, Deep Seek V4 Flash.
15. **The local models the narrator ran (his journey)** — Qwen3 Coder Next, Minimax M27/M3, Qwen3.6 35B A3B.
16. **Coding harnesses: Hermes vs Minion** — live demo, context footprint, the messenger/screenshot workflow.
17. **How to actually get started local** — llama.cpp's flexibility, the $1,500 GPU floor.

---

## 1. You don't need a $50,000 computer `[topic: cost of running AI locally]` `[entity: RTX 4090]` `[entity: RTX 3090]`

This is a follow-up to the previous video on the GLM5.2 release, which resonated widely — addressing the questions, concerns, arguments, and critiques people raised. The biggest one: **you don't need a $50,000 computer to run your AI local.**

The narrator did make upgrades since the last video (some viewers will insist it's the same photo — it's not): a new power supply with two 12-pin rails, which cut back on a lot of cabling and simplifies things.

On the expense concern:
- You can run **at least ~70%** of your actual compute / AI LLM coding needs locally.
- For general QA-type / non-coding regular agentic work, you can likely run **~90%** of all your needs.
- A lot of this runs on a **single 4090 or a 3090**.
- His personal goal was to run **GLM5.2 at 4-bit local**.

Strategy: run a local model that covers most of your needs, and **any time you need frontier, query out to an API** — these APIs are really fast. It just requires thinking about things in a slightly new way. Most of the time you're running Opus 4.8 or GPT-5.5 / GPT-5.6 ("GPD5.6" [correction: GPT-5.6]) and asking questions, you're **wasting the tokens of true frontier models** — honestly, it's not very frequently that we need the pinnacle of intelligence; instead we need a way to intelligently switch between models.

## 2. GLM5.2 quantization & the KV-cache trap `[topic: KV-cache quantization]` `[entity: GLM5.2]` `[example: 8-bit-KV-cache-degradation]`

He is currently benchmarking the various quantizations of GLM5.2. (He was running the **2-bit** the other day just to see; he had **initially been running the 3-bit.**)

**The KV-cache discovery (a warning):** With GGUFs, the norm is that everyone views **8-bit KV cache as effectively "free" context** — there's supposedly never a downside. But with GLM5.2 there is **100% a downside**: degradation starts to appear after even as little as **~1k context**, and definitely after **~8,000 context** — the model really starts to degrade, and the effect is **more pronounced with more quantization.**

- General rule the narrator holds: **4-bit might as well be 8-bit, and 8-bit might as well be full precision, most of the time.** But with this particular model you have to watch out with the KV cache.
- The fix he found: run **16-bit KV cache** with GLM5.2. After realizing "oh, I should be running 16-bit KV cache," he thinks the **2-bit GLM5.2 is more than enough**, and he hasn't even tried 1-bit.

**Memory math for going lower:** 2-bit ≈ **217 gigabytes** vs (1-bit) ~250 — "217 versus 250 is a big difference," so maybe worth trying, but the big memory cutoff, if it lands in this range, is probably **256**. He's currently testing the "XL 2-bit" — ran it a full day and didn't really notice it being much worse ("I didn't notice any difference").

**Benchmarking:** on **Terminal Bench V2** — a long-horizon agentic coding/terminal benchmark, which he considers a pretty good benchmark for how he does software development. He's finding the **2-bit is very close to the 4-bit**; next he'll try to source an 8-bit, and might use the **ZAI API** for the source — undecided. Either way it's going to cost a lot of money because you spend so many tokens.

He notes the alternative hardware path: on high-memory / low-bandwidth machines (DGX Sparks, Mac minis) the rules differ — you generally want to run **MOEs (mixture-of-expert models) with very low activated parameters.** Most models, even GLM5.2, are MOEs, but you'd want one with very low activated parameters, so the model you'd run there is a little different. Ways to run: all on GPU; a little CPU + RAM offload; everything on CPU + RAM; or on DGX Sparks / Mac minis.

Verdict: he'd be "perfectly fine living on the 2-bit GLM5.2" — the benchmarking is just to learn *how big* the difference is, because it doesn't feel like much.

## 3. Four RTX Pro 6000s: 2-bit at 1M context `[topic: context size and batching]` `[entity: RTX Pro 6000]`

You don't need four RTX Pro 6000s. But if you have four, you can run the **2-bit on one million context comfortably** — you still have some space.

Why big context matters: most of your problems don't need a million tokens of context, but a million-token window means **you can run multiple batches**. E.g. run **8 batches**, each with **at least 100K context** (some longer, some shorter). So it's nice to have a big context.

## 4. The Tesla-vs-computer aside `[topic: social double standard on spending]` `[entity: Tesla]`

Social observation: if a software developer buys a **~$40,000 Tesla**, nobody really cares — it doesn't piss people off, at least not in the software-dev community. But if a software engineer buys a **40–50,000 computer**, some people really get angry. He just loves this stuff and has long wanted to have **Frontier at home** — "we finally have that, and it makes me very excited."

## 5. Anthropic is lobbying to ban open-source AI `[topic: policy / banning open source]` `[entity: Anthropic]`

Right now **Anthropic is in Washington, DC, lobbying "your boomer representatives" about how scary AI is.**

The countervailing force: there's huge demand — not just hobbyists like him who want to run AI at home, but **enterprises sick of Anthropic's nonsense.** The risk with a provider: at any moment, if Anthropic decides you're a threat to their business, they can cut you off — "OpenAI can't use Anthropic" (and possibly XAI too — he can't fully remember; "it might even be both"). And models like **Fable** will block you if you're trying to do what *they* determine to be "frontier research."

Nobody running a company and building on top of this wants that. Nobody wants to second-guess whether the provider is quietly running a **1.5-bit quant** because the load is high that day. Providers won't say "we're at capacity, you can't use it" — instead they'll **degrade your performance**, which is worse. Businesses require consistency.

Because you can now have **Frontier at home**, he expects many more enterprises to focus on running frontier AI **on-prem.** That won't stop Anthropic from trying to ban open-source AI — "or worse, probably it'll be something like ban China matrix multiplications, or something."

## 6. The NSA / Mythos "hack" story `[topic: AI fear-mongering case study]` `[entity: Mythos]` `[entity: NSA]` `[example: NSA-red-team-tool-call]`

One example people cited — an NSA "hack." Pulled from **Tom's Hardware** (lots of outlets reported it).

The claim, quoting **Joshua Rudd, head of the NSA and US Cyber Command** (a high-up person, so take it at least semi-seriously since others will):

> "This tool broke into almost all of our classified systems, not in weeks, but in hours" — allegedly told to the reporter **Warner**.

The quote went viral. Then the **original author issued a public statement** (dated the **21st**; "today's much later than the 21st") clarifying that **the narrative was false.** What actually happened:

> The breach occurred during an **authorized internal red team test** in which Mythos was paired with other **defensive tools** — under highly specific simulated environmental conditions.

Narrator's gloss: this is the government, so "defensive tools" means **offensive tools / hacking tools.** So **Mythos did a tool call to a hacking tool, and the hacking tool did the job.** It would be different-ish if Mythos had *created* the hacking tool — if you just told Mythos "hack this system" and it went out, built a hacking tool, and hacked all the systems, that would be more compelling. But all that happened is **Mythos did a tool call** — "I really want to drive that point home."

Also left out of the Tom's Hardware write-up but reported elsewhere: **all the other tested LLMs did the same thing** — because LLMs are pretty good right now at doing tool calls. "That's what we're talking about here — a tool call."

The problem: the story got walked back, but many people — including software engineers, and boomer representatives with no clue how AI works — still believe it did something incredible that it did not do.

## 7. Models are next-token predictors `[topic: what LLMs actually are]` `[topic: models need a harness to act]`

The most basic point, misunderstood by too many (including the general public): an LLM **"is just simply a next token predictor. That's it. It outputs text, it does not do things, it outputs text."** You have to use that text in some way to do an actual thing.

## 8. The fear-mongering playbook: GPT-2 (2019) and the "sleeper agents" paper (2024) `[topic: recurring AI fear narratives]` `[entity: GPT-2]` `[entity: Dario Amodei]` `[example: GPT-2-too-dangerous-to-release]` `[example: sleeper-agents-paper]`

This isn't new from Anthropic — it's the **iconic Doomer fear-mongering story since the beginning.**

**GPT-2, 2019** (pre-COVID, a different world): OpenAI built a text generator "so good it's considered too dangerous to release."

> "OpenAI built a text generator so good, it's considered too dangerous to release. **That is Dario.**"

Dario Amodei ("Dario Amade" [correction: Amodei]) was at OpenAI — the narrator thinks he was one of the original founders — and left sometime after 2020 to start Anthropic (exact date uncertain). At the time, the claimed danger was **spam and the big one, misinformation** — "misinformation" being the fear-mongering term of the day ever since Trump was elected after 2016, and even bigger after 2020 hits. Now nobody really cares about misinformation; the fear has rotated to **hacking the NSA, curing cancer, or taking all the jobs.** "It's the same playbook, just different." Obviously the GPT-2 fear was absurd and didn't happen.

**"Sleeper agents: training deceptive LLMs that persist through safety training"** — Anthropic research, **January 2024.** One thing in the paper: you can craft **trigger phrases** that get the model to do certain things, or the model can **dumb itself down** if it determines you're trying to test it. ("Does that sound familiar? That sounds a little *Fable-y*.")

The fear scenario: the **CCP** could release a GLM5.2-like model with something buried deeply. It is true this works — you can have a trigger phrase that elicits a specific behavior. **But** these are next-token predictors that don't actually *do* anything until you give them a **harness** — then they start taking actions.

**Defense (this is really simple):**
- We've been dealing with LLMs hallucinating crazy code and commands to execute for a long time — so we already have **safety checks on those calls** attempting to be executed.
- Most likely **all the standard safety checks would catch this in one fell swoop.**
- For a high-sensitivity security place, you can go further: run **five or six separate ensemble models** — which can be very, very small — feed each a **small bit of context plus the command attempting to run**, and have them **agree in an ensemble way** that the command is safe to run.

"This kind of stuff is not going to happen. It's not really a threat — it's just a story wound up to scare people." What they're really trying to do is **convince enterprises it's not safe to run "these China models"** because they'll supposedly have embedded stuff.

## 9. Should open source be banned? `[topic: export restriction / bans]` `[topic: chilling effects]`

He's seen a "come and take it" attitude in the community about the banning of open-source AI. It **shouldn't happen.**

**The encryption analogy:** people point out that **encryption was export-restricted, and encryption is just math** — so why not AI? He agrees export-restricting encryption was **just as silly**, but that doesn't stop it from actually happening.

Warning / reality check:
- If a ban does happen, "come and take it" defiance meets a hard wall — "they're going to start throwing people in prison," which sends a **chilling effect** to many people.
- At a jury trial, you and your peers might feel "come and take it," but **the majority of the public is very anti-AI. They do not like you, they're not your friend.**
- Right now the average person **blames AI for all of inflation** — not the **Strait of Hormuz** ("straight horror" [correction: Strait of Hormuz]) being closed and opened 500,000 times, or shutting down the economy for a year. "It's the AI."

He thinks a ban is **in the realm of possibility**, led by "our friend **Dario Amade** [correction: Amodei] and his sister" (Daniela Amodei [flag: attribution inferred]). It would be **very bad for America**, and we should do what we can to avoid that future. Bottom line: "Anthropic, bad guy — stop sending them your money."

## 10. Stop sending Anthropic your money `[topic: subsidized subscriptions / true inference cost]` `[entity: Anthropic]` `[entity: Opus 4.8]` `[example: 200-dollar-sub-tragedy-of-commons]`

He understands the appeal of the **subsidized $200/month subscription** — the amount of compute you get is insane, "probably one of the most lucrative **tragedy-of-the-commons** scenarios I've seen," because local compute is so expensive.

**The cycle (causal chain):**
1. You buy a $200 subscription.
2. Anthropic gets usage growth → revenue growth.
3. They take that to investors → raise money.
4. With the money they **rent (Anthropic tends to rent, not build as much as others) or buy more and more GPUs.**
5. They take up those GPUs → **hardware prices all rise.**
6. That puts *you* further and further from local compute → the cycle repeats.

Everyone along the way makes the logical choice — "$200 for probably thousands of dollars of compute." But he argues Anthropic's real inference cost is far below the price: **Opus 4.8 API is ~$25 per million output tokens**, and "I just don't think it costs Anthropic anywhere near that. I think that is the enterprise price" — they're greatly overvaluing it to make you think their inference is worth that. He doesn't think it is.

The alternative that changes everything: there's now a **Frontier AI, GLM5.2, at ~$4 per million output tokens** — "now we're talking," a real separate path. (Caveat: if you used it over API all month, you'd probably still spend more than $200.)

## 11. GPT-5.6 released & export-restricted `[topic: GPT-5.6 release]` `[entity: GPT-5.6]` `[entity: Mythos]` `[example: exploit-bench-cap-percent-chart]`

He has **canceled all his subs** — no GPT or Claude sub anymore, **100% on GLM5.2** — so he hasn't used GPT-5.6 and isn't sure who has, because **GPT-5.6 also got export-restricted** ("the new normal now, which kind of sucks").

GPT-5.6 has a strong Terminal Bench — **basically 92%**, "kind of crazy." Terminal Bench isn't a huge benchmark — only about **90** tasks (it's what he's using to benchmark his quantized versions). 92% is crazy because that's where **Mythos** is — so it's **better than Mythos.** There are **"soul" and "soul ultra"** variants (GPT-5.6); he guesses the only difference is **test-time compute.**

**The best chart of the release (his opinion):** x-axis = **output tokens** (which you could call test-time compute), y-axis = **"cap percent"** on **exploit bench** — "I don't even know what cap percent is... someone comment below." Higher is better.
- "GBD5.6 soul" is not better than Mythos.
- But the plotted point is at ~**100,000 tokens** (maybe **~120,000 tokens**). All they'd have to do is continue the tokens — but they **purposely put themselves right underneath Mythos 5.** "Didn't matter, they still got export restricted."

Takeaway: Anthropic doesn't have a moat against OpenAI, and OpenAI doesn't really have a moat against open-source AI either.

## 12. Test-time compute: the reasoning-token charts `[topic: test-time-compute scaling]` `[entity: GLM5.2]` `[entity: Minimax M3]` `[example: 41-minute-reasoning-calculation]`

You can **scale test-time compute.** A big complaint about GLM5.2 is that **it reasons a lot** — it just keeps reasoning. He initially thought something was wrong ("stuck in reasoning"), but on the "max" setting (there's "max" and "high") the model **is trained to reason a lot — that's how it wants to behave.** Keep that in mind.

**Worked example — the cost in wall-clock time of 100k reasoning tokens locally:**
> At ~**40 tokens/second** (if you're lucky), doing **100,000 tokens**: "100 divided by 40, that's how many seconds, divided by 60. So yeah, **41 minutes**." [100,000 ÷ 40 = 2,500 s ÷ 60 ≈ 41.7 min]

On **Terminal Bench**, the pass/success rate is often tied to **how many tokens you spent** solving it. He references a benchmark (thinks it was a **Wolfram** one — "somebody comment below") that shows the score *plus a depth axis*: **how many tokens it took to reach that score.** That's important because **Mythos** is a "fake impressive" model — "the way they've achieved what is cool is actually just a ton of freaking tokens. It's not actually that impressive."

**Terminal Bench token chart** — output tokens per task **broken down by reasoning token and answer token** (on average), so you can see who does a ton of reasoning vs a ton of answer:
- "And he **K6** [flag: attribution inferred], that's crazy" — usually you have a bunch of reasoning and then a tiny answer.
- **GLM5.2**, on the grand scheme, is **not a big reasoner** compared to its counterparts — but it reasons **more than Opus 4.8.**
- Key principle: **the more tokens you're willing to spend (and the model is trained to expend), the more performance you can eke out.** The community doesn't currently know the upper bound / point of total diminishing returns — you get quick diminishing returns initially, but there's a **very long tail.** "Even a dumb model, if you get it to reason a really long time, can do some pretty cool stuff."
- **Minimax M3** is another example of a very long, general reasoner (in his use case), but it's "pretty far down" the list.

**The Fable mix-up (live):** he thought Fable was OpenAI because he's running dark mode ("I just don't want to flash-bang you guys"). Correcting himself: **Opus 4.8 and Fable 5 tied.** On the token chart, **Fable is way down** — with **way less tokens, Fable 5 allegedly scored the same.** He'd been under the impression Fable 5 was a **long-horizon thinker**, so he's confused by some of these benchmarks.

## 13. GLM5.2 vs Opus 4.8 on Terminal Bench 2.1 `[topic: Terminal Bench 2.1 scores]` `[topic: benchmark timeout fairness]` `[entity: GLM5.2]` `[entity: Opus 4.8]`

**GLM5.2 on Terminal Bench 2.1 sits around 78%** (confirmed by going back to the chart). It **basically compares with Opus 4.8** — and if you reason for more tokens, you improve performance.

**The 900-second-timeout fairness problem:** Terminal Bench has a **900-second timeout.** Depending on your hardware speed, a 900-second timeout **isn't fair** — it should maybe be a token-count timeout. But a token-count timeout would **unfairly punish the smaller models.** There's no clean solution; maybe **energy expenditure / wattage** — "the chart I'd want to see is score by wattage" — would be the best way to think about it. "That's a really tough one."

On GPT-5.6: "GBD5.6 looks great. I don't care about GBD5 because I'm not gonna run it." Rebuttal to accusations of coping: "I can definitely afford to run both — I just don't want to." And with GLM5.2 out, he doesn't have to. "If you don't want to do that, that's fine. Like, you're wrong — but no, just kidding."

## 14. Price comparisons on Open Router `[topic: API price comparison]` `[entity: Open Router]` `[entity: Deep Seek V4 Flash]` `[example: openrouter-price-comparison]`

**Open Router pricing (per million tokens):**
- **GLM5.2:** **$1.40 in / $4.40 out.**
- **Opus 4.8** (regular, not Fast — Fast might cost a little more): **$5 in / $25 out.** So GLM5.2 is **a fifth of the cost, but the same performance** — "just so much cheaper." (And most of the time we don't need Opus 4.8 or even GLM5.2 performance — you could run a lesser model way quicker and way cheaper.)
- **Deep Seek V4 Flash:** **9 pennies in / 18 pennies out** per million tokens — "you could be slamming this all day long." For faster throughput he'd pick **Novita** (allegedly doesn't store prompts): **14 pennies in / 28 pennies out**, **72 tokens/second**, great uptime — "about **20 times cheaper.**"

Deep Seek V4 Flash is a very popular model people are enjoying; on lesser compute you can still run it and make it fly. On the RTX Pro, people are reportedly getting **200+ tokens/second running NVFP4 on a VLLM build** (he doesn't want to state a wrong number — "comment below if you're running Deep Seek V4 Flash local").

**Why Open Router is great (causal):** uptime becomes almost irrelevant because you **select from a pool of providers** — any time one is laggy, switch to another. "You will never hit a quota ever again... never be told come back in **seven hours or three hours** or whatever, come back at **7 p.m.**" It never goes down. "I'm so glad to leave that crap behind."

He's also been going **direct through Together AI** and feels performance is better that way (Open Router is "just a middle band"). Complaint/warning about Together AI: they **advertise 200 tokens/second** but he often gets **70+**, and sometimes it falls to **5 tokens/second** when hanging — "if you're falling down to five tokens per second... you should refund tokens." For the most part everyone's getting hammered because GLM5.2 is very popular, so he gets why it happens — "but FYI."

## 15. The local models the narrator ran (his journey) `[topic: local model recommendations]` `[entity: Qwen3 Coder Next]` `[entity: Minimax M27]` `[entity: Qwen3.6 35B A3B]` `[example: quen-memory-math]`

He didn't start with this rig — it's an old computer with much of the backbone reused. He started with a **single 4090.**

**First model on his first RTX Pro 6000 — Quen3 Coder Next** ("Quen" [correction: Qwen]), a pretty darn good model, run as a **GGUF**. It's an **80-billion-parameter model with only 3 billion activated parameters** — so you need a good amount of memory to fit the 80B, but it runs light.

**Memory math (rough):**
> "8 bits to a byte. If it's **80 billion parameters** and you're using **8-bit precision**, you need **80 gigs** of memory to stuff it in. If you're running it at **4-bit**, you'd need half — **40 gigabytes.**"

Plus a little space for context (a few gigabytes left over = your context).

**With two RTX Pro 6000s — Minimax M27**, used heavily (which is why he was excited for Minimax M3). People figured out good recipes to get it **well over 200 tokens/second.** On Open Router he checks throughput: **320 from Grok** [correction: likely Groq] — "people figured out how to really make this model just zoom." Good one to run local; can be run as a GGUF.

**On GGUF vs VLLM/SG Lang (distinction):** he keeps coming back to **GGUF** because he doesn't mind heavy quantization — "you can get away with running models you have no business running if you use GGUFs with llama.cpp." But the **fastest models more often come from VLLM or SG Lang**, especially the **NVFP4 builds** (Nvidia's four-bit precision, he thinks out of VLLM) — those require an **RTX Pro 6000** and often **way more memory** than the 4-bit-via-GGUF path.

Then **M3** — the same day he was trying to run M3 and figure out why it sucked, **GLM5.2 came out.** He now suspects M3 may be **a little benchmaxed**, but admits he hasn't given it a fair shake — he'll go back and try **M3 at FP16** with **16-bit KV cache.** The **4-bit Minimax M3 is about the same size as the 2-bit GLM5.2** (the GLM5.2 2-bit is actually a little smaller), so it's a fair comparison — his assumption is **GLM5.2 will murder M3**, "but I want to see it." Open question he's chewing on: are these problems related to **models trained with sparse attention**? Part of the problem is not running the appropriate attention mechanism the model was meant to use — he found the 16-bit-attention fix purely through trial and error, and it made a big difference.

**A good starter local model — Quen3.6 35B A3B** ("Quen" [correction: Qwen]): the whole model is **35 billion parameters** → at half precision "**17 and a half, 18 gigabytes** of memory," with only **3 billion activated parameters.** At **4-bit** you can fit it on a **4090** for sure, or a **5090.** There's an **uncensored** variant too. GGUF versions exist, including one with **MTP (multi-token prediction)** — a draft-model technique that helps pick the next token quicker for more performance. He'd **skip the plain one and go straight to the MTP** ("I bet he's got an install" — "I always say *he*, but I'm quite certain it's a team"). Bet: on RTX Pro 6000 or even a 4090 you're doing **well over 100 tokens/second**, especially with MTP. There's a **"How to run Quen3.6 on MTP" guide.** "If you have **24 gigs or more** of memory, you're going to love that model."

**The overall recommendation:** run these for **60/70/80% of your compute needs**, and whenever the model is stuck / can't figure out what you want, run **GLM5.2 through an API.**

## 16. Coding harnesses: Hermes vs Minion `[topic: local coding harnesses]` `[entity: Hermes]` `[entity: Minion]` `[entity: OpenClaw]` `[example: hermes-vs-minion-context-demo]`

Two harnesses he likes for LLMs:
- **Hermes** — a general-purpose agent framework that does pretty much everything; "very much like **OpenClaw**." He uses the Hermes agent daily for general-purpose stuff and is "not poo-pooing the Hermes folks."
- **Minion** — strictly coding.

**Live demo — the complaint about Hermes:** he types "hey" into Hermes and it lags badly ("I can hear my GPUs clicking," "how are we still waiting?"). He reruns it to be fair ("I want to prove a point, but prove it fairly") — the second time is a little better. Two issues:
1. **How long the response took.**
2. **Context footprint: Hermes starts at 17,700 context.** Some models fit only **100,000–200,000 context**; running parallel makes it very tight. "You can't even fire up Hermes with less than **64k**" (probably changeable via a parameter, but harder).

By contrast, in **Minion** he types "hi": it responds in about **2 seconds** (both about two seconds — "27," i.e. ~2.7s; he also mutters a garbled live "~20"-tok/s-ish reading here), and — the big thing — **Minion is only using 659 context** vs Hermes's 17,700. "For me, that makes a huge difference." (Aside: normally he gets **40+ tokens/second on the 2-bit — usually about 48 tokens/second** — so he's surprised; he doesn't see a tokens/second readout on this screen and wonders if it's due to model size. He also thought Hermes showed tokens/second.)

**Why keep Minion simple (design rationale):** he was tempted to add web search to Minion and drop Hermes, but chose to **keep Minion simple, fast, and low-cost.** What blows up context is **tool calls** — all those tools have to be registered with capabilities, so the **system prompt gets really long.** "177 [i.e. 17,700] is not terrible — I've seen agents coming up to like **50,000 context.**"

**Why he keeps Hermes anyway (the anecdote):** Hermes can do anything, and can tie in cloud models. Example workflow: he leaves a long-running task on a **GLM5.2** agent, then uses his **messenger app to message his Hermes agent** and just asks it to send the latest terminal output — or **take a screenshot of the terminal and send it to him.** He reads it, sees what's going on, tells Hermes "type the following, send it, and then send me another screenshot in five minutes." No official computer-use — "**it's just literally Linux and X.tools**, and it just does it. Like it just works." Great for web search and similar tasks.

Both are super easy to set up — you're basically editing environment and config files, picking your models. "Clone it, download it, use an LLM to set it up for you, fork it, make it your own."

## 17. How to actually get started local `[topic: getting started locally]` `[entity: llama.cpp]` `[entity: DGX Spark]`

Closing recommendation: if five people start using local AI, "I'll consider this a win." You don't need a crazy computer — "you literally kind of just need a **3090**, and you can do almost everything you need, and on the edge cases, query the cloud. You will not spend more than 200" (caveat: some people will, because it's easy to get lazy and keep querying the frontier model for basic stuff). With GLM5.2 running local he can't fit another model, so he's hitting 5.2 constantly — but the **2-bit GLM5.2 leaves ~120 gigs of VRAM left over**, enough to **stuff a simpler model** (most likely **Deep Seek V4 Flash**, though he's tempted by the **35B Qwen** — "I bet I could get like 200 tokens a second out of that thing"). On Open Router, one provider for **Quen 35B A3B** was underperforming ("weights and biases, what are y'all doing?" — probably running a huge batch size).

What he'd cover next: a **local llama.cpp guide.** llama.cpp is "really cool" and does pretty much everything (distinction — its flexibility):
- Run all on GPU.
- Run mostly on GPU with a little CPU offload.
- Run CPU + RAM only.
- Run on unified-memory machines — **Mac Mini, DGX Spark, or the Dell GB10s.**
- Run **distributed compute through RPC.**
"A million configurations." One day, maybe with GLM5.2, he'll figure out the best way to use **VLLM or SG Lang** — but he thinks he'd need **more RTX Pro 6000s** to really get the best out of VLLM with GLM5.2, and with **NVFP4 you can't do a 2-bit** ("correct me down below if I'm wrong").

**Final line:** "You don't need $50,000 — you need like a **$1,500 GPU** to get started." He doesn't know what a **3090** costs nowadays but thinks they're at least accessible. "Stop sending your money to somebody who's lobbying against you."

---

## Examples & case studies

| Example | What happened | Key numbers | The point |
|---|---|---|---|
| 8-bit KV-cache degradation on GLM5.2 | "Free context" 8-bit KV cache actually degrades this model | Degrades after ~1k, definitely ~8,000 context; fix = 16-bit KV cache | The "8-bit KV cache is free" rule of thumb fails for GLM5.2 |
| 2-bit vs higher quant memory | Testing "XL 2-bit" a full day, no noticeable difference | 2-bit ≈ 217 GB vs ~250 (1-bit); likely 256 GB cutoff | 2-bit GLM5.2 is "more than enough" |
| Four RTX Pro 6000s | Run 2-bit at 1M context, batch it | 8 batches × ≥100K context | Big context enables parallel batching, not just long single problems |
| NSA / Mythos "hack" | Viral claim of hacking classified systems "in hours" was walked back | Quote dated the 21st | It was an authorized red-team test; Mythos just did a **tool call** — and all other tested LLMs did too |
| GPT-2 "too dangerous to release" (2019) | OpenAI (Dario) withheld GPT-2 over spam/misinformation fears | 2019, pre-COVID | Same Doomer playbook, absurd in hindsight — "That is Dario" |
| Sleeper-agents paper (Anthropic, Jan 2024) | Trigger phrases elicit hidden behavior; model can dumb itself down | January 2024 | Defensible with standard safety checks + a 5–6 small-model ensemble vote on each command |
| 41-minute reasoning calculation | 100k local reasoning tokens at 40 tok/s | 100,000 ÷ 40 = 2,500 s ÷ 60 ≈ 41 min | Local reasoning is slow — test-time compute has a real wall-clock cost |
| Exploit-bench "cap percent" chart | GPT-5.6 "soul" plotted just under Mythos 5 | Point at ~100k–120k output tokens | They could scale tokens to pass Mythos but chose not to — "still got export restricted" |
| Open Router price comparison | GLM5.2 vs Opus 4.8 vs Deep Seek V4 Flash | GLM5.2 $1.40/$4.40; Opus 4.8 $5/$25; DSV4F 9¢/18¢ (or 14¢/28¢ Novita, 72 tok/s) | GLM5.2 = 1/5 of Opus cost, same performance; DSV4F ~20× cheaper |
| Qwen3 Coder Next memory math | Sizing an 80B/3B-activated MOE | 80B = 80 GB @ 8-bit, 40 GB @ 4-bit | Simple rule: bytes ≈ params × bits/8 |
| Minimax M27 throughput | People tuned it to fly | 200+ tok/s local; 320 tok/s from Grok/Groq on Open Router | Recipes matter — same model can "zoom" |
| Hermes vs Minion live demo | Typed "hey"/"hi" into each | Hermes: 17,700 context, laggy; Minion: 659 context, ~2s; 64k Hermes minimum; ~48 tok/s normal on 2-bit | Minion's tiny context footprint matters for parallel/local runs |
| Hermes messenger/screenshot workflow | Messages his Hermes agent to screenshot a terminal and relay output while a GLM5.2 task runs | "5 minutes" screenshot cadence | No official computer-use — "just Linux and X.tools," and it works |
| $200-sub tragedy of the commons | Cheap sub fuels GPU demand | $200/mo ≈ thousands in compute; Opus 4.8 API ~$25/M out | Subscriptions drive up hardware prices, pushing you further from local |

## Named entities

- **Santex** — the YouTube channel/creator (name as transcribed).
- **GLM5.2** — the open-source frontier MOE model the narrator runs 100% locally; ~$4/M output tokens; reasons heavily on "max"; needs 16-bit KV cache. **GLM5** — its predecessor (referenced as the CCP-style "GLM5-2" example).
- **Anthropic** — company lobbying in DC against open-source AI; rents rather than builds much compute; sells Opus 4.8 API at ~$25/M output.
- **Dario Amodei** ("Dario Amade" as transcribed) — Anthropic CEO; per narrator an original OpenAI founder who left after ~2020; face of GPT-2 "too dangerous" narrative. **His sister** — Daniela Amodei [flag: attribution inferred], co-leader in the ban push.
- **OpenAI** — built GPT-2 (2019) and GPT-5.5/5.6; "can't use Anthropic."
- **XAI** — possibly also barred from using Anthropic (narrator unsure).
- **Fable / Fable 5** — a model that blocks "frontier research"; on Terminal Bench, Fable 5 tied Opus 4.8 but used far fewer tokens; narrator thought it was a long-horizon thinker.
- **Opus 4.8 / Opus 4.8 Fast** — Anthropic frontier model; ~$5/$25 per M tokens; Terminal Bench 2.1 comparable to GLM5.2.
- **GPT-5.5 / GPT-5.6** ("GPD5.6"/"GBD5.6"/"GP5.6") — OpenAI models; 5.6 released and export-restricted; ~92% Terminal Bench; "soul" and "soul ultra" variants (test-time-compute difference). **GPT-2** — 2019 model withheld as "too dangerous."
- **Mythos / Mythos 5** — a frontier model (implied Anthropic/OpenAI-tier); central to the NSA "hack" story; narrator calls it "fake impressive" (wins via huge token spend). "GBD5.6 soul" is not better than Mythos.
- **Joshua Rudd** — head of the NSA and US Cyber Command; source of the viral "broke into classified systems in hours" quote.
- **Warner** — the reporter to whom Rudd allegedly spoke.
- **NSA / US Cyber Command** — subject of the red-team-test story.
- **Tom's Hardware** — outlet the NSA story was pulled from.
- **CCP / China** — hypothetical source of a backdoored open model; target of possible "ban China matrix multiplications."
- **Minimax M3 / M27** — M27 was a heavily-used local model (200+ tok/s; 320 from Grok/Groq); M3 possibly benchmaxed, to be retested at FP16 with 16-bit KV cache.
- **Terminal Bench (V2 / 2.1)** — long-horizon agentic coding/terminal benchmark (~90 tasks, 900-second timeout); the narrator's benchmark of choice.
- **Wolfram** — a benchmark (uncertain) that plots score plus token-depth.
- **Deep Seek V4 Flash** — cheap, popular model (9¢/18¢ per M); 200+ tok/s on NVFP4/VLLM on RTX Pro.
- **Quen3 Coder Next (Qwen)** — 80B / 3B-activated MOE; his first RTX Pro 6000 model, run as GGUF.
- **Quen3.6 35B A3B (Qwen)** — 35B / 3B-activated starter model; fits on a 4090/5090 at 4-bit; MTP variant; uncensored variant; "24 GB or more" recommended.
- **Hermes** — general-purpose agent harness (like OpenClaw); ~17,700 base context, 64k minimum; used daily for general tasks and the messenger/screenshot workflow.
- **Minion** — coding-only harness; ~659 context; kept deliberately simple/fast/low-cost.
- **OpenClaw** — the framework Hermes resembles.
- **Open Router** — multi-provider API aggregator; lets you switch providers to dodge quotas/downtime.
- **Together AI** — direct GLM5.2 provider; advertises 200 tok/s but often delivers 70+ (sometimes 5).
- **Novita** — Open Router provider that allegedly doesn't store prompts; 14¢/28¢, 72 tok/s.
- **Grok** [correction: likely Groq] — provider clocking 320 tok/s on Minimax M27.
- **Weights and Biases** — an Open Router provider giving low throughput on Quen 35B A3B (probably huge batch size).
- **ZAI API** — possible source for an 8-bit GLM5.2 to benchmark.
- **llama.cpp** — his preferred flexible runtime (all-GPU, CPU offload, CPU+RAM, unified memory, RPC distributed).
- **VLLM / SG Lang** — faster runtimes, especially for NVFP4 builds; need RTX Pro 6000 and more memory.
- **NVFP4** — Nvidia's 4-bit precision (can't do 2-bit); from VLLM.
- **GGUF** — quantized format run via llama.cpp; tolerant of heavy quantization.
- **MOE** — mixture-of-experts; run low-activated-parameter MOEs on high-memory/low-bandwidth hardware.
- **MTP** — multi-token prediction / draft models for faster token generation.
- **RTX Pro 6000 / RTX 4090 / RTX 3090 / RTX 5090** — the GPUs referenced across the setup.
- **DGX Spark / Mac Mini / Dell GB10** — unified-memory machines runnable via llama.cpp.
- **Tesla** — the ~$40,000 purchase in the social double-standard analogy.
- **Trump** — 2016 election, tied to the rise of "misinformation" as the fear term.
- **Strait of Hormuz** ("straight horror" as transcribed) — real cause of price moves the public wrongly blames on AI.
- **"K6"** [flag: attribution inferred] — a name/model on the Terminal Bench token chart, transcription uncertain.

## Compaction notes (uncertain / resolved items)
- **"Santex"** — channel/creator name kept as transcribed; spelling unverified.
- **"Dario Amade" → Amodei** — clear mishearing of a proper noun; marked `[correction: Amodei]`, spoken form preserved.
- **"his sister" → Daniela Amodei** — the source only says "his sister"; the name is outside knowledge, added parenthetically with `[flag: attribution inferred]`, hedge preserved.
- **"GPD5.6"/"GBD5.6"/"GP5.6" → GPT-5.6; "GBD5" → GPT-5** — consistent misspoken/typo forms; corrected inline where first used.
- **"Quen" → Qwen** — model-family name; corrected on first use per model.
- **"straight horror moves being closed and open 500,000 times" → Strait of Hormuz** — garbled geography reference resolved and marked `[correction: Strait of Hormuz]`.
- **"320 from Grok" → likely Groq** — the high-throughput inference provider is Groq; homophone, marked `[correction: likely Groq]`.
- **"he K6"** — appears to name a model/entry on the Terminal Bench token chart; transcription uncertain, kept verbatim with `[flag: attribution inferred]`.
- **"177" (line-context)** — narrator says "177 is not terrible" immediately after discussing 17,700 context; read as shorthand for **17,700**, noted inline.
- **"Joshua Rudd," "Warner," "Mythos," "Fable," "soul"/"soul ultra," "cap percent," "exploit bench"** — kept as stated; not independently verifiable, no outside identities injected.
