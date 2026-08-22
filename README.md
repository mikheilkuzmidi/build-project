# Build Project

`$build-project` is an explicit Codex skill for taking a software idea or an existing repository through a controlled, autonomous local build workflow.

It inspects first, asks one concise batch of product-defining questions, offers an auto mode for ordinary technical choices, then researches primary sources, maintains durable project records, implements, tests, and verifies locally.

## Install

Place this `build-project` directory in your Codex skills directory, commonly `~/.codex/skills/build-project`, then invoke it explicitly:

```text
$build-project Build a collaborative budgeting web app for small teams.
```

For an existing repository:

```text
$build-project Take over this repository, complete the open onboarding flow, and preserve its current stack.
```

## Guarantees and boundaries

- Uses an initial question count and plain-language decisions.
- Offers `Answer all non-human decisions automatically.`
- Does local work autonomously after intake.
- Preserves important human choices for the user.
- Defaults to guarded Bun use only for new JavaScript and TypeScript projects.
- Requires approval for deployment, publication, spending, external accounts, communications, production access, or limited external checks.

See `SKILL.md` for the operational contract and `references/` for the supporting protocol.
