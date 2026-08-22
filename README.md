# Build Project

`build-project` is a portable Agent Skill for taking a software idea or an existing repository through a controlled, autonomous local build workflow.

It inspects first, asks a concise batch of product-defining questions, offers auto mode for ordinary technical choices, then researches primary sources, maintains durable project records, implements, tests, and verifies locally.

## Install with skills.sh

Install globally for both Codex and Claude Code with one command:

```sh
npx skills add mikheilkuzmidi/build-project \
  --global --agent codex claude-code \
  --skill build-project --copy --yes
```

The shared [skills.sh](https://www.skills.sh/) directory indexes the repository after a normal CLI installation. The CLI keeps the same source skill available to both agents.

## Invoke it

- In Codex: `$build-project <idea or repository context>`
- In Claude Code: `/build-project <idea or repository context>`

Use the command explicitly for an end-to-end project workflow. The skill does not use a native Claude Code plugin, so the Claude command remains `/build-project` rather than a namespaced plugin command.

## Ask an agent to install it

Give a coding agent this request:

```text
Install mikheilkuzmidi/build-project globally for Codex and Claude Code with the skills CLI, copy mode, and the build-project skill selected. Then list the installed skill for both agents and confirm the command names.
```

## Direct fallback

If the Skills CLI is unavailable, install the repository's skill directory directly:

- Codex global directory: `~/.codex/skills/build-project`
- Claude Code global directory: `~/.claude/skills/build-project`

Claude Code discovers `SKILL.md` in its skills directory. The `CLAUDE.md` that this skill may create in a target project is unrelated to installation; it is project guidance for later agents.

## Guarantees and boundaries

- Uses an initial question count and plain-language decisions.
- Offers `Answer all non-human decisions automatically.`
- Does local work autonomously after intake.
- Preserves important human choices for the user.
- Defaults to guarded Bun use only for new JavaScript and TypeScript projects.
- Requires approval for deployment, publication, spending, external accounts, communications, production access, or limited external checks.

See `SKILL.md` for the operating contract and `references/` for the supporting protocol.
