---
id: REQ-VISIBILITY-001
version: 1
title: Track milestone progress and human escalations on GitHub
status: draft
scope: M2.0 sandbox
definitions:
- An incident lasts from entry to needs-human until resolution.
obligations:
  B-01: Make the milestone board and summary reflect verified work.
  B-02: Escalate once per incident under the verified scheduler identity.
  B-03: Prevent monitoring from changing work selection or impersonating a bot.
acceptance:
- covers:
  - B-01
  given: issue 4 has linked PR 8 awaiting review
  when: two reconciliations run
  then: one summary links both items and their run, and the project shows the PR awaiting review
- covers:
  - B-02
  given: PR 8 reaches its revision cap in R1 and the comment response is lost
  when: R2 reconciles the same escalation
  then: one reviewer/planner comment links the original run and explains the required human decision
- covers:
  - B-03
  given: a maintainer copies the summary marker and a verified summary exists
  when: the scheduler refreshes the milestone
  then: leave the copy untouched, exclude the verified summary from work counts and never use either
    marker as authority
failure: Report degraded visibility locally. Reconcile verified records before retry and stop the
  affected write if uncertain. Never replay implementation, clear an escalation or declare success
  because of a reporting failure.
non_goals:
- Unattended recovery, remote log collection and external alerting
dependencies:
- REQ-EVENT-001
- REQ-ACTOR-001
- REQ-CLAIM-001
- REQ-REVIEW-001
- REQ-PLAN-001
open_decisions: []
---

# Track milestone progress and human escalations on GitHub

Maintainers can find active work, follow a run and see who needs to intervene from GitHub.

In a disposable repository add an issue to the milestone project and replay the same escalation twice.

## [PRD](../../docs/PRD.md) · [identity decision](https://github.com/efuquen/agent-orchestrator/issues/10) · [contract](../contracts/VISIBILITY-LIVE-001.yaml)
