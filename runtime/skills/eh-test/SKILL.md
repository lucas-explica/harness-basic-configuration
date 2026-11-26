---
name: eh-test
description: Create focused regression or behavior tests
disable-model-invocation: true
---

Read `.claude/rules/eh-runtime.md` if available and not already loaded.
Read relevant project instructions/profile first. Use focused searches and reuse prior evidence. Preserve user changes. Use existing framework and fixtures. Assert observable behavior and relevant side effects. Cover happy path, rejection and material edge cases. For a bug, demonstrate RED before fix if feasible. Edit tests only, do not weaken assertions. Run focused checks; report actual result.

Use eh-test-designer only for complex invariants if available; otherwise design tests directly.

Task: $ARGUMENTS
