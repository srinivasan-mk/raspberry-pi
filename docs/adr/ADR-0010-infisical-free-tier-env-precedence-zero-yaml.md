# ADR-0010: Infisical Cloud (Free Tier), Env Precedence & Zero Local `config.yaml`

- **Status:** Accepted
- **Scope:** Secret management, runtime configuration, zero plaintext YAML on Pi
- **Repositories:** `home-automation/`, `raspberry-pi/`
- **Related:** [ADR-0003](ADR-0003-emqx-cloud-free-tier-and-mqtt-control-plane.md), [ADR-0008](ADR-0008-influxdb-persistence-in-jio-scraper.md), [ADR-0011](ADR-0011-ufw-hardening-and-github-actions-self-hosted-cd.md)

## Context

Previously, sensitive credentials (`BROKER_PASSWORD`, Jio AirFiber phone number, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `INFLUXDB_TOKEN`, `SMS_GATEWAY_URL`) were stored in `/opt/pi-daemon/config.yaml` on the Raspberry Pi. Keeping plaintext production secrets inside YAML files on the MicroSD card creates secret rotation friction, deployment overwrite risks, and credential sprawl across machines.

## Decision

Adopt **Infisical Cloud (Free Tier)** with Machine Identity **Universal Auth**, eliminate `/opt/pi-daemon/config.yaml` on the Pi, and make `pi-daemon` cleanly environment-driven:

1. **Runtime Secret Injection (`/opt/pi-daemon/run-daemon.sh` & `pi-daemon.service`):**
   - `pi-daemon.service` loads `EnvironmentFile=-/etc/infisical/pi-daemon.env` (root/owner readable mode `0600` containing only `INFISICAL_PROJECT_ID`, `INFISICAL_ENV=prod`, `INFISICAL_CLIENT_ID`, `INFISICAL_CLIENT_SECRET`).
   - `run-daemon.sh` runs `infisical login --method=universal-auth --silent --plain` -> obtains short-lived `INFISICAL_TOKEN` -> runs `infisical run --projectId ... --env prod -- /opt/pi-daemon/pi-daemon`, injecting all secrets (`Injecting 20 Infisical secrets` observed at boot) purely into process memory.
   - `/opt/pi-daemon/config.yaml` has been **removed** from the Pi.
2. **Environment-First Configuration & Graceful Fallback (`internal/config/config.go`):**
   - `config.go` initializes full defaults and default plugin definitions (`web-scraper`, `messaging`, `pihole`) even when `config.yaml` is absent on disk.
   - Environment variables always override YAML values (`BROKER_HOST`, `BROKER_PORT`, `BROKER_USERNAME`, `BROKER_PASSWORD`, `BROKER_USE_TLS`, `SCHEDULER_STATE_FILE`, `INFISICAL_*`, etc.).
3. **Runner Env Precedence (`internal/runner/runner.go`):**
   - Process/Infisical environment variables strictly override empty strings or stale `config.yaml` plugin `env` entries passed down to child plugins (so e.g. `TELEGRAM_CHAT_ID`, `INFLUXDB_TOKEN`, `JIO_MOBILE_NUMBER` injected by Infisical are never masked by empty YAML keys).

## Rationale — Why Infisical Cloud (Free Tier)

- **Zero Cost (`$0/month`):** Infisical Cloud Free Tier supports projects, environments (`dev`/`prod`), and Universal Auth machine identities needed for single-host home automation.
- **No Production Secrets in `/opt/pi-daemon/config.yaml` or Git:** Only bootstrap Machine Identity credentials reside in `/etc/infisical/pi-daemon.env` (`0600`, provisioned automatically by GitHub Actions Secrets in CI/CD).
- **Centralized Rotation & Auditability:** Updating `TELEGRAM_CHAT_ID`, `INFLUXDB_TOKEN`, or `BROKER_PASSWORD` in Infisical UI + `sudo systemctl restart pi-daemon` takes effect immediately with zero SSH file edits.
- **Offline / Fallback Continuity:** If `INFISICAL_*` env vars are absent (e.g., local dev testing), `run-daemon.sh` cleanly falls back to running `/opt/pi-daemon/pi-daemon` directly with environment variables or an optional local YAML file.

## Consequences & Trade-offs

- **Boot-Time Internet Requirement for Secret Fetch:** Restarting `pi-daemon` while Infisical auth is configured requires outbound HTTPS reachability to Infisical Cloud to fetch the 20 secrets into memory. Once running, secrets stay in process env.
- **Three Bootstrap Variables in `/etc/infisical/pi-daemon.env`:** `INFISICAL_PROJECT_ID`, `INFISICAL_CLIENT_ID`, and `INFISICAL_CLIENT_SECRET` must be present on the host (`0600`), managed via GitHub Actions repo secrets (`ADR-0011`).

## Agent / LLM Actionable Rules

- **DO NOT** recreate `/opt/pi-daemon/config.yaml` on `192.168.31.32` or commit real secrets/tokens to any file in any repo.
- **DO** ensure new plugin secrets are referenced as env vars inside `pi-daemon/infisical.env.example` and `config.example.yaml`, and preserved by `runner.go` env precedence.
- **DO NOT** run systemd units with world-readable env files; keep `/etc/infisical/pi-daemon.env` at `chmod 600`.
- **Verify:** `journalctl -u pi-daemon -n 30 --no-pager` shows `Injecting ... Infisical secrets` and `sudo ls -la /opt/pi-daemon/config.yaml` confirms absence (`No such file or directory`).

## Key Files

- [run-daemon.sh](../../../home-automation/pi-daemon/scripts/run-daemon.sh)
- [pi-daemon.service](../../../home-automation/pi-daemon/scripts/pi-daemon.service)
- [config.go](../../../home-automation/pi-daemon/internal/config/config.go)
- [runner.go](../../../home-automation/pi-daemon/internal/runner/runner.go)
- [infisical.env.example](../../../home-automation/pi-daemon/infisical.env.example)
- [config.example.yaml](../../../home-automation/pi-daemon/config.example.yaml)
