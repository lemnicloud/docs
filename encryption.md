# Namespace encryption

Each namespace has its own key. It encrypts the namespace's environment variables, volumes and repositories. The design is implemented: all variables and every namespace's volumes and repositories are encrypted. During migration, the old plaintext datasets, deploy backups and `domain-certificate.key` were deleted; their freed disk blocks may hold old data until they're reused.

## Goal

Protect tenant data if someone gets a copy of the database, or the disks of a runner with no backend on it. A stolen database backup shouldn't reveal environment variables, unless the platform key was taken too. While the backend and runner share a host, the key file sits on the same disk as the data, so a stolen disk of that host isn't protected. That's an accepted limit for now.

| Situation | Protected? |
|---|---|
| Stolen database or database backup, without the platform key | Yes |
| Stolen or discarded runner disk, when the backend is on another host, once old plaintext is gone (see [Limits](#limits)) | Yes |
| Stolen or discarded disk of a host running both backend and runner, as a single-host install does | No. `platform.key` and the database are on that disk too |
| Leftover data of a deleted namespace | Yes, its key goes with it |
| Root on a running runner | No. Datasets are unlocked and keys are in memory |
| Someone holding both the database and the platform key | No |
| An operator reading tenant data | No. The platform can always decrypt |
| One tenant reading another's data | Unchanged. Jails and access rules handle this |

Not in scope: tenant-held keys, a KMS, logs and metrics. These can come later, and [Limits](#limits) lists what that leaves in the clear.

## Keys

```
Platform key                 32 random bytes, in a file, never in the database
├─ HKDF-SHA256 "angelcloud/domain-cert/v1"       key for uploaded certificates' private keys
└─ HKDF-SHA256 "angelcloud/namespace-wrap/v1"    key that wraps namespace keys
     └─ namespace key        32 random bytes, one per namespace, stored wrapped
          ├─ HKDF-SHA256 "angelcloud/env/v1"     key for environment variables
          ├─ HKDF-SHA256 "angelcloud/data/v1"    key for S3 secret keys, repository URLs and editor source
          └─ HKDF-SHA256 "angelcloud/zfs/v1"     raw key for ZFS
```

The platform key is the only secret file. Derived keys aren't stored anywhere. The backend computes them when needed. One namespace key is the single secret per namespace, and HKDF keeps each use cryptographically separate. The HKDF salt is the namespace ID, so equal keys would still derive different results in different namespaces.

### Platform key

- **File:** `platform.key` in the backend's data directory, beside `pb/`. On the managed host that's `/data/srv/apps/angelcloud-backend.service/data/platform.key`, `0600`, owned by root.
- **Created once.** The backend creates the file only when it's missing and nothing is encrypted with it yet.
- **Never replaced silently.** If the file is missing while anything is encrypted with it, or is ever the wrong length, the backend refuses to start. Generating a new one would make that data unreadable.
- **Kept out of backups next to the database.** The deploy backup under `data/backup-<time>/` copies `data.db`, so it must never copy this file. Anything that copies the whole `data/` directory elsewhere has to exclude it.
- **Has its own off-host copy.** Without this key, every environment variable and all volume data are lost for good, and uploaded certificates must be uploaded again. The operator keeps a copy away from the host, for example in a password manager.
- **Could later come from elsewhere.** A passphrase typed at boot, or a key held on another machine, would protect a disk even on one host, at the cost of unattended restarts. Only how the key is loaded would change.

### Uploaded certificates

This replaces `domain-certificate.key`, a separate 32-byte key in `data/pb/` that deploy backups copied next to the database. When the backend starts on the new version, one migration creates the platform key and re-encrypts every `domains.certificate_key_encrypted` value in a single transaction, with the domain ID still as additional data. If any value can't be read, the migration fails and every value stays as it was.

The migration leaves the old file on disk so a rollback is possible. Once the new version is confirmed working, an operator deletes `data/pb/domain-certificate.key` and prunes the `data/backup-*` folders that hold copies of it. Those backups hold the old key beside the old ciphertext, so a certificate whose backup may have leaked should be replaced.

Rolling back means restoring the previous binary and the deploy's `data.db` backup, which the old key still opens. Certificates uploaded since then are lost.

### Namespace key

- A new hidden field on `namespaces`, `encryption_key`, holds it wrapped with AES-256-GCM, using the key derived from the platform key. The namespace ID is the additional data, so a wrapped key can't be moved to another namespace.
- It's created in the same transaction as the namespace, and users can never read or set it.
- The record's deletion removes the key. Namespaces can only be deleted once their volumes and services are gone.

## Environment variables

Every variable is encrypted, not only secrets, because non-secret values can hold sensitive data too.

- **Storage:** one hidden field on `env_vars`, `ciphertext`, replaces both `value` and `secret_value`. The format is `v1:` then base64 of a 12-byte random nonce and the AES-256-GCM output. The additional data is `<namespace id>/<service id>/<key>`, so a value can't be moved to another variable.
- **Writing:** `PUT` and `PATCH /api/services/{id}/env` encrypt, as the only ways to write them today.
- **Reading:** `value` can't stay readable through the records API once it's encrypted. A new `GET /api/services/{id}/env` for namespace readers decrypts non-secret values and returns secrets with no value. The console's environment tab moves to it, and the `env_vars` list and view rules go away, so the collection is backend-only.
- **Runners:** `snapshot` decrypts when it builds a cell's or a build's environment. What the runner receives, and the env file on tmpfs, are unchanged.

## Stored fields

S3 secret keys, repository URLs and editor source code are encrypted in hidden `<field>_sealed` columns: `services.repo_url_sealed`, `services.source_code_sealed`, `releases.source_code_sealed`, the values of `secrets`, see [secrets.md](secrets.md), and `webhooks.secret_sealed`, see [webhooks.md](webhooks.md#secret). The format is the same as for variables, with `<namespace id>/<collection>/<record id>/<field>` as the additional data. An empty value stays empty.

- **Code:** a record carries the plain value in memory under the field's own name, which is never saved. It's sealed as the record is written. A record loaded from the database doesn't have it, so code reads it with `sealedValue`.
- **API:** the records API still takes and returns `repo_url` and `source_code` on `services`, so the console and API clients don't change. These can't be filtered or sorted on any more. Anyone who can read a service can read its URL, which no longer holds credentials: those are Git secrets.

## Volumes and repositories

`volumes/<namespace>` and `repos/<namespace>` become encryption roots, created with:

```sh
zfs create -o encryption=aes-256-gcm -o keyformat=raw -o keylocation=prompt <dataset>
```

The runner passes the raw key on stdin, here and to `zfs load-key`. It never writes the key to disk. Everything below inherits encryption, including volumes, checkouts, git stores and release clones. Dataset names and mountpoints stay the same, so fstabs, metrics and billing don't change.

**Delivering the key.** The backend adds the derived ZFS key to the snapshot, as a new `namespace_keys` field with `namespace_id` and `zfs_key`, and only for namespaces with data on that runner. The namespace key itself and the environment key never leave the backend. Snapshots travel over gRPC, which is TLS except on loopback.

**On the runner:**

- A reconcile loads missing keys and mounts the namespace's datasets before it touches volumes, checkouts or cells. A restart of the runner alone changes nothing, because loaded keys stay in the kernel until a reboot.
- `reconcileQuotas` and `ensureVolume` create the parent as an encryption root when it doesn't exist. Until migrated, an existing unencrypted parent stays as it is, so old and new can run side by side.
- A cell or file operation on a dataset that isn't mounted, usually because its key isn't loaded, fails with a plain message that the data isn't available yet, and the next pass retries. The empty mountpoint directory is never used, because a write there would land outside the dataset, unencrypted.
- Destroying a dataset doesn't need its key.

**After a reboot** datasets stay locked until the runner has its snapshot. Cells already start only from a snapshot, so this adds no new dependency on the backend.

## Limits

- **Old plaintext on disk.** Destroying an unencrypted dataset frees its blocks but doesn't overwrite them. Protection against a stolen disk is only complete once that space has been reused or overwritten, or with full-disk encryption underneath.
- **Old backups.** Earlier `data/backup-*` folders hold plaintext environment variables until they're pruned.
- **Running systems.** Unlocked datasets, the env file on tmpfs and process memory are all readable by root on the runner.
- **Builds.** A build's writable clone of the runtime template (`jails/<release>-build`) sits outside the encrypted roots. Tools can cache tenant data there during a build. It's destroyed afterwards, as freed blocks. Moving these clones under an encrypted root is a possible follow-up.
- **Logs and metrics.** VictoriaLogs and VictoriaMetrics aren't covered. Metrics hold names and sizes, and logs can hold anything a service prints.

## Rotation

Not in the first version, but the format allows it:

- **Platform key:** unwrap and rewrap every namespace key, re-encrypt uploaded certificates' private keys, then replace the file. Nothing else changes.
- **Namespace key:** re-encrypt the namespace's variables, and use `zfs change-key` on its roots, which doesn't rewrite the data.

The `v1` in the ciphertext and the HKDF labels leaves room to change algorithms.

## Migration

The reference rollout ran on FreeBSD 15.1 with ZFS 2.4.2, `feature@encryption` enabled and AES-NI present.

### Before starting

1. Choose a maintenance window for a namespace whose data cannot be interrupted.
2. Have the off-host copy of the platform key in place.

### Steps

1. **Deploy the backend and the console together.** The backend gives every namespace a key, and encrypts all variables in one transaction. The deploy's backup is taken first. Running cells aren't touched. The console must go at the same time, because the records API stops returning variables, so the old environment tab would fail. Afterwards, run `sqlite3 data.db "VACUUM; PRAGMA wal_checkpoint(TRUNCATE);"`, so values freed by earlier edits don't stay in the file's free pages.
2. **Confirm the off-host copy of `platform.key` matches**, if that wasn't done when the key was created.
3. **Deploy the runner, after the backend.** It creates new encryption roots only with a key from the snapshot, so an older backend would make new namespaces fail rather than store data unencrypted. New namespaces are now encrypted. Existing ones keep working unencrypted.
4. **Migrate the namespaces one at a time,** least critical first and the namespace with the shortest allowed outage last. For each namespace:
   1. Mark any release checkout no cell needs as dropped, so only current trees move.
   2. Stop its services with `desired_state` `stopped`, and wait until their cells are gone.
   3. Stop the runner, so nothing recreates a dataset during the move. Other tenants' cells keep running, and cells aren't changed until it's back.
   4. Run `encrypt-namespace.sh move <prefix> <namespace> "<key command>"`, from `runner/etc/`, with `angelcloud-backend namespace-zfs-key <namespace id> --dir data/pb` as the key command, run from the backend's directory. It renames the old datasets to `volumes-old/<ns>` and `repos-old/<ns>`, creates the encrypted roots, copies each dataset with `zfs send | zfs recv`, reapplies its local properties such as `refquota`, `quota`, `exec` and `setuid`, and stops on any difference in names, owners, modes, sizes, times or checksums. Clones become independent datasets, which costs a little disk until the next deploy.
   5. Start the runner, and set the services back to `running`. New cells mount the encrypted datasets.
   6. Check that the service answers. Open the application and check its data before going further.
5. **After you confirm**, run `encrypt-namespace.sh finish <prefix> <namespace>` for each namespace, and destroy the empty leftover root.
6. **Clean up the plaintext.** Prune the old `data/backup-*` folders, and change the secret variable, since an old backup may hold it.

### Rolling back

- **Before the old datasets are destroyed:** stop the services and the runner, run `encrypt-namespace.sh rollback <prefix> <namespace>`, and start again. Anything written since the move is lost.
- **Variables:** the deploy's `data.db` backup holds them in plaintext, until it's pruned in step 6. After that, the old format is gone, and rolling back means decrypting with the platform key.

## Testing

- **Backend:** wrapping and unwrapping, moving certificate keys to the platform key, refusal to start with a missing key, a ciphertext moved to another variable or namespace failing to decrypt, the new read endpoint's access rules, secrets never returned, snapshots carrying only the keys for that runner's namespaces, and the migration.
- **Runner, on real ZFS:** `TestEncryptionOnHost` runs on a throwaway pool, and the header of `encryptionhost_test.go` says how. It covers creating roots with a raw key, a locked dataset being refused, missing and wrong keys, reloading keys after a pool import, clones and promotion, quotas, unencrypted namespaces still working, reading an encrypted volume through nullfs in a jail, destroying without a key, and a marker that's readable in the pool's raw image when unencrypted but not when encrypted.
- **Migration, on real ZFS:** `encrypt-namespace.sh` moved a made-up namespace with a volume, a git store and a cloned release, with the key from the real backend command. Then it rolled back, moved again and finished.
- **Migration, on a copy of a deployment's database:** run with `migrate up`, in a private directory that was then deleted. Every namespace got a distinct key, the original variable values decrypted, the uploaded certificate's key still matched its certificate, `env_vars` lost its plaintext columns and its list and view rules, and a second run changed nothing. A search of the file for the original values of 8 bytes or more found only a public runtime default. The ZFS rehearsal above used made-up data.
- **Reference deployment:** real cells started from encrypted datasets and answered as they did before. The largest namespace had a short planned outage.
- **Not yet tested:** a build on an encrypted dataset, and a real reboot of the host. Reloading keys was only tested with a pool export and import on the development VM.

## Still to decide

- The maintenance window for namespaces that cannot be interrupted.
- Where the off-host copy of the platform key is kept.
