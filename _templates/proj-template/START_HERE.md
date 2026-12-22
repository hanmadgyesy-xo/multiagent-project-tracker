---
project: "<proj-name-year>"
status: "active"
created: "YYYY-MM-DD"
owner: "<Owner Name>"
---

# START HERE — `<proj-name-year>`

## 1. Project Identity
- **Project Name:** `<Name>`
- **Project Folder:** `proj-<name>-<year>`
- **Short Prefix:** `<short><year>` (used for role folders, e.g. `bp2026-editor`, `bp2026-tester`)
- **Goal:** `<One clear sentence of what this project is building>`
- **First Finish Line:** `<Concrete milestone that defines v1 done>`

## 2. Hard Rules for Every Agent (Antigravity, Copilot, Codex/ChatGPT)
1. **Never make things up.** Only state file paths, symbol names, behaviors, and test results you directly observed.
2. **Assume nothing.** If something is missing, ambiguous, or contradictory, **stop and ask the owner** before proceeding.
3. **Follow what's on the paper.** Follow this `START_HERE.md`, `HANDOFF.md`, and your global `AGENTS.md` (if configured).
4. **No-delete rule:** Never permanently delete or silently overwrite existing files. Move the complete original to `Recycle_Bin/` with a timestamp first, then write the full replacement and verify both.
5. **Approval gates:** Do not make visual/taste decisions, account/privacy changes, paid/Codex-credit calls, or public launches without the owner's explicit approval.

## 3. Role Folders
- `<short><year>-editor/` — Implementation, edits, and code/content updates.
- `<short><year>-tester/` — Verification, QA checks, edge cases, and bug reports.
*(Add more `<short><year>-<role>/` folders only when needed.)*

## 4. Linked Vaults & Authorities (Configure per Owner)
- **Global Master Instructions:** `<path/to/AGENTS.md or N/A>`
- **Decision Grid / Governance:** `<path/to/DECISION-GRID.md or N/A>`
- **Central Obsidian Tasks Vault:** `<path/to/Obsidian-Vault or N/A>`
- **Project Vault / Repo (when created):** `<path or TBD>`
