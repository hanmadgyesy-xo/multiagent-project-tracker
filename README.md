# Multi-Agent Project Tracker

A zero-guesswork, **Obsidian-required** project tracking and handoff skill for switching cleanly between **Antigravity**, **GitHub Copilot**, and **ChatGPT / Codex**.

Every agent reads the same project paper, logs checkpoints as they go (before usage or context runs out), and leaves a structured final handoff so the next agent can pick up *right where you left off* without guessing or wasting credits.

---

## Requirements (Before You Start)

- **Obsidian (Required):** This tracker is designed as an Obsidian-ready Markdown workspace. Open `multiagent-project-tracker/` (or each individual `proj-<name>-<year>/` folder once a project starts) as an Obsidian vault.
- **At least one supported AI coding agent** (built for switching across all three):
  - **Antigravity** (reads `SKILL.md` via `~/.agents/skills/multiagent-project-tracker`)
  - **GitHub Copilot** (reads `.github/copilot-instructions.md`)
  - **ChatGPT / Codex** (reads `AGENTS.md`)

---

## Non-Negotiable Rules

1. **Paper-only truth — never make things up.** Agents may only state file paths, symbol names, behaviors, and test results they directly observed.
2. **Assume nothing.** If required information is missing, ambiguous, or contradictory, the agent must **stop and ask the owner** instead of guessing.
3. **Checkpoint as you go.** Agents update their role `WORKLOG.md` and `HANDOFF.md` at meaningful milestones and whenever usage/context is running low.
4. **Big end-of-session handoff.** Before finishing, the agent updates `HANDOFF.md` and `JOURNAL.md` with exact stopping points, changed files, honest verification status (passed / failed / not tested), and the exact next step.
5. **No-delete preservation (`Recycle_Bin/`).** Never permanently delete or silently overwrite existing files — archive the complete original into a timestamped `Recycle_Bin/` first, then write the replacement and verify both.

---

## Folder Structure

```text
multiagent-project-tracker/
├── README.md                      # Setup & rules overview
├── START_HERE.md                  # Quick-start guide
├── SKILL.md                       # Antigravity / agent skill definition
├── AGENTS.md                      # ChatGPT / Codex / universal agent rules
├── .github/
│   └── copilot-instructions.md    # GitHub Copilot instructions
├── _templates/
│   └── proj-template/             # Copy to create a new proj-<name>-<year>/
│       ├── START_HERE.md
│       ├── HANDOFF.md
│       ├── JOURNAL.md
│       └── role-template/
│           ├── START_HERE.md
│           └── WORKLOG.md
└── proj-<name>-<year>/            # Your local projects (git-ignored by default)
    ├── START_HERE.md
    ├── HANDOFF.md
    ├── JOURNAL.md
    └── <short><year>-<role>/      # Name roles/workstreams however your project needs
        ├── START_HERE.md
        └── WORKLOG.md
```

---

## Setup

1. **Clone this repository** to your local machine.
2. **Open in Obsidian:** Open the folder (or your `proj-<name>-<year>/` folder) as a vault in **Obsidian**.
3. **Link for Antigravity (optional if using Antigravity):**
   ```bash
   ln -s /path/to/multiagent-project-tracker ~/.agents/skills/multiagent-project-tracker
   ```
4. **Customize owner rules (optional):** If you keep your own global `AGENTS.md` or central Obsidian vault outside this folder, point to it in a local git-ignored `OWNER_LOCAL.md` or inside each project's `START_HERE.md`.
5. **Start a project:** Copy `_templates/proj-template/` to `proj-<name>-<year>/` (for example `proj-myapp-2026`), duplicate `role-template/` into as many `<short><year>-<role>/` folders as your project needs (named for whatever roles or workstreams fit), and fill in `START_HERE.md`.

> **Privacy note:** `proj-*/`, `OWNER_LOCAL.md`, and `Recycle_Bin/` are listed in `.gitignore` so your private project notes, local paths, and archives are not accidentally pushed if you fork or clone this as a public skill repo.
