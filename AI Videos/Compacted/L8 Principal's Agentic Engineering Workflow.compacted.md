# An L8 Principal Engineer's Full Agentic Engineering Workflow (Terminal-Centric, Agent-Agnostic)

## Metadata
- **Source:** Kun (former L8 principal engineer; worked at Meta, Microsoft, and Atlassian), YouTube walkthrough video
- **Participants/speakers:** Single narrator (Kun)
- **Original format:** Transcript
- **Content type:** Tutorial / workflow walkthrough (agentic engineering)
- **Key topics:** Terminal-centric agentic engineering workflow, agent harnesses, memory files & skills, voice input for prompting, tool efficiency (CLI vs MCP), AI-assisted planning/review/testing pipelines, parallel agent orchestration, long-running agent loops, git work trees, manager-of-agents ("captain") mindset
- **Named entities:** Kun (speaker); Meta; Microsoft; Atlassian; Bing Search Engine; Windows; Facebook games; WezTerm [heard as "West Term"]; Wez [heard as "Wes"]; Rosé Pine Moon [heard as "RosePy Moon"]; "chalk" (color scheme); Tmux; Neovim [heard as "Neil Vim" / "Neo Vim"]; Vim; Claude / Claude Code [heard as "Cloud"/"Cloud Code"]; Anthropic; Codex CLI [heard as "Codex COI"]; Rust; Pi (coding agent); opencode [heard as "open code"]; agents.md (memory file); CLAUDE.md / Claude.md; opinions.md; Hybit [AI Twitter app; also heard as "hybrid"/"Hybit 2"]; SkillCreator (skill by Anthropic); npx skills CLI (from Vercel); Andrej Karpathy [heard as "Andre Caparthy"/"Andre Capati"] Skills repo; programbench; GitHub; GitHub MCP server; Stanford (paper); Dario (Dario Amodei, Anthropic CEO); Open Super Whisper; Whisper model; Axie (tool/format, incl. GitHub Axie, Chrome DevTools Axie, Lavish Axie); Axie.md (catalog site); Lavish / Lavish editor; No Mistakes (pipeline); Goodnight Have Fun (tool); slash /goal command (in Codex and Claude Code); Treehouse (tool); First Mate (tool); npm
- **Concepts/frameworks introduced:** Captain-and-crew metaphor (captain = you, crewmates = agents, first mate = orchestrator); agent-agnostic workflow; global vs project-level memory files; skills with progressive disclosure; converting conditional memory into skills; CLI-over-MCP tool efficiency; Axie (token-efficient agent CLIs); Lavish (visual HTML-artifact planning editor); No Mistakes (first-pass-code → clean-PR pipeline); risk-based review (skip diff review for low-risk changes); Goodnight Have Fun (long-running looped tasks); git work trees; Treehouse (work-tree lifecycle manager); First Mate (agent that manages other agents)

## Contents
- **Intro & credentials** — who Kun is, output volume, why he made this video, and the five "chapters."
- **Level 1 — Assemble the ship (core setup):** why terminal, WezTerm, Tmux, Neovim.
- **Level 2 — Recruit & ramp up crewmates:** agent harnesses, memory files, skills.
- **Level 3 — Working with a single crewmate:** voice input, tool efficiency (Axie), Lavish planning, No Mistakes review pipeline, Goodnight Have Fun long-running loops.
- **Level 4 — Multiple crewmates in parallel:** git work trees and Treehouse.
- **Level 5 — Recruit a First Mate:** an orchestrator agent that manages the crew; the captain mindset shift.
- **Examples & case studies** — index of concrete demos.
- **Named entities** — full roster with roles.

## Intro & credentials `[topic: speaker background and video framing]` `[entity: Kun]` `[entity: Meta]` `[entity: Microsoft]` `[entity: Atlassian]`
This is a full walkthrough of the speaker's agentic engineering workflow. His name is Kun. He was previously an L8 principal engineer and worked at Meta, Microsoft, and Atlassian on many large-scale systems like the Bing Search Engine, Windows, and Facebook games.

In the recent couple of years he has been building frontier coding agents at Atlassian and helped many engineering teams figure out how to use them effectively. He has been building heavily with agents himself and shipping **40 to 50 PRs almost every day, sometimes more** — all well tested and shipped to production, "not those Minecraft demos you see people vibe code on social media." He has shaped his workflow to be both highly productive and enjoyable.

Many people recently asked what it looks like. He debated whether to make this a paid course "because it does have that level of value," but decided to share it freely because he wants to stay focused on building products as his main business.

It is a long video because he walks through many fundamental concepts of agentic engineering — not only how he does it, but also the why and how things really work under the hood. "These are not gimmicks that look cool but can't actually be used for real work." Goal for the viewer: "feel like a captain that can sail a large ship with a crew of agents working for you, and do so in a stress-free and satisfying way."

**The five chapters:**
1. Assembling our ship — the core setup.
2. Recruiting and ramping up crewmates with the right usage of memory and skills.
3. Working with a single crewmate effectively.
4. Upgrading to working with multiple crewmates all at the same time.
5. Recruiting a first mate that manages a lot of the overhead so you can stay focused on the big picture as a captain.

## Level 1 — Assemble the ship: terminal-centric setup `[topic: why terminal over GUI]` `[entity: WezTerm]` `[entity: Tmux]` `[entity: Neovim]`

### Why the terminal (two real reasons)
Kun does almost everything in his terminal. Many people say the graphical user interface (GUI) is better — it allows richer interactions and better visuals — but he thinks he can convince you "terminal is not quite dead yet." Two reasons:

1. **Hands almost never leave the keyboard.** This is a bigger deal than most people think: when your hands stay on the keyboard, you stay in the flow. If you have to move your hand to the mouse every couple of seconds, it breaks the flow and forces your brain to context switch. Some GUI apps have great keybinds that let you do most things with the keyboard, but that's just not the primary interaction paradigm for GUI apps, and it's hard to build the discipline of hands-on-keyboard when every once in a while you still have to use the mouse. Terminal apps, on the other hand, are all designed for the keyboard, so there's no reason for your hands to move anywhere else.
2. **Exact same workflow everywhere, even on his phone.**

Caveat: "if you really don't like the terminal, that's okay too." The video is designed to be more about the fundamental concepts behind agentic engineering than the mechanics, so most of what he covers should be applicable to GUI-based workflows as well.

### Terminal emulator: WezTerm `[example: WezTerm config hot-reload]`
The terminal emulator shown is **WezTerm [correction: transcribed "West Term"]**, a high-performance terminal emulator built by a guy named **Wez [correction: transcribed "Wes"]**. It has **26k GitHub stars** and has existed for many years. Two reasons he likes it:

1. **Truly cross-platform** — "pretty much the only terminal emulator I can find that can work on Windows exactly the same way it works on Mac and Linux." He mostly works on Mac now, but it was a big lifesaver when he worked for Microsoft and was forced to use Windows for work.
2. **Highly customizable** — you can write Lua scripts to configure pretty much everything. His config lives in his dotfiles in a file called "WezTerm." You can set conditions and write various kinds of logic to make the config very dynamic and flexible.

Demo: changing the color scheme to **chalk** triggers an instant **hot reload** ("super handy"). He prefers **Rosé Pine Moon [correction: transcribed "RosePy Moon"]** and switches back to it — "I can't use anything else."

### Terminal multiplexer: Tmux `[example: Tmux panes, windows, persistent sessions]`
Inside WezTerm he runs **Tmux** ("short for terminal multiplexer"). Typing a command starts a Tmux session; once inside, not much is different except a status bar at the top showing some information, and you still get a shell where you can type commands. Capabilities:

- **Split the terminal into multiple panes**, as many as you like — e.g. spin up an agent in one pane, an editor in another, and still keep a pane to yourself to run commands.
- **Multiple tabs (also called "windows" in Tmux)** — very useful for running multiple agent sessions in parallel.
- **Persistent sessions in the Tmux server** — a keyboard shortcut detaches from Tmux (back to the normal shell, no status bar); relaunching Tmux returns to the exact same state to continue work.
- **Connect to the same session from another device** — like a laptop or phone. "That's a real game changer that's very hard to replicate without this terminal-centric workflow."

Note: a default Tmux install does NOT have the shown experience (tab bar, metadata) — you'll need to configure and customize it. His tmux config is mostly keybinds built into muscle memory over many years, plus styling and behaviors. There are many YouTube videos on Tmux configuration. "You are likely [going to] want to spend some time configuring your Tmux for it to look good and work well for you."

### Text editor: Neovim `[example: Vim navigation keystrokes]`
The editor is **Neovim [correction: transcribed "Neil Vim"]** — "basically the modern version of Vim," his favorite text editor. Vim's main purpose is to keep your hands on the keyboard:
- Move the cursor up/down/left/right with keys; scroll up or down.
- Enter **insert mode** to type.
- **Delete the current line:** type **DD** and it's gone; **undo** by typing **U**.
- **Relative line numbers** on the left. Example: current line is **238**; the line above shows **1** (one line above current), and lines below likewise. To jump to a line that says "set environment" which is **11 lines above** the current line, type **11k**.
- With enough muscle memory you navigate much more quickly than using a mouse.
- Plugins with keybinds: **space S** to search/grep the codebase (typing "rows" finds all occurrences of "rows"); **space F** to find files by name (typing "Flake" jumps to the Flake file immediately).

"Working with Vim has a learning curve for sure, but once you get used to it, it just feels really really good... I'm just flying like a bird." He stops "before this turns into a Vim tutorial" — "You can find a lot of great YouTube videos that will help you get started on Vim and become a master" — and offers one last tip: how to exit. "Alright, our ship is ready to sail. But we have no crewmates yet."

## Level 2 — Recruit & ramp up crewmates `[topic: agent harnesses, memory files, skills]` `[entity: Claude Code]` `[entity: Codex CLI]` `[entity: Pi]` `[entity: opencode]`

### The four agent harnesses he uses regularly
As the captain, "we can't do everything by ourselves, we need to bring in agents as our crewmates." He uses four different agent harnesses regularly:

1. **Claude / Claude Code [heard as "Cloud"/"Cloud Code"]** — "basically the only practical choice if you are using the subscription from Anthropic." Generally a pretty good harness; "the most sensible default experience out of the box"; pretty rich feature set. Downside: sometimes a little buggy, and not as customizable as some other options.
2. **Codex CLI [correction: transcribed "Codex COI"]** — written in **Rust**; "you can feel it's a little bit smoother than [Claude] code when you use it." Open source, so on problems you "can often just have [Codex] inspect its own source code and figure out a workaround by itself." A bit lacking in bells and whistles, and not very customizable.
3. **Pi coding agent** — its whole philosophy is to be minimal and highly extensible. Great if you don't want any bloat and like to tinker and make it your own.
4. **opencode [heard as "open code"]** — "a buttery smooth TUI," good integration with pretty much every model. More complete out-of-the-box feature set than Pi. If you want a model-agnostic harness you "can just grab from the shelf and just go, opencode is a pretty good choice."

For the rest of the video he uses **Claude Code** because many people are familiar with it, but he has been "very strict about making my workflow agent agnostic, because the landscape is changing very very fast. Who knows which model or agent will be the best performing one next month?" Everything shown should be applicable regardless of which model or harness you use.

### Memory files `[topic: global vs project-level memory files]` `[entity: agents.md]` `[entity: CLAUDE.md]`
Fresh recruits "have no idea how we run our ship or how we like to work," so onboarding happens mostly two ways: **memory files** and **skills**.

**Types of memory files:** global and project-level.
- The **global memory file for Claude Code** is at one location; every other agent uses the other standard location.
- He runs a command that makes **CLAUDE.md a symbolic link to agents.md**, so "they both exist, but under the hood they point to the same file."

**Global memory file — keep it minimal.** His is only **27 lines**, "because everything in this file gets loaded into the system prompt of every single agent session across all our projects. If we have too much content in this file, it will silently use a lot of our tokens." He mostly writes personal preferences, e.g.:
- **"Never use M-Dash."** "Somehow, AI models are trained to use M-dash by default instead of a plain dash. So now whenever I see M-dash, I just feel like it's robotic." He doesn't like it when an agent writes something for him, like PR descriptions.
- **"When making technical decisions, don't give too much weight to development cost."** `[example: 3D FPS dev-cost estimate]` — Interesting phenomenon: ask a frontier model to *estimate* the development cost of a project (e.g. "build a 3D first-person shooting game that I can play locally with AI enemies. How long do you think that'll take?") and Claude's estimate comes back "in days and weeks and months." But if you ask the agent to *actually build it now*, "I can guarantee it will come back with a playable version in just a few minutes. Because I have done this so many times." **Why the mismatch:** the models were trained from human data, and that's what a typical human developer would give as the estimate. "AI doesn't seem to know it can code much faster than humans yet." So when AI makes technical decisions, it implicitly assumes the development cost for some options is much higher than it actually is. **This biases the model to choose cheap solutions that are often low quality, not scalable, or hard to maintain.** The rule corrects that bias.
- **"When doing bug fixes, always start with reproducing the bug in an end-to-end setting as closely aligned with how an end user would experience it as possible."** "AI models today, by default, like to write unit tests, which are often not sufficient and not really covering the product behaviors we want to guard. I found that leaning into end-to-end testing is a lot more reliable."

He also has "some interesting stuff, like **opinions.md**, which is super useful." That's a slightly different topic he won't detail here, but he has a blog post explaining how it works (linked).

**Project-level memory file.** Demoed in a project called **Hybit** — an AI Twitter app he has been working on. The project-level memory file is typically **Claude.md or agents.md** depending on the agent; he uses the same symbolic-link trick so one file is shared for both Claude and other agents. This file is "a little bit verbose" (he'll probably clean it up). On a high level it holds: context on what the project is, how the repo is laid out, some terminology, how the most important components work, how to do end-to-end testing, and some conventions at the bottom.

It's more verbose than the global file "because this is basically the collective learning of all the agent sessions in this project." **How he builds it:** not by writing everything by hand, but "every time I saw the agent doing something wrong, I would correct it and ask it to remember to not make the same mistake again by storing the learning into this memory file. So over time, our crewmates working on this project get smarter and more experienced." "You don't need any fancy memory system to do that. This markdown file is all it takes."

### Skills & progressive disclosure `[topic: converting conditional memory into skills]` `[entity: SkillCreator]` `[entity: npx skills CLI]` `[script: extract-e2e-into-skill prompt]`
Over time the project memory file tends to get "more and more bloated." One way to reduce its size: **move conditional information that is not always needed into a skill.** Example: the end-to-end testing instruction is only needed if the agent is making changes; if you just ask the agent a question, "this whole section is totally useless and would be wasting tokens." So convert conditionally-useful information from the memory file into skills.

He typically just asks the agent to do this, live prompt:
> "Let's extract the end-to-end testing instructions... in our agents.md file into a project-level skill."

Claude already knew how to do this — what skills mean and how to create them — "but other agent harnesses may not understand how to do that out of the box." To teach your agent to create skills, install a skill called **SkillCreator**, "which was written by Anthropic," via a command. The **`npx skills`** thing is "a [CLI] from Vercel, that is very handy... basically my main tool for installing and managing skills. It supports pretty much any agent." Once installed, the agent can follow the rules and create new skills going forward.

Result of the live run: Claude "removed a large chunk of the content from our agents.md file and moved that into this skill file."

**Progressive disclosure** — a good thing about skills: when the agent starts, "it only loads this tiny description field from your skills into the system prompt to know what these skills do. And only when it actually decides that it needs to use a certain skill, it would then read the rest of this file." This lets you store a lot of knowledge about how to do various things "without blowing up your system prompt and memory file with a ton of content that uses your tokens for every single request, whether the request actually needs those skills or not."

### Warning: don't install random skills from the internet `[topic: skill security and quality]` `[entity: Andrej Karpathy Skills repo]` `[entity: programbench]` `[example: Karpathy-skills benchmark]`
"You should generally avoid installing random skills from the internet, even the ones that have a lot of GitHub stars." Two reasons:

1. **Security.** "These skills can instruct your agent to run pretty much anything on your machine. This is a very risky thing to do because the agent can leak your API keys or even credentials to your bank account to untrusted third parties without you knowing."
2. **Performance.** "Even if we put aside the security problem, some of the skills actually degrade your agent's performance." Example: a repo called **Andre Caparthy Skills [correction: Andrej Karpathy Skills]** [flag: attribution inferred] with **177,000 GitHub stars** — "That's like massive, so it must be really good, right?" He evaluated a skill in that repo with **programbench**, "which tests the agent's ability to build programs end-to-end." **Result: using this skill, the agent will use 5% more tokens while making the results worse.** And "if you look closely, this skill is not even written by Andre Capati [Andrej Karpathy] himself." [flag: attribution inferred]

He's "not here to criticize the author." The point: **"being popular is not the same as actually being good."** "A lot of the skills being widely shared today have not been rigorously evaluated and are typically just some random guy who found something that worked for themselves anecdotally and somehow got it to go viral. Their GitHub stars only tell you how popular they are and not whether they are actually helpful."

**Rule of thumb:** "Do not install any skill from the internet that claims to magically make your agent perform better but hasn't published anything rigorous that proves its claim."

## Level 3 — Working with a single crewmate `[topic: how to talk to and drive one agent]`

### Voice input `[topic: voice prompting]` `[entity: Stanford]` `[entity: Dario]` `[entity: Open Super Whisper]` `[entity: Whisper]` `[example: Stanford speech-vs-typing paper]` `[script: repo-recap voice prompt]`
"The first thing about working with a crewmate is how you talk to them." Kun has "pretty much completely moved to voice input now." Instead of typing, he says:
> "Explain this repo in a concise way and give me a recap of what the recent PRs have been working on."

"There is an actual paper from **Stanford** that seriously compared the efficiency, and basically **talking is three times faster than typing.**" A very big boost in productivity.

Interesting aside from the paper's references: **Dario** (CEO of Anthropic) is cited — "Dario was doing some speech recognition stuff back in **2016**. Now we're using speech recognition technology to talk to [Claude], which is also created by Dario. What a small world."

**Transcription tooling:** the voice input was transcribed **locally** using an app called **Open Super Whisper** — "completely free and open source, which is what I think this type of software should be. It runs the **Whisper model** locally on your machine and do[es] the transcription. And the quality is like really really good."

"This is how I do most of my prompts now. The only case where I fall back to typing is when I need to give the agent a URL or a file path or something like that. Trust me, you don't want to speak a URL out loud, whether it's by yourself or with other humans around."

### Tool efficiency: CLI over MCP, and Axie `[topic: agent tool efficiency]` `[entity: GitHub MCP server]` `[entity: Axie]` `[entity: Axie.md]` `[example: GitHub access benchmark]` `[example: Chrome DevTools Axie benchmark]`
When the agent looks at recent PRs, it needs to call GitHub to fetch data. "Agents rely on external tools like GitHub to do its tasks. The design of these external tools can greatly affect your agent's performance."

**GitHub example / benchmark:** Many people use the **GitHub MCP server** for accessing GitHub. Kun ran a benchmark measuring various ways to access GitHub for the exact same tasks:
- **Using the GitHub MCP server costs you ~3× more on token cost and more than double the latency compared to using the [CLI].**
- "If you're using the GitHub MCP, you are pretty much wasting both time and money for no clear benefit."

In the benchmark there's a thing called **Axie** — "which has the lowest cost but highest success rate." Detail: **using a token-efficient output format can save about 40% tokens compared to using JSON.** He built a few Axies with these.

- Besides the **GitHub Axie**, he also built a **Chrome DevTools Axie** and benchmarked it against various other browser tools: "the agent taking less turns and using less tokens to get the same tasks done with the Axie."
- **Main point:** "When you give tools to your agents, do some research on their efficiency because they can greatly affect how much mileage you get out of your agents."
- To use these Axies, go to a site called **Axie.md** and find them in the catalog, then go to their repo for instructions.

### Planning with Lavish (visual artifacts vs walls of text) `[topic: AI-assisted planning]` `[entity: Lavish]` `[entity: Lavish Axie]` `[entity: Hybit]` `[example: Hybit achievement-system revamp]` `[script: consolidate-buttons voice prompt]`
In the Axie catalog there's **Lavish Axie** — "a very important tool in my setup. I pretty much rely on this tool for planning any kind of complex work."

**Live feature demo — Hybit.** Hybit is "an AI Twitter I'm building for kids." He creates a test profile. At the top are two buttons — **"what I can do"** and **"my progress"** — which are showing "very similar content right now, which is a problem." Also "the UI is not very exciting or fun." Voice prompt to Claude:
> "I'd like to consolidate... the 'what I can do' and 'my progress' buttons because their functionality is very similar, and I'd like to revamp the experience there to be something more fun and exciting, like an achievement system. Come up with some options and let's discuss. Don't use Lavish."

**Why "don't use Lavish" at first:** to show what the default workflow today looks like for many people, then contrast it with Lavish. Because he already has the Lavish skill installed, Claude would automatically use Lavish for this type of question, so he had to tell it not to.

**Default workflow result:** Claude comes back with a response (sometimes plan mode, sometimes a markdown plan file — "more or less the same"). "It's a wall of text I now have to read through. It's not very easy to understand what each option is actually gonna look like. And if I'm not happy with some parts of it, I can't very easily tell [Claude] which parts I'm talking about." (You can select a piece of text in the plan and say "this is wrong.")

**Same prompt with Lavish:** He doesn't actually have to say "use Lavish" (the skill tells the agent to use Lavish for this type of planning), but he's explicit for the demo. Claude figures out options the same way, "except at the end, it would not print out that wall of text again. It will launch the browser and show me this page" — **the Lavish editor.**

- **Name origin:** "The reason I named it Lavish is that it's richer than a rich editor. I almost named it **Filthy Rich Editor**, but that's just not the best sounding name."
- **What it does:** "instructed the agent to create an HTML artifact to visualize what we need to discuss. It always uses the same design system as the current project being worked on. So this is consistent with how the [Hybit] app actually looks." Makes it very easy to review concepts and prototypes.
- The options are laid out visually — "so much easier to understand than the huge wall of text." You can **annotate and make comments on specific parts of the artifact** to give feedback to the agent ("really hard to do with the wall of text or a markdown file").
- At the bottom are things to decide on; click options to make the decisions and **send feedback back to the agents inside of Lavish without going back to the terminal.** "Honestly, I can never go back to reading text in the terminal anymore."

Once he's happy with the updated HTML, he tells the agent to **"start building"** and ends the session. Back in the terminal the agent starts the implementation. "Because we already clarified all the requirements in the planning phase, I typically don't need to interfere at all during this implementation phase. I only come back to this when the agent [is] done."

### Reviewing AI output & the No Mistakes pipeline `[topic: scaling review; manager mindset]` `[entity: No Mistakes]` `[example: No Mistakes PR output]`
"When the agent says it's done, that's actually when things get really tricky. This is where a lot of people will spin up their editor and start reviewing the diff." Problem: **AI writes code so fast, and if every piece of code requires your review, you create a big bottleneck on yourself.** "Because you can only review so many diffs every day, your velocity will be hardcapped by it." And "reviewing diff is just not fun. No one says I became an engineer because I love reviewing diffs all day."

**Mindset:** "In order to really scale ourselves with AI, we have to think of ourselves more as an engineering manager or engineering director. Your directors most likely don't review any PRs, yet they can influence the quality of their team's software by creating good culture and processes and rely on the team to carry them out. That's what we should do with AI."

So when the agent says work is done, instead of reviewing diffs or manually testing, he sends the change into a pipeline he built called **No Mistakes** ("also free and open source"). It "orchestrates your agent to execute a series of steps that takes this first-pass code all the way through to a clean PR." Steps, in order:
1. **Create a branch** if one doesn't exist yet, then **create a commit.**
2. Run a pipeline **in an isolated work tree** "so nothing during the validation would affect your current repo."
3. **Understand your real intent** behind the change by analyzing your agent's session.
4. **Rebase the change on top of the latest main branch on remote origin and resolve merge conflicts up front.**
5. **Adversarial review in its own fresh context window** — "This is where most problems get caught, and obvious problems will get self-corrected, but ambiguous ones that have product implications will be escalated to us humans for a decision."
6. **Test the change end-to-end against the original intent**, and **record evidence that proves the change is working** — which you can later look at "to gain more confidence."
7. **Documentation pass** — update all relevant documentation to reflect the latest change.
8. **Make sure there's no linting problems** before pushing the branch to remote and raising a PR.

**Babysitting:** No Mistakes "will also keep babysitting the PR until it's merged, because during the PR phase, we can still have merge conflicts that come in or CI pipeline failures that are very annoying as well. With No Mistakes doing the babysitting, we don't have to waste our own time at all."

**Trigger as a skill:** "I can just type 'No Mistakes' in the agent, and it will do the same pipeline as well."

"This may seem very slow, but in practice I never stare at this screen. I would go spin up other tasks. I come back only when No Mistakes says all checks passed, and that's when I go to the PR and apply my judgment."

**The resulting PR** summarizes: the original intent, what changed, how it's tested, and what happened during the No Mistakes pipeline. You can click to see the **evidence** from its testing — "a screenshot like this, a video demo, a log file, or something else" depending on the change — "designed to give you the most direct way to see the change working as you intended." The pipeline also shows problems it discovered and fixed before raising the PR — "a good time to audit whether these changes are actually what we need." If anything doesn't look right, go back to the agent and ask for more changes before merging.

**Risk assessment / risk-based review:** "I basically look at this to decide how much time I should spend on reviewing this change in more detail. **For low-risk changes, I don't really look at the diff at all.** Because I have validated time and time again for low-risk changes, any problem I could catch is very likely already caught by the pipeline. **Only more risky changes are worth my time.**" This is how he scales up the volume of code changes per day through a large crew of agents "without losing control on quality."

**Where the time goes:** "The place where I spend time is towards the beginning and the end of the task." Beginning: in Lavish, planning the requirements more clearly. End: holding a bar on quality. "All these parts in the middle is done by AI, which frees me up to spin up other tasks... the more time I can free up in the middle, the more work I can go do in parallel."

### Long-running tasks with Goodnight Have Fun `[topic: long-running looped agent tasks]` `[entity: Goodnight Have Fun]` `[entity: slash goal command]` `[example: 7-year-old usability test loop]` `[script: pretend-7-year-old prompt]`
"How do we get the agent to work for longer and longer in the middle? That depends on us giving them more and more complex tasks that take longer to complete. But more complex tasks are often not as easy for our agents to complete autonomously."

Extreme version: "When I go to bed. I sleep for **7 to 8 hours every night.** How do I keep the agents busy for 8 hours?" Answer: **Goodnight Have Fun** — "another free and open source tool I built specifically for long-running tasks. It's becoming quite popular." Usage: "Just give it an objective and it will keep going until it meets some stop condition you defined."

**Live example (Hybit repo)** — he runs Goodnight Have Fun with the prompt:
> "Pretend you are a 7-year-old kid and use the [Hybit] app end-to-end. Don't mind the profile creation step which is designed for parents. In the rest of the app, try to do different things and find the first usability problem that will confuse you as a kid or stop you from knowing how to proceed. If you find a problem, stop and fix it. Then rinse and repeat."

It runs in a loop. He can **monitor token usage, how many iterations have been done** (iterations "showing up as the moons in this row"), and **how many commits** have been made. "Or I can just go to bed, knowing the agents won't stop until there is no more problem to be found." On waking, he reviews the list of commits made on the new branch and decides which ones he wants.

**When to use it:** "for improving on some verifiable objectives, or objectives where I trust the agent to have the reasonable judgment over, like the one we just did." Verifiable objectives are like: **reducing page load time, improving end-to-end test coverage,** or "like Andre Capati's [Andrej Karpathy's] auto research, keep experimenting different hypotheses to improve on a metric." [flag: attribution inferred] "These are all well suited for a long-running loop to tackle."

**Vs. built-in /goal:** "The recently introduced slash `/goal` command in [Codex] and [Claude Code] can also do something similar, but Goodnight Have Fun still gives me a better experience. Because I can set a token cap or iteration cap or stop condition more precisely. Whereas in [Claude Code] and [Codex], if I set a goal before I go to bed, I might wake up realizing my weekly quota is all gone."

"Goodnight Have Fun solved a very important problem, which is to keep the agents running for a long time. So when the agents are running, I'm freed up to do more things."

## Level 4 — Multiple crewmates in parallel `[topic: parallel agents, git work trees]` `[entity: git work tree]` `[entity: Treehouse]` `[example: three parallel Hybit sessions]` `[script: three parallel feature prompts]`
Spin up another tab in Tmux and get more work started. **Problem:** a directory already has Goodnight Have Fun running; spinning up another agent in the same directory means "they will step on each other's toes and cause conflict."

**Default solution: git work tree** — "basically creating a clone of your repo directory." Create one with `git work tree add <path>`. "Now we have to think about a name. This is when you waste 5 minutes and eventually give up and just say **[Hybit] 2**." Navigate to it (in "hybrid 2"). It's a separate directory on the filesystem, so an agent there won't conflict with Goodnight Have Fun running in the original repo directory.

**Problem with work trees — overhead/debt:** "we now have something to maintain in our head. I need to remember, oh I have [Hybit] 2 here. Next time I come into this [Hybit] 2 directory, I would wonder, what was I doing in this work tree last time? Is there still an agent running or is it free? All of that has to exist in my head, and there's no way I'm going to remember all that. So this work tree basically becomes a debt." To remove it you must run a `remove` command — "just a lot of overhead."

**Solution: Treehouse** (another tool he built). "Very simple. I just come into this repo and I run **treehouse**. It would drop me into a fresh work tree where I can start doing whatever I want." Keep spinning up more with `treehouse` again. `treehouse status` shows a list of all work trees "so I can see which ones are being used versus not." **When done, just close the tab** — "Treehouse knows that I'm done. So it will free up that work tree for future use. Next time I ask for a work tree, it will try to reuse one of the idle work trees instead of creating a brand new one."

**Real parallel work** — user feedback from his son's last round of playtesting. Three sessions launched across three tabs (`treehouse [Claude]` each):
1. Session 1 (first work tree, launch Claude):
   > "I remember it's hard for the kids to realize they can press and hold the voice input button to talk. By default, they just click it, and then they will see a popover. Maybe in the popover we add a label that tells them they can also press and hold."
2. Session 2 (new tab):
   > "The image attachment dropdown menu should have an action that takes a screenshot of the current app and use that as the attachment."
3. Session 3 (one more tab):
   > "Our agent status bar right above the chat input is not always showing bot activity. Look into what happened there and make sure when any bots are in progress, it always displays something that reflects the latest activity."

"We now have **three sessions running in parallel.** I can keep going because none of these sessions will need my attention anytime soon, especially if I tell them to run No Mistakes after implementation." He knows whether a session needs him by looking at the top status bar, and **switches between tabs using keyboard shortcuts** — "very important for managing a lot of parallel sessions efficiently."

**But:** "after doing this for a while, you will discover that juggling between all these sessions is quite exhausting. The constant context switch and having to remind yourself what each session was even doing just doesn't feel like an ideal endgame experience."

## Level 5 — Recruit a First Mate `[topic: an orchestrator agent that manages the crew]` `[entity: First Mate]` `[entity: Open Super Whisper]` `[example: three-repo update-command orchestration]` `[example: Lavish Axie issue #87]` `[script: three-project update-command prompt]`
Pushing the boundary further, "I discovered that I needed a **first mate** — someone I can talk to as a captain that will carry out all my directions and manage all the crewmates for me. So I can focus on the big picture stuff, like where should we go next. Not playing whack-a-mo[le] with this increasingly high number of crewmates. This is how I level up and truly become a captain."

**First Mate** is "another free and open source project and it's very new." Usage: **clone it**, then run an agent in that repository, and "just talk to it and ask it to work on any projects I like." Example projects to work on: **Lavish Axie, GitHub Axie, and Chrome DevTools Axie** — "all GitHub projects I own."

On first run, First Mate does some setup and asks for preferences "all through just talking to it." It asks **how strict he wants to be with the code changes in these repos**; he selects **"full gate to PR"** — "basically gonna be using No Mistakes as the pipeline to validate its change."

**Why the transcription is so good at recognizing project names:** **Open Super Whisper** supports customization through a system prompt. In the model/transcription menu there is an **initial prompt** where you can put common vocabulary you use. "And this prompt is what makes the transcription really good."

**Real task (voice prompt):**
> "For all three projects, I'd like to add an update command on the [CLI] that will update their version to the latest on npm."

First Mate "realizes that this is not one task, but three parallel tasks, and it's now spinning up these tabs in Tmux just like we would. Behind the scenes, it would also call **Treehouse** to create work trees and then run an agent in that work tree to get the work done. And then it will run **No Mistakes** to validate the change and get the PRs ready for us to review." "Now you can see it's First Mate that is doing the juggling. I don't need to worry about any of this now. I can just keep giving it more work."

**Second request (while three background agents run in parallel):**
> "Hey First Mate, let's also look at the most recent three open issues in Lavish Axie repo and let's discuss which ones are actionable."

First Mate pulls the open issues while waiting for the three background agents. It says **number 87 is cleanest — "very actionable."** Kun checks it: "**don't toggle in annotation mode** — okay that's a clear bug." He directs:
> "Alright First Mate, let's address number 87."

"Now First Mate is juggling a lot of tasks for me that I otherwise would have to manage by myself. Watching it context switch is actually an oddly satisfying experience because I know that's what I would have to do otherwise. **First Mate is basically all my tools coming together as one cohesive workflow** and I have been really happy with it. It's been a pretty significant improvement to my overall experience working with agents." He recommends trying it "if you are still directly talking to every single agent session one by one. It will be a pretty massive upgrade."

### The captain mindset shift `[topic: shifting the bottleneck from execution to direction]`
"Something you'll start to notice after having a First Mate is that because First Mate took care of so many things for you, you start to **run out of ideas for what to ask it to do.** This is a good thing because it indicates the bottleneck is shifting, but it also means you as the captain need[] to keep up." This requires a mindset shift: **focus more of your energy on understanding what matters** by:
- Talking to your users.
- Understanding the competitive landscape.
- Crafting a good "treasure map" that can lead your crew in a good direction.

"Once you started doing that, congratulations — you have successfully transitioned from a sailor into a great captain."

## Wrap-up `[topic: closing, tool availability]`
"We have gone from not having a ship to being a captain that has a First Mate and a big crew that sail together." All his tools can be found on his GitHub (linked in the description) — "they are all free and open source." "I built them because I just want to see more people learning how to do agentic engineering effectively and doing it in an enjoyable way." He'll continue sharing more of his workflow on his channel.

## Examples & case studies
- **WezTerm config hot-reload** — changing color scheme to "chalk" hot-reloads instantly; switches back to Rosé Pine Moon. Point: WezTerm is highly customizable via Lua and cross-platform (Windows/Mac/Linux identical).
- **Tmux capabilities** — panes, tabs/windows, persistent detachable sessions, connect from phone/laptop. Point: terminal multiplexing enables parallel agents and a portable workflow.
- **Neovim navigation** — relative line numbers (current line 238, "11k" to jump 11 lines up), DD/U, space S grep, space F find. Point: keyboard-only speed beats a mouse once muscle memory forms.
- **3D FPS dev-cost estimate** — model estimates "days/weeks/months," but actually builds a playable version "in just a few minutes." Point: AI overweights human-derived dev cost, biasing it toward cheap low-quality solutions; hence the "don't weight dev cost" rule.
- **Karpathy-skills benchmark** — Andrej Karpathy Skills repo, 177,000 GitHub stars; a skill in it uses **5% more tokens while making results worse** on programbench; not even written by Karpathy himself. Point: popularity ≠ quality; demand rigorous evaluation.
- **Stanford speech-vs-typing paper** — talking is **3× faster than typing**; Dario Amodei cited (speech recognition work, 2016). Point: voice input is a big productivity boost; transcribe locally with Open Super Whisper / Whisper.
- **GitHub access benchmark** — GitHub MCP server costs **~3× more tokens and >2× latency** vs the CLI; Axie has lowest cost + highest success rate; token-efficient output format saves **~40% tokens vs JSON**. Point: research your tools' efficiency.
- **Chrome DevTools Axie benchmark** — fewer turns and fewer tokens than other browser tools for the same tasks.
- **Hybit achievement-system revamp (Lavish)** — consolidate "what I can do" + "my progress" buttons into a fun achievement system; default plan = "wall of text," Lavish = interactive HTML artifact in the project's design system, annotate + click-to-decide, then "start building." Point: visual artifacts beat walls of text for planning.
- **No Mistakes PR output** — first-pass code → branch/commit → isolated work tree → intent analysis → rebase + conflict resolution → adversarial review → e2e test with recorded evidence → docs pass → lint → PR + babysit until merged; PR shows intent, changes, tests, evidence (screenshot/video/log), and risk assessment. Point: process-over-diff-review scales quality.
- **7-year-old usability test loop (Goodnight Have Fun)** — agent role-plays a 7-year-old using Hybit end-to-end, finds first usability problem, fixes, repeats; monitor tokens/iterations("moons")/commits overnight (7-8 hrs sleep). Point: long-running loops on verifiable/judgment objectives.
- **Three parallel Hybit sessions (Treehouse)** — press-and-hold voice-button label; screenshot-as-attachment action; agent status bar bot-activity fix — all run concurrently in separate work trees via Treehouse. Point: parallelize without work-tree bookkeeping debt.
- **Three-repo update-command orchestration (First Mate)** — "add an update command on the CLI to update version to latest on npm" across Lavish/GitHub/Chrome DevTools Axies; First Mate splits into 3 parallel tasks, uses Treehouse + No Mistakes ("full gate to PR"). Point: an orchestrator agent removes the juggling overhead.
- **Lavish Axie issue #87 (First Mate)** — First Mate ranks 3 open issues, flags #87 ("don't toggle in annotation mode," a clear bug) as cleanest/most actionable; Kun directs it to address #87. Point: First Mate handles triage + execution in parallel.

## Named entities
- **Kun** — speaker; former L8 principal engineer at Meta, Microsoft, Atlassian; built frontier coding agents at Atlassian; author of all the tools shown.
- **Meta / Microsoft / Atlassian** — employers; large-scale systems worked on.
- **Bing Search Engine / Windows / Facebook games** — example large-scale systems he worked on.
- **WezTerm** [transcribed "West Term"] — cross-platform, Lua-configurable terminal emulator; 26k GitHub stars; his terminal.
- **Wez** [transcribed "Wes"] — creator of WezTerm.
- **Rosé Pine Moon** [transcribed "RosePy Moon"] — his preferred WezTerm color scheme.
- **chalk** — an alternate color scheme used in the hot-reload demo.
- **Tmux** — terminal multiplexer; panes, windows/tabs, persistent sessions.
- **Neovim** [transcribed "Neil Vim"/"Neo Vim"] / **Vim** — his keyboard-centric text editor.
- **Claude / Claude Code** [transcribed "Cloud"/"Cloud Code"] — agent harness; default choice on Anthropic subscription; used for the whole video.
- **Anthropic** — maker of Claude and the SkillCreator skill; Dario is its CEO.
- **Codex CLI** [transcribed "Codex COI"] — Rust-based, open-source agent harness.
- **Rust** — language Codex CLI is written in.
- **Pi** — minimal, highly extensible coding agent harness.
- **opencode** [transcribed "open code"] — model-agnostic harness with buttery-smooth TUI.
- **agents.md / CLAUDE.md (Claude.md)** — memory files (symlinked together); global and project-level.
- **opinions.md** — a separate useful memory-related file (covered in his blog post).
- **Hybit** [also "hybrid"; work tree "Hybit 2"] — his AI Twitter app for kids; the demo project.
- **SkillCreator** — skill written by Anthropic that teaches agents to create skills.
- **npx skills** — a CLI from Vercel for installing/managing skills across agents.
- **Andrej Karpathy** [transcribed "Andre Caparthy"/"Andre Capati"] [flag: attribution inferred] — namesake of a 177,000-star skills repo (not authored by him); also referenced for "auto research."
- **Andrej Karpathy Skills repo** — 177k-star repo whose skill degraded performance (+5% tokens, worse results) on programbench.
- **programbench** — benchmark testing an agent's ability to build programs end-to-end.
- **GitHub / GitHub MCP server** — external tool; MCP server benchmarked as ~3× token cost and >2× latency vs CLI.
- **Stanford** — source of the paper finding talking is 3× faster than typing.
- **Dario** (Dario Amodei) — CEO of Anthropic; cited in the Stanford paper for 2016 speech-recognition work.
- **Open Super Whisper** — free/open-source local transcription app; runs Whisper locally; supports an initial-prompt vocabulary customization.
- **Whisper** — the local speech-recognition model behind Open Super Whisper.
- **Axie** — his token-efficient agent CLI/format concept; instances: GitHub Axie, Chrome DevTools Axie, Lavish Axie.
- **Axie.md** — catalog site listing the Axies.
- **Lavish / Lavish editor** ("richer than a rich editor"; almost named "Filthy Rich Editor") — his visual HTML-artifact planning tool; delivered as Lavish Axie.
- **No Mistakes** — his free/open-source pipeline: first-pass code → clean, tested, documented PR, with adversarial review, evidence, and PR babysitting.
- **Goodnight Have Fun** — his free/open-source tool for long-running looped tasks with token/iteration/stop-condition caps.
- **slash /goal command** — built-in feature in Codex and Claude Code; similar to Goodnight Have Fun but less precise on caps.
- **Treehouse** — his tool that manages git-work-tree lifecycle (create, list via `treehouse status`, auto-free on tab close, reuse idle trees).
- **git work tree** — native git feature for cloning a repo directory to run parallel agents without conflict.
- **First Mate** — his very new free/open-source orchestrator agent that manages crewmates: splits tasks, calls Treehouse + No Mistakes, triages issues.
- **npm** — package registry targeted by the "update to latest version" command task.
