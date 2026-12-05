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
the operations guide before executing a cluster drill.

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
5. Rejoin the lost member with its real identity. Do not manufacture a new
   identity over its old log or bypass fencing. If its data directory is
   gone, join again from an empty directory with a current token and the
   same `--advertise` and `--listen` (`kronik cluster join`); it gets the
   same member id back, and the leader sends the log without a change of
   leader. If an older copy of its disk is what remains, stop it, put that
   copy back and start it; the leader checks a member that has been quiet
   and sends the entries the copy lacks. Catch it up and compare committed
   history and state (`kronik cluster status`: `metadata_lag` is the
   committed entries the member has not acknowledged, and
   `under_replicated` is true until it has). A member that is gone for
   good cannot be taken out yet: `kronik cluster leave` has to be asked of
   that member's own running daemon, and nothing removes another member,
   so it stays a voter.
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
