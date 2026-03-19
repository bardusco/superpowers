# pi Tool Mapping

Skills use Claude Code tool names. When you encounter these in a skill, use your pi equivalent:

| Skill references | pi equivalent |
|-----------------|---------------|
| `Read` (file reading) | `read` |
| `Write` (file creation) | `write` |
| `Edit` (file editing) | `edit` |
| `Bash` (run commands) | `bash` |
| `Grep` (search file content) | `bash` with `grep` / `rg` |
| `Glob` (search files by name) | `bash` with `find` |
| `TodoWrite` (task tracking) | `todo` (built-in pi tool) |
| `Skill` tool (invoke a skill) | Read the SKILL.md file directly using `read` |
| `Task` tool (dispatch subagent) | `subagent_run(cwd, task)` |
| `WebSearch` | `brave-search` skill (if installed) |
| `WebFetch` | `brave-search` content extractor (if installed) |

## Subagent Support

pi has **full subagent support** via the pi SDK. Unlike Gemini CLI, all skills that use
the `Task` tool for subagent dispatch work natively in pi.

Use these three tools to manage subagents:

```
subagent_run(cwd, task)       — Start a subagent session in a project directory
subagent_followup(message)    — Send a follow-up to the active subagent session
subagent_close()              — Close the active subagent session
```

The subagent loads the project's `AGENTS.md`, skills, and extensions automatically.
Only one subagent session is active at a time — close before opening a new one.

### Mapping `Task` dispatch to pi

When a skill says:
```
Dispatch implementer subagent with [task text + context]
```

In pi, do:
```
subagent_run(cwd: "<project_dir>", task: "<full task text and context>")
```

When the subagent needs follow-up:
```
subagent_followup("<additional instructions or context>")
```

When the subagent is done:
```
subagent_close()
```

### Parallel agents

Skills like `dispatching-parallel-agents` assume concurrent `Task` dispatch. In pi,
subagents are sequential (one at a time). Run them one after another and aggregate results,
or use pi's `subagent` tool with `parallel` mode if available in your version.

## TodoWrite

pi's `todo` tool manages a simple task list:

```
todo(action: "list")               — List all todos
todo(action: "add", text: "...")   — Add a new todo
todo(action: "toggle", id: N)      — Mark a todo complete/incomplete
todo(action: "clear")              — Remove all todos
```

When a skill says "create TodoWrite todo per item", use `todo(action: "add", ...)` for each task.

## Loading Skills

In Claude Code, the `Skill` tool loads a skill by name. In pi, skills are discovered from
the `SKILL.md` files in your skills directory. To load a skill:

1. Use the `read` tool on the skill's `SKILL.md` path
2. Follow the skill's instructions

pi presents available skills via their frontmatter descriptions at session start.
The skill path follows the pattern: `<skills_dir>/superpowers/<skill-name>/SKILL.md`

Example: to load `brainstorming`:
```
read("~/.pi/agent/skills/superpowers/brainstorming/SKILL.md")
```

## Additional pi tools

These tools are available in pi but have no Claude Code equivalent:

| Tool | Purpose |
|------|---------|
| `loop_manage` | Schedule recurring prompts at fixed intervals |
| `clickup_tasks` | ClickUp task management (if extension installed) |
| `clickup_search` | Search ClickUp workspace (if extension installed) |
