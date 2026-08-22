---
name: build-project
description: Build or take over an application, website, or software project from a user idea through authoritative research, durable project records, implementation, testing, and local verification. Use only when explicitly invoked with $build-project for end-to-end project work; do not use for small isolated edits.
license: MIT
---

# Build Project

Deliver a coherent, locally verified project without making product-defining decisions for the user. Use the repository itself as evidence and preserve its working conventions unless the user asks to change them.

## Read the right reference

- Before intake, read [intake and autonomy](references/intake-and-autonomy.md).
- When creating or changing project guidance, architecture, design, or code organization, read [project records and design](references/project-records-and-design.md).
- Before research, dependency work, testing, verification, or final reporting, read [quality and safety](references/quality-and-safety.md).

## Operating contract

1. Inspect the repository before asking questions. Reuse facts that are already clear from source, configuration, tests, and current documentation.
2. Present all presently knowable questions in a numbered initial intake. State the total number, ask one decision per question in plain language, explain the recommended option, and show how many remain. Offer: `Answer all non-human decisions automatically.`
3. Do not start material implementation until the user answers required human decisions or explicitly delegates eligible technical choices through auto mode.
4. After intake, proceed autonomously through local research, implementation, tests, builds, and local browser verification. Do not repeatedly ask for ordinary engineering choices.
5. Ask immediately when a newly discovered decision blocks correct work. Defer non-blocking decisions to the finalization batch.
6. Do not deploy, publish, spend money, create external accounts, send communications, consume paid or limited external verification, or use production credentials or data without explicit approval.
7. Do not report completion while required checks fail, required records are stale, or mandatory user decisions remain unresolved.

## Build behavior

- Establish measurable acceptance criteria before implementing stable behavior. Write tests before or alongside the implementation they specify. Do not rewrite correct tests merely to accept faulty code.
- Research current technical facts from primary sources. Record links, retrieved dates, versions, and decisions instead of downloading entire third-party manuals.
- Keep user-facing prose direct and concrete. Do not use em dashes unless the user explicitly asks for them. Avoid generic marketing filler and unsupported claims.
- For interfaces, translate the approved direction into tokens, reusable components, and named variants. Do not copy a living designer's style or solve a local need with an unexplained one-off override.
- Organize code by stable responsibilities and domain boundaries. Keep shared abstractions small and intentional; do not create a shared layer merely because two files look similar.

## Continuity and finalization

Create or update the project records described in the project-records reference. Treat `AGENTS.md` as a stable map to current records, and keep `CLAUDE.md` as a one-line pointer to it. When a decision or architecture changes, update the current record, mark the old decision superseded, audit for stale instructions, and re-run affected checks.

At the end, summarize delivered behavior, verification evidence, remaining limitations, and any final decisions. Use one of these outcomes exactly in substance:

- **Done:** all acceptance criteria and required gates pass locally.
- **Implemented, but mandatory decisions remain:** explain the minimum questions required to finalize safely.
