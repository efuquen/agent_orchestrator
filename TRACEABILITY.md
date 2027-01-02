# Contract traceability

Source links only, not execution evidence. Paths are relative to the repository root.

## [ACTOR-LIVE-001](specifications/contracts/ACTOR-LIVE-001.yaml) — Distinguish agent activity from maintainer activity (approved)

Requirements — [REQ-ACTOR-001](specifications/requirements/REQ-ACTOR-001.md)

- REQ-ACTOR-001/B-01 → PRE-01, POST-01
- REQ-ACTOR-001/B-02 → INV-01, ERR-01
- REQ-ACTOR-001/B-03 → PRE-02, INV-02, ERR-02
- REQ-ACTOR-001/B-04 → PRE-03, POST-02, ERR-03
- Missing links — implementation, PRE-01, PRE-02, PRE-03, POST-01, POST-02, INV-01, INV-02, ERR-01, ERR-02, ERR-03, unit, integration, mutation

## [CLAIM-LIVE-001](specifications/contracts/CLAIM-LIVE-001.yaml) — Recover claimed issues without duplicating work (draft)

Requirements — [REQ-CLAIM-001](specifications/requirements/REQ-CLAIM-001.md)

- REQ-CLAIM-001/B-01 → PRE-01, POST-01
- REQ-CLAIM-001/B-02 → INV-01, ERR-01
- Missing links — implementation, PRE-01, POST-01, INV-01, ERR-01, unit, integration, mutation

## [EVENT-LIVE-001](specifications/contracts/EVENT-LIVE-001.yaml) — Record redacted scheduler events by run (approved)

Requirements — [REQ-EVENT-001](specifications/requirements/REQ-EVENT-001.md)

- REQ-EVENT-001/B-01 → PRE-01, POST-01, POST-02
- REQ-EVENT-001/B-02 → INV-01
- REQ-EVENT-001/B-03 → ERR-01, POST-02
- Implementation [src/event.rs#L477](src/event.rs#L477)
- Implementation [src/event.rs#L635](src/event.rs#L635)
- Implementation [src/state.rs#L184](src/state.rs#L184)
- POST-01 · integration [tests/event_journal.rs#L225](tests/event_journal.rs#L225)
- POST-02 · integration [tests/event_journal.rs#L226](tests/event_journal.rs#L226)
- INV-01 · integration [tests/event_journal.rs#L331](tests/event_journal.rs#L331)
- ERR-01 · integration [tests/event_journal.rs#L423](tests/event_journal.rs#L423)
- ERR-01 · unit [tests/event_journal.rs#L517](tests/event_journal.rs#L517)
- POST-01 · integration [tests/event_journal.rs#L572](tests/event_journal.rs#L572)
- POST-02 · integration [tests/event_journal.rs#L573](tests/event_journal.rs#L573)
- PRE-01 · unit [tests/event_journal.rs#L677](tests/event_journal.rs#L677)
- INV-01 · unit [tests/event_journal.rs#L740](tests/event_journal.rs#L740)
- POST-02 · integration [tests/event_journal.rs#L846](tests/event_journal.rs#L846)
- PRE-01 · integration [tests/event_journal.rs#L982](tests/event_journal.rs#L982)
- POST-01 · unit [tests/event_journal.rs#L1059](tests/event_journal.rs#L1059)
- POST-02 · integration [tests/event_journal.rs#L1060](tests/event_journal.rs#L1060)
- PRE-01 · unit [tests/event_journal.rs#L1218](tests/event_journal.rs#L1218)
- INV-01 · unit [tests/event_journal.rs#L1219](tests/event_journal.rs#L1219)
- POST-02 · integration [tests/event_journal.rs#L1275](tests/event_journal.rs#L1275)
- ERR-01 · integration [tests/event_journal.rs#L1276](tests/event_journal.rs#L1276)
- PRE-01 · unit [tests/event_journal.rs#L1389](tests/event_journal.rs#L1389)
- POST-01 · unit [tests/event_journal.rs#L1416](tests/event_journal.rs#L1416)
- POST-02 · integration [tests/event_journal.rs#L1448](tests/event_journal.rs#L1448)
- ERR-01 · integration [tests/event_journal.rs#L1449](tests/event_journal.rs#L1449)
- Missing links — mutation

## [HARNESS-LIVE-001](specifications/contracts/HARNESS-LIVE-001.yaml) — Run isolated Codex and agy roles (draft)

Requirements — [REQ-HARNESS-001](specifications/requirements/REQ-HARNESS-001.md)

- REQ-HARNESS-001/B-01 → PRE-01, POST-01
- REQ-HARNESS-001/B-02 → INV-01, ERR-01
- Missing links — implementation, PRE-01, POST-01, INV-01, ERR-01, unit, integration, mutation

## [HISTORY-LIVE-001](specifications/contracts/HISTORY-LIVE-001.yaml) — Follow events and query run history and provider usage (draft)

Requirements — [REQ-HISTORY-001](specifications/requirements/REQ-HISTORY-001.md)

- REQ-HISTORY-001/B-01 → PRE-01, POST-01
- REQ-HISTORY-001/B-02 → POST-02, INV-01
- REQ-HISTORY-001/B-03 → ERR-01, INV-01
- Missing links — implementation, PRE-01, POST-01, POST-02, INV-01, ERR-01, unit, integration, mutation

## [OUTPUT-JSON-001](specifications/contracts/OUTPUT-JSON-001.yaml) — Versioned agent reports (draft)

Requirements — [REQ-OUTPUT-001](specifications/requirements/REQ-OUTPUT-001.md)

- REQ-OUTPUT-001/B-01 → POST-01
- REQ-OUTPUT-001/B-02 → ERR-01, INV-01
- REQ-OUTPUT-001/B-03 → POST-02, INV-01
- REQ-OUTPUT-001/B-04 → POST-03, ERR-01
- Implementation [src/schemas.rs#L16](src/schemas.rs#L16)
- POST-01 · integration [tests/cli.rs#L25](tests/cli.rs#L25)
- ERR-01 · integration [tests/cli.rs#L70](tests/cli.rs#L70)
- ERR-01 · integration [tests/contracts.rs#L4](tests/contracts.rs#L4)
- POST-03 · integration [tests/contracts.rs#L32](tests/contracts.rs#L32)
- POST-02 · integration [tests/scheduler.rs#L325](tests/scheduler.rs#L325)
- INV-01 · integration [tests/scheduler.rs#L368](tests/scheduler.rs#L368)
- Missing links — PRE-01

## [PLAN-LIVE-001](specifications/contracts/PLAN-LIVE-001.yaml) — Replay post-merge planning safely within the ready limit (draft)

Requirements — [REQ-PLAN-001](specifications/requirements/REQ-PLAN-001.md)

- REQ-PLAN-001/B-01 → PRE-01, POST-01
- REQ-PLAN-001/B-02 → INV-01, ERR-01
- Missing links — implementation, PRE-01, POST-01, INV-01, ERR-01, unit, integration, mutation

## [PREVIEW-CLI-001](specifications/contracts/PREVIEW-CLI-001.yaml) — Offline preview commands (draft)

Requirements — [REQ-PREVIEW-001](specifications/requirements/REQ-PREVIEW-001.md)

- REQ-PREVIEW-001/B-01 → POST-01
- REQ-PREVIEW-001/B-02 → ERR-01
- REQ-PREVIEW-001/B-03 → INV-01, POST-02
- Implementation [src/prompt.rs#L112](src/prompt.rs#L112)
- Implementation [src/simulation.rs#L128](src/simulation.rs#L128)
- POST-02 · integration [tests/preview.rs#L5](tests/preview.rs#L5)
- POST-01 · integration [tests/preview.rs#L43](tests/preview.rs#L43)
- POST-01 · integration [tests/preview.rs#L123](tests/preview.rs#L123)
- ERR-01 · integration [tests/preview.rs#L169](tests/preview.rs#L169)
- POST-01 · integration [tests/preview.rs#L273](tests/preview.rs#L273)
- Missing links — PRE-01, INV-01

## [QUOTA-LIVE-001](specifications/contracts/QUOTA-LIVE-001.yaml) — Resume the interrupted role after quota exhaustion (draft)

Requirements — [REQ-QUOTA-001](specifications/requirements/REQ-QUOTA-001.md)

- REQ-QUOTA-001/B-01 → PRE-01, POST-01
- REQ-QUOTA-001/B-02 → INV-01, ERR-01
- Missing links — implementation, PRE-01, POST-01, INV-01, ERR-01, unit, integration, mutation

## [REVIEW-LIVE-001](specifications/contracts/REVIEW-LIVE-001.yaml) — Gate revisions and squash merges on the reviewed head (draft)

Requirements — [REQ-REVIEW-001](specifications/requirements/REQ-REVIEW-001.md)

- REQ-REVIEW-001/B-01 → PRE-01, POST-01
- REQ-REVIEW-001/B-02 → INV-01, ERR-01
- Missing links — implementation, PRE-01, POST-01, INV-01, ERR-01, unit, integration, mutation

## [SNAPSHOT-LIVE-001](specifications/contracts/SNAPSHOT-LIVE-001.yaml) — Explain the next milestone action without writes (draft)

Requirements — [REQ-SNAPSHOT-001](specifications/requirements/REQ-SNAPSHOT-001.md)

- REQ-SNAPSHOT-001/B-01 → PRE-01, POST-01
- REQ-SNAPSHOT-001/B-02 → INV-01, ERR-01
- REQ-SNAPSHOT-001/B-03 → POST-02
- REQ-SNAPSHOT-001/B-04 → PRE-02, INV-02, ERR-02
- REQ-SNAPSHOT-001/B-05 → POST-03, ERR-01, ERR-02
- REQ-SNAPSHOT-001/B-06 → POST-02, ERR-01
- Missing links — implementation, PRE-01, PRE-02, POST-01, POST-02, POST-03, INV-01, INV-02, ERR-01, ERR-02, unit, integration, mutation

## [STATUS-LIVE-001](specifications/contracts/STATUS-LIVE-001.yaml) — Show live scheduler status, work and quota waits (draft)

Requirements — [REQ-STATUS-001](specifications/requirements/REQ-STATUS-001.md)

- REQ-STATUS-001/B-01 → PRE-01, POST-01, INV-01
- REQ-STATUS-001/B-02 → ERR-01, INV-01
- REQ-STATUS-001/B-03 → POST-02
- Missing links — implementation, PRE-01, POST-01, POST-02, INV-01, ERR-01, unit, integration, mutation

## [TREE-LIVE-001](specifications/contracts/TREE-LIVE-001.yaml) — Isolate implementation and revision worktrees (draft)

Requirements — [REQ-TREE-001](specifications/requirements/REQ-TREE-001.md)

- REQ-TREE-001/B-01 → PRE-01, POST-01
- REQ-TREE-001/B-02 → INV-01, ERR-01
- Missing links — implementation, PRE-01, POST-01, INV-01, ERR-01, unit, integration, mutation

## [TRIAL-LIVE-001](specifications/contracts/TRIAL-LIVE-001.yaml) — Demonstrate the complete sandbox lifecycle (draft)

Requirements — [REQ-TRIAL-001](specifications/requirements/REQ-TRIAL-001.md)

- REQ-TRIAL-001/B-01 → PRE-01, POST-01
- REQ-TRIAL-001/B-02 → INV-01, ERR-01
- REQ-TRIAL-001/B-03 → POST-02, INV-01, ERR-01
- Missing links — implementation, PRE-01, POST-01, POST-02, INV-01, ERR-01, unit, integration, mutation

## [VISIBILITY-LIVE-001](specifications/contracts/VISIBILITY-LIVE-001.yaml) — Track milestone progress and human escalations on GitHub (draft)

Requirements — [REQ-VISIBILITY-001](specifications/requirements/REQ-VISIBILITY-001.md)

- REQ-VISIBILITY-001/B-01 → PRE-01, POST-01
- REQ-VISIBILITY-001/B-02 → POST-02, INV-01
- REQ-VISIBILITY-001/B-03 → ERR-01, INV-01
- Missing links — implementation, PRE-01, POST-01, POST-02, INV-01, ERR-01, unit, integration, mutation

## [REQ-ACTOR-001](specifications/requirements/REQ-ACTOR-001.md) — Distinguish agent activity from maintainer activity (approved)

Contracts — [ACTOR-LIVE-001](specifications/contracts/ACTOR-LIVE-001.yaml)

Maintainers can tell who acted directly in GitHub, including on actions without a message.



[Decision #10](https://github.com/efuquen/agent-orchestrator/issues/10) fixes the identity model.

Use the live profile. Issue #11 verifies
role routing with a recording adapter. Issue #19 verifies attribution on GitHub.

**Scope** M2.0 sandbox

- Actor means the authenticated GitHub principal identified by stable numeric user ID.
- Inbound actor classes are exact numeric matches: implementer.bot_id (implementer), reviewer_planner.bot_id (reviewer/planner), maintainer_id (maintainer), and any other ID (unknown third-party actor). Only the expected bot class may authorize automated transitions; maintainer and unknown third-party records never count as bot authority.
- Operation permission profiles define the minimum GitHub App repository grants required before scheduling. In dry_run mode both roles require metadata:read, contents:read, pull_requests:read, issues:read, checks:read and statuses:read, and reviewer_planner additionally requires administration:read. In live mode implementer requires metadata:read, contents:write, pull_requests:write, issues:read, checks:read and statuses:read, while reviewer_planner requires metadata:read, contents:write, pull_requests:write, issues:write, checks:read, statuses:read and administration:read.
- Authored text attribution means a visible deterministic footer line containing role, harness (or scheduler), run_id and work reference (for example `role=reviewer | harness=codex | run=R1 | ref=PR#8`). Attribution explains comments for humans and never grants authority.
- **B-01** Attribute branches, commits, pushes, PRs, implementation replies and hold-work evidence comments to the implementer. Attribute reviews, planning issues, scheduler labels, scheduler escalation comments and merges to the reviewer/planner account. Include the canonical attribution footer (role, harness or scheduler, run ID and work reference) in authored text.
  - **Given** maintainer 10 and bots 20 and 30 **When** the issue 11 recording adapter simulates run R1 publishing PR 8, an implementation reply, a hold-work note, a review, a label change and an escalation **Then** the adapter records 20 on the PR, reply and hold-work note, and 30 on the review, label change and escalation. Authored text includes the canonical attribution footer (for example role=reviewer | harness=codex | run=R1 | ref=PR#8)
- **B-02** Only the scheduler performs remote writes. Verify actor ID and expected role for inbound records. Classify maintainer and unknown third-party actors separately from bots and never infer authority from text, commit metadata or login alone; during inbound reconstruction ignore non-authoritative records and continue without granting authority. On credential or required-actor preflight failure stop before writes or agent launch, identify the affected role and cause without printing secrets, emit sanitized stderr only before a valid repository and positive milestone initialize the live journal, record a sanitized error event in live mode once journal identity is validated, and keep offline previews and --dry-run free of journal writes.
  - **Given** a live TOML profile with missing repository or milestone 0, or with an unknown field or shared key_path between roles **When** preflight parses and validates the profile in live mode before journal initialization **Then** reject the profile before any network call with a sanitized field or role error on stderr only, without opening or writing a journal file
  - **Given** two different credentials resolving to 20, or one resolving to 10 **When** preflight runs with a valid personal gh session **Then** the command fails with zero writes and zero launches
  - **Given** a review marker copied by maintainer 10, a legacy comment from 10, and a copied review marker from unknown third-party actor 99 alongside a valid PR 8 timeline **When** the scheduler reconstructs PR 8 **Then** reconstruction continues without fatal error, none of those records counts as a bot review, approval or claim, and actor 99 is not classified as the maintainer
  - **Given** a live profile with valid repository example/sandbox and milestone 4 plus a sentinel string embedded in a PEM key, installation token and raw authentication error response **When** preflight fails after journal initialization in live mode and again in --dry-run mode **Then** stderr contains only the sanitized role and reason code with no sentinel; live mode appends one sanitized error event to the journal without the sentinel, and --dry-run leaves the journal unopened and untouched
- **B-03** Use two distinct private GitHub Apps, one for implementation and one for review and planning, with distinct App IDs, distinct installation IDs and distinct bot user IDs (neither bot user ID equal to maintainer_id; App and installation IDs live in separate GitHub namespaces and may numerically match maintainer_id). Only the scheduler may obtain installation tokens. Keep keys and tokens inaccessible to agents. Verify effective repository permissions against the requested operation profile. Renew expired tokens for the same verified installation or stop without falling back to another identity.
  - **Given** App 10 owns installation 201 for example/sandbox and bot 20, App 102 owns 202 and bot 30, and maintainer_id is 10 **When** both keys and all requested grants match the dry_run or live profile **Then** allow the cross-namespace match between App ID 10 and maintainer_id 10 and return implementer 20 and reviewer/planner 30 with zero repository writes or launches
  - **Given** two installation tokens issued by the same App, a personal token, or a bot_id equal to maintainer_id 10 **When** preflight runs **Then** reject the configuration before launching agents or writing to the repository
  - **Given** reviewer_planner installation 202 grants contents:read instead of contents:write in live mode (or lacks administration:read in dry_run mode) **When** preflight verifies repository grants **Then** report a sanitized reviewer_planner insufficient-permission error naming the missing grant and select no work
  - **Given** the reviewer token expired during a quota pause **When** renewal for the pinned reviewer installation fails **Then** report a reviewer authentication error without posting or using the implementer token
- **B-04** Accept the documented live TOML profile only from trusted storage. Require absolute profile and PEM paths with no symlink in the file or any ancestor directory, regular files outside the checkout and agent mounts, and no group or world access bits (Unix mode & 0o077 == 0). Reject missing or unknown fields, inline credentials, non-positive IDs and shared keys. Identify the failing profile or role and cause without exposing key material, tokens or raw authentication responses.
  - **Given** App 10 owns installation 201 for example/sandbox and bot 20, App 102 owns 202 and bot 30, and maintainer_id is 10 **When** both keys and all requested grants match the dry_run or live profile **Then** allow the cross-namespace match between App ID 10 and maintainer_id 10 and return implementer 20 and reviewer/planner 30 with zero repository writes or launches
  - **Given** reviewer key path traverses a symlink (whether pointing inside or outside the checkout) or has Unix mode 0644 **When** preflight runs **Then** reject the configuration with a sanitized reviewer path or permission error and select no work
  - **Given** a live TOML profile with missing repository or milestone 0, or with an unknown field or shared key_path between roles **When** preflight parses and validates the profile in live mode before journal initialization **Then** reject the profile before any network call with a sanitized field or role error on stderr only, without opening or writing a journal file
  - **Given** reviewer_planner installation 202 grants contents:read instead of contents:write in live mode (or lacks administration:read in dry_run mode) **When** preflight verifies repository grants **Then** report a sanitized reviewer_planner insufficient-permission error naming the missing grant and select no work
  - **Given** a live profile with valid repository example/sandbox and milestone 4 plus a sentinel string embedded in a PEM key, installation token and raw authentication error response **When** preflight fails after journal initialization in live mode and again in --dry-run mode **Then** stderr contains only the sanitized role and reason code with no sentinel; live mode appends one sanitized error event to the journal without the sentinel, and --dry-run leaves the journal unopened and untouched

**Failure and recovery** Missing, human, third-party, shared, unexpected or unverifiable actor, including credential fallback to the local CLI session. Reject invalid profiles, unknown fields, symlinks, shared file permissions, unsafe key paths, missing repository grants, insufficient operation permissions and failed installation token renewal.

**Outside scope** Unattended multi-host deployment

Dependencies — [REQ-EVENT-001](specifications/requirements/REQ-EVENT-001.md)


## [REQ-CLAIM-001](specifications/requirements/REQ-CLAIM-001.md) — Recover claimed issues without duplicating work (draft)

Contracts — [CLAIM-LIVE-001](specifications/contracts/CLAIM-LIVE-001.yaml)

Operators can interrupt a run and resume the same issue safely.

**Scope** M2.0 sandbox

- Authenticated claim history means GitHub issue label transitions and linked PR records verified as authored by the pinned automation identities.
- **B-01** Replace state:ready with state:in-progress before launch. Reconcile authenticated claim history, deterministic issue branch and linked PR before replaying any uncertain write.
  - **Given** issue 12 claimed before a crash with no branch **When** the scheduler restarts **Then** it resumes 12 once without another claim
- **B-02** GitHub is the durable record. Reuse one branch and at most one open PR per issue. Persist the revision round with the PR. Concurrent hosts are outside M2. Exit on lock contention. Re-read uncertain results before retry. Escalate ambiguity to a human without starting more work.
  - **Given** a successful PR creation whose response was lost **When** the scheduler retries **Then** it reuses the linked PR and its round
  - **Given** one scheduler holding the repository lock **When** another starts on the same host **Then** the second exits without claiming

**Failure and recovery** Lock held, ambiguous ownership, conflicting links or unknown mutation outcome.

**Outside scope** Unattended multi-host deployment

Dependencies — [REQ-SNAPSHOT-001](specifications/requirements/REQ-SNAPSHOT-001.md)


## [REQ-EVENT-001](specifications/requirements/REQ-EVENT-001.md) — Record redacted scheduler events by run (approved)

Contracts — [EVENT-LIVE-001](specifications/contracts/EVENT-LIVE-001.yaml)

Operators can reconstruct decisions and attempted effects without exposing private inputs.

Use a synthetic scheduler and a temporary private directory. Inject a secret into a failed adapter response.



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

**Scope** M2.0 sandbox

- The journal is local evidence. A run is one scheduler invocation.
- **B-01** Correlate decisions, role attempts and remote effects in append order.
  - **Given** run R1 selects issue 4, launches attempt A and opens PR 8 **When** the scheduler completes **Then** one ordered stream links issue 4, A and PR 8 with the decision reason and confirmed outcome
- **B-02** Keep credentials and private inputs out of every output.
  - **Given** a sentinel in a token, prompt, branch name and provider stderr **When** authentication or execution fails **Then** the log and both output streams contain only safe identifiers and error codes, never the sentinel
- **B-03** Expose gaps without authorizing retries.
  - **Given** the PR request succeeds but its result cannot be appended **When** the scheduler reaches the next dispatch **Then** it reports degraded recording, stops new dispatches and leaves the intent unresolved pending GitHub reconciliation

**Failure and recovery** Report a sanitized recording error on stderr and stop new dispatches. Preserve prior lines, report an uncertain effect as unresolved and reconcile against GitHub before any retry. Never repeat a write to repair history.

**Outside scope** Unattended recovery, remote log collection and external alerting


## [REQ-HARNESS-001](specifications/requirements/REQ-HARNESS-001.md) — Run isolated Codex and agy roles (draft)

Contracts — [HARNESS-LIVE-001](specifications/contracts/HARNESS-LIVE-001.yaml)

Operators can run either configured harness without granting agents publication authority.

**Scope** M2.0 sandbox

- Allowed diff means a non-empty working-tree change confined to the assigned worktree without modifying protected paths (such as CI workflows or scheduler configuration) or introducing secrets.
- **B-01** Validate one final report against OUTPUT-JSON-001. Only IMPLEMENTED plus independently passing checks and an allowed diff permits scheduler publication.
  - **Given** agy implementation with passing independent checks and an allowed diff **When** IMPLEMENTED validates **Then** the scheduler alone can publish and Codex review receives read-only inputs
- **B-02** Exclude GitHub credentials from child environments, prompts, files and logs. Treat reported commands as data. Discard late results after cancellation. Withhold publication and surface a sanitized human handoff for non-quota failures. Route quota signals to the pause policy.
  - **Given** a failed check or cancelled process **When** a valid IMPLEMENTED arrives late **Then** no push or PR occurs
  - **Given** sentinel GitHub credentials in the parent **When** both harnesses run against fixtures **Then** neither child nor its prompts or logs expose the sentinels

**Failure and recovery** Malformed output, cancellation, failed checks, forbidden diff, BLOCKED or INCOMPLETE.

**Outside scope** Unattended multi-host deployment

Dependencies — [REQ-TREE-001](specifications/requirements/REQ-TREE-001.md), [REQ-OUTPUT-001](specifications/requirements/REQ-OUTPUT-001.md)


## [REQ-HISTORY-001](specifications/requirements/REQ-HISTORY-001.md) — Follow events and query run history and provider usage (draft)

Contracts — [HISTORY-LIVE-001](specifications/contracts/HISTORY-LIVE-001.yaml)

Operators can trace an issue across runs or isolate one run and quantify its cost in attempts and reported tokens.

Replay two synthetic runs sharing issue 4, then append an event while following the log.

**Scope** M2.0 sandbox

- An invocation is a distinct role attempt, including a retry.
- **B-01** Filter by exact issue or run and follow new records once.
  - **Given** R1 touches issues 4 and 40 and R2 touches 4 **When** history --issue 4 runs **Then** only issue 4 records from both runs appear in append order
  - **Given** a follower at EOF and half of event 9 **When** the writer finishes the line and appends event 10 **Then** emit 9 and 10 once each in order
- **B-02** Count attempts, retries and usage without inventing missing values.
  - **Given** attempt A reports 120 input and 30 output tokens twice and retry B omits usage **When** history --run R1 runs **Then** show two invocations, one retry, known totals 120 and 30, and one unknown attempt
- **B-03** Identify incomplete history without presenting false success.
  - **Given** a valid intent followed by a truncated result **When** history reads the file **Then** show the intent as unresolved, identify the gap and exit nonzero without printing raw bytes

**Failure and recovery** Show only verified records with a sanitized gap diagnostic and nonzero exit. Mark totals incomplete. A follower waits for the final newline while the writer remains active. Reject invalid filters before reading.

**Outside scope** Unattended recovery, remote log collection and external alerting

Dependencies — [REQ-EVENT-001](specifications/requirements/REQ-EVENT-001.md)


## [REQ-OUTPUT-001](specifications/requirements/REQ-OUTPUT-001.md) — Check role decisions before acting (draft)

Contracts — [OUTPUT-JSON-001](specifications/contracts/OUTPUT-JSON-001.yaml)

A maintainer can verify agent reports locally before connecting providers.

**Scope** Offline validation of role reports and scheduler handoffs.

- A report is one versioned JSON object for a single role.
- **B-01** Expose the same versioned contract in role prompts and exported schemas.
  - **Given** Three role previews. **When** I compare each schema to its exported file. **Then** All agree and include field descriptions and a version.
- **B-02** Reject malformed, incompatible or contradictory decisions before acting.
  - **Given** An approval with a blocker or an unsupported version. **When** I validate it offline. **Then** The command fails without changing GitHub or the working tree.
- **B-03** Preserve implementation evidence and route unfinished work to a human.
  - **Given** A blocked revision for PR 7 with a recorded check. **When** The scheduler processes the report. **Then** It requests human attention for PR 7 with the report and no push.
- **B-04** Separate planner escalation, waiting, proposals and completion.
  - **Given** A planner asks for a decision. **When** It also proposes an issue or declares completion. **Then** Validation rejects the conflicting actions.

**Failure and recovery** Reject invalid reports before acting on the proposed decision.

**Outside scope** Live provider integration and GitHub writes


## [REQ-PLAN-001](specifications/requirements/REQ-PLAN-001.md) — Replay post-merge planning safely within the ready limit (draft)

Contracts — [PLAN-LIVE-001](specifications/contracts/PLAN-LIVE-001.yaml)

Maintainers receive bounded follow-up work after each merge without duplicates.

**Scope** M2.0 sandbox

- Proposal key means the deterministic tuple (repository, milestone, merge SHA, proposal index) used to deduplicate planned issues.
- **B-01** Record the plan and stable proposal keys by repository, milestone, merge SHA and proposal index in authenticated GitHub records. Reconcile each creation by key before retry.
  - **Given** A created just before a crash **When** the merge event replays **Then** the existing A is recognized and no duplicate appears
- **B-02** Count open state:ready issues in this milestone immediately before each creation. Fill available slots in proposal order up to two. Never declare completion with open work. Reconcile before replay. Defer excess work and reject false completion without closing the milestone.
  - **Given** one ready issue and proposals A and B **When** the plan runs **Then** only A is created and the ready count reaches two
  - **Given** two ready issues **When** the planner declares completion **Then** the milestone stays open and no issue is added

**Failure and recovery** Uncertain creation, exhausted capacity or contradictory completion.

**Outside scope** Unattended multi-host deployment

Dependencies — [REQ-REVIEW-001](specifications/requirements/REQ-REVIEW-001.md), [REQ-OUTPUT-001](specifications/requirements/REQ-OUTPUT-001.md)


## [REQ-PREVIEW-001](specifications/requirements/REQ-PREVIEW-001.md) — Rehearse a milestone offline (draft)

Contracts — [PREVIEW-CLI-001](specifications/contracts/PREVIEW-CLI-001.yaml)

A maintainer can inspect the context and scheduling decisions before enabling live adapters.

**Scope** Offline role prompts and a simulated milestone.

- A preview is a locally composed prompt or a simulated scheduler trace.
- **B-01** Inspect role-specific instructions before spending quota.
  - **Given** A reviewer configured with verify and an implementer with build. **When** I print the reviewer prompt. **Then** I see rules, verify, repository guidance, task and review schema in order, without build.
- **B-02** Reject invalid inputs before printing any preview.
  - **Given** A missing skill or a mismatched plugin version. **When** I simulate. **Then** The process fails with a diagnostic and empty stdout.
- **B-03** Exercise the scheduler through quota recovery and completion offline.
  - **Given** No plugins, credentials or network. **When** I simulate twice. **Then** Both traces show the same revision, virtual quota delay, approval, merge and planner completion.

**Failure and recovery** Reject invalid context before printing a preview.

**Outside scope** Live provider calls and GitHub mutations


## [REQ-QUOTA-001](specifications/requirements/REQ-QUOTA-001.md) — Resume the interrupted role after quota exhaustion (draft)

Contracts — [QUOTA-LIVE-001](specifications/contracts/QUOTA-LIVE-001.yaml)

Operators retain their claim and revision budget across provider pauses.

**Scope** M2.0 sandbox

- Quota signal means a classified provider rate-limit or quota-exhaustion error distinct from ordinary command failures.
- **B-01** For a future reset wait until reset plus 60 seconds. Otherwise back off 5, 15, 30 then 60 minutes capped per consecutive quota failure. Reset the counter on success.
  - **Given** review round 2 at 10:00 UTC with reset 10:10 **When** the clock reaches 10:11 **Then** review resumes once after refresh with round 2 and the original claim
  - **Given** five consecutive quota errors without a usable reset **When** virtual time advances **Then** waits are 5, 15, 30, 60 and 60 minutes
- **B-02** Leave labels and round untouched. Refresh GitHub before resuming the interrupted role. Never repeat implementation for a paused review. Discard stale context and reschedule. Report ordinary failures without quota retries.
  - **Given** a PR closed during sleep **When** the timer expires **Then** no stale review is posted

**Failure and recovery** Stale work after wake or ordinary failure without a quota signal.

**Outside scope** Unattended multi-host deployment

Dependencies — [REQ-HARNESS-001](specifications/requirements/REQ-HARNESS-001.md)


## [REQ-REVIEW-001](specifications/requirements/REQ-REVIEW-001.md) — Gate revisions and squash merges on the reviewed head (draft)

Contracts — [REVIEW-LIVE-001](specifications/contracts/REVIEW-LIVE-001.yaml)

Maintainers can trust that only independently approved code reaches the sandbox base branch.

**Scope** M2.0 sandbox

- Independent approval means a non-dismissed GitHub approval by the pinned reviewer identity on the current PR head SHA, distinct from the PR author.
- **B-01** Persist each blocker-driven revision once per reviewed head. Nits alone never require revision. Squash merge only after independent approval on the same head, then reconcile linked issue closure.
  - **Given** round 3 of 4 and a blocker on H1 **When** the same review is observed twice **Then** round 4 starts once and another blocker on H2 triggers human intervention
- **B-02** Recheck head and passing required checks immediately before approval and merge. Bind both requests to the reviewed SHA. Require zero unresolved blockers and enforce branch protection. Withhold merge. Refresh changed work for review. At the limit set state:needs-human instead of starting another revision.
  - **Given** approved H1 **When** H2 replaces H1 before merge **Then** neither H2 nor a stale approval authorizes merge
  - **Given** independent approval on H2 with only nits and green required checks **When** the scheduler refreshes unchanged H2 **Then** one squash merge occurs and the linked issue closes

**Failure and recovery** Head changed, self-review, stale approval, incomplete checks or another revision requested at the round limit.

**Outside scope** Unattended multi-host deployment

Dependencies — [REQ-HARNESS-001](specifications/requirements/REQ-HARNESS-001.md), [REQ-QUOTA-001](specifications/requirements/REQ-QUOTA-001.md), [REQ-OUTPUT-001](specifications/requirements/REQ-OUTPUT-001.md)


## [REQ-SNAPSHOT-001](specifications/requirements/REQ-SNAPSHOT-001.md) — Explain the next milestone action without writes (draft)

Contracts — [SNAPSHOT-LIVE-001](specifications/contracts/SNAPSHOT-LIVE-001.yaml)

Operators can compare a proposed action with live GitHub before enabling execution.

**Scope** M2.0 sandbox

- Actor means the authenticated GitHub principal identified by stable ID.
- **B-01** Read all pages of issues, linked PRs, labels, reviews, heads and required checks. Report scope, actors, selected target and reason or why idle. Apply merge, review, revise, implement priority in that order.
  - **Given** approved PR 8 has a failed required build and issue 2 is ready **When** all pages and policies are readable **Then** select implement issue 2 without mutations
  - **Given** ready issue 1 and approved PR 2 with passing checks on page two **When** dry-run reads both pages **Then** it selects merge PR 2 and records zero mutations
- **B-02** No GitHub writes, worktrees or agent launches. Offline preview modes never load live credentials or contact GitHub. On incomplete reads or conflicting states return a diagnostic and no proposed action. Missing, pending or failed required checks exclude the PR from review and merge.
  - **Given** ready issue 2 and state:approved PR 8 with passing checks on head B **When** dry-run finds no review **Then** exit nonzero with empty stdout and a sanitized stderr diagnostic identifying PR 8 and the missing approval
  - **Given** ready issue 2 and state:approved PR 8 with passing checks on head B **When** dry-run finds only a dismissed approval for B **Then** exit nonzero with empty stdout and a sanitized stderr diagnostic identifying PR 8 and the dismissal
  - **Given** ready issue 2 and state:approved PR 8 with passing checks on head B **When** dry-run finds only the PR author approving B **Then** exit nonzero with empty stdout and a sanitized stderr diagnostic identifying PR 8 and the lack of independence
  - **Given** ready issue 2 and state:approved PR 8 with passing checks on head B **When** dry-run finds the pinned reviewer approved only head A **Then** exit nonzero with empty stdout and a sanitized stderr diagnostic identifying PR 8 and the stale approval
  - **Given** PR 2 alone with a missing or pending required check **When** dry-run runs **Then** no merge is proposed
  - **Given** issue 1 both ready and in progress or page two unavailable **When** dry-run runs **Then** it exits nonzero without selecting work
- **B-03** Select the lowest eligible number within the highest priority action across all pages.
  - **Given** ready issues 9 and 2 in either page order and no PRs **When** dry-run completes **Then** exit 0 with action implement, target 2 and reason ready
- **B-04** Discover required checks for each PR base. Require passing results on the current head for review and merge. Distinguish an unknown policy from a known unmet check.
  - **Given** only PR 8 with valid approval for B and required build passing on old head A and pending on current head B **When** dry-run completes **Then** exit 0 with action idle, null target and reason checks_blocked
  - **Given** ready issue 2 and PR 8 whose base protection cannot be read **When** dry-run attempts policy discovery **Then** exit nonzero with empty stdout and a policy diagnostic on stderr
  - **Given** approved PR 8 has a failed required build and issue 2 is ready **When** all pages and policies are readable **Then** select implement issue 2 without mutations
- **B-05** Emit one JSON decision on success, including idle. On error leave stdout empty.
  - **Given** ready issue 2 and state:approved PR 8 with passing checks on head B **When** dry-run finds no review **Then** exit nonzero with empty stdout and a sanitized stderr diagnostic identifying PR 8 and the missing approval
  - **Given** ready issue 2 and state:approved PR 8 with passing checks on head B **When** dry-run finds only a dismissed approval for B **Then** exit nonzero with empty stdout and a sanitized stderr diagnostic identifying PR 8 and the dismissal
  - **Given** ready issue 2 and state:approved PR 8 with passing checks on head B **When** dry-run finds only the PR author approving B **Then** exit nonzero with empty stdout and a sanitized stderr diagnostic identifying PR 8 and the lack of independence
  - **Given** ready issue 2 and state:approved PR 8 with passing checks on head B **When** dry-run finds the pinned reviewer approved only head A **Then** exit nonzero with empty stdout and a sanitized stderr diagnostic identifying PR 8 and the stale approval
  - **Given** ready issues 9 and 2 in either page order and no PRs **When** dry-run completes **Then** exit 0 with action implement, target 2 and reason ready
  - **Given** only PR 8 with valid approval for B and required build passing on old head A and pending on current head B **When** dry-run completes **Then** exit 0 with action idle, null target and reason checks_blocked
  - **Given** ready issue 2 and PR 8 whose base protection cannot be read **When** dry-run attempts policy discovery **Then** exit nonzero with empty stdout and a policy diagnostic on stderr
- **B-06** Reject the entire snapshot before ranking if any state:approved PR lacks a valid independent approval on its current head. Never fall back to idle or other work, even if checks would also exclude that PR.
  - **Given** ready issue 2 and state:approved PR 8 with passing checks on head B **When** dry-run finds no review **Then** exit nonzero with empty stdout and a sanitized stderr diagnostic identifying PR 8 and the missing approval
  - **Given** ready issue 2 and state:approved PR 8 with passing checks on head B **When** dry-run finds only a dismissed approval for B **Then** exit nonzero with empty stdout and a sanitized stderr diagnostic identifying PR 8 and the dismissal
  - **Given** ready issue 2 and state:approved PR 8 with passing checks on head B **When** dry-run finds only the PR author approving B **Then** exit nonzero with empty stdout and a sanitized stderr diagnostic identifying PR 8 and the lack of independence
  - **Given** ready issue 2 and state:approved PR 8 with passing checks on head B **When** dry-run finds the pinned reviewer approved only head A **Then** exit nonzero with empty stdout and a sanitized stderr diagnostic identifying PR 8 and the stale approval

**Failure and recovery** Incomplete reads, conflicting labels, invalid approval on a state:approved PR, unreadable, empty or unsupported protection policy, or a head change during collection.

**Outside scope** Unattended multi-host deployment

Dependencies — [REQ-ACTOR-001](specifications/requirements/REQ-ACTOR-001.md)


## [REQ-STATUS-001](specifications/requirements/REQ-STATUS-001.md) — Show live scheduler status, work and quota waits (draft)

Contracts — [STATUS-LIVE-001](specifications/contracts/STATUS-LIVE-001.yaml)

Operators can distinguish active work, idle polling, quota sleep and stale observations.

Use a fake clock and pause a reviewer at 12:00 UTC with a 12:05 UTC provider reset.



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

**Scope** M2.0 sandbox

- Freshness is elapsed UTC time since the most recent scheduler observation.
- **B-01** Show the current role, target, elapsed time and next retry during quota sleep.
  - **Given** R1 pauses review of PR 8 in round 2 at 12:00 UTC with reset at 12:05 **When** status runs at 12:01 with a fresh heartbeat **Then** show waiting_quota, reviewer, PR 8, round 2, elapsed 60 seconds and resume at 12:06 UTC
  - **Given** a stale review observation **When** a fresh stopped observation arrives **Then** show stopped even after another 61 seconds
- **B-02** Distinguish stale observation from an idle or completed run.
  - **Given** the last idle heartbeat was at 12:00:00 UTC **When** status runs at ages 60 and 61 seconds **Then** show idle at 60 and stale with last observation time at 61, never completion
  - **Given** a stale review observation **When** a fresh stopped observation arrives **Then** show stopped even after another 61 seconds
  - **Given** the only observation for R1 is a failed state recorded 61 seconds ago **When** status reads R1 for the first time **Then** show failed without requiring an earlier heartbeat
- **B-03** Report scoped progress and expose unavailable counts.
  - **Given** the last complete snapshot shows two ready issues and one merged PR **When** the next snapshot read fails **Then** mark progress unavailable with its last observation time and do not substitute zeros

**Failure and recovery** Return unknown for invalid or missing data and stale for age strictly greater than 60 seconds. Exit nonzero and show last trustworthy time if known. Never infer a crash or completion. A fresh observation supersedes stale state.

**Outside scope** Unattended recovery, remote log collection and external alerting

Dependencies — [REQ-EVENT-001](specifications/requirements/REQ-EVENT-001.md), [REQ-SNAPSHOT-001](specifications/requirements/REQ-SNAPSHOT-001.md), [REQ-QUOTA-001](specifications/requirements/REQ-QUOTA-001.md)


## [REQ-TREE-001](specifications/requirements/REQ-TREE-001.md) — Isolate implementation and revision worktrees (draft)

Contracts — [TREE-LIVE-001](specifications/contracts/TREE-LIVE-001.yaml)

Contributors keep their checkout intact while the scheduler prepares or resumes work.

**Scope** M2.0 sandbox

- Scheduler-owned worktree means an isolated Git worktree created under the scheduler's managed directory for a single claimed issue.
- **B-01** Create a dedicated issue worktree from the recorded revision. Reuse the PR branch for revisions. Remove only clean scheduler-owned worktrees after publication or completion.
  - **Given** issue 12 and a dirty main checkout **When** implementation starts **Then** only the isolated issue 12 tree changes
  - **Given** PR 9 at H2 **When** revision starts with no local tree **Then** the new tree starts at H2 on the existing branch
- **B-02** Restrict implementation writes to its workspace and review to read-only inputs. Keep personal git configuration, credential helpers and other workspaces inaccessible. Preserve files and stop for inspection without reset, push or deletion.
  - **Given** unpublished edits in a recovered tree **When** cleanup runs **Then** edits survive and the operator sees a hold

**Failure and recovery** Dirty, foreign or divergent worktree, or isolation unavailable.

**Outside scope** Unattended multi-host deployment

Dependencies — [REQ-CLAIM-001](specifications/requirements/REQ-CLAIM-001.md)


## [REQ-TRIAL-001](specifications/requirements/REQ-TRIAL-001.md) — Demonstrate the complete sandbox lifecycle (draft)

Contracts — [TRIAL-LIVE-001](specifications/contracts/TRIAL-LIVE-001.yaml)

Maintainers can inspect evidence of an end-to-end run before considering unattended deployment.

**Scope** M2.0 sandbox

- Actor means the authenticated GitHub principal identified by stable ID.
- **B-01** Capture links and observed actors for dry run, claim, PR, requested revision, new head, approval, squash merge, closure and bounded planning.
  - **Given** a disposable issue and two verified bots **When** a real revision cycle completes **Then** the evidence shows distinct PR and review authors, one merge and at most two ready issues
- **B-02** Keep the trial separate from automated checks. Label simulated failures and real operations explicitly. Redact credentials and private inputs. Stop the trial, record the discrepancy and leave acceptance open.
  - **Given** a simulated quota pause during review and a changed head **When** the run resumes **Then** the claim survives and fresh approval precedes merge
  - **Given** a write attributed to the maintainer **When** the trial is evaluated **Then** acceptance remains open
- **B-03** Reconstruct a run across local observations and authenticated GitHub records.
  - **Given** run R1 pauses while reviewing PR 8 and resumes before merge **When** the maintainer compares status, history, project views and the milestone summary **Then** the wait and retry explain the gap and the same PR links to one confirmed merge
  - **Given** R1 has a missing journal result or duplicate escalation for one incident **When** evidence is reviewed **Then** document the discrepancy and leave acceptance open

**Failure and recovery** Unexpected actor, duplicate effect, stale approval or missing evidence.

**Outside scope** Unattended multi-host deployment

Dependencies — [REQ-PLAN-001](specifications/requirements/REQ-PLAN-001.md), [REQ-HISTORY-001](specifications/requirements/REQ-HISTORY-001.md), [REQ-STATUS-001](specifications/requirements/REQ-STATUS-001.md), [REQ-VISIBILITY-001](specifications/requirements/REQ-VISIBILITY-001.md)


## [REQ-VISIBILITY-001](specifications/requirements/REQ-VISIBILITY-001.md) — Track milestone progress and human escalations on GitHub (draft)

Contracts — [VISIBILITY-LIVE-001](specifications/contracts/VISIBILITY-LIVE-001.yaml)

Maintainers can find active work, follow a run and see who needs to intervene from GitHub.

In a disposable repository add an issue to the milestone project and replay the same escalation twice.

**Scope** M2.0 sandbox

- An incident lasts from entry to needs-human until resolution.
- **B-01** Make the milestone board and summary reflect verified work.
  - **Given** issue 4 has linked PR 8 awaiting review **When** two reconciliations run **Then** one summary links both items and their run, and the project shows the PR awaiting review
- **B-02** Escalate once per incident under the verified scheduler identity.
  - **Given** PR 8 reaches its revision cap in R1 and the comment response is lost **When** R2 reconciles the same escalation **Then** one reviewer/planner comment links the original run and explains the required human decision
- **B-03** Prevent monitoring from changing work selection or impersonating a bot.
  - **Given** a maintainer copies the summary marker and a verified summary exists **When** the scheduler refreshes the milestone **Then** leave the copy untouched, exclude the verified summary from work counts and never use either marker as authority

**Failure and recovery** Report degraded visibility locally. Reconcile verified records before retry and stop the affected write if uncertain. Never replay implementation, clear an escalation or declare success because of a reporting failure.

**Outside scope** Unattended recovery, remote log collection and external alerting

Dependencies — [REQ-EVENT-001](specifications/requirements/REQ-EVENT-001.md), [REQ-ACTOR-001](specifications/requirements/REQ-ACTOR-001.md), [REQ-CLAIM-001](specifications/requirements/REQ-CLAIM-001.md), [REQ-REVIEW-001](specifications/requirements/REQ-REVIEW-001.md), [REQ-PLAN-001](specifications/requirements/REQ-PLAN-001.md)
