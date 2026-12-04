# ADR-0003: EMQX Cloud Serverless (Free Tier) & MQTT Control Plane

- **Status:** Accepted
- **Scope:** Remote & LAN command/telemetry transport
- **Repositories:** `home-automation/`, `raspberry-pi/`
- **Related:** [ADR-0001](ADR-0001-three-repo-ecosystem-segregation.md), [ADR-0009](ADR-0009-customizable-scheduler-and-notifications.md), [ADR-0010](ADR-0010-infisical-free-tier-env-precedence-zero-yaml.md), [ADR-0011](ADR-0011-ufw-hardening-and-github-actions-self-hosted-cd.md)

## Context

The mobile/web control UI (`apps/mobile-web`) must control the Raspberry Pi (`pi-daemon`), submit live OTPs during web automation, view execution results, and manage schedules from **both** the local LAN and external mobile networks. Exposing an HTTP REST API or self-hosted MQTT broker on the Raspberry Pi directly to the internet would require router port forwarding, dynamic DNS, TLS certificate management (Let's Encrypt renewals on a home connection), and punch holes through NAT/CGNAT and UFW.

## Decision

Use **EMQX Cloud Serverless (Free Tier)** as the managed MQTT message broker and control-plane bus between `pi-daemon` and client apps:

1. **Dual Transport Endpoints (Broker Config via Env Vars):**
   - **Edge Daemon (`pi-daemon/internal/broker/client.go`):** Outbound **MQTTS (TLS)** on port `8883` (`BROKER_HOST`, `BROKER_PORT=8883`, `BROKER_USE_TLS=true`, `BROKER_USERNAME`, `BROKER_PASSWORD`).
   - **Mobile / Web UI (`apps/mobile-web/src/services/mqttService.ts`):** Browser/Expo **WSS (WebSocket over TLS)** on port `8084` path `/mqtt`.
2. **Canonical Topic Hierarchy:**
   - `pi/commands/{plugin}/{action}` — Client -> Daemon (`CommandEnvelope`)
   - `pi/events/{plugin}/result` — Daemon -> Client (`PluginResultEnvelope`)
   - `pi/interactive/{sessionId}/prompt` — Daemon -> Client (`INTERACTIVE_PROMPT`)
   - `pi/interactive/{sessionId}/response` — Client -> Daemon (OTP / user input)
   - `pi/telemetry/health` — Daemon -> Client (retained heartbeat + Uptime + LWT `offline` payload on abrupt disconnect)
   - `pi/schedules/command` — Client -> Daemon (`LIST|UPSERT|DELETE|RUN_NOW|TOGGLE`)
   - `pi/schedules/state` — Daemon -> Client (retained full scheduler list & last run states)
   - `pi/events/scheduler/notification` — Daemon -> Client (push-like event for in-app alerts)
3. **Zero Inbound Ports Needed for Remote Control:** Because `pi-daemon` initiates an outbound TCP connection to EMQX Cloud, UFW can block all external inbound traffic to `pi-daemon`.

## Rationale — Why EMQX Cloud Serverless (Free Tier)

- **Zero Cost (`$0/month`):** Free Serverless tier provides sufficient connections, session quota, and monthly traffic for a single Pi daemon plus a handful of mobile/web clients.
- **NAT & CGNAT Traversal:** Home broadband (e.g., Jio AirFiber) often uses CGNAT where inbound port forwarding is impossible. Outbound persistent TLS (`8883`) solves remote access immediately.
- **Managed TLS & Auth:** Eliminates maintaining Mosquitto password files, TLS cert renewals, and public DNS records on the Pi.
- **Dual Protocol Native Support:** Supports native TCP MQTTS (`8883`) for Go `paho.mqtt.golang` and WSS (`8084 /mqtt`) for browser/React Native `mqtt.js` out of the box.
- **Clean Escape Hatch:** All broker settings are parameterized via `BROKER_HOST`, `BROKER_PORT`, `BROKER_USE_TLS`, `BROKER_USERNAME`, and `BROKER_PASSWORD`, so migrating to a self-hosted Mosquitto or Tailscale setup later requires zero code changes.

## Consequences & Trade-offs

- **Internet Dependency for MQTT:** Remote and mobile-web commands traverse EMQX Cloud Serverless; if WAN internet drops, cloud MQTT pauses until reconnect (local Pi-hole DNS `53` and local static web `:8081` keep working offline, and `paho.mqtt.golang` auto-reconnects when internet returns).
- **Retained Topic Hygiene:** `pi/telemetry/health` and `pi/schedules/state` use retained messages; clients receive immediate state on connect without polling.
- **Free-Tier Quotas:** Avoid high-frequency (>1 Hz) telemetry publishing; keep heartbeats and retained publishes purposeful to remain well within Serverless quotas.

## Agent / LLM Actionable Rules

- **DO** configure broker credentials via Infisical (`BROKER_HOST`, `BROKER_PORT`, `BROKER_USERNAME`, `BROKER_PASSWORD`, `BROKER_USE_TLS`), never hardcoding passwords in source code or ADRs.
- **DO** keep `pi/telemetry/health` and `pi/schedules/state` published with `retained=true`, and preserve the MQTT Last Will & Testament (`offline`).
- **DO NOT** open inbound MQTT ports on UFW (`1883`/`8883`/`8084`) or expose `pi-daemon` directly to the internet.
- **DO NOT** publish chatty per-second telemetry loops that could burn EMQX Serverless monthly message quotas.
- **Verify:** `journalctl -u pi-daemon -n 30 --no-pager` should show MQTT connection + LWT setup, and subscribed clients immediately receive retained `pi/telemetry/health`.

## Key Files

- [client.go](../../../home-automation/pi-daemon/internal/broker/client.go)
- [mqttService.ts](../../../home-automation/apps/mobile-web/src/services/mqttService.ts)
- [BrokerSettingsModal.tsx](../../../home-automation/apps/mobile-web/src/components/BrokerSettingsModal.tsx)
- [contracts.go](../../cross-cutting/contracts/go/contracts.go)
