---
name: eh-diagnose
description: Diagnose a failing test, build or runtime check
disable-model-invocation: true
---

Read `.claude/rules/eh-runtime.md` if available and not already loaded.
Read relevant project instructions/profile first. Use focused searches and reuse prior evidence. Preserve user changes. Reproduce the exact failure; inspect the first causal error, configuration and recent relevant diff. Avoid repeatedly running identical failing commands. Do not weaken checks or modify files. Report evidence and next diagnostic or minimal fix.

Task: $ARGUMENTS
