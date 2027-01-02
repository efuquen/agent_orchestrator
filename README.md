# agent-orchestrator

A Rust scheduler for the GitHub milestone workflow in [PRD v1.3](docs/PRD.md).
The offline CLI lets you rehearse a milestone locally with synthetic data and inspect
exactly what each role would receive. No credentials or installed AI CLIs
are required.

See the [system design and diagrams](docs/DESIGN.md) for how the scheduler
works and the [roadmap](ROADMAP.md) for planned live operation. The
[traceability report](TRACEABILITY.md) links requirements to code and tests.

## Try it

```sh
cargo run --locked -- --simulate
cargo run --locked -- --print-prompt reviewer
```

The simulation runs the scheduler against in-memory GitHub and scripted
agents. Watch issue #1 become PR #2, receive a blocking review, get revised,
pause for 300 virtual seconds, then resume, merge and finish planning.
The responses are scripted. Prompt content affects the reported prompt sizes
and does not change the scripted verdicts.

## Check an agent response

Our [agent contract guide](docs/agent-contracts.md) explains each role, valid and
invalid responses, and migration from the earlier unversioned format.
Validate a single JSON object on stdin without a profile or API access.

```sh
echo '{"schema_version":"1","milestone_complete":false,"new_issues":[]}' |
  cargo run --locked -- --validate-output planner
```

This example means wait for work already in progress. Use `implementer` or
`reviewer` to check the other roles. A nonzero exit indicates invalid input.

## Use dev-plugin

The [development profile](dev.toml) expects [dev-plugin](https://github.com/efuquen/dev-plugin)
0.2.0 at `../dev-plugin`. Use the [tested revision](CONTRIBUTING.md#local-setup).

```sh
cargo run --locked -- --config dev.toml --simulate
cargo run --locked -- --config dev.toml --print-prompt planner
cargo run --locked -- --config dev.toml --print-prompt implementer
cargo run --locked -- --config dev.toml --print-prompt reviewer
```

The path is relative to the TOML file. Run from the target repository root
to include its optional `AGENTS.md`. Use trusted files only. Previews print
their contents to stdout. Skill references are not followed. Harness names
are display labels and no plugin code runs.

Omit `--config` for built-in roles. Setting `enabled = false` preserves role
bindings and skips all plugin reads. A missing enabled skill or unexpected
manifest version fails the whole profile before any prompt is printed.
See [CONTRIBUTING.md](CONTRIBUTING.md) for workflow and version details.

## Local development

Use stable Rust with rustfmt and Clippy. Run from the repository root.

```sh
cargo run --locked -- --emit-schemas
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
cargo build --locked --release
```

Edit [the Rust contracts](src/schemas.rs) and regenerate all three files in
`schemas/` together. Tests detect stale schemas. The scheduler also checks
that REVISE has blockers and APPROVE has none.
