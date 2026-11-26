---
name: eh-refactor
description: Refactor without changing behavior
disable-model-invocation: true
---

Read `.claude/rules/eh-runtime.md` if available and not already loaded.
Read relevant project instructions/profile first. Use focused searches and reuse prior evidence. Preserve user changes. Identify a concrete reason and behavior contract. Establish focused baseline tests, make one small coherent change, run the same checks, and verify public interfaces. Avoid unrelated cleanup.
If local learning is enabled in the profile, apply the learning limits below only for material new facts or state; otherwise do not write memory. Memory caps: PROJECT.md ~2200 characters; LEARNINGS.md <= 10 evidence-backed bullets; STATE.md <= 150 words with goal, decisions, changed paths, actual checks, blockers and next action. No rewrite if no meaningful delta. If memory writes are disabled or absent, ask only if persistence is necessary; otherwise return a compact summary.

Task: $ARGUMENTS
