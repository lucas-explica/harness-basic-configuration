---
name: eh-review
description: Review changes without editing
disable-model-invocation: true
---

Read `.claude/rules/eh-runtime.md` if available and not already loaded.
Read relevant project instructions/profile first. Use focused searches and reuse prior evidence. Preserve user changes. Inspect diff and relevant callers/tests; prioritize correctness, authorization, data integrity, concurrency and failure paths when relevant. Use one independent read-only reviewer for high-risk work if available. Report up to 5 material findings with severity, path:line, evidence and minimal fix. No invented findings.

Prefer eh-reviewer for material risk if available; otherwise review directly.

Task: $ARGUMENTS
