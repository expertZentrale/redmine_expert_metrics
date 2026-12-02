# Copilot instructions – redmine_expert_metrics

This file mirrors [`CLAUDE.md`](../CLAUDE.md). The two are intentional duplicates for
different tools — **keep them in sync when either changes.**

## Overview

Small Redmine plugin: "who is active right now", "who uses the REST API" and "which requests
are slow" as admin pages + JSON, aggregate numbers, mail/API counters and per-process
performance series as Prometheus metrics on `/metrics`. Four migrations (counter table, API
usage table, slow-request table, its `frequent_sql` column), no permissions, four settings: `api_usage_enabled` (off by
default) — while off, `ApiUsagePatch` returns before any query and `Collector.collect` leaves
`api_*` nil, so `/metrics` omits those series; `performance_metrics_enabled` (off by default),
`slow_request_threshold_ms` (default 2000, nil on old installs → `Performance.threshold_ms`
falls back) and `slow_requests_token` (empty; `ExpertMetricsSlowRequest.access_token` returns
nil below `TOKEN_MIN_LENGTH` = 32 chars).

This directory lives inside the parent `redmine-expert` deployment repo (`../../`). It is
**not** a Redmine checkout — Redmine only exists inside the Docker image. Run everything
from the parent repo root and read its `README.md` first (hard rule: never `docker exec`;
rebuild with `docker-compose -f docker-compose.yml up --build`).

## Layout

- `lib/redmine_expert_metrics/collector.rb` – all queries; returns a string-keyed hash,
  cached 15 s under `Collector::CACHE_KEY`. Activity comes from core's session tokens
  (`tokens.action = 'session'`, `updated_on` bumped by `User.verify_session_token`).
- `lib/redmine_expert_metrics/exposition.rb` – Prometheus text rendering. Aggregates only,
  never user names.
- `app/controllers/expert_metrics_controller.rb` – `prometheus` (`GET /metrics`, optional
  `metrics_token` from `Redmine::Configuration`), `active_users`, `api_usage` and
  `slow_requests` (admin HTML/JSON). `slow_requests.json` also opens to the plugin setting
  `slow_requests_token` as `Authorization: Bearer` (header only, JSON only, no account:
  `slow_requests_token?` skips `check_if_login_required` and `authorize_slow_requests` skips
  `require_admin`). Never combine `:only` with `:if` on `skip_before_action`: both become skip
  conditions, so the filter is skipped when *either* holds — the method checks the action itself.
  Core offers the Bearer header to OAuth first (Redmine 6.1+), finds no access token and leaves
  the user anonymous.
- `lib/redmine_expert_metrics/api_usage_patch.rb` + `app/models/expert_metrics_api_usage.rb` –
  prepended to `ApplicationController`, wraps core's `find_current_user` and records every
  request authenticated by API credentials (key / Basic key / Basic password / OAuth) as daily
  rows per user, verb, auth and User-Agent (`expert_metrics_api_usages`, atomic UPDATE then
  INSERT like the counter), plus `ExpertMetricsCounter` `api_requests` (`"VERB:auth"`) for
  Prometheus. Switch-user is booked on the key owner; the path is stored without query string;
  rows are purged after `RETENTION_DAYS` (90) from the request path, `Collector.collect` and the
  admin page (`purge_if_due`, hourly, never raises), plus `rake redmine_expert_metrics:purge_api_usage`.
  Any error is logged and swallowed.
- `lib/redmine_expert_metrics/mail_observer.rb` + `app/models/expert_metrics_counter.rb` –
  `Mail` observer counting core notifications (`X-Mailer: Redmine`, label `X-Redmine-Project`)
  into `expert_metrics_counters`. `lib/redmine_expert_metrics/helpdesk_message_patch.rb` (included
  into `HelpdeskMessage` from init.rb when redmine_expert_helpdesk is present) counts helpdesk
  customer mails there too (`helpdesk_mails`, label `"<project>:<direction>"`), in an
  `after_commit` on create under the ticket's project at that moment; incoming mail without a
  mailbox (legacy import) is skipped. Never derive a counter from current table contents:
  moving or deleting rows lowers it, and Prometheus reads every drop as a reset (1.6.1).
- `lib/redmine_expert_metrics/mail_failures.rb` – subscribed once to `deliver.action_mailer`
  (`MailFailures.subscribe!` from init.rb). When the payload carries `:exception_object`, it writes
  the `mail delivery failed:` warn line (reason, mailer, recipients, Message-ID, error cut to 300
  chars) and counts `mail_delivery_failures` (label `"<mailer>|<reason>"`, reason = SMTP code
  `550 5.4.1` or error class). Core's `Mailer.deliver_mail` swallows the error and Mail then
  informs its observers anyway, so the subscriber marks the Message-ID in a thread-local and
  `MailObserver.delivered_email` calls `MailFailures.failed?` first (it clears the mark, so a
  mailer that re-raises and skips the observers cannot leave it on the next mail).
- `lib/redmine_expert_metrics/performance.rb` + `registry.rb` + `request_timing_patch.rb` +
  `hook_timing_patch.rb` – performance metrics. `RequestTimingPatch` (prepended to
  `ApplicationController#process_action`, skips `/metrics` itself) opens a `Performance::Stats` in
  a thread-local per request; the `sql.active_record` / `process_action.action_controller`
  subscribers (attached only while the setting is on: `Performance.sync_subscriptions`, called by
  every request with the setting it read; the `perform.active_job` one stays attached from init.rb,
  `install_job_subscriber!`, so job-only processes record jobs too) and `HookTimingPatch` (prepended to
  `Redmine::Hook.singleton_class`, re-implements core's 5-line `call_hook` loop to time each
  listener) add to it, and `RequestTimingPatch#cleanup_view_runtime` adds the render time minus the
  SQL counted during it (never take Rails' `view_runtime`: it keeps SQL in unless the logger is at
  `info`, and production logs at `warn`; timed subscribers use `monotonic_subscribe` — Redmine's
  tests `travel_to` a frozen time since 6.1, under which `Time.now`-based durations read 0); `finish_request` books it into `Performance::REGISTRY` under one lock,
  sets `Server-Timing` for admins and writes an `ExpertMetricsSlowRequest` over the threshold
  (≤ 30/min/process, SQL fingerprinted — literals → `?`; `"…"` is a string only on MySQL/MariaDB,
  `Performance.double_quoted_strings?`). `Stats#add_sql` also counts statements per shape
  (`Performance.shape_key`: name + first 300 chars with fingerprint's literals masked, a string cut by
  the prefix masked to its end, never stored; ≤ 200 shapes per request, statements over
  `SHAPE_SQL_KEEP` = 4000 chars fingerprinted when first seen so the kept SQL stays bounded; a
  pre-5.1-style `CACHE`-named hit joins the one shape with the same masked text, and stays `CACHE` when shapes of two names share it); `Stats#frequent_sql` (shapes run more than once) fingerprints the top five from their *whole* first statement only
  when a slow row is written (a cut-off statement could leak half a literal) — column
  `frequent_sql` (migration 004, guarded by `frequent_sql_available?`) and `most_frequent=` on the
  warn line: that is what exposes an N+1, which never shows among the slowest. Jobs via
  `perform.active_job`.
  `Performance.process_stats` (read at scrape) also times one `SELECT 1` past the query cache
  (`db_roundtrip_seconds`, gauge `redmine_db_roundtrip_seconds`): a pod whose every statement is
  slow is waiting on its connection, which the request series cannot tell from a slow query.
  **These series are per process**: `ExpertMetricsController#prometheus` appends
  `Exposition.render_performance` *after* the cached snapshot (never put them into
  `Collector.snapshot` — it is shared via Redis across pods) and dashboards aggregate them with
  `sum`, not `max`. Never use `job` as a metric label (Prometheus' target label) — it is
  `job_class`.
- `lib/redmine_expert_metrics/purgeable.rb` – hourly `purge_if_due` claim (Redis SET NX), extended
  by `ExpertMetricsApiUsage` (90 days) and `ExpertMetricsSlowRequest` (14 days).
- `init.rb` – plugin registration, admin menu entry (icon switch for Redmine 5 vs 6/7),
  observer registration, `MailFailures.subscribe!`, `ApiUsagePatch` / `RequestTimingPatch` / `HookTimingPatch` prepends
  (guarded against dev reload).

## Conventions

- Code comments English; UI German via `config/locales/*.yml`. Seven languages (`en`, `de`, `es`,
  `fr`, `it`, `pt`, `pt-BR`): every new or changed key goes into all of them, same order as
  `en.yml`, same `%{…}` placeholders (`test/unit/locale_files_test.rb` enforces it).
- Docs bilingual: `README.md` / `CHANGELOG.md` are authoritative, `README.de.md` /
  `CHANGELOG.de.md` are the German mirror — update both for every user-facing change.
- Credit outside contributors: when a PR from outside the team adds a feature, a translation
  or a fix, its CHANGELOG entry credits them after the text with
  `Contributed by [@login](https://github.com/login).` (DE: `Beigetragen von …`), followed by
  links to the PR and, if there is one, its issue, so the release notes carry the credit. A merged
  outside PR without an entry gets one in the next release at the latest.
- "expert" (the company) is always lowercase in user-facing text — the admin menu entry,
  labels, README, CHANGELOG. Never "Expert", not even at the start of a label. Code
  identifiers keep normal casing (`ExpertMetricsCounter`, `expert_metrics_counters`).
- Hash rockets, no frozen-string magic comments, `requires_redmine '5.0'` — keep it running
  on Redmine 5.1 (production) and 7.x (dev image).
- Plain `def ... end` — Redmine 5.1 runs on Ruby 2.7, where endless methods are a syntax
  error.
- The exposition never carries user names: the admin page may show who is active, `/metrics`
  only aggregates.
- Add the next migration number; never edit a shipped migration.

## Commands

```bash
# Stack (from the parent repo root)
docker-compose -f docker-compose.yml up --build

# Tests (from the parent repo root; -e is required, a plain PLUGIN=... prefix
# would set the variable in the compose process, not in the container)
docker-compose -f docker-compose.yml --profile test run --build --rm -e PLUGIN=redmine_expert_metrics redmine-test
```

Tests clear `Collector::CACHE_KEY` and delete all session tokens in `setup`; create test
tokens with `Token.create!(:user_id, :action => 'session')` + `update_columns(:updated_on)`.
API capture is tested end to end in `test/integration/api_usage_test.rb`
(`Redmine::ApiTest::Base`, real requests through core's `find_current_user`), request timing in
`test/integration/performance_test.rb` (`Redmine::IntegrationTest`; call `reset!` before logging
in a second user, and reset `Performance::REGISTRY` / `reset_slow_limit!` in `setup`).

## CI

- `.github/workflows/ci.yml` – plugin tests against Redmine 5.1/6.0/6.1/7.0-stable on a
  fresh MariaDB, 5.1 and 7.0 also on MySQL 8.4 and PostgreSQL 17 (the database starts in a step
  per matrix entry).
- `.github/workflows/docker-image.yml` – smoke test against the official `redmine:*` Docker
  images: the plugin is mounted in, migrated via `REDMINE_PLUGINS_MIGRATE`, and `/login` plus
  `/metrics` have to answer.
- `.github/workflows/release.yml` – runs on `vX.Y.Z` tags only, see below.

## Git and releases

Branch as `type/short-desc` (Conventional-Commit types), PR into `main`, CI must pass.
Releases are tag driven: bump `version` in `init.rb` (single source of truth), add the
`## [<version>]` section to `CHANGELOG.md` (and its German mirror), commit, then
`git tag vX.Y.Z && git push origin vX.Y.Z`. `release.yml` verifies that the tag matches the
`init.rb` version, builds the notes from the matching CHANGELOG section and attaches the
`.zip` / `.tar.gz` archives to the GitHub release.
A final step asks the plugin website (`expertZentrale/redmine-plugins`) to rebuild via a
`plugin-released` dispatch, using the `SITE_DISPATCH_TOKEN` secret (fine-grained token, Contents
read/write on that repo only); without it the site catches up on its weekly cron, and the step
never fails a release.

**Every release must also update `docs/redmine_org/`** — the copy-paste sources for the listing
at <https://www.redmine.org/plugins/redmine_expert_metrics>. That directory renders **Textile**,
not Markdown (`h3.` headings, `*bold*`, `@code@`, `"label":url`), so these files are written in
Textile and are pasted in unedited. Description and installation notes are **separate fields**
there — keep them split. Part of the release commit, not an afterthought:

- `docs/redmine_org/releases/<version>.textile` — new file per release. User-facing changes only;
  the CHANGELOG is the source but this is not a copy of it. House shape:
  `h3. redmine_expert_metrics <version> — <YYYY-MM-DD>`, then `h4. Added`/`Changed`/`Fixed`, always
  closing with `h4. Upgrade notes` (say "No migrations. Replace the plugin directory and restart."
  when that is all it takes).
- `docs/redmine_org/description.textile` — what the plugin *is*; update when a release adds a
  feature, a metric or a page, and bump the Redmine versions under *Requirements* when they move.
  **This one drifts silently**: read it end to end against the CHANGELOG since the last tag.
- `docs/redmine_org/installation.textile` — update when a step changes (new migration, new
  `configuration.yml` key, new endpoint, new gem).

`docs/redmine_org/README.md` is the full checklist. `docs/` is excluded from the release archives.
