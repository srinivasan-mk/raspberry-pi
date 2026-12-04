# ADR-0008: InfluxDB Cloud (Free Tier) Persistence Inside the Scraper Plugin

- **Status:** Accepted
- **Scope:** Long-term time-series storage for broadband usage & scrape reliability
- **Repositories:** `home-automation/`
- **Related:** [ADR-0002](ADR-0002-go-daemon-ephemeral-polyglot-plugins.md), [ADR-0005](ADR-0005-sdcard-longevity-io-batching-and-ram-logging.md), [ADR-0007](ADR-0007-jio-airfiber-scraper-and-http-redacted-logging.md), [ADR-0010](ADR-0010-infisical-free-tier-env-precedence-zero-yaml.md)

## Context

Scheduled Jio AirFiber scrapes produce time-series measurements (consumed GB, remaining GB, plan quota, run status, error diagnostics) that need historical graphing and retention over weeks/months. Storing a time-series database (local InfluxDB, Prometheus, or growing SQLite WAL files) directly on the Raspberry Pi 4B would create continuous background disk writes on the MicroSD card, eat memory, and require backup/dashboard maintenance. Furthermore, placing InfluxDB persistence logic inside `pi-daemon` would couple the generic Go orchestrator to a specific scraper's metric schema.

## Decision

Persist Jio AirFiber scrape results directly from **`home-automation/plugins/web-scraper/src/core/influxdb.py`** to **InfluxDB Cloud (Free Tier)**:

1. **Separation of Concerns:** Persistence lives inside the `web-scraper` plugin (the domain owner of `jio_airfiber_usage` metrics), keeping `pi-daemon` purely focused on orchestration, MQTT, and scheduling.
2. **Zero Extra Dependencies (`urllib.request`):** `src/core/influxdb.py` formats InfluxDB Line Protocol (`measurement`: `jio_airfiber_usage`, `precision=ns`) and posts via Python standard library `urllib.request` to `/api/v2/write`.
3. **Record Both `SUCCESS` and `FAILED` Runs:** Write data points on both successful usage parses and failed runs (with status tag/field), allowing dashboards and alerts to track scraper uptime/breakage alongside data consumption.
4. **Cloud Configuration via Infisical Env Vars:** Configured exclusively through `INFLUXDB_URL`, `INFLUXDB_ORG`, `INFLUXDB_BUCKET`, and `INFLUXDB_TOKEN` (logging HTTP `204 No Content` on success, redacting `INFLUXDB_TOKEN` in logs).

## Rationale — Why InfluxDB Cloud (Free Tier)

- **Zero MicroSD Flash Wear & Zero Pi RAM/CPU Overhead:** Offloading time-series ingestion, TSM compaction, and dashboard queries to InfluxDB Cloud eliminates local DB compaction writes and background memory usage on the 4B.
- **Zero Cost (`$0/month`):** Hourly/daily Jio AirFiber scrape metrics produce tiny data volumes (a few points per hour), fitting comfortably inside InfluxDB Cloud's free tier without maintenance or cloud billing.
- **Stdlib Simplicity & Decoupling:** Using `urllib.request` with Line Protocol avoids heavy `influxdb-client` dependencies and cleanly skips/logs if `INFLUXDB_TOKEN` is absent in local unit tests.

## Consequences & Trade-offs

- **External Network Dependency for Persistence:** If WAN access drops at exact write time, the point write logs a warning/failure to `stderr` (`pi-daemon` continues normally; plugin execution result still returns to MQTT).
- **Retention Window:** Managed under InfluxDB Cloud free-tier retention policy (`30 days` default bucket retention in InfluxDB Cloud Starter/Free plan unless changed).

## Agent / LLM Actionable Rules

- **DO** keep metric schema and InfluxDB Line Protocol emission inside `plugins/web-scraper/src/core/influxdb.py`, NOT in Go `pi-daemon`.
- **DO** persist **both** `SUCCESS` and `FAILED` scrape outcomes so reliability regressions are visible.
- **DO** read connection details from `INFLUXDB_URL`, `INFLUXDB_ORG`, `INFLUXDB_BUCKET`, and `INFLUXDB_TOKEN`, and redact `INFLUXDB_TOKEN` in all logs.
- **DO NOT** install a local InfluxDB/Prometheus/Grafana server on the Raspberry Pi MicroSD card.
- **Verify:** Check `journalctl -u pi-daemon -n 50 --no-pager` after a Jio scrape for `InfluxDB <- 204`.

## Key Files

- [influxdb.py](../../../home-automation/plugins/web-scraper/src/core/influxdb.py)
- [main.py](../../../home-automation/plugins/web-scraper/src/main.py)
- [infisical.env.example](../../../home-automation/pi-daemon/infisical.env.example)
