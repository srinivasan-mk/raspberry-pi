# ADR-0007: Jio AirFiber Playwright Scraper, Strict Failures & Redacted HTTP Logging

- **Status:** Accepted
- **Scope:** Headless web scraping & interactive OTP workflow (`plugins/web-scraper`)
- **Repositories:** `home-automation/`
- **Related:** [ADR-0002](ADR-0002-go-daemon-ephemeral-polyglot-plugins.md), [ADR-0008](ADR-0008-influxdb-persistence-in-jio-scraper.md)

## Context

Jio AirFiber does not expose an official public consumer usage API. Checking broadband data usage and billing state requires automating the Jio Selfcare web portal (`https://www.jio.com/selfcare/login/jio-fiber`) with Chromium Headless Shell, including live SMS OTP entry when `.jio_session.json` expires. Early iterations suffered from ambiguous selectors (`button[type="submit"]` matching the header search button `#open-search`), lost `correlationId` values, missing network telemetry during portal changes, and risk of leaking auth tokens in logs or returning placeholder metrics on scrape failure.

## Decision

Implement `plugins/web-scraper` with **strict DOM selectors, fail-loud error reporting, session reuse, and token-redacted HTTP/HTTPS logging**:

1. **Exact Jio Fiber Flow (`src/sites/jio_airfiber.py`):**
   - Navigates to `https://www.jio.com/selfcare/login/jio-fiber`, selects `#tab-signin-fiber`, fills `#inputField` with Jio Fiber ID / mobile number, and explicitly clicks `button:has-text("Generate OTP"):not([disabled])` (never generic `button[type="submit"]`).
   - Supports both single-box OTP inputs and split multi-box OTP inputs (`maxlength="1"`).
   - Persists and reuses Chromium storage state in `.jio_session.json` so subsequent scheduled scrapes bypass OTP whenever the session remains valid.
2. **Strict No-Fake-Data Policy (`src/sites/base.py`, `src/main.py`):**
   - On validation, OTP timeout, DOM drift, or metric parsing failure, raise an explicit error and emit `PluginResultEnvelope` with `status: "FAILED"` and structured `error` details. **Never fabricate or return mock/fallback usage numbers on failure.**
   - `main.py` preserves incoming `correlationId` in every `PluginResultEnvelope`.
3. **HTTP/HTTPS Request & Response Logging with Redaction (`src/core/browser.py`, `src/main.py`):**
   - Log all Playwright page requests/responses and plugin HTTP calls to `stderr` (captured by `journalctl -u pi-daemon`) while automatically redacting sensitive headers, query parameters, and tokens (`Authorization`, `token`, `otp`, `cookie`, `secret`, `password`).

## Rationale

- **Selector Determinism:** Jio's navbar includes `#open-search` as `button[type="submit"]`; targeting exact button text (`Generate OTP`) + `:not([disabled])` avoids silently submitting search forms instead of login forms.
- **Trustworthy Telemetry:** Downstream notifications and InfluxDB alerts must distinguish real usage from portal failures (`FAILED` vs `SUCCESS`) rather than graphing synthetic fallback numbers.
- **Debuggability Without Secret Exposure:** HTTP status codes and sanitized URLs diagnose Jio API/WAF changes rapidly in `journalctl` without printing bearer tokens or OTP codes.

## Consequences & Trade-offs

- **Fragility to Portal UI Refactors:** External carrier DOM changes can still break selectors; strict fail-loud reporting + HTTP status logging surfaces breakage immediately via MQTT, scheduler alerts, and InfluxDB status tags.
- **Chromium Arm64 Lifecycle:** Uses Playwright `1.65.3` + Chromium Headless Shell (`159.0.8154.6`) managed in Python virtualenv on the Pi; runs ephemerally per invocation (`0 MB` idle RAM).

## Agent / LLM Actionable Rules

- **DO** redact tokens, OTPs, cookies, passwords, and auth headers from every HTTP/plugin log emitted to `stderr`.
- **DO** emit `status: "FAILED"` with explicit error messages whenever login, OTP, or usage extraction fails.
- **DO NOT** return mock/hardcoded/fallback data outside `mock_test.py` explicit test actions.
- **DO NOT** replace `button:has-text("Generate OTP"):not([disabled])` with generic `button[type="submit"]` on Jio login pages.
- **Verify:** Run `python3 test_interactive_flow.py` and `python3 -m py_compile src/main.py src/core/browser.py src/sites/jio_airfiber.py` inside `home-automation/plugins/web-scraper`.

## Key Files

- [main.py](../../../home-automation/plugins/web-scraper/src/main.py)
- [browser.py](../../../home-automation/plugins/web-scraper/src/core/browser.py)
- [interactive.py](../../../home-automation/plugins/web-scraper/src/core/interactive.py)
- [jio_airfiber.py](../../../home-automation/plugins/web-scraper/src/sites/jio_airfiber.py)
- [test_interactive_flow.py](../../../home-automation/plugins/web-scraper/test_interactive_flow.py)
