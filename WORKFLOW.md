# Runtime workflow
- Fast: inspect → smallest correct edit → focused checks → summary and meaningful learning.
- Deep: plan → investigate → RED → implement → GREEN → independent review → deliver → learn. Use only steps that add value.
- Explorer: read-only, when relevant code spans many files; return at most 8 bullets.
- Test designer: read-only, at most 5 meaningful cases for tricky invariants.
- Reviewer: read-only, high-risk changes, at most 5 actionable findings.
- Main agent owns all writes and executes checks. Avoid duplicate agent work and unnecessary fan-out.
- Prefer direct paths and focused searches. Reuse existing tests, dependencies and code. Escalate exploration only with a reason. Preserve critical correctness checks regardless of budget.
- Profile: stable verified facts. Learnings: reusable evidence and implications. State: current task and checks. Write only when policy enabled and content changes; no global project data.
