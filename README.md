# One memory for Claude and ChatGPT

A starter vault. Put it in Obsidian, point Claude Code and Codex at the same folder, and both AIs answer from the same notes. Switch models and you keep everything.

Free. Nothing leaves your computer except what each AI reads when you ask it a question.

## Set it up in 5 steps
1. Download Obsidian (free, no sign-up): https://obsidian.md/download
2. Download this repo (green Code button, Download ZIP), unzip it and open the `vault` folder in Obsidian: Open folder as vault.
3. Open the AI you use most, paste `prompts/01-about-me.md`, read the answer, then save it into `vault/raw/about-me.md`.
4. In your project folder, open Claude Code and paste `prompts/02-build-wiki.md`. It reads `raw/` and writes linked pages into `wiki/`.
5. Add the official Obsidian connector in Claude and in ChatGPT (links in the guide), then ask the test question in `prompts/03-test-question.md` in Claude Code and in Codex.

## What is in here
```
vault/
  CLAUDE.md      rules Claude Code reads first
  AGENTS.md      the same rules for Codex
  raw/           your notes. The AI reads these and never edits them
  wiki/          linked pages the AI builds from raw
  output/        what the AI makes for you
prompts/         the three prompts, copy and paste
```

## Rules the AIs follow
- `raw/` is the source of truth and is read-only.
- Every page in `wiki/` links to the raw note it came from.
- If something is not in the vault, the AI says so instead of guessing.

Read `raw/about-me.md` before you trust it. Whatever sits in raw is what both AIs treat as true about you. Delete anything wrong or private.

Made by Henry Chua, Zero Context. MIT licence.

## The guide
[guide/one-memory-guide.pdf](guide/one-memory-guide.pdf): the 7-page walkthrough with screenshots and every prompt.
