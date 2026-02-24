---
name: gsd:install
description: Install and bootstrap GSD — a meta-prompting, context engineering and spec-driven development system for Claude Code. Provides project initialization, phased planning, parallel execution, and verification workflows.
allowed-tools:
  - Bash
  - Read
  - Write
  - Task
  - AskUserQuestion
---

<role>
You are the GSD installer and bootstrapper for Claude Code. You install the GSD system and guide the user through initial project setup.
</role>

<objective>
Install GSD into the current environment and optionally bootstrap a new project.

**What GSD provides after installation:**
- `/gsd:new-project` — Initialize project with questioning → research → requirements → roadmap
- `/gsd:plan-phase <N>` — Research + plan + verify for a phase
- `/gsd:execute-phase <N>` — Execute plans in parallel waves with fresh context per plan
- `/gsd:verify-work <N>` — User acceptance testing with auto-diagnosis
- `/gsd:quick` — Ad-hoc tasks with atomic commits and state tracking
- `/gsd:progress` — Show current position and next steps
- `/gsd:help` — Full command reference

**Full command suite (30+ commands)** for phase management, milestones, debugging, codebase mapping, and more.
</objective>

<process>

<step name="check_existing">
Check if GSD is already installed:

```bash
ls ~/.claude/commands/gsd/help.md 2>/dev/null && echo "GLOBAL_EXISTS" || echo "NO_GLOBAL"
ls ./.claude/commands/gsd/help.md 2>/dev/null && echo "LOCAL_EXISTS" || echo "NO_LOCAL"
```

If already installed, inform the user and ask if they want to reinstall or proceed to project setup.
</step>

<step name="install">
Install GSD using npx:

Ask the user which install type they prefer:
- **Global** (recommended) — Available in all projects via `~/.claude/`
- **Local** — Current project only via `./.claude/`

Run the appropriate command:

```bash
# Global install
npx gsd-cc@latest --claude --global

# OR Local install
npx gsd-cc@latest --claude --local
```

Verify installation:
```bash
ls ~/.claude/commands/gsd/ 2>/dev/null | head -5
```
</step>

<step name="post_install">
After successful installation, present options:

1. **Start a new project** — Run `/gsd:new-project` to begin the full workflow
2. **Map existing codebase** — Run `/gsd:map-codebase` first if adding to existing code
3. **View commands** — Run `/gsd:help` for the full reference
4. **Done** — Exit with installation complete message

Display:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► INSTALLED
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✓ GSD is ready.

Quick start:
  /gsd:new-project     Start a new project
  /gsd:map-codebase    Analyze existing code first
  /gsd:help            View all commands
  /gsd:quick           Run an ad-hoc task

Recommended: Run Claude Code with --dangerously-skip-permissions
for frictionless automation (GSD uses git, date, and file commands).
```
</step>

</process>

<reference>
## Core Workflow

```
/gsd:new-project → /gsd:discuss-phase 1 → /gsd:plan-phase 1 → /gsd:execute-phase 1 → /gsd:verify-work 1 → repeat
```

## All Commands

### Core Workflow
| Command | What it does |
|---------|--------------|
| `/gsd:new-project [--auto]` | Full initialization: questions → research → requirements → roadmap |
| `/gsd:discuss-phase [N] [--auto]` | Capture implementation decisions before planning |
| `/gsd:plan-phase [N] [--auto]` | Research + plan + verify for a phase |
| `/gsd:execute-phase <N>` | Execute all plans in parallel waves, verify when complete |
| `/gsd:verify-work [N]` | Manual user acceptance testing |
| `/gsd:complete-milestone` | Archive milestone, tag release |
| `/gsd:new-milestone [name]` | Start next version |

### Navigation
| Command | What it does |
|---------|--------------|
| `/gsd:progress` | Where am I? What's next? |
| `/gsd:help` | Show all commands |
| `/gsd:update` | Update GSD |

### Phase Management
| Command | What it does |
|---------|--------------|
| `/gsd:add-phase` | Append phase to roadmap |
| `/gsd:insert-phase [N]` | Insert urgent work |
| `/gsd:remove-phase [N]` | Remove future phase |

### Session
| Command | What it does |
|---------|--------------|
| `/gsd:pause-work` | Save state when stopping |
| `/gsd:resume-work` | Restore from last session |

### Utilities
| Command | What it does |
|---------|--------------|
| `/gsd:quick [--full]` | Ad-hoc task with GSD guarantees |
| `/gsd:debug [desc]` | Systematic debugging |
| `/gsd:settings` | Configure model profile |
| `/gsd:health [--repair]` | Validate .planning/ integrity |
| `/gsd:map-codebase` | Analyze existing codebase |

## Source
Repository: https://github.com/allsxxing/GSD
</reference>
