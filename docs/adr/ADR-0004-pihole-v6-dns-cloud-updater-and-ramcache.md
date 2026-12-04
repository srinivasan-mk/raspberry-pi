# ADR-0004: Pi-hole v6 DNS Sinkhole, Stdlib Cloud Updater & `vmtouch` RAM Cache

- **Status:** Accepted
- **Scope:** Network DNS ad-blocking, cloud list syncing, local FTL optimization
- **Repositories:** `pi-hole/`, `home-automation/plugins/pihole/`
- **Related:** [ADR-0001](ADR-0001-three-repo-ecosystem-segregation.md), [ADR-0005](ADR-0005-sdcard-longevity-io-batching-and-ram-logging.md)

## Context

The Raspberry Pi acts as the home LAN DNS resolver via **Pi-hole v6 (`pihole-FTL`)**. Several requirements shaped the DNS subsystem:

1. Blocklist/whitelist URLs may be hosted on raw URLs, **League of Legends (LoL) style plain host lists**, **Google Sheets** exports, or **Google Drive remote SQLite databases**.
2. Indian banking, UPI, Aadhaar/gov, Jio, and streaming services break under aggressive global adlists and require curated India-specific regexes and domain whitelists.
3. Large `gravity.db` databases (`~548M` on this host) suffer MicroSD read stalls unless pinned in RAM, while FTL query DB flushes (`DBinterval`) must be batched for MicroSD longevity.
4. Installing heavy `pip` packages (`pandas`, `gspread`, `sqlite` wrappers) on the Pi adds maintenance friction on Debian Trixie system Python.

## Decision

Standardize the `pi-hole/` repository around **Pi-hole v6 + zero-dependency Python 3 stdlib automation + RAM pinning**:

1. **Zero-Dependency `pihole-cloud-updater.py`:** Written strictly in Python 3 standard library (`urllib`, `csv`, `sqlite3`, `subprocess`, etc.) with zero third-party `pip` installs. Supports:
   - Plain/Adblock/Hosts/LoL lists, Google Sheets CSV exports, and Google Drive SQLite database downloads.
   - Atomic `gravity.db` safety backups before sync/rebuild.
   - Automated daily execution at **03:30 AM** via `pihole-cloud-updater.timer` -> `pihole-cloud-updater.service`.
2. **Curated India Compatibility & Router Integration:** Maintains India UPI/banking/gov whitelists and regex rules (`whitelist_domains`, `regex_rules`), conditional forwarding (`192.168.31.1`), and CNAME/PTR hygiene.
3. **RAM Caching (`pihole-gravity-ramcache.service`):** Uses `vmtouch` (`vmtouch -dl /etc/pihole/gravity.db` and `gravity_old.db`) so FTL lookups hit RAM rather than MicroSD random reads.
4. **Pi-hole v6 API First in Automation (`home-automation/plugins/pihole/main.py`):** Queries the local FTL v6 HTTP API (`http://127.0.0.1/api/stats/summary`) for status/metrics, falling back cleanly to CLI (`pihole status`, `pihole enable`, `pihole disable`, `pihole -g`).

## Rationale

- **Resilience at Boot & Upgrades:** Pure Python stdlib never breaks across Raspbian/Debian Python minor bumps or missing virtualenvs.
- **Sub-Millisecond DNS Lookups:** Locking `gravity.db` in memory via `vmtouch` eliminates SD-card read latency spikes during DNS resolution.
- **Clean Separation:** `pi-hole/` owns DNS lists, `FTL` config, and deployment (`deploy.sh` / `deploy.ps1`); `home-automation/plugins/pihole` only issues high-level control actions (`status`, `enable`, `disable`, `update-gravity`).

## Consequences & Trade-offs

- **RAM Reservation:** `vmtouch` pinning `gravity.db` (`~548M`) consumes significant RAM on the 4B; memory headroom must be monitored when sizing `log2ram` (`256M`), `zram` (`2 GiB`), and concurrent Playwright browser runs.
- **Pi-hole v6 CLI/TOML Conventions:** Pi-hole v6 uses `pihole-FTL` CivetWeb on ports `80/443` and `pihole.toml` (`DBinterval`, `maxDBdays`) rather than legacy v5 `lighttpd` + `pihole-FTL.conf`.

## Agent / LLM Actionable Rules

- **DO** keep `pihole-cloud-updater.py` 100% Python 3 stdlib (zero external PyPI dependencies).
- **DO** target Pi-hole **v6** conventions (`pihole-FTL`, `pihole.toml`, `/api/stats/summary`), never legacy `lighttpd` or `/etc/pihole/pihole-FTL.conf` unless migrating.
- **DO NOT** disable `pihole-gravity-ramcache.service` or run unbacked `gravity.db` destructive SQL writes.
- **Verify:** Check `systemctl status pihole-FTL pihole-gravity-ramcache pihole-cloud-updater.timer` and `python3 -m py_compile` on updater/plugin scripts.

## Key Files

- [README.md](../../../pi-hole/README.md)
- [deploy.sh](../../../pi-hole/deploy.sh)
- [deploy.ps1](../../../pi-hole/deploy.ps1)
- [apply-pihole-batching.sh](../../../pi-hole/scripts/apply-pihole-batching.sh)
- [main.py](../../../home-automation/plugins/pihole/main.py)
