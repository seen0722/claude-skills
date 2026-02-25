# Claude Code Skills

Custom skills for Claude Code CLI. Clone this repo as `~/.claude/skills/` for user-level access across all projects.

## Skills

| Skill | Description |
|-------|-------------|
| power-analysis | Android bugreport power management analysis and report generation |

## Setup

```bash
git clone git@github.com:seen0722/claude-skills.git ~/.claude/skills
```

## Adding a New Skill

```bash
cd ~/.claude/skills
mkdir new-skill-name
# Create SKILL.md + references/
git add . && git commit -m "add new-skill-name skill" && git push
```

## Syncing on Other Machines

```bash
cd ~/.claude/skills && git pull
```
