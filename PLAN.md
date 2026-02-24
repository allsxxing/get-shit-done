# GSD Rebrand & Skills Export Plan

## Objective

Rebrand the forked repo `allsxxing/get-shit-done` to `allsxxing/GSD` with full functionality preserved, and create executable `.MD` plug-and-play skill files for **Claude SKILLS** and **Codex Skills** runtimes.

---

## Phase 1: Package Identity Rebrand

### 1.1 `package.json`
- `name`: `get-shit-done-cc` → `gsd-cc`
- `repository.url`: point to `allsxxing/GSD`
- `homepage`: point to `allsxxing/GSD`
- `bugs.url`: point to `allsxxing/GSD/issues`
- `bin`: `get-shit-done-cc` → `gsd-cc`
- `author`: preserve original + add fork attribution

### 1.2 `bin/install.js`
- Banner text: "Get Shit Done" → "GSD"
- Help text: all `npx get-shit-done-cc` → `npx gsd-cc`
- Internal repo references: `glittercowboy/get-shit-done` → `allsxxing/GSD`

### 1.3 `README.md`
- Title: `GET SHIT DONE` → `GSD`
- npm badge URLs: `get-shit-done-cc` → `gsd-cc`
- GitHub badge URLs: `glittercowboy/get-shit-done` → `allsxxing/GSD`
- Install command: `npx get-shit-done-cc@latest` → `npx gsd-cc@latest`
- All narrative references updated

### 1.4 Auxiliary Files
- `SECURITY.md`: update repo references
- `CHANGELOG.md`: add rebrand entry at top
- `.github/CODEOWNERS`: update owner
- `.github/FUNDING.yml`: update
- `.github/ISSUE_TEMPLATE/*.yml`: update repo references
- `.github/pull_request_template.md`: update if needed
- `LICENSE`: preserve original author, add fork notice

---

## Phase 2: Internal Reference Updates

### 2.1 `get-shit-done/` directory
All `.md` files in `workflows/`, `templates/`, `references/` that reference:
- `glittercowboy/get-shit-done` → `allsxxing/GSD`
- `get-shit-done-cc` (npm package) → `gsd-cc`
- `~/.claude/get-shit-done/` paths remain functional (directory name unchanged for backward compat)

### 2.2 `commands/gsd/*.md`
- Update any `glittercowboy/get-shit-done` references
- Update any `npx get-shit-done-cc` references

### 2.3 `agents/*.md`
- Update repo references in all 11 agent files

### 2.4 `hooks/*.js`
- Update `gsd-check-update.js` (npm package name for update checks)
- Update any repo URL references

### 2.5 `docs/*.md`
- Update USER-GUIDE.md and context-monitor.md references

### 2.6 `tests/*.cjs`
- Update any hardcoded package name references

---

## Phase 3: Executable .MD Plug-and-Play Skill Files

### 3.1 Claude SKILLS File (`skills/claude/GSD-SKILL.md`)
A self-contained Claude Code skill file that:
- Uses Claude Code YAML frontmatter (`name`, `description`)
- Provides a complete GSD installation and project bootstrapping skill
- Includes inline instructions for `/gsd:new-project`, `/gsd:execute-phase`, etc.
- References the rebranded `npx gsd-cc@latest` installer
- Is copy-paste ready into any `.claude/commands/` directory

### 3.2 Codex Skills File (`skills/codex/GSD-SKILL.md`)
A self-contained Codex skill file that:
- Uses Codex YAML frontmatter (`name`, `description`, `metadata`)
- Includes `<codex_skill_adapter>` header for Codex invocation
- Provides GSD installation and bootstrapping via `$gsd-install`
- Converts slash command references to `$skill-name` format
- Is copy-paste ready into any `.codex/skills/gsd-install/` directory

---

## Phase 4: Validation

- Run `node --test tests/*.test.cjs` to verify all tests pass
- Verify install.js runs without errors
- Verify all 94 files with old references have been updated

---

## Phase 5: Commit & Push

- Commit all changes with descriptive message
- Push to `claude/rebrand-gsd-install-9Hyp1` branch
