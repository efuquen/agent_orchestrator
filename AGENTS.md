# agent-orchestrator

This Rust project coordinates GitHub milestones. See [product goals](docs/PRD.md),
[system boundaries](docs/DESIGN.md), [ROADMAP.md](ROADMAP.md) for the current milestone and
[CONTRIBUTING.md](CONTRIBUTING.md#checks) for the dev-plugin verification steps.

- Store user outcomes in `specifications/requirements/` and behavioral
  contracts in `specifications/contracts/`. Keep generated JSON in `schemas/`.
- Keep preview commands offline and deterministic. Use synthetic fixtures.
- Keep GitHub state transitions in the scheduler and credentials out of prompts.
- Change output types in src/schemas.rs and regenerate all three schema files.
- Keep role guidance portable across harnesses. Validate prompt changes with
  `cargo test --locked --test preview` and run `cargo test --locked` before handoff.
