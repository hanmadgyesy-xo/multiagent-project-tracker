# AGENTS.md — Multi-Agent Project Tracker

This file governs **ChatGPT / Codex**, **GitHub Copilot**, **Antigravity**, and any other AI agent working inside `multiagent-project-tracker/`.

> **Path customization note:** If you have a global `AGENTS.md` or Obsidian task vault outside this repo, read that first (for example `<MASTER_INSTRUCTIONS_PATH>/AGENTS.md`).

## Mandatory Startup Sequence
1. Read your global `<MASTER_INSTRUCTIONS_PATH>/AGENTS.md` (if present) for owner-specific rules, No-Delete policy, credit protection, and Obsidian reconciliation.
2. Read `SKILL.md` in this folder for the exact project structure, checkpointing, and handoff rules.
3. Open the target `proj-<name>-<year>/` folder in this Obsidian workspace and read `START_HERE.md`, `HANDOFF.md`, and your assigned `<short><year>-<role>/` files before making any edits.

## Non-Negotiable Agent Rules
- **Obsidian-first Markdown:** Keep all project notes, frontmatter, and links clean and Obsidian-compatible.
- **No fabrication:** Never invent file paths, test results, or completed work.
- **No assumptions:** Only follow what is written in the project files and verified on disk. If information is missing, **stop and ask the owner**.
- **Update as you go:** Write checkpoints to `<short><year>-<role>/WORKLOG.md` and `HANDOFF.md` during work so nothing is lost if usage runs out.
- **Big handoff at the end:** Leave `HANDOFF.md` and `JOURNAL.md` completely up to date so the next agent can resume immediately without guessing.
- **No-delete rule:** Archive any existing file into `Recycle_Bin/` with a timestamp before replacing it.
