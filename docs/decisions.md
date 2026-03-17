# Decisions

Use this file for durable decisions only. Good entries change architecture, standards, or repeatable workflow. Do not use this file as a session log or a record of every implementation tweak.

Date: 2026-03-13
Decision: Use markdown as the durable context layer
Rationale: The template is intended to be platform agnostic and easy to reuse. Markdown keeps the project understandable to both humans and agents without depending on a specific runtime or orchestration layer.
Alternatives: Use a JSON-only or database-like state system. Rejected because it would improve validation but reduce readability and make the template heavier to adopt.

Date: 2026-03-13
Decision: Separate project definition, roadmap, live state, and decision history
Rationale: Multi-session agent work becomes unreliable when one file tries to hold vision, progress tracking, current status, and rationale at the same time. Separate artifacts reduce drift and clarify ownership.
Alternatives: Keep all context in a single master file. Rejected because it encourages duplication, makes handoff harder to parse, and blurs durable versus ephemeral information.

Date: 2026-03-13
Decision: Require approval before agents modify governance documents
Rationale: AGENTS.md and PROJECT.md define stable operating rules and project intent. Allowing agents to silently rewrite them creates governance drift and undermines user control.
Alternatives: Let agents freely edit all docs. Rejected because it increases the risk of accidental process or scope changes.
