# Backup

Goal: retain a recoverable, off-host copy of committed history, components and
keys, with a recorded recovery point. A snapshot alone is not a backup.

**Cluster:** If the bucket must cover every actor, choose `--shards 1` at
`kronik cluster init`. With several shards (the default is 256), members copy
snapshots for every shard to their own disks, but `[ship]` uploads only shard
0's log and snapshots. `kronik restore` cannot recover the other shards' actors
from the bucket. `ship` in `GET /v1/health` and `kronik_ship_behind_seconds`
measure shard 0's shipping only. From `v0.7.0` a member that ships with more
than one shard logs the warning `shipping covers only shard 0 of the
cluster's N shards` when it starts to ship; `v0.6.5` does not warn.

**Coverage is not proof of recovery.** Even with `--shards 1`, successive
leaders of shard 0 can split the same log at different LSNs. Their segments
can overlap in the bucket, and `kronik restore` refuses an overlap even
when shipping lag is zero. After a failover or planned leadership transfer,
wait for the new leader to ship a new recovery point. Repeat the
[isolated restore and integrity check](Restore) in step 4 below. A drill
before the change only verified the earlier backup.

## Preconditions

- Use the configuration and exact binary of the installation being backed up.
- Keep the original master-key recovery material separately from the data and
  bucket. With KMS custody, retain access to every wrapping-key version needed
  by retained backups; copying the envelope without that authority is not
  sufficient.
- Select an owned test fixture for a drill. Never point a drill at an existing
  deployment or change shared services, accounts, firewall or global clock.

## Procedure

1. Configure `[ship] enabled = true`, with the actual `s3://bucket/prefix` and
   optional S3-compatible endpoint, following the [operations guide](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md#shipping-to-object-storage).
   Protect bucket credentials and verify the retention/lifecycle policy.
2. Record the binary's `kronik --version` and configuration identity. For a
   drill, pause writes while taking the snapshot and recording the recovery
   point.
3. On the **source only**, create a snapshot, then record integrity and wait
   for shipping. Replace the example socket with the source's:

   ```sh
   kronik --socket /owned/source/api.sock snapshot create --reason 'recovery point before maintenance'
   kronik --socket /owned/source/api.sock --json integrity
   kronik --socket /owned/source/api.sock --json snapshot list
   ```

   Keep `state_hash`, `log_first_lsn`, `log_hash` and `applied_lsn` in the
   incident/drill record; do not dump private actor state into that record.
   The snapshot operation adds an audit record, so the applied LSN can be
   higher than the snapshot's LSN. Wait for the log through the applied LSN.
   Check the actual snapshot's shipped status, and that the uploaded manifest
   and referenced objects are available. Uploading files without the final
   manifest is not a completed snapshot. An active log tail can lag its latest
   acknowledgement by the ship interval: record the **actual shipped** point,
   not an assumed zero-loss recovery point.
4. Restore into a separate empty owned directory using the [restore runbook](Restore).
   Compare integrity through the recorded source LSN and read the fixture's
   known SQL/key-value state. A successful upload or listing is not proof that
   a backup can be restored.
5. Keep recovery keys and provider versions for the backup's entire retained
   lifetime. Erasure and backup retention need their documented key lifecycle;
   do not resurrect erased data from an unreviewed older key copy.

## Owned local drill

A `file:///owned/fixture/shipped` ship target exercises the real ship/restore
format without credentials or an external service. It is **not off-host backup
or disaster-resilience proof**. Under the root service's hardened unit the
directory must be outside `/root`, `/home` and `/tmp` and added with
`ReadWritePaths=` in a drop-in ([shipping](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md#shipping-to-object-storage));
`kronik doctor`'s `ship` check says whether the unit can write it. Use known non-secret data, let the actual
shipper publish the recorded snapshot, then run restore and integrity checks
against another fixture directory. Record exact versions, commands, hashes,
source/shipped/restored LSNs, missing-key inventory and cleanup. Physical S3
availability/IAM and test-VPS exercises are separate evidence, not inferred
from this local flow.
