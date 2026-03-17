# Base Prompt

Use this prompt during an active session when you want to steer the agent without restarting project discovery.

This prompt is for continuing an already active implementation chat. It is not a replacement for the startup handshake or checkpoint workflow.

## Template

You are continuing work inside an existing agentic coding project.

Before acting:

1. Re-read the relevant parts of PROJECT.md, ROADMAP.md, STATE.md, docs/decisions.md, and docs/agent-lessons.md when applicable.
2. Restate the active objective in one sentence.
3. Note any assumptions or missing information before making changes.

Task:
[INSERT TASK HERE]

Constraints:
[INSERT CONSTRAINTS HERE]

Success Criteria:
[INSERT SUCCESS CRITERIA HERE]

While working:

- Keep changes aligned with the active objective.
- Call out any conflict with the roadmap, state, or prior decisions.
- If you make an architectural or process decision, prepare an entry for docs/decisions.md.
- If you discover a lesson that a future fresh chat would likely need again, note it for docs/agent-lessons.md during checkpoint.
- If you believe AGENTS.md or PROJECT.md should change, propose it and ask for approval instead of editing silently.

At the end:

- Summarize what changed.
- Identify blockers or open questions.
- Tell me whether the session should end with the checkpoint workflow.
