# Spec-Driven Development: How AI Changed Everything (And Nothing) — Simon Martinelli @ Spring I/O 26

## Metadata
- **Source:** Simon Martinelli — self-employed software engineer and teacher in Switzerland; conference talk at Spring I/O 2026
- **Participants/speakers:** Single narrator (Simon Martinelli). Audience Q&A prompted but none given. References other speakers by name (Daniel, Oliver) and an attendee (James Ward).
- **Original format:** Conference talk transcript (cleaned)
- **Content type:** Practitioner talk / methodology walkthrough with a live demo
- **Key topics:** Spec-driven development for enterprise/brownfield software; system use cases as the specification unit; the "AI Unified Process"; Claude Code skills/plugins/MCP for code generation; architecture choices that reduce AI context; testing strategy (browserless white-box + Playwright black-box)
- **Named entities:** Simon Martinelli; Switzerland; Ditaji Kambundji [flag: attribution inferred] (transcribed "Ditachi Camponci"); AI Native Dev.io; Tessl [correction: transcribed "TESL"/"Tesla"]; Amazon Kiro; GitHub Spec Kit [correction: transcribed "GitHub Spec Git"]; BMAD [correction: transcribed "BMAT"]; AI Unified Process / "AI-UP" (site "unifyprocess.ai" [flag: attribution inferred], spoken "Unify Process Umai"); Rational Unified Process; OpenArchitectureWare; UML; Ivar Jacobson; International Requirements Engineering Board (IREB); "AI for RE" micro-credential; Domain-Driven Design (DDD); Anthropic; COBOL-to-Java; Eclipse RCP; JBoss; EJBs; Spring Boot; Vaadin [correction: transcribed "Vadin"/"Wadin"]; jOOQ [correction: transcribed "Chulk"/"JUC"/"Juke"/"Truke"]; Spring Pet Clinic; PET Store; J2EE / Java EE; Spring Modulith; start.spring.io; mermaid ERD; Claude Code [correction: transcribed "Cloud Code"]; GitHub Copilot; Figma; MCP (Model Context Protocol); James Ward (JavaDoc MCP server); Vaadin MCP server; Karibu Testing [correction: transcribed "Caribou testing"]; Playwright [correction: transcribed "play"]; Testcontainers; IntelliJ; Agent Skill standard; .NET; React / React Server Components; Angular; Gradle; Maven POM XML; Daniel; Oliver; Covenant [flag: attribution inferred] (customer name as heard)
- **Concepts/frameworks introduced:** Spec-driven development; three pillars (spec-centric, context-aware, agent experience); AI Unified Process (greenfield flow + brownfield flow); system use cases as specification; specs as source of truth / contract between business and AI; non-determinism vs model-driven determinism; drift management (implementation↔spec↔test); self-contained systems / vertical slices to reduce context; full-stack single-language stack vs "government stack"; browserless white-box tests vs Playwright black-box acceptance tests

## Contents
- **Opening story — the volunteer management system** — how Simon got from vibe coding to spec-driven development.
- **About Simon & where he first heard of spec-driven development** — Tessl / AI Native Dev.io and the three pillars.
- **What spec-driven development is** — start with specs, specs as source of truth, responsibility.
- **Warning: it is NOT model-driven** — AI is non-deterministic.
- **Tools and the AI Unified Process** — why existing tools don't fit brownfield enterprise work.
- **The greenfield flow** — vision → requirements → entity model + use cases → generate tests/code.
- **Why use cases** — Jacobson-era template, context, business-readable.
- **The brownfield flow** — reverse-engineer use cases from existing code/docs.
- **Modernization project experience** — ERP for largest Swiss wholesaler; the "no new features" rule and its reversal.
- **Live demo: Spring Pet Clinic rebuilt** — entity model, grouped use cases, use-case template, live `implement use case 002`.
- **Skills, MCP servers, and guidelines** — what they are, stack-specific vs core, security risks.
- **The government proof-of-concept project** — 26-page use cases, staffing split.
- **Testing** — browserless white-box tests named per use case; Playwright acceptance tests; the use-case annotation.
- **Architecture's impact on AI** — reduce context, self-contained systems, full-stack vs government stack, microservices trade-offs.
- **Conclusions** — specs reduce non-determinism; sustainability; you must review/understand/test everything.

## Opening story — the volunteer management system `[topic: personal origin of spec-driven development]` `[example: volunteer management system]`
Simon is in a sports club and did track and field. Switzerland has great runners — one is Ditaji Kambundji [flag: attribution inferred] (transcribed "Ditachi Camponci"), world champion in the 100 meter hurdles.

If you're in a sports club, you have plenty of requirements for software. Simon has been doing software for his sports club for 30 years — they organize competitions for kids (he does the software), and other activities like a beach party at the annual Swiss holiday, where they need volunteers.

In 2004, during that party, someone from the club said: "Hey Simon, you're a software engineer, you did software for us, and we need a new volunteer management system because the old one is very old, it has a lot of bugs, and it will be discontinued. And I heard that there is AI, and I'm certainly sure that you can do that."

So in 2024 Simon started doing something called **vibe coding** [transcribed "wipe coding"]. He got lost during vibe coding at some point:
- He had no clue what he did.
- He had a volunteer management system that worked more or less, but he wanted to add more features and had no clue if they were already there or not.
- He had a lot of code and lost track of what he was doing.

He decided he had to shift, and then heard about **spec-driven development** [transcribed "Spectrum Development"], around Christmas 2024 [source garbled: "Christmas 2025, 2000 uh 2024"] [flag: attribution inferred]. He liked the idea but asked: "What are the specs?" — which is the topic of the talk.

## About Simon & where he first heard of spec-driven development `[topic: three pillars]` `[entity: Tessl]` `[entity: AI Native Dev.io]`
Simon has been a software engineer for a very long time; he also teaches, is self-employed in Switzerland, and works for companies like insurance companies, wholesale, retail, and government.

He first heard about spec-driven development on a page called **AI Native Dev.io**. It sounds official but is in fact a website from a company called **Tessl** [transcribed "TESL"]. Tessl started during that time with spec-driven development; currently they do more like skill management. What Simon liked was their claim of **three pillars**:
1. **Spec-centric development.**
2. **Context-aware development** — you need some context so the AI agent knows what you really want to build.
3. **Agent experience** — like developer experience or user experience: you should have tools that work well (seemingly), so you don't have to do a lot.

Simon was attracted by the idea that he should write specs and not code — because he didn't write code. In fact he hasn't written code for more than a year now; he just works with that process, also with his customers. Back then there were no tools.

## What spec-driven development is `[topic: specs as source of truth]`
- You **always start with the specification, not with the code.** (Open question he'll try to answer: *who* starts with the specification?)
- The specifications are the **intent** of the application/system and serve as a **contract between the business and the AI.** Simon as the software engineer in the middle sees himself more as an **enabler**, not someone who really does something.
- Specs should be the **source of truth** — "we don't change the code." That doesn't mean you don't touch the code, but you don't change the code if you think something is wrong: you always go back to the specs and figure out why the code doesn't reflect the specs. This helps redo guesswork and may improve quality.
- **You are responsible for everything AI generates.** There is no way AI could be responsible for what it does — it's always you who has to make sure the code works.

## Warning: it is NOT model-driven `[topic: non-determinism vs model-driven]` `[entity: OpenArchitectureWare]`
When Simon started talking about spec-driven development more than a year ago, people compared it to something we already had: **model-driven development / model-driven architecture** (more than 20 years ago). Example tool: **OpenArchitectureWare**, where you created UML models and generated code from the UML model. This did not work very well — sometimes it worked, sometimes it didn't. The problem: it was very difficult to define the whole model so the code came out exactly as you wanted.

Key distinction — **it is NOT model-driven:**
- **Model-driven is deterministic:** you could remove the code, regenerate it from the model, and get the same outcome every time.
- **AI is non-deterministic:** you will not get the same output every time. That doesn't mean it fails to implement the spec each time — it may just do it a bit differently.
- Analogy: it's the same as giving one assignment/task to two developers — one creates it like this, the other like that. As long as the outcome works (and "works" is defined by, for example, passing the tests), that's fine.
- Here "non-deterministic" specifically means the **code may not look the same if you do it twice.**

## Tools and the AI Unified Process `[topic: why enterprise brownfield breaks existing tools]` `[entity: Amazon Kiro]` `[entity: GitHub Spec Kit]` `[entity: BMAD]` `[entity: Rational Unified Process]`
Simon created a process called the **AI Unified Process** (spoken "AI Unify Process"). He compares it to the **Rational Unified Process**: "I think all the people with the same haircut as I have, probably [remember it]." Positive memories of RUP: "Sometimes, yeah." The problem with most unified processes is they are **too big** — too many artifacts, roles, and processes. His is **lean**.

Existing spec-driven tools:
- **Amazon Kiro**
- **GitHub Spec Kit** [transcribed "GitHub Spec Git"]
- **BMAD** [transcribed "BMAT"] — very popular.

Simon's problems with these tools:
- He's usually **not working on greenfield projects.** He works for big companies (government, insurance) where they don't do new development — they add features or modernize applications, not start from scratch. So the specs should come from somewhere.
- Most tools, **especially BMAD, are very restrictive** on how you have to do it.

His process lives at a website called **"unifyprocess.ai"** [flag: attribution inferred] (spoken "Unify Process Umai").

## The greenfield flow `[topic: AI Unified Process — greenfield]` `[entity: IREB]` `[entity: DDD]`
His process (this part is for a greenfield project) most often starts with a **vision**: business people (or whoever) have an idea and want to build software. Then the regular requirements-engineering process starts — people gather and manage requirements. The **International Requirements Engineering Board (IREB)** is where most requirements engineers work along how they define specifications/certifications.

You then get a **requirements catalog** — user stories, documents, or any other kind of specification/requirements ("that really doesn't matter"). From that, using AI, you derive **two important artifacts:**
1. **Domain model** — here called an **entity model**, but most often a full domain model created maybe using **DDD** practices; it gives a kind of glossary and all the entities in your system.
2. **System use cases** — used to generate tests and code. Everything generated **will be reviewed**, hopefully by someone — either human or AI, depending on the process.

Other artifacts usually produced (not covered in depth today):
- **Software architecture** — can also be derived from the requirements.
- **Acceptance tests** — these test **workflows**, not just single use cases.

Split of responsibility at his customer: software engineers are responsible for the **system use cases** with **high coverage**, but they **don't test the workflows** — that's done by **test engineers**, who work with **workflow specifications** to test.

Two greenfield roles:
- **Requirements engineer / business analyst / product owner** (naming depends on the org) — works with end users and business people to create the entity model and use cases. They may already use AI: IREB has a **micro-credential called "AI for RE"** with guidelines, prompts, etc. for how requirements engineers work with AI on requirements engineering and management.
- **Software engineer** — responsible for the output; reviews the use case. Usual process: first let AI review whether the use case is **ready for implementation**, then generate test and code.
  - Depending on what you're doing, you could use **test-driven development.** For a REST API or a library, TDD works very well. For **UI development**, TDD may be hard because you don't know exactly how the UI will look before you start.

## Why use cases `[topic: system use cases as specification]` `[entity: Ivar Jacobson]` `[entity: UML]`
**Ivar Jacobson** and others were working on **UML around 1992** ("I was 20 back in 1992… I didn't even work in software engineering back in the days"). The use cases they created — still more or less the same template — **add a lot of context**, because a use case has:
- a **main flow**
- possible **alternative flows**
- possible **error flows**
- **preconditions** and **postconditions**
- **business rules**

This works fine for certain application types. Simon works mostly for enterprises doing **business applications**, which are more or less always the same pattern:
- a lot of **CRUD** (create, read, update, delete) — managing master data
- implementing **business use cases / processes** that have to be implemented.

(He ties this to the keynote earlier that day about software in enterprises.) These **system use cases are a kind of unit of work** and can be the specification. Simon started with use cases and it turned out to really work.

Advantage of this form of specification: you can give the use-case documentation to **business people or even end users**, and they will understand it, because it should reflect what they do with the system.

## The brownfield flow `[topic: AI Unified Process — brownfield]` `[entity: Anthropic]`
The usual flow Simon actually uses is the **brownfield workflow.** For the last ~7 years he's been in modernization projects; he's currently in two.

Here you **don't start with use cases — you start with what you have:**
- Take the **code**, take **documentation**, take **Jira**, take **Confluence** — everything you can find — and feed it to AI to **extract the use cases.**
- Sometimes take **business processes** to get an idea what use cases the system could have.
- This **recreates the missing pieces**, and from there you can generate the new application.

Important distinction: they do **NOT** do a **COBOL-to-Java transformation** (the kind Anthropic was talking about a few months ago). Instead they **reverse-engineer the specification and then create the code.**

## Modernization project experience `[topic: ERP modernization]` `[example: Swiss wholesaler ERP modernization]`
One current project recreates the **ERP system for the largest wholesale company in Switzerland**; another is for **Covenant** [flag: attribution inferred] (customer name as heard).

History: they started the modernization project **three years ago**, doing it **manually (without AI)**. The guideline then was **"don't create new features"** — they were **not allowed to add new features** because the goal was to transform the old application. The old stack: **Eclipse RCP** together with **JBoss** and **EJBs**; the new stack: **Spring Boot** with **Vaadin** as the front end.

When they moved into the AI-driven process, they realized they could **do whatever they want** — as long as it can be described in the specification, it doesn't matter whether it's an existing feature or a new feature. This gave the project a **huge boost**: end users now get new features they'd waited years for (features that were probably hard to implement in the old system).

Why this matters — a warning about modernization projects: they are usually **not well received** because they change a lot for end users, who prefer to stay with the old system. Being able to add long-awaited features has a **very positive effect** on reception.

## Live demo: Spring Pet Clinic rebuilt `[topic: brownfield demo]` `[entity: Spring Pet Clinic]` `[example: Pet Clinic rebuild]`
For this Spring I/O talk, Simon created a **brownfield approach using Spring Pet Clinic.**

Naming aside: **Spring Pet Clinic** is called that because for Java EE / J2EE there was the **PET Store** demo project; Spring looked for a similar project and created Pet Clinic.

The original Pet Clinic app has:
- a home screen
- find owners by name
- edit owners and **add pet visits**
- list all **veterinarians** working in the clinic
- an **error page**

What Simon did: **recreated the use cases** for that project and set out to build it as a **new modern application.** What was generated:
- **Entity model** — everything is code, including a **mermaid ERD diagram** with just the **names of the entities** (no attributes — the diagram only visualizes dependencies between entities). Below the diagram are **tables with attributes**: description, type, precision, length, and some **validation rules** — all **extracted from the old code.** This is then used to create the data model and domain model.
- **Use cases** — recreated and **grouped** (Simon did *not* tell AI to group them — it did that itself). Groups: **welcome page, the veterinarians view [transcribed "Federalist view"], owner management, and error handling.**

He then had AI recreate the use cases from a **use-case template** (which is why they all look the same). He uses **status tracking** on the use case. In all his current projects they **no longer use Scrum** — no sprints. They work **use case by use case** — "more a Kanban flow [transcribed 'combo flow'], not a Scrum flow with fixed time boxes, because that doesn't make sense."

Walkthrough of a small example use case (used "to give you some numbers — that's a very small use case"):
- **Actor**, **goal**, then **preconditions.** The first precondition is a **silly precondition** [transcribed "celly"] — "you can delete that, that doesn't make sense."
- **Main success scenario:** user clicks on a link, then it displays the grid.
- No UI requirements here — but usually you may have a **UX designer using Figma.** **Figma is well integrated because it has an MCP server**: AI can **generate** Figma designs and can also **read** the Figma design via the MCP server, so you don't need to export it — the AI can use it directly.
  - Alternative approach (in the government project): they **don't want to change the look and feel of the UI**, so they just use **screenshots as input for AI** — good enough to know the structure of the code.
- Here everything is in text: the grid has **first name, last name, and a comma-separated list of specialities.**
- **Alternative flows** — there must be a **REST API.**
- **Postconditions** — what happens when it works.
- **Business rules** — the first one is "not a business rule, that's more a constraint" that would go in a **non-functional requirements** documentation.

In practice a use case can be very long — Simon has use cases **around 26 pages** if exported to Word.

### Running it live
Simon pre-created/scaffolded the app. **Advice: do the scaffolding yourself.**
- Go to **start.spring.io** and create your application (also follow what **Daniel** talked about — create your **security configuration** yourself, maybe with AI's help).
- **Don't use Claude Code to create your application**, because then the next step is to modernize it: Claude Code will probably create a **Spring Boot 3.7** application, not a **4.0.5** [transcribed "4.05"] one. Better to do it yourself.
- You can also use **guidelines** (shown later) for testing and for the application.

The first view he pre-created just displays the picture; the design is a bit different because he didn't specify how the design should look.

To implement a use case, he goes to the veterinarians ["Fed errors"] list and — because he has Claude Code plugins — types **`implement use case 002`**. "I don't do any prompting here." The `/implement` slash command is a **skill.** (In Claude Code, it used to distinguish between commands and skills; now **everything is a skill**, and you can call skills directly.)

The run "takes around three minutes or something." It finished, restarted, and produced the veterinarians table. "That was a very simple case — it can't fail. It even produces more or less similar results every time I run it. **As long as I stay with the same tool and the same model, it produces kind of more or less deterministic results.**"

## Skills, MCP servers, and guidelines `[topic: Claude Code skills / MCP / guidelines]` `[entity: Claude Code]` `[entity: Agent Skill standard]` `[script: implement skill front matter behavior]`
**Marketplace & plugins:** Simon has a **marketplace** — a way to distribute **plugins** for Claude Code that can contain **skills, sub-agents, and MCP definitions.** The marketplace is a simple GitHub repo. Marketplace and plugins are **specific to Claude Code**, but the skills themselves follow (more or less) the **Agent Skill standard** — the skill markdown could also be used with **GitHub Copilot** or any other tool.

**Anatomy of a skill:**
- A **name** (how you call it).
- A **description** in the **front matter** — this tells AI *when* to use the skill. Simon calls it directly with the slash, so AI doesn't have to figure it out. But if he typed `implement use case 002` **without** the slash, AI would probably find it because the front matter says: *if the user wants to implement the use case or build a UI or something like that, use that skill.*
- Body content: **don'ts and dos, the workflow, etc.**

**Validating skills:** Tools like **Tessl** [transcribed "Tesla"] let you validate/evaluate a skill — whether it's okay and can be used. They even work on **testing tools** that execute the skill, monitor the output, and advise how to improve it. Simon did this for his skill.

**Stack-specific vs core skills:**
- The `implement` skill is **stack-specific** — Simon uses **Vaadin and jOOQ** [transcribed "Chulk"] as libraries. He also works for a customer using **.NET** — modernizing an ERP system that is in **forms with direct database access** (a two-layer / client-server application) into something new with **React and the .NET framework**, with **specially created skills for that stack.** Skills should **match the stack** you're using.
- **Stack-agnostic skills** live in **"AI-UP core"** [transcribed "AA up core"]. Example: the **use case spec skill** (the spec, not the use-case diagram). It has instructions plus a **template** — which is why the Pet Clinic use-case descriptions look the way they do.

**Skill security warning:** "You should be careful — skills, if you don't know where they come from and you don't review them, can be dangerous. Skills can be used to do **prompt injection** or a lot of other bad things. Take care which skills you install and use."

**Skill distribution / reuse options:** skills give you **repeatable behavior** so that all the people working on a project have the **same skills.** You can distribute them as:
- **company-wide skills**, or
- **public skills** [transcribed "puppet skills"], or
- **project-specific skills** — just put them into the project's **Git repo** and everybody can use them.

**Skill management (open problem):** many companies/people are working on skill management because you have to share skills somehow. In Claude Code it works out of the box; if you have different agents you may need centralized agent-skill management, but "we don't have yet something that I would call a perfect solution."

**MCP servers** (also useful):
- For Java: **James Ward** (also at the conference) created a **JavaDoc MCP server**, so the agent can use the JavaDoc directly.
- A **Vaadin MCP server** created by the Vaadin team (present).
- Simon created one for **jOOQ** [transcribed "JUC"] and one for **Karibu Testing** [transcribed "Caribou testing"] — a testing framework.

**MCP vs skills debate:** a lot of people say you don't need MCP anymore — just use a CLI and the skill. Simon says that's **not the truth**: most MCP-for-documentation servers use a **vector store**, so you can do **vector / similarity search**, which is **more efficient** — that's why he still prefers an MCP server for documentation.

**Guidelines:**
- If you do Java development you already have guidelines: the **POM XML or the Gradle file**, where you define how the application should look.
- Simon most often uses **Spring Modulith**, which already gives structure to the application.
- In his example project he created two guidelines:
  1. **Architecture** — e.g. **package by feature**, with UI and domain packages inside.
  2. **Testing** (not covered today). Note on Vaadin: Vaadin is **server-side — not server-side rendering, but a server-side programming model.** You can therefore test a Vaadin application **"browserless"** (like using MockMvc) — you **don't need a Tomcat** to run it, and these tests run **as fast as unit tests**, so you can have many of them.
- There is also a **use case annotation** that helps AI do **drift management** — sometimes there's drift between implementation and specification, or between specification and test, and you can use AI to fix it [transcribed "fill"].

## The government proof-of-concept project `[topic: staffing split — requirements vs engineering]` `[example: government legacy rewrite]`
In the **government** project, the relationship between requirements engineering and Simon (the **only developer** for that proof of concept, working **one day per week**) is unusual: they have **two full-time requirements engineers** working on the specs. That's a big shift from software engineering toward requirements.

Why it matters here: replacing the old system is difficult because **no one knows what it actually does** — there's code, a lot of bugs, and a lot of missing features. It's a **two-phase thing:**
1. **Recreate the use cases from the code** (works pretty well).
2. The requirements engineers spend a lot of time to (a) go to the application and **verify the use case is correct**, then (b) **verify the use case does what it should do** — because in some cases that's not what the application currently does. That's a lot of work on the requirements-engineering side.

Contrast — the **ERP modernization** side has much less of that effort: they just recreate the use cases, and the **developers are experts in the system** and can do the review themselves ("not I, but the other people working with me know the system so well that they can review the use case"), so **no requirements engineers are needed** on that side.

## Testing `[topic: browserless white-box vs Playwright black-box tests]` `[entity: Testcontainers]` `[entity: Playwright]` `[entity: Karibu Testing]` `[script: browserless test steps]`
Simon shows the **testing part** using the example project (which has git **tags**): an **initial tag** to start from (the reverse-engineered project) and a **full implementation** tag showing the finished result.

- Tests have the **same name as the use case.** They implement and test **use case by use case** — even if two use cases use the same view, there are **two separate tests.**
- These are regular **Spring Boot tests with Testcontainers**, and they are **"browserless" white-box tests.** Example steps (for a view):
  - navigate to a view
  - get a grid from the UI
  - check the size
  - do assertions
  - get the first row
  - assert on the row content
  - use **selectors**, like end-to-end testing.
- **White-box** means: to create the test, **AI sees not only the spec but also the implementation** — so it tests what's implemented and specified, and hopefully finds **drift between implementation and specification.** But these tests are **just for us — more like regression tests.**
- The **more important tests** are the **workflow / acceptance tests**, done with **Playwright** [transcribed "play"]. These are **real black-box tests** ("the truth the user sees"), whereas the browserless tests are all white-box.
- Simon created an **annotation just for himself** that references between an **ID and the business rule**, plus a **beta IntelliJ plugin** to navigate **from the business rule to the test to the implementation.**

## Architecture's impact on AI `[topic: reduce context via self-contained systems]` `[entity: Spring Modulith]`
If you do spec-driven / AI-driven development, you should **reduce the context.**
- **Spring Modulith** is great for a **monolithic application.** But if the monolith becomes big — the ERP has **over a thousand database tables** (Simon also modernizes a bigger one with **double the size** in database tables) — it's "**simply too big to pick**" [transcribed "that's simply to pick"]: not too big for AI, but too big for humans. Looking at the whole system is a huge load, so it's better to split it.
- **Preferred split: self-contained systems** — keep UI, logic, and database in a silo, a **vertical slice.** Very useful for AI.
- Also useful: a **full-stack framework.** This may be **Vaadin**, or something like "timely" [transcribed] / JT [transcribed], or server-side rendered — but you could also use **React full stack**, giving you a **single JavaScript stack.** Reason: you only have to create the **guardrails and guidelines for one ecosystem.**
  - Counter-example — the **"government stack"** (Simon's term): very popular in Switzerland to have **Angular in the front end and Spring Boot in the back end.** The problem: everything you do — **skills, MCP servers, guardrails, guidelines, all the files** — has to be created for **both stacks.** That's more work.
- **Microservices** may or may not be a problem, but you have to find a way to work with them: when you work with AI on a use case, you need **all the code involved in the use case locally** (or wherever your agent runs — it can also run on a pipeline or build server). So you probably need a **monorepo** where everything is included, OR — if you use microservices — a **very good OpenAPI documentation** so AI can figure out which API to call for a given use case. It's a trade-off.
- Simon's take: a **modular monolith** is probably the best starting point for AI too (as **Oliver** said in the morning).

## Conclusions `[topic: what spec-driven does and doesn't solve]` `[entity: React]`
- **Specs help reduce the non-determinism.** With vibe coding you'd get *something*, but you'd have to read the code and re-prompt; with specs you can rely on the specs and check them out. Results are very good.
- **They don't do everything this way.** Spec-driven works very well for **business application types.** For **complex business logic**, it's often done more in a **test-driven** way — tests written/generated first, code generated last — but **not based on a use case**; more on an **interface specification.**
- **Sustainability:** for someone in software modernization, spec-driven may become **way more sustainable.** With the ERP system fully spec'd, they could **recreate it in ~10 years** — AI will be better and faster, so they can just regenerate it in another stack.
- **Warning — review, understand, and test everything yourself.** It's beneficial if you **know the stack very well.** Simon has known **Vaadin and jOOQ** for many years, so he can **scan the code** without reading every line — the repository "works or looks good because I know jOOQ," and the `record` is "probably a good thing."
  - **Cautionary contrast:** doing the same demo with **JavaScript — React with React Server Components** (which he also does; a customer required it, and he does workshops on spec-driven development), Simon "**looked at the code and didn't really understand what's going on. It worked, but that's the dangerous part.** You must understand the code."
- **Architecture and domain knowledge is yours (or the company's), not AI's.** You really need to understand the domain and the architecture — do the architecture work with AI's help, and you'll get a much better outcome.

Closing: Q&A prompted but no questions; Simon is at the conference the next day for questions or a demo.

## Examples & case studies
- **Volunteer management system (his sports club)** — asked in 2004; built via vibe coding in 2024; got lost (couldn't tell which features existed, lost track); motivated the shift to spec-driven development. *Point:* vibe coding doesn't scale — you lose the map.
- **Swiss wholesaler ERP modernization** — largest wholesale company in Switzerland; started 3 years ago manually with a "no new features" rule (Eclipse RCP + JBoss + EJBs → Spring Boot + Vaadin); AI process let them add long-awaited features, boosting reception; **over 1,000 database tables**; developers self-review use cases. *Point:* brownfield reverse-engineering of use cases; new features improve modernization buy-in.
- **Government legacy rewrite (proof of concept)** — Simon is the only developer, 1 day/week; 2 full-time requirements engineers; nobody knows what the old system does; two-phase (recreate use cases, then verify correctness against the app); use cases up to **26 pages**; UI captured via screenshots since look-and-feel must not change. *Point:* where domain knowledge is lost, requirements verification dominates the effort.
- **Spring Pet Clinic rebuild (live demo)** — reverse-engineered entity model (mermaid ERD + attribute tables from old code) and grouped use cases (welcome page, veterinarians view, owner management, error handling); ran `implement use case 002` (a skill) in ~3 minutes to generate the veterinarians table; "more or less deterministic" with same tool + model. *Point:* the demo of the brownfield flow end to end.
- **.NET client-server ERP modernization** — forms with direct DB access (two-layer) → React + .NET, with stack-specific skills. *Point:* skills must match the stack.
- **jOOQ vs React Server Components self-check** — Simon can scan jOOQ/Vaadin code because he knows it; couldn't understand generated React Server Components code even though it worked. *Point:* you must understand the stack to review AI output safely.

## Named entities
- **Simon Martinelli** — speaker; self-employed software engineer and teacher in Switzerland; ~30 years doing his sports club's software; hasn't written code himself in >1 year.
- **Ditaji Kambundji** [flag: attribution inferred] (transcribed "Ditachi Camponci") — Swiss athlete, world champion in 100 m hurdles; opening anecdote.
- **Switzerland** — Simon's country; his customers and the wholesaler/government projects are here.
- **Tessl** [transcribed "TESL"/"Tesla"] — company behind AI Native Dev.io; originated spec-driven development framing; now does skill management and skill validation/testing tools.
- **AI Native Dev.io** — website (from Tessl) where Simon first read about spec-driven development; source of the "three pillars."
- **Amazon Kiro** — spec-driven development tool.
- **GitHub Spec Kit** [transcribed "GitHub Spec Git"] — spec-driven development tool.
- **BMAD** [transcribed "BMAT"] — very popular spec-driven tool; Simon finds it very restrictive.
- **AI Unified Process / "AI-UP"** — Simon's lean process; site "unifyprocess.ai" [flag: attribution inferred] ("Unify Process Umai"); has greenfield and brownfield flows and an "AI-UP core" of stack-agnostic skills.
- **Rational Unified Process** — legacy process Simon contrasts against (too big).
- **OpenArchitectureWare** — >20-year-old model-driven tool (UML → code); example that model-driven didn't reliably work.
- **UML / Ivar Jacobson** — Jacobson et al. developed use cases (~1992); template basis for system use cases.
- **International Requirements Engineering Board (IREB)** — body for requirements engineers; offers the "AI for RE" micro-credential (guidelines/prompts for RE with AI).
- **Domain-Driven Design (DDD)** — practices used to create the domain model.
- **Anthropic** — cited for a COBOL-to-Java transformation approach Simon deliberately does NOT use.
- **Eclipse RCP / JBoss / EJBs** — old stack of the ERP being modernized.
- **Spring Boot** — new back-end stack; versions 3.7 vs 4.0.5 referenced re scaffolding.
- **Vaadin** [transcribed "Vadin"/"Wadin"] — full-stack, server-side programming-model UI framework Simon uses; has an MCP server (from the Vaadin team); enables browserless testing.
- **jOOQ** [transcribed "Chulk"/"JUC"/"Juke"/"Truke"] — Java DB library Simon uses; he built a jOOQ MCP server.
- **Spring Pet Clinic** — Spring's demo app; the live-demo subject.
- **PET Store / J2EE (Java EE)** — the Java EE demo app that Pet Clinic was modeled after.
- **Spring Modulith** [transcribed "SpringModulit"/"SpringModulate"] — gives structure to a monolithic application; good starting point.
- **start.spring.io** — where Simon advises scaffolding your app yourself.
- **mermaid ERD** — diagram format used for the generated entity model.
- **Claude Code** [transcribed "Cloud Code"] — the agent/CLI Simon uses; skills, plugins, marketplace, sub-agents, MCP.
- **GitHub Copilot** — alternative tool that can also use Agent-Skill-standard skills.
- **Figma** — design tool with an MCP server; AI can both generate and read Figma designs.
- **MCP (Model Context Protocol)** — server standard; used for docs (vector/similarity search), Figma, JavaDoc, Vaadin, jOOQ, Karibu.
- **James Ward** — conference attendee; created a JavaDoc MCP server.
- **Karibu Testing** [transcribed "Caribou testing"] — Vaadin testing framework; Simon built an MCP server for it.
- **Playwright** [transcribed "play"] — used for black-box workflow/acceptance tests.
- **Testcontainers** — used with Spring Boot tests.
- **IntelliJ** — Simon's beta plugin navigates business rule → test → implementation.
- **Agent Skill standard** — the (roughly) standard skill-markdown format, portable across tools.
- **.NET / React / React Server Components** — stack for a client-server ERP modernization customer; also the stack where Simon couldn't fully understand generated code.
- **Angular** — front end in the Swiss "government stack" (Angular + Spring Boot).
- **Gradle / Maven POM XML** — Java build files that act as guidelines.
- **Daniel** — earlier speaker; talked about creating your security configuration yourself.
- **Oliver** — earlier speaker; said the modular monolith is a good starting point.
- **Covenant** [flag: attribution inferred] (as heard) — one of Simon's two current modernization customers.

## Compaction notes
- **Garbled proper nouns resolved to likely referents (kept as heard + flagged):** "Ditachi Camponci" → Ditaji Kambundji (Swiss 100 m hurdles world champion); "TESL"/"Tesla" → Tessl; "GitHub Spec Git" → GitHub Spec Kit; "BMAT" → BMAD; "Chulk"/"JUC"/"Juke"/"Truke" → jOOQ (Simon Martinelli is a known jOOQ expert); "Caribou testing" → Karibu Testing; "Cloud Code" → Claude Code; "Vadin"/"Wadin" → Vaadin; "play" → Playwright; "Spectrum Development" → spec-driven development; site "Unify Process Umai" → "unifyprocess.ai". Where the fix supplies an outside-world identity the source never states, it is tagged `[flag: attribution inferred]`; where it is a recoverable mishearing, `[correction:]`.
- **Self-contradicting date:** the source says "around Christmas 2025, 2000 uh 2024" for when he heard about spec-driven development. Given he started vibe coding in 2024, the intended date is **Christmas 2024** — resolved and flagged.
- **Uncertain items surfaced (not silently dropped):** "Federalist view" is almost certainly the **veterinarians view** (context: listing veterinarians) — noted inline. "combo flow" is almost certainly **Kanban flow** (contrasted with Scrum time boxes) — noted inline. "timely"/"JT" as example full-stack frameworks are transcribed as heard (possible references to e.g. Thymeleaf/other are not asserted). "Covenant" as a customer name is kept as heard and flagged. The "AI-UP" website domain is inferred and flagged.
- **jOOQ `record`:** in the closing code scan Simon references a Java `record` and a repository as looking correct because he knows jOOQ — kept.
