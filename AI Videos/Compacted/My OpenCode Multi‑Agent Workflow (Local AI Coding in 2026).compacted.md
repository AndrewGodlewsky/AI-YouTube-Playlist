# Building a Local Multi-Agent Coding Workflow in OpenCode

## Metadata
- **Source:** Single narrator (YouTube tech tutorial creator); no name given
- **Participants/speakers:** Single narrator
- **Original format:** Transcript (video walkthrough / screen demo)
- **Content type:** Hands-on tutorial / how-to walkthrough
- **Key topics:** OpenCode project-level agents, multi-agent coding workflow orchestration, shared workflow-state file for agent handoff, per-agent model/temperature/permission configuration, role separation for AI coding agents
- **Named entities:** OpenCode, GitHub Copilot, Anthropic, Sonnet 4.6, Opus, GPT 5.1, GPT 5.4, GPT 5.3 codex, GPT 5 Mini, Context7 (MCP), model.dev, Firebase [transcribed "fire-based"/"fire base"], GoogleService-Info file [transcribed "Google service info file"], Bazel [transcribed "Basal"] `[flag: attribution inferred]`
- **Concepts/frameworks introduced:** The seven-agent workflow (planner, debater, implementer, reviewer, tester, linter, commit-message agent); shared workflow-state file as canonical record; "narrow prompts for better sub-agents"; path-based edit permissions with per-file override; three combined ideas (specialized agents + shared state file + strict permissions)

## Contents
- **Overview & why OpenCode** — the pattern, the seven agents, why not a separate orchestration framework
- **Shared inheritance rules & workflow-state file** — rules every agent inherits; the state file structure
- **Planner agent** — clarify-first design, model choice rationale, permissions, phases, rules
- **Debater agent** — model, purpose, evaluation checklist, output
- **Implementer agent** — model, permissions, constraints, blocker handling
- **Tester agent** — model, Bazel test run, reporting
- **Reviewer agent** — model, review-and-route logic
- **Linter agent** — model, lint run, routing
- **Commit-message agent** — cheap model, final output
- **Why permissions make it safe** — edit-scope per agent, path-based rules
- **Live demo** — Firebase auth feature request, watching the state file
- **Why the setup works** — three combined ideas; failure modes without each; extensibility
- **Wrap-up & part 2 teaser**

## Overview & why OpenCode `[topic: multi-agent coding workflow]` `[entity: OpenCode]`

The goal of the video: build a real local multi-agent coding workflow in OpenCode. It creates a planner, a debater, an implementer, a reviewer, a tester, a linter, and a final agent that prints a commit message. All of them share context through one workflow file.

OpenCode gives the right building blocks for this pattern. You can:
- Define project-level agents
- Choose which agent is primary versus subagent
- Configure model and temperature per agent
- Set permissions per agent for editing files or running commands

Key framing: "We are not building a separate orchestration framework here. We are using OpenCode's own agent system, then layering a workflow convention on top of it."

## Shared inheritance rules & workflow-state file `[topic: shared workflow state / agent handoff]` `[entity: Context7]`

Every agent should inherit a common set of rules so the workflow is consistent — all agents know they must read the workflow file. The shared agent file defines:
- All agents participate in one workflow.
- Read the workflow state file **before** starting the work.
- Update the workflow state file **before** finishing the work. (Stated as "very important.")

**Workflow order** is defined in this file as well: the planner starts by clarifying the request and then plans.

**Shared workflow rules** (also in the file):
- All agents must use workflow state. (Repeated deliberately — "this is very important for our workflow.")
- Before starting, read workflow state.
- After finishing, update **only** the sections relevant to your route.
- When working on a code dependency or libraries, use Context7. Context7 is an MCP already set up for OpenCode — so an agent, instead of hallucinating about the library or dependency behavior, queries Context7 to get more information.
- Do not use chat history as the only source of truth. The workflow state is the canonical workflow record.

**The workflow state file** is what lets agents talk to each other in a controlled way. It has multiple sections, and each agent must only update the section relevant to itself, not sections related to others. "You can extend this over time, but this is a solid minimum. It captures the whole without becoming too noisy."

## Planner agent `[topic: planner design / clarify-first]` `[entity: GPT 5.4]` `[entity: GitHub Copilot]` `[entity: model.dev]`

The planner is the most important agent. The narrator does **not** want it to jump straight into implementation — it should clarify the request first, ask questions, confirm a scope, and only then create a plan.

- **Description goal:** clarify the request first, then create a plan and hand over to the next agent.
- **Primary:** the planner must be primary because it is the main agent the user talks to.
- **Model:** GPT 5.4, via GitHub Copilot → model name `GitHub-copilot/gpt 5.4` (provider is `GitHub-copilot`).

**Why different models per agent** — two reasons:
1. Maximize creativity.
2. Cost. Example: the commit-message agent (built later) is "not very important," so a cheap AI model can do it without spending too much money or too many premium tokens on that simple job. Planning is an important job, so use one of the best models you have access to.

**How to find the model name** (for users not on GitHub Copilot): In the OpenCode documentation, the model ID format is `provider/model ID`. For example, if using OpenCode you would use `opencode/<model name>` for GPT 5.1. To find a GitHub Copilot model name, go to the **model.dev** website and search for "copilot" / "github copilot" — it lists all models available via the GitHub Copilot subscription. The narrator picks GPT 5.4 as the model ID with provider `GitHub-copilot`.

**Permissions** (the planner should only plan, not code):
- Not allowed to edit any file — if it wants to edit a file, it must **ask**.
- **Allowed** to change/edit the workflow state file (the shared state between agents).
- Allowed to run the bash command [transcribed "patch command"] `[flag: attribution inferred]` or web-page tool [transcribed "web page"] `[flag: attribution inferred]` to gather information or check the codebase.
- Then a set of tasks is defined for the following agents.

**Descriptions added to the planner:**
- Shared-state rules (same as the agent file, but a bit more specific to the planner).
- The planner workflow (strict):
  - **Phase 1:** clarify
  - **Phase 2:** confirm understanding with the user
  - **Phase 3:** start planning
  - **Phase 4:** hand over to the debater ("better review the plan before starting the implementation")
- **Rules:**
  - Never make code changes outside the workflow file.
  - Do not hand off until requirements and acceptance criteria are clear.
  - Prefer 3 to 7 high-value clarification questions over many low-value ones.

## Debater agent `[topic: plan review / better-plan check]` `[entity: Sonnet 4.6]` `[entity: Opus]`

"The debater is not a generic critic." Its purpose: review the planner's plan and decide whether a better plan exists.

- **Model:** Sonnet 4.6. (The planner uses GPT 5.4; the debater deliberately uses a different model. Opus could also be used — "this is a trade-off." Models can be swapped later to analyze performance.)
- **Permissions:** same as the planner, but **no** tasks — because the debater only talks to the planner, not the rest of the agents.

**What the debater must read from the workflow state:** the request, the clarified scope, constraints and acceptance criteria, the plan, and the files to change. (The planner fills these parts out for the debater.) It then decides whether the current plan is reasonable as-is or whether a better plan exists.

**Evaluation checklist** — evaluate the plan for:
- Unnecessary complexity — reduce the complexity.
- Missing steps, if needed, based on the request scope and constraints.
- Fix / evaluate incorrect assumptions ("maybe the planner hallucinated some part of the request").
- Hidden edge cases and backward-compatibility risk — "very important if you are adding a new feature for a specific design or defining a new API."
- Whether there are any missing tests or validation in the plan.
- Performance, security, or maintainability concerns.

**Output rules:**
- If it finds a better plan: explain **why** the current plan is weaker (useful for later review of the workflow-state file to see why the debater suggested a change), propose the improved plan, and state exactly what should change before implementation (useful for the planner to know where to update the plan for the implementer).
- If the current plan is already good: **explicitly** say no better plan is needed, and explain why it is acceptable (again, for later investigation).
- Write output into the workflow-state file: the debate node, current status, and next agent.

Design principle stated here: "Narrow prompts for … better sub-agents." — "This is one of the most important design tricks."

## Implementer agent `[topic: implementation / smallest-change]` `[entity: GPT 5.3 codex]`

This is the agent that actually changes the application code.

- **Model:** GPT 5.3 codex. ("It's usually good to swap them over time and compare the performance.")
- **Permissions:** can edit everything; also use bash [transcribed "batch"] `[flag: attribution inferred]` and web-page tool [transcribed "web page"] `[flag: attribution inferred]`.

**Description / constraints:**
- Follow the plan already mentioned and approved by the debater in the workflow-state file (so it does not hallucinate or do a random implementation).
- Make the smallest change that satisfies the acceptance criteria — avoid unrelated refactors or unrelated changes; focus only on the acceptance criteria.
- Record the files changed and a short implementation summary in the workflow-state file.
- Set the next agent to **reviewer** and ask the reviewer to review.
- If the agent is blocked, do **not** guess — write the blocker clearly in the workflow state under "current status." The planner will then ask the user to resolve the blocker if the planner cannot resolve it itself.

Framing: "This agent gets power, but it also gets constraints — smallest useful change, no unrelated refactor, and always write a handoff. These agents are all about narrow and reliable responsibility."

## Tester agent `[topic: test execution]` `[entity: GPT 5 Mini]` `[entity: Bazel]`

- **Model:** GPT 5 Mini — because the tester is only responsible for running the test command.
- **Build system:** the project uses Bazel [transcribed "Basal"] `[flag: attribution inferred]` as a build system.
- **Permission:** allowed to run the Bazel command.
- **Behavior:** run the Bazel test — this runs the entire test module; report the commands and pass/failure status in the workflow-state file; determine whether failures are caused by the new change, if possible. Then write the test result, current status, and set the next agent.

(Note: the narrator introduced the tester before the reviewer "by mistake" — the intended order has the reviewer before the tester; "this is the order that you can also choose on your own.")

## Reviewer agent `[topic: code review / routing]` `[entity: GPT 5.3 codex]`

- **Model:** GPT 5.3 codex.
- **Permission:** only allowed to edit the workflow-state file.
- **Behavior:** check and review the implementer's code; add the findings to the workflow state.
  - If the implementation is acceptable → set the next agent to **tester**.
  - If not → ask the implementer to fix the comments and give precise fix guidance to the implementer.

## Linter agent `[topic: linting / routing]` `[entity: GPT 5 Mini]`

- **Model:** GPT 5 Mini — the linter's only responsibility is to run a Python script, "not something very special," so a cheap model works.
- **Behavior:** try to write the results in the workflow state.
  - If acceptable → set the next agent to the **commit-message** agent.
  - If not acceptable → set the next agent to the **implementer** (so the implementer fixes the issues), after which it returns again to the tester and the linter to check the code again.

## Commit-message agent `[topic: commit message output]`

Uses a cheap model (see the planner's cost rationale above). When the user checks the workflow state, they can copy-paste / get the commit message and use it to commit and push everything to the repository. "Now the workflow is complete. Each agent knows exactly what to do, what file to read, and what section to update."

## Why permissions make it safe `[topic: path-based edit permissions]` `[entity: OpenCode]`

"Permissions are what makes this safe." The reviewer, debater, tester, commit-message, and linter agents are **only** allowed to edit the workflow-state file, while the implementer can actually modify the code.

Because the workflow file is at the root of the project, this rule works even though the agent files are inside the OpenCode agent folder. OpenCode supports **path-based edit permissions**, and the specific workflow-file rule can override.

The debater gets a slightly higher **temperature** because it needs to challenge the plan. "You can keep one model everywhere to start, then later mix stronger and cheaper models by rule."

## Live demo — Firebase auth feature request `[topic: live run]` `[example: Firebase auth + login button]` `[entity: Firebase]`

**The command given to the planner:**

> "I want to implement fire-based [Firebase] `[flag: attribution inferred]` authentication and implement a login button in the setting tab."

On running OpenCode, it already has two agents: **build** and **plan**. The narrator pastes the request and watches the workflow-state file to see how the planner starts.

**What happened, in order:**
1. The planner starts by clarifying — asks a clarifying question and updates the planning process; finds the Firebase [transcribed "fire based"] documentation.
2. The narrator answers the question. "This is exactly what I want — first clarify the request, ask the question, then start the planning."
3. The planner identifies the modules and files that need to change; confirms Firebase [transcribed "fire base"] setup; updates the workflow planning file; searches for the GoogleService-Info file [transcribed "Google service info file"] `[flag: attribution inferred]`, which is already found; finalizes workflow steps; plans the next step.
4. The state file updates: acceptance criteria listed, findings from Context7 [transcribed "the context servant"] `[flag: attribution inferred]`, and the current status.
5. The plan appears, and the planner asks the **debater** to review it. Clicking through, you can see the debater status.

Value of the state file as source of truth: "If something goes wrong, I can inspect the exact handoff state instead of trying to reconstruct it from memory, which is not easy — especially with lots of logs and findings from the output. The workflow-state file is a source of truth, and I can review the file in the future and exactly identify where and what went wrong."

**Continuing the run:**
- The debater finishes and "adds lots of information here."
- The planner then prepares the patch based on the debater's comments and adds the files that need to change.
- The next step is the **implementer**, which starts the implementation.

## Why the setup works `[topic: three combined ideas / failure modes]`

The setup works because it combines three ideas:
1. **Specialized agents** for each role / task.
2. **A shared workflow file** — agents communicate with each other via that shared file, and the user can review it later.
3. **Strict permissions** — only the implementer has permission to change the code, not any other agent.

**Failure modes without each idea:**
- **Without shared state:** agent handoffs are fragile because they rely on memory — "not a good place to hand off information or a task."
- **Without permissions:** they are risky, because any agent could go and touch a file. Concrete concern: because cheap models are used for the tester and linter, the narrator does not want a cheap model changing anything in a file — they should only run their specific job/task and then hand over to a better model.
- **Without role separation:** agents become noisy and inconsistent.

**Extensibility:** later you can add a security reviewer, a documentation writer, a migration planner, or a release-notes agent **without** changing the whole system — add a new agent or subagent to the workflow and improve it based on your requirements.

## Wrap-up & part 2 teaser `[topic: recap / next video]`

Recap of the full OpenCode agent workflow: a planner that clarifies the task first, a debater that checks whether there is a better plan, an implementer that writes the code, and the rest of the agents handling review, testing, linting, and the final commit message.

Part 2 teaser: the next video will show how to add a **security reviewer** and how to mix **local and hosted** [transcribed "hasted"] `[flag: attribution inferred]` models per agent for a more practical setup.

## Examples & case studies

- **Firebase authentication + login button demo** `[example: Firebase auth + login button]` — Request: "implement Firebase authentication and a login button in the setting tab." The planner clarified, asked a question, found Firebase docs, identified modules/files to change, searched for the GoogleService-Info file (already present), wrote acceptance criteria + Context7 findings + current status to the workflow-state file, produced a plan, and handed to the debater. The debater added information; the planner prepared a patch from the debater's comments and listed files to change; the implementer then began implementation. Point it makes: the clarify-first → debate → implement handoff works, and the workflow-state file serves as the reviewable source of truth for every handoff.
- **Commit-message agent as the "cheap model" case** — used to justify per-agent model selection: an unimportant, simple job should run on a cheap model to avoid spending premium tokens, while planning runs on one of the best available models.

## Named entities

- **OpenCode** — the tool/platform providing project-level agents, primary/subagent roles, per-agent model/temperature, and per-agent permissions; ships with default `build` and `plan` agents.
- **GitHub Copilot** — the narrator's model provider/subscription; provider string `GitHub-copilot`.
- **model.dev** — website used to look up available model names for a provider (e.g., searching "github copilot").
- **Context7** — an MCP already set up in the narrator's OpenCode; agents query it for library/dependency info instead of hallucinating.
- **Anthropic** — referenced in OpenCode docs as an example provider (provider name + model).
- **GPT 5.4** — planner model (via GitHub Copilot).
- **Sonnet 4.6** — debater model.
- **Opus** — named as an alternative debater model (a trade-off).
- **GPT 5.3 codex** — implementer model and reviewer model.
- **GPT 5 Mini** — tester model and linter model (cheap model for simple jobs).
- **GPT 5.1** — used in a docs example of the `opencode/<model>` ID format.
- **Bazel** [transcribed "Basal"] `[flag: attribution inferred]` — the project's build system; the tester runs its test command.
- **Firebase** [transcribed "fire-based" / "fire base"] `[flag: attribution inferred]` — the auth feature implemented in the demo.
- **GoogleService-Info file** [transcribed "Google service info file"] `[flag: attribution inferred]` — config file the planner searched for during the Firebase setup.

## Compaction notes
- The narrator repeatedly emphasizes "read workflow state before starting / update it before finishing" and "workflow state is the canonical record"; near-identical restatements (lines 8–19, 25–27) were consolidated once, preserving the deliberate emphasis note.
- Several terms appear to be transcription artifacts of a spoken demo and are flagged inline rather than silently corrected: "patch command" and "batch" (likely "bash"), "web page" (likely a web/fetch tool), "Basal" (likely "Bazel"), "fire-based"/"fire base" (Firebase), "Google service info file" (GoogleService-Info), "the context servant" (Context7), and "hasted" (hosted). Each is tagged `[flag: attribution inferred]` at its assertion.
