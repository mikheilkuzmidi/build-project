# Project records and design

## Canonical project memory

For a project that lacks equivalent records, create `docs/ai/`. If equivalent records already exist, preserve their meaning and add only the missing information. Maintain one source of truth for each fact:

| Record | Owns |
| --- | --- |
| `PROJECT.md` | Current brief, scope, acceptance criteria, risk profile, open questions, and status. |
| `DECISIONS.md` | Material decisions with date, rationale, status, and supersession links. |
| `ARCHITECTURE.md` | Current module boundaries, interfaces, data flow, and operational structure. |
| `RESEARCH.md` | Primary-source evidence, versions, retrieval dates, and resulting decisions. |
| `DESIGN.md` | UI direction, semantic tokens, reusable components, variants, and accessibility rules. Create only for a UI. |
| `VERIFICATION.md` | Commands, results, coverage, known limitations, and release readiness. |

Keep `AGENTS.md` short and stable. It must direct future agents to the applicable canonical records and state how to update them. It must not duplicate architecture details, lock a stack, or carry stale product decisions. Create `CLAUDE.md` only as a minimal compatibility pointer instructing the agent to read `AGENTS.md` first.

Use no separate locked-technology document. An approved decision remains a historical record in `DECISIONS.md`; the active architecture remains editable in `ARCHITECTURE.md`.

## Change protocol

When a user changes architecture, design direction, or another material decision:

1. Update the active brief or architecture.
2. Add or update the decision record, marking replaced decisions as superseded with a link to the replacement.
3. Update design or research evidence if the change affects it.
4. Search project guidance, documentation, and relevant comments for stale instructions or assumptions.
5. Change the code and tests, then run the affected quality gate.

Do not keep contradictory active instructions. Do not reject an explicit user-requested architecture change because an older agent file says otherwise.

## Code comments and modularity

Write self-explanatory names first. Add code comments only for non-obvious contracts, constraints, rationale, side effects, or edge cases that help a programmer maintain the code. Do not use code comments to narrate the whole architecture or restate obvious statements.

Organize code around coherent features or domain responsibilities. Give modules clear public interfaces and keep internal details private. Extract a shared abstraction only when it represents a stable concept with more than one real consumer. When a change is local, keep it local; when a requirement is global, change its shared source of truth.

## Design system

For UI work, first establish the intended audience, brand constraints, and user task. Research current, credible examples and relevant official platform guidance. Convert the direction into a maintained system:

- Use base values, semantic tokens, and component-level tokens where the stack supports them.
- Define reusable components with named variants such as default, destructive, and call to action only when each represents a stable semantic role.
- Apply global changes through shared tokens or components. Use a named variant for a justified exception, not a local style override.
- Record hierarchy, typography, color, spacing, states, responsive behavior, and accessibility requirements in `DESIGN.md`.
- Verify interface changes with local browser checks and screenshots or equivalent visual evidence when the project supports them.

Do not follow vague trend language or imitate an individual designer. Describe concrete qualities such as restrained density, strong hierarchy, intentional motion, legible contrast, or tactile controls, then test those choices against the user task.
