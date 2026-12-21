# Build-brief compliance audit

This audit maps every acceptance criterion in Kronik's build brief to the
repository. The brief is the project's authoritative specification, maintained
as the [English](https://github.com/G-man3207/Kronik/wiki/Build-Brief) and
[Swedish](https://github.com/G-man3207/Kronik/wiki/Build-Brief-Original-Swedish)
wiki pages; the criteria are its checkbox lists in the milestones, the v0.1
definition of done, the later releases and the v1.0 definition of done.

- **Snapshot:** this page describes the `v0.6.5` release on 2026-12-04 at
  commit `be52b753` (tag `v0.6.5`), a release on the `v0.6` line with the
  cluster (M16), which the maintainers have not accepted yet. The `v0.6.0`
  audit re-read every row one by one at that release's tree and checked that
  the artifacts it cites exist there and do what it says. For `v0.6.5` the
  rows of the cluster track (M16 to M19), the v1.0 definition of done and the
  rows whose evidence changed since `v0.6.1` (M23, M26, M28, M33) were read again
  at this tree, with the hosted runs below; the other rows are carried over.
  The previous version of this page described the `v0.6.1` release.
- **Method:** a static read of the tree — code, tests, scripts, fixtures,
  docs and ADRs — mapping each criterion to the artifacts that implement or
  prove it, and a read through GitHub's API of the hosted runs the project
  cites: the `ci` run on the release commit ([run 47406525386](https://github.com/G-man3207/Kronik/actions/runs/47406525386)), the `isolation` run on
  it ([run 47406530688](https://github.com/G-man3207/Kronik/actions/runs/47406530688)) and the `nightly` run on it ([run 47406536555](https://github.com/G-man3207/Kronik/actions/runs/47406536555)), with their
  evidence artifacts. No KVM host, VPS, cloud account, KMS, HSM or browser was
  used by the auditor.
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
| v0.1 milestones M0–M8 | 81 | 78 | 2 | 0 | 1 | 0 |
| v0.1 definition of done | 10 | 7 | 0 | 0 | 1 | 2 |
| **v0.1 total (M0–M8 + DoD)** | **91** | **85** | **2** | **0** | **2** | **2** |
| Later milestones M9–M34 | 98 | 71 | 16 | 9 | 0 | 2 |
| v1.0 definition of done | 7 | 0 | 3 | 2 | 0 | 2 |
| **Grand total** | **196** | **156** | **21** | **11** | **2** | **6** |

Headline: since `v0.6.1`, the cluster is in the tree. M16's replicated log
and membership ships in `v0.6.5`, not yet accepted by the maintainers: six of
its eight criteria are implemented, with the `nightly` workflow's `cluster`
job running the eight cluster scripts against three members in containers on
the release commit, and two are partial, because their runs on real hosts
were by hand (criterion 7's VMs, criterion 8's `v0.1.0` node). M17.1 is
partial: leaderships spread by shard count, not by load. M23.1 is
implemented, since the `nightly` workflow's `kms` job ran the KMS proof on the
release commit, and so is M26.12, since tests read an erased blob after a
rebuild. M9.3 is implemented too, under the maintainers' ruling of 2026-12-05
that `Deployment.effective_lsn = 0`, the record's own LSN, is the
decision. The 9 absent later-milestone criteria are M17 (2), M18 (3), M19 (2),
WASI 0.3 (M22, 1) and fuzzing (M31, 1). The M20 and M21 proofs need KVM, root
and systemd; they ran on GitHub-hosted runners in the manual `isolation`
workflow on the release commit, not in the `ci` workflow and not on bare
metal.

### Changes since the `v0.6.1` audit

| Criterion | `v0.6.1` | Now | Why |
| --- | --- | --- | --- |
| M9.3 After `effective_lsn`, no turn starts with old code for any type in the set | partial | implemented | The maintainers ruled on 2026-12-05 that `effective_lsn = 0`, the record's own LSN, is the decision ([#1101](https://github.com/G-man3207/Kronik/issues/1101)). [ADR 0013](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0013-set-switch-gate.md)'s amendment records it on `main`. No code changed: `v0.6.5` already writes 0 and reads it as the record's LSN. |
| M10.4 GitHub PR checks and human approval | partial | implemented | On 2026-12-21 the maintainers accepted the `v0.6.5` run on two heads of a private PR and approval through the production Kronik Cloud service ([#2004](https://github.com/G-man3207/Kronik/issues/2004)). The staging node retained the approval for the exact diff and verified-through LSN after restart. The revised criterion does not require public runs or promotion on `main`. |
| M16.1–M16.6 Three nodes form a cluster; a node killed under load; messages between shards once; a two-type deployment at one epoch; logical time; a rate across three nodes | absent | implemented | The cluster was merged ([#1068](https://github.com/G-man3207/Kronik/pull/1068)) and ships in `v0.6.5`. The M16 row names the tests in CI and the scripts of the `nightly` workflow's `cluster` job, which passed on the release commit ([run 47406536555](https://github.com/G-man3207/Kronik/actions/runs/47406536555)). |
| M16.7 Partitions, clock jumps and broken disks in `kronik-sim` and on real VMs | absent | partial | The simulator's half runs in CI. On real VMs, `scripts/cluster-partition.py` and the `clock` and `disk` checks of `scripts/cluster-m16.py` passed on three VPSs on 2026-12-20 ([#2009](https://github.com/G-man3207/Kronik/issues/2009)); the criterion stays partial until the maintainers accept the runs. |
| M16.8 A v0.1 node becomes a member without its history rewritten | absent | partial | `cluster init` keeps the node's log as shard 0; a `v0.1.0` node became member 1 only by hand, and no test runs `cluster init` on a node with history. |
| M17.1 A new node gets shards until the load is within 20 % | absent | partial | Each shard's leadership moves to its preferred leader, so a member that joins gets its share of leaderships; the balance is by shard count, not load, and nothing measures the 20 % bound. |
| M23.1 The master key in a KMS, never written to disk | partial | implemented | The `nightly` workflow's `kms` job ran `scripts/e2e-keys.py` on the release commit with a static release build, against OpenBao and pinned emulators of the cloud KMSs ([#1107](https://github.com/G-man3207/Kronik/issues/1107)). |
| M26.12 An erased subject's blobs stay unreadable after `state.db` is rebuilt | partial | implemented | Tests read the erased blobs from a guest and the API after the rebuild, also blobs that only a fork's records reference ([#1114](https://github.com/G-man3207/Kronik/issues/1114)). |

The other rows are carried over from the `v0.6.1` audit; M33's row names the
corpus's newer cases, with the same verdict.

## Milestone classification

### v0.1 milestones (M0–M8)

| Milestone | Criteria | Verdicts | Headline |
| --- | ---: | --- | --- |
| M0 Repository and spikes | 9 | 9 implemented | Workspace, ADRs and release scaffolding are present; the spikes are recorded in ADRs 0001–0005 and the wiki's [Spikes](https://github.com/G-man3207/Kronik/wiki/Spikes) page, not as code in the tree. The `ci` workflow's 18 steps (fmt, clippy, keyhelper, hygiene, test, docs, book, examples, ui, ts, sdks, dst, deny, musl, foreign, s3, identity, action) passed every job on the release commit ([run 46320423367](https://github.com/G-man3207/Kronik/actions/runs/46320423367)). |
| M1 Durable turns on one node | 16 | 16 implemented | Log, recovery, SQL state, determinism and crash semantics are implemented and covered by tests and acceptance scripts. Logical time deviates from the brief's formula: the 1 ms over the log's high-water mark is added only when a process starts or becomes a shard's leader, not on every turn, so that `now-ms` does not run ahead of the wall clock under load. The maintainers ratified the deviation on 2026-12-05 ([#1097](https://github.com/G-man3207/Kronik/issues/1097); [ADR 0006](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0006-logical-time.md)). It concerns the brief's text on turn semantics, not a counted criterion. |
| M2 Effects and capabilities | 14 | 14 implemented | Effects, capabilities, rates, crash semantics and secret isolation are implemented and covered by tests. |
| M3 Fork, replay and behavior diff | 13 | 13 implemented | Fork, replay, diff, catch-up and rollback are implemented and tested. The manual `nightly` workflow's `acceptance-m3` job runs `scripts/acceptance-m3.sh`: the ignored 10 000-request identity replay (M3.2), and `demo/verify-change.sh` within its 600 s budget on a fresh hosted virtual machine, not a VPS (M3.13). |
| M4 TypeScript SDK | 3 | 3 implemented | SDK, `init`/`build` and the allowlist check are present. CI's `ts` step runs M1's e2e and acceptance, M2's relay e2e and M3's `verify-change` with the TypeScript examples (M4.2). |
| M5 Policy, API and MCP | 7 | 7 implemented | CEL policy, complete JSON API, MCP server and `--json` schemas are present. |
| M6 Operations on a VPS | 6 | 5 implemented, 1 deviated | TLS (ACME against Pebble, also in the `nightly` workflow), snapshots/shipping, metrics and upgrade checks are implemented; the destroyed-VPS demonstration passed on two VPSs on 2026-12-19 and awaits acceptance (M6.5, [#2006](https://github.com/G-man3207/Kronik/issues/2006)). |
| M7 Foreign actors in gVisor | 5 | 5 implemented | OCI handling, `runsc` operation and recorded calls are implemented; the `foreign` CI job runs them with root and `runsc`. |
| M8 Privacy mode | 8 | 6 implemented, 2 partial | Seal/erase/reseal and subject tagging are implemented. Erasure of SQL rows follows ADR 0005 §6, option B, and rows written before that decision in tables without `_subject`, or with a NULL `_subject`, survive erasure (M8.4). `--no-pii` forks pseudonymize text and blob SQL cells, but integer and real cells reach the fork unchanged ([privacy guide](https://github.com/G-man3207/Kronik/wiki/Privacy); M8.7, partial). |

### v0.1 definition of done (10 criteria)

7 implemented, 1 deviated, 2 unverifiable:

- **Implemented:** identity replay for all examples, DST and the crash test
  (the `nightly` workflow's DST jobs and `chaos`, `scripts/chaos.py`),
  documented performance, lint/hygiene enforcement, ADRs and the project
  status page, and the GitHub release with static binaries, checksums and
  SBOMs.
- **Deviated:** the mdBook documentation set. The book has the concepts, the
  CLI and WIT references, the error catalog, the operations guide, the
  security model and `AGENT_GUIDE.md`; its Quickstart and Privacy chapters
  link to wiki pages, as
  [ADR 0166](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0166-user-guides-on-the-wiki.md)
  decided.
- **Unverifiable from the tree:** M0–M8 closed with a green CI run at
  `v0.1.0`, and the quickstart carried out by someone who did not write the
  code. Both are historical claims about `v0.1.0`; the repository contains
  the workflow definitions, not a record of those runs.

### Later milestones (M9–M34)

| Milestone | Criteria | Verdicts | Headline |
| --- | ---: | --- | --- |
| M9 System proposals | 4 | 4 implemented | One fork, replay and diff across actor kinds are implemented. Every `Deployment` is written with `effective_lsn` 0, which means the record's own LSN; the maintainers ruled on 2026-12-05 that this is the decision ([#1101](https://github.com/G-man3207/Kronik/issues/1101); [ADR 0013](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0013-set-switch-gate.md)'s amendment, on `main`). The switch gate keeps every turn after that LSN from starting with old code (M9.3, `no_turn_starts_with_old_code_after_a_set_switch`), and the promote and rollback answers carry the LSN as `deployment.lsn`. |
| M10 Remote control from CI | 5 | 5 implemented | Remote CLI, diff summary and fork safety are implemented. A 30-minute replay held with `proposal wait` attached runs in the `nightly` workflow's `m10-hold` job (`scripts/acceptance-m10-hold.sh`, M10.2). The Action updated the same PR comment and posted both policy checks. A person approved the second synthetic proposal through Kronik Cloud; there was no merge or promotion ([M10.4](https://github.com/G-man3207/Kronik/issues/2004)). |
| M11 Guard and preview forks | 4 | 4 implemented | Watch/guard and preview forks are present and tested. |
| M12 Effect simulators | 5 | 5 implemented | Simulators, labels, determinism, sealed-value exclusion and policy control are present. |
| M13 Rollback via replay | 3 | 3 implemented | Rebase-based rollback, recovery and input accounting are tested. |
| M14 Foreign actors in forks | 3 | 3 implemented | Sandbox fork copies are covered; acceptance needs `runsc` and Docker (the `foreign` CI job). |
| M15 Python and Go SDKs | 2 | 2 implemented | SDKs, examples and allowlist/determinism checks are present. |
| M16 Replicated log and membership | 8 | 6 implemented, 2 partial | Ships in `v0.6.5` ([#1068](https://github.com/G-man3207/Kronik/pull/1068)) and not yet accepted by the maintainers (ADRs 0168–0181; `docs/design/m16-cluster.md`): the crate `kronik-cluster` with a Raft core of Kronik's own on its log (ADR 0168), `kronik cluster init`, `token`, `join`, `status` and `leave`, 256 shards by default with a node per led shard, outboxes between shards, a configuration barrier and a cluster-wide `--rate`. In CI's `test` step: the Raft core's seeded simulation with its planted bugs; `kronik-sim`'s Raft groups under partitions, crashes that lose or tear unsynced writes, failing fsyncs and clock jumps (`tests/cluster.rs`), and three shards' nodes under crashes, lost and duplicated calls and clock jumps of up to 30 s (`tests/shards.rs`), where every message between shards arrives once (3), no turn begins under an epoch before its barrier (4) and no actor's logical time goes back (5); the cluster-wide rate's unit tests (`crates/kronik/src/cluster.rs`, 6); and three members of the real binary with one shard (`cluster_secrets.rs`). The `nightly` workflow's `cluster` job runs the eight `scripts/cluster-*.py`, each against a cluster of its own of three members with 16 shards in containers on one runner (`scripts/cluster-docker.py`): the members form the cluster and spread its leaderships (1); members killed with `kill -9` while clients chat or counters count lose nothing that was answered, and the new leader re-runs the turns in progress from their replicated `TurnBegin`, so that a `send-now` under way answers `now unknown` and goes out at most once (2); and messages between shards arrive once through a 40 s partition of the leader of shard 0 (3). It passed on the release commit ([run 47406536555](https://github.com/G-man3207/Kronik/actions/runs/47406536555)). Those members share one kernel, clock and disk: the two-type promote (4), clocks 30 s apart (5), `--rate 2/s` (6) and the partitions, clock jumps and failing writes of criterion 7 ran on real hosts, three VMs, only by hand, so criterion 7 is partial. Criterion 8 is partial: a `v0.1.0` node became member 1 with its log's bytes unchanged only by hand; CI tests the Raft core's entries from before the cluster, not `cluster init` on a node with history, and `cluster init --shards` above 1 refuses a node whose retention deleted the start of its log (§9). With more than one shard, `rollback --by-replay` is refused ([#1071](https://github.com/G-man3207/Kronik/issues/1071)) and a fork replays shard 0's history only ([#1076](https://github.com/G-man3207/Kronik/issues/1076), M18). Shard 0's group is the metadata group (ADR 0169's amendment), a departure from a bullet of the brief, not from a counted criterion. |
| M17 Placement and relocation | 3 | 1 partial, 2 absent | Each shard's leadership moves on its own to its preferred leader, the voter that the shard's number picks (`preferred_leader` in `crates/kronik-cluster/src/member.rs`, unit-tested), so a member that joins gets its share of leaderships; the balance is by shard count, not load, every member holds every shard, and nothing measures the 20 % bound (1, partial). There is no `node drain`: `cluster leave` hands the member's leaderships over and removes it (2). `ClusterMember.labels` is in the format, but nothing sets it or places replicas by zone (3). |
| M18 Cluster forks and distributed replay | 3 | 3 absent | Forks and `kronik propose` replay shard 0's history only and say so (`warnings`, and `base.shards` in `kronik.diff/v1`; [#1076](https://github.com/G-man3207/Kronik/issues/1076)); there is no consistent cut across shards, no comparison of one node with three and no speedup measurement. |
| M19 Rolling upgrades | 2 | 2 absent | Single-node `upgrade check` exists; no cluster rolling upgrade. |
| M20 MicroVM isolation | 3 | 3 implemented (hosted runners only) | `isolation = "microvm"`: an ext4 root, a pinned Firecracker 1.17.0 and Linux 6.18.25 guest, calls over vsock, no network device, full-snapshot checkpoints and sandbox forks (ADRs 0095, 0096, accepted 2026-11-14). The refusal without KVM (`KVM_UNAVAILABLE` with the gVisor hint, nothing declared) is tested on every `ci` run by `microvm_admission.rs`, which hides the runner's `/dev/kvm` from a debug build of the daemon (`KRONIK_TEST_KVM_DEVICE`; release builds ignore it). Everything that needs KVM was proven only in the manual `isolation` workflow on GitHub-hosted Ubuntu 24.04 virtual machines with nested KVM, on the release commit ([run 46320425923](https://github.com/G-man3207/Kronik/actions/runs/46320425923), an AMD host); not on bare metal or aarch64. Opt-in; gVisor stays the default. |
| M21 Rootless daemon | 2 | 2 implemented (criterion 1 on hosted runners only) | `kronik serve --init --rootless` installs the nonroot service (ADRs 0060–0065). Criterion 1 (the v0.1 demos without root) was proven only in the manual `isolation` workflow, on hosted Ubuntu 24.04 VMs with AppArmor's user-namespace restriction active and lifted, on the release commit ([run 46320425923](https://github.com/G-man3207/Kronik/actions/runs/46320425923), AMD hosts). Criterion 2's hostile actor runs in CI's `foreign` job (`a_hostile_actor_reaches_nothing_of_the_host_or_its_neighbour`, under the root daemon, bounded); the full version, under the nonroot service, runs in the `isolation` workflow. `runsc` runs as root of a pinned user namespace rather than `runsc --rootless` (ADR 0061, a deviation the maintainers ratified on 2026-11-13; it concerns a milestone bullet, not a counted criterion). The root service stays the default. |
| M22 WASI 0.3 and `wasi:http` | 3 | 2 implemented, 1 absent | `fetch` through the effect layer and secret headers are implemented. WASI 0.3 is blocked on the pinned Wasmtime, 50.0.3: ADR 0070's amendment of 2026-11-26 names Wasmtime 51.0.0 as the point to check the gate again, by hand since the nightly gate job was removed (#456). |
| M23 Key and secret backends | 3 | 3 implemented | B1 KMS custody and B2–B6 external backends, cache and PKCS#11 helper are present. Criteria 2 and 3 are tested in CI against a fake OpenBao server with a real daemon (`crates/kronik/tests/secret_backends.rs`). Criterion 1 is tested in CI against an in-process fake KMS (`key_source/tests.rs`), and the `nightly` workflow's `kms` job runs `scripts/e2e-keys.py` with a static release build against OpenBao and pinned emulators of the cloud KMSs, and checks that no plaintext seed reaches the disk; it passed on the release commit ([run 47406536555](https://github.com/G-man3207/Kronik/actions/runs/47406536555); [#1107](https://github.com/G-man3207/Kronik/issues/1107)). CI's `keyhelper` step tests the helper's protocol with fixtures; the `nightly` workflow's `pkcs11` job runs `e2e-pkcs11.py` against SoftHSM2 and its `secret-backends` job `e2e-secrets.py`. No real cloud KMS or physical HSM was used: `--cloud` runs by hand only. |
| M24 Long-lived connections | 4 | 3 implemented, 1 partial | WebSocket and SSE (ADRs 0113–0116, `kronik:actor@0.1.1`). In CI: identity replay of a recorded session and changed frames (`kronik-fork/tests/connections.rs`), a crash after `send-now` (`kronik-sched/tests/connections.rs`, `crates/kronik/tests/kill_connections.rs`), the restart close 1012 with reconnecting clients (`crates/kronik/tests/connections.rs`), and criteria 2 and 4 end to end with `chat-ts` in the `ts` step (`scripts/acceptance-m24.sh replay` and `restart`). Criterion 1 is defined on the test VPS: `scripts/acceptance-m24.sh load` exists, and no workflow runs it. After [seven p99 misses on 2026-11-29](https://github.com/G-man3207/Kronik/issues/1012), [17 of 18 runs on three shared cloud VMs passed on 2026-12-20](https://github.com/G-man3207/Kronik/blob/main/docs/perf.md#m24-on-shared-cloud-cpus-2026-12-20). All met the latency limits, but `v0.6.5` missed the memory growth limit once. The test VPS itself has not run it. |
| M25 Streaming bodies | 5 | 5 implemented (the brief's sizes on the test machine only) | ADRs 0117–0122. `crates/kronik/tests/blobs_streaming.rs` runs a real `kronik serve` with constant memory checked by peak RSS: an upload as a handle with hash and size (1), a fetched PDF streamed to the blob store and replayed by a fork to the same hash (2), only the hash in the log above the threshold and the same bytes read in replay (3), and a streamed response (4); CI runs them at scaled sizes (8/80 MB, 4/40 MB, 12/120 MB). The brief's sizes (300 MB, 40 MB, 1 GB) ran only on the project's test machine with a musl release build (`KRONIK_M25_FULL=1`, `scripts/acceptance-m25.sh`; with `v0.6.0`'s candidate, growth at most 1.0 MiB, `docs/perf.md`). `BLOB_NOT_HELD` for a hash from an earlier turn (5): `crates/kronik-sched/tests/blobs.rs`. |
| M26 Blob storage for apps | 13 | 13 implemented | `media-ts` stores and fetches blobs, and CI's `identity` step replays it with an empty diff (1). In CI: authorization through `message.blobs` only (2) and bytes in state keeping nothing (10) in `kronik-sched/tests/blob_holds.rs`; crashes before commit after `release` (3) and `retain` (4), after the blob's fsync (8) and after the record before the edge, also with `state.db` deleted (9), killing a real daemon in `kronik/tests/blobs_kill.rs`; roots of forks, snapshots and retained records, and collection after the window (5) in `blob_gc.rs`; a timer that outlives the window, at a scaled window of seconds (6), in `blob_holds.rs` and `kronik/tests/blobs.rs`; a replay in progress keeping what it reads (7) in `kronik-fork/tests/blobs.rs`; the dry run's exact set with reasons (11) in `blob_holds.rs` and the CLI in `blobs_cli.rs`; `restore` of a timer-only blob after compaction (13) in `kronik/tests/blobs.rs` and `kronik-ship/tests/blobs.rs`, against S3 in CI's `s3` step. DST's `blobs` scenario covers the crash points. Erasure (12) deletes a subject's blob files and index rows in main and in fork spaces (`blob_erasure.rs`); `erasing_a_subject_erases_its_blobs` (`kronik/tests/privacy_mode.rs`, a real daemon with privacy mode on and off) then reads the subject's blobs as erased from a guest and the API, before and after the collector's pass and once `state.db` has been rebuilt from the log, and `an_erasure_deletes_the_blobs_that_only_a_forks_records_reference` (`kronik-fork/tests/blobs.rs`) erases a subject whose blobs only a fork's records reference ([#1114](https://github.com/G-man3207/Kronik/issues/1114)). |
| M27 Web interface | 4 | 4 implemented | Shipped in `v0.6.0` and accepted by the maintainers on a single node on 2026-11-29. The `nightly` workflow's `ui-oidc` job runs the browser acceptance with Playwright and axe-core (`scripts/e2e-ui-oidc.py`, with a synthetic OIDC provider, through `scripts/e2e-ui-oidc-sandbox.sh`) up to the cluster gate, which needs a cluster of three members; sign-in and an approval through a real provider (Dex) were checked separately. CI's `ui` step runs three narrower browser scripts (`test-ui-session-retry.cjs`, `test-ui-paging-focus.cjs`, `test-ui-proposal-view.cjs`). |
| M28 OpenTelemetry and audit export | 2 | 2 implemented | The exported audit log is compared with the log's records in CI (M28.2). A call through three actors arrives as one connected trace at an in-process OTLP receiver in CI (`a_call_through_three_actors_reaches_an_otlp_receiver_as_one_trace`), and in Jaeger in the `nightly` workflow's `otel-jaeger` job (`scripts/jaeger.sh`, `demo/vps-otel.sh`; M28.1). On the `v0.6.5` release commit that job failed on both of its attempts ([run 47406536555](https://github.com/G-man3207/Kronik/actions/runs/47406536555)): in the trace that carries a caller's `traceparent`, Jaeger marked a span of zero length with a warning, which the script refuses; the trace without one passed every check. A callee's span gets zero length when `clamp` moves it wholly into one edge of its caller's call effect, as it can since `v0.4.0` ([#1156](https://github.com/G-man3207/Kronik/issues/1156)); it stays in its trace, so the criterion holds, and the job has failed on it before (2026-12-03). |
| M29 Fleet API and enrollment | 3 | 3 partial | Enrollment, outbound control and local authority are implemented and unit-tested; their end-to-end script (`scripts/e2e-fleet.py`) runs in no workflow, and the member-only parts were removed (ADR 0162). |
| M30 Event stream and webhooks | 2 | 2 partial | Versioned events and signed, retried webhooks exist and are unit-tested; their end-to-end script (`scripts/e2e-events.py`) runs in no workflow, and the member-only parts were removed (ADR 0162). |
| M31 Security | 3 | 1 implemented, 1 absent, 1 unverifiable | Signed and reproducible releases are implemented; there are no fuzz targets; no external security review exists (an internal review of the isolation work on 2026-11-14 is not one). |
| M32 Performance at scale | 3 | 3 partial | A single-node runner and a regression comparator (`scripts/check-performance.py`, unit-tested in CI) exist; no cluster benchmark. A comparison of `v0.5.0` with `v0.6.0`'s candidate, run by hand, passed (`docs/perf.md`); no workflow compares real measurements between releases. |
| M33 Compatibility promise | 3 | 3 partial | The released-log corpus (`v0.1.0` to `v0.6.1`; the `v0.6.5` case follows the release) and its verifier run in CI; the promise is not in force before v0.9. |
| M34 Documentation and drills | 3 | 1 implemented, 1 partial, 1 unverifiable | The documentation surface is checked in CI. The `nightly` workflow's `runbook-drills` job runs the backup and restore, crash recovery and credential rotation drills on one host (`scripts/runbook-drills.py`), not node loss, and there is no upgrade drill; a context-free agent walk has no reproducible artifact. |

### v1.0 definition of done (7 criteria)

0 implemented, 3 partial, 2 absent, 2 unverifiable: the compatibility
promise, signed releases with an LTS policy and advisories (releases are
signed and one security advisory is published; `SECURITY.md` supports only
the latest `v0.x` release and `main`, and there is no LTS policy), and the
quickstart with migration guides (a single-node quickstart, and upgrade
sections for `v0.5.0`, `v0.4.1` and `v0.3.0` or older in the operations
guide; no cluster quickstart) are partial; "M0–M34 closed" and the three-node
thirty-day soak (a cluster ships since `v0.6.5`; no soak has run) are absent;
the external security review and
production-pilot feedback are unverifiable from the repository.

## Work on branches

Nothing in the brief's milestones is on a branch in this release. The isolation
proofs of M20 and M21 ran on the release commit in the manual `isolation`
workflow ([run 47406530688](https://github.com/G-man3207/Kronik/actions/runs/47406530688)), as they did on `v0.6.0`'s in the run that the M20 and
M21 rows cite.

## Strongest known gaps and deviations

1. **The cluster is new, not accepted, and proven partly by hand
   (M16–M19).** M16 ships in `v0.6.5`; the maintainers have not accepted it.
   Its criterion 7's half on real VMs and
   its criterion 8 ran by hand only, and the `nightly` workflow's `cluster`
   job runs its members in containers on one runner, which share one kernel,
   clock and disk. With more than one shard, `rollback --by-replay` is
   refused ([#1071](https://github.com/G-man3207/Kronik/issues/1071)) and forks replay shard 0's history only
   ([#1076](https://github.com/G-man3207/Kronik/issues/1076)). `kronik cluster init`, `join` and `leave` take no
   `--reason` and have no `--dry-run` (I12); the maintainers decided on
   2026-12-08 that they get both before M16 is accepted
   ([#1196](https://github.com/G-man3207/Kronik/issues/1196)). Placement by load and zone, `node drain`, distributed
   replay and rolling upgrades (M17–M19) are not implemented: 7 absent
   criteria and M17.1 partial. The cluster parts of M32 and the v1.0
   definition of done stay open.
2. **The isolation proofs ran only on hosted virtual machines.** Every M20
   criterion that needs KVM and M21's demos without root were proven in the
   manual `isolation` workflow on GitHub-hosted Ubuntu 24.04 runners, which
   are virtual machines with nested KVM: [run 46320425923](https://github.com/G-man3207/Kronik/actions/runs/46320425923) on the release commit,
   M20 on an AMD host and M21 on AMD hosts, once with AppArmor's restriction
   on unprivileged user namespaces active and once with it lifted. The drivers
   had stopped compiling after `v0.5.0` without anyone noticing, because only
   this workflow built them; #1016 fixed them and made CI's `clippy` step build
   them (#1015). The
   microVM level has not run on bare metal or aarch64; the nonroot service
   has not run on another distribution. Known limits that the docs state: the
   VMM runs as the daemon's own user under Kronik's own jail (not
   Firecracker's jailer), and every sandbox fork of a microVM actor resumes
   the same snapshot, so in-memory state repeats across forks.
3. **SQL erasure leaves old rows (M8.4, partial).** ADR 0005 §6 (option B)
   refuses a subject turn's write to a table without `_subject`
   (`subjects/table-without-subject`), so new rows of a subject are erased.
   Rows written before that decision, or with a NULL `_subject`, belong to
   nobody and survive erasure. Since `v0.6.0`, an erasure that would delete a
   row that another subject's row references is refused with
   `ERASURE_BLOCKED` (ADR 0159).
4. **`--no-pii` forks pass numbers through (M8.7, partial).** Text and blob
   SQL cells are pseudonymized; integer and real cells reach the fork's guest
   unchanged. The [privacy guide](https://github.com/G-man3207/Kronik/wiki/Privacy) says to store numeric
   personal data as `TEXT`.
5. **The destroyed-VPS demonstration awaits acceptance (M6.5, deviated).**
   `demo/vps-restore.sh` ran two data directories and one bucket on one
   machine, and still does without `--hosts`. With `--hosts` it loses the
   source on one machine and restores on another, and it passed that way on
   two VPSs on 2026-12-19 with a release build of `b51fc83a`
   ([#2006](https://github.com/G-man3207/Kronik/issues/2006);
   [project status](https://github.com/G-man3207/Kronik/wiki/Project-status)).
   The source's daemon and directory were deleted, not the VPS. The
   criterion stays counted as deviated until a maintainer accepts the run.
6. **External validation is missing.** No fuzz targets exist (M31.1), no
   independent security review exists (M31.2), and no production pilot or
   three-node thirty-day soak exists (v1.0 DoD). KMS providers, secret
   backends and the PKCS#11 helper are exercised against pinned emulators and
   SoftHSM2 (the `nightly` workflow's `pkcs11` job runs the PKCS#11 proof,
   [#1035](https://github.com/G-man3207/Kronik/pull/1035)), not against production cloud IAM or a
   physical HSM; ACME is tested against Pebble, not a public certificate
   authority.
7. **Criteria open by their own record.** M22's criterion 3 needs a pinned Wasmtime that
    ships WASI 0.3 as stable, and M24's criterion 1 needs the run on the test
    VPS that the brief names. The [shared-cloud comparison](https://github.com/G-man3207/Kronik/issues/1018)
    met the latency limits in every run but missed the memory growth
    limit once; it was not a dedicated-CPU test.
8. **Performance targets.** The brief's 1 000 turns/s target is met across
    actors, not per actor (ADR 0111); no benchmark has measured the M32
    cluster targets on a cluster; no workflow compares real measurements
    between releases. Two
    comparisons were run by hand: `v0.1.0` → `v0.3.0` failed the 10 % gate at
    +20.5 % gateway p99 and was not rerun until green, and `v0.5.0` against
    `v0.6.0`'s candidate passed both pairs after ADR 0165 removed a +44 %
    snapshot regression of the first candidate (`docs/perf.md`,
    [performance evidence](https://github.com/G-man3207/Kronik/wiki/Performance-evidence)).
    The replay target of 20x real time is checked on the gate machine since
    [ADR 0167](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0167-replay-target-on-the-gate-machine.md):
    47.2x to 62.1x both on the production path on 2026-11-30. The test
    machine stays as the floor at 13.2x to 14.3x both
    ([#611](https://github.com/G-man3207/Kronik/issues/611)).
9. **Two book chapters point to the wiki (v0.1 DoD, deviated).** The
    Quickstart and Privacy chapters (`docs/guides/quickstart.md`,
    `privacy.md`) only link to wiki pages since #615;
    [ADR 0166](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0166-user-guides-on-the-wiki.md)
    keeps them there and records the departure
    ([#1022](https://github.com/G-man3207/Kronik/issues/1022)).

Resolved since the `v0.6.1` audit: an erased blob reads as erased after a
rebuild in CI (M26.12, [#1114](https://github.com/G-man3207/Kronik/issues/1114)), the KMS proof runs in the manual
`nightly` workflow (M23.1), and the maintainers ruled on 2026-12-05 that
`Deployment.effective_lsn = 0`, the record's own LSN, is the decision (M9.3,
[#1101](https://github.com/G-man3207/Kronik/issues/1101)). The cluster's first milestone ships (M16), with
the gaps of item 1.

## How to reproduce

The classification can be checked from a fresh clone with read-only commands
and the checked-in test scripts. No external service is needed for the static
part.

```sh
git clone https://github.com/G-man3207/Kronik.git
cd Kronik
git checkout v0.6.5          # the release this page describes (be52b753)
ls crates                   # kronik-cluster is M16's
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

M16's scripts run against three members in containers on one machine, as
the `nightly` workflow's `cluster` job runs them (root and Docker):

```sh
cargo build --release -p kronik
sudo python3 scripts/cluster-docker.py --bin target/release/kronik --out /var/tmp/kronik-cluster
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
- **Author of the isolation rows.** The M20 and M21 rows were first written
  by the agent that implemented most of that work; this re-read checked their
  artifacts and runs at the release, not the proofs' design.
- **Re-read, not re-derived.** Every row was re-read at a release's tree
  (all of them at `v0.6.0`, and since then those the snapshot names) and its
  cited artifacts checked; a row whose evidence held was not derived again
  from the brief's intent.
- **Hosted runner as VPS.** M3.13 counts a fresh GitHub-hosted virtual
  machine as the brief's fresh VPS.
- **M9 `effective_lsn`.** The design defines 0 as "its own LSN". Until
  2026-12-05 the field could be read either as a documented representation
  convention or as a field that is never populated, and this audit did not
  decide between them. The maintainers ruled for the first reading
  ([#1101](https://github.com/G-man3207/Kronik/issues/1101), ADR 0013's amendment), and this audit
  counts M9.3 under it.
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
