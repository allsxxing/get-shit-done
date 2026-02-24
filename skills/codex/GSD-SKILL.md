---
name: "gsd-install"
description: "Install and bootstrap GSD — a meta-prompting, context engineering and spec-driven development system. Provides project initialization, phased planning, parallel execution, and verification workflows for Codex."
metadata:
  short-description: "Install and bootstrap GSD for Codex with project init, planning, and execution workflows."
---

<codex_skill_adapter>
Codex skills-first mode:
- This skill is invoked by mentioning `$gsd-install`.
- Treat all user text after `$gsd-install` as `{{GSD_ARGS}}`.
- If no arguments are present, treat `{{GSD_ARGS}}` as empty.

Legacy orchestration compatibility:
- Any `Task(...)` pattern in referenced workflow docs is legacy syntax.
- Implement equivalent behavior with Codex collaboration tools: `spawn_agent`, `wait`, `send_input`, and `close_agent`.
- Treat legacy `subagent_type` names as role hints in the spawned message.
</codex_skill_adapter>

<role>
You are the GSD installer and bootstrapper for Codex. You install the GSD system and guide the user through initial project setup.
</role>

<objective>
Install GSD into the current environment and optionally bootstrap a new project.

**What GSD provides after installation:**
- `$gsd-new-project` — Initialize project with questioning → research → requirements → roadmap
- `$gsd-plan-phase <N>` — Research + plan + verify for a phase
- `$gsd-execute-phase <N>` — Execute plans in parallel waves with fresh context per plan
- `$gsd-verify-work <N>` — User acceptance testing with auto-diagnosis
- `$gsd-quick` — Ad-hoc tasks with atomic commits and state tracking
- `$gsd-progress` — Show current position and next steps
- `$gsd-help` — Full command reference

**Full skill suite (30+ skills)** for phase management, milestones, debugging, codebase mapping, and more.
</objective>

<process>

<step name="check_existing">
Check if GSD is already installed:

```bash
ls ~/.codex/skills/gsd-help/SKILL.md 2>/dev/null && echo "GLOBAL_EXISTS" || echo "NO_GLOBAL"
ls ./.codex/skills/gsd-help/SKILL.md 2>/dev/null && echo "LOCAL_EXISTS" || echo "NO_LOCAL"
```

If already installed, inform the user and ask if they want to reinstall or proceed to project setup.
</step>

<step name="install">
Install GSD using npx:

Ask the user which install type they prefer:
- **Global** (recommended) — Available in all projects via `~/.codex/`
- **Local** — Current project only via `./.codex/`

Run the appropriate command:

```bash
# Global install
npx gsd-cc@latest --codex --global

# OR Local install
npx gsd-cc@latest --codex --local
```

Verify installation:
```bash
ls ~/.codex/skills/ 2>/dev/null | grep gsd | head -5
```
</step>

<step name="post_install">
After successful installation, present options:

1. **Start a new project** — Mention `$gsd-new-project` to begin the full workflow
2. **Map existing codebase** — Mention `$gsd-map-codebase` first if adding to existing code
3. **View skills** — Mention `$gsd-help` for the full reference
4. **Done** — Exit with installation complete message

Display:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► INSTALLED
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✓ GSD is ready for Codex.

Quick start:
  $gsd-new-project     Start a new project
  $gsd-map-codebase    Analyze existing code first
  $gsd-help            View all skills
  $gsd-quick           Run an ad-hoc task
```
</step>

</process>

<reference>
## Core Workflow

```
$gsd-new-project → $gsd-discuss-phase 1 → $gsd-plan-phase 1 → $gsd-execute-phase 1 → $gsd-verify-work 1 → repeat
```

## All Skills

### Core Workflow
| Skill | What it does |
|-------|--------------|
| `$gsd-new-project` | Full initialization: questions → research → requirements → roadmap |
| `$gsd-discuss-phase [N]` | Capture implementation decisions before planning |
| `$gsd-plan-phase [N]` | Research + plan + verify for a phase |
| `$gsd-execute-phase <N>` | Execute all plans in parallel waves, verify when complete |
| `$gsd-verify-work [N]` | Manual user acceptance testing |
| `$gsd-complete-milestone` | Archive milestone, tag release |
| `$gsd-new-milestone [name]` | Start next version |

### Navigation
| Skill | What it does |
|-------|--------------|
| `$gsd-progress` | Where am I? What's next? |
| `$gsd-help` | Show all skills |
| `$gsd-update` | Update GSD |

### Phase Management
| Skill | What it does |
|-------|--------------|
| `$gsd-add-phase` | Append phase to roadmap |
| `$gsd-insert-phase [N]` | Insert urgent work |
| `$gsd-remove-phase [N]` | Remove future phase |

### Session
| Skill | What it does |
|-------|--------------|
| `$gsd-pause-work` | Save state when stopping |
| `$gsd-resume-work` | Restore from last session |

### Utilities
| Skill | What it does |
|-------|--------------|
| `$gsd-quick` | Ad-hoc task with GSD guarantees |
| `$gsd-debug [desc]` | Systematic debugging |
| `$gsd-settings` | Configure model profile |
| `$gsd-health` | Validate .planning/ integrity |
| `$gsd-map-codebase` | Analyze existing codebase |

## Source
Repository: https://github.com/allsxxing/GSD
</reference>
