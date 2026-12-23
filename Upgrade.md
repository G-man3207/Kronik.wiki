# Upgrade

Goal: change the executing binary only after the new engine has replayed the
actual retained history without a behavior change. A patch version is not an
engine-compatibility exemption.

## From v0.7.0 to v0.7.1

The engine changes to `kronik-0.7.1+wasmtime-50.0.5`. Follow the
[release's operations guide](https://github.com/G-man3207/Kronik/blob/v0.7.1/docs/guides/operations.md#upgrading-from-v070)
and the steps below.

- **Back up the data on every member first.** Shipping covers only shard 0
  in these releases. The first start converts SQL database filenames to the
  full actor digest even if the engine check then refuses the start. Going
  back after conversion requires restoring the backup. A binary rollback,
  including an automatic rollback during a roll, cannot undo the conversion.
- Check that `retention.snapshot_interval` is positive,
  `gateway.idempotency_header` is a valid header name and policies fit
  within 64 KiB and 64 rules and guards combined.
- Browser WebSockets now require the page's host and port to match `Host`
  by default. Forward `Host` and `Origin` through proxies. List trusted
  cross-origin pages in `gateway.websocket_origins`.
- On a single node, run `kronik upgrade check` with the new binary before
  starting it. For a `v0.7.0` cluster, use `kronik upgrade roll` as below.
  The [three-member drill](https://github.com/G-man3207/Kronik/issues/2494#issuecomment-7987681228)
  exercised this path on six shards. `v0.6.5` still needs the all-at-once
  procedure.

## Cluster members

From `v0.7.0`, `kronik upgrade roll --binary <PATH>`
(M19, [ADR 0212](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0212-roll-an-engine-change-member-by-member.md))
changes the members one at a time, the leader of shard 0 last: drain,
`kronik upgrade check` with the new binary, switch, health check, end of the
drain. A failed check or health check stops it, and it rolls back the members
it switched. It rests on the admission of an engine by each shard
([ADR 0203](https://github.com/G-man3207/Kronik/blob/main/docs/adr/0203-each-shard-admits-an-engine-on-its-own-check.md)).
The roll's requirements and the steps by hand are in the operations guide's
[Cluster members](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md#cluster-members).

On a member of a cluster of several shards, `kronik upgrade check` replays
the member's copy of every shard and writes one report for each:
`<data-dir>/upgrade/<engine>.json` for shard 0 and
`<data-dir>/shards/<shard>/upgrade/<engine>.json` above it. It exits 0 only
when no shard has a verified difference. A report is local to the member, is
of one shard and one log, and allows one change of engines. Do not copy it to
another member or another shard: the start refuses it.

A shard's node starts on a history that another engine wrote only with that
shard's passing report, and writes `EngineUpgrade` into the shard's log
first. Without the report, a member that leads shard 0 stops with
`ENGINE_VERSION_MISMATCH`. For a shard above 0 the member logs that code with
the shard, gives the shard up and keeps its other shards, and it takes the
report without a restart once the check has written it. A shard that has
switched can be led only by members on the new engine. So change one member
at a time, drained first with `kronik node drain`, and the member that leads
shard 0 last. Going back needs the old binary's own check of every shard.
With `--shards 1` the check and the start are a single node's.

A cluster of `v0.6.5` members cannot be rolled. Its members know neither
drains nor a check of each shard, so `kronik upgrade roll` and `kronik node
drain` refuse a `v0.6.5` member and change nothing. Change every member at
once, with the cluster stopped: stop the service on every member, run the
new binary's `kronik upgrade check` on each, put the new binary in place on
each, and start them all. Run every check before the first start. A cluster
cannot go back to `v0.6.5`, so try the upgrade on a copy of the members first
([Upgrading from v0.6.5](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md#upgrading-from-v065)).

## Procedure

For a single node:

1. Record old and candidate `kronik --version` output and binary SHA-256.
   Obtain the candidate through the release verification process; do not
   weaken signature verification for an upgrade. Make a recoverable backup
   using the [backup runbook](Backup), including its independent key source,
   and keep a copy of it that the candidate will not write into: the candidate
   ships to the same `[ship] url`, and a record the old binary cannot read
   makes that bucket unrestorable for the old binary too
   ([going back from v0.6.0](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md#upgrading-from-v050)).
   With privacy mode on, that copy holds the keystore backups of its time:
   a subject erased after it stays readable there, and comes back when you
   go back to it. Record every subject you erase while the copy exists,
   erase them again after going back, and delete the copy once you stay.
2. With the **candidate binary**, check the actual data and configured keys:

   ```sh
   /owned/candidate/kronik --json upgrade check \
     --data-dir /owned/installation/data --config /owned/installation/kronik.toml \
     --workers 2 --dry-run
   /owned/candidate/kronik --json upgrade check \
     --data-dir /owned/installation/data --config /owned/installation/kronik.toml \
     --workers 2
   ```

   Select a retained traffic window that covers the application's important
   behavior. Check the actual old/new engine pair, root and turn counts and
   that the diff holds no verified difference. A zero-input check is not
   application evidence. Turns that met erased data (their own recorded
   input, or state and messages it shaped) are reported `N turns
   unverifiable` and pass; read that count, not only the exit code, because
   those turns were not verified. The
   check also asks the question the start asks of the data directory, whether
   the log that retention kept reaches `state.db` and every actor database: it
   prints a note on stderr, also with `--json`, when the start will repair that
   by installing a snapshot, and exits 1 with `STORAGE_CORRUPT` and the start's
   own message when it cannot ([A start that stops at the log's
   start](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md#a-start-that-stops-at-the-logs-start)).
   An actor database the old daemon holds is read without taking that lock.
   If it cannot be read, the check exits 1 with `STORAGE_CORRUPT` rather than
   treating the database as current.
3. If `ENGINE_UPGRADE_DIVERGED`, `STORAGE_CORRUPT`, missing keys or another
   prerequisite is reported, keep the current binary. Read the saved
   report/diff. Never edit historical engine strings, suppress divergence, or
   copy a report from another directory/pair. An unavailable prerequisite is
   not a passing check. `UNAVAILABLE` with `replay could not run` is no
   verdict either way: the check's instance pool was full, so it compared
   nothing and wrote no report. Run it again, with fewer `--workers` if it
   persists.
4. Stop only the owned old process/service using its recorded lifecycle handle,
   replace its binary through the normal verified installation mechanism, and
   start the candidate with the same owned data/config/key source. In a local
   fixture, do not install/reload/restart a global host service.
5. Check health, the real `engine.upgrade` audit event and integrity through
   the old recorded LSN. Read the fixture's known SQL/key-value state and
   repeat a key-backed effect. Restart the owned candidate once and ensure it
   does not append a second upgrade event for the same completed transition.
6. Identity replay in both modes must remain complete and unchanged. A fork
   keeps the code of its fork point, so fork after the last deployment
   (`kronik deployments list`); an earlier fork point diverges on the later
   deployments, not on the engine:

   ```sh
   kronik fork create --at <lsn after the last deployment> --name identity-isolated --reason 'upgrade identity replay'
   kronik replay identity-isolated --mode isolated --reason 'upgrade identity replay'
   kronik fork create --at <the same lsn> --name identity-continuous --reason 'upgrade identity replay'
   kronik replay identity-continuous --mode continuous --reason 'upgrade identity replay'
   ```

   Every root input replayed, no changed response, effect or state, no error
   introduced. Turns that met an erased subject's data are counted as
   `Unverifiable` in the replay's summary: they are the check's unverifiable
   turns, not a change, and no token makes them verifiable. A rollback is an
   engine transition in the opposite direction and needs its own passing check;
   restoring the old binary over new data without a check is unsafe. When the
   old binary cannot read the new records (v0.4.1 after a connection's turn),
   going back is a restore of step 1's copy.

For data written by v0.3.0 or older, two things differ from the procedure
above: an older binary could not start on data that a newer one had served,
so the backup of step 1 is the way back, and some reads answer 503
`SECRET_UNAVAILABLE` after the upgrade until retention has deleted the old
snapshots. What was checked, and how to end it, is in [Upgrading from v0.3.0
or older](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md#upgrading-from-v030-or-older).

Data written by v0.6.5 needs the procedure above: `v0.7.0` changes the
engine from `kronik-0.6.5+wasmtime-50.0.3` to
`kronik-0.7.0+wasmtime-50.0.5`, and a start before `kronik upgrade check`
stops with `ENGINE_VERSION_MISMATCH`. The upgrade replaces the binary and
does not run `serve --init`, so a root service stays root. A v0.6.5 cluster
changes all its members at once (see [Cluster members](#cluster-members)).
What was drilled, the configuration that a start now refuses and how to go
back are in [Upgrading from
v0.6.5](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md#upgrading-from-v065).

## Compatibility drill

`scripts/compatibility-corpus.py` preserves actual released producer data and
uses the candidate's real public upgrade check, integrity and isolated/continuous
identity replay. Its source alone is not a drill result. Keep the immutable
producer's release/revision/binary digest and exact candidate proof, including
failed/refused transitions. The actual v0.1.0 release reports `0.1.0-dev`;
retain that historical identity rather than relabeling it. The
[compatibility policy](Compatibility) describes the broader corpus
and notice requirements.
