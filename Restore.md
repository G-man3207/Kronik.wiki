# Restore

Goal: recover a separately backed-up installation without overwriting live
state, substituting keys, or claiming the unshipped tail was recovered.

**Cluster:** From a cluster with several shards, `kronik restore` recovers
only shard 0's actors. Members copy snapshots for every shard to their own
disks, but `[ship]` never uploads the other shards' logs or snapshots. `ship`
in `GET /v1/health` and `kronik_ship_behind_seconds` report on shard 0 only:
zero lag does not mean the other actors are in the bucket. Only with
`--shards 1` does shipping cover every actor.

**Even with `--shards 1`, the bucket may not restore.** Successive leaders
of shard 0 can split the same log at different LSNs, leaving overlapping
segments in the bucket. Neither zero lag nor `restore --dry-run` checks
continuity. After a failover or planned leadership transfer, wait for the
new leader to ship, then repeat the isolated restore and `kronik integrity`
comparison below at the new recovery point.

## Preconditions

Use a fresh owned recovery directory and the correct recorded engine or an
explicitly checked candidate engine. Have the original file/environment master
key, or the matching KMS configuration and provider authority, available from
the separate recovery channel. Never generate a replacement seed over an
existing encrypted store.

## Procedure

1. Keep the source and failed installation intact for investigation. Select the
   actual bucket/prefix and shipped recovery point, not a guessed LSN.
   For a drill, pause writes and record the source's `applied_lsn`,
   `log_first_lsn`, `log_hash` and `state_hash` **after** taking the snapshot.
   Wait for shipping to cover that LSN. The snapshot's own LSN can be earlier.
   This is the **source only** (use its actual socket):

   ```sh
   kronik --socket /owned/source/api.sock --json integrity
   ```

   If the source is gone, use the saved [backup record](Backup) instead.
   Don't compare a later source state with an earlier recovery point.

2. Prepare `/owned/recovery/kronik.toml` in a fresh private directory.
   Use the same `data_dir` as `restore --data-dir`, a new socket and a free
   loopback gateway port, distinct from the source's. Keep shipping off so
   the drill cannot write back to the backup. For example:

   ```toml
   [server]
   data_dir = "/owned/recovery/data"
   api_socket = "/owned/recovery/api.sock"
   http_listen = "127.0.0.1:18081"
   admin_listen = "127.0.0.1:0"

   [foreign]
   run_dir = "/owned/recovery/run"

   [ship]
   enabled = false
   ```

   Add the original key-source settings as needed. Review a dry run, then
   restore into the empty recovery directory:

   ```sh
   kronik restore --from s3://example-backups/installation \
     --config /owned/recovery/kronik.toml --data-dir /owned/recovery/data --dry-run
   kronik restore --from s3://example-backups/installation \
     --config /owned/recovery/kronik.toml --data-dir /owned/recovery/data
   ```

   The paths and bucket are examples to replace. Supply file/env key material
   through its documented separate key source, never argv or this runbook.
   KMS restore installs and validates the shipped ciphertext envelope before
   publishing encrypted stores. Do not use `--force` against live data.
   Run as root against the directory of the nonroot service (owned by the
   `kronik` user), the command reads the key and the remote's credentials
   as root, gives up root, and finishes as `kronik`: a `file://` source must
   be readable by that user, and the command says so before it writes
   anything. `--dry-run` as root cannot tell.

   A `Skipped` line (`snapshots_skipped` in the JSON) means the bucket's newest
   snapshot is ahead of the segments it holds: restore installed the log's
   last covered snapshot, and the recovery point is `Log last LSN`
   (`log_last_lsn`), not the skipped snapshot. Record the skipped LSNs and the
   gap; do not treat the unshipped records as recovered.

   **`a segment starts at lsn 62, expected 74`** means the segments
   overlap: the start is **below** the expected LSN. A higher start means
   a gap. Restore refuses both, even with `--force`. Follow the
   [recovery instructions for missing or overlapping segments](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md#missing-or-overlapping-log-segments).
   If the source survives, ship to an empty path and restore from there.
   If it is gone, trim only a **copy** of the bucket so the original
   remains available for another recovery attempt. Depending on the
   snapshot, you can lose earlier history even if the state is intact,
   or lose later changes, including acknowledged writes. Record the loss;
   this is not a successful full-backup drill. Keep shipping off during
   verification. Before enabling it on the recovered node, set `[ship] url`
   to a fresh, empty path: new uploads do not fix the old overlap.

   A failure naming a snapshot's manifest (`the manifest of snapshot <L>`)
   means the bucket lists an object it cannot serve intact: a failed GET, or
   bytes that no longer parse. Restore refused rather than silently install
   the older snapshot. Investigate the bucket and copy the object aside;
   then repair it, or delete that manifest object — the state retention
   leaves — to restore explicitly from the older snapshot.

3. Refuse `MASTER_KEY_MISSING`, `MASTER_KEY_MISMATCH`, `KEY_SOURCE_UNAVAILABLE`
   or `KEYSTORE_INCOMPLETE` until the actual source/key problem is resolved.
   `--allow-missing-keys` and `--without-keystore` explicitly accept unreadable
   or discarded subject keys; they are data-loss decisions, not routine fixes.
4. If the candidate engine differs, follow the [upgrade runbook](Upgrade)
   before starting it. In a separate terminal, start the **recovered
   daemon**. Clear inherited server overrides for this process only:
   `KRONIK_API_SOCKET`, for example, overrides the file even for `serve`.

   ```sh
   env -u KRONIK_DATA_DIR -u KRONIK_API_SOCKET -u KRONIK_HTTP_LISTEN \
     -u KRONIK_ADMIN_LISTEN -u KRONIK_API_LISTEN \
     kronik serve --config /owned/recovery/kronik.toml
   ```

   The first start of a restored directory may install the newest snapshot
   that the log continues (the restore registered it) and replay the log from
   there, because an actor database that came with the snapshot can be older
   than the log the bucket kept; the daemon logs `installed a snapshot as the
   branch's state`, and `kronik upgrade check` on the restored directory notes
   it before the start.

5. **Verify the recovered daemon before sending it any traffic.** A new CLI
   process does not inherit `serve --config`. Keep `--socket` on every
   command, even when the source is the default via `KRONIK_API_SOCKET` or
   `KRONIK_URL`. Use a client shell without a source `KRONIK_TOKEN`.
   Set `source_lsn` to the recorded decimal `applied_lsn` from step 1;
   it must match `Log last LSN` from step 2 for this comparison.

   ```sh
   kronik --socket /owned/recovery/api.sock --json integrity --through "${source_lsn:?}"
   kronik --socket /owned/recovery/api.sock --json audit show --from "$((source_lsn + 1))"
   ```

   Require the same `log_first_lsn`, `log_hash` and `state_hash` as the
   source, `through_lsn` equal to `source_lsn`, `keys_missing` empty and
   `keys_missing_count` zero where reported. `--through` limits the log
   hash, not the state hash. On a quiet same-engine drill the recovered
   `applied_lsn` is one higher and the audit line at that LSN must say
   `restore`. Matching hashes alone can mean you checked the source twice.
   Account for any other records (for example an engine upgrade) before
   proceeding.

   Now read known key-value and SQL values through the **recovery gateway**.
   Even a GET records a turn. These examples use the repository's counter
   and notes fixtures; substitute your own routes and check the replies
   against your fixture record.

   ```sh
   curl --noproxy '*' -fsS http://127.0.0.1:18081/counter/drill
   curl --noproxy '*' -fsS http://127.0.0.1:18081/notes/drill
   ```

6. **Replay on the recovered daemon.** Forks, proposals and diffs are not
   shipped. Choose a fresh name and set `fork_lsn` to a retained LSN after
   the last deployment and before the fixture inputs. Stop replay at
   `source_lsn` to exclude the checks you just ran. Stop on any error.

   ```sh
   export KRONIK_CONFIG=/owned/recovery/kronik.toml
   kronik --socket /owned/recovery/api.sock --json fork create \
     --at "${fork_lsn:?}" --name restored-identity --reason 'verify restore'
   kronik --socket /owned/recovery/api.sock --json replay restored-identity \
     --mode isolated --sample 100% --to "${source_lsn:?}" --reason 'verify restore'
   kronik --socket /owned/recovery/api.sock --json replay restored-identity \
     --mode continuous --sample 100% --to "${source_lsn:?}" --reason 'verify restore'
   ```

   In each `summary`, require the expected nonzero `root_inputs`, all
   `replayed`, `verified_through_lsn` equal to `source_lsn`, `changed` false
   and no divergent or unverifiable turns, approximate or synthetic effects.
   Keep the isolated daemon off the public network.

7. **Return a single node to service after verification.** Stop the
   isolated daemon. On the replacement host follow [Restoring onto a new
   machine](https://github.com/G-man3207/Kronik/blob/main/docs/guides/operations.md#restoring-onto-a-new-machine)
   from the beginning. Restore the verified backup into the service's own
   empty directory, not over the drill or the installer's first start.
   Keep shipping off until the service checks pass, then ship to a new
   prefix before reopening traffic.

**Same-host drill control (disposable fixtures only).** With the source
still running and its socket set as `KRONIK_API_SOCKET` in the client shell
(`KRONIK_URL` unset), stop only the recovery process with Ctrl-C in its
terminal. The commands in steps 5 and 6 must now fail to connect. The
source-only command in step 1 must still work. A successful recovery read
now means the target is wrong.

## Drill record

Record binary/engine and fixture hashes, the exact restore command, source and
restored LSNs, state/log comparisons, key inventory, replay counts and observed
errors. In a disposable fixture, separately check missing/wrong keys are
refused; never experiment with production keys. A same-host file target proves
format flow only, not off-host backup availability or an unobserved recovery
point/time objective.
