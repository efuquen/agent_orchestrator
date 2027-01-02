---
id: REQ-STATUS-001
version: 1
title: Show live scheduler status, work and quota waits
status: draft
scope: M2.0 sandbox
definitions:
- Freshness is elapsed UTC time since the most recent scheduler observation.
obligations:
  B-01: Show the current role, target, elapsed time and next retry during quota sleep.
  B-02: Distinguish stale observation from an idle or completed run.
  B-03: Report scoped progress and expose unavailable counts.
acceptance:
- covers:
  - B-01
  given: R1 pauses review of PR 8 in round 2 at 12:00 UTC with reset at 12:05
  when: status runs at 12:01 with a fresh heartbeat
  then: show waiting_quota, reviewer, PR 8, round 2, elapsed 60 seconds and resume at 12:06 UTC
- covers:
  - B-02
  given: the last idle heartbeat was at 12:00:00 UTC
  when: status runs at ages 60 and 61 seconds
  then: show idle at 60 and stale with last observation time at 61, never completion
- covers:
  - B-03
  given: the last complete snapshot shows two ready issues and one merged PR
  when: the next snapshot read fails
  then: mark progress unavailable with its last observation time and do not substitute zeros
- covers:
  - B-01
  - B-02
  given: a stale review observation
  when: a fresh stopped observation arrives
  then: show stopped even after another 61 seconds
- covers: [B-02]
  given: the only observation for R1 is a failed state recorded 61 seconds ago
  when: status reads R1 for the first time
  then: show failed without requiring an earlier heartbeat
failure: Return unknown for invalid or missing data and stale for age strictly greater than 60 seconds.
  Exit nonzero and show last trustworthy time if known. Never infer a crash or completion. A fresh
  observation supersedes stale state.
non_goals:
- Unattended recovery, remote log collection and external alerting
dependencies:
- REQ-EVENT-001
- REQ-SNAPSHOT-001
- REQ-QUOTA-001
open_decisions: []
---

# Show live scheduler status, work and quota waits

Operators can distinguish active work, idle polling, quota sleep and stale observations.

Use a fake clock and pause a reviewer at 12:00 UTC with a 12:05 UTC provider reset.

## Interpreting status

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> Fresh: valid nonterminal observation within 60 seconds
    Unknown --> Terminal: stopped or failed
    Fresh --> Fresh: heartbeat or state change
    Fresh --> Stale: age exceeds 60 seconds
    Stale --> Fresh: current heartbeat
    Fresh --> Terminal: stopped or failed
    Stale --> Terminal: stopped or failed
    Terminal --> Fresh: newer run starts
```

The quota example exercises a fresh wait. The idle example tests both sides
of the freshness boundary. The stopped example covers a late terminal record.
Missing or invalid observations always yield unknown, regardless of prior state.

## [PRD](../../docs/PRD.md) · [identity decision](https://github.com/efuquen/agent-orchestrator/issues/10) · [contract](../contracts/STATUS-LIVE-001.yaml)
