# ADR-0005: MicroSD Card Longevity, Write Batching & Volatile/RAM Logging

- **Status:** Accepted
- **Scope:** Storage wear reduction, dirty writeback batching, RAM logging
- **Repositories:** `raspberry-pi/`, `pi-hole/`, `home-automation/`
- **Related:** [sd-card-io-optimization-notes.md](../sd-card-io-optimization-notes.md), [ADR-0004](ADR-0004-pihole-v6-dns-cloud-updater-and-ramcache.md), [ADR-0008](ADR-0008-influxdb-persistence-in-jio-scraper.md)

## Context

The Raspberry Pi 4B boots and runs off a MicroSD card (`/dev/mmcblk0p7`). Continuous small random writes — `atime` metadata updates, frequent ext4 journal commits, `systemd-journald` disk flushes, chatty Pi-hole SQLite query inserts, Metro/Node caches, GitHub runner `_diag` logs, and double scheduler state writes — degrade MicroSD flash endurance and cause I/O wait stalls (`iowait`).

## Decision

Apply a **multi-layered write-batching and RAM-offload architecture** across the OS, Pi-hole, CI runner, and Go daemon:

1. **Filesystem Mount & Ext4 Commit Batching (`apply-fstab-commit.sh`):**
   - Root mount `/dev/mmcblk0p7` options: `defaults,noatime,lazytime,commit=600` (batches ext4 metadata/journal commits to 10-minute windows and avoids read `atime` writes).
2. **Kernel Dirty Page Batching & Swap Policy (`apply-kernel-writeback.sh` -> `99-sdcard-longevity.conf`):**
   - `vm.dirty_background_ratio=30`, `vm.dirty_ratio=60`
   - `vm.dirty_writeback_centisecs=60000`, `vm.dirty_expire_centisecs=60000` (10-minute dirty writeback batching)
   - `vm.vfs_cache_pressure=50`, `vm.swappiness=10`, `vm.page-cluster=0`
   - `2 GiB` compressed RAM swap on `/dev/zram0`; disable disk-backed `dphys-swapfile`.
3. **RAM Offload for Ephemeral Paths & Logs:**
   - `/tmp` (`1.9G` tmpfs) and `/var/tmp` (`256M` tmpfs).
   - `/var/log` backed by **`log2ram` (`256M` tmpfs)**, synced to SD card once daily via `log2ram-daily.timer` (23:55 GMT) and guarded by `/etc/logrotate.d/raspberry-pi-ecosystem` + `/etc/logrotate.d/pihole` (`maxsize 25M`).
   - `systemd-journald` configured with `Storage=volatile`, `RuntimeMaxUse=64M`, `RateLimitIntervalSec=30s`, `RateLimitBurst=1000`.
   - GitHub Actions self-hosted runner diagnostics symlinked: `~/actions-runner/_diag -> /var/log/actions-runner` (inside `log2ram`).
   - `pi-expo-go.service` runs with `TMPDIR=/tmp` and `EXPO_NO_CACHE=1`.
4. **Application & Timer Batching:**
   - Pi-hole v6 (`apply-pihole-batching.sh`): `DBinterval=86400`, `maxDBdays=1` (batched daily FTL query flush).
   - Disabled idle cron/systemd noise: `phpsessionclean.timer` and `man-db.timer`.
   - `scheduler.go`: coalesced schedule execution + last-run state update into **a single atomic `schedules.json` write after run completion** (rather than writing `running` then `success/failed`).

## Rationale

- **Measured Near-Zero Idle Wear:** After Phase 2 optimizations on `192.168.31.32`, a 15-second idle sample over `/sys/block/mmcblk0/stat` observed **`0` reads and `0` writes**.
- **Power-Loss Trade-off Accepted:** With home AC/UPS awareness and remote config stored in git + Infisical + InfluxDB Cloud, up to 10 minutes of uncommitted dirty pages / volatile logs is an acceptable trade-off to multiply MicroSD lifespan.

## Consequences & Trade-offs

- **RAM Usage Monitoring Required:** `log2ram` (`256M`), `/tmp`, and `vmtouch` (`gravity.db`) share physical RAM. Always verify `df -h /var/log` stays well below 256M (`logrotate` `maxsize 25M` prevents `log2ram` overflow).
- **Volatile Logs Across Unclean Reboots:** Because `journald` is `volatile` and `log2ram` flushes daily, transient debug logs since 23:55 GMT are lost if power is yanked abruptly unless `sudo log2ram write` is run manually before reboot.

## Agent / LLM Actionable Rules

- **DO** place any new service temp files in `/tmp` (`TMPDIR=/tmp`) and logs under `/var/log/` with a `logrotate` rule capped below `log2ram` capacity.
- **DO** batch JSON/state persistence writes (atomic write-temp + rename, only on actual state transitions).
- **DO NOT** enable `dphys-swapfile`, switch `journald` to `Storage=persistent`, or lower `commit=600` back to `5`.
- **DO NOT** write uncompressed runner logs or scraper caches directly onto `/dev/mmcblk0p7` when `/tmp` or `/var/log` can host them.
- **Verify:** Inspect `findmnt -no OPTIONS /`, `free -h`, `df -h /var/log /tmp`, `cat /etc/sysctl.d/99-sdcard-longevity.conf`, and `logrotate -d /etc/logrotate.conf`.

## Key Files

- [optimize-sd-card.sh](../../cross-cutting/hardware/optimize-sd-card.sh)
- [apply-fstab-commit.sh](../../cross-cutting/hardware/apply-fstab-commit.sh)
- [apply-kernel-writeback.sh](../../cross-cutting/hardware/apply-kernel-writeback.sh)
- [log2ram-setup.sh](../../cross-cutting/logging/log2ram-setup.sh)
- [logrotate-system.conf](../../cross-cutting/logging/logrotate-system.conf)
- [apply-pihole-batching.sh](../../../pi-hole/scripts/apply-pihole-batching.sh)
- [sd-card-io-optimization-notes.md](../sd-card-io-optimization-notes.md)
