# GSD Global Install Guide

Setup guide for installing GSD globally for Claude Code and Codex runtimes.

---

## Phase 1 — Prerequisites

Confirm before running installer:

| Requirement | Command | Min Version |
|-------------|---------|-------------|
| Node.js | `node -v` | v18+ |
| Claude Code | `claude --version` | Any (authenticated) |
| Codex CLI | `codex --version` | Any |
| Config dir | `ls ~/.claude/` | Directory must exist |

> **Note:** Codex is optional. Skipping it means Codex install targets (`~/.codex/prompts/`) will not be configured, but Claude Code install targets will still work.

---

## Phase 2 — Install

```bash
# Primary package name
npx gsd-cc@latest
```

```bash
# Canonical fallback (use if primary fails with 404)
npx get-shit-done-cc@latest --global
```

**Install targets:**
- `~/.claude/commands/gsd/` — Claude Code slash commands
- `~/.claude/get-shit-done/` — Workflows and agents
- `~/.claude/hooks/` — Session hooks (update check, context monitor)
- `~/.codex/prompts/` — Codex prompts (if Codex is installed)

---

## Phase 3 — Permissions

**Option A — Skip permissions prompt (recommended for local dev):**

```bash
claude --dangerously-skip-permissions
```

**Option B — Allowlist in `~/.claude/settings.json`:**

Add these entries to the `permissions.allow` array:

```json
{
  "permissions": {
    "allow": [
      "Bash(date:*)",
      "Bash(echo:*)",
      "Bash(cat:*)",
      "Bash(ls:*)",
      "Bash(mkdir:*)",
      "Bash(git add:*)",
      "Bash(git commit:*)",
      "Bash(git status:*)",
      "Bash(git log:*)"
    ]
  }
}
```

The installer also adds hooks to `settings.json` automatically:
- `SessionStart` — version update check
- `PostToolUse` — context window monitor
- `Stop` — git state check
- `statusLine` — GSD status display

---

## Phase 4 — Verification

> Restart each runtime before verifying.

| Runtime | Command | Expected Output |
|---------|---------|-----------------|
| Claude Code | `/gsd:help` | Full GSD command list |
| Gemini CLI | `/gsd:help` | Full GSD command list |
| Codex | `$gsd-help` | GSD commands listed |

**If commands are not found:**

```bash
# Check files exist
ls ~/.claude/commands/gsd/

# Re-run installer
npx get-shit-done-cc@latest --global
```

---

## Phase 5 — Smoke Test

Run inside Claude Code to confirm full install:

```
/gsd:help          # Confirms install + full command list
/gsd:whats-new     # Confirms latest version active
/gsd:progress      # Confirms state management initialized
```

**Docker / container path fix:**

```bash
CLAUDE_CONFIG_DIR=/home/youruser/.claude npx get-shit-done-cc@latest --global
```

---

## GSD Command Reference

| Command | Function |
|---------|----------|
| `/gsd:new-project` | Init: interview → research → requirements → roadmap |
| `/gsd:discuss-phase [N]` | Lock vision before planning |
| `/gsd:plan-phase [N]` | Research + create + verify atomic task plans |
| `/gsd:execute-phase <N>` | Parallel execution in fresh 200k context windows |
| `/gsd:verify-work [N]` | UAT with auto-debug on failure |
| `/gsd:map-codebase` | Pre-analysis for existing brownfield codebases |
| `/gsd:debug [description]` | Systematic debug with persistent state |
| `/gsd:complete-milestone` | Archive + tag release |
| `/gsd:new-milestone [name]` | Start next version cycle |
| `/gsd:progress` | Check current state and route to next action |
| `/gsd:health` | Diagnose install and config issues |
| `/gsd:update` | Update GSD to latest version |
