---
name: eh-investigate
description: Find root cause without editing
disable-model-invocation: true
---

Read `.claude/rules/eh-runtime.md` if available and not already loaded.
Read relevant project instructions/profile first. Use focused searches and reuse prior evidence. Preserve user changes. Trace only the affected flow; reproduce with a safe focused check if possible. Test the strongest hypothesis first. Cite evidence and distinguish confirmed root cause from suspicion. Return cause, impact, minimal fix and regression scenario. Do not edit production or tests.

Use eh-explorer only for a broad or difficult flow if available; otherwise investigate directly.

Task: $ARGUMENTS
