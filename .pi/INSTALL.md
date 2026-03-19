# Installing Superpowers for pi

Complete guide for using Superpowers with [pi coding agent](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent).

## Prerequisites

- [pi coding agent](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent) installed globally:
  ```bash
  npm install -g @mariozechner/pi-coding-agent
  ```
- Git

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/obra/superpowers.git ~/.pi/superpowers
```

### 2. Register skills

pi discovers skills placed under `~/.pi/agent/skills/` (user-level) or `.pi/skills/` (project-level).

```bash
# User-level (available in all projects)
mkdir -p ~/.pi/agent/skills
ln -s ~/.pi/superpowers/skills ~/.pi/agent/skills/superpowers
```

Or for a single project:

```bash
# Project-level
mkdir -p .pi/skills
ln -s ~/.pi/superpowers/skills .pi/skills/superpowers
```

### 3. Inject bootstrap context

pi loads `AGENTS.md` at session start. Add the bootstrap block to inject superpowers awareness:

```bash
cat ~/.pi/superpowers/.pi/bootstrap.md >> ~/.pi/agent/AGENTS.md
```

Or for a single project:

```bash
cat ~/.pi/superpowers/.pi/bootstrap.md >> AGENTS.md
```

### 4. Verify

Start a new pi session and ask:

```
Tell me about your superpowers
```

The agent should describe available skills and how to use them.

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

Remove the bootstrap block from `~/.pi/agent/AGENTS.md` (between the `# Superpowers` markers).

## How It Works

pi has native skill discovery: it scans skill directories for `SKILL.md` files, reads their YAML frontmatter, and presents them to the agent at session start.

The bootstrap block in `AGENTS.md` injects the `using-superpowers` skill content and the pi tool mapping so the agent knows which skills are available and how to invoke platform-specific tools.

### Tool Mapping

Skills are written using Claude Code tool names. pi uses equivalent tools:

| Skill references | pi equivalent |
|-----------------|---------------|
| `Read` | `read` |
| `Write` | `write` |
| `Edit` | `edit` |
| `Bash` | `bash` |
| `TodoWrite` | `todo` (via pi's built-in todo tool) |
| `Skill` tool | Native skill loading (pi reads SKILL.md directly) |
| `Task` (subagent dispatch) | `subagent_run` / `subagent_followup` / `subagent_close` |
| `WebSearch` | `brave-search` skill (if installed) |
| `WebFetch` | `brave-search` content extractor (if installed) |

### Subagent Support

pi has full subagent support via the pi SDK. Skills that use the `Task` tool for subagent dispatch work natively — use `subagent_run(cwd, task)` to dispatch a subagent and `subagent_followup(message)` to continue iterating.

See `skills/using-superpowers/references/pi-tools.md` for the complete tool mapping reference.
