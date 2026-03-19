# Superpowers

You have access to the Superpowers skills library — a set of proven workflows for software development.

## Available Skills

Skills are located in your skills directory under `superpowers/`. Use pi's native skill loading to read them:

- **superpowers/using-superpowers** — How to find and use skills (read this first)
- **superpowers/brainstorming** — Refine ideas before writing code
- **superpowers/writing-plans** — Create detailed implementation plans
- **superpowers/subagent-driven-development** — Execute plans via subagents with two-stage review
- **superpowers/executing-plans** — Execute plans in batches with human checkpoints
- **superpowers/dispatching-parallel-agents** — Run independent tasks concurrently via subagents
- **superpowers/test-driven-development** — RED-GREEN-REFACTOR cycle
- **superpowers/systematic-debugging** — 4-phase root cause process
- **superpowers/verification-before-completion** — Verify fixes actually work
- **superpowers/using-git-worktrees** — Isolated workspace per feature branch
- **superpowers/requesting-code-review** — Pre-review checklist
- **superpowers/receiving-code-review** — Responding to feedback
- **superpowers/finishing-a-development-branch** — Merge/PR decision workflow
- **superpowers/writing-skills** — Create new skills following best practices

## Rule

**Before any task, check if a skill applies.** If there is even a 1% chance a skill is relevant, read it first. Load the `superpowers/using-superpowers` skill for the full decision flow.

## Tool Mapping (pi)

Skills reference Claude Code tools. In pi, use these equivalents:

| Skill tool | pi equivalent |
|------------|---------------|
| `Read` | `read` tool |
| `Write` | `write` tool |
| `Edit` | `edit` tool |
| `Bash` | `bash` tool |
| `TodoWrite` | `todo` tool |
| `Skill` | Read the SKILL.md file directly from the skills directory |
| `Task` (subagent) | `subagent_run(cwd, task)` → `subagent_followup(msg)` → `subagent_close()` |
| `WebSearch` | `brave-search` skill (if installed) |
| `WebFetch` | `brave-search` content extractor (if installed) |

See `superpowers/using-superpowers/references/pi-tools.md` for full details.
