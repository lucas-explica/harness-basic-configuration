
# Adaptive Engineering Workflow

## Entry point

Use `/eh-solve` for general engineering tasks.

Specialized skills remain available for explicit control
over individual workflow stages.

## Modes

| Mode | Purpose |
|------|---------|
| fast | Small, low-risk changes |
| auto | Adaptive routing (default) |
| deep | Complex or high-risk changes |

## Workflow routing

| Intent | Workflow |
|--------|----------|
| Explain | Explore → Explain |
| Investigate | Reproduce → Evidence → Report |
| Bug | Reproduce → RED → Fix → GREEN |
| Feature | Plan → Implement → Validate |
| Test | Inspect → Test → Validate |
| Refactor | Baseline → Refactor → Regression |
| Performance | Measure → Optimize → Measure |
| Review | Inspect → Findings |

Add independent review when risk justifies it.

## Feedback loop

Understand → Execute → Validate → Adjust.

Continue while meaningful progress exists.

Stop on completion, blockers, material ambiguity
or three unsuccessful correction attempts per issue.

Never repeat failed actions without new evidence.

## Specialists

- Explorer: focused repository discovery.
- Test Designer: invariants and edge cases.
- Reviewer: independent review of material risks.
- Main agent: implementation and orchestration.

One writer. One specialist at a time.
No mandatory delegation.

## Learning

At meaningful milestones:

1. Capture verified discoveries.
2. Deduplicate existing knowledge.
3. Remove stale facts.
4. Update the checkpoint.
5. Persist only when authorized.

Project knowledge remains isolated per project.

## Efficiency

- Load context progressively.
- Reuse evidence and existing code.
- Avoid unnecessary tools and dependencies.
- Keep intermediate responses concise.
- Preserve critical validation.
- Stop when additional work has no material value.

## Guarantees

Workflow modes, retry limits and learning policies
are assistant instructions, not enforced runtime controls.

No external orchestration engine is required.
