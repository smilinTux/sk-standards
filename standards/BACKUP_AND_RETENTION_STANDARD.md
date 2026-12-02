# Backup & Retention Standard

How every `sk*` node backs up **sovereign state** so it survives disk loss,
corruption, or a bad migration — with enough depth to roll back days, weeks,
months, or a year, and without unbounded growth.

The governing principle: **back up what you cannot regenerate; skip what you
can.** A backup that also hauls rebuildable indexes and transient churn is too
heavy to keep on a rotation, which is how operators end up with *one* stale copy
instead of a deep history.

Reference implementation: `skcapstone` — `scripts/skcapstone-gfs-backup.sh` +
[`docs/BACKUP.md`](https://github.com/smilinTux/skcapstone/blob/main/docs/BACKUP.md).

---

## 1. The retention scheme — Grandfather-Father-Son (GFS)

Scheduled backups MUST use a GFS rotation with a pruner, not an ever-growing
pile. The baseline depths (tune per node; keep the four tiers):

| Tier | Keep | Promoted |
| ---- | ---- | -------- |
| **daily** (Son) | 14 | every run |
| **weekly** (Father) | 8 | Sundays |
| **monthly** (Grandfather) | 12 | 1st of month |
| **yearly** | 2 | Jan 1 |

- Each tier is a directory; the daily run writes today's archive, then **copies**
  it up to weekly/monthly/yearly on the promotion boundary.
- A **pruner runs every execution** and keeps the newest N per tier — so
  steady-state size is bounded and predictable (`Σ tier_keep × archive_size`).
- Retention depths are **config at the top of the script**, not scattered magic
  numbers.

## 2. What is backed up vs. skipped

Classify every path as **irreplaceable** (back up) or **rebuildable / transient**
(skip):

| Class | Examples | Action |
| ----- | -------- | ------ |
| Irreplaceable state | flat memory tiers, soul, identity, trust, seeds, config, coordination, journal, key material, song/emotional anchors | **archive** |
| Rebuildable | vector store (Chroma/pgvector), SQLite `index.db` + WAL — reconstruct from the flat source of truth | **skip** (rebuild on restore) |
| Transient | comms queues (inbox/outbox/acks), logs, subconscious/whisper caches, media renders, voices | **skip** |
| Never | venvs, `__pycache__`, `node_modules`, `.stversions`, lock/pid/tmp/sync-conflict files, **the backup dir itself** | **skip** |

Skipping the rebuildable index is the difference between a ~1 GB and a ~80 MB
archive — the small one is what makes a deep rotation affordable. This mirrors
the source-of-truth split in the
[Architecture standard](./ARCHITECTURE_AND_DATAFLOW_STANDARD.md): flat files are
canonical; indexes are derived.

## 3. Integrity, safety, and location

- **Checksums.** Every archive carries a matching `*.sha256` sidecar; restore
  verifies (`sha256sum -c`) **before** unpacking.
- **Disk guard.** The job refuses to run below a free-space floor (e.g. 2 GB)
  and alerts (`sk-alert`) rather than pushing a full disk over the edge. A
  backup must never *cause* the outage it protects against.
- **No self-nesting.** The rotation directory is excluded from its own archive.
- **No symlink escape.** Never follow symlinks out of the backup root; skip
  convenience symlinks so nothing is archived twice.
- **3-2-1 aspiration.** Local rotation is the floor. Where the state is
  high-value, keep at least one copy **off the box** (another host / removable
  mount / sovereign object store). Encrypt off-box copies at rest per the
  [Cryptography standard](./CRYPTOGRAPHY_STANDARD.md).
- **Secrets in backups** follow the same "names/handles, not plaintext values"
  posture as everywhere else — sealed key material stays sealed in the archive.

## 4. Scheduling

- A scheduled backup is a **cron / systemd-timer job**, decoupled from any
  long-running daemon (so it still runs when the daemon is down).
- Pick a **quiet slot distinct** from the housekeeping/prune window.
- **Idempotent install** — the installer greps for the job before adding it, so
  re-running never duplicates the schedule.
- **Log every run** (start / archive path + size / rotation summary) to a
  predictable path.

## 5. Restore is part of the standard

A backup you can't restore is not a backup. The repo's `SOP.md` / backup doc
MUST document the exact restore path, including the **index-rebuild step** for
anything skipped in §2:

```bash
sha256sum -c <archive>.sha256          # verify
tar -xzf <archive> -C /restore/root    # unpack irreplaceable state
<rebuild-index-command>                # e.g. skmemory reindex
```

Backup and [housekeeping](https://github.com/smilinTux/skcapstone/blob/main/docs/HOUSEKEEPING.md)
are inverses: housekeeping **prunes what you never read again**; backup
**preserves what you can never regenerate**. A compliant node runs both.

## 6. Endpoint backups (laptops and workstations)

Laptops and workstations hold data that is on no server: whatever a person made
on them. They are also the devices most likely to be lost, stolen, or
compromised, and they are off, asleep or away when a schedule fires. The rules
in sections 1 to 5 still apply; these are the endpoint-specific ones.

Reference implementation: smilinTux/skstacks
[`v1/ansible/optional/skbackup/clients/windows-wsl/`](https://github.com/smilinTux/skstacks/tree/main/v1/ansible/optional/skbackup/clients/windows-wsl)
(restic, a Windows laptop together with its WSL distro, Backblaze B2 in
production). It was distilled from a laptop whose drive failed with no copy
anywhere else.

### 6.1 One repository, one bucket, one key per device

- Each device backs up to **its own bucket** (or equivalent isolated
  repository), with an **access key scoped to that bucket only**, read and
  write. Never the account's master key, never a key shared with servers or
  other devices.
- Why: a compromised laptop holds its key. Scoping means that key cannot read,
  overwrite or delete any other device's or any server's backups.

### 6.2 Encrypted on the device

- Data is **encrypted client side before it leaves the device** (restic does
  this by default). The bucket's own server-side encryption is defence in
  depth, never the only layer.
- The repository password is the only way to read the backups. It lives in a
  **password manager** (ideally two people's), never only on the device it
  protects, and is never printed, pasted, logged or committed (section 6.6).

### 6.3 History the device cannot erase

- The device runs **backup and `forget` only**. `forget` removes snapshot
  records; the data stays until a `prune`.
- **`prune` runs on a trusted server**, on its own schedule (monthly is
  enough), never on the device.
- The bucket's lifecycle **keeps deleted and hidden object versions for a
  window (30 days baseline)**. A compromised device whose key deletes objects
  directly still leaves them recoverable for that window. This costs storage
  and is deliberate: for endpoints the undo window outweighs the cost.
- Retention uses the GFS depths of section 1 through `forget`
  (`--keep-daily 14 --keep-weekly 8 --keep-monthly 12`), per device part.

### 6.4 Schedule for a machine that is not always on

- Schedule with catch-up: a start missed while the device was asleep or off
  runs as soon as it is back (Windows Task Scheduler `StartWhenAvailable`,
  systemd `Persistent=true`). Allow battery.
- Read open files from a **filesystem snapshot** where the OS has one (VSS on
  Windows via `--use-fs-snapshot`), so mail stores, browser profiles and
  databases copy consistently.
- Skip what is regenerable (section 2): caches, temp, browser caches,
  `node_modules`, virtual environments, and **VM or WSL disk images**, which
  are single huge files that change every day.
- **Windows with WSL is two parts, one repository.** The Windows profiles run
  as SYSTEM (VSS needs it). WSL distros belong to the user and SYSTEM cannot
  start them, so the WSL home runs as the logged-on user, daily and at logon.
  The two parts use **distinct host names** (`<computer>` and
  `<computer>-wsl`) so their snapshots and `forget` never mix.

### 6.5 Staleness is alerted from outside

- A device cannot report that it stopped backing up, so a **trusted server
  checks the repository** on a schedule (hourly) and alerts when a device
  part's newest snapshot is **older than 36 hours** (one missed day plus slack
  for a device that was off overnight), is missing, or the repository cannot be
  read. One alert thread per device part, resolved when backups resume.
- The checking server holds its own copy of the credentials (section 6.6); the
  device never talks to the alerting system.

### 6.6 Secrets on the device and the server

- The credentials (repository, password, key ID, key) live in one env file per
  place, readable only by the account that runs the backup: on Windows a
  folder under `C:\ProgramData` with inheritance removed and ACL **SYSTEM and
  Administrators** only; on Linux and WSL **mode 600**; on the checking server
  mode 600.
- Scripts load the file into their own process and never echo it. Installers
  never write secrets; the operator places the file from the password manager
  and deletes the downloaded copy.

### 6.7 Restore test is the proof

- A device backup counts only after a **restore test**: restore a file and
  **compare its hash** with the original. Repeat it from a machine that is not
  the device (the checking server), because that is the machine you will have
  when the device is gone.
- A replacement device restores with nothing but restic, the env values from
  the password manager, and network access.

---

## 7. Per-repo / per-node compliance checklist

- [ ] Scheduled backup on a **GFS rotation** (4 tiers) with a **pruner** — not an
      unbounded pile.
- [ ] Archives the **irreplaceable** state; **excludes** rebuildable indexes +
      transient churn (§2).
- [ ] Per-archive **`.sha256`** integrity sidecar.
- [ ] **Free-space guard** + alert; excludes its own dir; no symlink escape.
- [ ] Retention depths + free-space floor are **config**, not magic numbers.
- [ ] Job is a **cron/timer** (daemon-independent), idempotently installed, and
      **logged**.
- [ ] `SOP.md` documents the **restore path incl. index rebuild** — and it's been
      tested at least once.
- [ ] High-value state has **≥1 off-box copy**, encrypted at rest.

Endpoints (section 6):

- [ ] Own bucket and an access key scoped to it; no shared or master key on the device.
- [ ] Encrypted client side; repository password in a password manager, not only on the device.
- [ ] Device runs backup and `forget` only; `prune` runs on a trusted server; bucket keeps
      deleted versions for at least 30 days.
- [ ] Catch-up schedule, filesystem snapshot for open files, caches and disk images excluded;
      on Windows with WSL, two parts with distinct host names.
- [ ] Server-side staleness alert at 36 h (or a stated window).
- [ ] Credentials file restricted (SYSTEM + Administrators, or mode 600), never echoed.
- [ ] Restore test with a hash compare, done from another machine at least once.
