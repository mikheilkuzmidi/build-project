# Quality and safety

## Authoritative research

Use current primary sources first: official documentation, vendor release notes, maintained source repositories, standards bodies, and the package publisher's own materials. Use secondary sources only to find leads, and label them as secondary.

Before a material integration or a resumption after a long pause, refresh the relevant facts. In `docs/ai/RESEARCH.md`, record the source URL, retrieval date, version or release, the conclusion, and the project decision it supports. Keep a focused excerpt or summary only when it is needed for later work. Do not mirror whole third-party manuals.

## Dependency policy

For a new JavaScript or TypeScript project, use Bun. For an existing project, preserve its package manager and lockfile unless the user specifically requests migration. Use ecosystem-native tools for non-JavaScript projects.

For a new Bun project:

1. Add a dependency only when the platform or a small maintained implementation cannot reasonably meet the need.
2. Check the package's official documentation, publisher, current stable release, compatibility, maintenance, license, and plausible alternatives.
3. Use the public registry only. Do not add global packages, Git dependencies, GitHub shorthand dependencies, local-link dependencies, tarball URLs, or unknown registries.
4. Record exact top-level versions and commit `bun.lock`. Treat the resolved lockfile as the reproducible dependency set. Do not equate an automatic `latest` upgrade with compatibility or safety.
5. Initially install with lifecycle scripts disabled. Inspect blocked scripts with Bun's package-manager tooling and document every exception.
6. Never use an all-packages trust command. Allow a named dependency's lifecycle script only after a review records the exact package and version, script purpose, source, alternative considered, and why it is safe enough. Ask the user if this cannot be established confidently.
7. Verify with a frozen-lockfile install that also skips lifecycle scripts unless a documented exception requires otherwise.

Use Bun's current lifecycle-script controls, lockfile support, and frozen installs as documented by Bun. Re-check the official documentation when Bun changes its behavior.

## Acceptance criteria and test design

Express each requirement as observable behavior before coding stable functionality. Link acceptance criteria to implementation and verification evidence in `PROJECT.md` and `VERIFICATION.md`.

Use the narrowest meaningful test layer:

- Unit tests for domain rules, calculations, validation, and regressions.
- Integration tests for module boundaries, persistence, APIs, and permissions.
- Local browser or end-to-end tests for actual user journeys and critical interface behavior.
- Manual local checks only for qualities that cannot be automated reliably, with the exact evidence recorded.

Do not use coverage as a substitute for meaningful test cases. Do not lower a correct test solely because the implementation fails it.

## Risk-based gates

Assess risk during intake and require user confirmation. Use the strict gate when the project handles personal or sensitive data, accounts and permissions, payments, regulated decisions, irreversible or consequential actions, or user-to-user communication. The user may raise the gate for any project.

### Standard gate

Require acceptance-criteria traceability, targeted unit or integration tests, type checking when applicable, linting when configured, a production build, and local browser verification for every relevant UI flow. Record all commands and results locally before considering remote CI.

### Strict gate

Require the standard gate plus 100% statement, branch, function, and line coverage for in-scope production code. Exclude only generated code, platform code that cannot be instrumented, or code covered by a stronger integration test, and document each exception. Also require:

- automated critical-path end-to-end tests;
- positive and negative authorization, validation, and error-handling tests;
- a data-flow and privacy review covering collection, storage, disclosure, logs, retention, deletion, and secrets;
- local accessibility checks for user interfaces;
- a documented threat and failure review for material user actions.

Do not invent legal advice or compliance claims. Flag the need for legal review as a mandatory human decision when applicable.

## Completion check

Before reporting Done, review the project for overlooked requirements and non-functional needs: error handling, empty and loading states, accessibility, privacy, security, observability, licensing, documentation, migrations, and operational failure modes. Trace each applicable requirement to evidence or an explicitly accepted limitation.

Run verification locally first. Do not push merely to use hosted CI. Treat a remote check as optional until the user authorizes its cost or quota use.
