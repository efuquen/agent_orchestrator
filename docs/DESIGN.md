# How the scheduler works

Start with [the offline CLI](../README.md#try-it) to follow one synthetic
issue through review and merge. The scheduler chooses an action from a
snapshot. A role can report a result, but only the scheduler can ask the
repository adapter to change state.

The [PRD](PRD.md) defines the product goals. Everything through
[recorded ticks](#recorded-ticks) describes code available today.
[Live operation](#proposed-live-operation) is planned.

## Current components

### CLI capabilities

Choose one mode per invocation. **Only `--simulate` runs the scheduler.**
Follow a row from left to right to see what each command produces.

```mermaid
flowchart LR
    CLI[Offline CLI] -->|--simulate| Sim[Run a milestone] --> Timeline[Execution timeline]
    CLI -->|--print-prompt ROLE| Print[Build one prompt] --> Text[Prompt text]
    CLI -->|--validate-output ROLE| Check[Check JSON from stdin] --> Result[Success or error]
    CLI -->|--emit-schemas| Export[Generate schemas] --> Files[Three JSON files]
```

Use `planner`, `implementer` or `reviewer` for `ROLE`. Only simulation and
prompt preview accept an optional `--config` profile. Validation checks
one report against the selected role's rules. For example, an approval
with a blocker fails even if the JSON parses. Schema export writes to
[`schemas/`](../schemas/). See the [CLI examples](../README.md#try-it)
and [sample reports](agent-contracts.md).

### Simulation architecture

The simulation starts with one ready issue and runs the same scheduling
policy that library callers use. It supplies an in-memory repository, two
scripted agents and a virtual clock. Arrows show which component calls
which dependency during a tick.

```mermaid
flowchart TD
    Sim[Milestone simulation] -->|Run one tick at a time| Policy[Scheduler]
    Policy -->|Validate reports| Contracts[Role contracts]
    Repo[In-memory GitHub]
    Worker[Scripted implementer]
    Reviewer[Scripted reviewer]
    Policy -->|Read snapshot or<br/>apply change| Repo
    Policy -->|Implement or revise| Worker
    Policy -->|Review| Reviewer
```

For example, the scheduler asks the implementer to work on issue 1. It
validates the scripted report and asks the repository to open PR 2.
The next tick sees that PR in the snapshot. Rust traits let the scheduler
make these requests without contacting GitHub or launching an AI CLI.

After the mock merge, the simulation checks a scripted planner proposal
against the remaining work. The scheduler only calls the implementer and reviewer during a tick.
The simulation calls `Policy::tick` and prints a timeline.
[Recorded ticks](#recorded-ticks) are a separate library option.

### Prompt assembly

The prompt builder combines instructions and a sample task for one role.
The optional [development profile](../dev.toml) selects the harness label
and the workflow skills to include. The arrows below follow the inputs
into the prompt and show how each command uses it.

```mermaid
flowchart TD
    Profile[Optional profile] -->|Enable plugin| Plugin[Plugin rules and<br/>ordered skills]
    Profile -->|Harness label| Build[Prompt builder]
    Plugin --> Build
    Role[Role limits and<br/>output schema] --> Build
    Guidance[Optional AGENTS.md] --> Build
    Task[Synthetic task] --> Build
    Build --> Prompt[Complete role prompt]
    Prompt -->|--print-prompt| Display[Print the prompt]
    Prompt -->|--simulate| Measure[Report its size in bytes]
```

An enabled plugin resolves relative to the profile. A version mismatch
or missing skill stops the command before output. The builder places
role limits first, followed by plugin rules, skills in profile order,
local guidance, the task and finally the Rust-derived JSON schema.

**The simulation measures prompts without sending them to agents.**
Changing a skill can change the byte count while the scripted reviewer
still requests the same revision.

### Component reference

| Responsibility | Rust implementation |
| --- | --- |
| Select a CLI mode and start virtual time for simulation | [main.rs](../src/main.rs) |
| Load the profile and assemble role prompts | [prompt.rs](../src/prompt.rs) |
| Supply the in-memory repository, scripted agents and planner proposal | [simulation.rs](../src/simulation.rs) |
| Select work, run a tick and handle retries | [state.rs](../src/state.rs) |
| Define how the scheduler reads snapshots and requests changes | [github.rs](../src/github.rs) |
| Define the implementer and reviewer interfaces and their errors | [harness.rs](../src/harness.rs) |
| Define typed reports, validate decisions and export JSON schemas | [schemas.rs](../src/schemas.rs) |
| Record redacted events for library callers | [event.rs](../src/event.rs) |

## Current scheduling loop

### Scheduling priority

One tick reads a fresh snapshot and selects one action. Follow the **No**
arrows down the chart. The first **Yes** ends the search. If several items
match the same question, [Snapshot::next_action](../src/state.rs) takes the
first in snapshot order.

```mermaid
flowchart TD
    Start([Start tick]) --> Read[Read repository snapshot]
    Read --> A{Approved PR with<br/>green CI?}
    A -->|Yes| Merge([Merge PR])
    A -->|No| B{PR awaiting review<br/>with green CI?}
    B -->|Yes| Review([Review PR])
    B -->|No| C{PR needing revision?}
    C -->|Yes| Revise([Revise PR])
    C -->|No| D{Ready issue?}
    D -->|Yes| Implement([Implement issue])
    D -->|No| Idle([Sleep for poll interval])
```

For example, suppose an approved PR has pending CI, another PR needs
revision, and an issue is ready. The scheduler chooses **Revise**. Only
merge and review require green CI. If nothing qualifies, the scheduler
sleeps for 60 seconds by default.

### Executing an agent task

#### Which actions invoke an agent?

[Scheduling priority](#scheduling-priority) determines the action and target.
In the example above, **Revise** sends the PR to the implementer. The
offline simulation uses scripted agents for both roles.

| Selected action | Agent invoked | Target |
| --- | --- | --- |
| Merge | None | Approved PR |
| Review | Reviewer | PR awaiting review |
| Revise | Implementer | PR needing revision |
| Implement | Implementer | Ready issue |
| Idle | None | No eligible work |

#### What happens when an agent runs?

Each call to the [harness](../src/harness.rs) returns one of four results.
Only the first gives the scheduler a report to validate.

| Execution result | Meaning |
| --- | --- |
| Report returned | The harness produced a structured report. The scheduler checks whether its fields agree. |
| Invalid output | The harness could not parse the response as the expected report. |
| Command failed | The agent command failed to run successfully. |
| Quota exhausted | The provider reached a usage limit. The harness supplied a delay. |

```mermaid
flowchart TD
    Start([Review, Revise or Implement selected]) --> Call[Invoke assigned agent]
    Call --> Result{Execution result}
    Result -->|Report returned| Valid{Report valid?}
    Valid -->|Yes| Choose[Determine repository change]
    Choose --> Apply([Request change and end tick])
    Valid -->|No| Invalid[Handle invalid output]
    Result -->|Invalid output| Invalid
    Invalid --> Used{Invalid output<br/>already retried?}
    Used -->|No| Retry([Retry immediately])
    Used -->|Yes| Escalate([Escalate to human])
    Result -->|Command failed| Fail[Handle command failure]
    Fail --> Budget{Command retries<br/>remaining?}
    Budget -->|No| Escalate
    Budget -->|Yes| Delay([Wait and retry])
    Result -->|Quota exhausted| Pause[Sleep for supplied delay]
    Pause --> Stop([End tick without a write])
```

Both retry paths repeat **Invoke assigned agent** on the same target
within the same tick. A parse failure and a contradictory report share
one immediate retry. Command failures have a separate budget of three
retries by default, after 1, 2 and 4 seconds. Exhausting either budget
requests human intervention on the original issue or PR.

A quota wait ends the tick. The next tick reads a fresh snapshot, so
another action can take priority.

#### What does a valid report do?

The [scheduler](../src/state.rs) combines the selected action with the
[report](agent-contracts.md) to choose a repository change. For example,
a valid IMPLEMENTED report for **Revise** updates the existing PR.

| Selected action | Valid report | Scheduler request |
| --- | --- | --- |
| Review | APPROVE | Mark the PR approved. |
| Review | REVISE | Request revision, or escalate to a human at the round limit. |
| Implement | IMPLEMENTED | Open a PR for the issue. |
| Revise | IMPLEMENTED | Push a revision to the PR. |
| Implement or Revise | INCOMPLETE or BLOCKED | Hold the original issue or PR for human inspection with its report. |

Each tick requests at most one [repository change](../src/github.rs).
Repository errors propagate to the caller. [Scheduler tests](../tests/scheduler.rs)
exercise priority and delays with synthetic snapshots and virtual time.

## Current review and revision cycle

In the [simulation](../src/simulation.rs), implementing issue 1 opens PR 2
at round zero. A blocking review increments the round. Pushing a revision
returns the PR to review. The following sequence spans several ticks.

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant G as Mock GitHub
    participant R as Reviewer
    participant I as Implementer
    S->>R: Review green PR 2
    R-->>S: Revise with blocker
    S->>G: Request revision
    S->>I: Revise PR 2
    I-->>S: Implemented with passing checks
    S->>G: Push revision and await review
    S->>R: Review updated PR
    R-->>S: Quota exhausted
    S->>S: Wait 300 virtual seconds
    S->>G: Read fresh snapshot
    G-->>S: PR 2 still eligible
    S->>R: Review PR 2
    R-->>S: Approve
    S->>G: Record approval
    S->>G: Merge on next eligible tick
```

A revision request at the round limit (four by default) goes to human
review. An incomplete or blocked implementation produces a hold with its
report on the original resource. Only a valid IMPLEMENTED report can
request a PR or revision push.

After the mock merge closes issue 1, the simulation checks a scripted
planner proposal. `Snapshot::can_complete` requires a completion request
and a complete snapshot with no open issues or PRs. A positive result
grants no write authority.

## Recorded ticks

Library callers can use `Policy::tick_recorded` with a [run journal](../src/event.rs).
The offline simulation uses `tick` and creates no journal. The journal
correlates attempts, quota waits and writes in append order. Typed fields
restrict what can be stored. Prompts, credentials and raw provider errors
stay out of events and diagnostics.

If the journal cannot record dispatch, the scheduler stops before writing.
If a write may have succeeded, the default adapter classifies the outcome
as unknown. Unresolved operations block subsequent recorded ticks until
the caller reconciles them against GitHub. Losing the result during append
degrades the journal and stops further dispatch. A missing result never
authorizes replay. See [failure tests](../tests/event_journal.rs) and
[EVENT-LIVE-001](../specifications/contracts/EVENT-LIVE-001.yaml).

## Proposed live operation

The [roadmap](../ROADMAP.md) tracks sandbox delivery and deployment.
These proposals describe the intended adapters. The current CLI has no
live polling mode. The proposed paths below are design sketches.

* **Development vs. Execution:** Build and test the orchestrator repository inside an interactive IDE (e.g., Antigravity), then deploy the compiled release binary standalone via `launchd` (macOS) or `systemd` (Linux) so it survives IDE restarts.
* **Deterministic Verification:** Linting, building, and unit tests run in GitHub Actions CI. Neither agent is trusted solely on self-reported test success.
* **Subprocess-First GitHub/Git Integration:** Shell out cleanly to `gh` and `git` via `tokio::process::Command` with isolated configuration. The scheduler supplies a short-lived installation token only to the GitHub or Git operation that needs it. Keep App keys and tokens out of harnesses.

### Proposed GitHub labels

Live entities will use mutually exclusive `state:*` labels mapped to Rust `enum`s in `src/state.rs`:

| Entity | Label | Meaning |
| :--- | :--- | :--- |
| **Issue** | `state:ready` | Eligible for the scheduler to claim. |
| **Issue** | `state:in-progress` | Claimed, possibly before a branch or PR exists. |
| **PR** | `state:awaiting-review` | Head commit pushed; waiting for CI green and Reviewer pass. |
| **PR** | `state:needs-revision` | Reviewer requested changes (`BLOCKER` items present). |
| **PR** | `state:approved` | Approval recorded. Verify the current head before merging. |
| **PR / Issue** | `state:needs-human` | Escalated (exceeded `MAX_ROUNDS`, unrecoverable error, or ambiguous spec). |

### Reconcile interrupted claims before selecting work

The live scheduler acquires an exclusive local repository lock and exits
on contention. On startup and before selecting new work, it checks each
`state:in-progress` issue against GitHub. Verify label transitions and linked
PR records against the pinned automation identities, then compare the
deterministic issue branch with the linked PR.

| Verified evidence | Recovery under [CLAIM-LIVE-001](../specifications/contracts/CLAIM-LIVE-001.yaml) |
| --- | --- |
| Claim only, no branch or PR | Resume the same issue once without claiming it again. |
| Matching branch, no PR | Continue from that branch and check for a linked PR before opening one. |
| Matching open PR | Reuse the PR and its stored revision round, even if the creation response was lost. |
| Ambiguous ownership or conflicting links | Stop and request human intervention before starting any more work. |

Refresh the issue before mutation. If a write outcome is uncertain, reread
GitHub before retrying. Escalate if the evidence still cannot establish
what happened. A local journal entry alone cannot authorize another write.

### Live execution priority

Rank a complete, consistent snapshot in the order below, breaking ties by
lowest eligible number. In a [read-only dry run](../specifications/requirements/REQ-SNAPSHOT-001.md),
if any `state:approved` PR lacks valid independent approval on its current
head, reject the entire snapshot before ranking. Report the error without
changing labels or selecting work, even if another issue is ready.

In live mode, check for stale approvals before ranking and again before
merge. If the head changed after approval, stop the merge and reread the
PR. If it still carries `state:approved` with approval only for the old
SHA, replace that label with `state:awaiting-review`. Fetch a fresh snapshot
before ranking work again. The new head becomes eligible for review once
its required checks pass.

[REVIEW-LIVE-001](../specifications/contracts/REVIEW-LIVE-001.yaml) requires
the scheduler to reread the head and verify all required checks pass on
that commit immediately before **each** approval and merge. Bind both
requests to the reviewed SHA and enforce branch protection. If the head
changes, withhold the action and return the new head for fresh review.
Passing CI on the new commit cannot carry an old approval forward.

1. **Merge** a `state:approved` PR only if the pinned reviewer differs from
   the author, their latest non-dismissed review approves the exact head,
   and no blockers remain. Squash merge, reconcile linked issue closure,
   then ask the planner to propose work, check completion, wait or seek input.
2. **Review** a `state:awaiting-review` PR with passing required checks.
   The independent reviewer reads the diff, CI logs, issue spec and `AGENTS.md`.
   Validate the verdict. For approval, require zero unresolved blockers and
   record the bound approval before setting `state:approved`. For blockers,
   post the review and persist one revision round per reviewed head, setting
   `state:needs-revision`. At the round limit, set `state:needs-human` instead.
3. **Revise** a `state:needs-revision` PR in its worktree using the unresolved
   comments. Push verified fixes and return it to `state:awaiting-review`.
4. **Implement** a `state:ready` issue. Replace the label with `state:in-progress`
   before launching the implementer in an isolated worktree. Push the branch
   and open a PR with `Closes #N` and `state:awaiting-review`.
5. **Idle** for the configured poll interval (60 seconds by default).

Validate every role report before acting. For both implementation and
revision, only IMPLEMENTED permits publication after independent worktree
and permission checks. Hold INCOMPLETE or BLOCKED work on the original
issue or PR with its report for human inspection.

### Proposed harness inputs and outputs

#### Implementer

* **Inputs:** Isolated `git worktree` path, prompt Markdown (`prompts/implement.md` or `prompts/revise.md`), issue body or unresolved PR review comments, and `AGENTS.md`.
* **Execution:** Write access restricted to the assigned worktree.
* **Outputs:** `Result<ImplementerOutput, HarnessError>` for implementation and revision. Keep worktree changes separate from the report. Treat verification commands as evidence only and never execute their text.

#### Planner and reviewer
* **Inputs:** Read-only repo access, `gh pr diff` + CI logs (for review) or Milestone description + repo state (for planning), prompt Markdown (`prompts/review.md` or `prompts/plan.md`), and `AGENTS.md`.
* **Outputs:** `Result<ReviewOutput, HarnessError>` or `Result<PlannerOutput, HarnessError>`.
  * Harnesses with native schema enforcement (e.g., `codex exec --output-schema schemas/review.schema.json`) pass the generated schema file directly.
  * Adapters must extract exactly one JSON object and use `Contract::parse` even when the harness supports native schemas. Treat failures as `InvalidOutput`.

### Candidate dependencies

| Purpose | Crate | Role |
| :--- | :--- | :--- |
| **Async Runtime & Subprocesses** | `tokio` (`process`, `time`, `rt-multi-thread`, `macros`) | Async execution of `gh`, `git`, `agy`, and `codex`, plus `tokio::time::sleep` for quota backoff. |
| **Config & Serialization** | `serde`, `serde_json`, `toml` | Typed `config.toml` parsing and strict deserialization of reviewer/planner JSON outputs. |
| **Schema Generation** | `schemars` | Generates all three role contracts via `--emit-schemas`. |
| **Errors & Diagnostics** | `thiserror`, `anyhow`, `tracing`, `tracing-subscriber` | Structured logging and explicit `HarnessError::QuotaExhausted` separation. |
| **CLI Interface** | `clap` (`derive`) | Offline modes include `--emit-schemas`, `--simulate`, `--print-prompt` and `--validate-output`. Live `--dry-run` is planned for M2. |

### Proposed repository layout

```text
agent-orchestrator/
├── Cargo.toml
├── config.toml                  # Repo, milestone, role bindings, limits, backoff
├── AGENTS.md                    # Shared repo invariants
├── prompts/
│   ├── implement.md             # Portable task instructions for Implementer
│   ├── revise.md                # Portable PR revision instructions
│   ├── review.md                # Rubric (BLOCKER vs NIT) for Reviewer
│   └── plan.md                  # Milestone auditing & stop criteria for Planner
├── schemas/                     # Generated via `cargo run -- --emit-schemas`
│   ├── implementer.schema.json
│   ├── review.schema.json
│   └── planner.schema.json
├── src/
│   ├── main.rs                  # clap CLI entrypoint, --emit-schemas, poll loop
│   ├── config.rs                # serde/toml config structs
│   ├── state.rs                 # GitHub label state machine & enums
│   ├── github.rs                # gh CLI wrapper (issues, PRs, labels, merge)
│   ├── git.rs                   # Isolated git worktree management
│   ├── schemas.rs               # Rust contracts for all three roles
│   └── harness/
│       ├── mod.rs               # Implementer / Reviewer traits & HarnessError
│       ├── codex.rs             # codex exec --output-schema adapter
│       ├── agy.rs               # Antigravity CLI (agy) adapter
│       └── generic_cli.rs       # Fallback adapter for Claude Code / Ollama / custom CLIs
└── deploy/
    ├── com.user.agent-orchestrator.plist  # macOS launchd service
    └── agent-orchestrator.service         # Linux systemd unit
```
