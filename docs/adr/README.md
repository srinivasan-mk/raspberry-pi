# Architecture Decision Records (ADRs)

This directory is the canonical, machine-readable architectural memory for the 3-repository Raspberry Pi 4B ecosystem (`raspberry-pi/`, `home-automation/`, and `pi-hole/`).

> [!IMPORTANT]
> **Instructions for AI / LLM Agents:** Read this index and the ADRs relevant to your task **before** modifying infrastructure, Go daemon code, plugins, React Native/Expo clients, Pi-hole configs, or deployment workflows. Follow the **Agent / LLM Actionable Rules** (`DO` / `DO NOT` / `Verify`) in each ADR verbatim. Never re-introduce a rejected pattern (for example, local plaintext `config.yaml`, `dphys-swapfile`, fake fallback scraper data, or extra-repo `go.mod` dependencies without preserving sibling `replace` paths).

---

## Decision Index

| ID | Title | Primary Scope | Status |
| :--- | :--- | :--- | :--- |
| [ADR-0001](ADR-0001-three-repo-ecosystem-segregation.md) | Three-Repository Domain Segregation & Sibling Workspace | All 3 repos | Accepted |
| [ADR-0002](ADR-0002-go-daemon-ephemeral-polyglot-plugins.md) | Go Edge Orchestrator & Ephemeral Stdin/Stdout Plugins | `home-automation/pi-daemon`, `plugins/*` | Accepted |
| [ADR-0003](ADR-0003-emqx-cloud-free-tier-and-mqtt-control-plane.md) | EMQX Cloud Serverless (Free Tier) & MQTT Control Plane | `pi-daemon`, `apps/mobile-web`, `cross-cutting/contracts` | Accepted |
| [ADR-0004](ADR-0004-pihole-v6-dns-cloud-updater-and-ramcache.md) | Pi-hole v6 DNS Sinkhole, Stdlib Cloud Updater & `vmtouch` RAM Cache | `pi-hole/`, `home-automation/plugins/pihole` | Accepted |
| [ADR-0005](ADR-0005-sdcard-longevity-io-batching-and-ram-logging.md) | MicroSD Card Longevity, Write Batching & Volatile/RAM Logging | `raspberry-pi/cross-cutting/*`, `pi-hole/`, `home-automation/` | Accepted |
| [ADR-0006](ADR-0006-dual-expo-client-services.md) | Dual Client Services: Static Web (`8081`) & Expo Go LAN (`8082`) | `home-automation/apps/mobile-web` | Accepted |
| [ADR-0007](ADR-0007-jio-airfiber-scraper-and-http-redacted-logging.md) | Jio AirFiber Playwright Scraper, Strict Failures & Redacted HTTP Logging | `home-automation/plugins/web-scraper` | Accepted |
| [ADR-0008](ADR-0008-influxdb-persistence-in-jio-scraper.md) | InfluxDB Cloud (Free Tier) Persistence Inside the Scraper Plugin | `home-automation/plugins/web-scraper` | Accepted |
| [ADR-0009](ADR-0009-customizable-scheduler-and-notifications.md) | Customizable Pi Orchestrator Schedulers & Multi-Channel Alerts | `pi-daemon/internal/scheduler`, `apps/mobile-web` | Accepted |
| [ADR-0010](ADR-0010-infisical-free-tier-env-precedence-zero-yaml.md) | Infisical Cloud (Free Tier), Env Precedence & Zero Local `config.yaml` | `pi-daemon`, `/etc/infisical/pi-daemon.env` | Accepted |
| [ADR-0011](ADR-0011-ufw-hardening-and-github-actions-self-hosted-cd.md) | UFW Network Hardening & GitHub Actions Self-Hosted ARM64 CD | `raspberry-pi/cross-cutting/security`, `.github/workflows` | Accepted |

---

## Zero-Cost Cloud / Free-Tier Stack Rationale

A core architectural principle across this ecosystem is **zero recurring SaaS/VPS cost** paired with **minimal Raspberry Pi MicroSD write wear and NAT traversal overhead**:

| Service | Tier | Replaces / Avoided Alternative | Primary Architectural Reasons | ADR |
| :--- | :--- | :--- | :--- | :--- |
| **EMQX Cloud Serverless** | Free Tier | Self-hosted Mosquitto + router port-forwarding / Dynamic DNS / VPS | Pi sits behind home NAT/CGNAT (`raspbian-lite`). Outbound TLS `8883` + browser/mobile WSS `8084` connect from anywhere with zero port exposure, managed TLS certs, LWT, and retained topics; swappable via `BROKER_HOST`/`BROKER_PORT`/`BROKER_USE_TLS`. | [ADR-0003](ADR-0003-emqx-cloud-free-tier-and-mqtt-control-plane.md) |
| **InfluxDB Cloud** | Free Tier | Local InfluxDB / SQLite / Prometheus on Raspberry Pi | Writing high-cardinality time-series DB segments directly to MicroSD accelerates flash wear and consumes Pi RAM. Stdlib `urllib.request` pushes Line Protocol (`precision=ns`) over HTTPS at `$0` cost with managed retention and dashboards. | [ADR-0008](ADR-0008-influxdb-persistence-in-jio-scraper.md) |
| **Infisical Cloud** | Free Tier | Plaintext `/opt/pi-daemon/config.yaml` or committed `.env` files | Machine Identity Universal Auth injects 20 runtime secrets into `pi-daemon` memory via `infisical run` at boot without storing secret tokens in git or `/opt/pi-daemon/config.yaml`. Supports centralized rotation & auditability. | [ADR-0010](ADR-0010-infisical-free-tier-env-precedence-zero-yaml.md) |
| **Telegram Bot API / WhatsApp (Baileys)** | Free | Paid SMS / Push gateways (Twilio, SNS, APNs/FCM server) | Zero per-message cost for scheduled telemetry alerts (`TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID`, or paired `baileys` session). | [ADR-0009](ADR-0009-customizable-scheduler-and-notifications.md) |
| **GitHub Actions + Self-Hosted ARM64 Runner** | Free | Paid CI minutes / external deployment SaaS / manual `scp` | Ubuntu runner validates `go test ./...`, TypeScript, and Python before deploying directly on `raspbian-lite` (`self-hosted`, `Linux`, `ARM64`, `raspbian-lite`, `rpi4b-admin`). | [ADR-0011](ADR-0011-ufw-hardening-and-github-actions-self-hosted-cd.md) |

---

## Global Invariants Quick Reference

- **Target Host:** `raspbian-lite` (`192.168.31.32` / `pi.hole`), Raspberry Pi 4B, Debian GNU/Linux 13 (Trixie) `aarch64`, SSH user `rpi4b-admin`.
- **Workspace Layout:** Sibling directories `raspberry-pi/`, `home-automation/`, and `pi-hole/` under `source/repos/`.
- **Contract Single Source of Truth:** Wire payloads and MQTT topic helpers live in `raspberry-pi/cross-cutting/contracts/` (`go/contracts.go` and `types/contracts.ts`).
- **Fail-Loud Automation:** Scrapers and plugins must emit explicit `FAILED` envelopes on errors — never fabricate fallback metrics.
- **No Secrets in Git or Docs:** Store only env var names (e.g., `INFISICAL_CLIENT_ID`, `INFLUXDB_TOKEN`, `BROKER_PASSWORD`) in repositories.
