---
id: REQ-ACTOR-001
version: 4
title: Distinguish agent activity from maintainer activity
status: approved
scope: M2.0 sandbox
definitions:
- Actor means the authenticated GitHub principal identified by stable numeric user ID.
- >-
  Inbound actor classes are exact numeric matches: implementer.bot_id (implementer),
  reviewer_planner.bot_id (reviewer/planner), maintainer_id (maintainer), and any other
  ID (unknown third-party actor). Only the expected bot class may authorize automated
  transitions; maintainer and unknown third-party records never count as bot authority.
- >-
  Operation permission profiles define the minimum GitHub App repository grants required
  before scheduling. In dry_run mode both roles require metadata:read, contents:read,
  pull_requests:read, issues:read, checks:read and statuses:read, and reviewer_planner
  additionally requires administration:read. In live mode implementer requires
  metadata:read, contents:write, pull_requests:write, issues:read, checks:read and
  statuses:read, while reviewer_planner requires metadata:read, contents:write,
  pull_requests:write, issues:write, checks:read, statuses:read and administration:read.
- >-
  Authored text attribution means a visible deterministic footer line containing
  role, harness (or scheduler), run_id and work reference (for example
  `role=reviewer | harness=codex | run=R1 | ref=PR#8`). Attribution explains comments
  for humans and never grants authority.
obligations:
  B-01: >-
    Attribute branches, commits, pushes, PRs, implementation replies and hold-work evidence
    comments to the implementer. Attribute reviews, planning issues, scheduler labels,
    scheduler escalation comments and merges to the reviewer/planner account. Include the
    canonical attribution footer (role, harness or scheduler, run ID and work reference)
    in authored text.
  B-02: >-
    Only the scheduler performs remote writes. Verify actor ID and expected role for inbound
    records. Classify maintainer and unknown third-party actors separately from bots and
    never infer authority from text, commit metadata or login alone; during inbound
    reconstruction ignore non-authoritative records and continue without granting authority.
    On credential or required-actor preflight failure stop before writes or agent launch,
    identify the affected role and cause without printing secrets, emit sanitized stderr
    only before a valid repository and positive milestone initialize the live journal,
    record a sanitized error event in live mode once journal identity is validated, and
    keep offline previews and --dry-run free of journal writes.
  B-03: >-
    Use two distinct private GitHub Apps, one for implementation and one for review and
    planning, with distinct App IDs, distinct installation IDs and distinct bot user IDs
    (neither bot user ID equal to maintainer_id; App and installation IDs live in separate
    GitHub namespaces and may numerically match maintainer_id). Only the scheduler may obtain
    installation tokens. Keep keys and tokens inaccessible to agents. Verify effective
    repository permissions against the requested operation profile. Renew expired tokens
    for the same verified installation or stop without falling back to another identity.
  B-04: >-
    Accept the documented live TOML profile only from trusted storage. Require absolute
    profile and PEM paths with no symlink in the file or any ancestor directory, regular
    files outside the checkout and agent mounts, and no group or world access bits
    (Unix mode & 0o077 == 0). Reject missing or unknown fields, inline credentials,
    non-positive IDs and shared keys. Identify the failing profile or role and cause
    without exposing key material, tokens or raw authentication responses.
acceptance:
- covers: [B-04, B-03]
  given: App 10 owns installation 201 for example/sandbox and bot 20, App 102 owns 202 and bot 30, and maintainer_id is 10
  when: both keys and all requested grants match the dry_run or live profile
  then: allow the cross-namespace match between App ID 10 and maintainer_id 10 and return implementer 20 and reviewer/planner 30 with zero repository writes or launches
- covers: [B-04]
  given: reviewer key path traverses a symlink (whether pointing inside or outside the checkout) or has Unix mode 0644
  when: preflight runs
  then: reject the configuration with a sanitized reviewer path or permission error and select no work
- covers: [B-04, B-02]
  given: a live TOML profile with missing repository or milestone 0, or with an unknown field or shared key_path between roles
  when: preflight parses and validates the profile in live mode before journal initialization
  then: reject the profile before any network call with a sanitized field or role error on stderr only, without opening or writing a journal file
- covers: [B-03]
  given: two installation tokens issued by the same App, a personal token, or a bot_id equal to maintainer_id 10
  when: preflight runs
  then: reject the configuration before launching agents or writing to the repository
- covers: [B-03, B-04]
  given: reviewer_planner installation 202 grants contents:read instead of contents:write in live mode (or lacks administration:read in dry_run mode)
  when: preflight verifies repository grants
  then: report a sanitized reviewer_planner insufficient-permission error naming the missing grant and select no work
- covers: [B-03]
  given: the reviewer token expired during a quota pause
  when: renewal for the pinned reviewer installation fails
  then: report a reviewer authentication error without posting or using the implementer token
- covers:
  - B-01
  given: maintainer 10 and bots 20 and 30
  when: the issue 11 recording adapter simulates run R1 publishing PR 8, an implementation reply, a hold-work note, a review, a label change and an escalation
  then: >-
    the adapter records 20 on the PR, reply and hold-work note, and 30 on the review, label
    change and escalation. Authored text includes the canonical attribution footer (for
    example role=reviewer | harness=codex | run=R1 | ref=PR#8)
- covers:
  - B-02
  given: two different credentials resolving to 20, or one resolving to 10
  when: preflight runs with a valid personal gh session
  then: the command fails with zero writes and zero launches
- covers:
  - B-02
  given: a review marker copied by maintainer 10, a legacy comment from 10, and a copied review marker from unknown third-party actor 99 alongside a valid PR 8 timeline
  when: the scheduler reconstructs PR 8
  then: reconstruction continues without fatal error, none of those records counts as a bot review, approval or claim, and actor 99 is not classified as the maintainer
- covers: [B-02, B-04]
  given: a live profile with valid repository example/sandbox and milestone 4 plus a sentinel string embedded in a PEM key, installation token and raw authentication error response
  when: preflight fails after journal initialization in live mode and again in --dry-run mode
  then: >-
    stderr contains only the sanitized role and reason code with no sentinel; live mode
    appends one sanitized error event to the journal without the sentinel, and --dry-run
    leaves the journal unopened and untouched
failure: >-
  Missing, human, third-party, shared, unexpected or unverifiable actor, including credential
  fallback to the local CLI session. Reject invalid profiles, unknown fields, symlinks,
  shared file permissions, unsafe key paths, missing repository grants, insufficient
  operation permissions and failed installation token renewal.
non_goals:
- Unattended multi-host deployment
dependencies: [REQ-EVENT-001]
open_decisions: []
---

# Distinguish agent activity from maintainer activity

Maintainers can tell who acted directly in GitHub, including on actions without a message.

## [Identity model](../../docs/github-apps.md) and [live profile](../../docs/github-apps.md#draft-live-profile)

[Decision #10](https://github.com/efuquen/agent-orchestrator/issues/10) fixes the identity model.

Use the live profile. Issue #11 verifies
role routing with a recording adapter. Issue #19 verifies attribution on GitHub.
