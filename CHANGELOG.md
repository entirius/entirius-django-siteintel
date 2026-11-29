# Changelog

## 0.3.2 — 2026-11-29

### Changed

- The OpenAPI examples of channel identifiers read `example-store`, a neutral name.

## 0.3.1 — 2026-11-29

- URL guard refuses every non-public address: an address counts as internal unless the `ipaddress` stdlib marks it
  globally reachable (shared address space `100.64.0.0/10` included), an IPv4-mapped IPv6 address is judged by its
  IPv4 address, and an address that does not parse is refused. `SITEINTEL_BLOCK_PRIVATE_HOSTS` and
  `SITEINTEL_ALLOWED_HOSTS` work as before.

## 0.3.0 — 2026-10-12

- Access: the module declares its own access areas on its AppConfig and its admin views (copied from the
  entirius-django-access defaults; behaviour unchanged).

## 0.2.0 — 2026-09-30

- **Configuration health.** `siteintel.sources` (tag `entirius_config`) reports per source when audits read
  recorded answers instead of the public API (`recording`, high) and when a live source has no active
  `ExternalApiKey` (`unconfigured`: urlscan high, lighthouse medium); key rows are read only under the
  `databases` + table guard. `siteintel.keys` (tag `entirius_probe`, deploy-only) makes one authenticated call
  per active key — urlscan quota, PSI without a `url` — cached 60 s on success, never raising →
  `auth_failed` / `unreachable`; skipped in recording mode. `docs/operations.md` § Configuration health.

## 0.1.0 — 2026-09-15

First release. Domain intelligence for Volkanos: one audit per registrable domain and channel, one cleaned
report per source, reused while valid, announced by the `report_ready` signal.

- **Audits and reports.** `Audit` keyed by registrable domain (eTLD+1 from a short multi-part suffix list,
  never substring matching), `Report` unique per audit and source, `ExternalApiKey` per source.
  `audit_service.request_audit` reuses the newest valid audit of the domain in the same channel — nothing is
  fetched and `report_ready` is sent at once — or creates a pending audit with one report per source.
  `rerun_audit` keeps the id and resets the reports (refused while running); `expire_audits` keeps history.
- **Sources** through the entry-point group `siteintel_sources`: PageSpeed Insights v5 (mobile and desktop;
  key in the `X-Goog-Api-Key` header), urlscan.io (submit, then countdown polling — no sleep in the worker),
  and a heuristic fetch of the page (title, meta, images without alt, inline scripts, bytes, redirects,
  viewport). Recording mode reads `{base}/{domain}.{strategy}.json` when a base URL is not the public API.
- **Run lifecycle** on queue `siteintel_default`: `run_audit` → chord of `run_source` → `finish_audit`,
  `report_ready` once per run. Only `upstream` errors retry (3×, backoff); any unexpected exception fails the
  report `internal` so the chord always completes. Every task carries the audit's `run_id` and ignores a run
  a rerun replaced. `sweep_stuck_audits` (beat, 10 min) fails audits pending or running longer than
  `SITEINTEL_AUDIT_STUCK_MINUTES` and signals once. Poll interval and budget are clamped at read time.
- **Safety.** SSRF guard on every outbound request (every redirect hop re-validated, headers never sent to
  another host, body capped); `processed` snapshots stripped of base64 and screenshots, lists trimmed, bounded
  to 64 KB; NUL characters removed before save; `raw` and keys never returned.
- **Admin API v2** under `api/siteintel/v2/admin/<channel_idx>/`: list, detail, request (201 new / 200 reused;
  400 for a URL over 2048 characters), rerun (202; 409 while running). Development-only `test/run-now/` and
  `test/expire-now/`.
- **Docs.** `docs/` — `concept.md`, `install.md`, `api.md`, `operations.md`, `gotchas.md`, `testing.md`,
  `openapi.yaml`, `erd-config.yaml`.
- **Edge cases covered:** S-01 … S-09 in the unit suite; S-01, S-08, S-09 also in the emporium BDD feature
  `@siteintel`.
- **Fix: `ExternalApiKey` admin change form no longer renders the stored key in plain text.** The key is a
  write-only field (`new_key`, `PasswordInput`); leaving it blank on save keeps the stored value. The add
  form requires it, so no empty key is created.
- **Fix: one in-flight audit per (domain, channel).** A database constraint (migration `0003`) rejects a
  second `pending`/`running` `Audit` row for the same domain and channel; `request_audit` catches the race
  and returns the winning audit instead of creating a duplicate (never `None`: a winner that already finished is
  found as the valid or newest audit). The migration first fails all but the newest duplicate in-flight audit.
  A rerun that would put a second audit in flight answers 409 `audit_in_flight` instead of a 500.
- **Fix: a lost `pending` audit no longer blocks its domain.** `sweep_stuck_audits` fails `pending` audits
  older than `SITEINTEL_AUDIT_STUCK_MINUTES` too.
