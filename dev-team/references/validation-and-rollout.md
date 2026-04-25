# Validation And Rollout

Validation proves the work, not the confidence.

## Pick Checks By Risk

- **Pure docs**: render or lint when available; inspect links and examples.
- **Unit behavior**: run focused unit tests first, then broader related tests.
- **UI behavior**: run build/lint/tests plus browser inspection or screenshots when practical.
- **API behavior**: run contract tests, type checks, request/response checks, and error-path tests.
- **Data changes**: verify schema, migrations, rollback path, backfill safety, and idempotency.
- **Security/privacy**: verify authorization paths, data exposure, logging, secrets, and abuse cases.
- **CI fixes**: reproduce or inspect failure, apply minimal fix, rerun equivalent local check.

## Evidence Standard

Before claiming done, know:

- Which command or inspection passed.
- What behavior was exercised.
- What was not verified.
- What residual risk remains.

If a check cannot run, say why and use the next best check.

## Rollout Safety

For risky or user-facing changes, consider:

- Feature flag or gradual enablement.
- Backward compatibility.
- Migration ordering.
- Rollback plan.
- Observability: logs, metrics, alerts, dashboards.
- Customer/support impact.

Ask before running production-adjacent commands, destructive commands, migrations, deploys, or PR creation.

