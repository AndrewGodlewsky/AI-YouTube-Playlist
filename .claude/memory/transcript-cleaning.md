---
name: transcript-cleaning
description: How raw video transcripts in this repo get cleaned into plain transcript text
metadata:
  node_type: memory
  type: project
---

Raw video transcripts (e.g. `AI Efficiency/*.txt`) arrive with a per-line prefix `<start>s - <end>s : <text>` and contain a mid-video sponsor read. Cleaning them into usable source text for LinkedIn posts means two passes:

1. Strip timestamp prefixes with `^\d+(\.\d+)?s\s*-\s*\d+(\.\d+)?s\s*:\s*` (anchored to line start so a `:` inside speech is safe).
2. Remove the sponsor section, including the lead-in clause ("...after a quick word from today's sponsor") so the surrounding narrative still flows.

**Why:** These transcripts are raw material for LinkedIn content, not archives — timestamps and ad reads are noise.
**How to apply:** Overwrite the file in place. On Windows PowerShell 5.1, pass `-Encoding utf8` when writing or it silently becomes UTF-16.

**Reliability note (2026-07-03):** The sponsor-removal pass is unreliable — a batch of 23 "cleaned" `Seth Godin/*.txt` files still contained sponsor reads in **12 of 23** (Unleashed, Storyblocks, Jotform, DX, Vanta, Paragon, Ashley, Intrepid, Dean's Beans, Qualtrics, North Star, Single Grain, Future of Work Leaders, …). So [[compact-zero-loss-skill]] does NOT trust the "already cleaned" assumption: it strips residual sponsor *framing* but quarantines the embedded *facts* into a "Compaction notes" block rather than dropping them.
