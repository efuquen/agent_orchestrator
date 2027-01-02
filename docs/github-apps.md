# Sandbox GitHub Apps

[Decision #10](https://github.com/efuquen/agent-orchestrator/issues/10)
assigns GitHub identities by duty. Changing AI providers preserves the
identity. The scheduler authenticates as an installation for each operation.
The live adapter is planned in #11 and #12. Offline previews need no setup.

See [ADR 0001](adr/0001-github-app-identities.md) for the rationale and
[planned live operation](DESIGN.md#proposed-live-operation) for the trust boundary.

## Register and install

1. Create a disposable repository under the account that will own both Apps.
   For a personal sandbox, open [New GitHub App](https://github.com/settings/apps/new).
   For an organization sandbox, register both in that organization's developer settings.
2. Register two uniquely named Apps, for example `efuquen-ao-implementer`
   and `efuquen-ao-reviewer`. Use the project URL as the homepage.
   Select **Only on this account**, disable webhook **Active** for polling
   and leave user authorization, device flow and callback URLs unset.
3. Start with the read permissions below. In each App's **Install App** tab,
   select **Only select repositories** and choose just the sandbox.
4. Under each App's **General** settings, record its App ID and generate
   a separate private key. Move each PEM out of Downloads to protected
   scheduler storage outside the checkout. Restrict access to the scheduler
   and exclude that location from agent sandboxes. Never paste keys or
   tokens into chat, issues, prompts or TOML.
5. Record the repository, role, App slug, App ID and installation ID
   (the number in the installation configuration URL). The adapter must
   verify the associated bot user ID separately. These IDs are different.
   No OAuth client secret or personal token is needed.

## Proposed repository permissions

| Permission | First dry run, both | Implementer live | Reviewer/planner live |
| --- | --- | --- | --- |
| Metadata | Read | Read | Read |
| Contents | Read | Read and write | Read and write |
| Pull requests | Read | Read and write | Read and write |
| Issues | Read | Read | Read and write |
| Checks and Commit statuses | Read | Read | Read |

For #12 grant Administration read to the reviewer/planner for classic
branch protection discovery. Use Actions read only for CI logs. Leave other permissions unset.
Approve expanded permissions on the installations only for the write trial.
The reviewer needs Contents write for merges. Limit each token to its task.
Do not grant bypass rights. Protect the base branch with independent approval
and required checks, and enable squash merges before testing publication.

## Verify before trusting automation

Compare the planned dry run with the sandbox. Swap the keys or repeat
one App and expect rejection even with a personal CLI session available.
For the write trial verify the PR, comment and push actors, plus Git author
and committer attribution separately. Verify the other bot's review counts
under branch protection and inspect label and merge events. Record observed
actors and the tested revision in #19. A copied marker from a human must
never authorize a transition.

See GitHub's [registration guide](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app),
[installation authentication](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation)
and [merge permissions](https://docs.github.com/en/rest/pulls/pulls#merge-a-pull-request).

## Draft live profile

The planned command is `cargo run --locked -- --config /trusted/sandbox.toml --dry-run`.
This synthetic example defines the required live fields. Use separate
scheduler-owned files outside the checkout. Offline profiles stay unchanged.

```toml
repository = "example/sandbox"
milestone = 4
maintainer_id = 10

[implementer]
app_id = 101
installation_id = 201
bot_id = 20
key_path = "/trusted/implementer.pem"

[reviewer_planner]
app_id = 102
installation_id = 202
bot_id = 30
key_path = "/trusted/reviewer.pem"
```

Use the milestone number in the repository URL. Pin the numeric bot user
ID separately for each App. The scheduler verifies the App with its key,
uses the returned slug to resolve the bot and compares the numeric ID.
The installation must belong to that App and grant the named repository.
A personal CLI login cannot supply missing credentials.

For the first trial use a base branch with classic protection, at least
one required check and no additional rulesets. An unreadable policy stops
selection. A known required check awaiting a result blocks that PR only.
For a single ready issue the proposed stdout is one JSON line.

```json
{"repository":"example/sandbox","milestone":4,"actors":{"implementer":20,"reviewer_planner":30},"action":"implement","target":1,"reason":"ready"}
```

See [identity preflight](../specifications/contracts/ACTOR-LIVE-001.yaml)
and [dry-run decisions](../specifications/contracts/SNAPSHOT-LIVE-001.yaml)
for the draft behavior and failure cases.
