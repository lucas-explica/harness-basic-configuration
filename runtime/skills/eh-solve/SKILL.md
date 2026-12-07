
---
name: eh-solve
description: Execute a task using an adaptive engineering loop
disable-model-invocation: true
---

# Adaptive Engineering Loop

Follow repository instructions and harness runtime rules.
Reuse the project profile, relevant learning and existing evidence.

## Execution modes

- fast: minimal investigation, change and focused validation.
- auto: select workflow according to intent and risk (default).
- deep: investigate, plan, regression tests and independent review.

Mode never overrides safety or correctness requirements.

## Route by intent

- Explain: explore → explain.
- Investigate: reproduce → evidence → report.
- Diagnose: isolate failure → evidence → report.
- Test: inspect → create tests → validate.
- Bug: reproduce → regression → fix → validate.
- Feature: acceptance criteria → implement → validate.
- Refactor: baseline → refactor → regression.
- Performance: measure → optimize → measure.
- Review: inspect diff → report findings.

Respect scope. Read-only requests remain read-only.

## Execution loop

1. Identify objective, scope, acceptance criteria and risk.
2. Select only the necessary workflow stages.
3. Execute the next smallest useful action.
4. Validate the result against acceptance criteria.
5. If validation fails, identify the cause and adjust.
6. Repeat only while making measurable progress.
7. Review material risks and consolidate verified learning.
8. Report the outcome.

Do not stop after planning when implementation was requested.
Do not request confirmation for routine in-scope decisions.

## Stop conditions

Stop when:
- Acceptance criteria are satisfied.
- A material ambiguity requires a decision.
- Required permissions or dependencies are unavailable.
- No meaningful progress is possible.
- Three unsuccessful correction attempts for the same issue.

Never repeat a failed action without new evidence or change.
Never weaken tests to achieve a passing result.
Distinguish pre-existing failures from regressions.

## Delegation

Use specialists only when they add value:

- eh-explorer: large or unfamiliar code paths.
- eh-test-designer: complex invariants and edge cases.
- eh-reviewer: independent review of high-risk changes.

One specialist at a time. One code writer.
If specialists are unavailable, proceed directly.

## Efficiency

Reuse > standard library > existing dependency > new code.
Avoid broad scans, repeated reads, premature abstractions,
unrelated changes and verbose intermediate output.

Do not sacrifice correctness, security or critical tests
for token savings.

## Learning

Follow the project's learning policy.

Retain only new verified facts and meaningful decisions.
Deduplicate and remove stale knowledge.

- PROJECT.md: approximately 2200 characters.
- LEARNINGS.md: at most 10 evidence-backed entries.
- STATE.md: at most 150 words.

Persist only when authorized and compatible with task scope.
For read-only tasks, report learning without editing files.

## Output

- Outcome: completed, partial or blocked.
- Changes or findings.
- Actual validation results.
- Remaining risks and next action.

Task: $ARGUMENTS