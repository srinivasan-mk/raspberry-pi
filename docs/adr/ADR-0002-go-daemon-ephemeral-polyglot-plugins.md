# ADR-0002: Go Edge Orchestrator & Ephemeral Stdin/Stdout Plugins

- **Status:** Accepted
- **Scope:** Edge execution model (`pi-daemon` <-> plugins)
- **Repositories:** `home-automation/`, `raspberry-pi/`
- **Related:** [ADR-0001](ADR-0001-three-repo-ecosystem-segregation.md), [ADR-0007](ADR-0007-jio-airfiber-scraper-and-http-redacted-logging.md), [ADR-0010](ADR-0010-infisical-free-tier-env-precedence-zero-yaml.md)

## Context

The Raspberry Pi 4B runs `pihole-FTL` (plus `548M` RAM-cached `gravity.db`), `log2ram` (`256M`), `pi-mobile-web`, `pi-expo-go`, and a GitHub Actions runner simultaneously. Keeping multiple long-lived Python, Playwright Chromium, and Node.js plugin processes resident in memory 24/7 would exhaust RAM, force `zram`/swap thrashing, and couple plugin crashes or memory leaks directly to the MQTT control plane.

## Decision

Adopt an **always-on lightweight Go orchestrator (`pi-daemon`) with ephemeral, process-isolated polyglot plugins** communicating over `stdin`/`stdout` JSON lines:

1. **Daemon (`home-automation/pi-daemon`):** Written in Go `1.24.4`, runs continuously as `pi-daemon.service`, maintains the persistent MQTT connection, dispatches commands, enforces per-plugin timeouts, and runs the internal scheduler (`internal/scheduler`).
2. **Ephemeral Plugin Execution (`internal/runner/runner.go`):**
   - Plugins (`web-scraper` in Python/Playwright, `messaging` in Node/TS, `pihole` in Python) have **zero idle footprint** (`0 MB` RAM when not running).
   - `pi-daemon` spawns the configured command (`command` + `args` + `workingDir` + merged env) per invocation.
   - `CommandEnvelope` JSON (including `correlationId`, `plugin`, `action`, `payload`) is written to plugin `stdin`.
   - The plugin may emit `INTERACTIVE_PROMPT` NDJSON lines to `stdout` mid-execution (for live 2FA/OTP challenges) and must emit a final `PluginResultEnvelope` JSON line (`status`: `SUCCESS` or `FAILED`, `data`, `error`) to `stdout` before exiting.
   - `runner.go` streams plugin `stderr` line-by-line to `journalctl -u pi-daemon` prefixed with `[Plugin:<id>] ...` while buffering `stderr` to attach as `Error.Details` if the plugin exits non-zero or times out.
3. **Interactive Wait (`runner.go`):** When a plugin prints an `INTERACTIVE_PROMPT`, `pi-daemon` publishes it to MQTT, awaits the client's response on `pi/interactive/{sessionId}/response`, and forwards the response JSON line back into the paused plugin's `stdin`.

## Rationale

- **Zero Idle RAM Cost:** Heavy runtimes like Chromium Headless Shell only allocate memory for the ~10-45 seconds a scrape takes, then immediately release all memory back to Linux page cache / Pi-hole.
- **Polyglot Freedom:** Browser automation uses Python Playwright, WhatsApp/Telegram uses Node/TypeScript (`baileys`), and Pi-hole control uses Python stdlib — without reimplementing SDKs in Go.
- **Crash Containment & Live Observability:** A browser segfault or Python exception fails only one command invocation and produces structured `PluginResultEnvelope` error JSON plus `[Plugin:<id>]` journal logs, never killing the MQTT daemon.

## Consequences & Trade-offs

- **Cold-Start Latency:** Spawning Python or `npx`/Node per call adds sub-second startup overhead (~0.3s-1.5s), which is negligible for background scraping, Pi-hole actions, and alerts.
- **Protocol Discipline:** Plugins **must never** print non-JSON debug text to `stdout`; all human/diagnostic logging must go to `stderr`.

## Agent / LLM Actionable Rules

- **DO** write all plugin logs, tracebacks, and HTTP trace lines to **`stderr`**, reserving **`stdout`** strictly for NDJSON `INTERACTIVE_PROMPT` / `PluginResultEnvelope` protocol messages.
- **DO** preserve `correlationId` from incoming `CommandEnvelope` in all outgoing `INTERACTIVE_PROMPT` and `PluginResultEnvelope` messages.
- **DO** register new capabilities as ephemeral `stdin`/`stdout` plugins rather than adding extra long-lived background daemons unless strictly necessary.
- **DO NOT** return HTTP/CLI side-effects directly from `pi-daemon` when a plugin boundary already owns that integration.
- **Verify:** `cd home-automation/pi-daemon && go test ./...` and inspect `journalctl -u pi-daemon -n 50 --no-pager`.

## Key Files

- [main.go](../../../home-automation/pi-daemon/cmd/daemon/main.go)
- [runner.go](../../../home-automation/pi-daemon/internal/runner/runner.go)
- [contracts.go](../../cross-cutting/contracts/go/contracts.go)
