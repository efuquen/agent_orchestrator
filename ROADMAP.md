# Product roadmap

## Delivery order

| Milestone | Outcome | Stage | Tracker |
| --- | --- | --- | --- |
| [1.0](https://github.com/efuquen/agent-orchestrator/milestone/1) | Test scheduling and generate agent contracts | Complete | [#4](https://github.com/efuquen/agent-orchestrator/issues/4) |
| [1.5](https://github.com/efuquen/agent-orchestrator/milestone/2) | Inspect role prompts and rehearse a milestone offline | Complete | [#5](https://github.com/efuquen/agent-orchestrator/issues/5) |
| [1.6](https://github.com/efuquen/agent-orchestrator/milestone/3) | Validate planner, implementer and reviewer reports offline | Complete | [#6](https://github.com/efuquen/agent-orchestrator/issues/6) |
| [2.0](https://github.com/efuquen/agent-orchestrator/milestone/4) | Run and monitor isolated agents in a GitHub sandbox | Current | [#7](https://github.com/efuquen/agent-orchestrator/issues/7) |
| [3.0](https://github.com/efuquen/agent-orchestrator/milestone/5) | Recover an unattended run across a restart | Planned | [#8](https://github.com/efuquen/agent-orchestrator/issues/8) |

## Current milestone · 2.0

The [sandbox tracker](https://github.com/efuquen/agent-orchestrator/issues/7)
starts with the [redacted event journal](docs/DESIGN.md#recorded-ticks) in #22. Verify identity and role routing against
fixtures in #11, then compare a live recommendation with GitHub in #12.
Reserve proof of actual write attribution for #19.

[Decision #10](https://github.com/efuquen/agent-orchestrator/issues/10) selected
[two private GitHub Apps](docs/github-apps.md). Use #11 to verify
the implementer and reviewer/planner identities independently of the
maintainer. Role annotations explain comments but cannot authenticate them.

| Delivery issue | Requirement | Contract |
| --- | --- | --- |
| [#22](https://github.com/efuquen/agent-orchestrator/issues/22) Record redacted scheduler events by run | [REQ-EVENT-001](specifications/requirements/REQ-EVENT-001.md) | [EVENT-LIVE-001](specifications/contracts/EVENT-LIVE-001.yaml) |
| [#11](https://github.com/efuquen/agent-orchestrator/issues/11) Distinguish agent activity from maintainer activity | [REQ-ACTOR-001](specifications/requirements/REQ-ACTOR-001.md) | [ACTOR-LIVE-001](specifications/contracts/ACTOR-LIVE-001.yaml) |
| [#12](https://github.com/efuquen/agent-orchestrator/issues/12) Explain the next milestone action without writes | [REQ-SNAPSHOT-001](specifications/requirements/REQ-SNAPSHOT-001.md) | [SNAPSHOT-LIVE-001](specifications/contracts/SNAPSHOT-LIVE-001.yaml) |
| [#23](https://github.com/efuquen/agent-orchestrator/issues/23) Follow events and query run history and provider usage | [REQ-HISTORY-001](specifications/requirements/REQ-HISTORY-001.md) | [HISTORY-LIVE-001](specifications/contracts/HISTORY-LIVE-001.yaml) |
| [#13](https://github.com/efuquen/agent-orchestrator/issues/13) Recover claimed issues without duplicating work | [REQ-CLAIM-001](specifications/requirements/REQ-CLAIM-001.md) | [CLAIM-LIVE-001](specifications/contracts/CLAIM-LIVE-001.yaml) |
| [#14](https://github.com/efuquen/agent-orchestrator/issues/14) Isolate implementation and revision worktrees | [REQ-TREE-001](specifications/requirements/REQ-TREE-001.md) | [TREE-LIVE-001](specifications/contracts/TREE-LIVE-001.yaml) |
| [#15](https://github.com/efuquen/agent-orchestrator/issues/15) Run isolated Codex and agy roles | [REQ-HARNESS-001](specifications/requirements/REQ-HARNESS-001.md) | [HARNESS-LIVE-001](specifications/contracts/HARNESS-LIVE-001.yaml) |
| [#16](https://github.com/efuquen/agent-orchestrator/issues/16) Resume the interrupted role after quota exhaustion | [REQ-QUOTA-001](specifications/requirements/REQ-QUOTA-001.md) | [QUOTA-LIVE-001](specifications/contracts/QUOTA-LIVE-001.yaml) |
| [#24](https://github.com/efuquen/agent-orchestrator/issues/24) Show live scheduler status, work and quota waits | [REQ-STATUS-001](specifications/requirements/REQ-STATUS-001.md) | [STATUS-LIVE-001](specifications/contracts/STATUS-LIVE-001.yaml) |
| [#17](https://github.com/efuquen/agent-orchestrator/issues/17) Gate revisions and squash merges on the reviewed head | [REQ-REVIEW-001](specifications/requirements/REQ-REVIEW-001.md) | [REVIEW-LIVE-001](specifications/contracts/REVIEW-LIVE-001.yaml) |
| [#18](https://github.com/efuquen/agent-orchestrator/issues/18) Replay post-merge planning safely within the ready limit | [REQ-PLAN-001](specifications/requirements/REQ-PLAN-001.md) | [PLAN-LIVE-001](specifications/contracts/PLAN-LIVE-001.yaml) |
| [#25](https://github.com/efuquen/agent-orchestrator/issues/25) Track milestone progress and human escalations on GitHub | [REQ-VISIBILITY-001](specifications/requirements/REQ-VISIBILITY-001.md) | [VISIBILITY-LIVE-001](specifications/contracts/VISIBILITY-LIVE-001.yaml) |
| [#19](https://github.com/efuquen/agent-orchestrator/issues/19) Demonstrate the complete sandbox lifecycle | [REQ-TRIAL-001](specifications/requirements/REQ-TRIAL-001.md) | [TRIAL-LIVE-001](specifications/contracts/TRIAL-LIVE-001.yaml) |

### Observability and run history

GitHub owns work state. The local journal explains what the scheduler tried,
including waits and failures that leave labels unchanged. Neither history nor
the status snapshot can authorize a retry. M2 needs no database or web service.

- #22 → #11 → #12 establishes event recording before live credentials.
  Add events with each adapter through #18. Dry runs leave the journal untouched.
- #22 → #23 enables local history independently of live access.
- #22 + #12 + #16 → #24 makes quota waits and stale observations visible.
- #22 + #11 + #13 + #17 + #18 → #25 exposes work through a maintainer-configured
  GitHub Project, one summary issue and deduplicated escalation comments.
- #18 + #23 + #24 + #25 → #19 verifies the run against GitHub.

### First observability trial after #23

Use two synthetic runs sharing issue 4 in a private test journal. Run the
planned commands below in the fixture directory. Each local reader takes
an optional `--state-dir PATH` pointing to a single scope and defaults to the
current directory. Readers never search parent directories or load credentials. Append a split line
while following. Expect one event only after the newline, no secret sentinel,
and partial usage totals when a provider omits counts.

```sh
agent-orchestrator history --issue 4
agent-orchestrator history --run R1
agent-orchestrator logs --follow
```

After #24, run `agent-orchestrator status` during simulated review quota sleep.
Check the wake time and unchanged GitHub labels. Stop heartbeats for 61 seconds
and expect stale status. In #19 compare the run timeline, board, summary and
escalations against actual GitHub actors and links. Record revision, observed
results, simulated inputs and feedback separately from automated checks.
External alerts, watchdogs and long-term analytics are outside M2.

### First maintainer trial after #12

Use a disposable repository with one ready issue, a trusted TOML configuration
and two provisioned automation identities. Use the [draft live profile](docs/github-apps.md#draft-live-profile) and grant read access to branch protection. Run the planned
`cargo run --locked -- --config /trusted/sandbox.toml --dry-run` and
compare both reported actors and the selected issue with GitHub. Expect no
writes or agent launches. Repeat with the same App in both roles,
then with a personal credential in place of a key. Both attempts must fail before scheduling.
Record the revision, observed results, real and simulated inputs, and feedback
in #12 separately from automated checks. Reserve the full write trial for #19.

## Delivery notes

- [1.0 scheduler](https://github.com/efuquen/agent-orchestrator/pull/1) and
  [1.5 previews](https://github.com/efuquen/agent-orchestrator/pull/2) are merged.
- [1.6 agent contracts](https://github.com/efuquen/agent-orchestrator/pull/3) merged.
  [Tracker #6](https://github.com/efuquen/agent-orchestrator/issues/6) records verification of
  [REQ-OUTPUT-001](specifications/requirements/REQ-OUTPUT-001.md) and
  [OUTPUT-JSON-001](specifications/contracts/OUTPUT-JSON-001.yaml).

## M2 · Connect adapters in a sandbox

1. Add TOML configuration and a read-only `--dry-run` that reports the next
   action for one milestone. Validate [two private GitHub Apps](docs/github-apps.md). Reject conflicting
   labels and treat absent or pending required checks as ineligible for merge.
2. Implement GitHub writes and worktrees. Claim issues before starting work,
   reconcile interrupted claims on restart, and persist revision rounds in
   GitHub. Recheck the reviewed head SHA before approval and merge.
3. Bind Codex and agy to separate roles. Scope credentials per subprocess,
   isolate writes, and test quota parsing, reset buffers, and fallback delays
   against captured fixtures. Verify a quota pause preserves the existing claim.
4. Add post-merge planning with replay protection and a two-ready-issue cap.
   Exercise a complete issue, revision, independent approval, squash merge,
   and planner pass in a sandbox repository.

## M3 · Verify unattended operation

Package the release binary with launchd and systemd examples. Run a multi-issue
sandbox milestone with a quota pause and a restart. Verify that GitHub alone
allows recovery without duplicate PRs, reviews, or planned issues.

## M1.6 maintainer trial

See the [agent response contracts](docs/agent-contracts.md).

From the repository root with stable Rust installed, run the planner check.

```sh
echo '{"schema_version":"1","milestone_complete":false,"new_issues":[]}' |
  cargo run --locked -- --validate-output planner
```

Expect a valid report. Remove `schema_version` and repeat. The command should
exit nonzero. Record observations and the revision in the tracker separately
from automated checks.

## M1.5 maintainer trial

See [REQ-PREVIEW-001](specifications/requirements/REQ-PREVIEW-001.md) and
[PREVIEW-CLI-001](specifications/contracts/PREVIEW-CLI-001.yaml).

With the sibling checkout described in [CONTRIBUTING.md](CONTRIBUTING.md),
run `cargo run --locked -- --config dev.toml --print-prompt reviewer`.
Look for the three reviewer skill sections in profile order and the review
schema. The implementer skill body must be absent. Then run the simulation
and check that retrying the review never repeats the implementation.
Record maintainer feedback separately from automated checks. No trial recorded yet.
