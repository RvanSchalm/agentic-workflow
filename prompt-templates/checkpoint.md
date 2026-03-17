SESSION CHECKPOINT & STATE PERSISTENCE

We are concluding this session. You are now tasked with updating the project's durable memory to ensure the next agent (or next session) can resume with 100% context. Please perform the following steps:

1. Update STATE.md
Completely rewrite STATE.md to reflect the current snapshot. Do not delete the headers, but update the content under each:

- Active Objective: What was the singular goal of this session?
- Status & Progress: List what was completed. Use [x] for done and [/] for partially done.
- Blockers: Identify any technical hurdles, missing info, or bugs that stopped progress.
- Session Memory: Record "Episodic" knowledge—specifically any mistakes made, "gotchas" discovered in the code, or specific logic that was difficult to implement.
- Next Steps: List the immediate next 3 actions the next agent should take.

Before you finalize STATE.md, verify that its contents do not contradict ROADMAP.md or the most recent decision entries.

2. Update docs/decisions.md (ADR)
If we made any significant architectural choices (e.g., choosing a library, changing a data structure, or defining a new API pattern), append a new entry to docs/decisions.md using this format:

Date: [Current Date]
Decision: [Short title]
Rationale: [Why we did it]
Alternatives: [What we rejected and why]

Only append durable decisions. Do not log every trivial implementation detail.

3. Update docs/agent-lessons.md
If this session uncovered a reusable lesson that future fresh chats would likely benefit from more than once, append it to docs/agent-lessons.md.

- Good candidates: recurring setup pitfalls, debugging traps, reliable fixes, workflow shortcuts, or known false starts.
- Do not add one-off details that only matter for the immediate next session; keep those in STATE.md instead.
- Do not store architecture or governance changes here; those belong in docs/decisions.md or the core project docs.

Use this format:

Date: [Current Date]
Context: [Feature, workflow, environment, or scenario]
Problem: [What went wrong or what agents are likely to trip over]
Fix: [What worked]
Avoid Next Time: [What not to repeat]
References: [Relevant files, commands, or notes]

4. Optional Repo Memory Promotion
If repo-scoped memory is available and the lesson from step 3 is likely to improve future retrieval speed, store a concise version there as well.

- Repo memory is secondary, not primary.
- Do not store a lesson in repo memory unless it already exists in docs/agent-lessons.md.
- Prefer repo memory only for lessons that are likely to be reused across multiple fresh chats.

5. Proposed Changes to Core Docs
If you believe AGENTS.md, PROJECT.md, or ROADMAP.md are now outdated based on today's work:
- Do not edit them yet.
- List the proposed change and explain your Rationale.
- Ask for my permission to apply these changes.

6. Session Close Report
Provide a compact handoff report with:
- What changed
- What remains unfinished
- Whether the repository is in a stable state for the next session
- If git is required in this project, include branch, commit, push, and PR status

Final Action: Once you have updated the files, provide a one-sentence "Resume Command" that I can paste into the next chat to help the next agent hit the ground running.