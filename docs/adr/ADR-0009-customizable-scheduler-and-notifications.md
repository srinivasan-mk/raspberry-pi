# ADR-0009: Customizable Pi Orchestrator Schedulers & Multi-Channel Alerts

- **Status:** Accepted
- **Scope:** Recurring automation, persistent schedules, and notification routing
- **Repositories:** `home-automation/`, `raspberry-pi/`
- **Related:** [ADR-0002](ADR-0002-go-daemon-ephemeral-polyglot-plugins.md), [ADR-0003](ADR-0003-emqx-cloud-free-tier-and-mqtt-control-plane.md), [ADR-0005](ADR-0005-sdcard-longevity-io-batching-and-ram-logging.md), [ADR-0010](ADR-0010-infisical-free-tier-env-precedence-zero-yaml.md)

## Context

Hardcoding system `cron` entries on the Pi makes schedules invisible to the mobile/web UI, requires SSH edits to pause or adjust cadences, and provides no unified failure/success routing to messaging channels (`Telegram`, `WhatsApp`, `SMS`, `Expo/Web`).

## Decision

Build a **first-class customizable scheduler inside `pi-daemon`** (`home-automation/pi-daemon/internal/scheduler/scheduler.go`) managed over MQTT from `apps/mobile-web/src/components/SchedulerCard.tsx`:

1. **Schedule Cadences (Evaluated in Pi Local Timezone):**
   - `daily` (`HH:MM`)
   - `interval` (`intervalMinutes`)
   - `weekly` (`daysOfWeek` + `HH:MM`)
   - 5-field `cron` expressions
2. **MQTT Control & Retained State:**
   - Inbound commands on `pi/schedules/command`: `LIST`, `UPSERT`, `DELETE`, `RUN_NOW`, `TOGGLE`.
   - Retained state snapshot on `pi/schedules/state`: immediately restores full schedule definitions + `lastStatus`/`lastRunAt` in clients upon connect.
3. **MicroSD-Friendly Persistence (`/opt/pi-daemon/schedules.json`):**
   - Persists schedule definitions and last-run metadata atomically via temp-file + rename in a **single write after job completion** (avoiding a redundant pre-run write).
4. **Notification Channels & Filters:**
   - Supports `EXPO_APP` (publishes to `pi/events/scheduler/notification`), `TELEGRAM` (Bot API using Infisical-injected `TELEGRAM_BOT_TOKEN` & `TELEGRAM_CHAT_ID`), `WHATSAPP` (`baileys` Node plugin; requires initial interactive `--pair` session setup), and `SMS` (Android gateway HTTP call).
   - Each rule specifies a trigger filter: `always`, `success`, or `failure`.

## Rationale

- **UI-Driven Operations:** Users can add, pause, run-now, or inspect history for any plugin (`web-scraper`, `pihole`, `messaging`) directly from `pi-mobile-web` (`:8081`) or Expo Go (`:8082`) without touching `crontab` or SSH.
- **Channel Secrets Stay Off the UI:** Messaging tokens and destination chat IDs (`TELEGRAM_CHAT_ID`) are resolved inside Infisical on the Pi rather than entered or stored in client browser state.

## Consequences & Trade-offs

- **WhatsApp Pairing Prerequisite:** `baileys` sessions require an active paired credential directory on the Pi (`--pair`) before scheduled `WHATSAPP` notifications succeed.
- **Single-Node Authority:** `schedules.json` lives on the Pi (`/opt/pi-daemon/schedules.json`); multi-Pi active-active scheduling is out of scope.

## Agent / LLM Actionable Rules

- **DO** support `daily`, `interval`, `weekly`, and 5-field `cron` in Go (`internal/scheduler`) and UI (`SchedulerCard.tsx`) cleanly without breaking existing persisted `schedules.json` fields.
- **DO** keep `schedules.json` persistence batched to a single atomic write on create/edit/toggle/delete or post-run completion.
- **DO NOT** request `TELEGRAM_CHAT_ID` or bot tokens from mobile/web UI forms; resolve them from Infisical env vars on the Pi.
- **Verify:** Run `cd home-automation/pi-daemon && go test ./...` (covers `internal/scheduler` & `internal/config`).

## Key Files

- [scheduler.go](../../../home-automation/pi-daemon/internal/scheduler/scheduler.go)
- [scheduler_test.go](../../../home-automation/pi-daemon/internal/scheduler/scheduler_test.go)
- [SchedulerCard.tsx](../../../home-automation/apps/mobile-web/src/components/SchedulerCard.tsx)
- [telegram.ts](../../../home-automation/plugins/messaging/src/channels/telegram.ts)
- [whatsapp.ts](../../../home-automation/plugins/messaging/src/channels/whatsapp.ts)
- [sms_gateway.ts](../../../home-automation/plugins/messaging/src/channels/sms_gateway.ts)
