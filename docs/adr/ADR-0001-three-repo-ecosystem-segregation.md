# ADR-0001: Three-Repository Domain Segregation & Sibling Workspace

- **Status:** Accepted
- **Scope:** Ecosystem-wide
- **Repositories:** `raspberry-pi/`, `home-automation/`, `pi-hole/`
- **Related:** [ARCHITECTURE.md](../ARCHITECTURE.md), [ADR-0002](ADR-0002-go-daemon-ephemeral-polyglot-plugins.md)

## Context

The Raspberry Pi 4B serves three distinct operational domains that evolve at different cadences and carry different blast radii:

1. Host OS tuning, MicroSD longevity, UFW firewall rules, logging infrastructure, and shared type contracts.
2. Application-level orchestration (`pi-daemon`), polyglot automation plugins, and the mobile/web control UI.
3. Network-wide DNS sinkhole (`pihole-FTL`), blocklists, and cloud list synchronization.

Combining these into a single monolithic repository risks coupling DNS outages with application deploys and scattering shared OS hardening scripts across unrelated projects.

## Decision

Separate the ecosystem into **three independent git repositories checked out as sibling directories** under `source/repos/` (both on developer workstations and at `/home/rpi4b-admin/source/repos/` on the Pi):

1. **`raspberry-pi/`** — Host hardware platform, SD-card/kernel tuning, `log2ram`, `ufw` hardening, watchdog maintenance, shared documentation/ADRs, and **shared contracts** (`cross-cutting/contracts/go/contracts.go` and `cross-cutting/contracts/types/contracts.ts`).
2. **`home-automation/`** — Go daemon (`pi-daemon/`), ephemeral plugins (`plugins/web-scraper/`, `plugins/messaging/`, `plugins/pihole/`), Expo React Native Web/Mobile app (`apps/mobile-web/`), and CI/CD deployment pipeline (`.github/workflows/ci-and-deploy.yml`).
3. **`pi-hole/`** — Pi-hole v6 FTL configuration, `pihole-cloud-updater.py` systemd timer, curated India whitelists/regexes, `apply-pihole-batching.sh`, and `deploy.sh` / `deploy.ps1`.

Cross-repo dependencies use **local relative sibling paths** rather than published remote registries:

- `home-automation/pi-daemon/go.mod` declares:
  `replace github.com/raspberry-pi-ecosystem/cross-cutting => ../../raspberry-pi/cross-cutting`
- `home-automation/apps/mobile-web` consumes typed contracts from `cross-cutting/contracts/types/contracts.ts`.

## Rationale

- **Blast-Radius Isolation:** Upgrading Expo UI or Jio scraper selectors cannot accidentally overwrite `/etc/fstab` or `/etc/pihole/` DNS config.
- **Single Source of Truth for Wire Contracts:** Keeping Go and TypeScript envelopes/topics in `raspberry-pi/cross-cutting/contracts/` avoids drift between the edge daemon and clients without running a private Go module proxy or npm registry.
- **Independent Cadence:** Each repo has its own setup/deploy scripts (`setup.sh`, `deploy.sh`) while `raspberry-pi/scripts/verify-workspace.ps1` checks holistic workspace integrity.

## Consequences & Trade-offs

- **Sibling Requirement:** Builds and CI pipelines (`test` job on GitHub Actions and `deploy-pi` on the Pi runner) require `raspberry-pi/` and `home-automation/` to exist side-by-side at `../../raspberry-pi/cross-cutting` relative to `home-automation/pi-daemon`.
- **Cross-Repo Contract Edits:** Adding a new MQTT topic or payload field requires updating `raspberry-pi/cross-cutting/contracts/` and committing both repositories cleanly.

## Agent / LLM Actionable Rules

- **DO** preserve the sibling folder structure `source/repos/{raspberry-pi,home-automation,pi-hole}` on local dev, CI, and the Pi.
- **DO** define shared MQTT topics, envelopes (`CommandEnvelope`, `PluginResultEnvelope`, `InteractivePromptEnvelope`), and status enums in `raspberry-pi/cross-cutting/contracts/` first.
- **DO NOT** move Pi-hole DNS config into `home-automation/` or application business logic into `raspberry-pi/`.
- **DO NOT** break the `replace github.com/raspberry-pi-ecosystem/cross-cutting => ../../raspberry-pi/cross-cutting` directive in `home-automation/pi-daemon/go.mod`.
- **Verify:** From `home-automation/pi-daemon`, run `go test ./...`.

## Key Files

- [pi.code-workspace](../../../pi.code-workspace)
- [contracts.go](../../cross-cutting/contracts/go/contracts.go)
- [contracts.ts](../../cross-cutting/contracts/types/contracts.ts)
- [ARCHITECTURE.md](../ARCHITECTURE.md)
