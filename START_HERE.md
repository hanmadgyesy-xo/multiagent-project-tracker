# Multi-Agent Project Tracker

**Owner:** Hannah (Hann)  
**Purpose:** One shared, Obsidian-ready project tracker and handoff system designed for **Antigravity**, **GitHub Copilot**, and **ChatGPT / Codex**. Every agent reads the same paper, updates as they go, and leaves a zero-guesswork handoff at the end.

## Folder Structure

```text
multiagent-project-tracker/
├── START_HERE.md                  # You are here
├── SKILL.md                       # Antigravity / agent skill definition
├── AGENTS.md                      # Codex / ChatGPT / universal agent instructions
├── .github/
│   └── copilot-instructions.md    # GitHub Copilot instructions
├── _templates/                    # Copyable templates for new projects & roles
│   ├── proj-template/
│   │   ├── START_HERE.md
│   │   ├── HANDOFF.md
│   │   ├── JOURNAL.md
│   │   └── role-template/
│   │       ├── START_HERE.md
│   │       └── WORKLOG.md
└── proj-<name>-<year>/            # Example: proj-briefprompt-2026, proj-testtest-2027
    ├── START_HERE.md              # Project-specific rules, goal & boundaries
    ├── HANDOFF.md                 # Single living "pick up right here" baton
    ├── JOURNAL.md                 # Chronological session log across all agents
    ├── <short><year>-editor/      # Example: bp2026-editor
    │   ├── START_HERE.md
    │   └── WORKLOG.md
    └── <short><year>-tester/      # Example: bp2026-tester
        ├── START_HERE.md
        └── WORKLOG.md
```

## Quick Start for Any Agent

1. **Read first:** Read `/Users/hannahmadgyesy/Documents/Master Instructions/AGENTS.md` and `Hann_Kit/DECISION-GRID.md`.
2. **Open the project:** Locate `proj-<name>-<year>/` and read its `START_HERE.md` and `HANDOFF.md` before doing any work.
3. **Check your role:** Open your assigned role folder (e.g., `bp2026-editor/` or `bp2026-tester/`) and read its `START_HERE.md` and `WORKLOG.md`.
4. **Assume nothing:** Only follow what is on the paper and verified in the actual files. If information is missing or unclear, **stop and ask Hannah**.
5. **Update as you go:** Update `HANDOFF.md` and your role `WORKLOG.md` at meaningful checkpoints (and before usage/context runs low).
6. **Big end-of-session handoff:** Before finishing, complete the full handoff checklist in `HANDOFF.md` and append a session entry to `JOURNAL.md`.
