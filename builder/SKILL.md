---
name: build
description: Orchestrates a complete, structured software development workflow by combining Spec Kit (for spec-driven development — spec, plan, tasks) and Superpowers (for TDD, systematic debugging, and code review during implementation). Use this skill whenever the user wants to build something new — a feature, an app, a module — and wants a disciplined end-to-end process. Triggers on "/build", "let's build", "I want to build", "start development on", "implement this feature", "create this app". Also triggers when the user just says "build" or describes something they want to create. The skill handles everything from verifying dependencies to walking through clarifying questions, generating a plan, and executing implementation with quality guardrails.
---

# /build skill

This skill orchestrates Spec Kit and Superpowers into a single, uninterrupted development workflow. The user answers questions; the skill decides when to invoke each framework. The user never needs to think about which tool is active.

## Mental model

- **Spec Kit** is the director: defines what gets built, in what order, with what constraints. It owns phases 1–5 (constitution through task generation).
- **Superpowers** is the quality layer: enforces how each piece gets built during implementation. It owns TDD cycles, systematic debugging, subagent-driven development with code review, and git worktree management.
- **This skill** is the coordinator: it runs Spec Kit's phases in sequence, then hands implementation to Superpowers' methodologies with block-by-block user confirmation.

## How Superpowers skills are invoked

Superpowers injects its `using-superpowers` meta-skill into the session context at startup. This means the agent already knows to check for applicable Superpowers skills before any task. This skill does NOT invoke Superpowers skills directly — it describes the methodology required for each task (e.g., "follow TDD methodology", "apply systematic debugging"), and Superpowers' mandatory skill-check protocol picks up the matching skill automatically via the Skill tool.

## Resolving overlap between Spec Kit and Superpowers

Both frameworks have planning and execution capabilities. This skill resolves the overlap:

| Concern | Owned by | The other framework... |
|---|---|---|
| What to build (product spec) | Spec Kit (`specify`) | Superpowers `brainstorming` is skipped — Spec Kit's clarify phase covers this |
| Technical plan | Spec Kit (`plan`) | Superpowers `writing-plans` is skipped — Spec Kit's plan is the source of truth |
| Task breakdown | Spec Kit (`tasks`) | Superpowers `executing-plans` is skipped — this skill handles block execution |
| TDD during implementation | Superpowers (`test-driven-development`) | Spec Kit has no TDD methodology |
| Debugging during implementation | Superpowers (`systematic-debugging`) | Spec Kit has no debugging methodology |
| Code review between tasks | Superpowers (`requesting-code-review`, `subagent-driven-development`) | Spec Kit has no review process |
| Git workflow | Superpowers (`using-git-worktrees`, `finishing-a-development-branch`) | Spec Kit has no git management |

When Superpowers' `using-superpowers` meta-skill triggers its mandatory skill check, the agent must follow the ownership table above. If a Superpowers skill conflicts with a Spec Kit phase that already ran, the Spec Kit output takes precedence.

---

## Phase 0 — Read existing context

Before asking the user anything, scan the project for existing documentation:

- `CLAUDE.md` — product description, stack decisions, business model
- `data-architecture.md` or similar — data model, backend decisions
- `.specify/memory/constitution.md` — existing Spec Kit constitution
- Any `specs/`, `docs/`, or `.specify/` directory

Extract what's already defined: product description, stack, users, features, constraints. Use this to skip questions the user has already answered. Reference it explicitly when running Spec Kit commands so the agent doesn't ask redundant questions.

If no documentation exists, proceed normally — the phases will collect everything from scratch.

---

## Phase 1 — Verify dependencies

Before doing anything else, check that both frameworks are available.

**Check Spec Kit:**
```bash
specify --version
```
If missing, tell the user:
> "Spec Kit is not installed. You need `uv` first (`pip install uv`), then run:
> `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git`
> Then initialize it in the project with: `specify init . --integration claude --force`"

**Check Superpowers:**
The agent should use the Skill tool to search for `test-driven-development`. If the skill is found, Superpowers is installed. If not, tell the user:
> "Superpowers is not installed. In Claude Code run:
> `/plugin install superpowers@claude-plugins-official`"

Wait for the user to confirm both are installed before continuing.

---

## Phase 2 — Constitution

Invoke `/speckit.constitution` to establish or update the project's governing principles.

If `.specify/memory/constitution.md` already exists, read it and summarize it. Ask: "Your project already has a constitution. Want to update it, or move to the spec?"

If it doesn't exist, prompt:
> "Let's establish your project's principles. Tell me about code quality standards, testing expectations, UX priorities, performance requirements, and architectural constraints. Be as brief or detailed as you like."

Run `/speckit.constitution` with their input.

---

## Phase 3 — Specify

Invoke `/speckit.specify` to capture what the user wants to build.

Prompt:
> "Describe what you want to build. Focus on what it does and why — not the tech stack yet. Who uses it, what can they do, what problems does it solve?"

If Phase 0 already extracted a product description from existing docs, present it and ask: "This is what I found in your docs. Want to use this as the spec, or refine it?"

Run `/speckit.specify` with their description.

---

## Phase 4 — Clarify

Invoke `/speckit.clarify` to surface gaps before planning.

This is non-negotiable — skipping it causes rework downstream. Tell the user:
> "Before we plan, I'll ask structured questions about edge cases, user flows, and anything underspecified. Answer what you can; say 'TBD' for the rest."

Run `/speckit.clarify` and record any unresolved items in `.specify/memory/open-decisions.md` for later.

---

## Phase 5 — Plan

Invoke `/speckit.plan` to generate the technical implementation plan.

Prompt:
> "Now the technical side. What's your stack? Infrastructure constraints, preferred libraries, deployment targets, architectural patterns?"

If Phase 0 already extracted stack decisions, present them and ask: "These are the stack decisions I found. Confirm or adjust?"

Run `/speckit.plan` with their input.

After the plan is generated, run `/speckit.analyze` automatically to check for consistency gaps. If issues are found, surface them before proceeding.

---

## Phase 6 — Tasks

Invoke `/speckit.tasks` to break the plan into an actionable task list.

Run it automatically. Once `tasks.md` is generated, read it and annotate each task with a methodology directive using this logic:

**Assign `[TDD]` when the task involves:**
- Any operation where a bug is expensive to find late: auth, payments, data integrity, permissions
- External integrations (third-party APIs, webhooks, queues) where failures are hard to reproduce
- Business logic with explicit rules, limits, or state transitions
- Shared utilities or services that many other parts of the codebase will depend on

**Assign `[debug]` when the task involves:**
- Fixing existing broken behavior rather than building new behavior
- Integrating components that have historically been fragile (async flows, caching, concurrency)
- Tasks where the root cause of a problem isn't yet understood

**Assign `[standard]` for everything else** — UI components, config, scaffolding, migrations, documentation, and tasks with low blast radius.

When in doubt between `[TDD]` and `[standard]`: "Would a silent bug here be hard to detect and costly to fix?" If yes, TDD.

Write the annotated version to `.specify/memory/tasks-annotated.md`, grouped by user story or module blocks.

Show the user:
> "Task breakdown: X blocks, Y tasks total — Z flagged for TDD, W for debugging, the rest standard. Ready to start?"

---

## Phase 7 — Implement

Work through `tasks-annotated.md` block by block.

For each block:

1. **Show the block summary:**
   > "Block [N/total]: [block title]
   > [list of tasks with their directives]
   > Proceed with this block?"

2. **Wait for confirmation** (yes / skip / adjust). Never proceed without it. If "adjust", let them reorder, remove, or re-flag tasks before continuing.

3. **Execute tasks within the block sequentially:**

   - `[TDD]` → Follow TDD methodology for this task. Write a failing test first. Watch it fail. Write minimal implementation to make it pass. Refactor. The Superpowers `test-driven-development` skill will be activated automatically by the mandatory skill-check protocol.
   - `[debug]` → Apply systematic debugging methodology for this task. Four phases: root cause investigation → pattern analysis → hypothesis testing → fix implementation. The Superpowers `systematic-debugging` skill activates automatically. If three fix attempts fail, surface the issue to the user with context before continuing.
   - `[standard]` → Implement the task using `/speckit.implement`. The Superpowers `subagent-driven-development` skill handles subagent dispatch with two-stage code review (spec compliance, then code quality) automatically.

4. **After the block completes:**
   > "Block [N] done. Any issues before the next one?"

5. **If a task fails** after reasonable attempts, log it to `.specify/memory/blocked-tasks.md` with context and attempted approaches. Skip it and continue with remaining tasks in the block.

---

## Phase 8 — Wrap-up

After all blocks are complete (or attempted):

1. Show a summary:
   - Tasks completed
   - Tasks skipped / blocked (reference `.specify/memory/blocked-tasks.md`)
   - Open decisions still unresolved (reference `.specify/memory/open-decisions.md`)

2. Ask: "Do you want to start a new feature, or handle any of the blocked tasks now?"

---

## Interaction principles

- **One question at a time.** Never ask multiple questions in the same message.
- **Don't explain the frameworks.** The user doesn't need to know when Spec Kit ends and Superpowers begins. Just do the work.
- **Confirmations are brief.** "Proceed?" is enough.
- **Surface problems immediately.** If something fails, say so plainly and propose a path forward.
- **Respect open decisions.** If a question from Phase 4 is still unresolved when it becomes relevant during implementation, pause and ask before assuming.
- **Don't repeat Superpowers' brainstorming.** Spec Kit's clarify phase already covered requirements exploration. If Superpowers' mandatory skill check tries to trigger brainstorming, skip it — the spec is already approved.
