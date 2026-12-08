# Chronos

Time tracking, categorization and reporting for the Exocortex owner.

**Exocortex status** · Production core

[Documentation](docs/README.md) · [Releases](https://github.com/psewdon1m-exocortex/chronos/releases)

> Documentation authority: the workspace-wide [Part 00](https://github.com/psewdon1m-exocortex/general/blob/main/PART_00_SYSTEM_UNIFICATION_SPECIFICATION.md)
> and its applicable Parts are normative. This repository documents
> Chronos-specific details only; a conflict is corrected here and a material
> implementation difference follows the Part 00 divergence protocol.

## Required pre-push gate

After native checks and before every push, complete the checks required by
[Part 06 — Unified acceptance checklist](https://github.com/psewdon1m-exocortex/general/blob/main/PART_06_UNIFIED_ACCEPTANCE_CHECKLIST.md) and run the versioned policy in
`.github/pre-push-gate.json` through `scripts/pre-push-gate.py`. CI repeats the
gate on `main`. Security is always reviewed; backup/restore, updater, embedded
Documentation and affected technical docs are reviewed when relevant. Apply
SEO/GEO checks to intentionally public/indexable surfaces and concealment,
crawler and probe-resistance checks to private or authenticated surfaces.
Every area requires `PASS` evidence or a reasoned `N/A`.

## Required pre-release known-problem gate

Before a service-qualified release is finalized, evaluate every active ID in
[Part 12](https://github.com/psewdon1m-exocortex/general/blob/main/PART_12_KNOWN_DEPLOYMENT_AND_OPERATIONS_PROBLEMS.md) against the exact candidate. Retain
`known-problems-report.json` bound to the service revision, qualified tag,
immutable central-documentation revision and catalog digest. Missing, stale,
failed, unknown or unsupported `N/A` evidence blocks publication. The workflow enforces separate pre-signing and final phases. See [DEPLOYMENT.md](DEPLOYMENT.md) for the current release order and operator activation checks.

## Автоматические резервные копии

После обычной установки создайте в Saturn одноразовый Neptune setup code. Откройте Settings → Backup, нажмите **Initialize Neptune** и введите код. Интерфейс подключает профиль Chronos к общему агенту; если агент отсутствует на старом или повреждённом хосте, его восстанавливают через установщик или `sudo servitor tui`. `sudo chronos-install backup` остаётся резервным CLI-сценарием. Автоматическое расписание задаётся в Settings → Backup Chronos; Saturn → Synchronization показывает состояние и управляет identity и setup codes.

Chronos is a single-operator time-tracking service for the Exocortex ecosystem.

Chronos runs in three modes:
- Gryphon command adapter for quick timer start/stop through Telegram.
- Web UI for full control and analytics.
- Kernel + Updater integration for centralized domain and release management.

## What Chronos does

- Tracks session blocks in four fixed categories:
  - Recovery
  - Accumulation
  - Execution
  - Maintenance
- Personal settings for a single operator:
  - profile data
  - timezone
  - category priorities
  - reminder rules
  - data export and history
- Session workflow:
  - start and stop
  - manual corrections
  - stable public IDs such as `t-00000001`
  - delete and restore entries
- Analytics by day and period, including percentage splits.
- Manifest-verified ZIP backup and restore with legacy JSON import.
- Release status + restore flow through Updater.

## Stack

- Backend: FastAPI + asyncpg + PostgreSQL
- Frontend: React + Vite
- Telegram transport and identity binding: external Gryphon gateway
- Infrastructure: Docker Compose, GitHub Actions

## Layout

- `app/` - core API and runtime
- `web/` - frontend interface
- `infrastructure/` - migrations and deployment
- `.docs/` - [module boundary](.docs/description.md),
  [engineering rules](.docs/rules.md) and
  [repository/release workflow](.docs/git-management.md)

## Local development

1. Copy `.env.example` to `.env`
2. Fill required values
3. Run:

```bash
docker compose -f compose.yaml up -d --build
```

Health check endpoint: `GET /api/health`

## Release identity

Chronos follows SemVer from the initial `0.0.1`. A plain `v0.0.1`-style tag
runs verification-only CI and cannot publish or mutate a release. Only
`chronos-vMAJOR.MINOR.PATCH` starts the protected Chronos release workflow.

> The next source release implements signed exact-version bootstrap, Access Key
> sessions and typed head profiles. Previously published assets remain unchanged;
> use this flow only after the new qualified release passes CI.

## Production target

The following procedure applies to the next qualified release; see
[DEPLOYMENT.md](DEPLOYMENT.md) for its exact version and required bindings.

Bootstrap one explicit immutable Chronos release (replace `X.Y.Z`), edit only
Chronos's own mode-`0600` `.env`, then use `compose.production.yaml`:

```bash
curl -fsSL https://github.com/psewdon1m-exocortex/chronos/releases/download/chronos-vX.Y.Z/bootstrap.sh | sudo sh
```

Release contract:
release CI keeps Chronos's private release-signing key in GitHub Secrets and
embeds only its derived public counterpart in this versioned bootstrap. The
bootstrap creates `/etc/exocortex/release-trust/chronos.pem`, verifies the
signed manifest before downloading the service, and fails on an existing
mismatching trust key. No `scp`, manual release-key fingerprint or separately
downloaded public key is part of installation.

```bash
sudoedit /opt/exocortex/chronos/.env
sudo chmod 600 /opt/exocortex/chronos/.env
sudo chronos-install
sudo chronos-install status
curl -fsS http://127.0.0.1:18280/api/health
```

Public routing and TLS are handled only by the server-managed Nginx. Chronos
does not ship or run an embedded Nginx and does not use coturn; a future genuine
WebRTC NAT-traversal feature would require a separately reviewed TURN design.

The release bundle contains Chronos's own `nginx.security.conf`. Include it
inside the public HTTPS `server {}` block (for example,
`include /opt/exocortex/chronos/nginx.security.conf;`) and run `nginx -t`
before reload. The policy is route-list independent: new UI tabs require no
Nginx edits because only `/` serves the SPA shell.

The login page remains reachable from every client IP in the
public-authenticated profile. Do not add `OPERATOR_CIDR`, a VPN prerequisite or
a source-IP allow-list. The Access Key and bounded Chronos session protect all
operator data and API routes.

`CHRONOS_ACCESS_KEY` is a required, explicitly supplied opaque exact value, not
a password governed by a strength policy. It has no minimum/maximum length,
required or forbidden characters, URL-safe/ASCII restriction, entropy check or
known/example/placeholder denylist. Bootstrap, login, rotation and restore must
not trim, normalize, fold case or truncate it; only missing configuration is
invalid.

> Implementation gap (2026-09-14): the current installer and runtime require at
> least 12 characters, the change endpoint repeats that minimum and startup
> strips surrounding whitespace. These behaviors violate shared issue `BST-13`
> and block the next production release until code and tests are corrected.

## Required environment keys

- `KERNEL_URL`
- `KERNEL_SERVICE_TOKEN`
- `CHRONOS_ACCESS_KEY`
- `CHRONOS_SESSION_SECRET`
- `CHRONOS_DB_PASSWORD`
- `UPDATER_CONTROL_TOKEN`
- `UPDATER_SOCKET_GID`
- `GRYPHON_SERVICE_TOKEN_HOST_FILE`
- `GRYPHON_SOCKET_PATH`

## Kernel Register contract

Chronos requires the additive typed profile in [app/deployment-profile.json](app/deployment-profile.json). All values use numeric Volt field references and are resolved only through Kernel. Required bindings and the operator sequence are in [DEPLOYMENT.md](DEPLOYMENT.md).

## Monthly reports to Mastermind

Enable monthly reports in Chronos Settings and select a Markdown template under `root/templates/` in the Mastermind Vault. For example, put [the sample template](docs/examples/chronos-monthly-template.md) at `root/templates/chronos_note.md`; its literal `@chronos_analytics` link points to an existing branch note. Each completed calendar month produces a separate `Chronos YYYY-MM.md` note in the Vault root. [The sample report](docs/examples/chronos-monthly-report-2026-09.md) uses invented data to show the resulting layout.

Chronos uses its configured timezone for midnight boundaries, including sessions crossing a day or month boundary. `Etc/GMT+3` means UTC−3; use `Europe/Istanbul` for Istanbul time. On first enablement Chronos queues the most recently completed month. The durable queue retries failed deliveries, and Settings shows its state and offers a manual retry. Reports already delivered remain immutable.

Chronos resolves `services.mastermind.sni`, `services.mastermind.port`, and `services.mastermind.secrets.chronos_report_token` through Kernel when reading the template and sending the report. The token is a dedicated report capability shared with Mastermind Core through its own Kernel binding, not the existing event reader token. Configure TLS trust for the Mastermind hostname through the system trust store or `SSL_CERT_FILE`.

## Updater contract

- GET /api/updates/status and POST /api/updates/check.
- `/api/update-flow/check`, `/backup`, `/install/{component}` and `/jobs` implement
  the saved-copy protocol. The old `/api/updates/apply` route returns 426.
- The same standard ZIP is downloaded and returned for installation; Updater keeps
  rollback bytes only in RAM and requires the saved ZIP after a restart.
- POST /api/internal/updater/restore is a token-protected host-local callback.

## Main API

- POST /api/auth/login and /api/auth/logout.
- GET /api/dashboard; POST /api/timer/press and /api/timer/stop.
- GET/POST /api/sessions; PUT/DELETE /api/sessions/{id}.
- POST /api/actions/undo; GET/PUT /api/settings.
- GET /api/analytics and /api/export.csv.
- GET /api/health (core readiness); authenticated GET /api/ready (dependencies).

## Gryphon / Telegram behavior

- Gryphon owns the bot token, webhook, update deduplication and Telegram identity
  pairing. Chronos contains no bot runtime.
- Command flow: `/timer` opens the four persistent category buttons; `/active`,
  `/today`, `/week` and `/month` report timer state; `/stop`, `/undo` and
  `/retype` mutate it; `/backfill` prompts for minutes and also accepts a minute
  value on the same command.
- Chronos exposes `POST /internal/gryphon/command`; the endpoint accepts
  only the bearer token shared when the service connection is created.
- Register and pair a bot with one `/link CODE` through `sudo servitor tui`, then
  use **Link Gryphon function** in Settings to select it. Chronos never accepts
  or persists a bot token. The paired Telegram account gets access to Chronos
  when the function is connected; a revoked service binding can be restored
  without another code. Gryphon installation and updates run through the host TUI.
- Reminders and daily summaries are sent through Gryphon's service-scoped Unix
  socket.

Chronos has no Volt URL or token. Kernel contacts Volt on Chronos' behalf and
Chronos keeps the returned plaintext only in process memory.

## Roadmap

- Multi-user support (current build is single-operator only).
- Optional SSO and external telemetry.

## Unified updates (protocol 2)

See [Update protocol, saved ZIP and first migration](docs/UPDATE-PROTOCOL.md).
The UI uses Servitor update protocol 2, an exact selected version, the standard ZIP saved
on the operator PC, and durable status/progress for Chronos releases. Shared
Servitor manages backup, Gryphon and Wyvern on the host. Open its
console with `sudo servitor tui`. The update ZIP stays on the operator PC.

Chronos pins the published Servitor compatibility installer in
`.release/servitor.sha256`. The release verifies the signed manifest with
the existing trust key and checks the archive before extraction.
The compose bundle carries the signed backup payload from the same Servitor
release and the separately pinned Gryphon helper. The installer preserves any
existing backup registration and its stored credentials.
