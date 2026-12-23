# Project status

Kronik is in beta. It is not ready for production, and interfaces may still
change between releases. [`v0.7.1`](https://github.com/G-man3207/Kronik/releases/tag/v0.7.1)
is the latest release. It fixes the four known issues in `v0.7.0`, the
brief's "Controllable from outside" release. Before upgrading, read the
[SQL backup and gateway instructions](Upgrade#from-v070-to-v071).
The maintainers accepted fleet control (M29), the event stream with webhooks
(M30) and the cluster (M16) on three VPSs on 2026-12-21. Placement by load and
zones (M17), cluster-wide forks and promotes (M18) and `kronik upgrade roll`
(M19) have shipped but are not accepted. The `main` branch is the unreleased
`0.8.0-dev` line.

**Wasmtime security patches (2026-12-18).** `v0.6.5` and earlier releases
ship Wasmtime 50.0.3 or older.
[#1169](https://github.com/G-man3207/Kronik/issues/1169) and
[#2023](https://github.com/G-man3207/Kronik/issues/2023) update the engine
to 50.0.5, which `v0.7.0` and `v0.7.1` ship. The published archives of
earlier releases are not replaced. Upgrade to `v0.7.1` for the fixes.

## Releases

| Release | Contents |
| --- | --- |
| [`v0.1.0`](https://github.com/G-man3207/Kronik/releases/tag/v0.1.0) | Durable turns, effects and capabilities, fork, replay and behavior diff with policy and approvals, proposals that span several actors, the TypeScript and Rust SDKs, the JSON API and MCP server, operations on a VPS, foreign actors in gVisor, privacy mode |
| [`v0.3.0`](https://github.com/G-man3207/Kronik/releases/tag/v0.3.0) | Python and Go SDKs, the CLI against a remote API, watch and preview forks, effect simulators, rollback via replay, foreign actors copied into forks |
| [`v0.4.0`](https://github.com/G-man3207/Kronik/releases/tag/v0.4.0) | Standard `fetch` through `wasi:http`, OpenTelemetry traces with a complete verifiable audit export, KMS-wrapped master key (OpenBao/AWS/GCP/Azure), Wasmtime 50.0.1, and crash-path hardening: atomic secret-catalogue publication, paced rate windows, restart-safe custody |
| [`v0.4.1`](https://github.com/G-man3207/Kronik/releases/tag/v0.4.1) | Patch release: `kronik restore` validates the manifest paths and the component names it takes from the snapshot bucket; restarts no longer grow with the log, nor stop on one whose retention compacted past an idle SQL actor; erasure no longer strands scrubbed reads at 503; the audit export and its followers recover at once from an overtaking configuration commit. Engine `kronik-0.4.1+wasmtime-50.0.1` |
| [`v0.5.0`](https://github.com/G-man3207/Kronik/releases/tag/v0.5.0) | Long-lived connections (WebSocket, SSE, `send-now`, replay and diff, the four SDKs and `chat-ts`), streaming request and response bodies, app blob storage (holds, a collector, shipping and restore, erasure and reseal, the four SDKs and `media-ts`), external secret backends, the nonroot daemon and the microVM level opt-in, and durability fixes across the log, snapshots and reseal. WIT `kronik:actor@0.1.1`; engine `kronik-0.5.0+wasmtime-50.0.1` |
| [`v0.6.0`](https://github.com/G-man3207/Kronik/releases/tag/v0.6.0) | The admin web interface (M27, on a single node: OIDC sign-in, approvals with the verified identity, a diff view that respects `pii:read`, WCAG 2.2 AA), and hardening of privacy and erasure, forks and proposals, durability and replay speed (prepared statements, #611). The fetch gate refuses explicit ports and cleartext secret headers beyond loopback (#269). WIT `kronik:actor@0.1.1`; engine `kronik-0.6.0+wasmtime-50.0.3` |
| [`v0.6.1`](https://github.com/G-man3207/Kronik/releases/tag/v0.6.1) | Patch release: `serve --init` refuses a binary that its service's sandbox would hide; reads that remove secret values keep serving while the secret inventory rebuilds; an event webhook stream no longer stops on `disclosure_conflict`; the CLI says why it refuses root an API socket; an orderly stop logs no warning; the fleet proof runs on Docker 26. Continuous replay is about 11 % faster, and M3's replay target is checked on the gate machine (ADR 0167). Engine `kronik-0.6.1+wasmtime-50.0.3` |
| [`v0.6.5`](https://github.com/G-man3207/Kronik/releases/tag/v0.6.5) | The cluster (M16, accepted in `v0.7.0`): `kronik cluster init`, `token`, `join`, `status` and `leave`; a Raft core of Kronik's own on its log; shards with outboxes between them, a configuration barrier and a cluster-wide `--rate`; secrets, privacy mode and erasure, snapshots and retention, connections, blobs and API tokens on every shard. Fixes: an erasure that could leave a node that did not start, retention that deleted segments the bucket lacked, no repair for a missing built-in secret version (`kronik secret restore`), a replay difference from `pollable.ready`, reads of an erased subject's blobs, a PKCS#11 helper that outlived `kronik`. A start certifies the secret inventory with one read of the log. Numbered between `v0.6` and `v0.7`, whose M29 and M30 are not closed. Engine `kronik-0.6.5+wasmtime-50.0.3` |
| [`v0.7.0`](https://github.com/G-man3207/Kronik/releases/tag/v0.7.0) | "Controllable from outside": fleet control (M29: an installation enrolls with a controller over mTLS and takes commands over a connection it opens itself, so it can sit behind NAT, through the same scopes, policy and audit as a local operator's) and the event stream (M30: operational records on `GET /v1/events`, SSE, WebSocket, `kronik events tail` and signed, retried webhooks that keep their event IDs when shard 0's leader changes). The maintainers accepted M29, M30 and the cluster (M16) on three VPSs on 2026-12-21. Shipped, not accepted: placement by load and failure zones and `kronik node drain` (M17), cluster-wide forks and promotes (M18), `kronik upgrade roll` with a check of every shard (M19). `serve --init` installs the nonroot service; existing root services stay as they are. Data of `v0.6.5` needs `kronik upgrade check`, and a `v0.6.5` cluster changes all its members at once. Log format v1 with the new record `CallReceipt`; WIT `kronik:actor@0.1.1`; API `/v1` gains no operation, only the error codes `APPROVAL_DIFF_MISMATCH`, `HTTP_HOST_REFUSED` and `METHOD_NOT_ALLOWED`. Wasmtime 50.0.5; engine `kronik-0.7.0+wasmtime-50.0.5` |
| [`v0.7.1`](https://github.com/G-man3207/Kronik/releases/tag/v0.7.1) | Patch release: orderly shutdown on every cluster member, replay retries, promotion focus, snapshot shipping and privacy fixes. SQL database filenames now use the full actor digest. Browser WebSockets check the origin. Log v1, WIT `kronik:actor@0.1.1`, engine `kronik-0.7.1+wasmtime-50.0.5`. |

`v0.7.1`, `v0.7.0`, `v0.6.5`, `v0.6.1`, `v0.6.0`, `v0.5.0`, `v0.4.1` and `v0.4.0` ship static musl archives for x86_64 and aarch64 with
`install.sh`, `SHA256SUMS`, CycloneDX SBOMs and two-build byte-equality evidence
(`reproducibility.json`); `install.sh` verifies each archive's attestation and
refuses unsigned ones. The historical `v0.1.0` and `v0.3.0` releases are
unsigned, and current consumers intentionally refuse their archives. Each
release changes the engine id, so data written by an earlier release needs a
passing `kronik upgrade check` with the new binary before the first start.

Before its tag, the `v0.7.1` release commit (`ea375e41`) passed all eight
[hosted CI jobs](https://github.com/G-man3207/Kronik/actions/runs/51300102563)
and the [upgrade drills from the published v0.7.0](https://github.com/G-man3207/Kronik/issues/2494#issuecomment-7987681228).
The single node checked 49 inputs and 56 turns. On three VPSs the roll
completed all 18 steps on six shards with 154 concurrent writes committed
exactly once. All three members handled SIGTERM and exited 0 in two
simultaneous stops; one reported a shutdown snapshot failure both times.
Continuous replay agreed. An extra [distributed isolated replay](https://github.com/G-man3207/Kronik/issues/2494#issuecomment-7985180833)
across two SQL actors' first writes reported two divergent consequences on
both `v0.7.0` and the first candidate, without a response change.
The [release build](https://github.com/G-man3207/Kronik/actions/runs/51310330934)
included the optional key helper. The 12 published assets matched the draft;
the checksums, attestations and installation passed.

Before its tag, the `v0.7.0` release commit (`db6366ff`) passed the hosted
`ci` workflow ([run 51009536191](https://github.com/G-man3207/Kronik/actions/runs/51009536191)). Every job of the hosted `nightly` and `isolation`
workflows passed on `6d6fd85d` ([run 50932204191](https://github.com/G-man3207/Kronik/actions/runs/50932204191), [run 50932208248](https://github.com/G-man3207/Kronik/actions/runs/50932208248)),
which differs from the release commit only in two test files that neither
workflow runs. A local release build of either commit gives the same bytes.
That x86_64 glibc build, not the published musl archive (SHA-256
`e0fc29111e448b6b2a0cbbdaba57fb6fb3eb3f918e846a65c44485d6c90e38d6`,
`kronik 0.7.0`, engine `kronik-0.7.0+wasmtime-50.0.5`) passed the upgrade
drill from data that the published `v0.6.5` wrote, each start after that
binary's own `kronik upgrade check`: a single node to `v0.7.0`, back to
`v0.6.5` and forward again, and a cluster of three members with 16 shards,
where `kronik upgrade roll` and `kronik node drain` refused a `v0.6.5`
member without changing anything and changing all members at once worked
([Upgrading from v0.6.5](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md#upgrading-from-v065)).
With one member on each of three VPSs and 16 shards, on 2026-12-21 and
2026-12-22, the same binary passed `scripts/cluster-m16.py` with its
default checks (distribution, failover, rate, and epoch: two switches with
gaps of 431 and 195 ms), its clock check and its disk check; the partition,
slow-call, failover, lists, secrets, connections, retention, privacy and
leave scripts; and the fleet and webhook drill: the 167 events acknowledged
before the leader of shard 0 was killed were sent again with the same IDs,
the 15 pending deliveries arrived from the new leader, with no gap, and
revoked fleet credentials answered 401. On one machine it passed
`scripts/e2e-events.py`, `scripts/e2e-fleet.py`, `scripts/e2e-secrets.py`
(OpenBao, OpenBao AppRole and the AWS, GCP and Azure emulators) and
`scripts/chaos-retention.py` (60 cycles). The maintainers accepted M16, M29
and M30 on 2026-12-21 on the same drills with an earlier build of the
release branch ([#2406](https://github.com/G-man3207/Kronik/issues/2406)).

Before its tag, the `v0.6.5` release commit passed the hosted `ci` and
`isolation` workflows ([run 47406525386](https://github.com/G-man3207/Kronik/actions/runs/47406525386), [run 47406530688](https://github.com/G-man3207/Kronik/actions/runs/47406530688)) and every job of the
`nightly` workflow ([run 47406536555](https://github.com/G-man3207/Kronik/actions/runs/47406536555)) but `otel-jaeger`, which failed on both
of its attempts: Jaeger marked a span of zero length with a warning, a fault
in the code since `v0.4.0` ([#1156](https://github.com/G-man3207/Kronik/issues/1156)).
The `nightly` run's new `cluster` job ran the eight `scripts/cluster-*.py`,
each against three members with 16 shards in containers on one runner. A
build of it passed an upgrade drill on data that the published `v0.6.1`
wrote with privacy mode on, on a daemon in a scratch directory rather than a
root service: to `v0.6.5`, back to `v0.6.1` and to `v0.6.5` again, each
after that binary's own `kronik upgrade check`, with identity replays in both
modes, a timer of `v0.6.1` that fired on `v0.6.5`, and an erasure on
`v0.6.5` that removed one subject's values that both releases wrote and kept
another's. The release workflow ([run 47411926259](https://github.com/G-man3207/Kronik/actions/runs/47411926259)) built the archives
twice with equal bytes, attested them, and installed the x86_64 ones in a
clean container and the aarch64 one on an arm64 runner before it made the
draft.

Before its tag, the `v0.6.1` release commit passed the hosted `ci`,
`isolation` and `nightly` workflows ([run 46387456929](https://github.com/G-man3207/Kronik/actions/runs/46387456929),
[run 46387461421](https://github.com/G-man3207/Kronik/actions/runs/46387461421), [run 46387619285](https://github.com/G-man3207/Kronik/actions/runs/46387619285)),
and a build of it passed an upgrade drill on a root service whose data `v0.6.0`
wrote, with privacy mode on: to `v0.6.1`, back to `v0.6.0` and to `v0.6.1`
again, each after that binary's own `kronik upgrade check`. After its
publication, the published `v0.6.1` passed these checks on clean hosts
(2026-11-30): the release workflow's own check of `install.sh` in a clean
container, and `scripts/e2e-install.sh` with gVisor (root from `file://`, a
user through `curl | sh`, corrupted and unsigned archives refused with the
existing binary kept); the twelve steps of the [Quickstart](Quickstart),
with the page's own commands, in a fresh Ubuntu 24.04 container; the
TypeScript examples through the M1 to M3 acceptance commands; and
`scripts/s3.sh scripts/jaeger.sh demo/vps-otel.sh`, a connected trace in
Jaeger and a complete audit export to S3. The PKCS#11 proof
`scripts/e2e-pkcs11.py` passed with the release's musl `kronik` and glibc
`kronik-keyhelper` asset (all 9 checks), and the M27 browser acceptance
with the published binary (1,264 checks up to the cluster gate).
On 2026-12-04 the published `v0.6.1` also passed an upgrade drill from data
that the published `v0.5.0` wrote, the last release on Wasmtime 50.0.1: a root
service with privacy mode on, turns of each kind, forks and proposals, SQL
actors, blobs and connections. Its `kronik upgrade check` passed with 50 root
inputs and 56 turns (7 unverifiable, those that met an erased subject's data),
the start appended one engine upgrade and a second start none, and identity
replays in both modes showed no change ([ADR 0001](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0001-wasmtime-determinism.md),
amendment of 2026-12-04).

There is no `v0.2.0` tag. Its milestones shipped in `v0.3.0`.

## Milestones

The milestone order and acceptance criteria are defined in the
[build brief](https://github.com/G-man3207/Kronik/wiki/Build-Brief).
M0–M16, M20, M21, M22 (except criterion 3), M23, M24 (except the test-VPS
load), M25, M26, M27 (on a single node), M28, M29 and M30 are in the `v0.7.0` tree; the maintainers accepted M16, M29 and M30 on 2026-12-21. M17–M19 ship in `v0.7.0` but are not accepted. The evidence is mapped
criterion by criterion in the
[compliance audit](https://github.com/G-man3207/Kronik/wiki/Compliance-audit).

| Milestone | Area | State |
| --- | --- | --- |
| M0 | Repository and spikes | done (before the public history; no tag) |
| M1 | Durable turns on one node | done (`v0.1.0`) |
| M2 | Effects and capabilities | done (`v0.1.0`) |
| M3 | Fork, replay and behavior diff | done (`v0.1.0`) |
| M4 | TypeScript SDK | done (`v0.1.0`) |
| M5 | Policy, API and MCP | done (`v0.1.0`) |
| M6 | Operations on a VPS | done (`v0.1.0`) except the destroyed-VPS demonstration, which passed on two VPSs on 2026-12-19 and awaits the maintainers' acceptance ([#2006](https://github.com/G-man3207/Kronik/issues/2006)) |
| M7 | Foreign actors in gVisor | done (`v0.1.0`) |
| M8 | Privacy mode | done (`v0.1.0`) |
| M9 | System proposals | done (`v0.3.0`) |
| M10 | Remote control from CI | done ([criterion 4](https://github.com/G-man3207/Kronik/issues/2004) accepted 2026-12-21) |
| M11 | Guard after promote and preview forks | done (`v0.3.0`) |
| M12 | Effect simulators | done (`v0.3.0`) |
| M13 | Rollback via replay | done (`v0.3.0`) |
| M14 | Foreign actors in forks | done (`v0.3.0`) |
| M15 | Python and Go SDKs | done (`v0.3.0`) |
| M22 | WASI 0.3 and `wasi:http` | done except criterion 3 |
| M23 | Key and secret backends | B1 in `v0.4.0`; B2–B6 in `v0.5.0`, with the limits in the B2–B6 row |
| M20 | MicroVM isolation (Firecracker) | shipped in `v0.5.0`, **opt-in**; accepted by the maintainers on 2026-11-14 ([ADRs 0095–0096](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0095-pinned-firecracker-guest.md)). Proofs passed in `isolation.yml` on 2026-11-14 on GitHub-hosted Ubuntu 24.04 VMs with nested KVM, on AMD hosts and on Intel hosts ([ADR 0095](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0095-pinned-firecracker-guest.md) lists the runs). Not yet run on bare metal or aarch64. gVisor stays the default; without `/dev/kvm` an add answers `KVM_UNAVAILABLE` |
| M21 | Rootless daemon | shipped in `v0.5.0`, **opt-in** (`serve --init --rootless`; ADRs 0060–0065). Proofs passed on GitHub-hosted Ubuntu 24.04. From `v0.7.0`, `serve --init` installs the nonroot service and `serve --init --root` the root one; an upgrade leaves an existing root service as it is |
| M23 B2–B6 | External secret backends, cache, outages, PKCS#11 helper | shipped in `v0.5.0`. Checked against OpenBao, moto, GCP/Azure emulators and SoftHSM2, not against real clouds. The PKCS#11 proof passed with the `v0.6.1` release artifacts on a clean Debian 13 host on 2026-11-30, and the `nightly` workflow's `pkcs11` job runs it ([#1035](https://github.com/G-man3207/Kronik/pull/1035)) |
| M24 | Long-lived connections (WebSocket, SSE) | shipped in `v0.5.0` (WIT `kronik:actor@0.1.1`). Criteria 2–4 pass in tests. Criterion 1 (1,000 clients): [17 of 18 runs passed on three shared cloud VMs on 2026-12-20](https://github.com/G-man3207/Kronik/blob/main/docs/perf.md#m24-on-shared-cloud-cpus-2026-12-20). All met the 250 ms p99; `v0.5.0` passed 9/9, `v0.6.5` 8/9 (one `VmRSS` increase of 10.47 %, limit < 10 %). Not a clean pass or a run on dedicated CPUs or the brief's test VPS. No workflow runs `scripts/acceptance-m24.sh load` |
| M25–M26 | Streaming bodies and app blob storage | shipped in `v0.5.0`. Constant-memory runs at the brief's sizes passed on two CPUs (+1.6 MiB for a 300 MB upload, +1.4 MiB for a 1 GB response), not on the test VPS. Blob shipping is tested against directory buckets and a local S3 server |
| M27 | Admin web interface | accepted on a single node by the maintainers on 2026-11-29 (`v0.6.0`). The `v0.6.1` release binary passes the browser acceptance `scripts/e2e-ui-oidc.py` with its synthetic OIDC provider (1,264 checks: OpenAPI operations only, OIDC sign-in and an `Approval` with the verified identity, `pii:read` in the diff view, WCAG 2.2 AA) up to its final cluster gate, which needs M16; the cluster status view shows a standalone node. Sign-in and an approval through a real OIDC provider (Dex) were checked separately. The `nightly` workflow's `ui-oidc` job runs the browser acceptance up to the cluster gate, through `scripts/e2e-ui-oidc-sandbox.sh` ([#1051](https://github.com/G-man3207/Kronik/pull/1051)), and passed on the `v0.6.1` release commit. What the cluster gate may require is decided ([#2008](https://github.com/G-man3207/Kronik/issues/2008), below), and the gate passed against three members on three VPSs on 2026-12-20 (`e2e-ui-oidc.py --cluster-only`, [#2131](https://github.com/G-man3207/Kronik/pull/2131)); the maintainers have not accepted M27 on a cluster |
| M28 | OpenTelemetry and audit export | done (`v0.4.0`) |
| M16 | Cluster: replicated log, membership and shards | accepted by the maintainers on three VPSs on 2026-12-21 (`v0.7.0`, [#2406](https://github.com/G-man3207/Kronik/issues/2406)); merged into `main` ([#1068](https://github.com/G-man3207/Kronik/pull/1068)) and first released in `v0.6.5` ([ADR 0168](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0168-raft-of-our-own-on-kroniks-log.md)–[0173](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0173-inputs-for-another-shard-wait-for-their-turns.md), [design](https://github.com/G-man3207/Kronik/blob/main/docs/design/m16-cluster.md)). The maintainers delegated the cluster track's design decisions on 2026-11-30, so that the work could go on without a ruling on each ADR, keeping any change to an invariant or to the brief's scope, the acceptance of M16 and releases: ADRs 0168–0176 were decided under that delegation, which ended on 2026-12-05 with the ruling that accepted ADRs 0177–0181 as shipped ([#1096](https://github.com/G-man3207/Kronik/issues/1096)), and since then a cluster ADR is Proposed until a maintainer accepts it. Raft of our own on Kronik's log; `kronik cluster init`, `token`, `join`, `status` and `leave`; shards with a node per led shard, messages between shards through outboxes, a configuration barrier and a cluster-wide `--rate`. `kronik-sim` runs the groups and the shards under crashes, torn writes, lost calls and clock jumps. On three VMs with 16 shards: a `v0.1.0` node, upgraded, became member 1 with its log's bytes unchanged; 3,000 forwards between shards with two members killed arrived exactly once; in a two-type promote under load the last turn of the old code began 432 ms before the first of the new, across 10 shards; with clocks 30 s ahead and behind, logical time never went back (3,017 turns); `--rate 2/s` sent at most 2 in any second; through a 40 s partition and 30 s of failing writes on one member, forwards arrived exactly once and all 16 logs stayed identical entry by entry; with a forward bounded by its leader's lease ([#1080](https://github.com/G-man3207/Kronik/pull/1080)), five 40 s partitions of the leader of shard 0 (`scripts/cluster-partition.py`) kept every client wait under 1.5 s, against 10 s before; with inputs for another shard waiting for their turns ([#1081](https://github.com/G-man3207/Kronik/issues/1081)), a call whose turn queued 11.5 s behind two others was answered after 11.7–12.0 s, against 23.9 s before (`scripts/cluster-slow-call.py`); `cluster leave` under load took 2 s; with snapshots and retention on every shard ([#1093](https://github.com/G-man3207/Kronik/pull/1093), [ADR 0179](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0179-a-follower-copies-its-leaders-snapshots.md)), a member away past the retention of all 16 shards caught up 17 s after its start (`scripts/cluster-retention.py`); with connections and foreign calls on every shard ([#1094](https://github.com/G-man3207/Kronik/pull/1094), [ADR 0180](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0180-connections-and-foreign-calls-in-a-cluster.md)), 64 WebSocket and SSE clients of rooms on 12–15 shards got every frame in order, each once, while a member that led other shards was killed, and after the leader of shard 0 was killed each connection closed as `restart` and its client connected again (`scripts/cluster-connections.py`). Privacy mode and erasure work with more than one shard ([#1070](https://github.com/G-man3207/Kronik/issues/1070), ADR 0181). The `nightly` workflow's `cluster` job runs eleven `scripts/cluster-*.py`, each against three members with 16 shards in containers on one runner, and passed on the `v0.6.5` release commit ([run 47406536555](https://github.com/G-man3207/Kronik/actions/runs/47406536555)) and on `6d6fd85d`, which differs from the `v0.7.0` release commit only in two test files that the job does not run ([run 50932204191](https://github.com/G-man3207/Kronik/actions/runs/50932204191)). On three VPSs, one member each, with a release build of `42f2a162` on 2026-12-20 ([#2009](https://github.com/G-man3207/Kronik/issues/2009), [record](https://github.com/G-man3207/Kronik/blob/main/docs/design/m16-cluster.md#10-on-three-vpss)): `scripts/cluster-m16.py` checked the criteria that no other script does and passed every check: actors on all 16 shards and every member's; two members killed in turn under load, every acknowledged forward kept once and the fetches in progress re-run by the next leader with the same idempotency key; four two-kind promotes, the last old-code turn 125 to 419 ms before the first new-code one; a leader of every shard 30 s behind and then 30 s ahead, no logical time back; `--rate 2/s` from all three members, at most 2 in any second; 35 s of failing writes on the leader of shard 0, caught up after fsck; every member's logs equal where they overlap. The other cluster scripts passed, and the partition test kept every forward exactly once in four runs, one of which had one wait of 3.05 s over its 3 s bound. On 2026-12-21 and 2026-12-22, with a release build of the `v0.7.0` release commit, one member on each of three VPSs and 16 shards, `scripts/cluster-m16.py` passed its default checks (distribution, failover, rate, and epoch: two switches with gaps of 431 and 195 ms), its clock check and its disk check, and so did the partition, slow-call, failover, lists, secrets, connections, retention, privacy and leave scripts. The maintainers accepted M16 on 2026-12-21 on the same checks with an earlier build of the release branch ([#2406](https://github.com/G-man3207/Kronik/issues/2406)). The epoch check needs `[promote] max_gap` above one catch-up round under its load; `max_gap` stays a hard bound (ADR 0220 amendment). Forks and proposals cover every shard ([#1076](https://github.com/G-man3207/Kronik/issues/1076), [#2205](https://github.com/G-man3207/Kronik/issues/2205)). With more than one shard, `rollback --by-replay` ([#1071](https://github.com/G-man3207/Kronik/issues/1071)) and deployment watches ([#2235](https://github.com/G-man3207/Kronik/issues/2235)) are refused ([§9](https://github.com/G-man3207/Kronik/blob/main/docs/design/m16-cluster.md#9-not-covered-yet)). In `v0.6.5`, `kronik cluster init`, `cluster join` and `cluster leave` took neither `--reason` nor `--dry-run`. The audit export omitted membership changes, so it cannot show who made them, when or why, even after an upgrade. From `v0.7.0` and on `main`, all three require `--reason` and support `--dry-run`. Committed changes appear in the audit export as `cluster.init`, `cluster.join` and `cluster.leave`, respectively ([#1196](https://github.com/G-man3207/Kronik/issues/1196), [ADR 0171's amendment](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0171-shards-a-node-per-led-shard.md#amendment-2026-12-08-reason-and-dry-run-of-the-membership-commands)) |
| M29 | Fleet API | accepted by the maintainers on three VPSs on 2026-12-21 (`v0.7.0`, [#2406](https://github.com/G-man3207/Kronik/issues/2406)). In the acceptance run, with an earlier build of the release branch and the controller fixture reached over reverse tunnels: mTLS enrollment and control of shard 0 and another shard; the successor fails closed while the leader is paused, and a late request through the old stream does not commit; control resumes when the enrolled member leads again; a revoke gives 401 on all members, and a fresh enrollment restores control with its audit attribution; a lagging member serves no API until it has caught up and never accepted the revoked token. With a release build of the `v0.7.0` release commit on the same three VPSs on 2026-12-21 and 2026-12-22, revoked fleet credentials answered 401. `scripts/e2e-fleet.py` covers NAT, local parity and policy, by hand, and passed with that binary; `cluster_fleet.rs` runs real members in CI. A fleet bearer is valid only on its enrolling member, and already-admitted work at a revoke is documented (ADR 0105), not tested |
| M30 | Event stream and webhooks | accepted by the maintainers on three VPSs on 2026-12-21 (`v0.7.0`, [#2406](https://github.com/G-man3207/Kronik/issues/2406)). In the acceptance run, with an earlier build of the release branch, webhook delivery across about nine changes of shard 0's leader, one a `kill -9` with 15 pending pages: 247 of 247 events acknowledged with stable IDs and bodies, no bad MAC, no gap. With a release build of the `v0.7.0` release commit on the same three VPSs on 2026-12-21 and 2026-12-22, the 167 events acknowledged before the leader of shard 0 was killed were sent again with the same IDs, and the 15 pending deliveries arrived from the new leader, with no gap. `scripts/e2e-events.py` passed with that binary, by hand; `cluster_webhooks.rs` runs real members in CI, and the real binary's `/v1/events` is checked against the published schema. Record kinds 1, 2, 11, 14, 50, 51, 53 and 54 are bookkeeping and publish no event |

### M10: approval through Kronik Cloud

On 2026-12-21 the maintainers accepted [M10 criterion 4](https://github.com/G-man3207/Kronik/issues/2004)
on a private pull request rather than requiring a public deployment exercise.
The `v0.6.5` Action checked two successive heads and updated the same comment.
A person used the production Kronik Cloud service to approve the second
proposal. The staging node retained the approval for the exact diff and
verified-through LSN across a restart. The workload was synthetic. The PR
checks were neutral, and the change was neither merged nor promoted.

## Remaining work

These milestones are not accepted. Some have design notes or partial source.

| Milestone | Area | State |
| --- | --- | --- |
| M17 | Cluster: placement by load and failure zones | shipped in `v0.7.0`, not accepted. `kronik node drain` moves every leadership off a member ([#1999](https://github.com/G-man3207/Kronik/issues/1999), [ADR 0201](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0201-drain-a-member-for-maintenance.md), Proposed); in CI a drain of the leader of shard 0 under traffic, with a kill and a restart, loses no increment. Leaderships are placed by load ([#2002](https://github.com/G-man3207/Kronik/issues/2002), [ADR 0206](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0206-balance-leadership-by-committed-records.md), Proposed): a shard's load is the log records it committed in the last 60 seconds, a busy shard stays where its leader carries less, and the most loaded member hands a shard to the least loaded voter or exchanges a heavy one for a light one. Under uneven work on three machines and in four containers, `scripts/cluster-balance.py` measured the members within 1 % of each other after a join and after a planned leave, where the shard counts alone left them 40 % to 100 % apart; the `nightly` workflow's `cluster` job runs it and `scripts/cluster-drain.py`. With `--zone` on `cluster init` and `join`, a shard's three voters span the zones ([ADR 0202](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0202-place-voters-across-zones.md), Proposed); every member still stores every shard |
| M18 | Cluster: distributed replay | shipped in `v0.7.0`, not accepted. Forks and proposals take a consistent cut of every shard with messages in flight, and one member and several give the same diff ([ADR 0217](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0217-cluster-replay-windows.md)–[0219](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0219-one-diff-for-a-cluster-window.md), Proposed). On three VPSs, by hand, `scripts/cluster-m18.py` found byte-identical `diff.json` in all five cases, and three members replayed 2.95 times as fast as one (22.4 s against 7.6 s, [`docs/perf.md`](https://github.com/G-man3207/Kronik/blob/main/docs/perf.md#three-vps-result-2026-12-21-2206)); no workflow runs it |
| M19 | Cluster: rolling upgrades | shipped in `v0.7.0`, not accepted. Each shard admits an engine by itself: on a cluster member `kronik upgrade check` replays every shard's own log and writes a report for each, and a shard's node runs on another engine's history only with its own passing report, after writing `EngineUpgrade` into the shard's log ([#2001](https://github.com/G-man3207/Kronik/issues/2001), [ADR 0203](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0203-each-shard-admits-an-engine-on-its-own-check.md), Proposed); `kronik upgrade roll` drains, checks, switches and health-checks one member at a time, the leader of shard 0 last, and rolls back the members it switched when a check or a health check fails ([#2003](https://github.com/G-man3207/Kronik/issues/2003), [ADR 0212](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0212-roll-an-engine-change-member-by-member.md), Proposed). On three VPSs and 16 shards under load it completed in both directions and rolled back after an injected check failure and an injected daemon failure, with no acknowledged request lost, by hand with `scripts/cluster-engine.py`; CI tests the roll and its rollbacks against a stand-in cluster. A member checks a shard it has followed and never led from its snapshots and the log after them ([#2123](https://github.com/G-man3207/Kronik/issues/2123), [ADR 0203](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0203-each-shard-admits-an-engine-on-its-own-check.md) point 6). A `v0.6.5` cluster cannot be rolled to `v0.7.0`: its members change all at once |
| M22 criterion 3 | WASI 0.3 components | open. Wasmtime 50 still marks its p3 modules experimental |
| M31 | Security hardening (fuzzing, external review, signed releases) | signing and attestation done; fuzzing and external review open |
| M32 | Performance at scale (cluster targets) | single-node runner and comparator exist; cluster targets unmeasured |
| M33 | Compatibility promise | corpus and verifier exist; the promise is not in force before v0.9 |
| M34 | Documentation and drills | surface checks pass; off-host and cluster drills have not been exercised |

## Known gaps and open questions

The full list is kept in the [compliance audit](https://github.com/G-man3207/Kronik/wiki/Compliance-audit); the
strongest ones are:

- **Fixed in `v0.7.1`.** Members following shard 0 now run the daemon's
  shutdown on SIGTERM ([#2447](https://github.com/G-man3207/Kronik/issues/2447)).
  A stopped node no longer looks like a storage failure in the logs
  ([#2448](https://github.com/G-man3207/Kronik/issues/2448)). Keyboard focus
  moves to the result of a real promotion
  ([#2490](https://github.com/G-man3207/Kronik/issues/2490)). Cluster replay
  retries a member's `NOT_LEADER` refusal after a missed heartbeat when the
  coordinator still leads in the same term
  ([#2491](https://github.com/G-man3207/Kronik/issues/2491)).
- **Fixed in `v0.6.1`.** The defects found after the `v0.6.0` release
  (`serve --init` from a binary its service's sandbox hides, the CLI's
  refusal of an API socket as root, warnings at an orderly stop, event
  webhooks stopped on `disclosure_conflict`, the fleet proof on Docker 26)
  and the 503s of reads that remove secret values while the secret
  inventory rebuilds ([#990](https://github.com/G-man3207/Kronik/issues/990)) are fixed in `v0.6.1`; the
  [release notes](https://github.com/G-man3207/Kronik/releases/tag/v0.6.1) list them.
- **An erasure logs a warning in `v0.6.0` and `v0.6.1`; fixed in `v0.6.5`.**
  Each `kronik privacy erase` logs "native-current prepare unavailable …
  retrying the rebuild" and schedules a rebuild of the secret inventory.
  The reads that remove secret values answer 503 `SECRET_UNAVAILABLE` until
  the snapshot that follows the erasure ends, or until a rebuild that such
  a read starts ends. From `v0.6.5` the erasure logs nothing and schedules no
  rebuild, and the node certifies the inventory again before that snapshot
  ([#1061](https://github.com/G-man3207/Kronik/issues/1061)).
- **M3's replay target.** Decided
  ([ADR 0167](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0167-replay-target-on-the-gate-machine.md)):
  the brief's test VPS is gone, and the target is checked on the gate
  machine type in the same scope of two CPUs and 4 GiB. There both modes
  together run at 47.2x to 62.1x on the production path. The test machine,
  which is slower, stays as the floor at 13.2x to 14.3x
  ([#611](https://github.com/G-man3207/Kronik/issues/611)).
- **M22 criterion 3.** WASI 0.3 components cannot pass determinism and
  identity replay until a pinned Wasmtime ships the p3 previews as stable.
- **Destroyed-VPS demonstration.** Run on two VPSs, not accepted yet
  ([#2006](https://github.com/G-man3207/Kronik/issues/2006)).
  On `main`, `demo/vps-restore.sh --hosts SOURCE RESTORED` loses a node that
  ships on one machine and restores it on another; without `--hosts` it is
  still two directories of one machine, which is not a pass of the
  criterion. On 2026-12-19 a release build of `b51fc83a` (`0.7.0-dev`,
  engine `kronik-0.7.0-dev+wasmtime-50.0.5`) passed it twice: the source on
  one VPS, the restored node on a second, an S3-compatible server (moto) on
  a third machine, and the operator's machine a fourth.

  | | Run 1 | Run 2, the two VPSs exchanged |
  | --- | --- | --- |
  | Increments of the counter | 300 | 5,000 |
  | The source's applied LSN | 312 | 5012 |
  | Snapshot that the restore installed | LSN 160 | LSN 2510 |
  | Log segments in the bucket | 1 | 2 |
  | Restored node | the source's state hash; its log hash through the source's LSN; one record after it, the `restore` audit event at 313; counter 300 | the same, with the `restore` audit event at 5013 and counter 5,000 |
  | History | the newest 100 turns as the source answered them, byte for byte | the same |
  | Reads that scrub | `GET /v1/turns/{id}` of the two turns whose requests carried the secret's two values: `token=[secret:drill-token]`, as on the source, and neither value | the same |

  - **How the source was lost.** Once its reference results and its master
    key were on the operator's machine, the source's daemon was killed
    (`kill -9`) and its directory deleted, with the data, the key, the
    configuration and the binary, and checked to be gone. Nothing of the
    source was read after that. The VPS itself was not deleted.
  - **The recovery point.** Before the loss the bucket held the log through
    the source's applied LSN (the shipper's record of the active segment
    was the segment on disk, before and after the reference was read) and a
    snapshot that the node took by itself after the secret's second
    version, whose manifest the bucket answered. `kronik restore` reported
    that snapshot and that log end.
  - **The prerequisites.** The master key came from the operator's copy; it
    is never in the bucket. The second VPS had none of the source's files,
    ran the same binary, and listed the bucket (`restore --dry-run`) before
    it restored.
  - **Controls, on one machine.** A wrong and a missing master key were
    refused (`MASTER_KEY_MISMATCH`, `MASTER_KEY_MISSING`). From a bucket
    without the snapshot that followed the secret's second version, the
    restored node answered its scrubbing reads with 503
    `SECRET_UNAVAILABLE`, and the demonstration failed, as it should.

  Not covered: deleting the VPS at its provider, a cloud provider's bucket
  and its access rules, privacy mode, blobs, and a cluster
  ([#2000](https://github.com/G-man3207/Kronik/issues/2000)). Accepting the
  criterion is the maintainers' decision.
- **SQL erasure and `_subject`.** Decided
  ([ADR 0005](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0005-sql-state.md)
  §6, option B): a turn with a default subject may only write tables that
  have a `_subject` column. A write to a table without that column fails
  the turn with `subjects/table-without-subject` and names the table. Turns
  without a subject may still write anywhere. Old rows in tables without
  `_subject`, or with a NULL `_subject`, belong to nobody and survive
  erasure; they are not rewritten. Erasure of rows that have a `_subject`
  value is unchanged.
- **`--no-pii` and numbers.** Decided on 2026-11-13 (#70): `--no-pii` forks
  pseudonymize text and blob SQL cells only; INTEGER and REAL cells reach the
  fork's guest unchanged. Store numeric personal data as TEXT.
- **Crypto in forks.** An unmatched `crypto.hmac-sha256` or
  `crypto.sign-ed25519` is computed on the host only when that grant's
  in-forks mode is `compute`
  ([ADR 0112](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0112-fork-crypto-grant-mode.md)).
  Grants written before the field stay `compute`. A new grant is `recorded`
  unless the operator passes `--in-forks compute`; `recorded` denies an
  unmatched call and does not compute. A computation is a log line and a
  metric. The key never leaves the host.
- **KMS providers are verified against emulators.** OpenBao transit, AWS KMS,
  GCP Cloud KMS and Azure Key Vault are exercised against pinned free
  emulators, not production cloud IAM; a real-cloud run needs explicit
  spending authorization.
- **ACME is tested against Pebble.** There is no public domain or public
  certificate authority in the acceptance path.
- **Distribution licensing.** Current packaging, including the published
  `v0.7.0`, `v0.6.5`, `v0.6.1`, `v0.6.0`, `v0.5.0` and `v0.4.1` musl archives, puts `LICENSE`, `NOTICE` and
  `THIRD_PARTY_LICENSES.txt` in the archive. The historical unsigned
  `v0.3.0` archives are a separate, unchanged set.
- **CLA.** The CLA needs review before the first external contribution.
- **External validation.** An independent external security review, a
  production pilot and a three-node thirty-day soak are still pending; single
  hosts, local processes and internal review do not replace them. The
  pilot's app is decided on 2026-12-20
  ([#2007](https://github.com/G-man3207/Kronik/issues/2007)): a production
  application that the maintainer owns, on a single node, staged with a way
  back, with a redacted outcome on this wiki. Its scope and rollback plan are
  not recorded yet, and it has not started.
- **Cluster verification.** From `v0.4.0` a release is to be verified on a
  three-node cluster. M16 was verified on three VMs before it was merged
  (see M16 above), and the `v0.6.5` release commit passed the `nightly`
  workflow's cluster scripts against three members in containers on one
  runner, which share one kernel, clock and disk; so did `6d6fd85d`,
  the `v0.7.0` release commit but for two test files. M16's criteria passed on three VPSs with a release build
  of `42f2a162` on 2026-12-20, one member per VPS in a container of its own
  ([#2009](https://github.com/G-man3207/Kronik/issues/2009)), and again with
  a release build of the `v0.7.0` release commit on 2026-12-21 and
  2026-12-22, with the fleet and webhook drill; the maintainers accepted M16,
  M29 and M30 on 2026-12-21
  ([#2406](https://github.com/G-man3207/Kronik/issues/2406)). `v0.7.0` is
  the first release verified on three VPSs. The M32 cluster targets are
  unmeasured.
- **M27's cluster gate.** Decided on 2026-12-20
  ([#2008](https://github.com/G-man3207/Kronik/issues/2008)): the
  three-member browser gate requires only what the member that answers
  `GET /v1/cluster/status` observes itself. Boot ids and incarnations, which
  M16 does not have, and the other members' disk, clock, engine version and
  hosted groups may be null. The runner proves membership, leadership and
  replication by comparing the three members' own reports. The producer, the
  schema and the gate were aligned with the decision in
  [#2131](https://github.com/G-man3207/Kronik/pull/2131) (`30bc7151`): a
  member's own row reports its free disk, and the schema says that another
  member's empty `groups` is unobserved, because the published contract has
  no null for it. With a release build of that change, one member per VPS
  and 16 shards, `e2e-ui-oidc.py --cluster-only` passed on 2026-12-20: 213
  checks after an OIDC sign-in, two rounds of the three members' own reports
  that agreed on all 17 groups' leaders and terms with every voter caught up,
  and a cluster view that showed the API member's answer with its 35 nulls
  as `null` (boot ids, incarnations and registration indexes, the other
  members' engine, clock, disk and age, the leader's own metadata lag, no
  active barrier, and `under_replicated` of the 10 shards it follows), WCAG
  2.2 AA in four variants. With one member stopped, or two reports from one
  member, the gate failed. The full M27 run on a single node still stops at
  the gate. Accepting M27 on a cluster is the maintainers' decision.
- **Off-host backup of a cluster.** With more than one shard, `[ship]`
  uploads shard 0 only, and `kronik restore` brings back shard 0's actors
  only. Decided on 2026-12-20
  ([#2000](https://github.com/G-man3207/Kronik/issues/2000)): before v0.8,
  every shard ships, a cluster manifest defines a complete set, and a restore
  builds a new cluster from one LSN per shard, trimmed to a cut in which no
  message is received without its send. An ADR comes first; none of it is
  implemented.
- **Commit identities.** Decided on 2026-12-20
  ([#2079](https://github.com/G-man3207/Kronik/issues/2079)): contributors
  and merges use their own Git identities, the history is not rewritten, and
  `scripts/ci.sh hygiene` no longer checks authors and committers
  (`fdc0622c`). Personal and environment-specific information still stays
  out of repository files and commit messages.
- **Single-node performance.** Committed throughput meets the brief's
  1 000 turns/s target across actors, not per actor (about 7 900 turns/s on
  the development machine and 2 770 turns/s on a 2-vCPU test VPS); the
  per-actor rate (about 180–210 turns/s) is not a gate
  ([ADR 0111](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0111-cross-actor-throughput.md)).
  Startup after a crash meets the 30-second target for a 1 GiB log
  (about 19 s). See [performance evidence](https://github.com/G-man3207/Kronik/wiki/Performance-evidence).
- **Sampling coverage.** A proposal may run in isolated mode with a small
  sample; only the `payments-full-coverage` policy stops promote on a
  sample, so elsewhere coverage relies on the reviewer reading
  `summary.sample`. Whether the default policy should ask for more is open.
- **M24 ABI choice.** Decided on 2026-11-13: v0.5 adds interfaces to
  `kronik:actor@0.1.1` without changing existing ones, connection events
  arrive through an optional `connection-handler` export
  ([ADR 0113](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0113-v05-actor-abi.md)),
  and only the actor that accepted a live connection may send on it
  ([ADR 0114](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0114-only-the-accepting-actor-sends.md)).
- **M22 criterion 3.** Still closed, checked by hand on 2026-11-13 (the newest
  Wasmtime release, 50, still marks its p3 modules experimental and does not
  list WASIp3 at tier 1 or 2). It is checked by hand with the three *Check*
  bullets of the 2026-11-07 amendment at each Wasmtime major upgrade; the
  informational script and its nightly job were removed on 2026-11-26
  ([ADR 0070 amendment](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0070-wasi-http-outgoing-handler.md#amendment-2026-11-26-m22-the-gate-is-checked-by-hand)).

## How to follow progress

- Releases and signed assets: the
  [releases page](https://github.com/G-man3207/Kronik/releases).
- The build brief's mapping to the tree: the [compliance audit](https://github.com/G-man3207/Kronik/wiki/Compliance-audit).
- Guides, runbooks and the architecture page: the [wiki home](Home).
- Decisions and their rationale:
  [`docs/adr/`](https://github.com/G-man3207/Kronik/tree/main/docs/adr).
- The CI and nightly GitHub workflows start only when someone runs them
  (`workflow_dispatch`). A push or pull request does not. The nightly workflow
  adds what is too slow for an ordinary CI run: a crash test of 1,000 `kill -9`
  cycles, deterministic simulation with 10,000 seeds over every workload and a
  million-step run, and the release build. Its `dst-seeds` job runs M23's
  `allocator` and `secret-outage` scenarios twice per seed; `scripts/ci.sh dst`
  does the same with 200 seeds each. One manual run starts every nightly job;
  the same commands run locally. The release workflow is manual.
  Before each release a maintainer runs `ci.yml` on the commit to be tagged
  (ADR 0110). The last green hosted run:
  [run 51300102563](https://github.com/G-man3207/Kronik/actions/runs/51300102563),
  2026-12-23, on [`ea375e41`](https://github.com/G-man3207/Kronik/commit/ea375e41914a8e6585d5a4a43b22014461bff7f7),
  the `v0.7.1` release commit. All eight jobs passed.
- Performance methodology, measurements and current targets:
  [`docs/perf.md`](https://github.com/G-man3207/Kronik/blob/main/docs/perf.md) and the
  [performance evidence](https://github.com/G-man3207/Kronik/wiki/Performance-evidence) page.
- The five M0 spike summaries and their measurements: [M0 spikes](https://github.com/G-man3207/Kronik/wiki/Spikes).
