# Task Splitting

Split work so each task has clear ownership, clear output, and clear validation.

## Task Graph

For each task, define:

- Goal.
- Files or modules likely owned.
- Inputs needed.
- Expected output.
- Validation.
- Dependencies.

## Good Parallel Tasks

Parallelize when tasks:

- Have disjoint write sets.
- Can be validated independently.
- Do not require the same immediate design decision.
- Can produce useful output without blocking the critical path.
- Have clear integration boundaries.

Examples:

- One task updates backend behavior while another adds focused tests.
- One task investigates an existing pattern while another prepares UI changes.
- One task fixes implementation while another reviews migration risk.

## Bad Parallel Tasks

Keep local or sequential when tasks:

- Touch the same files heavily.
- Depend on unresolved product or architecture decisions.
- Require tight iteration across one API contract.
- Are urgent blockers for the next immediate step.
- Are too vague to verify independently.

## Delegation Prompt Template

Use this shape when delegating:

```text
You are working in a shared codebase. Do not revert or overwrite others' edits.

Task:
[specific bounded task]

Ownership:
[files/modules/responsibility]

Context:
[only the context needed]

Constraints:
[repo conventions, interfaces, no-go areas]

Validation:
[tests/checks to run or evidence to return]

Final response:
Summarize changes, files touched, validation run, and open risks.
```

## Integration

When delegated work returns:

- Inspect changed files.
- Reconcile interfaces.
- Run combined validation.
- Do a final review of the integrated diff.

