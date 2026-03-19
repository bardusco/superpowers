# Superpowers for pi

Guide for using Superpowers with [pi coding agent](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent).

## Quick Install

Tell pi:

```
Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.pi/INSTALL.md
```

## Manual Installation

### Prerequisites

- [pi coding agent](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent) installed:
  ```bash
  npm install -g @mariozechner/pi-coding-agent
  ```
- Git

### Steps

1. Clone the repo:
   ```bash
   git clone https://github.com/obra/superpowers.git ~/.pi/superpowers
   ```

2. Create the skills symlink:
   ```bash
   # User-level (available in all projects)
   mkdir -p ~/.pi/agent/skills
   ln -s ~/.pi/superpowers/skills ~/.pi/agent/skills/superpowers
   ```

3. Inject bootstrap context into your agent config:
   ```bash
   cat ~/.pi/superpowers/.pi/bootstrap.md >> ~/.pi/agent/AGENTS.md
   ```

4. Restart pi (start a new session).

### Project-level install

To scope Superpowers to a single project:

```bash
# Skills
mkdir -p .pi/skills
ln -s ~/.pi/superpowers/skills .pi/skills/superpowers

# Bootstrap context
cat ~/.pi/superpowers/.pi/bootstrap.md >> AGENTS.md
```

## How It Works

pi has native skill discovery — it scans skill directories for `SKILL.md` files, reads their
YAML frontmatter descriptions, and presents available skills to the agent at session start.

The bootstrap block appended to `AGENTS.md` injects superpowers awareness into every
session: it lists available skills, enforces the skill-check discipline, and provides the
pi tool mapping so the agent knows how to invoke platform-specific tools.

### Tool Mapping

Skills are written using Claude Code tool names. pi uses equivalent built-in tools:

| Skill references | pi equivalent |
|-----------------|---------------|
| `Read` | `read` |
| `Write` | `write` |
| `Edit` | `edit` |
| `Bash` | `bash` |
| `TodoWrite` | `todo` |
| `Skill` tool | `read` the SKILL.md file directly |
| `Task` (subagent dispatch) | `subagent_run` / `subagent_followup` / `subagent_close` |
| `WebSearch` | `brave-search` skill (if installed) |
| `WebFetch` | `brave-search` content extractor (if installed) |

See `skills/using-superpowers/references/pi-tools.md` for the full reference.

### Subagent Support

pi has **full subagent support** via the pi SDK. Skills that rely on the `Task` tool for
subagent dispatch — including `subagent-driven-development` and `dispatching-parallel-agents`
— work natively in pi.

```
subagent_run(cwd, task)       — Dispatch a subagent in a project directory
subagent_followup(message)    — Continue an active subagent session
subagent_close()              — Close the active subagent session
```

The subagent loads the project's `AGENTS.md`, skills, and extensions automatically,
giving each dispatched agent the correct context for its task.

## Usage

Skills are discovered automatically at session start. pi activates them when:
- You mention a skill by name (e.g., "use brainstorming")
- The task matches a skill's description
- The `using-superpowers` skill directs pi to check for a relevant skill

### Personal Skills

Create your own skills in `~/.pi/agent/skills/`:

```bash
mkdir -p ~/.pi/agent/skills/my-skill
```

Create `~/.pi/agent/skills/my-skill/SKILL.md`:

```markdown
---
name: my-skill
description: Use when [condition] - [what it does]
---

# My Skill

[Your skill content here]
```

The `description` field determines when pi activates a skill automatically.

### Project Skills

Create project-specific skills in `.pi/skills/` within your project directory. Project
skills take priority over user-level skills.

## Updating

```bash
cd ~/.pi/superpowers && git pull
```

Skills and the bootstrap update instantly through the symlink.

## Uninstalling

```bash
rm ~/.pi/agent/skills/superpowers
rm -rf ~/.pi/superpowers
```

Remove the bootstrap block from `~/.pi/agent/AGENTS.md` (the section between
`# Superpowers` markers).

## Troubleshooting

### Skills not showing up

1. Verify the symlink: `ls -la ~/.pi/agent/skills/superpowers`
2. Check skills exist: `ls ~/.pi/superpowers/skills`
3. Start a new pi session — skills are discovered at startup

### Bootstrap not active

Check that `~/.pi/agent/AGENTS.md` contains the bootstrap block:

```bash
grep "Superpowers" ~/.pi/agent/AGENTS.md
```

If missing, re-run:

```bash
cat ~/.pi/superpowers/.pi/bootstrap.md >> ~/.pi/agent/AGENTS.md
```

### Subagent skills not working

Subagent support requires `@mariozechner/pi-coding-agent` v0.33.0 or later.
Check your version: `pi --version`

## Getting Help

- Report issues: https://github.com/obra/superpowers/issues
- Main documentation: https://github.com/obra/superpowers
- pi coding agent: https://github.com/badlogic/pi-mono
