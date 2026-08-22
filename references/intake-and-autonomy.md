# Intake and autonomy

## Inspect before asking

Read the repository guidance, manifests, lockfiles, source layout, tests, environment examples, current documentation, and version control status. Derive what is already known. Do not ask for an answer that the repository provides.

For an existing project, identify the current stack, package manager, test commands, architecture records, user-visible surfaces, and work already in progress. Preserve them unless the request requires a change.

## Initial intake

After inspection, group the initial questions into at most two short batches. Before the first batch, state the exact total number of questions currently needed. A question must:

- use plain language and decide one thing;
- identify whether it is mandatory or optional;
- give a recommended answer and a short consequence;
- say `X questions remaining`;
- avoid asking about a fact already established by the project;
- avoid unexplained technical terminology.

Always offer this exact option after the batch: `Answer all non-human decisions automatically.` Treat it as permission to select ordinary reversible engineering details using documented, conservative defaults. It never delegates human decisions.

### Mandatory human decisions

Ask before implementation when the answer determines or materially changes:

- user, audience, problem, success metric, core requirements, or what is out of scope;
- brand, voice, custom visual direction, product content, or irreversible user experience choices;
- collection, disclosure, retention, deletion, sharing, or use of personal or sensitive data;
- legal claims, policy, jurisdiction, regulated domain requirements, pricing, payments, or contractual commitments;
- deployment target, publication, credentials, external account creation, production data, spending, or communication;
- a high-cost, difficult-to-reverse architecture decision when repository evidence does not make the answer clear.

Ask the user to confirm the initial risk assessment. Explain it plainly, for example: `I assessed this as strict because it stores account data and lets users delete records. Should I use the strict verification gate?`

### Eligible automatic decisions

Auto mode may choose low-risk, local, reversible implementation details after checking current primary sources and project conventions. It may not suppress a mandatory decision or an unclear security exception.

## Questions discovered later

Ask immediately only if the answer blocks a correct implementation or invalidates completed work. Use this format in substance:

`Mandatory decision discovered: I need one answer to finish [outcome]. [Plain-language question]. I cannot finalize safely without it.`

For a non-blocking issue, document the assumption and include it in the finalization batch. Do not continue to ask a sequence of minor preference questions after intake.

## Autonomy boundary

Proceed locally without a new confirmation for reading sources, editing the working project, running local tests and builds, and installing dependencies that pass the guarded dependency policy.

Stop for explicit approval before deployment, publishing, releasing, sending messages, creating accounts, incurring cost, consuming usage-limited services, accessing production systems, or handling user secrets or production data. Treat unclear lifecycle-script trust, unclear licensing, and unclear supply-chain provenance as blocking security exceptions rather than silently accepting them.

## Final response

Report only what has been verified. Include the acceptance criteria status, commands run and results, known limitations, changed records, and outstanding decisions. If work is blocked, say what is complete and ask only for the missing mandatory answer.
