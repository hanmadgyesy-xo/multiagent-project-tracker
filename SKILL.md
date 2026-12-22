---
name: multiagent-project-tracker
description: Cross-tool project tracking and zero-guesswork handoff system for Antigravity, GitHub Copilot, and ChatGPT/Codex. Use when starting, resuming, checkpointing, or handing off any project under Hann_Kit/multiagent-project-tracker (proj-<name>-<year>). Enforces paper-only truth, no assumptions, live checkpointing before usage runs out, and Obsidian-compatible Markdown records.
---

# Multi-Agent Project Tracker

Use this skill whenever working on a project tracked under `/Users/hannahmadgyesy/Documents/Master Instructions/Hann_Kit/multiagent-project-tracker/` (or its standalone Obsidian vault once promoted).

## Core Non-Negotiable Rules

1. **Never make things up.** Only state file paths, symbol names, behaviors, and verification results you directly observed.
2. **Assume nothing.** Never guess what a previous agent meant or fill in missing requirements from memory. If required information is missing, ambiguous, or contradictory, **stop and ask Hannah**.
3. **Follow what is on the paper.** Your authority order is:
   - Hannah's latest explicit instruction in the current chat
   - `/Users/hannahmadgyesy/Documents/Master Instructions/AGENTS.md` & `Hann_Kit/DECISION-GRID.md`
   - The project's `START_HERE.md` and `HANDOFF.md`
   - Your assigned role folder's `START_HERE.md` and `WORKLOG.md`
   - Verified current source files on disk
4. **No-delete rule:** Never permanently delete or silently overwrite existing files. Move the complete original into the owning `Recycle_Bin/` with a timestamp first, write the full replacement, and verify both.
5. **Respect tool & approval gates:** No visual/taste decisions, account/privacy changes, paid actions, surprise Codex usage, or public launches without Hannah's explicit approval.

## Required Folder & Naming Convention

- **Tracker root:** `Hann_Kit/multiagent-project-tracker/`
- **Project folder:** `proj-<name>-<year>` (example: `proj-briefprompt-2026`, `proj-testtest-2027`)
  - `START_HERE.md` — Project goal, boundaries, approved decisions, first finish line
  - `HANDOFF.md` — Single living "pick up right here" baton
  - `JOURNAL.md` — Chronological session log across all agents
- **Role folders inside each project:** `<short><year>-<role>` (examples: `bp2026-editor/`, `bp2026-tester/`)
  - `START_HERE.md` — Role scope and boundaries
  - `WORKLOG.md` — Running checkpoint log for that role

Create new project and role folders by copying `_templates/proj-template/` (never invent a different structure). When a project grows into its own Obsidian vault, keep this same structure inside the vault.

## Workflow: Start, Checkpoint, and Handoff

### 1. Starting or Resuming a Session
1. Read `proj-<name>-<year>/START_HERE.md` and `proj-<name>-<year>/HANDOFF.md`.
2. Read your role's `<short><year>-<role>/START_HERE.md` and `WORKLOG.md`.
3. Verify the actual files on disk match what `HANDOFF.md` says. Do not treat the handoff as proof that nothing changed.
4. If anything critical is missing or unclear, **stop and ask Hannah** before editing.

### 2. During the Session (Checkpoint As You Go)
- Update `<short><year>-<role>/WORKLOG.md` and `HANDOFF.md` after every meaningful milestone **and** whenever usage or context is getting low.
- Never wait until the very end if there is a risk of hitting a usage limit or session cutoff.

### 3. End-of-Session Big Handoff
Before ending your turn or handing off to Antigravity, GitHub Copilot, or ChatGPT/Codex:
1. Update `HANDOFF.md` with:
   - **Pick Up Right Here:** Exact next step, file path, and assigned role
   - **What Changed:** Exact modified/created paths (and `Recycle_Bin/` archive paths)
   - **Verification Status:** Exact commands run + pass/fail, plus what was **not** tested yet
   - **Blockers / Questions for Hannah:** Anything needing her decision
2. Append a timestamped entry to `JOURNAL.md` (tool/agent used, role, summary, verification, next step).
3. Reconcile task status with Obsidian (`Hann_Kit/T, M, G, T/`) and `Agent_Live_Journal.txt` per `Master Instructions/AGENTS.md`.
