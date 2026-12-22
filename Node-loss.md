# Node loss

Goal: preserve acknowledged history and authority when one member is lost,
measure actual replacement time, and recover the member without split-brain
or duplicate external effects.

## Cluster prerequisite

Since `v0.6.5` a node can become a cluster member: `kronik cluster init`,
`token`, `join`, `status` and `leave`, as the operations guide's "A cluster"
section describes. The maintainers accepted the cluster (M16) on 2026-12-21,
but this procedure has not been run as a drill against it. Three members in
containers or processes on one machine, or a single-node restart, do **not**
exercise the M32 replacement target or close this runbook's three-node test
environment criterion. Reconcile each step with `kronik cluster status` and
the operations guide before executing a cluster drill. Before testing disk
loss, upgrade every member to `v0.7.0` or later, which has `kronik cluster
leave --lost` ([#1869](https://github.com/G-man3207/Kronik/issues/1869)).

## Operational procedure

1. Run [`kronik cluster status`](https://github.com/G-man3207/Kronik/blob/main/docs/reference/cli.md#kronik-cluster-status)
   on each member. Record its `local_member_id`, the `configuration_epoch`
   and, for each entry in `shards[]`, its
   `shard_id`, `leader_member_id`, `local.voters`, `local.learners`,
   `local.commit_index` and `local.applied_index`. Record routes and in-flight
   fixture requests. Check that every shard will keep a majority before
   stopping a member. Retain the exact process or container handles; never
   select a process merely by its name.
2. Send a bounded fixture workload with unique idempotency keys and record each
   successful acknowledgement. Record the monotonic failure-injection time,
   then terminate **only the allocated member fixture** using its exact
   recorded process/container handle. Do not change host firewalls, clocks,
   shared services or customer deployments.
3. Observe the actual public status/forwarding boundary until a replacement is
   authoritative. Measure first proven replacement minus failure-injection
   time; polling intervals bound measurement precision. Sleeping ten seconds
   and asserting success is not measurement. The unchanged target is <10 s.
4. Verify every acknowledged fixture operation exists exactly once, stale
   leaders cannot publish state/effects, revoked/stale forwarded authority
   cannot enqueue work, and effect receipts/outbox ownership remain correct.
   A read-only status response alone does not prove these transitions.
5. Restart a member only on its **intact, current disk**. Never start a member
   from an older copy or copy its identity onto an empty disk. It could vote
   twice in a term or elect a leader missing an acknowledged turn. A rolled-back
   disk can look like an ordinary restart; the daemon cannot tell them apart.

   If the disk was lost or rolled back, follow
   [Replacing a lost disk](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md#replacing-a-lost-disk):

   - Stop the member, disable automatic restarts and fence **every copy** of
     its disk. Keep it fenced. Check `kronik cluster status` on the survivors.
     If any shard lacks a surviving majority, **stop**. Do not start a stale
     voter to regain quorum.
   - Find shard 0's leader in `metadata.leader_member_id`. On that leader,
     find the old `member_id` in `members[]` and wait for its `live` to be
     `false`. Silence is not proof of fencing. Run
     `kronik cluster leave --lost <MEMBER_ID> --reason "lost disk"`.
     Wait for the command to confirm removal on every shard. If interrupted,
     retry with the same id on the current leader of shard 0.
   - After the removal succeeds, run
     [`kronik cluster join`](https://github.com/G-man3207/Kronik/blob/main/docs/reference/cli.md#kronik-cluster-join)
     with a current token and an **empty data directory**. The replacement
     joins each shard as a learner with a **fresh id**, even at the same
     address. Start the new daemon and check its `local_member_id` against
     the id `join` returned. Match by id, not `advertise`: on shard 0's
     leader the old entry stays in `members[]` with `persisted_phase: REMOVED`.
   - Run `kronik cluster status` on **each shard's leader**. In `shards[]`,
     check the entry for that `shard_id` with `local.role: LEADER`. Wait for
     the fresh id in `local.voters`, `local.commit_index` at least
     `local.configuration_index` and `under_replicated: false`. A follower's
     `null` does not confirm recovery. Only the leader reports a snapshot
     transfer in `local.backfilling`. The member's `metadata_lag` on shard 0's
     leader covers shard 0 only. Compare committed history and state again.

6. Clean only the owned fixtures and preserve the exact binary/source hashes,
   topology, failure timing, acknowledgements, replacement proof and integrity
   results. Report any invariant violation without narrowing the workload.

## Single-node recovery control

For a single-node fixture, SIGKILL/restart and comparison of acknowledged
counter/SQL state against the recovered log is a useful **crash-recovery
control**, not cluster leader replacement. The existing `scripts/chaos.py` and
[snapshot/retention documentation](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md#snapshots-and-retention)
cover that path. A 30-day physical three-node chaos history cannot be replaced
by a short local control or fabricated elapsed time.
