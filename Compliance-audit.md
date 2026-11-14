# Build-brief compliance audit

This audit maps every acceptance criterion in Kronik's build brief to the
repository. The brief is the project's authoritative specification, maintained
as the [English](https://github.com/G-man3207/Kronik/wiki/Build-Brief) and
[Swedish](https://github.com/G-man3207/Kronik/wiki/Build-Brief-Original-Swedish)
wiki pages; the criteria are its checkbox lists in the milestones, the v0.1
definition of done, the later releases and the v1.0 definition of done.

- **Snapshot:** this page describes `main` on 2026-11-14 at commit
  `f725254a`, the release preparation of `v0.5.0`. The blob track (M25–M26)
  is not on `main` at this commit; its rows describe `main`, and the
  [branch status](#work-on-branches) says what exists elsewhere. The
  previous version of this page described the `v0.4.0` release.
- **Method:** a static read of the tree — code, tests, scripts, fixtures,
  docs and ADRs — mapping each criterion to the artifacts that implement or
  prove it. Unlike the `v0.4.0` audit, this one also read the hosted workflow
  runs that the project cites, through GitHub's API: the `ci` run on the
  snapshot's commit and the runs of the manual `isolation` workflow,
  including their evidence artifacts. No KVM host, VPS, cloud account, KMS,
  HSM or browser was used by the auditor.
- **Nature of the verdicts:** they are *implementation* verdicts. They say
  whether a first-party artifact for the criterion exists in the tree and
  whether a known gap contradicts it. Where a criterion needs an environment
  that the repository's ordinary CI does not provide (KVM, the test VPS, a
  cloud), the row says where it was proven: a criterion proven only on hosted
  runners of the manual `isolation` workflow, or only on the project's test
  VPS, says so. Historical claims with no artifact in the repository and no
  run to read (an external review, a fresh-agent walk, a production pilot)
  are marked **unverifiable**.

## Verdict definitions

| Verdict | Meaning in this document |
| --- | --- |
| **implemented** | A first-party code/test/script/doc artifact for the criterion exists and no known gap directly contradicts it. Not executed by the auditor. |
| **partial** | An artifact exists but is incomplete, ignored or not wired into repository CI, directly contradicted by a documented gap or stub, or requires an external environment that is not reproducible here. |
| **absent** | No artifact for the criterion exists on `main` (including criteria blocked behind an upstream dependency that the tree does not implement, and work that exists only on a branch). |
| **deviated** | Implemented differently from the brief text, deliberately and with an ADR or design record. |
| **unverifiable** | The criterion is a historical, process or external claim with no reproducible in-repo artifact (an independent review, a fresh-agent walk, real cloud or VPS). |

## Summary counts

Every checkbox criterion in the brief was counted: M0–M8 contain 81 criteria,
the v0.1 definition of done contains 10, M9–M34 contain 98, and the v1.0
definition of done contains 7 — 196 criteria in total. A criterion phrased
with several sub-behaviors is one row.

| Scope | Criteria | implemented | partial | absent | deviated | unverifiable |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| v0.1 milestones M0–M8 | 81 | 76 | 3 | 0 | 1 | 1 |
| v0.1 definition of done | 10 | 8 | 0 | 0 | 0 | 2 |
| **v0.1 total (M0–M8 + DoD)** | **91** | **84** | **3** | **0** | **1** | **3** |
| Later milestones M9–M34 | 98 | 39 | 20 | 36 | 0 | 3 |
| v1.0 definition of done | 7 | 0 | 3 | 2 | 0 | 2 |
| **Grand total** | **196** | **123** | **26** | **38** | **1** | **8** |

Headline: since `v0.4.0`, `main` gained the microVM level (M20), the nonroot
service (M21), the external secret backends (M23 B2–B6) and long-lived
connections (M24). The 36 absent later-milestone criteria are the cluster
track (M16–M19, 16 criteria), the blob track (M25–M26, 18 criteria, on
branches), WASI 0.3 (M22, 1) and fuzzing (M31, 1). The M20 and M21 proofs
need KVM, root and systemd; they ran on GitHub-hosted runners in the manual
`isolation` workflow, not in the `ci` workflow and not on bare metal.

### Changes since the `v0.4.0` audit

| Criterion | `v0.4.0` | Now | Why |
| --- | --- | --- | --- |
| M0.2 CI green | partial | implemented | The `ci` workflow passed every job on the snapshot's commit ([run 43606274363](https://github.com/G-man3207/Kronik/actions/runs/43606274363)); it is a hosted, manually started run (ADR 0110). |
| M20 (3) | 1 partial, 2 absent | 3 implemented | Firecracker level on `main`, proven on hosted runners with nested KVM. |
| M21 (2) | 1 partial, 1 absent | 2 implemented | Nonroot service on `main`; demos without root proven on hosted runners; a bounded hostile-actor test in CI. |
| M23 (3) | 3 partial | 2 implemented, 1 partial | B2–B6 on `main`: criteria 2 and 3 have tests in CI with a real daemon and a fake OpenBao server. Criterion 1 (the master key in a KMS) stays partial: in-process fakes and emulators still stand in for every KMS. |
| M24 (4) | 4 absent | 3 implemented, 1 partial | Connections on `main`; criteria 2–4 in CI tests; criterion 1 needs the test VPS. |

The other rows were carried over from the `v0.4.0` audit and re-checked where
the tree changed a documented gap (M3.2, M8.4, M8.7, M9's `effective_lsn`,
M27, M31–M34 and the v1.0 rows); their verdicts did not change.

## Milestone classification

### v0.1 milestones (M0–M8)

| Milestone | Criteria | Verdicts | Headline |
| --- | ---: | --- | --- |
| M0 Repository and spikes | 9 | 9 implemented | Workspace, spikes, ADRs and release scaffolding are present; the `ci` workflow (fmt, clippy, hygiene, test, docs, book, examples, ts, sdks, dst, deny, musl, foreign, identity, action) passed every job on the snapshot's commit. |
| M1 Durable turns on one node | 16 | 16 implemented | Log, recovery, SQL state, determinism and crash semantics are implemented and covered by tests and acceptance scripts. |
| M2 Effects and capabilities | 14 | 14 implemented | Effects, capabilities, rates, crash semantics and secret isolation are implemented and covered by tests. |
| M3 Fork, replay and behavior diff | 13 | 11 implemented, 1 partial, 1 unverifiable | Fork, replay, diff, catch-up and rollback are implemented; the 10 000-request identity replay is `#[ignore]` and no workflow runs `scripts/acceptance-m3.sh` (M3.2), and the under-10-minute fresh-VPS run is a historical claim (M3.13). |
| M4 TypeScript SDK | 3 | 3 implemented | SDK, `init`/`build` and allowlist checks are present. |
| M5 Policy, API and MCP | 7 | 7 implemented | CEL policy, complete JSON API, MCP server and `--json` schemas are present. |
| M6 Operations on a VPS | 6 | 5 implemented, 1 deviated | TLS, snapshots/shipping, metrics and upgrade checks are implemented; the restore demo is a one-host simulation (M6.5). |
| M7 Foreign actors in gVisor | 5 | 5 implemented | OCI handling, `runsc` operation and recorded calls are implemented; the `foreign` CI job runs them with root and `runsc`. |
| M8 Privacy mode | 8 | 6 implemented, 2 partial | Seal/erase/reseal and subject tagging are implemented. Erasure of SQL rows follows ADR 0005 §6, option B, and rows written before that decision in tables without `_subject`, or with a NULL `_subject`, survive erasure (M8.4). `--no-pii` forks pseudonymize text and blob SQL cells, but integer and real cells reach the fork unchanged ([privacy guide](https://github.com/G-man3207/Kronik/blob/main/docs/guides/privacy.md); M8.7, partial). |

### v0.1 definition of done (10 criteria)

8 implemented, 2 unverifiable:

- **Implemented:** the mdBook documentation set, identity replay for all
  examples, DST and crash-test targets, documented performance, lint/hygiene
  enforcement, ADRs and the GitHub release with static binaries, checksums and
  SBOMs. (The static musl link broke on `main` during this cycle and was fixed
  before this snapshot; CI's new `musl` step now links the release target.)
- **Unverifiable from the tree:** M0–M8 closed with a green CI run at
  `v0.1.0`, and the quickstart carried out by someone who did not write the
  code. Both are historical claims about `v0.1.0`; the repository contains the
  workflow definitions and the quickstart, not a record of those runs.

### Later milestones (M9–M34)

| Milestone | Criteria | Verdicts | Headline |
| --- | ---: | --- | --- |
| M9 System proposals | 4 | 3 implemented, 1 partial | One fork, replay and diff across actor kinds are implemented; `Deployment.effective_lsn` is still always written as 0 (M9.3; the `v0.4.0` page called it M9.2). |
| M10 Remote control from CI | 5 | 3 implemented, 1 partial, 1 unverifiable | Remote CLI, diff summary and fork safety are implemented; the real public GitHub Actions run is open (M10.4), and the 30-minute disconnect survival has no in-repo proof (M10.2). |
| M11 Guard and preview forks | 4 | 4 implemented | Watch/guard and preview forks are present and tested. |
| M12 Effect simulators | 5 | 5 implemented | Simulators, labels, determinism, sealed-value exclusion and policy control are present. |
| M13 Rollback via replay | 3 | 3 implemented | Rebase-based rollback, recovery and input accounting are tested. |
| M14 Foreign actors in forks | 3 | 3 implemented | Sandbox fork copies are covered; acceptance needs `runsc` and Docker (the `foreign` CI job). |
| M15 Python and Go SDKs | 2 | 2 implemented | SDKs, examples and allowlist/determinism checks are present. |
| M16 Replicated log and membership | 8 | 8 absent | No cluster crate on `main`; design only. |
| M17 Placement and relocation | 3 | 3 absent | No cluster crate or node CLI; design only. |
| M18 Cluster forks and distributed replay | 3 | 3 absent | No multi-shard replay path; data-model groundwork only. |
| M19 Rolling upgrades | 2 | 2 absent | Single-node `upgrade check` exists; no cluster rolling upgrade. |
| M20 MicroVM isolation | 3 | 3 implemented (hosted runners only) | `isolation = "microvm"`: an ext4 root, a pinned Firecracker 1.17.0 and Linux 6.18.25 guest, calls over vsock, no network device, full-snapshot checkpoints and sandbox forks (ADRs 0095, 0096, accepted 2026-11-14). The refusal without KVM (`KVM_UNAVAILABLE` with the gVisor hint, nothing declared) is tested by `microvm_admission.rs` and `foreign.rs` on a host without `/dev/kvm`; GitHub's runners have `/dev/kvm`, so in the `ci` workflow those tests take their other branch and no workflow exercises the refusal itself (the doctor's KVM check is unit-tested independently of the host). Everything that needs KVM was proven only in the manual `isolation` workflow on GitHub-hosted Ubuntu 24.04 virtual machines with nested KVM, on an AMD host and on an Intel host; not on bare metal or aarch64. Opt-in; gVisor stays the default. |
| M21 Rootless daemon | 2 | 2 implemented (criterion 1 on hosted runners only) | `kronik serve --init --rootless` installs the nonroot service (ADRs 0060–0065). Criterion 1 (the v0.1 demos without root) was proven only in the manual `isolation` workflow, on hosted Ubuntu 24.04 VMs with AppArmor's user-namespace restriction active and lifted. Criterion 2's hostile actor runs in CI's `foreign` job (`a_hostile_actor_reaches_nothing_of_the_host_or_its_neighbour`, under the root daemon, bounded); the full version, under the nonroot service, runs in the `isolation` workflow. `runsc` runs as root of a pinned user namespace rather than `runsc --rootless` (ADR 0061, a deviation the maintainers ratified on 2026-11-13; it concerns a milestone bullet, not a counted criterion). The root service stays the default. |
| M22 WASI 0.3 and `wasi:http` | 3 | 2 implemented, 1 absent | `fetch` through the effect layer and secret headers are implemented; WASI 0.3 is blocked on the pinned Wasmtime (by the project status page, `scripts/check-wasi-p3-gate.py` reported the gate closed on 2026-11-13). |
| M23 Key and secret backends | 3 | 2 implemented, 1 partial | B1 KMS custody and B2–B6 external backends, cache and PKCS#11 helper are on `main`. Criteria 2 and 3 are tested in CI against a fake OpenBao server with a real daemon (`crates/kronik/tests/secret_backends.rs`). Criterion 1 (partial) is tested in CI only against an in-process fake KMS (`key_source/tests.rs`); real provider APIs were exercised only against pinned emulators and SoftHSM2, by scripts no workflow runs (`scripts/e2e-keys.sh`, `e2e-secrets.sh`, `e2e-cloud-secrets.sh`, `e2e-pkcs11.sh`), never against a real cloud KMS or a physical HSM. |
| M24 Long-lived connections | 4 | 3 implemented, 1 partial | WebSocket and SSE (ADRs 0113–0116, `kronik:actor@0.1.1`). In CI: identity replay of a recorded session and changed frames (`kronik-fork/tests/connections.rs`), a crash after `send-now` (`kronik-sched/tests/connections.rs`, `kill_connections.rs`), and the restart close 1012 with reconnecting clients (`crates/kronik/tests/connections.rs`). Criterion 1 is defined on the test VPS: `scripts/acceptance-m24.sh load` exists, and by the project status page a run with 1,000 clients on 2 CPUs delivered every message with p99 under 250 ms; its steady-state memory condition is not settled, no workflow runs it, and no result is recorded in `docs/perf.md`. |
| M25 Streaming bodies | 5 | 5 absent | Not on `main` at this snapshot; see [work on branches](#work-on-branches). Designs accepted (ADRs 0117–0122). |
| M26 Blob storage for apps | 13 | 13 absent | Not on `main` at this snapshot; see [work on branches](#work-on-branches). |
| M27 Web interface | 4 | 4 partial | The UI (`kronik-ui`) and its browser acceptance with Playwright and axe-core (`scripts/e2e-ui-oidc.py`) exist but no workflow runs them. |
| M28 OpenTelemetry and audit export | 2 | 2 implemented | Traces and the verifiable audit export are implemented and tested. |
| M29 Fleet API and enrollment | 3 | 3 partial | Enrollment, outbound control and local authority are implemented and tested; milestone criteria remain open. |
| M30 Event stream and webhooks | 2 | 2 partial | Versioned events and signed, retried webhooks exist; milestone criteria remain open. |
| M31 Security | 3 | 1 implemented, 1 absent, 1 unverifiable | Signed and reproducible releases are implemented; there are no fuzz targets; no external security review exists (an internal review of the isolation work on 2026-11-14 is not one). |
| M32 Performance at scale | 3 | 3 partial | A single-node runner and a regression comparator (`scripts/check-performance.py`, unit-tested in CI) exist; no cluster benchmark, and no workflow compares real measurements between releases. |
| M33 Compatibility promise | 3 | 3 partial | The released-log corpus and its verifier run in CI; the promise is not in force before v0.9. |
| M34 Documentation and drills | 3 | 1 implemented, 1 partial, 1 unverifiable | The documentation surface is checked in CI; runbooks are recorded on a single host, and a context-free agent walk has no reproducible artifact. |

### v1.0 definition of done (7 criteria)

0 implemented, 3 partial, 2 absent, 2 unverifiable: the compatibility
promise, signed releases with an LTS policy and advisories (releases are
signed and one security advisory is published; `SECURITY.md` supports only
the latest `v0.x` release and `main`, and there is no LTS policy), and the
quickstart with migration guides (a single-node quickstart; no cluster
quickstart and no per-release migration guides) are partial; "M0–M34 closed" and the three-node thirty-day soak are
absent; the external security review and production-pilot feedback are
unverifiable from the repository.

## Work on branches

At this snapshot the blob track is implemented in part on branches of the
repository and is not on `main`; this page does not count it. By the project
status page, branch `blobs` holds the blob store, per-subject keys, the
`blobs` WIT, the runtime and scheduler wiring and the streaming effects (M25
B1–B7), with uploads, forks, collection and shipping in progress. The M25 and
M26 rows are to be re-audited when that work lands on `main`.

## Strongest known gaps and deviations

1. **The cluster track (M16–M19) is not implemented.** There is no
   `kronik-cluster` crate and no cluster/node CLI; only a parked design and
   provisional ADRs exist. This absence covers 16 criteria and blocks the
   cluster parts of M27, M32 and the v1.0 definition of done.
2. **The blob track (M25–M26) is not on `main`.** Its 18 criteria are absent
   here; the implementation is on branches (see above).
3. **The isolation proofs ran only on hosted virtual machines, and on the
   isolation branch rather than on `main`'s commit.** Every M20 criterion
   that needs KVM and M21's demos without root were proven in the manual
   `isolation` workflow on GitHub-hosted Ubuntu 24.04 runners, before the
   branch landed.
   [Run 43602939695](https://github.com/G-man3207/Kronik/actions/runs/43602939695)
   passed all four jobs on a revision whose code differs from the landed
   isolation code only in documentation and an explain text (M20 on an Intel
   host, M21 on AMD hosts).
   [Run 43605613926](https://github.com/G-man3207/Kronik/actions/runs/43605613926),
   on the revision that landed, passed M20 (on an AMD host) and M21 with the
   AppArmor restriction active; M21 with the restriction lifted failed in the
   proof's own oracle, a race in its walk of the running daemon's data
   directory. [Run 43607297717](https://github.com/G-man3207/Kronik/actions/runs/43607297717)
   passed all four jobs with that fix, which is not on `main` at this
   snapshot. `main` then gained a shipping change (the shipper and the doctor
   report a `file://` target the service cannot write) that the M21
   ship-and-restore proof has not run against; the `ci` workflow's tests
   cover it. The microVM level has not run on bare metal or aarch64; the
   nonroot service has not run on another distribution. Known
   limits that the docs state: the VMM runs as the daemon's own user under
   Kronik's own jail (not Firecracker's jailer), and every sandbox fork of a
   microVM actor resumes the same snapshot, so in-memory state repeats
   across forks.
4. **SQL erasure leaves old rows (M8.4, partial).** ADR 0005 §6 (option B)
   refuses a subject turn's write to a table without `_subject`
   (`subjects/table-without-subject`), so new rows of a subject are erased.
   Rows written before that decision, or with a NULL `_subject`, belong to
   nobody and survive erasure.
5. **`--no-pii` forks pass numbers through (M8.7, partial).** Text and blob
   SQL cells are pseudonymized; integer and real cells reach the fork's guest
   unchanged. The privacy guide says to store numeric personal data as
   `TEXT`.
6. **The restore demo is a one-host simulation (M6.5, deviated).**
   `demo/vps-restore.sh` runs two data directories and one bucket on one VPS
   and says so; the brief's destroyed-VPS scenario is not demonstrated.
7. **The 10 000-request identity replay is not in CI (M3.2).** The test is
   marked `#[ignore]`; `scripts/acceptance-m3.sh` runs it with
   `--include-ignored`, and no workflow runs that script.
8. **`Deployment.effective_lsn` is never populated (M9.3, partial).** Every
   writer stores 0, which the design defines as "its own LSN". The ordering
   guarantee is enforced by a switch gate, but a client or auditor cannot
   read the actual switch LSN from the field.
9. **External validation is missing.** No fuzz targets exist (M31.1), no
   independent security review exists (M31.2), and no production pilot or
   three-node thirty-day soak exists (v1.0 DoD). KMS providers, secret
   backends and the PKCS#11 helper are exercised against pinned emulators and
   SoftHSM2 by scripts outside CI, not against production cloud IAM or a
   physical HSM; ACME is tested against Pebble, not a public certificate
   authority.
10. **Criteria open by their own record.** M10's criterion 4 needs a real
    public GitHub Actions run, M22's criterion 3 needs a pinned Wasmtime that
    ships WASI 0.3 as stable, and M24's criterion 1 needs its memory
    condition settled on the test VPS and its result recorded.
11. **Performance targets.** The brief's 1 000 turns/s target is met across
    actors, not per actor (ADR 0111); the M32 cluster targets have no cluster
    to measure; no workflow compares real measurements between releases. The
    one real between-release comparison (v0.1.0 → v0.3.0) failed the 10 %
    gate at +20.5 % gateway p99 and was not rerun until green
    ([performance evidence](https://github.com/G-man3207/Kronik/wiki/Performance-evidence)).
12. **The admin UI (M27) is not in CI.** The UI, its browser tests and its
    accessibility checks exist, but no workflow runs them.

Resolved since the `v0.4.0` audit: fork cryptography now follows each grant's
in-forks mode, `recorded` by default for new grants
([ADR 0112](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0112-fork-crypto-grant-mode.md)).

## How to reproduce

The classification can be checked from a fresh clone with read-only commands
and the checked-in test scripts. No external service is needed for the static
part.

```sh
git clone https://github.com/G-man3207/Kronik.git
cd Kronik
git checkout f725254a       # the snapshot this page describes
ls crates                   # no kronik-cluster, no kronik-blob
ls docs/adr                 # the decision records cited above
grep -n -- '--include-ignored' scripts/acceptance-m3.sh  # runs the ignored identity replay
grep -n 'set -- ' scripts/ci.sh                          # CI's default steps
```

Build and test the workspace. It needs the toolchain pinned in
`rust-toolchain.toml` and, first, the pinned Python runtime of the OIDC tests
from `CONTRIBUTING.md`: the API mutation and CLI audit tests fail without it;
they do not skip. The foreign-actor tests need root, gVisor's `runsc` and the
example images (`scripts/build-foreign-examples.sh`, with Docker) and skip
with a message without them, unless `KRONIK_FOREIGN_TESTS=require`.

```sh
python3 -m venv target/oidc-test-python
target/oidc-test-python/bin/python3 -m pip install --only-binary=:all: \
    -r scripts/requirements-oidc-tests.txt
export KRONIK_TEST_PYTHON="$PWD/target/oidc-test-python/bin/python3"
cargo build --workspace --locked
cargo test --workspace --locked --no-fail-fast
scripts/ci.sh               # CI's steps; prerequisites in CONTRIBUTING.md
```

The M20 and M21 proofs change their host and run only on a disposable one:
the manual `isolation` workflow runs them on GitHub-hosted runners and keeps
their evidence as artifacts (ADR 0133); its driver refuses to run elsewhere.

```sh
gh workflow run isolation.yml -f proofs=all    # in a fork of the repository
gh run download <run-id>                        # verdict.json and summary.md per job
```

M24's first criterion runs on a machine like the test VPS:

```sh
scripts/acceptance-m24.sh load    # writes WORKDIR/report.json
```

Run the single-node benchmark and the regression comparator (the comparator
takes a baseline and a candidate report; recorded results and the historical
release comparison are summarized on the [performance evidence](https://github.com/G-man3207/Kronik/wiki/Performance-evidence)
page):

```sh
cargo build --release -p kronik
cargo build --release --manifest-path tools/loadgen/Cargo.toml
python3 scripts/benchmark-single-node.py \
  --binary target/release/kronik \
  --loadgen tools/loadgen/target/release/kronik-loadgen \
  --guest tests/guests/counter.wasm \
  --revision "$(git rev-parse HEAD)" --rig-id local-3cpu-8g \
  --workdir /var/tmp/kronik-benchmark --port 47813
python3 scripts/check-performance.py BASELINE.json CANDIDATE.json
```

Check the generated documentation surface and the compatibility corpus (the
second needs a free local port and a work directory that does not exist yet):

```sh
python3 scripts/check-doc-surface.py --binary target/debug/kronik
python3 scripts/verify-compatibility.py --index tests/compatibility/releases.json \
    --binary target/debug/kronik --revision "$(git rev-parse HEAD)" \
    --workdir /var/tmp/kronik-compatibility-check --port 47831
```

The tests that need an external environment (KMS, secret-backend and
PKCS#11 emulators, S3 shipping and restore, ACME Pebble, the browser UI, crash
and DST long runs) are described in `CONTRIBUTING.md` and the scripts
themselves; they are not part of a default `cargo test` run.

## Audit limits

- **Verdict semantics.** "implemented" means the artifact exists in the tree;
  it does not mean the auditor observed a test passing. The hosted runs cited
  above were read through GitHub's API, with their evidence artifacts.
- **Author of the isolation rows.** The M20 and M21 rows were audited by the
  agent that implemented most of that work; a second reader should check
  them.
- **Carried-over rows.** M0–M15 (except the rows listed under changes) and
  M27–M34 were not re-audited from scratch; they were re-checked only where
  the tree changed a documented gap.
- **M9 `effective_lsn`.** The design defines 0 as "its own LSN", so the field
  can be read either as a documented representation convention or as a field
  that is never populated. This audit records both readings and does not
  decide between them.
- **M6 "same history".** The project reads the criterion as the state hash
  plus the source log through its applied LSN, with exactly one `restore`
  audit event after it, because a restored node appends that event. The
  brief's wording is open to a stricter reading.
- **M21 bullets.** Only the checkboxes are counted. M21's bullets ask for
  `runsc` in rootless mode and a hardened unit; the tree runs `runsc` as root
  of a pinned user namespace (ADR 0061, ratified) and hardens the nonroot
  unit per ADR 0062.
- **Counting.** M9–M34 are counted from the brief's `* [ ]` checkboxes; the
  per-milestone counts were verified against the brief's list. Extra crates
  that are not in the brief's layout (for example `kronik-keyhelper`,
  `kronik-metrics`, `kronik-testhost`, `kronik-guest-init`) are
  implementation choices and are not counted as deviations.
