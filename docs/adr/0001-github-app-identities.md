# ADR 0001 · Separate GitHub identities by duty

**Accepted** in [decision #10](https://github.com/efuquen/agent-orchestrator/issues/10).
Live enforcement is planned in the [sandbox milestone](../../ROADMAP.md).

## Context

A maintainer needs to tell who authored a change and who reviewed it.
A role footer can explain a comment, but the same author can write either
footer. Changing the AI provider must preserve the GitHub identity.

## Decision

Use two private GitHub Apps. One acts for implementation and the other for
review and planning. The scheduler selects the installation by operation.
Keep the maintainer separate and verify distinct actor IDs before live work.
Only the GitHub or Git operation that needs a token receives it.

## Alternatives

A shared App would give both duties the same authenticated author.
A personal token would attribute automation to a person. Neither lets the
maintainer verify separation from GitHub activity alone.

## Consequences

Operators must install and maintain two Apps and manage their keys and
permissions separately. Identity checks can reject incorrect routing before
any write. A sandbox trial still needs to demonstrate actual attribution
and independent approval under branch protection.

See the [setup guide](../github-apps.md), [system boundaries](../DESIGN.md#proposed-live-operation)
and [identity contract](../../specifications/contracts/ACTOR-LIVE-001.yaml).
