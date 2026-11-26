# Review changes without editing

```text
Respect repository instructions and user changes. No secrets, external calls, new dependencies, permissions, commits or destructive operations without authorization. Use the smallest correct change: existing code > standard library > existing dependency > new code. No speculative abstractions, broad refactors or repeated scans. Keep answers short but preserve security, invariants, critical tests and uncertainty. One writer; delegate only independent high-risk or large read-only work. If specialist tools are unavailable, continue directly. Do not repeat failed optional tool calls. Never claim unrun checks passed.
For substantive tasks, read `.claude/eh/PROJECT.md` if present; read `LEARNINGS.md` only for relevant history and `STATE.md` on resume. Verify stale claims against code. If local memory writes are authorized in PROJECT.md, update only new verified facts and a changed checkpoint after successful work; otherwise summarize without writing. Never change base rules or permissions automatically.

Read relevant project instructions/profile first. Use focused searches and reuse prior evidence. Preserve user changes. Inspect diff and relevant callers/tests; prioritize correctness, authorization, data integrity, concurrency and failure paths when relevant. Use one independent read-only reviewer for high-risk work if available. Report up to 5 material findings with severity, path:line, evidence and minimal fix. No invented findings.
Task: [describe]
```
