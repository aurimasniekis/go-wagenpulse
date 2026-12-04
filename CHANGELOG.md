# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.6] - 2026-12-04

### Changed

- `modernc.org/sqlite` is updated from v1.62.0 to v1.63.0. Connections are now opened without SQLite's per-connection
  mutex, which makes reading rows faster, and a zero-length BLOB now reads as an empty value instead of NULL. WagenPulse
  never shares a connection between goroutines and treats empty and missing values the same, so its behaviour does not
  change. `github.com/pressly/goose/v3` stays at v3.29.0 for the same reason as in 0.1.5.
- The web interface's dependencies are updated to their latest minor and patch releases, among them TanStack Query,
  Router, Form and Store, `@tabler/icons-react` 3.53.0, `dayjs` 1.11.23, Vite 8.4, Vitest 5.1, Playwright 1.65, ESLint
  10.15, typescript-eslint 8.74 and Prettier 3.10.
- The release workflow uses `anchore/sbom-action` v0.24.4 to generate the SBOMs.

## [0.1.5] - 2026-12-03

### Changed

- Updated Go module dependencies to their latest patch and minor releases, among them
  `github.com/go-jose/go-jose/v4` from v4.1.6 to v4.1.9 and `github.com/nats-io/nats-server/v2` from v2.15.1 to
  v2.15.3 (patch releases), `github.com/nats-io/nats.go` to v1.56.0, `github.com/nats-io/jwt/v2` to v2.8.3,
  `github.com/nats-io/nkeys` to v0.4.17, `github.com/danielgtaylor/huma/v2` to v2.41.0, `modernc.org/sqlite` to
  v1.62.0, and the `golang.org/x` modules `crypto`, `oauth2`, `sync` and `text` to their newer minor releases.
  `github.com/pressly/goose/v3` stays at v3.29.0: its newer release needs a `modernc.org/libc` that
  `modernc.org/sqlite` does not pin yet.

### Security

- Web dev tooling: `cross-spawn` is updated to 7.1.2 (GHSA-ghv9-86vm-4v8m) and the `minimatch` 10.x used by eslint and
  typescript-eslint is overridden to 11.0.10 (GHSA-g3hv-75wg-m249, GHSA-c859-jr93-m5j4). Both were development-only
  dependencies and are not part of the shipped build.

## [0.1.4] - 2026-11-20

### Fixed

- The portal collector uses the portal's new host. On 2026-11-16 the EU Data Act portal moved from
  `eu-data-act.drivesomethinggreater.com` to `eu-data-act.vwgroup-datahub.com`. The old host only redirects, and its
  API paths end in HTTP 404. Collection stopped: the 404 of every data request read as "no active data request", and
  the session check then failed with "unexpected status (404 from vehicles)". A permanent redirect from the portal to
  another host is now reported as a moved portal (`protocol`, naming the endpoint), never as "no active request". The
  redirect is not followed, so the request (with the vehicle identifier in its path) never reaches the new host.
  Sources in password mode sign in on the new host by themselves. Sources in cookie mode need a session cookie from
  the new host.
- Telling an expired session from "no active data request" no longer depends on the vehicle-list endpoint, whose live
  shape is unverified. When every request reports "no active request" on a stored session, password mode signs in
  again once and asks again. If the fresh session gives the same answer, the source reports `no_active_request` and
  does not sign in again on later runs until "Collect now" or a credential change. Cookie mode still asks the vehicle
  list, but only a rejected session or an empty list needs reauthorization. A vehicle list that fails otherwise (for
  example with 404) no longer fails the run: the run reports "no active request" and logs the endpoint and status.
  The session check after a password sign-in fails only when the session is rejected, a challenge appears or the portal
  rate-limits.

## [0.1.3] - 2026-11-20

### Fixed

- Portal failures are now diagnosable. The reason of a failed call names the HTTP status and the endpoint (for example
  "the portal returned an unexpected status (404 from vehicles)"; endpoints are `vehicles`, `identifier`, `list`,
  `download` and `login:<step>`, never URLs). Every collection run that ends in failure is logged at warn (error for an
  internal failure) with the source ID, correlation ID, error class, status, endpoint, attempt and duration, and every
  run logs one info line with its outcome and the number of deliveries. The correlation ID is also shown on the source
  page (`status.correlation_id`), so the UI's reference matches the log. Nothing secret, no VIN and no URL is logged.

## [0.1.2] - 2026-11-20

### Fixed

- The portal collector no longer mistakes an expired portal session for "no active data request". The portal does
  not always answer an expired session with 401: it can redirect into the sign-in flow or answer as if the account
  had nothing. The collector reported such a source as `no_active_request` (a success) and never signed in again, so
  deliveries stopped although the data request was still active. A redirect into the sign-in flow or an HTML page from
  the API now counts as an expired session. When every request reports "no active request", the collector also checks
  whether the session still lists vehicles. In password mode it then signs in again, at most once per run. In cookie
  mode the source moves to `reauthorization_required`. If a fresh session also lists no vehicles, the source reports
  that the account has no vehicles and does not sign in again until "Collect now" or a credential change.
- A source that reports `no_active_request` for 4 consecutive runs no longer counts as a success. Its last-success
  time stops advancing, the reason gives the number of runs, a warning is logged and retries back off. The source page
  shows these runs as "Runs without a request" rather than as failures.

## [0.1.1] - 2026-11-20

### Security

- Updated `github.com/go-jose/go-jose/v4` from v4.1.4 to v4.1.6, which fixes CVE-2026-116587 (denial of service via
  crafted RSA parameters in JWKs).

## [0.1.0] - 2026-11-19

> **Not externally reviewed.** WagenPulse has had no external security review. It stores personal vehicle telemetry and
> credentials for third-party accounts; review the security notes in the documentation before relying on it.

### Added

- **Core platform**
  - Configuration file with strict `WAGENPULSE_*` overrides.
  - SQLite storage with migrations and pre-migration snapshots.
  - Envelope encryption under an external KEK.
  - Hash-chained audit log.
  - Prometheus metrics and health endpoints.
  - Outbound network policy (SSRF guard).
- **Authentication**
  - Setup-token bootstrap of the root user.
  - Local login: Argon2id, throttling, TOTP with recovery codes.
  - Sessions with CSRF protection.
  - Roles: root, admin, operator, viewer.
  - Scoped API tokens; never-expiring tokens are root-only.
  - OpenID Connect single sign-on with explicit identity linking.
- **Telemetry**
  - Bundled EU Data Act dictionaries (continuous and historical).
  - Safe ZIP/JSON delivery import with content-addressed dedupe.
  - Typed observations, latest state, and hourly rollups.
  - Charts with explicit gaps, a data explorer and CSV export.
  - Historical ("all") export format is unverified; archives that do not match a known structure are stored as
    `unrecognized` and never decoded into invented values.
- **Unofficial portal collector:** not an official API. Session-cookie or scripted login, authorization states, rate
  limiting and checkpoints. Scripted login (Auth0) and collection of a continuous delivery were verified live by the
  project owner on 2026-11-02, with one account and one vehicle. The session-cookie mode and session lifetime are
  not yet verified live.
- **Rules, events and delivery**
  - Rule types: threshold, change, transition and stale data.
  - Rule revisions and preview.
  - Event outbox, routes, and Pulse/NATS adapters.
  - At-least-once delivery with retry, dead letters and replay.
- **Operations**
  - Retention.
  - Online `backup create`/`verify`, and `restore` (server stopped).
  - `keys rotate|retire|rewrap` (server stopped).
  - Administrative commands that work while the server runs: `admin setup-token`, `admin reset-password`,
    `audit verify`, `keys status` and `backup create`.
- **Web UI:** React and Mantine, with Cobalt2-style light and dark themes, AA-checked colours and axe-tested pages.
  Vehicles are shown as readable dashboards rather than raw signal dumps.
- **Packaging:** distroless container image, Compose file, systemd unit, release workflow and archives.

### Fixed

- Continuous dictionary errata: the door and safety code descriptions that the published dictionary gets wrong are
  decoded correctly (`open_state_front_right_door`, `open_state_rear_right_door`, `safe_state_front_engine_bonnet`,
  `safe_state_tailgate`). Stored values are never changed.
- The collector no longer mistakes Auth0's captcha scripts for a bot challenge. A challenge is reported only when the
  form demands a captcha, a challenge page is served instead of the form, or a submission is rejected.
- Sources that are signed in but have no vehicles selected now say so explicitly.
- An administrative command started while the server is still starting no longer fails with a dictionary
  UNIQUE-constraint error.
- API contract: 429 responses carry `Retry-After`; unrestricted API tokens return `vehicle_ids: []` instead of null;
  the first stored settings write gets revision 2 (not the defaults' revision 1), so `If-Match` detects a concurrent
  first write.
- Loading the bundled dictionaries writes in smaller batches, so no single write transaction holds the database for
  long (ADR-0002).

### Security

- Built with Go 1.27.4, which fixes GO-2026-6859 (an HTTP/1 server crash caused by a `MaxBytesReader` header race in
  `net/http`). The container's build image is updated to match.

[Unreleased]: https://github.com/aurimasniekis/go-wagenpulse/compare/v0.1.6...HEAD
[0.1.6]: https://github.com/aurimasniekis/go-wagenpulse/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/aurimasniekis/go-wagenpulse/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/aurimasniekis/go-wagenpulse/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/aurimasniekis/go-wagenpulse/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/aurimasniekis/go-wagenpulse/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/aurimasniekis/go-wagenpulse/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/aurimasniekis/go-wagenpulse/releases/tag/v0.1.0
