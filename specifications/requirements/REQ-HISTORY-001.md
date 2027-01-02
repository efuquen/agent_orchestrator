---
id: REQ-HISTORY-001
version: 1
title: Follow events and query run history and provider usage
status: draft
scope: M2.0 sandbox
definitions:
- An invocation is a distinct role attempt, including a retry.
obligations:
  B-01: Filter by exact issue or run and follow new records once.
  B-02: Count attempts, retries and usage without inventing missing values.
  B-03: Identify incomplete history without presenting false success.
acceptance:
- covers:
  - B-01
  given: R1 touches issues 4 and 40 and R2 touches 4
  when: history --issue 4 runs
  then: only issue 4 records from both runs appear in append order
- covers:
  - B-02
  given: attempt A reports 120 input and 30 output tokens twice and retry B omits usage
  when: history --run R1 runs
  then: show two invocations, one retry, known totals 120 and 30, and one unknown attempt
- covers:
  - B-03
  given: a valid intent followed by a truncated result
  when: history reads the file
  then: show the intent as unresolved, identify the gap and exit nonzero without printing raw bytes
- covers:
  - B-01
  given: a follower at EOF and half of event 9
  when: the writer finishes the line and appends event 10
  then: emit 9 and 10 once each in order
failure: Show only verified records with a sanitized gap diagnostic and nonzero exit. Mark totals
  incomplete. A follower waits for the final newline while the writer remains active. Reject invalid
  filters before reading.
non_goals:
- Unattended recovery, remote log collection and external alerting
dependencies:
- REQ-EVENT-001
open_decisions: []
---

# Follow events and query run history and provider usage

Operators can trace an issue across runs or isolate one run and quantify its cost in attempts and reported tokens.

Replay two synthetic runs sharing issue 4, then append an event while following the log.

## [PRD](../../docs/PRD.md) · [identity decision](https://github.com/efuquen/agent-orchestrator/issues/10) · [contract](../contracts/HISTORY-LIVE-001.yaml)
