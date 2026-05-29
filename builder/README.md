# /build

A skill for Claude Code that orchestrates [Spec Kit](https://github.com/github/spec-kit) and [Superpowers](https://github.com/obra/superpowers) into a single development workflow.

You describe what you want to build, answer questions, and the agent handles everything — from spec to plan to implementation — with TDD, systematic debugging, and code review applied automatically where they matter.

## What it does

Instead of switching between two frameworks and remembering which command to run when, `/build` gives you one linear flow:

```
/build
  → reads your existing docs (CLAUDE.md, data-architecture, etc.)
  → verifies Spec Kit and Superpowers are installed
  → walks you through spec → clarify → plan → tasks
  → annotates each task with TDD, debugging, or standard
  → implements block by block, asking for confirmation
  → summarizes what's done and what's blocked
```

Spec Kit decides **what** gets built. Superpowers decides **how** it gets built. You never think about which one is active.

## Prerequisites

- [Claude Code](https://claude.com/product/claude-code)
- [uv](https://github.com/astral-sh/uv) (`pip install uv`)
- [Spec Kit](https://github.com/github/spec-kit):
  ```bash
  uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
  ```
- [Superpowers](https://github.com/obra/superpowers) (in Claude Code):
  ```
  /plugin install superpowers@claude-plugins-official
  ```

The skill checks for both at startup and tells you exactly what's missing if anything isn't installed.

## Install

**Global (all projects):**
```bash
git clone https://github.com/YOUR_USERNAME/build-skill.git
cp -r build-skill ~/.claude/skills/build
```

**Per project:**
```bash
git clone https://github.com/YOUR_USERNAME/build-skill.git
cp -r build-skill .claude/skills/build
```

Then start a new Claude Code session. The skill is available immediately.

## Usage

In Claude Code, just say:

```
/build
```

Or any of these:
- "let's build"
- "I want to build a ..."
- "start development on ..."
- "implement this feature"

The skill takes over from there. You'll be asked questions one at a time and asked to confirm before each implementation block.

## How it handles overlap

Spec Kit and Superpowers both have planning and execution capabilities. This skill resolves who owns what:

| Concern | Owner |
|---|---|
| Product spec & requirements | Spec Kit |
| Technical plan | Spec Kit |
| Task breakdown | Spec Kit |
| TDD during implementation | Superpowers |
| Debugging during implementation | Superpowers |
| Code review between tasks | Superpowers |
| Git workflow (worktrees, branches) | Superpowers |

If both frameworks want to handle the same thing, Spec Kit wins for planning, Superpowers wins for implementation quality.

## How tasks get annotated

After Spec Kit generates the task list, the skill labels each task:

- **`[TDD]`** — Auth, payments, data integrity, external APIs, business rules, shared utilities. Tests must fail before implementation code exists.
- **`[debug]`** — Fixing broken behavior, fragile integrations, unknown root causes. Systematic four-phase debugging applies.
- **`[standard]`** — UI, config, scaffolding, migrations. Subagent-driven development with code review runs automatically.

The rule of thumb: "Would a silent bug here be hard to detect and costly to fix?" → TDD.

## Project structure

```
build-skill/
  SKILL.md       ← the skill definition
  README.md      ← this file
```

## License

MIT
