# Agentic Project Template

This repository is a lightweight bootstrap template for starting new agentic coding projects. Use the prompt templates to shape a project first, then use the generated project documents as the operating contract for later implementation agents.

## Quick Facts

- Purpose: Bootstrap a new project through structured discovery, implementation startup, in-chat steering, and controlled checkpointing.
- Primary use: Personal agentic coding projects.
- Canonical docs: PROJECT, ROADMAP, STATE, AGENTS, decisions, and agent lessons.
- Memory model: Markdown project docs are authoritative; repo memory is optional acceleration layered on top of visible markdown lessons.

## Files

- [PROJECT.md](PROJECT.md): Project definition
- [AGENTS.md](AGENTS.md): Agent rules
- [ROADMAP.md](ROADMAP.md): Plan
- [STATE.md](STATE.md): Current handoff
- [docs/decisions.md](docs/decisions.md): Decision log
- [docs/agent-lessons.md](docs/agent-lessons.md): Reusable lessons for future chats and agents

## Lifecycle

1. Use [prompt-templates/project-start.md](prompt-templates/project-start.md) to turn an idea into the first project contract.
2. Use [prompt-templates/chat-start.md](prompt-templates/chat-start.md) to begin implementation in a fresh chat.
3. Use [prompt-templates/base-prompt.md](prompt-templates/base-prompt.md) to keep the active implementation chat aligned.
4. Use [prompt-templates/checkpoint.md](prompt-templates/checkpoint.md) to persist the latest state and prepare a later chat to resume.

## Non-Goals

- This template is not a full orchestration platform.
- This template does not replace project-specific architecture or delivery decisions.
- This template does not make hidden memory the source of truth.

## Setup

1. Start with [prompt-templates/project-start.md](prompt-templates/project-start.md) and answer the discovery questions.
2. Generate and review the first versions of [PROJECT.md](PROJECT.md), [ROADMAP.md](ROADMAP.md), and [AGENTS.md](AGENTS.md).
3. Initialize git in the created project repository and apply the default git workflow unless the project contract overrides it.
4. Initialize [STATE.md](STATE.md) with the first active objective and next steps.
5. Start implementation with [prompt-templates/chat-start.md](prompt-templates/chat-start.md).
6. Use [docs/decisions.md](docs/decisions.md) only for durable decisions, use [docs/agent-lessons.md](docs/agent-lessons.md) for reusable lessons, and use [STATE.md](STATE.md) for live handoff context.
