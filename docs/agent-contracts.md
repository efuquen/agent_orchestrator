# Agent response contracts

An agent reports what it found. The scheduler decides which action to request.
A report cannot grant GitHub permissions, certify CI or authorize a merge.
For example, a reviewer can approve a change with suggestions. The scheduler
can distinguish those suggestions from required fixes without interpreting prose.

| Role | Question | Generated schema |
| --- | --- | --- |
| Planner | What should happen next in this milestone? | [planner.schema.json](../schemas/planner.schema.json) |
| Implementer | What changed, what ran and what is unfinished? | [implementer.schema.json](../schemas/implementer.schema.json) |
| Reviewer | Can this revision proceed? | [review.schema.json](../schemas/review.schema.json) |

See [Executing an agent task](DESIGN.md#executing-an-agent-task) for how the scheduler uses a report.

## Try the contracts offline

From the repository root, run the following commands. The first previews the
reviewer instructions and schema. The second checks a planner proposal.

```sh
cargo run --locked -- --print-prompt reviewer
echo '{"schema_version":"1","milestone_complete":true,"new_issues":[]}' |
  cargo run --locked -- --validate-output planner
```

Replace `planner` with `reviewer` or `implementer` to check a different role.
Supply one JSON object on stdin without Markdown fences. A valid report exits
with code zero. A failure prints a diagnostic to stderr and exits nonzero.
This checks the report locally without calling a provider, reading a profile,
running reported commands or contacting GitHub.

## Planner

A planner can propose work, wait for existing work, ask for a decision, or
request a completion check. Exactly one intent is allowed. A missing or null
`human_question` means no question.

| milestone_complete | new_issues | human_question | Intent |
| --- | --- | --- | --- |
| false | Nonempty | None | Propose issues |
| false | Empty | None | Wait |
| false | Empty | Nonblank text | Ask a maintainer and pause planning |
| true | Empty | None | Check milestone completion |

Each issue needs a nonblank title, body and at least one nonblank acceptance
criterion. Here is a proposal for one independently testable change.

```json
{
  "schema_version": "1",
  "milestone_complete": false,
  "new_issues": [{
    "title": "Read every issue page",
    "body": "Follow pagination when listing milestone issues.",
    "acceptance_criteria": ["A two-page fixture returns issues from both pages."]
  }]
}
```

When requirements are ambiguous, surface the question instead of guessing.

```json
{
  "schema_version": "1",
  "milestone_complete": false,
  "new_issues": [],
  "human_question": "Should archived issues count toward completion?"
}
```

**Invalid planner report** — completion conflicts with a pending decision.

```json
{"schema_version":"1","milestone_complete":true,"new_issues":[],"human_question":"Include archived issues?"}
```

[PlannerOutput::decision](../src/schemas.rs) classifies intent. The offline
simulation checks for open synthetic issues and PRs before reporting completion.
M2 must check fresh GitHub state, suppress duplicates, apply the ready-issue cap
and enforce permissions before creating issues or closing a milestone.

## Implementer

The same report accompanies the initial worktree and each revision. Include
a nonblank summary, checks, remaining risks, blockers and a human-input flag.
All arrays are required. Each entry must convey nonblank text.

| status | verification | blockers | requires_human_input | Scheduler request |
| --- | --- | --- | --- | --- |
| IMPLEMENTED | At least one check, all PASS | Empty | false | Open a PR or push a revision with the report |
| INCOMPLETE | May include FAIL or NOT_RUN | Empty | false | Hold work for inspection |
| BLOCKED | May be empty | At least one reason | true | Hold work for a human decision |

Use INCOMPLETE when verification is missing or failed. Use BLOCKED when a
maintainer must answer a question. Both preserve the report on the issue or
PR handoff. Neither triggers an automatic push. Checks use PASS, FAIL or
NOT_RUN. Treat `command` as untrusted text and never execute it.

```json
{
  "schema_version": "1",
  "status": "IMPLEMENTED",
  "summary": "Followed pagination and added a two-page fixture.",
  "verification": [{"command":"cargo test pagination","result":"PASS"}],
  "remaining_risks": ["Only synthetic responses were tested."],
  "blockers": [],
  "requires_human_input": false
}
```

```json
{
  "schema_version": "1",
  "status": "BLOCKED",
  "summary": "The archive filter depends on a product decision.",
  "verification": [],
  "remaining_risks": [],
  "blockers": ["Should the filter include archived issues?"],
  "requires_human_input": true
}
```

**Invalid implementer report** — a failed check contradicts IMPLEMENTED.

```json
{"schema_version":"1","status":"IMPLEMENTED","summary":"Updated pagination.","verification":[{"command":"cargo test","result":"FAIL"}],"remaining_risks":[],"blockers":[],"requires_human_input":false}
```

## Reviewer

Give an overall rationale in `summary`. APPROVE requires zero blockers.
REVISE requires at least one. Each blocker identifies a file, one-based line
and required correction. A nit can be general, file-level or line-specific.
A line always needs a file. Optional nit locations may be omitted or null.
Line numbers must fit a positive 32-bit unsigned integer. A live adapter must
check the location against the actual reviewed diff.

```json
{
  "schema_version": "1",
  "verdict": "REVISE",
  "summary": "Pagination stops after page one.",
  "blockers": [{"file":"src/github.rs","line":42,"comment":"Follow the next-page link."}],
  "nits": [{"comment":"Consider documenting the page limit."}]
}
```

```json
{
  "schema_version": "1",
  "verdict": "APPROVE",
  "summary": "Both pages are returned and tested.",
  "blockers": [],
  "nits": [{"file":"src/github.rs","line":42,"comment":"Rename p to page."}]
}
```

**Invalid reviewer report** — approval cannot carry a blocker.

```json
{"schema_version":"1","verdict":"APPROVE","summary":"Looks good.","blockers":[{"file":"src/github.rs","line":42,"comment":"Missing page two."}],"nits":[]}
```

Nits never trigger a revision. At the revision cap a valid REVISE goes to
human review. Only a later scheduler tick with green CI may request a merge.

## Validation and compatibility

1. [Rust types](../src/schemas.rs) define field names, types, enum values and
   descriptions. Generate all three files with `cargo run --locked -- --emit-schemas`.
   The prompt builder derives the same schemas in memory.
2. Adapters should pass raw JSON to `Contract::parse`. It rejects missing
   required fields, unknown fields, unsupported versions and contradictory
   combinations. JSON Schema alone does not check all cross-field rules.
3. The [scheduler](../src/state.rs) also validates typed worker and reviewer
   results. Invalid output gets one retry, then escalation. Valid unfinished
   work goes directly on hold. Live provider invocation and GitHub writes
   remain M2 work.

Version **"1"** is an exact string for all three reports. It is independent
of the plugin and PRD versions. The earlier unversioned previews are incompatible.
To migrate, regenerate prompts, supply the version and review summary, convert
each string nit to an object with `comment`, and return an Implementer report
in place of an empty success. Do not silently upgrade old responses.

Keep prose-only edits on the same version. Bump the wire version when accepted
fields, types, enum values or decision semantics change. Even optional additions
require coordination because older readers reject unknown fields. Update Rust
types, generated files, examples, tests and consuming adapters together.
