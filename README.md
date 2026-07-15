# AI-YouTube-Playlist

A personal pipeline for turning raw YouTube transcripts (mostly AI/tech talks) into
**zero-loss, structured source material for writing LinkedIn posts**.

There is no application to run. The "program" is a set of Claude Code skills; the
"data" is the transcript files in `AI Videos/`, which move through three stages.

## The pipeline

```
raw transcript          cleaned transcript        compacted knowledge doc      QA report
AI Videos/*.txt   ──►    AI Videos/*.txt     ──►   AI Videos/Compacted/    ──►  AI Videos/Compacted/
(timestamps +           (plain prose)             *.compacted.md               *.eval.md
 sponsor read)                                    (every fact preserved)       (loss grade)
```

1. **Clean** — Strip the per-line `<start>s - <end>s : ` timestamp prefixes and remove the
   mid-video sponsor read. This is a manual/ad-hoc step (see caveat below).
2. **Compact** — Run the `compact-zero-loss` skill to condense one cleaned transcript into a
   structured markdown doc that keeps **every number, quote, example, and anecdote** — just
   reorganized and de-noised. Output lands in `AI Videos/Compacted/<name>.compacted.md`.
3. **Evaluate** — A fresh, independent subagent grades that compaction against the original for
   information loss, writing `AI Videos/Compacted/<name>.eval.md`. This runs automatically as the
   last step of compaction.

The compacted docs are the deliverable — mined for LinkedIn content.

## Repo layout

| Path | What it is |
|------|-----------|
| `AI Videos/*.txt` | Transcripts, one per video (raw or cleaned). |
| `AI Videos/Compacted/*.compacted.md` | Zero-loss compacted knowledge docs. |
| `AI Videos/Compacted/*.eval.md` | Per-file QA reports (loss grade for each compaction). |
| `.claude/skills/compact-zero-loss/` | The compactor skill. |
| `.claude/skills/compact-zero-loss-evaluation/` | The independent evaluator skill. |
| `.claude/memory/` | Project knowledge base (design decisions, gotchas). Read on session start. |
| `CLAUDE.md` | Instructions for Claude when working in this repo. |

## How to use

Work **one transcript at a time** inside Claude Code.

**1. Clean a raw transcript.** Strip the two kinds of noise:
- Timestamp prefixes, matched anchored to line start: `^\d+(\.\d+)?s\s*-\s*\d+(\.\d+)?s\s*:\s*`
- The sponsor section, including its lead-in clause (e.g. "…after a quick word from today's sponsor"),
  so the surrounding narrative still flows.

Overwrite the file in place. On Windows PowerShell, pass `-Encoding utf8` when writing or the
file silently becomes UTF-16.

> ⚠️ **Don't fully trust the cleaning step.** A past batch of 23 "cleaned" files still had live
> sponsor reads in 12 of them. The compactor is built to expect this — it strips residual sponsor
> *framing* but quarantines any embedded *facts* into a "Compaction notes" block rather than
> silently dropping them.

**2. Compact it.** Point the skill at the cleaned file:

```
/compact-zero-loss "AI Videos/<name>.txt"
```

or say "zero-loss compact this file". It writes `AI Videos/Compacted/<name>.compacted.md`.

**3. Evaluation runs automatically.** After compaction, a `general-purpose` subagent with **no
compaction context** grades the result against the original (rubric = the compactor's own 8 quality
audits) and writes `AI Videos/Compacted/<name>.eval.md`. Skip it per-run with `--no-eval` / "no eval".
You can also run it manually later on any existing `.compacted.md`.

## Design notes

- **Zero-loss guarantee** lives in the skill's REMOVE-ONLY / NEVER-REMOVE rules plus 8 quality
  audits. The compactor reorganizes and de-noises; it does not summarize away detail.
- **Independent QA by design.** The evaluator is a *separate, context-free subagent* — a compactor
  grading its own output would be biased. It finds both losses and exemplary saves; good saves become
  reusable few-shot examples fed back into the compactor (capped, so the prompt doesn't bloat).
- **Propose, never auto-apply.** The evaluator only writes its report and proposes skill improvements;
  edits to the compactor skill happen only on explicit approval.

See `.claude/memory/` for the full rationale behind these decisions.
