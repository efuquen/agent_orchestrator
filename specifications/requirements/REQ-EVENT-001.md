---
id: REQ-EVENT-001
version: 1
title: Record redacted scheduler events by run
status: approved
scope: M2.0 sandbox
definitions:
- The journal is local evidence. A run is one scheduler invocation.
obligations:
  B-01: Correlate decisions, role attempts and remote effects in append order.
  B-02: Keep credentials and private inputs out of every output.
  B-03: Expose gaps without authorizing retries.
acceptance:
- covers:
  - B-01
  given: run R1 selects issue 4, launches attempt A and opens PR 8
  when: the scheduler completes
  then: one ordered stream links issue 4, A and PR 8 with the decision reason and confirmed outcome
- covers:
  - B-02
  given: a sentinel in a token, prompt, branch name and provider stderr
  when: authentication or execution fails
  then: the log and both output streams contain only safe identifiers and error codes, never the sentinel
- covers:
  - B-03
  given: the PR request succeeds but its result cannot be appended
  when: the scheduler reaches the next dispatch
  then: it reports degraded recording, stops new dispatches and leaves the intent unresolved pending
    GitHub reconciliation
failure: Report a sanitized recording error on stderr and stop new dispatches. Preserve prior lines,
  report an uncertain effect as unresolved and reconcile against GitHub before any retry. Never repeat
  a write to repair history.
non_goals:
- Unattended recovery, remote log collection and external alerting
dependencies: []
open_decisions: []
---

# Record redacted scheduler events by run

Operators can reconstruct decisions and attempted effects without exposing private inputs.

Use a synthetic scheduler and a temporary private directory. Inject a secret into a failed adapter response.

## Journal format for M2

The scheduler writes `events.jsonl` and, once status is available, `status.json`
in a private directory dedicated to one repository and milestone. Local
readers use the same directory. An example synthetic record follows.

```json
{"version":1,"time":"2026-01-01T12:00:00Z","repository":"example/sandbox","milestone":4,"run_id":"R1","seq":7,"role":"reviewer","event":"quota_wait","reason":"provider_reset","issue":4,"pr":8,"head":null,"round":2,"harness":"codex","actor_id":30,"attempt_id":"A","retry_of":null,"operation_id":null,"outcome":null,"usage":null,"wake_at":"2026-01-01T12:06:00Z"}
```

Use the exact keys shown. Fields through `reason` are required and non-null.
Use positive integers for milestone, sequence, work numbers, round and actor ID.
Use validated identifiers for run, attempt and operation references, a full
commit SHA when known and UTC timestamps for time and wake_at. Represent
usage as null or an object with independently nullable nonnegative integer
`input_tokens` and `output_tokens`. Never estimate usage from prompt length.

Use `run_start`, `decision`, `claim`, `role_start`, `role_end`, `retry`,
`quota_wait`, `quota_resume`, `write_intent`, `write_result`, `escalation`,
`error` and `run_stop`. Each adapter maps its decisions and operations to
fixed reason codes, including the dry-run decision vocabulary for live
selection. Use `scheduler` for non-agent work. Emit one role start per
actual invocation, including retries. End the attempt on quota exhaustion
and link the next start with `retry_of`. Carry the interrupted attempt ID
on both wait and resume. Only a confirmed result establishes an observed
effect. A run ending without `run_stop` has incomplete history.

## [PRD](../../docs/PRD.md) · [identity decision](https://github.com/efuquen/agent-orchestrator/issues/10) · [contract](../contracts/EVENT-LIVE-001.yaml)
