# Dev Team Skill

`dev-team` is a Codex skill for running meaningful engineering work like a small development team.

It guides Codex through a practical agentic loop:

1. Clarify only what matters.
2. Explore the codebase before planning.
3. Build a concise plan with validation.
4. Split work into tasks when useful.
5. Delegate parallel work when safe and authorized.
6. Implement, validate, review, fix, and prepare for handoff.

The skill is intentionally small. The main workflow lives in `dev-team/SKILL.md`; deeper guidance lives in `dev-team/references/` and is loaded only when useful.

## Install

Copy the `dev-team` folder into your Codex skills directory:

```sh
mkdir -p ~/.codex/skills
cp -R dev-team ~/.codex/skills/dev-team
```

Restart Codex so it can pick up the new skill.

## Use

Invoke the skill explicitly:

```text
$dev-team implement this feature
```

or:

```text
/dev-team fix this flaky test
```

Explicit invocation means you are opting into the fuller workflow, including task splitting and parallel agents when safe and available.

## What It Is Good For

- Feature work
- Bug fixes
- Refactors
- CI fixes
- Migrations
- Ambiguous implementation requests
- PR readiness and handoff

## What It Avoids

- Asking questions just to perform ceremony
- Delegating work when tasks are tightly coupled
- Pushing, opening PRs, deploying, running migrations, or using destructive commands without explicit approval
- Replacing user judgment on product, rollout, or safety decisions

## Structure

```text
dev-team/
  SKILL.md
  agents/
    openai.yaml
  references/
    clarification-gates.md
    context-capture.md
    review-rubric.md
    task-splitting.md
    validation-and-rollout.md
```

## Compatibility

This repository starts as a Codex skill. The core workflow is tool-agnostic enough to adapt to Claude Code later with a plugin or slash-command wrapper.

## License

MIT

