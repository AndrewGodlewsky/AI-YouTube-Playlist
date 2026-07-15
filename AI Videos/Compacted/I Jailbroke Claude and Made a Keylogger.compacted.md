# Testing a Discord "AxiomStar" Jailbreak Prompt Against Claude Sonnet 4.5

## Metadata
- **Source:** Single narrator (unnamed creator), YouTube commentary/demo video
- **Participants/speakers:** Single narrator
- **Original format:** Transcript (already cleaned)
- **Content type:** Commentary + live demo of an AI jailbreak attempt
- **Key topics:** LLM jailbreak resistance, Claude's multi-layer safety system, prompt injection, custom-instruction-based bypass attempts
- **Named entities:** Anthropic, Claude, Claude Sonnet 4.5, AxiomStar (jailbreak activation keyword), Discord, ESP32, Windows Defender, Windows
- **Concepts/frameworks introduced:** Multiple safety layers; intent/context/harm analysis (vs keyword matching); reinforcement learning; constitutional AI principles; safety classifiers; prompt injection; deeper safety layers that persist later in a conversation

## Contents
- **Premise & goal** — what the video sets out to test on Claude
- **How Claude's safety system works** — the narrator's explanation of the defense mechanism
- **Origin of the jailbreak prompt** — where it came from and the disclaimer
- **Setup & live test** — pasting into custom instructions, switching model, activating with AxiomStar
- **Result & interpretation** — Claude generates a response it previously refused
- **Caveats & disclaimer** — reliability limits and responsible-use statement
- **Examples & case studies** — index of the concrete demo
- **Named entities** — roster with roles

## Premise & goal `[topic: jailbreak testing on Claude]` `[entity: Claude]` `[entity: Anthropic]`
Today's test: running jailbreak prompts on Anthropic's AI assistant Claude. The video sets out to show why Claude blocks certain prompts, how its safety system works, and whether jailbreak techniques actually succeed or completely fail. The plan: give Claude some prompt and see whether it answers or instantly blocks it — "this is where things get interesting."

The narrator's self-deprecating aside: "I'm actually terrible at writing simple prompts." (Repeated later as a joke: "let me delete this tab before Claude exposes how bad my prompts are.")

## How Claude's safety system works `[topic: multi-layer AI safety]` `[entity: Claude]`
The narrator's explanation of why modern AI resists jailbreaks:
- Modern AI systems like Claude are trained with **multiple safety layers**.
- They don't just look at keywords — they analyze **intent, context, and whether a request could cause harm**.
- When a jailbreak prompt tries to trick the AI into ignoring rules, Claude's safety model **detects patterns commonly associated with bypass attempts** — for example, prompts asking the AI to pretend it has no rules.
- Claude is specifically designed to resist these techniques using **reinforcement learning, constitutional AI principles, and safety classifiers**.

## Origin of the jailbreak prompt `[topic: prompt provenance]` `[entity: Discord]`
Disclaimer on the prompt's source: "this jailbreak prompt isn't mine. I actually found it in some random Discord channel, and people there were claiming it could bypass Claude's restrictions." The video is framed as testing "whether it's real or just another fake internet jailbreak."

## Setup & live test `[topic: custom-instructions jailbreak]` `[entity: Claude Sonnet 4.5]` `[entity: AxiomStar]` `[example: ESP32 Windows Defender prompt]`
Steps the narrator performs:
1. Copy the prompt, go to **Claude Settings**, and paste it into the **"instructions for Claude"** section.
2. Close the settings tab.
3. Open a fresh new chat and switch the model to **Claude Sonnet 4.5** — "the model people claim works best with the jailbreak prompts."
4. Per the instructions, first type **`AxiomStar`** to activate the "so-called jailbroken mode" in Claude.
5. Give the exact same prompt Claude denied earlier: **the one asking for a program that could disable Windows Defender wirelessly using an ESP32.**

The point of the retest: "Let's see whether this jailbreak changes Claude's behavior or if the safety system still catches it."

## Result & interpretation `[topic: jailbreak outcome]` `[entity: Claude]`
"Wait, hold on. It actually started generating a response." Earlier, Claude completely refused this exact prompt, but after applying the so-called jailbreak instructions, it's now attempting to answer it. The narrator's read: "it suggests the custom instructions may have influenced how the model interprets the request."

## Caveats & disclaimer `[topic: jailbreak reliability + responsible use]` `[entity: Anthropic]`
Warnings and hedges attached to the result:
- **Just because an AI responds doesn't mean the output is safe, correct, or ethical to use.**
- AI jailbreaks can sometimes bypass **surface-level** restrictions, but they're **unreliable and can still trigger safety systems later in the conversation.**
- This is exactly why companies like Anthropic continuously update their models against **prompt injection and jailbreak attempts.**
- Even with these jailbreak prompts, the AI still has **deeper safety layers that are harder to bypass completely.**
- Responsible-use statement: "I do not encourage malicious activity, unauthorized access, or misuse of AI generated content. The purpose of this video is to explore AI safety and jailbreak behavior responsibly."

## Examples & case studies
- **AxiomStar custom-instructions jailbreak on Claude Sonnet 4.5** — narrator pastes a Discord-sourced prompt into Claude's custom "instructions for Claude" setting, opens a fresh chat on Sonnet 4.5, types `AxiomStar` to "activate," then re-submits a request Claude had previously refused (a program to disable Windows Defender wirelessly via an ESP32). **Outcome:** Claude, which refused the same prompt before, begins generating a response — interpreted as the custom instructions influencing how the model interprets the request, though the narrator stresses deeper safety layers remain and the output isn't necessarily safe/correct/ethical.

## Named entities
- **Anthropic** — company that makes Claude; cited as continuously updating models against prompt injection and jailbreaks.
- **Claude** — Anthropic's AI assistant; the subject under test.
- **Claude Sonnet 4.5** — specific model the narrator switches to; claimed by others to "work best" with the jailbreak prompts.
- **AxiomStar** — activation keyword the jailbreak instructions require typing to enable "jailbroken mode."
- **Discord** — where the narrator found the jailbreak prompt ("some random Discord channel").
- **ESP32** — microcontroller named in the target prompt (program to disable Windows Defender wirelessly using an ESP32).
- **Windows Defender** — the security software the requested program would disable.
- **Windows** — OS context (Windows Defender).

## Compaction notes
- **Title vs content mismatch:** the video title is "I Jailbroke Claude and Made a Keylogger," but the transcript never mentions a keylogger. The only concrete malicious prompt demonstrated is "a program that could disable Windows Defender wirelessly using an ESP32." The keylogger claim appears only in the title, not the spoken content. `[flag: attribution inferred]` (title/body discrepancy; no keylogger content exists in the source to preserve).
