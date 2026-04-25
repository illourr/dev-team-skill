# Context Capture

Improve the environment when repeated context would help future agents.

## Capture When

- You discover repo-specific commands, setup, test strategy, or conventions.
- The user repeats a preference that should persist.
- A task reveals a recurring agent instruction.
- A brittle workflow can be made safer with a script or note.

## Where To Capture

Prefer existing repo memory files:

- `AGENTS.md`
- `CLAUDE.md`
- `.claude/`
- project docs
- existing contributor or developer guides

Do not create new memory files if the repo already has a clear place.

## What To Capture

Capture facts, not diary entries:

- Commands that work.
- Required setup.
- Ownership or module boundaries.
- Validation rules.
- Known pitfalls.
- Preferred task patterns.

Keep notes short. Avoid copying large explanations from the conversation.

Ask before broad documentation changes or repo-wide policy changes.

