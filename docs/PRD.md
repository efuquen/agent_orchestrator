# PRD: agent-orchestrator

**Version:** 1.3\
**Status:** Draft
**Date:** December 30, 2026

---

## Product goals

### Problem Statement
Running autonomous coding loops across rolling AI subscription quotas (e.g., Antigravity Neon, Codex Astra) is brittle when relying on stateless CI runners or UI-heavy desktop orchestrators. Existing tools either lack unattended auto-merge authority, fail to distinguish between code failures and rolling quota exhaustion, or lock workflows to a single AI provider.

### Solution
Build a lightweight, headless, **single-binary Rust orchestrator daemon** (`agent-orchestrator`) powered by `tokio` and `schemars` that uses **GitHub Issues, Pull Requests, and Labels as the single source of truth (state machine)**. The daemon coordinates two decoupled, swappable AI roles—a **Planner/Reviewer** (e.g., Codex Astra) and an **Implementer** (e.g., Antigravity Neon)—to autonomously execute an entire GitHub Milestone, handle multi-turn PR review feedback, merge approved PRs, and gracefully sleep/resume across quota reset windows.

### Core Objectives
* **Single-Binary Deployment:** Ship one static binary to a headless Linux box or Mac mini with zero `venv`/runtime drift across `launchd`/`systemd` units.
* **Single-Source-of-Truth Schemas:** Generate `review.schema.json`, `planner.schema.json` and `implementer.schema.json` directly from Rust structs via `schemars` so internal state types, prompts, and CLI `--output-schema` contracts cannot drift.
* **Crash- & Quota-Resilient State:** Zero hidden local state required to survive daemon restarts, machine reboots, or multi-hour quota pauses.
* **Harness Agnosticism:** Swap AI CLIs (Codex, Antigravity `agy`, Claude Code, or local models) via `config.toml` without rewriting prompts, skills, or state-machine logic.
* **Strict Separation of Duties:** Separate bot identities/tokens and isolated contexts so no agent self-approves its own code.
* **Safe Unattended Loops:** Hard guardrails against review ping-pong, backlog flooding, and runaway token burn.

## Scope and authority

The [system design](DESIGN.md) describes the offline implementation and the
proposed live boundaries. The [roadmap](../ROADMAP.md) owns delivery order and
maintainer trials. The [traceability report](../TRACEABILITY.md) connects
individual outcomes to contracts and code.

Operators may supply a trusted local Markdown workflow independently of the
AI harness. The first supported layout is [dev-plugin](https://github.com/efuquen/dev-plugin).
The orchestrator owns Git operations, labels, issue creation, reviews posted
to GitHub and merges. Agents supply proposed decisions or worktree edits.
A skill cannot grant permission. Live adapters in M2 must enforce isolation
outside the prompt and require explicit, repository-scoped authorization for
external writes, including unattended merges. GitHub remains authoritative
for execution. The roadmap records product intent only.

## Offline acceptance and response validation

* Choose one of `--simulate`, `--print-prompt planner|implementer|reviewer`,
  `--validate-output ROLE` or `--emit-schemas`. Only the first two accept `--config PATH`.
* Without a profile, use mock roles and no plugin. The [example](../dev.toml)
  assigns dev-spec and dev-track to planning, dev-implement and verification
  to implementation, and specification and verification to review. Both
  implementation and review include dev-doc-review. Keep dev-pr and
  dev-bootstrap for interactive use.
* Resolve an enabled plugin relative to the profile. Match plugin.json
  version exactly, load rules/AGENTS.md and read selected skills from
  `skills/<name>/SKILL.md`. Reject traversal, duplicate names per role,
  missing resources, unknown configuration fields and escaping symlinks
  before output. Disabled plugins contribute no context.
* Compose role limits, plugin rules, ordered skill bodies, optional working
  directory AGENTS.md, synthetic task, then the Rust-derived output schema
  for the selected role. Do not execute plugin code or follow links.
* Exercise the real scheduler with a synthetic issue, green CI, blocking
  review, revision, virtual quota pause, fresh snapshot, approval, merge and
  simulated planner completion. Preview commands perform local reads only.
  No live authorization, provider invocation or credential access is needed.

See the [draft requirement](../specifications/requirements/REQ-PREVIEW-001.md) and
[CLI contract](../specifications/contracts/PREVIEW-CLI-001.yaml).

## Agent response contracts

Read [Agent contracts](agent-contracts.md) for role decisions, example
payloads, invalid cases and compatibility. [Rust types](../src/schemas.rs) define
the format. Generate all three JSON Schemas with `cargo run --locked -- --emit-schemas`.
Prompts include the corresponding schema and field descriptions.

| Role | Response | Decision boundary |
| --- | --- | --- |
| Planner | `PlannerOutput` | Propose work, wait, ask a human or request completion. Reject competing intents. |
| Implementer | `ImplementerOutput` | Report status, summary, checks, remaining risks, blockers and need for human input. Permit publication requests only for IMPLEMENTED with at least one check and all passing. |
| Reviewer | `ReviewOutput` | Explain the verdict in a summary. Only required corrections block approval. Nits may include a file and line. |

All three require the string `schema_version` value `"1"`. Reject unversioned
or unknown revisions, unexpected fields and conflicting decisions. Changing
accepted fields or semantics requires a coordinated version bump. A valid
response does not prove test success, establish milestone completion or
authorize external actions.

Validate one report offline with `--validate-output ROLE` on stdin. Return
nonzero on failure without loading plugins. Only the Rust validator checks
all cross-field invariants. Live adapters remain M2 work and must verify
the current head, CI, open milestone work and available backlog capacity
before performing the corresponding action.

See [REQ-OUTPUT-001](../specifications/requirements/REQ-OUTPUT-001.md) and
[OUTPUT-JSON-001](../specifications/contracts/OUTPUT-JSON-001.yaml).

## Guardrails for unattended operation

1. **Review Ping-Pong Prevention:** Only non-empty `blockers` can trigger `Verdict::Revise`. Items in `nits` are posted for visibility/optional follow-up but never block merging.
2. **Hard Revision Cap:** `MAX_ROUNDS` (default: `4`) per PR. On exhaustion, swap label to `state:needs-human`.
3. **Backlog Flood Protection:** `MAX_OPEN_READY_ISSUES` (default: `2`). The Planner will not spawn new issues above this cap.
4. **Separate GitHub Identities:** Use [two private GitHub Apps](github-apps.md), one for implementation and one for review and planning. Reject shared Apps, personal credentials and user access tokens. Verify independent approval under sandbox branch protection.
5. **Quota Sleep Hygiene:** If a reset timestamp is parsed from stderr, sleep until that timestamp plus a small jitter buffer (e.g., `+60s`). If no timestamp is provided, use capped exponential backoff (e.g., `5m → 15m → 30m → 60m`) while leaving all GitHub labels untouched.
6. **Optional Provider Fallback:** `config.toml` may define ordered fallback lists per role (e.g., `reviewers = ["codex", "claude"]`) or strictly wait for the primary provider to reset.

## Acceptance by milestone

* **M1 — Cargo Scaffold & Mocked Loop:** `Cargo.toml`, `src/schemas.rs` (`--emit-schemas`), `src/state.rs`, and unit tests passing with mocked `gh` and harness adapters (covering `merge → review → revise → implement` and `HarnessError::QuotaExhausted` sleeps).
* **M1.5 — Offline workflow previews:** Run all three prompt previews and a deterministic simulation with and without dev-plugin. Verify role isolation, fail-closed configuration and virtual quota recovery through CLI tests.
* **M1.6 — Agent contracts:** Export all three versioned schemas, match the role previews, validate the documented examples offline, and test holds, contradictions and retries without provider or GitHub calls.
* **M2 — Real Adapters:** Working Codex and agy adapters with distinct GitHub bot tokens tested against a sandbox repository.
* **M3 — Unattended Milestone Run:** Compile release binary, deploy via `launchd`/`systemd`, and complete a multi-issue Milestone end-to-end with at least one simulated or real quota pause and automatic resume.
