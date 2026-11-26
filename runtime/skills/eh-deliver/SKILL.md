---
name: eh-deliver
description: Validate acceptance criteria and summarize delivery
disable-model-invocation: true
---

Read `.claude/rules/eh-runtime.md` if available and not already loaded.
Read relevant project instructions/profile first. Use focused searches and reuse prior evidence. Preserve user changes. Inspect final diff and run relevant safe checks that have not already been run on this version. Report acceptance criteria, changed paths, real test outcomes, residual risks and next steps. No commit/push unless authorized.
If local learning is enabled in the profile, apply the learning limits below only for material new facts or state; otherwise do not write memory. Memory caps: PROJECT.md ~2200 characters; LEARNINGS.md <= 10 evidence-backed bullets; STATE.md <= 150 words with goal, decisions, changed paths, actual checks, blockers and next action. No rewrite if no meaningful delta. If memory writes are disabled or absent, ask only if persistence is necessary; otherwise return a compact summary.

Task: $ARGUMENTS
