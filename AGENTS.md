# Agent Operating Rules

Use this file to define how agents should behave after a new project has been initialized from this template.

## Template Purpose

- This repository is a bootstrap template for new agentic coding projects.
- The intended lifecycle is: initialize with [prompt-templates/project-start.md](prompt-templates/project-start.md), start implementation with [prompt-templates/chat-start.md](prompt-templates/chat-start.md), continue the same chat with [prompt-templates/base-prompt.md](prompt-templates/base-prompt.md), and close or hand off with [prompt-templates/checkpoint.md](prompt-templates/checkpoint.md).
- The generated project documents become the operating contract for future implementation agents.

## Purpose

- Project name: Fill in when a new project is initialized.
- Project type: Fill in the kind of work being created, such as app, library, internal tool, migration, or prototype.
- Primary languages and frameworks: Fill in the actual stack chosen during discovery.
- Working style: Default is solo builder with agent support unless the project says otherwise.

## Required Context

Before making changes, agents must read:

- [PROJECT.md](PROJECT.md)
- [ROADMAP.md](ROADMAP.md)
- [STATE.md](STATE.md)
- [docs/decisions.md](docs/decisions.md)
- [docs/agent-lessons.md](docs/agent-lessons.md)

Treat [STATE.md](STATE.md) as the live handoff, [docs/decisions.md](docs/decisions.md) as append-only decision history, and [docs/agent-lessons.md](docs/agent-lessons.md) as the human-readable log of reusable lessons.

## File Authority

- [PROJECT.md](PROJECT.md): Project intent, scope, constraints, architecture direction, and success criteria.
- [ROADMAP.md](ROADMAP.md): Phase plan, sequencing, milestones, and change policy.
- [STATE.md](STATE.md): Current active objective, progress snapshot, blockers, recent session memory, and immediate next steps.
- [docs/decisions.md](docs/decisions.md): Durable architectural, process, and workflow decisions with rationale.
- [docs/agent-lessons.md](docs/agent-lessons.md): Reusable lessons, debugging traps, proven fixes, and workflow shortcuts that future chats may benefit from.
- This file: Operating rules, lifecycle, permissions, memory model, and project-specific agent behavior.

## Edit Permissions

- Agents may update [STATE.md](STATE.md): Yes, at the end of a session or checkpoint, and only to reflect actual current status.
- Agents may append to [docs/decisions.md](docs/decisions.md): Yes, but only for durable decisions that affect architecture, standards, or repeatable process.
- Agents may append to [docs/agent-lessons.md](docs/agent-lessons.md): Yes, but only for lessons that are likely to help future chats more than once.
- Agents may edit [ROADMAP.md](ROADMAP.md): Yes, when sequencing changes, scope shifts materially, or a phase has clearly completed.
- Agents may edit [PROJECT.md](PROJECT.md): Only with user approval or when the project-start workflow is generating the initial project contract.
- Agents may edit [AGENTS.md](AGENTS.md): Only with user approval or when the project-start workflow is generating the initial project contract.

## Memory Model

Use four layers of memory with clear roles:

1. Canonical project memory lives in [PROJECT.md](PROJECT.md), [ROADMAP.md](ROADMAP.md), [STATE.md](STATE.md), and [docs/decisions.md](docs/decisions.md). If there is a conflict, these files win.
2. Session memory lives in [STATE.md](STATE.md). Use it for recent discoveries, debugging lessons, failed approaches, and handoff context that the next chat should see immediately.
3. Reusable lessons live in [docs/agent-lessons.md](docs/agent-lessons.md). Use this file for human-visible lessons that future chats are likely to benefit from more than once, such as recurring setup pitfalls, debugging traps, proven fixes, or workflow shortcuts.
4. Repo-scoped agent memory is optional and secondary. If used, it should mirror or summarize reusable lessons that are already captured in markdown, rather than becoming the only place that those lessons exist.

Promotion rule:

- If information matters only to the immediate next chat, keep it in [STATE.md](STATE.md).
- If it is a reusable lesson that future chats will likely need again, write it to [docs/agent-lessons.md](docs/agent-lessons.md).
- If it will likely help future chats repeatedly, optionally store a concise mirror in repo-scoped memory after it has been captured in [docs/agent-lessons.md](docs/agent-lessons.md).
- If it changes the intended architecture, standards, or durable workflow, record it in [docs/decisions.md](docs/decisions.md).

## Session Lifecycle

At session start:

1. The user should start the session with [prompt-templates/chat-start.md](prompt-templates/chat-start.md).
2. After that prompt is provided, confirm the active objective from [STATE.md](STATE.md).
3. Confirm the next milestone from [ROADMAP.md](ROADMAP.md).
4. Review [docs/agent-lessons.md](docs/agent-lessons.md) when it is likely to contain reusable lessons relevant to the current task.
5. Load repo-scoped memory only when it can accelerate retrieval of lessons that are already represented in markdown.

During the session:

- Stay scoped to the active objective unless the user redirects the work.
- Record important findings, mistakes, and rationale for checkpointing.
- Flag contradictions between project definition, roadmap, and current state.
- Use [prompt-templates/base-prompt.md](prompt-templates/base-prompt.md) to steer an ongoing chat without restarting the project lifecycle.

At session end:

1. The user should end the session with [prompt-templates/checkpoint.md](prompt-templates/checkpoint.md).
2. When that prompt is provided, rewrite [STATE.md](STATE.md) to reflect the latest snapshot.
3. Append durable decisions to [docs/decisions.md](docs/decisions.md) when needed.
4. Append reusable lessons to [docs/agent-lessons.md](docs/agent-lessons.md) when they are likely to help future fresh chats.
5. Propose changes to governance documents instead of silently applying them if approval is required.
6. Promote repeat-use lessons into repo-scoped memory only when they are likely to help future fresh chats and are already captured in markdown.

## Prompt Roles

- [prompt-templates/project-start.md](prompt-templates/project-start.md): Used before implementation begins to turn an idea into the first project contract.
- [prompt-templates/chat-start.md](prompt-templates/chat-start.md): Used to start a fresh implementation chat against an existing project contract.
- [prompt-templates/base-prompt.md](prompt-templates/base-prompt.md): Used inside an already active implementation chat to steer the next task.
- [prompt-templates/checkpoint.md](prompt-templates/checkpoint.md): Used to persist current state and prepare a later chat to resume effectively.

## Runtime Assumptions

- Allowed runtimes or hosts: VS Code agent, CLI agent, or similar interactive coding environment.
- Required tools: Git for created project repositories, the relevant language runtime, package manager, test runner when available, and any project-specific tooling declared in [PROJECT.md](PROJECT.md).
- Prohibited assumptions: Do not assume cloud access, deployment credentials, external services, or optional tooling unless the project contract explicitly says they are available.
- Platform notes: This template may be edited outside a git repo while being designed, but generated projects are expected to initialize git before implementation work begins.

## Git Workflow

Git is required for generated project repositories. If a created project repo is not initialized, not active, or not accessible, agents must stop and inform the user before making implementation changes.

This template repository may temporarily exist without git while the template itself is being designed.

Agents must follow [.agents/skills/git-flow/SKILL.md](.agents/skills/git-flow/SKILL.md).

Project-specific git overrides:

- Git host: Default to GitHub unless the initialized project specifies otherwise.
- Protected branch: `main`
- Integration branch: `development`
- Exceptions to the default skill: None by default. Document any override during project initialization.

## Quality Bar

- Testing expectation: Prefer automated tests when the project supports them. If not available yet, perform explicit manual verification and record what was checked.
- Documentation expectation: Update the relevant project docs when behavior, workflow, or durable decisions change.
- Scope expectation: Prefer small, reversible changes unless the roadmap explicitly calls for a larger vertical slice.
- Performance, security, and reliability expectations: Follow project-specific requirements from [PROJECT.md](PROJECT.md); when absent, avoid unnecessary complexity and call out material risks.
