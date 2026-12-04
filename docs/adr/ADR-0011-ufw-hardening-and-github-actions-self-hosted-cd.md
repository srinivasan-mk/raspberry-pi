# ADR-0011: UFW Network Hardening & GitHub Actions Self-Hosted ARM64 CD

- **Status:** Accepted
- **Scope:** Host firewall perimeter & automated CI/CD deployment
- **Repositories:** `raspberry-pi/`, `home-automation/`
- **Related:** [ADR-0001](ADR-0001-three-repo-ecosystem-segregation.md), [ADR-0003](ADR-0003-emqx-cloud-free-tier-and-mqtt-control-plane.md), [ADR-0005](ADR-0005-sdcard-longevity-io-batching-and-ram-logging.md), [ADR-0010](ADR-0010-infisical-free-tier-env-precedence-zero-yaml.md)

## Context

Deploying manually from developer laptops via ad-hoc `scp` / `ssh` scripts risks drift between `git main` and runtime binaries on `192.168.31.32`, skips tests (`go test`, TypeScript, Python), and makes regenerating `/etc/infisical/pi-daemon.env` error-prone. Meanwhile, the Pi sits directly on the home LAN serving DNS, web UIs, and SSH, so its listening ports must be strictly firewalled.

## Decision

Combine **least-privilege UFW LAN rules** with a **two-stage GitHub Actions CI + Self-Hosted ARM64 Pi CD pipeline**:

1. **UFW Host Firewall (`raspberry-pi/cross-cutting/security/ufw-rules.sh`):**
   - Default policy: deny incoming, allow outgoing.
   - `22/tcp`: `ufw limit` (rate-limited SSH).
   - `53` TCP/UDP: Pi-hole DNS allowed.
   - `80/tcp`, `443/tcp` (Pi-hole Web UI), `8081/tcp` (`pi-mobile-web`), `8082/tcp` (`pi-expo-go`): allowed **only** from RFC1918 LAN subnets (`192.168.0.0/16` and `10.0.0.0/8`).
2. **GitHub Actions CI/CD (`.github/workflows/ci-and-deploy.yml`):**
   - **Job 1 (`test` on `ubuntu-latest`):** Checks out `home-automation` and sibling `raspberry-pi` (satisfying `../../raspberry-pi/cross-cutting`), runs `go test ./...`, TypeScript check on `plugins/messaging` & `apps/mobile-web`, and Python compilation checks on `plugins/web-scraper` & `plugins/pihole`.
   - **Job 2 (`deploy-pi` on `[self-hosted, Linux, ARM64, raspbian-lite, rpi4b-admin]`):** Runs directly on `192.168.31.32` via `actions.runner.srinivasan-mk-home-automation.raspbian-lite.service` (`_diag` symlinked to `/var/log/actions-runner` inside `log2ram`), builds `pi-daemon` natively on ARM64, installs plugins, exports `/opt/pi-web`, writes `/etc/infisical/pi-daemon.env` (`0600`) from GitHub Repository Secrets (`INFISICAL_PROJECT_ID`, `INFISICAL_CLIENT_ID`, `INFISICAL_CLIENT_SECRET`), updates systemd services, and verifies health.

## Rationale

- **Zero Inbound WAN Exposure:** GitHub Actions self-hosted runner initiates outbound HTTPS long-polling to GitHub; combined with EMQX Cloud outbound TLS (`ADR-0003`), the router requires **zero open inbound ports**.
- **Native ARM64 Builds Without Cross-Compile Toolchains:** Building `pi-daemon` and `npx expo export` on the target runner ensures libc/Playwright/Node binary parity.
- **GitHub Secrets as Infisical Bootstrap Vault:** Storing only the 3 Infisical Machine Identity secrets in GitHub Secrets enables clean host rebuilds without committing `/etc/infisical/pi-daemon.env` to git.

## Consequences & Trade-offs

- **Sibling `raspberry-pi` Checkout Dependency in CI:** `test` job checks out `raspberry-pi` (and on Pi `deploy-pi` expects `/home/rpi4b-admin/source/repos/raspberry-pi` present). If private/cross-repo permissions change, workflow checkout must remain able to read `raspberry-pi`.
- **Self-Hosted Runner SD Wear Control:** Runner diagnostic logs (`_diag`) must remain symlinked to `/var/log/actions-runner` (`log2ram`) so CI runs do not spam MicroSD blocks (`ADR-0005`).

## Agent / LLM Actionable Rules

- **DO** keep `test` (`ubuntu-latest`) gating `deploy-pi` (`self-hosted`) on pushes to `main`.
- **DO** preserve private-LAN-only UFW scoping (`192.168.0.0/16`, `10.0.0.0/8`) on ports `80`, `443`, `8081`, and `8082`.
- **DO NOT** open inbound ports for `pi-daemon` or `actions-runner`, and **DO NOT** undo the `~/actions-runner/_diag -> /var/log/actions-runner` symlink.
- **Verify:** `sudo ufw status numbered` and `systemctl status actions.runner.srinivasan-mk-home-automation.raspbian-lite.service`.

## Key Files

- [ufw-rules.sh](../../cross-cutting/security/ufw-rules.sh)
- [ci-and-deploy.yml](../../../home-automation/.github/workflows/ci-and-deploy.yml)
- [install-github-runner.sh](../../../home-automation/scripts/install-github-runner.sh)
