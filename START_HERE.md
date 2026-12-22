# Multi-Agent Project Tracker

**Purpose:** One shared, **Obsidian-required** project tracker and handoff system designed for **Antigravity**, **GitHub Copilot**, and **ChatGPT / Codex**. Every agent reads the same paper, updates as they go, and leaves a zero-guesswork handoff at the end.

## Folder Structure

```text
multiagent-project-tracker/
├── START_HERE.md                  # You are here
├── SKILL.md                       # Antigravity / agent skill definition
├── AGENTS.md                      # Codex / ChatGPT / universal agent instructions
├── .github/
│   └── copilot-instructions.md    # GitHub Copilot instructions
├── _templates/                    # Copyable templates for new projects & roles
│   └── proj-template/
│       ├── START_HERE.md
│       ├── HANDOFF.md
│       ├── JOURNAL.md
│       └── role-template/
│           ├── START_HERE.md
│           └── WORKLOG.md
└── proj-<name>-<year>/            # Example: proj-myapp-2026
    ├── START_HERE.md              # Project-specific rules, goal & boundaries
    ├── HANDOFF.md                 # Single living "pick up right here" baton
    ├── JOURNAL.md                 # Chronological session log across all agents
    └── <short><year>-<role>/      # Custom role/workstream folder(s) for this project
        ├── START_HERE.md
        └── WORKLOG.md
```

## Quick Start for Any Agent

1. **Read first:** Read any local `OWNER_LOCAL.md` / global `AGENTS.md` (if present), plus `AGENTS.md` and `SKILL.md` in this folder.
2. **Open the project:** Locate `proj-<name>-<year>/` and read its `START_HERE.md` and `HANDOFF.md` before doing any work.
3. **Check your role:** Open your assigned `<short><year>-<role>/` folder and read its `START_HERE.md` and `WORKLOG.md`.
4. **Assume nothing:** Only follow what is on the paper and verified in the actual files. If information is missing or unclear, **stop and ask the owner**.
5. **Update as you go:** Update `HANDOFF.md` and your role `WORKLOG.md` at meaningful checkpoints (and before usage/context runs low).
6. **Big end-of-session handoff:** Before finishing, complete the full handoff checklist in `HANDOFF.md` and append a session entry to `JOURNAL.md`.
