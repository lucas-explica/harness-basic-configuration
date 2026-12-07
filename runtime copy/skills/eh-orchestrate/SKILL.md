---
name: eh-orchestrate
description: Route a request to the smallest appropriate engineering workflow; use for new products, ambiguous features, multi-step work or explicit orchestration
---

Respect the runtime, user scope and repository instructions. This is a routing policy, not a new permission or mandatory pipeline. Reuse the conversation, profile and current checkpoint. For explicit plan/review/discovery-only requests, honor that boundary. Detect whether application code exists with a focused directory check only when necessary; harness files, git metadata and documentation alone do not imply an existing application. Never infer a greenfield request merely because a directory is empty.

Choose one route:
- FAST: clear, low-risk change → inspect, edit if authorized, focused check, report. Do not load product docs or delegate without need.
- DEEP: bug, complex/high-risk work → focused investigation/plan, regression where feasible, implementation, independent review if useful, validation. Stop for material ambiguity.
- FEATURE: new or unclear behavior in existing product → clarify only blocking requirements, plan, implement approved vertical slice, test and deliver. Use architecture only for material impact.
- GREENFIELD: request to create a product/application from scratch → discover, approve scope, architect and approve material decisions, initialize first runnable slice, validate; then iterate the roadmap with existing skills.

For FEATURE or GREENFIELD, read the relevant installed `eh-discover`, `eh-architect` or `eh-init` SKILL.md only when reaching that stage, and apply its instructions directly (these skills are explicitly invocable, not automatically callable). If unavailable, apply the route's equivalent principles directly: clarify material ambiguity, confirm scope and design, obtain permissions, build minimal slice and verify. Do not recurse into this router. Avoid asking again for decisions already approved or explicitly delegated; reversible low-risk choices may be assumed and stated. No mandatory subagents; one writer, at most one read-only specialist at a time, selected for a concrete independent risk. If a specialist is missing, proceed directly.

Load product/architecture/roadmap docs only for the relevant stage or slice; do not reload all memory or restart completed discovery. Stop at a meaningful approval/blocker or requested boundary. Continue automatically only through authorized stages and agreed scope. Report the chosen route briefly if useful; otherwise focus on the result and actual checks.

Task: $ARGUMENTS
