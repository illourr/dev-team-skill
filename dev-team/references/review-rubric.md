# Review Rubric

Review the final work before handoff.

## High-Signal Checks

Look for:

- Behavior does not satisfy the user request.
- Broken existing behavior or compatibility.
- Missing validation for changed behavior.
- Security, privacy, auth, or data-loss risk.
- Race conditions, stale state, or lifecycle bugs.
- Error handling and edge cases.
- Migration, rollout, or rollback gaps.
- Over-broad refactors or unrelated churn.
- Generated code that ignores repo conventions.

## Low-Signal Noise

Avoid spending review budget on:

- Pure style preferences when formatter/linter handles it.
- Renames without user value.
- Alternate abstractions that are not clearly safer.
- Nitpicks unrelated to correctness or maintainability.

## Review Output

If problems exist:

- Fix them when in scope.
- If not fixable now, explain the risk and why it remains.

If no material problems exist:

- Say so plainly.
- Mention test gaps or residual risk if any.

## PR Readiness

Before PR handoff, prepare:

- Summary of user-visible change.
- Tests/checks run.
- Risk and rollout notes.
- Any follow-up work.

