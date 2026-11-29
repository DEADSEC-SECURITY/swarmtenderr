# Swarmtenderr

Swarmtenderr helps you understand and control your qBittorrent queue. Inspect a
torrent to see its optimizer rank, the evidence affecting its score, capacity
gates, retry cooldowns and observed metadata attempts. Watch transfers and daily
or monthly completions update live.

[Try the demo](#try-the-demo) · [Watch the tour](#try-the-demo) ·
[Why is it queued?](docs/why-a-torrent-is-queued.md) ·
[Install](#install) · [Unraid beta](docs/unraid.md) ·
[Share installation feedback](https://github.com/DEADSEC-SECURITY/swarmtenderr/issues/new?template=installation-feedback.yml)

![Dashboard with queue status, daily and monthly completions, and transfer history; synthetic demo data](docs/media/overview.jpg)

## Understand a queued torrent

Native queue position and optimizer plan rank are separate. The inspector shows
why work is waiting and how measured throughput, remaining work and ranking
factors influence its weighted cost. Unknown metadata stays **Not scored**.
Start in **Observe** mode to inspect recommendations before enabling enforcement.

Read [Why is this torrent still queued?](docs/why-a-torrent-is-queued.md) for a
practical walkthrough of conditions, evidence tiers and metadata discovery.

![Torrent inspector showing the base estimate, ranking factors and final weighted cost; synthetic demo data](docs/media/ranking.jpg)

## Try the demo

![55-second captioned synthetic screen tour: charts, queue rank, score contributions, metadata discovery and saving a duration setting](docs/media/walkthrough.gif)

[Watch or download the 55-second captioned screen tour (MP4)](docs/media/walkthrough.mp4).
It uses actual browser captures of the synthetic demo: charts, queue positions,
score contributions, missing metadata and saving a readable duration setting.
An [accessible transcript and reusable screenshots](docs/media/README.md) are included.

With Docker running, start the published image with synthetic data:

```sh
docker run --rm --name swarmtenderr-demo \
  -p 127.0.0.1:8788:8787 \
  --read-only --tmpfs /tmp \
  --tmpfs /data:uid=10001,gid=10001,mode=0700 \
  --cap-drop ALL --security-opt no-new-privileges:true \
  -e SWARMTENDERR_DEMO=true \
  -e SWARMTENDERR_PUBLIC_URL=http://localhost:8788 \
  ghcr.io/deadsec-security/swarmtenderr:0.8.2
```

Open <http://localhost:8788> and sign in with **demo / demo**. Inspect the queue,
use chart tooltips and history drill-down, and try settings. The demo cannot
change a real torrent client. Press Ctrl+C to stop it; this disposable demo's
state is discarded. If port 8788 is in use, change both the published host port
and `SWARMTENDERR_PUBLIC_URL` to the same available port.

## Tune and control your queue

- Always-visible ranking, discovery and capacity settings, with hours/minutes/seconds inputs.
- Audited pause/resume, move to top, reannounce, force start and return to queue for operators and administrators.
- Bounded **Fetch metadata now** attempts with cancellation, live results and an editable duration.
- Local accounts and roles, plus Authentik-compatible OpenID Connect sign-in with explicit group-to-role mappings.
- SQLite by default, optional PostgreSQL, Docker images for amd64/arm64 and a reusable Terraform module.

![Ranking and discovery settings in aligned columns, with hours/minutes/seconds controls and a saved six-minute interval; synthetic demo data](docs/media/settings.jpg)

One installation manages one qBittorrent 5 client. The optimizer does not delete
files or change upload policy. It does not guarantee a faster swarm or a working
source; [the ranking contract](docs/ranking.md) explains what the evidence can show.

## Help test a new installation

Try Observe mode on your own system and send an
[installation report](https://github.com/DEADSEC-SECURITY/swarmtenderr/issues/new?template=installation-feedback.yml)
with your platform, image version, database and what worked or failed. The
[Unraid beta template](docs/unraid.md) particularly needs native Unraid install,
edit/update and backup feedback. See [Contributing](CONTRIBUTING.md).

This project was mostly developed with AI under its maintainer's supervision.
The maintainer is a software developer who reviewed the work and tested it on
their own system. Release checks also exercise both database engines, real
qBittorrent transfers and native amd64/arm64 builds. AI assistance does not
replace review, testing or responsibility for a contribution.

## Install

Use Docker Compose 2 and qBittorrent 5. Create a private file outside the checkout
containing the initial administrator password (12–256 characters). Make it readable
by container UID 10001 with mode 0400 or 0600. Do not put passwords into Compose,
Terraform, shell arguments, source or image layers.

```sh
export SWARMTENDERR_PASSWORD_PATH=/absolute/private/admin-password
export SWARMTENDERR_IMAGE=ghcr.io/deadsec-security/swarmtenderr:0.8.2
docker compose -f components/swarmtenderr/config/compose.yaml up -d
```

Open <http://localhost:8787>, sign in as `admin`, and configure the client in
Settings → qBittorrent. Saving and testing a connection are separate operations;
failed credentials never produce a successful connection result. Use a TLS reverse
proxy outside localhost and set `SWARMTENDERR_PUBLIC_URL` to the exact browser
origin. Preserve WebSocket upgrades and the Origin header.

For an immutable deployment, the accepted 0.8.2 image is
`ghcr.io/deadsec-security/swarmtenderr@sha256:772b9081cfa6cbad6f49393dbc35cb835296742159f269be61f75c385580c452`.

Optional Compose overlays configure [a client secret file](components/swarmtenderr/config/compose.client-secret.yaml),
[PostgreSQL](components/swarmtenderr/config/compose.postgres.yaml),
[OIDC secret file](components/swarmtenderr/config/compose.oidc.yaml), and
[private TLS trust](components/swarmtenderr/config/compose.trust.yaml).
Each secret file stays on the Docker host. Preserve its UID 10001 readability;
Compose bind-backed secrets retain host permissions.

## Use

- **Overview:** current rates, active/queued/stalled/seeding counts, completions
  today/this month, completed payload, and daily/monthly history.
- **Torrents:** search, filters, sorting, pagination and transfer details. Permitted
  pause/resume/prioritize/reannounce actions are audited before submission.
- **Completion history:** durable events, date/name/category filters and CSV export.
  CSV exports are bounded to the first 10,000 matching records and escape formulas.
- **Activity:** requested, accepted, confirmed, rejected and uncertain outcomes;
  administrators also see account/configuration audit records.
- **Settings:** live editable general, client, optimization and SSO configuration.
  Deployment defaults, UI overrides and resets have explicit ownership.
- **Users:** administrators create accounts, assign roles, deactivate users and reset
  local passwords. Users change their own password and sign out through the account menu.

Viewers inspect; operators also use manual torrent controls; administrators manage
configuration and accounts. One active local administrator is required for recovery.
Role changes, deactivation and password changes revoke affected sessions and live
streams. Production never inherits the demo credentials.

## Optimizer

Begin in Observe mode, choose managed categories, and inspect recommendations.
Enforce mode owns native priority and the active-download ceiling only. Native
queueing must be enabled and slow torrents counted in qBittorrent. Storage
reservations pay for a complete batch, external downloads and safety buffers.
Measured throughput, completion progress, age, bounded discovery samples and retry
cooldowns influence ranking. Seeder estimates are labeled as estimates.

Manual stops, force-started transfers, excluded tags/categories, completed data and
seeding are protected. The optimizer does not delete files, force-start transfers,
change file priorities or take over repair/removal. Upload settings stay with
qBittorrent. A database lease prevents two instances of this installation from
controlling the same queue. Do not point independent installations/databases at the
same client in Enforce mode; ownership cannot be coordinated across unrelated databases.

If an upstream request has an uncertain result, inspect the native queue and return
to Observe before explicitly enabling enforcement again. Observe restores only a
native ceiling whose current value proves this installation still owns it.
An external observer feed keeps the standalone automatic scheduler in Observe
mode. Explicit manual actions remain available through the configured client.

## Configuration and data

Public defaults come from `settings.defaults.json` or `SWARMTENDERR_DEFAULTS_JSON`.
Saved UI values override deployment defaults. Administrators can edit and reset
all settings exposed by the active owner. `SWARMTENDERR_LOCKED_SETTINGS`,
`SWARMTENDERR_CONTROLS` and `controls_enabled` are compatibility inputs and no
longer block manual actions or administrator edits. Integration secrets are write-only and
stored encrypted using `/data/secret.key`, separate from the database.

SQLite lives in `/data/swarmtenderr.sqlite3` on a persistent local volume. PostgreSQL
uses `SWARMTENDERR_DATABASE_URL_FILE`; provision a dedicated database/schema and
owning role. For a remote server, use `sslmode=verify-full` and a public CA bundle.
Tables use the `swarmtenderr_` prefix. Transactional v1→v2 migration preserves old
observations/actions and rejects unknown future schema versions.

Completion records survive torrent removal and rate-sample retention. Counts use
native completion times in the selected IANA timezone. Initial connection backfills
surviving client records; older removed torrents cannot be reconstructed. Rechecks
and repeated polls do not count again. Re-added existing files require observed new
download bytes to count as another completion. A first-seen new torrent can use its
native added/completed times and downloaded-byte evidence. Very short repeated
downloads missed entirely between observations cannot be proven and are not counted.
Changing the client origin starts a separate stable client identity; avoid changing
an alias for the same client if you want one historical identity.

Rate samples are downsampled to 30 seconds with configurable retention. Completion
and audit records are durable. Trackers, magnets, save paths, integration passwords
and database URLs never appear in the dashboard data projection.

## Recovery, SSO, Terraform and releases

See [operations](docs/operations.md) for backups, restore, database transfer,
upgrade and rollback; [OIDC/Authentik](docs/oidc.md) for identity setup;
[the Terraform module](modules/swarmtenderr/README.md) for deployment ownership;
and [release engineering](docs/releases.md) for the build-once candidate and
exact-digest promotion pipeline. The [OpenAPI contract](components/swarmtenderr/config/openapi.json)
and [permissions contract](components/swarmtenderr/config/contracts.md) describe the API.

## Ranking insight

The torrent list includes optimizer rank and sorting. Inspect a torrent for plan
and completion rank, the exact weighted score and its contributions, capacity and
cooldown gates, and observed metadata attempts. Native queue position remains
separate. Unknown metadata has no invented completion score. Attempt counters
begin when observation is installed; they are not lifetime history. See
[ranking explanations](docs/ranking.md) for the contract and limits.

## Develop and test

```sh
docker build -t swarmtenderr:local components/swarmtenderr
python -B components/swarmtenderr/tests/test_container_acceptance.py swarmtenderr:local
SWARMTENDERR_IMAGE=swarmtenderr:local docker compose -f components/swarmtenderr/config/compose.demo.yaml up -d
```

The required acceptance profile runs the installed artifact's identity, SSO failure,
settings, history, migration, policy and recovery tests on both databases, then
checks real HTTP/WebSocket behavior and persistent restarts. The explicitly labeled
demo uses `demo / demo`, synthetic open-content torrents, working general/account
flows and disabled real-client/SSO mutations. It uses its own volume.

Licensed under MIT. No telemetry service or external account is required.

### Interactive charts and optimizer tuning

Both dashboard charts use locally bundled Apache ECharts 6.1.0 (Apache-2.0;
license and notices ship with the image). Hover or tap to inspect exact values;
drag the range handles to zoom, drag the plot to pan, or Ctrl-scroll to zoom.
Download and Upload are clickable legend buttons. Click a completion bar to open
that calendar period in history. The graph footer is intentionally hidden.
Keyboard users can focus a graph and use arrows/Home/End to inspect values,
plus/minus to zoom, `0` to reset, Escape to dismiss, and Enter on a completion
to open its history. Zoom and series choices survive live observations and theme
changes; signing out clears chart state. Unknown historical coverage remains
unknown, and faded bars identify partial coverage in their tooltip.

Settings → Optimization now exposes bounded ranking cadence, speed evidence,
seeded/swarm/metadata trial windows, retry delays, seeder and useful-speed
thresholds, completion-score improvement, unknown-size reservations and working
buffers. Changes are persisted, audited and validated together before saving.
An existing trial keeps its fixed deadline; updated windows govern new trials.
Deployment defaults are also accepted through the typed Terraform module and
`SWARMTENDERR_DEFAULTS_JSON`. Valid saved UI values take precedence.
The existing force-start, manual-stop, upload and keep-tag protections remain.

An external controller can optionally expose `/v1/settings` over a narrow local
Unix socket using the documented `GuardSettings` OpenAPI contract. Configure
`SWARMTENDERR_OPTIMIZER_CONTROL_SOCKET` alongside `SWARMTENDERR_OPTIMIZER_STATE`.
The Terraform module accepts `optimizer_control_directory`, mounting that one
directory read-only at `/run/optimizer`; the socket must permit UID/GID 10001.
The application never mounts the Docker socket. Only administrators can access
this connection, with the same origin/CSRF checks as other settings. The external
owner advertises supported fields, performs validation and optimistic writes,
and acknowledges the applied revision through its observer feed. The UI shows
saved versus applied state. A disconnected or stale owner is reported explicitly.
A write with an uncertain result is never retried automatically; reload first.
External-owner tuning is saved through that owner’s settings interface, keeping
one automatic scheduler in charge. General, client and SSO settings stay editable.

Verify frontend supply-chain integrity without network access using
`python -B components/swarmtenderr/tools/vendor_echarts.py`; refresh only with
its explicit `--download` option. CI verifies the asset hashes, chart helper
behavior, frontend syntax and the API schema before building either architecture.

Duration settings use separate hours, minutes and seconds fields with a readable
total and allowed range. Existing values and reset behavior are preserved. The API and Terraform continue to use whole seconds.

The built-in keep tag is `swarmtenderr-keep`. Configure `excluded_tags` for any
additional protection tags used by your installation; those tags exclude torrents from
automatic scheduling. Explicit manual actions can still control those torrents. Existing installations should include
all of their keep tags explicitly when upgrading.

The application command is `swarmtenderr`; recovery and portable backups use
`swarmtenderr-maintenance`. Exported policy metrics use the
`swarmtenderr_optimizer_` prefix. Deployment-specific paths, naming and ownership
rules belong in the deployment configuration or external controller.

Settings uses always-visible Ranking, Discovery, Capacity and Metadata subsections (and Protection when provided by an external controller). Desktop sections share equal-width columns and row boundaries; smaller screens stack them. Numeric storage, speed, percentage and retention units appear beside the input, while durations use hours, minutes and seconds.

## Manual torrent actions

For a magnet without metadata, **Fetch metadata now** temporarily force-starts
that torrent and reannounces once, independently of Observe/Enforce mode or
automatic discovery cooldowns. The inspector shows the attempt, deadline and
result, with **Cancel metadata attempt** while it is active. A reachable peer
must still supply the metadata.

Some peers disable metadata exchange for private torrents; the original tracker’s
`.torrent` file may be required instead. See the upstream
[libtorrent metadata-extension implementation](https://github.com/arvidn/libtorrent/blob/RC_2_0/src/ut_metadata.cpp#L584-L589).

The temporary force start is released when metadata is observed or the attempt
expires. A previously stopped torrent is stopped again. The default window is
three minutes; change **Settings → General → Manual metadata attempt duration**
using hours, minutes and seconds, or set Terraform's
`defaults.metadata_fetch_seconds` (60–1800 seconds). Existing attempts keep their
deadline. File payload can begin between metadata arrival and the next
observation. If the app or client is unavailable, cleanup resumes after monitoring
returns. Inspect any **Needs attention** result and explicitly retry cancellation
when necessary; uncertain requests are not automatically replayed.

Attempts survive application restarts. A later explicit pause, resume, force
start or return-to-queue request takes over from the temporary attempt. Finish
or cancel active attempts before switching client connections. Viewer accounts
remain read-only; sign in as an operator or administrator to use these controls.

Operators and administrators can pause, resume, move an unfinished download to the
top, reannounce, force start, and return a forced torrent to the normal queue.
Force start uses qBittorrent’s native queue bypass; force-started transfers remain
excluded from automatic scheduling until returned to the queue. Manual actions
also work on keep-tagged torrents and completed seeders. Completed transfers have
no download queue position, so Move to top does not apply to them.

Every action checks the current single torrent directly with qBittorrent, records
intent before submission, and confirms observable outcomes on a later poll.
Demo data cannot mutate a real client. Viewer roles stay read-only. Unknown
upstream outcomes are reported without automatic retries.
