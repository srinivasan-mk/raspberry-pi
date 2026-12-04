# ADR-0006: Dual Client Services — Static Web (`8081`) & Expo Go LAN (`8082`)

- **Status:** Accepted
- **Scope:** Mobile & browser client delivery (`apps/mobile-web`)
- **Repositories:** `home-automation/`, `raspberry-pi/`
- **Related:** [ADR-0003](ADR-0003-emqx-cloud-free-tier-and-mqtt-control-plane.md), [ADR-0005](ADR-0005-sdcard-longevity-io-batching-and-ram-logging.md), [ADR-0011](ADR-0011-ufw-hardening-and-github-actions-self-hosted-cd.md)

## Context

The unified React Native / Expo UI (`home-automation/apps/mobile-web`) must work reliably both:

1. In desktop/mobile **web browsers** on the LAN with fast load times and minimal Raspberry Pi RAM/CPU overhead.
2. In the **Expo Go** mobile app (`exp://192.168.31.32:8082`) without hitting `@expo/cli` Node 20 manifest download/cache stalls (`FileSystemCache` / `node-fetch` `ERR_STREAM_PREMATURE_CLOSE`) or stale hardcoded LAN IPs.

Running a heavy Metro dev server for web browsers wastes hundreds of megabytes of RAM and risks cache churn on the SD card.

## Decision

Deploy **two distinct, purpose-built systemd services** from `home-automation/apps/mobile-web`:

1. **`pi-mobile-web.service` (Port `8081` — Static Production Web):**
   - Build step exports static web assets (`npx expo export --platform web`) to `/opt/pi-web`.
   - Served by Python stdlib HTTP server (`python3 -m http.server 8081`) using ~15 MB RAM with instant page loads.
2. **`pi-expo-go.service` (Port `8082` — Expo Go LAN Packager):**
   - Runs `expo start --host lan --port 8082` so mobile Expo Go clients load `exp://<pi-ip>:8082`.
   - Sets `EXPO_OFFLINE=1`, `EXPO_NO_CACHE=1`, `EXPO_NO_TELEMETRY=1`, and `TMPDIR=/tmp` to prevent `@expo/cli` Node 20 `FileSystemCache`/`node-fetch` `ERR_STREAM_PREMATURE_CLOSE` manifest stalls and avoid MicroSD cache writes.
   - Dynamically computes `REACT_NATIVE_PACKAGER_HOSTNAME` at service start from the Pi's active LAN IP (`hostname -I | cut -d" " -f1`).

## Rationale

- **Decoupled Blast Radius:** Even if Metro (`pi-expo-go`) restarts or is busy bundling for mobile, `http://<pi-ip>:8081` remains up instantaneously on ~15 MB RAM.
- **Node 20 Compatibility:** `EXPO_OFFLINE=1`, `EXPO_NO_CACHE=1`, and `EXPO_NO_TELEMETRY=1` eliminate known external version-check hangs and cache stream errors in `@expo/cli` on Node `20.19.2`.
- **Zero Static Bundle Re-export Overhead on Boot:** `/opt/pi-web` is exported during CI/deploy, not on every boot.

## Consequences & Trade-offs

- **Re-export Required for Web Changes:** Editing UI components requires running `npx expo export --platform web` and updating `/opt/pi-web` (automated by `.github/workflows/ci-and-deploy.yml`) for changes to reflect on port `8081`.
- **Both Ports Allowed on LAN UFW:** UFW permits `8081/tcp` and `8082/tcp` only from private LAN subnets (`192.168.0.0/16` and `10.0.0.0/8`).

## Agent / LLM Actionable Rules

- **DO** preserve separate systemd services `pi-mobile-web.service` (`:8081`) and `pi-expo-go.service` (`:8082`).
- **DO** keep `EXPO_OFFLINE=1`, `EXPO_NO_CACHE=1`, `EXPO_NO_TELEMETRY=1`, `TMPDIR=/tmp`, and dynamic `REACT_NATIVE_PACKAGER_HOSTNAME` in `pi-expo-go.service`.
- **DO NOT** replace `:8081` static serving with an always-on Metro web dev server.
- **Verify:** `curl -I http://127.0.0.1:8081` (`200 OK`) and `curl -s http://127.0.0.1:8082/status` (`packager-status:running`).

## Key Files

- [pi-mobile-web.service](../../../home-automation/apps/mobile-web/scripts/pi-mobile-web.service)
- [install-web-service.sh](../../../home-automation/apps/mobile-web/scripts/install-web-service.sh)
- [pi-expo-go.service](../../../home-automation/apps/mobile-web/scripts/pi-expo-go.service)
- [install-expo-service.sh](../../../home-automation/apps/mobile-web/scripts/install-expo-service.sh)
