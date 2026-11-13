# Build-brief compliance audit

This audit maps every acceptance criterion in Kronik's build brief to the
repository. The brief is the project's authoritative specification, maintained
as the [English](https://github.com/G-man3207/Kronik/wiki/Build-Brief) and
[Swedish](https://github.com/G-man3207/Kronik/wiki/Build-Brief-Original-Swedish)
wiki pages; the criteria are its checkbox lists in the milestones, the v0.1
definition of done, the later releases and the v1.0 definition of done.

- **Snapshot:** this page describes the `v0.4.0` release (2026-11-03), not
  current `main`. Current `main` is the unreleased `0.5.0-dev` line, and
  `v0.4.1` is a later release.
- **Method:** a static read of the tree — code, tests, scripts, fixtures,
  docs and ADRs — mapping each criterion to the artifacts that implement or
  prove it. No network access and no cloud, VPS, browser, KMS/HSM or
  gVisor host was used.
- **Nature of the verdicts:** they are *implementation* verdicts. They say
  whether a first-party artifact for the criterion exists in the tree and
  whether a known gap contradicts it; they do not claim that a test was
  executed or that a historical run is reproducible. Historical claims that
  are not backed by an artifact in the repository (a particular CI run, an
  external review, a paid-cloud validation) are marked **unverifiable**.

## Verdict definitions

| Verdict | Meaning in this document |
| --- | --- |
| **implemented** | A first-party code/test/script/doc artifact for the criterion exists and no known gap directly contradicts it. Not executed here. |
| **partial** | An artifact exists but is incomplete, ignored or not wired into repository CI, directly contradicted by a documented gap or stub, or requires an external environment that is not reproducible here. |
| **absent** | No artifact for the criterion exists in the tree (including criteria blocked behind an upstream dependency that the tree does not implement). |
| **deviated** | Implemented differently from the brief text, deliberately and with an ADR or design record. |
| **unverifiable** | The criterion is a historical, process or external claim with no reproducible in-repo artifact (an independent review, a fresh-agent walk, a public CI run, real cloud or VPS). |

## Summary counts

Every checkbox criterion in the brief was counted: M0–M8 contain 81 criteria,
the v0.1 definition of done contains 10, M9–M34 contain 98, and the v1.0
definition of done contains 7 — 196 criteria in total. A criterion phrased
with several sub-behaviors is one row.

| Scope | Criteria | implemented | partial | absent | deviated | unverifiable |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| v0.1 milestones M0–M8 | 81 | 75 | 4 | 0 | 1 | 1 |
| v0.1 definition of done | 10 | 8 | 0 | 0 | 0 | 2 |
| **v0.1 total (M0–M8 + DoD)** | **91** | **83** | **4** | **0** | **1** | **3** |
| Later milestones M9–M34 | 98 | 29 | 23 | 43 | 0 | 3 |
| v1.0 definition of done | 7 | 0 | 3 | 2 | 0 | 2 |
| **Grand total** | **196** | **112** | **30** | **45** | **1** | **8** |

Headline: the v0.1 surface is present in the tree. The later-milestone surface
is concentrated in M9–M15, M22, M23 (B1), M28 and partial M27–M34 work. The
cluster (M16–M19), microVM and rootless (M20–M21), connections (M24) and blob
(M25–M26) tracks have no implementation on `main`; those absences account for
41 of the 43 absent later-milestone criteria.

## Milestone classification

### v0.1 milestones (M0–M8)

| Milestone | Criteria | Verdicts | Headline |
| --- | ---: | --- | --- |
| M0 Repository and spikes | 9 | 8 implemented, 1 partial | Workspace, spikes, ADRs and release scaffolding are present; the full CI matrix is not green end to end (see M0.2). |
| M1 Durable turns on one node | 16 | 16 implemented | Log, recovery, SQL state, determinism and crash semantics are implemented and covered by tests and acceptance scripts. |
| M2 Effects and capabilities | 14 | 14 implemented | Effects, capabilities, rates, crash semantics and secret isolation are implemented and covered by tests. |
| M3 Fork, replay and behavior diff | 13 | 11 implemented, 1 partial, 1 unverifiable | Fork, replay, diff, catch-up and rollback are implemented; the 10 000-request identity replay is ignored in CI (M3.2), and the under-10-minute fresh-VPS run is a historical claim (M3.13). |
| M4 TypeScript SDK | 3 | 3 implemented | SDK, `init`/`build` and allowlist checks are present. |
| M5 Policy, API and MCP | 7 | 7 implemented | CEL policy, complete JSON API, MCP server and `--json` schemas are present. |
| M6 Operations on a VPS | 6 | 5 implemented, 1 deviated | TLS, snapshots/shipping, metrics and upgrade checks are implemented; the restore demo is a one-host simulation (M6.5). |
| M7 Foreign actors in gVisor | 5 | 5 implemented | OCI handling, `runsc` operation and recorded calls are implemented; acceptance needs a gVisor host. |
| M8 Privacy mode | 8 | 6 implemented, 2 partial | Seal/erase/reseal and subject tagging are implemented; SQL rows without `_subject` survive erasure (M8.4), and `--no-pii` forks still materialize real SQL rows (M8.7). |

### v0.1 definition of done (10 criteria)

8 implemented, 2 unverifiable:

- **Implemented:** the mdBook documentation set, identity replay for all
  examples, DST and crash-test targets, documented performance, lint/hygiene
  enforcement, ADRs and the GitHub release with static binaries, checksums and
  SBOMs.
- **Unverifiable from the tree:** M0–M8 closed with a green CI run, and the
  quickstart carried out by someone who did not write the code. Both are
  historical claims; the repository contains the workflow definitions and the
  quickstart, not a reproducible record of those runs.

### Later milestones (M9–M34)

| Milestone | Criteria | Verdicts | Headline |
| --- | ---: | --- | --- |
| M9 System proposals | 4 | 3 implemented, 1 partial | One fork, replay and diff across actor kinds are implemented; `Deployment.effective_lsn` is always written as 0 (see gaps). |
| M10 Remote control from CI | 5 | 3 implemented, 1 partial, 1 unverifiable | Remote CLI, diff summary and fork safety are implemented; the real public GitHub Actions run is open (M10.4), and the 30-minute disconnect survival has no in-repo proof. |
| M11 Guard and preview forks | 4 | 4 implemented | Watch/guard and preview forks are present and tested. |
| M12 Effect simulators | 5 | 5 implemented | Simulators, labels, determinism, sealed-value exclusion and policy control are present. |
| M13 Rollback via replay | 3 | 3 implemented | Rebase-based rollback, recovery and input accounting are tested. |
| M14 Foreign actors in forks | 3 | 3 implemented | Sandbox fork copies are covered; acceptance needs `runsc` and Docker. |
| M15 Python and Go SDKs | 2 | 2 implemented | SDKs, examples and allowlist/determinism checks are present. |
| M16 Replicated log and membership | 8 | 8 absent | No cluster crate on `main`; design only. |
| M17 Placement and relocation | 3 | 3 absent | No cluster crate or node CLI; design only. |
| M18 Cluster forks and distributed replay | 3 | 3 absent | No multi-shard replay path; data-model groundwork only. |
| M19 Rolling upgrades | 2 | 2 absent | Single-node `upgrade check` exists; no cluster rolling upgrade. |
| M20 MicroVM isolation | 3 | 1 partial, 2 absent | ABI reservation and `KVM_UNAVAILABLE` hint only; no Firecracker/vsock implementation. |
| M21 Rootless daemon | 2 | 1 partial, 1 absent | The shipped unit runs as root; outbound blocking for foreign actors is tested but no rootless or escape suite is in CI. |
| M22 WASI 0.3 and `wasi:http` | 3 | 2 implemented, 1 absent | `fetch` through the effect layer and secret headers are implemented; WASI 0.3 is blocked on the pinned Wasmtime. |
| M23 Key and secret backends | 3 | 3 partial | B1 KMS custody is implemented; external secret backends, version history and rotation remain B2–B6. |
| M24 Long-lived connections | 4 | 4 absent | No WIT interface and no inbound WebSocket path; design only. |
| M25 Streaming bodies | 5 | 5 absent | No streaming handler or blob crate; forward-compatible placeholders only. |
| M26 Blob storage for apps | 13 | 13 absent | No `kronik-blob` crate; the log format reserves reference operations. |
| M27 Web interface | 4 | 4 partial | The UI and browser tests exist but are not wired into CI. |
| M28 OpenTelemetry and audit export | 2 | 2 implemented | Traces and the verifiable audit export are implemented and tested, and the export is part of the `v0.4.0` release. |
| M29 Fleet API and enrollment | 3 | 3 partial | Enrollment, outbound control and local authority are implemented and tested; milestone criteria remain open. |
| M30 Event stream and webhooks | 2 | 2 partial | Versioned events and signed, retried webhooks exist; milestone criteria remain open. |
| M31 Security | 3 | 1 implemented, 1 absent, 1 unverifiable | Signed and reproducible releases are implemented; there are no fuzz targets, and no external security review is in the repository. |
| M32 Performance at scale | 3 | 3 partial | A single-node runner and a regression comparator exist; no cluster benchmark, no between-release enforcement on real data. |
| M33 Compatibility promise | 3 | 3 partial | The released-log corpus and contract verifier exist; the promise is not in force before v0.9. |
| M34 Documentation and drills | 3 | 1 implemented, 1 partial, 1 unverifiable | The documentation surface is checked in CI; runbooks are recorded on a single host, and a context-free agent walk has no reproducible artifact. |

### v1.0 definition of done (7 criteria)

0 implemented, 3 partial, 2 absent, 2 unverifiable: the compatibility promise,
signing/LTS policy and migration guidance are partial; "M0–M34 closed" and the
three-node thirty-day soak are absent; the external security review and
production-pilot feedback are unverifiable from the repository.

## Strongest known gaps and deviations

1. **The cluster track (M16–M19) is not implemented.** There is no
   `kronik-cluster` crate and no cluster/node CLI; only a parked design and
   provisional ADRs exist. This single absence covers 16 criteria and blocks
   the cluster parts of M27, M32 and the v1.0 definition of done.
2. **MicroVM isolation, rootless operation, connections and blobs are
   absent.** M20 has only the ABI reservation and the `KVM_UNAVAILABLE` hint;
   M21 is contradicted by the shipped systemd unit, which runs as root; M24
   has no WIT interface; M25–M26 have no blob crate (only forward-compatible
   log/ABI placeholders).
3. **SQL erasure does not cover tables without `_subject` (M8.4, partial).**
   The brief says SQL rows belong to the turn's default subject, but erasure
   deletes only rows tagged with `_subject`, so rows in tables without that
   column survive erasure in plain text. The tree implements the brief as
   written and records the gap (ADR 0005); a design decision on the
   alternative is open.
4. **`--no-pii` forks still materialize real SQL rows (M8.7, partial).**
   Values are pseudonymized and the turns are marked, but SQL changesets are
   applied unsealed, so a `--no-pii` fork's SQL state can hold real rows. The
   limitation is documented in
   [`docs/guides/privacy.md`](https://github.com/G-man3207/Kronik/blob/main/docs/guides/privacy.md).
5. **The restore demo is a one-host simulation (M6.5, deviated).**
   `demo/vps-restore.sh` runs two data directories and one bucket on one VPS
   and says so; the brief's destroyed-VPS scenario is not demonstrated.
6. **The 10 000-request identity replay is not part of the `ci` workflow
   (M3.2).** The test is marked `#[ignore]`. `scripts/acceptance-m3.sh`
   runs it with `--include-ignored`. A search for `--ignored` does not
   find that script.
7. **`Deployment.effective_lsn` is never populated (M9.2, partial).** Every
   writer stores 0, which the design defines as "its own LSN". The ordering
   guarantee is enforced by a switch gate, but a client or auditor cannot
   read the actual switch LSN from the field.
8. **External validation is missing.** No fuzz targets exist (M31.1), no
   independent security review is in the repository (M31.2), and no
   production pilot or three-node thirty-day soak exists (v1.0 DoD). KMS
   providers are verified against pinned free emulators, not production
   cloud IAM; ACME is tested against Pebble, not a public certificate
   authority.
9. **Two milestones have open criteria by their own record.** M10's
   criterion 4 needs a real public GitHub Actions run, and M22's criterion 3
   needs a pinned Wasmtime that ships WASI 0.3 as stable.
10. **Performance targets are partly unmet.** A single actor commits about
    180–210 turns/s against the brief's 1 000 turns/s target if it is read
    per actor; the M32 cluster targets have no cluster to measure. The one
    real between-release comparison (v0.1.0 → v0.3.0) failed the 10 % gate at
    +20.5 % gateway p99 and was not rerun until green.
11. **The admin UI (M27) is not in CI.** The UI, its browser tests and its
    accessibility checks exist, but no workflow runs them; the milestone
    criteria remain open.
12. **Fork cryptography is an open design question.** As the brief's effect
    table says, a fork's `crypto.hmac-sha256` or `crypto.sign-ed25519` call
    that matches no recording is computed with the production key, so code
    deployed into a fork can have arbitrary data signed. A per-grant
    `--in-forks compute|recorded` mode is proposed but not implemented.

## How to reproduce

The classification can be checked from a fresh clone with read-only commands
and the checked-in test and benchmark scripts. No external service is needed
for the static part.

```sh
git clone https://github.com/G-man3207/Kronik.git
cd Kronik
git checkout v0.4.0         # the snapshot this page describes
git rev-parse HEAD          # the checkout used for the audit
git tag --list              # v0.1.0, v0.3.0, v0.4.0 and v0.4.1 (v0.4.1 is later than this audit)
ls crates                   # no kronik-cluster, no kronik-blob
ls docs/adr                 # the decision records cited above
grep -n -- '--include-ignored' scripts/acceptance-m3.sh  # runs the ignored identity replay
```

Build and test the workspace. It needs the toolchain pinned in
`rust-toolchain.toml` and, first, the pinned Python runtime of the OIDC tests
from `CONTRIBUTING.md`: the API mutation and CLI audit tests fail without it;
they do not skip. The foreign-actor tests need root, gVisor's `runsc` and the
example images (`scripts/build-foreign-examples.sh`, with Docker) and skip
with a message without them. No `cargo test` needs S3 credentials.

```sh
python3 -m venv target/oidc-test-python
target/oidc-test-python/bin/python3 -m pip install --only-binary=:all: \
    -r scripts/requirements-oidc-tests.txt
export KRONIK_TEST_PYTHON="$PWD/target/oidc-test-python/bin/python3"
cargo build --workspace --locked
cargo test --workspace --locked --no-fail-fast
scripts/ci.sh               # CI's steps; prerequisites in CONTRIBUTING.md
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

The tests that need an external environment (gVisor foreign actors, S3
shipping and restore, ACME Pebble, KMS/provider emulators, the browser UI,
crash and DST long runs) are described in `CONTRIBUTING.md` and the scripts
themselves; they are not part of a default `cargo test` run.

## Audit limits

- **Verdict semantics.** "implemented" means the artifact exists in the tree;
  it does not mean a test was observed passing. Every verdict is subject to
  the snapshot boundary and to the documented gaps.
- **M9 `effective_lsn`.** The design defines 0 as "its own LSN", so the field
  can be read either as a documented representation convention or as a field
  that is never populated. This audit records both readings and does not
  decide between them.
- **M6 "same history".** The project reads the criterion as the state hash
  plus the source log through its applied LSN, with exactly one `restore`
  audit event after it, because a restored node appends that event. The
  brief's wording is open to a stricter reading.
- **Counting.** M9–M34 are counted from the brief's `* [ ]` checkboxes; the
  M16 count of 8 and the M1 count of 16 were verified against the brief's
  list. Extra crates that are not in the brief's layout (for example
  `kronik-keyhelper`, `kronik-metrics`, `kronik-testhost`) are implementation
  choices and are not counted as deviations.
- **No external network checks were made**, so release assets, public CI runs
  and remote URLs are unverifiable here even where the project claims them.
