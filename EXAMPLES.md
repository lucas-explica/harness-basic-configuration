# Usage examples

A practical reference for everyday engineering work. Replace the example task with your own. Use only actions authorized in the workspace.

## Start

**Without installation:** copy the bootstrap from [QUICKSTART.md](QUICKSTART.md) once, then use [quick prompts](prompts/quick/). For a fresh session without context, use [standalone prompts](prompts/standalone/).

**With installation:** install the harness using the [README](README.md), open Claude Code in the target repository and initialize its project profile if needed.

## Main entry point

```text
/eh-solve Fix the reported bug, add a regression test and validate the change.
```

The adaptive-loop version of `eh-solve` supports an optional leading mode: `fast`, `auto` (default), or `deep`. If your installed skill predates that version, omit the mode and describe the desired depth in the task.

- Fast: small, low-risk changes and focused checks.
- Auto: choose the workflow based on intent and risk.
- Deep: material risks, regression tests and independent review when available.

Modes are assistant instructions, not hard execution limits.

## Investigate without changing code

```text
/eh-investigate Find why some requests return inconsistent results. Reproduce, identify the root cause with file:line evidence and propose a minimal fix. No edits.
```

## Fix a small bug

```text
/eh-solve fast Fix the invalid request validation. Preserve the API contract and run focused tests.
```

## Fix a concurrency issue

```text
/eh-solve deep Investigate and fix duplicate processing under concurrent requests. Verify persistence guarantees, add a regression test and review the final diff.
```

## Implement a feature

```text
/eh-solve auto Add pagination to the existing list endpoint. Preserve existing conventions, define acceptance criteria, implement and test.
```

## Create tests only

```text
/eh-test Cover missing, invalid and unauthorized requests using existing fixtures. Assert status, response and side effects. Do not change production code.
```

## Diagnose failing tests

```text
/eh-diagnose Find the first causal error in the failing suite. Distinguish pre-existing failures, environment issues and regressions. No edits.
```

## Review current changes

```text
/eh-review Review the current diff for correctness, security, concurrency and data integrity. Report actionable findings with evidence. No edits.
```

## Performance

```text
/eh-perf Investigate slow response times on the list endpoint. Establish a baseline and identify the bottleneck before proposing changes.
```

## Refactoring

```text
/eh-refactor Simplify duplicated validation logic without changing observable behavior. Preserve contracts and run regression tests.
```

## Plan a change

```text
/eh-plan Plan the migration of an existing endpoint without breaking clients. Identify acceptance criteria, risks and validation steps. No edits.
```

## Learn and resume

```text
/eh-learn Consolidate new verified facts and update the checkpoint if local learning is enabled.
```

```text
/eh-learn resume
```

## Deliver

```text
/eh-deliver Validate the acceptance criteria and final diff. Report actual checks, blockers and residual risks.
```

## Copy/paste workflow (no installation)

After the bootstrap, copy the following and append the task:

```text
Understand → select workflow → execute → validate → adjust.
Route by intent and risk. Reuse evidence and prefer the smallest correct change.
Continue only while making progress; stop on completion, blockers or three unsuccessful corrections for the same issue.
Never retry without new evidence. Read-only requests remain read-only.
Use specialists only when justified. Preserve critical tests and verified learning.
Report outcome, actual checks and remaining risks.

Task: [describe]
```

## When time or context is limited

```text
Stop broad exploration. Reuse current evidence. Prioritize one material issue, the smallest correct fix and focused validation. No optional agents or unrelated refactoring.
```

For manual control: investigate → test → fix → review → deliver. For routine work, use solve instead of invoking every skill individually. Never trade correctness for token savings.

See [WORKFLOW.md](WORKFLOW.md) and [PROMPTS.md](PROMPTS.md).
