---
name: eh-solve
description: Resolve a scoped task end to end
disable-model-invocation: true
---

Read `.claude/rules/eh-runtime.md` if available and not already loaded.
Read relevant project instructions/profile first. For a new product or ambiguous feature, follow eh-orchestrate instructions when available (otherwise clarify material scope, approve design if needed, build a minimal authorized slice, validate). Honor existing approvals and do not restart discovery. Use focused searches and reuse prior evidence. Preserve user changes. Classify risk: simple = direct inspect, edit, check; complex = plan and investigate first; high-risk = add regression and independent review if available. Stop at critical ambiguity or unauthorized side effect. One writer. Reuse verified evidence. End with actual checks, remaining risk and incremental learning per policy.
If local learning is enabled in the profile, apply the learning limits below only for material new facts or state; otherwise do not write memory. Memory caps: PROJECT.md ~2200 characters; LEARNINGS.md <= 10 evidence-backed bullets; STATE.md <= 150 words with goal, decisions, changed paths, actual checks, blockers and next action. No rewrite if no meaningful delta. If memory writes are disabled or absent, ask only if persistence is necessary; otherwise return a compact summary.

If needed, use eh-explorer for large discovery, eh-test-designer for tricky invariants or eh-reviewer for high-risk review; at most one at a time. If unavailable, proceed directly.

Task: $ARGUMENTS
