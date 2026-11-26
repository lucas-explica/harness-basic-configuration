---
name: eh-learn
description: Learn verified project facts or resume
disable-model-invocation: true
---

Read `.claude/rules/eh-runtime.md` if available and not already loaded.
Read relevant project instructions/profile first. Use focused searches and reuse prior evidence. Preserve user changes. On resume read PROJECT.md, relevant LEARNINGS.md and STATE.md, inspect git status/diff and validate stale facts. For learning, retain only verified reusable facts with path/evidence and impact; deduplicate and prune. Update profile only when stable architecture/contracts changed. Update checkpoint only when materially changed. Follow memory authorization. No secrets or global project facts.
Memory caps: PROJECT.md ~2200 characters; LEARNINGS.md <= 10 evidence-backed bullets; STATE.md <= 150 words with goal, decisions, changed paths, actual checks, blockers and next action. No rewrite if no meaningful delta. If memory writes are disabled or absent, ask only if persistence is necessary; otherwise return a compact summary.

Task: $ARGUMENTS
