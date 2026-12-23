# The GitHub Action

The official GitHub Action, in `action/` of the Kronik repository, drives a
remote Kronik daemon from CI with `kronik`'s own commands:

- on a pull request it proposes the pull request's components, waits for the
  proposal, creates a check run whose conclusion follows the policy and
  comments the proposal's summary on the pull request;
- after the merge, a `verify` job proposes main's components the same way and
  puts the summary in its job summary; a `promote` job, in a protected GitHub
  environment, then asks Kronik to promote that proposal.

The human approval is GitHub's: a required reviewer of the
`kronik-production` environment approves the `promote` job after reading the
`verify` job's summary. Before the action approves a proposal whose policy
outcome is `require_approval`, it checks with GitHub that a reviewer approved
this run for that environment, and records the reviewers in the Kronik
approval. Without such an approval it approves and promotes nothing.

> [The M10 exercise](https://github.com/G-man3207/Kronik/issues/2004) ran
> the Action on two heads of a real pull request. A person approved the
> second proposal through Kronik Cloud. That did not change the neutral
> check, merge the pull request or deploy the change.

## Choosing a promotion workflow

Use the [reference workflow on `main`](https://github.com/G-man3207/Kronik/blob/main/docs/examples/kronik-ci.yml).
It pins the Action and CLI to `v0.7.0`. Use a matching daemon. If you
copied an earlier workflow, update the **Action commit** in every `uses:`
as well as the [download URL and version](#what-it-does).

**[v0.7.0](https://github.com/G-man3207/Kronik/releases/tag/v0.7.0) is the
first release that binds approval to the reviewed diff.** Review the
proposal ID, full `b3:` diff hash and summary in `verify` before approving
the environment. The reference workflow passes both outputs from the same
run. If upgrading an existing workflow, make the same changes:

1. In `verify.outputs`, set `proposal-id: ${{ steps.propose.outputs.proposal-id }}`
   and `diff-hash: ${{ steps.propose.outputs.diff-hash }}` (the step has
   `id: propose`).
2. In the `promote` step's `with`, set `proposal: ${{ needs.verify.outputs.proposal-id }}`
   and `diff-hash: ${{ needs.verify.outputs.diff-hash }}`. A missing or
   shortened hash with a nonempty proposal fails with `BAD_REQUEST`.

Never fetch a fresh hash in `promote`. If the diff changed while the job
waited, `APPROVAL_DIFF_MISMATCH` means **run verification again and review
the new diff**. Promotion itself still catches up with traffic and checks
policy again; the final diff can differ from the one approved.

The [copy in the `v0.7.0` tag](https://github.com/G-man3207/Kronik/blob/v0.7.0/docs/examples/kronik-ci.yml)
still pins the **v0.6.5 Action**. It approves by proposal ID alone, does
not check the deployment receipt and can skip promotion for a newer run
that failed, was cancelled or was not for the current head.

For a source build, use
[`docs/examples/kronik-ci-source.yml`](https://github.com/G-man3207/Kronik/blob/main/docs/examples/kronik-ci-source.yml)
**instead of** the release workflow for pushes to `main`. It shows both
outputs above. Follow the [runner setup](https://github.com/G-man3207/Kronik/blob/main/examples/github-flow/README.md#bind-approval-to-the-reviewed-diff-source-builds):
build the CLI and daemon from the pinned Action commit, put `kronik` on
`PATH` on isolated runners and omit `KRONIK_BASE_URL`.

## What it does

When `base-url` is set, this checkout's Action requires the exact `version` and
downloads `kronik-<arch>-unknown-linux-musl.tar.gz` with its standard
`.tar.gz.sigstore.json` bundle. Before reading any member it verifies the archive
with source-hash-pinned official GitHub CLI 2.103.3 and maintained Sigstore roots:
the exact release workflow/tag, source ref, Actions issuer, hosted runner and
numeric repository **1432583300** from the **verified certificate**.
The verifier has private HOME/config/cache, no GitHub credentials, and no runtime
trust-policy or unsigned override. It is temporary, not installed globally.
The ELF must match the host architecture, with nonempty original
`LICENSE`, `NOTICE` and `THIRD_PARTY_LICENSES.txt` alongside the binary.
It refuses missing notices, duplicates, links and non-flat archive paths,
then retains the notices in the installed binary directory's
`kronik-licenses/`. The executable is written and synced to a private temporary
file in its destination directory, then atomically renamed; a failed write
does not truncate an existing executable. No archive ownership or paths are
extracted.
It puts `kronik` on `PATH` for later steps and prints `kronik --version`.
To use a trusted `kronik` already on `PATH`, omit both `base-url` and
`version`. The Action on `main` rejects `version` without `base-url`
before running `kronik`. The v0.7.0 Action ignores `version` in that case,
so the reference workflow on `main` checks `KRONIK_BASE_URL` before each
install. If you copied an older workflow, include that check in every job
that installs the release. The Action needs
a Linux runner with `python3` 3.9 or newer.

**Match the Action pin, download URL and version.** Read `KRONIK_VERSION`
in the [reference workflow](#the-reference-workflow). For `0.7.0`, pin
`G-man3207/Kronik/action@db6366ffe3e1721af4d23bf0a040dbc8c4af76ce`
(the commit tagged [`v0.7.0`](https://github.com/G-man3207/Kronik/releases/tag/v0.7.0)).
Set the repository variable `KRONIK_BASE_URL` to
`https://github.com/G-man3207/Kronik/releases/download/v0.7.0` or a mirror
of the archive and its Sigstore bundle.
An unsigned historical release such as `v0.3.0` is not a substitute.

`base-url` remains `https://` or `file://`, or `http://` to a loopback IP.
Version selects the exact authenticated tag, not a new trust root. Fresh
verification needs HTTPS access to the official pinned verifier and maintained
TUF endpoints even with a local artifact mirror; no account is needed. See
[ADR 0100](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0100-signed-reproducible-releases.md) for the trust/bootstrap
boundary. Ordinary checksum sidecars remain human assets, not authentication.

Then, by `command`:

| Command | What it runs |
| --- | --- |
| `install` | Nothing more. |
| `propose` | `kronik propose <components> --async`, `kronik proposal wait`, `kronik diff show --summary`; then a check run named `Kronik proposal` on the commit and, on a pull request, one comment (created, then updated by later runs). |
| `promote` | `kronik proposal wait` for `proposal`, checking `diff-hash` from v0.7.0, then `kronik diff show --summary`. If approval is needed, checks the GitHub review and runs `kronik approve` before `kronik promote`. Refuses pull request events. |

Every `kronik` call is bounded by the input `timeout` plus a margin (the
smaller of `timeout` and one minute), so a stalled connection ends with
`TIMEOUT` instead of holding the job until GitHub's six-hour limit. It fails
the step, unless it is the summary of a proposal that is already decided
(see below). The default `timeout`, `45m`, is longer than a 30-minute
replay; raise it, and the jobs' `timeout-minutes`, for longer ones.

The check run's conclusion and the step's result follow the policy outcome:

| Outcome | Check run | Step |
| --- | --- | --- |
| `allow` | `success` | passes |
| `require_approval` | `neutral` | passes |
| `deny` | `failure` | fails |
| nothing to propose (`NOTHING_TO_PROPOSE`) | `neutral` | passes, with a notice |
| the proposal failed or timed out | `failure` | fails |
| the proposal's summary could not be read | as its outcome | as its outcome, with a notice |

`require_approval` is `neutral`, not `action_required`: the approval comes
later, from the production environment after the merge, and a required check
that is `action_required` would block the merge that leads there. The comment
and the check run are snapshots of the evaluation. A later approval in
Kronik updates neither. See [Requiring approval before a merge](#requiring-approval-before-a-merge).

Nothing to propose means main already runs every component, as on a pull
request that changes only documentation: the comment and the check run say
that nothing changed, `proposal-id` and (from v0.7.0) `diff-hash` are empty,
`outcome` is `none`, `status` is `unchanged`, and the workflow skips `promote`.

In v0.6.5 a failed summary read fails the step. From v0.7.0, when `kronik
diff show --summary` fails after `kronik proposal wait` returned, because
the daemon is unreachable for a moment, the token lacks the scope the read
needs or the diff cannot be rendered, the check run and the step follow the
outcome as above, the outputs are unchanged and `promote` goes on. The
comment, the check run and the job summary say that the summary of the
proposal could not be read, with the error's code, message and hint, and
the run gets a notice that names the proposal.

### The comment

The comment starts with the hidden marker `<!-- kronik-proposal -->`. The
action updates only a comment that starts with the marker and was written by
`github-actions[bot]`, the author of comments made with the default
`GITHUB_TOKEN`; a comment by anyone else with the marker is left alone, and
the action adds its own. With another `github-token` (a personal or app
token), each run therefore adds a new comment. The check run is created
before the comment is touched.

The comment names the commit it reports on. When the pull request's head has
moved past that commit by the time the run finishes (a newer push), the action
leaves the comment to the newer run, with a notice; the check run is still
created on its own commit. The reference workflow also cancels the older
run (`concurrency` per pull request).

The summary is `kronik diff show --summary`: per component, the counts of
changed origins and effects; grounding per effect kind, HTTP method and host
(a host reached through a wildcard grant such as `http:*.example.com` is shown
as the grant's pattern, `*.example.com`, and a host without a grant as
`(no grant)`; a method other than a route method shows as `(other)`, and a
kind that is not deployed as `(undeployed kind)`, since the proposed code
chooses those strings), never a route or a path; and the
rules that fired. It has no request or response bodies, no state keys or
values and no error messages, so it is safe for a public pull request. The
same text goes to the job summary.

Errors are posted as their code and hint. The daemon's address is a secret
(`KRONIK_URL`), and GitHub masks secrets only in logs, not in comments or
check runs, and only as written (not with another case or without a trailing
slash), so the action replaces the address (its host in any case), any other
`host:port` and the names in a certificate error, in what it posts, in its
error line and in kronik's stderr.

### The approval check

When the outcome is `require_approval` and the proposal is not approved in
Kronik yet, `promote` asks GitHub for the run's approvals
(`GET /repos/{repo}/actions/runs/{run_id}/approvals`, which needs
`actions: read`) and requires one with the state `approved` for the input
`environment` (default `kronik-production`, the job's environment). It then
runs `kronik approve` with a reason that names the reviewers, their comments
and the run. On a re-run (`GITHUB_RUN_ATTEMPT` above 1) only an approval
whose comment names the proposal id counts, since the run's approvals can
include an earlier attempt's, given for another proposal: re-run the job and
approve the deployment with a comment such as `p-... looks right`. Without
such an approval (an environment without required
reviewers, an administrator who bypassed them, a job without
`environment:`), the step fails without approving or promoting, and prints
the command for a person who reviewed the proposal to run. From v0.7.0,
both automatic and manual approval use `--diff-hash`. Use the proposal ID
and full hash from `verify`, for example:

```sh
kronik approve p-246d24b5ec78 \
  --diff-hash b3:a6f0d829bc1d548e8ba7bd9a815be5d5cfe2411d4357820e00da80e3acd3e9d5 \
  --reason 'reviewed the verify job for this proposal'
```

Re-run the job after that: a proposal already approved in Kronik is promoted
without the GitHub check. A proposal whose outcome is `allow` needs no
approval and is promoted directly; a proposal already promoted passes with a
notice.

Before it approves or promotes, `promote` checks that the commit it runs
for (`GITHUB_SHA`) is still the head of its branch (`GITHUB_REF`, through
`GET /repos/{repo}/git/ref/heads/...`, which needs `contents: read`). When
the branch moved on, it promotes nothing: an older commit's proposal would
put its code back over the newer commit's. It then looks for a newer push run
of the same workflow on the branch (`GET
/repos/{repo}/actions/workflows/{workflow}/runs`, `actions: read`). From
v0.7.0 the step passes as `skipped` only if a run with a higher ID **for
the current head** is pending, running or completed successfully. Otherwise
the step fails. A GitHub API error also fails the step. After a skip, check
the run for the current head and rerun it if needed.

From v0.7.0, when the Action runs `kronik promote`, it requires a non-dry-run
deployment receipt with an epoch and LSN. A missing or invalid receipt
fails the job without retrying: the outcome is unknown. Check
`kronik proposal status <id>` and `kronik deployments list` before retrying,
also if v0.6.5 reports `None` for either number.

Required reviewers are a GitHub plan feature: on Free, Pro and Team they work
only in public repositories; on Enterprise in any repository. Environment
secrets work without them, which is why the action checks for the approval
itself. In the environment's protection rules, turn on **Prevent
self-review** and turn off **Allow administrators to bypass configured
protection rules**.

## Requiring approval before a merge

Making `Kronik proposal` a required check does **not** require approval.
[GitHub accepts neutral and skipped checks](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging).

**To require a human review today**, edit the branch protection rule for
`main` under **Settings → Branches**. Select **Require a pull request before
merging**, **Require approvals** (at least one) and **Dismiss stale pull
request approvals when new commits are pushed**. Have the reviewer check
that the Action's comment names the current head and read the summary
before approving. This review covers the code change. It is not bound to
a Kronik diff hash.

**To require approval of the exact behavior diff**, you need a separate
integration, not an Action input. A control panel or a receiver you run
must publish its own check through its own GitHub App. After the App has
posted the check, select **Require status checks to pass before merging**,
add that check and select the App as its expected source, not **any source**.
Keep the App credentials outside the pull request workflow.

The integration must meet this [contract](https://github.com/G-man3207/Kronik/issues/2242#issuecomment-7920355280):

1. Show the policy outcome and current approval status separately and link
   to the proposal for review. Fail on `deny`. Keep `require_approval`
   pending or failing until the approval is confirmed.
2. Associate the current pull request head SHA with the proposal id and
   intended Kronik installation. Use a token with just `read` to fetch
   `GET /v1/proposals/{id}` there. For `require_approval`, match an entry
   in `approvals` to the evaluated proposal's full `diff_hash` and
   `verified_through_lsn`, not the approval record's own `lsn`. For a
   cluster proposal, match the per-shard coverage in `cluster` too. A
   request in `approval_requests` is not an approval. With the event stream
   of M30 (`v0.7.0`), an approval event can trigger another read.
3. Re-evaluate on a new head or a changed diff. A late approval for the old
   head must not count. Even on the same head, re-running `propose` creates
   a new proposal id: do not carry the previous approval or check success
   over to it. Lost contact, an expired, `stale` or `failed` proposal, or
   a failed check update must never count as a pass.
4. Keep tokens with `approve` or `promote` out of pull request jobs. The
   pull request's own workflow builds the components and ties the proposal
   to the head, so the check controls review, not production. Passing it
   deploys nothing. After merge, `verify` makes a new proposal for `main`;
   its protected environment review is still required.

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `command` | (required) | `install`, `propose` or `promote`. |
| `base-url` | empty | Where one signed release's archive and standard bundle are. Requires `version`. Omit both inputs to use the trusted `kronik` on `PATH`. |
| `version` | empty | Exact signed version; controls the expected workflow/tag and source ref. Requires `base-url` on `main`. |
| `components` | `dist` | Whitespace-separated `.wasm` files, globs or directories, searched for `*.wasm`. |
| `proposal` | empty | `promote`: the proposal to promote, the `verify` job's `proposal-id`. Empty: nothing to promote, with a notice. |
| `diff-hash` | empty | Since v0.7.0. Required by `promote` whenever `proposal` is set, even for `allow` or an existing approval. Pass the full `diff-hash` output from `verify`. |
| `environment` | `kronik-production` | `promote`: the job's environment, whose approval of the run is required for `require_approval`. |
| `reason` | the pull request or commit, the actor and the run URL | The reason recorded with the proposal and the promotion. |
| `window` | `kronik propose`'s | The replay window, such as `1h`. |
| `timeout` | `45m` | How long `kronik proposal wait` waits (`ms`, `s`, `m`, `h` or `d`); also bounds every `kronik` call. |
| `allow-forks` | `false` | Propose for pull requests from forks, and on the events below, too. |
| `github-token` | `${{ github.token }}` | The token for the check run, the comment and the run's approvals. |
| `comment` | `true` | Create or update the pull request comment. |

## Outputs

| Output | Meaning |
| --- | --- |
| `proposal-id` | The proposal's id, `p-...`; empty when there was nothing to propose. |
| `diff-hash` | Since v0.7.0. The full verified diff hash (`b3:` followed by 64 lowercase hex digits). Empty if no diff was verified. |
| `outcome` | `allow`, `require_approval` or `deny`; `none` when there was nothing to propose; `error` on proposal failure or, from v0.7.0, promotion failure. |
| `status` | The proposal's status, such as `evaluated`, `approved`, `rejected` or `promoted`; `unchanged` when there was nothing to propose; `skipped` when the branch moved and a newer run qualified (not proof of deployment); `failed` on failure. |

## Connection and tokens

The action reads the daemon's address and token from the environment, as
`kronik` does: `KRONIK_URL` (`https://host:port`) and `KRONIK_TOKEN`. Pass
them to the step's `env` from secrets. The token never goes on a command
line: `kronik` reads `KRONIK_TOKEN` itself, so it stays out of process lists
and logs, which is why the environment is preferred to a `--token` flag. The
action also masks it with `::add-mask::`, and does not pass the GitHub token
to `kronik`.

Give each place the least it needs (see
[kronik token create](https://github.com/G-man3207/Kronik/blob/main/docs/reference/cli.md#kronik-token-create)):

- the repository secret `KRONIK_TOKEN`, used by `propose` and `verify`: the
  scopes `read` and `propose`;
- the `kronik-production` environment's secret `KRONIK_TOKEN`, which takes
  the place of the repository secret in jobs that run in that environment:
  `read`, `approve` and `promote`.

Give the environment required reviewers, and main as its only deployment
branch, so that a pull request that adds `environment: kronik-production` to
its own job cannot reach the promote token unreviewed.

## Forks and triggers

The supported triggers are `pull_request`, `push` to main and
`workflow_dispatch`. Pull requests from forks are skipped by default, with a
notice, and the step passes. A fork's code is untrusted: proposing it would
run its components on your daemon with your token, and GitHub does not give
secrets to `pull_request` runs from forks anyway. The reference workflow
skips forks with an `if:` on the job, and the action checks again by itself
(the pull request's head repository against its base repository), so a
workflow that forgets the `if:` still does not propose a fork's code.

`propose` refuses to run on `pull_request_target`, `workflow_run` and
`issue_comment` events: they run with the secrets, and their code can come
from a fork without a pull request in the event to check. `allow-forks: true`
turns both checks off, for a private repository that sends secrets to fork
pull requests on purpose.

## The reference workflow

The reference workflow,
[`docs/examples/kronik-ci.yml`](https://github.com/G-man3207/Kronik/blob/main/docs/examples/kronik-ci.yml),
proposes on every pull request to main
from the repository itself, and verifies and promotes on every push to main.
Copy it to `.github/workflows/kronik.yml` in the repository of your actors,
replace the `kronik build` placeholders with your build, and set the variable,
secrets and environment its header names. To change releases, update
`KRONIK_BASE_URL`, the workflow's `KRONIK_VERSION` and every Kronik action
pin together, using the full commit SHA of the signed release tag. When
moving from v0.6.5, [pass both outputs to `promote`](#choosing-a-promotion-workflow).
`examples/github-flow` in the Kronik repository is a whole
repository's content with this workflow and a Rust actor, and the steps to
run the flow on GitHub end to end.

Kronik's own root `.github/workflows/kronik.yml` is a separate, bounded public
acceptance fixture, not a production daemon deployment. It selects only two
hash-pinned prebuilt test components, runs a real daemon on an owned internal
Docker network with verified private-CA TLS, and persists the exact evaluated
proposal across the environment gate. Only its single
`examples/github-flow/proof/change.json` path starts that workflow, and only
on a real pull request or push. Aggregate CI (`.github/workflows/ci.yml`) and
the long checks (`.github/workflows/nightly.yml`) do not start on push, pull
request or a schedule; both are `workflow_dispatch` only
([ADR 0110](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0110-manual-github-workflows.md)). See the example README's
**This repository's bounded proof** section. That optional exercise includes
a protected environment review and promotion on `main`, which the M10
pull request exercise did not test.

It runs on `pull_request`, never `pull_request_target`, which would run a
fork's code with the secrets. Every action is pinned to a full commit SHA, and
`actions/checkout` keeps no credentials (`persist-credentials: false`). Each
job has only the permissions it needs: `propose` `contents: read`,
`pull-requests: write` and `checks: write`; `verify` `contents: read` and
`checks: write`; `promote` `actions: read`, to read the run's approvals and the workflow's newer runs, and
`contents: read`, to read the branch's head.
Each job has a `timeout-minutes`.

`propose` runs once per pull request at a time: a new push cancels the older
run. `promote` needs `verify` and runs only when `verify` proposed something.
Reviewers read `verify`'s summary before approving the job. The `concurrency`
group runs one promotion at a time; GitHub keeps at most one
pending run in a group, so a newer pending promotion cancels an older pending
one. When another promotion lands between `verify` and `promote`, `promote`
fails with `PROPOSAL_STALE`. Run the workflow for the current head rather
than trying to promote a superseded commit.
