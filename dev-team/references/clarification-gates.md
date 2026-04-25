# Clarification Gates

Ask questions to reduce real risk, not to perform ceremony.

## Ask Before Work When

- The requested outcome has multiple plausible meanings.
- Scope boundaries are unclear.
- The change affects authentication, authorization, billing, privacy, security, data deletion, migrations, or production behavior.
- User intent conflicts with repo conventions or current code.
- The task requires access, credentials, issue context, product decisions, or acceptance criteria not present in the repo.
- The user asks for a PR, release, deployment, migration, or destructive command.

## Ask After Exploration When

- The codebase does not match the user's description.
- The obvious implementation path would create broad churn.
- Existing tests or docs imply different expected behavior.
- There are multiple viable designs with meaningful tradeoffs.
- A dependency, API, schema, feature flag, or ownership boundary is unclear.

## Do Not Ask When

- A reasonable assumption is cheap to reverse.
- The choice is local style and the repo has a clear pattern.
- Tests or types can answer the question.
- The user explicitly asked you to proceed autonomously.

## Question Shape

Keep questions few and concrete:

- State the decision.
- Explain why it matters in one phrase.
- Offer a recommended default when safe.

If there are more than three questions, group them by blocker level:

- Blocking: must answer before implementation.
- Assumptions: will proceed unless corrected.
- Later: can decide after first validation.

