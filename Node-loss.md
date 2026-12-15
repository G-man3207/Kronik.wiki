# Node loss

Goal: preserve acknowledged history and authority when one member is lost,
measure actual replacement time, and recover the member without split-brain
or duplicate external effects.

## Cluster prerequisite

Since `v0.6.5` a node can become a cluster member: `kronik cluster init`,
`token`, `join`, `status` and `leave`, as the operations guide's "A cluster"
section describes. The maintainers have not accepted the cluster yet, and
this procedure has not been run as a drill against it. Three members in
containers or processes on one machine, or a single-node restart, do **not**
exercise the M32 replacement target or close this runbook's three-node test
environment criterion. Reconcile each step with `kronik cluster status` and
the operations guide before executing a cluster drill. Before testing disk
loss, upgrade every member to a build with `kronik cluster leave --lost`
([#1869](https://github.com/G-man3207/Kronik/issues/1869)).

## Operational procedure

1. Record all actual member identities, voter/learner roles, current leader,
   epoch, committed/applied positions, routes and in-flight owned fixture
   requests. Ensure quorum remains before stopping any member. Retain the
   exact member lifecycle handles; never select a process merely by its name.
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
5. Restart the same id only with its **intact, current disk**. If the disk
   was lost or rolled back, never start the old copy. The old voter could
   vote twice or elect a leader missing an acknowledged turn. A complete
   rollback can look like an ordinary restart.

   - Fence the member and all copies of its disk, including automatic
     restarts. Confirm a surviving majority on **every shard**. Without
     one, stop. Do not start a stale voter to regain quorum.
   - On shard 0's leader, confirm the lost `member_id` and wait for `live`
     to be false. Silence does not replace fencing. Run `kronik cluster
     leave --lost <MEMBER_ID> --reason "lost disk"`. Wait for every shard
     to commit the removal. If interrupted, retry with the same id on the
     current leader of shard 0.
   - Use a current token and `kronik cluster join` with an **empty** data
     directory. The same address is fine; check for a **new id**. Start
     the daemon. The new id starts as a learner on each shard.
   - Check `kronik cluster status` on **each shard's own leader**. Only
     there does `shards[].local.backfilling` report a snapshot transfer
     for that shard. Check that the new id is in its `local.voters`, its
     `local.commit_index` has reached `local.configuration_index` and its
     `under_replicated` is false. `metadata_lag` on shard 0's leader is
     for shard 0 only. Compare committed history and state again. See
     [Replacing a lost disk](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md#replacing-a-lost-disk).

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
