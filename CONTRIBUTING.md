# Developing agent-orchestrator

## Local setup

Use stable Rust with rustfmt and Clippy. From the repository root, run
`cargo build --locked` to build the CLI with the committed dependency versions.

For offline previews with the development profile, keep a trusted
[dev-plugin checkout](https://github.com/efuquen/dev-plugin) beside this
repository. We tested revision `86762e945bc88b522d7103a3bda15b2eaa5fc8f7`.
The [development profile](dev.toml) checks manifest version 0.2.0.
A version string alone cannot verify the contents of a checkout.

## Work on a change

Read the plugin's `rules/AGENTS.md` and the relevant `skills/dev-*/SKILL.md`
alongside this project's [AGENTS.md](AGENTS.md). For interactive work, follow
the plugin's own registration instructions or read these files directly.
The preview CLI only assembles prompts.

1. Use **dev-track** and **dev-spec** to define a small outcome, its failure
   cases and the first action a maintainer can try. Update [the roadmap](ROADMAP.md)
   and affected draft specifications.
2. Use **dev-implement** to reproduce a failure through the CLI before changing
   behavior. Keep fixtures independent of sibling checkouts.
3. Use **dev-verify** and **dev-doc-review** to check behavior, coverage, docs
   and examples. Record actual evidence separately from maintainer trials.
4. Use **dev-pr** for authorized publication from an interactive checkout.
   Preview roles have no publishing authority.

## Specification layout

Write observable outcomes and acceptance examples in
[`specifications/requirements/REQ-<DOMAIN>-<NNN>.md`](specifications/requirements/).
Define preconditions, postconditions, invariants and errors in
[`specifications/contracts/<DOMAIN>-<TOPIC>-<NNN>.yaml`](specifications/contracts/).
Match each filename to its record ID and trace obligations by ID.
For example, [REQ-OUTPUT-001](specifications/requirements/REQ-OUTPUT-001.md)
maps to [OUTPUT-JSON-001](specifications/contracts/OUTPUT-JSON-001.yaml).

After changing records or source annotations, regenerate the
[traceability report](TRACEABILITY.md) with the dev-spec validator from
dev-plugin 0.2.0. From the repository root, set `DEV_SPEC` to that skill
directory. This tooling is independent of the preview profile version.

```sh
node "$DEV_SPEC/scripts/dist/cli.cjs" --root . --report > TRACEABILITY.md
node "$DEV_SPEC/scripts/dist/cli.cjs" --root . --check-report < TRACEABILITY.md
```

## Checks

```sh
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
RUSTDOCFLAGS="-D warnings" cargo doc --locked --no-deps
cargo build --locked --release
git diff --check
```

When schemas change, run `cargo run --locked -- --emit-schemas` twice and
compare outputs. For branch coverage use nightly Rust with llvm-tools and
`cargo +nightly llvm-cov --locked --branch --summary-only`. Check changed
lines and branches against the plugin's verification matrix. Report gaps.
Before handoff, run the [offline examples](README.md) against a real plugin
checkout when available and identify which dependencies were simulated.

## Definition of done

- [ ] Requirements, contracts, CLI behavior, tests and examples agree.
- [ ] For behavior changes, record the failing test and its passing result after the fix.
- [ ] Record check results, changed-code coverage and any gaps or exceptions.
- [ ] Confirm generated schemas are current and reproducible.
- [ ] Review the diff for unintended dependency, permission or architecture changes.
