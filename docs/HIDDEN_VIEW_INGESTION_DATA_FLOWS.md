# Hidden View ingestion diagram: every data flow, traced to the code

This document explains each arrow in `docs/architecture-diagrams/hidden-view-ingestion-dark.png`
as the code on `main` implements it. The diagram has 91 arrows. For each one it gives the
purpose, the two ends, the components, the processing steps, the data that moves, where the
flow sits in the whole architecture, and the lines of code that do the work.

## Contents

- Read this first
- The 91 flows at a glance
- A. Ingestion: flows 1 to 30
- B. Storage and stories: flows 31 to 34
- C. The B2C band: flows 35 to 51
- D. The B2B band: flows 52 to 74
- E. The traceability band: flows 75 to 87
- F. Operations: flows 88 to 91
- Where the diagram and the code differ: 27 findings

## Read this first

**Basis.** `main` at commit `b2893a15`, merged on 16 December 2026 and still the latest when I
finished. I read the drawing from its SVG source,
`docs/architecture-diagrams/hidden-view-ingestion-dark.svg`, which sits beside the PNG. Every
box title, label and arrow end quoted here is the drawing's own text.

**Nothing was changed.** I worked on a read-only copy of `main`. I did not edit the repository,
run a workflow, or touch AWS or the production host.

**"Production" here means the configuration, not a running system.** The diagram's badges mark
what is enabled when production starts (`docs/architecture-diagrams/README.md:572`). The
repository also records that the EKS stack and then the EC2 host were deprovisioned on 15 and
16 December 2026, and that only the parts kept offline exist in AWS
(`docs/aws-architecture/README.md:165`). So where this document says production does something,
it means: this is what the tracked settings start it with when it is provisioned. I looked at
no running system.

**The numbering is mine, not the diagram's.** You asked me to follow the diagram's numbering.
The diagram has none: its SVG holds 704 text labels, none of them is a number, and it draws no
numbered markers. What it does have is a fixed set of arrows. The repository's own test of this
diagram, `tests/deploy/test_architecture_diagram.py`, reads the same SVG, counts 85 boxes and
91 arrows, and names a test for every arrow. I numbered those 91 arrows 1 to 91: band by band
from the top of the picture, and inside a band in the direction the arrows point. The table in
the next section maps each number to its arrow, so you can find any flow from the picture.

**How each flow is written.**

- **Purpose.** Why the arrow exists.
- **From / to.** The two ends, as the code names them.
- **Components.** The modules, services and AWS resources involved, where there are more than
  the two ends.
- **Steps.** What the code does, in order.
- **Data.** What moves.
- **In the architecture.** How the flow connects to the rest.
- **Diagram and code.** Only where the drawing and the code differ, or where a claim in a box
  rests on something outside the repository. All of these are gathered in the last section.
- **Code.** The lines that do the work, as `path:line` on `main` at the commit above.
- **Flow test.** The test the repository's diagram test names for this arrow.

A few flows add one line of their own, such as Limits or Status.

**What I could not check.** Three kinds of fact are outside the repository. I say so each time
one of them matters:

- The production host's own settings file, `deploy/.env`. It is not tracked. The tracked file
  `deploy/ops/host-env-defaults.env` holds the values every deploy adds when the host names
  none, and I cite that file where it decides something. A deprovision exports the host's file
  and a reprovision installs it again (`deploy/ops/deprovision-export.sh:363`,
  `deploy/ops/reprovision-restore.sh:95`), so its values outlive the host, outside the
  repository.
- GitHub repository variables and secrets, such as `EKS_SERVES_SITE`, `EKS_SCHEDULE`,
  `SHIPGUARD_ENABLED` and the Anthropic key.
- What is applied in AWS. I cite the tracked Terraform variable files,
  `terraform/crawl/prod.tfvars` and `terraform/eks/prod.tfvars`, and Terraform's defaults.

The diagram's README says some ON badges rest on a reading of production's `deploy/.env` made
on 2026-12-14 (`docs/architecture-diagrams/README.md:582`). Where a flow depends on that
reading, I report it as the repository's record and say that I could not confirm it.

**How this was verified.**

- Every `path:line` citation was resolved against `main`, and the cited line was read against
  the sentence it supports. There are 1,147 of them.
- Every path named here exists on `main`, except `deploy/.env`, the host's untracked file.
- Each flow's test is the one the diagram test's table names for that arrow, for all 91.
- I ran no test suite. One function was run in isolation, on the copy, to confirm finding 2.

## The 91 flows at a glance

The parts follow the picture from top to bottom. "(group)" means the arrow starts or ends on a
frame or a shared line, not on one box.

| # | Part | From | To | Label on the arrow |
|---|---|---|---|---|
| 1 | A. Ingestion | Feed list | Outlet & feed registry | "feeds" |
| 2 | A. Ingestion | Bulk import | Outlet & feed registry | "feeds" |
| 3 | A. Ingestion | Feed list | Feed discovery | "pages, not feeds" |
| 4 | A. Ingestion | Bulk import | Feed discovery | "rows without feeds" |
| 5 | A. Ingestion | Candidates (group) | Admission gate | "candidates" |
| 6 | A. Ingestion | Admission gate | Feed discovery | "admitted hosts" |
| 7 | A. Ingestion | Feed discovery | Outlet & feed registry | "feeds" |
| 8 | A. Ingestion | Outlet & feed registry | Multi-source poller | "feeds" |
| 9 | A. Ingestion | Outlet & feed registry | ingest fleet (group) | "sync" |
| 10 | A. Ingestion | Outlet & feed registry | Crawl planner | none |
| 11 | A. Ingestion | Rolling scheduler | SQS: fast + normal | "lease, send" |
| 12 | A. Ingestion | SQS: fast + normal | Fargate fetch workers | "receive" |
| 13 | A. Ingestion | Fargate fetch workers | Rolling scheduler | "re-poll ≈ 55 min" (blue loop line) |
| 14 | A. Ingestion | Rolling scheduler | Multi-source poller | "fallback: a feed 15 min overdue" (blue line) |
| 15 | A. Ingestion | Fargate fetch workers | Crawl planner | "feeds failed ×3: crawl" (blue line) |
| 16 | A. Ingestion | Crawl planner | Render fallback | "both crawls failed: render" (blue line) |
| 17 | A. Ingestion | Scheduling (group) | RSS / Atom feeds | none |
| 18 | A. Ingestion | Scheduling (group) | News APIs (keyed) | none |
| 19 | A. Ingestion | Scheduling (group) | Google News RSS | none |
| 20 | A. Ingestion | Scheduling (group) | GDELT documents | none |
| 21 | A. Ingestion | Scheduling (group) | Crawler | none |
| 22 | A. Ingestion | Scheduling (group) | Licensed wire feed (OPT) | none |
| 23 | A. Ingestion | Scheduling (group) | WebSub push | none |
| 24 | A. Ingestion | Scheduling (group) | Podcasts & TV | none |
| 25 | A. Ingestion | Scheduling (group) | Archive history | none |
| 26 | A. Ingestion | Publisher sites | RSS / Atom feeds | "GET feed" |
| 27 | A. Ingestion | Publisher sites | processing (group) | "GET page" |
| 28 | A. Ingestion | Acquisition channels (group) | the one choke point (group) | none |
| 29 | A. Ingestion | Processing (group) | Catalogue & state | "catalogue rows" |
| 30 | A. Ingestion | Archive history | Catalogue & state | "dated headlines" |
| 31 | B. Storage and stories | Catalogue & state | Story builder | "window" |
| 32 | B. Storage and stories | Story builder | Catalogue & state | "history" |
| 33 | B. Storage and stories | Story builder | Consumer front door | "stories" |
| 34 | B. Storage and stories | Catalogue & state | Consumer front door | "articles, publishers, readers' data" |
| 35 | C. B2C band | Consumer front door (group) | News & discovery | none |
| 36 | C. B2C band | Consumer front door (group) | World News Globe | none |
| 37 | C. B2C band | Consumer front door (group) | Global Coverage Explorer | none |
| 38 | C. B2C band | Consumer front door (group) | Health report | none |
| 39 | C. B2C band | Consumer front door (group) | For You & The Guide | none |
| 40 | C. B2C band | Consumer front door (group) | Saved, alerts, profile | none |
| 41 | C. B2C band | Consumer front door (group) | Tools | none |
| 42 | C. B2C band | Consumer front door (group) | Settings & onboarding | none |
| 43 | C. B2C band | Keyed surfaces (group) | Markets | "/v1/stocks" |
| 44 | C. B2C band | Feature groups (group) | Corrections & signals | none |
| 45 | C. B2C band | Feature groups (group) | Marketing site | none |
| 46 | C. B2C band | Feature groups (group) | Web app (Next.js) | none |
| 47 | C. B2C band | Feature groups (group) | Mobile apps (OPT) | none |
| 48 | C. B2C band | Feature groups (group) | Browser extension (OPT) | none |
| 49 | C. B2C band | Feature groups (group) | Email & push | none |
| 50 | C. B2C band | Corrections & signals | candidates (group) | "suggestions become candidates" (blue line) |
| 51 | C. B2C band | Consumer front door | keyed surfaces (group) | "same engine, same services" |
| 52 | D. B2B band | Catalogue & state | Platform events | "events" |
| 53 | D. B2B band | Catalogue & state | B2B data plane (RDS) | "each build; rest on demand" |
| 54 | D. B2B band | Platform events | Platform API /v1 | "events" |
| 55 | D. B2B band | Tenants & keys | Platform API /v1 | "keys" |
| 56 | D. B2B band | Platform API /v1 (group) | Data API | none |
| 57 | D. B2B band | Platform API /v1 (group) | Monitoring & history | none |
| 58 | D. B2B band | Platform API /v1 (group) | Bulk exports | none |
| 59 | D. B2B band | Platform API /v1 (group) | Webhooks | none |
| 60 | D. B2B band | Platform API /v1 (group) | Source sets & branding | none |
| 61 | D. B2B band | Platform API /v1 (group) | Stock outlook | none |
| 62 | D. B2B band | Platform API /v1 (group) | Docs, usage & account | none |
| 63 | D. B2B band | Data API | B2B customers | "JSON" |
| 64 | D. B2B band | Monitoring & history | B2B customers | "JSON" |
| 65 | D. B2B band | Bulk exports | B2B customers | "files" |
| 66 | D. B2B band | Webhooks | B2B customers | "POST" |
| 67 | D. B2B band | Source sets & branding | B2B customers | none |
| 68 | D. B2B band | Stock outlook | B2B customers | "JSON" |
| 69 | D. B2B band | Docs, usage & account | B2B customers | "JSON" |
| 70 | D. B2B band | Search facade | B2B customers | "search results" |
| 71 | D. B2B band | B2B customers | keyed surfaces (group) | "requests: a key on each (Bearer hv_live_…)" |
| 72 | D. B2B band | Tenants & keys | White-label shells | none |
| 73 | D. B2B band | Policy gate & consent | Consumer plans | "gates" |
| 74 | D. B2B band | Policy gate & consent | Sponsored units | "gates" |
| 75 | E. Traceability | Processing (group) | Stage events | "each stage's event" |
| 76 | E. Traceability | Front doors (group) | Answers & activity | "every B2C and /v1 answer" |
| 77 | E. Traceability | Answers & activity | the lineage bus (group) | none |
| 78 | E. Traceability | Stage events | the lineage bus (group) | none |
| 79 | E. Traceability | The lineage bus (group) | Lineage queue | none |
| 80 | E. Traceability | The lineage bus (group) | Lineage tables | none |
| 81 | E. Traceability | Lineage queue | Lineage workers | "batches" |
| 82 | E. Traceability | Lineage workers | Lineage tables | none |
| 83 | E. Traceability | Lineage tables | Lineage history | "archive" |
| 84 | E. Traceability | Lineage tables | Live System Map | none |
| 85 | E. Traceability | Lineage history | Live System Map | none |
| 86 | E. Traceability | The lineage record (group) | Lineage check & alerts | none |
| 87 | E. Traceability | Errors by component | Live System Map | none |
| 88 | F. Operations | CI/CD: GitHub Actions | Edge & host | "deploys" |
| 89 | F. Operations | Edge & host | AWS fleets | "jobs" |
| 90 | F. Operations | Health loop | Incidents & self-heal | "findings" |
| 91 | F. Operations | Incidents & self-heal | CI/CD: GitHub Actions | "a fix as a PR" |

## A. Ingestion: the top row, left to right (flows 1 to 30)

Production is set to run this half as follows, and the rest of this part assumes it. The values come from
`deploy/ops/host-env-defaults.env`, which every deploy adds to the host's `deploy/.env` when the
host does not name the setting:

| Setting | Production | Code default | Line |
|---|---|---|---|
| `RWE_INGEST_MODE` | `fleet` | `poller` | `deploy/ops/host-env-defaults.env:56`, `examples/ingestion/ingest_fleet.py:33` |
| `IH_INGEST_SERVICES` | `ingest-scheduler` | none | `deploy/ops/host-env-defaults.env:49` |
| `RWE_INGEST_BASE_INTERVAL` / `MIN` / `MAX` | 300 / 120 / 600 s | 3,300 / 300 / 3,300 s | `deploy/ops/host-env-defaults.env:62`, `examples/ingestion/source_schedule.py:54` |
| `RWE_INGEST_CONSUMER_THREADS` | 4 | 1 | `deploy/ops/host-env-defaults.env:58` |
| `RWE_INGEST_FAILOVER` | 1 | on in fleet mode | `deploy/ops/host-env-defaults.env:76` |
| `RWE_CRAWL_MODE` | `distributed` | in-process | `deploy/ops/host-env-defaults.env:90` |
| `RWE_RENDER_FALLBACK` | 1 | 0 | `deploy/ops/host-env-defaults.env:93`, `examples/crawl/render_capture.py:69` |
| `RWE_POLL_INTERVAL` | 30 s | 600 s | `deploy/ops/host-env-defaults.env:30`, `examples/ingestion/sources.py:1241` |
| `RWE_ARCHIVE_BACKFILL` | 1 | 0 | `deploy/ops/host-env-defaults.env:107` |

`RWE_CRAWL_ENABLED`, the crawler's master switch, is not in that file and is empty in compose
(`deploy/docker-compose.yml:207`). The Crawl planner box says "set in prod."; that rests on the
host's own `deploy/.env` (`docs/tracking/ACTION_ITEMS.md:73` records that the line exists there),
which is outside the repository, so I could not check it.

### Onboarding into the registry

#### 1. Feed list → Outlet & feed registry ("feeds")

- **Purpose.** Give the pollers a hand-kept starting list of RSS/Atom feeds.
- **From / to.** The feed list file to the set of feeds the registry polls.
- **Components.** `deploy/rss_feeds.example.txt`, mounted read-only into the api at
  `/app/feeds/rss_feeds.txt`; `rss_ingest.load_feeds`; the `feeds` table.
- **Steps.**
  1. Compose mounts the file and points `RWE_RSS_FEEDS` at it.
  2. `load_feeds` reads it on every use: one feed per line, `url` or `Name|url`, with optional
     `place=` and `tz=` attributes; blank lines and `#` comments are skipped.
  3. The poller's RSS adapter (`configured_feeds`) and the fleet's scheduler
     (`sources_from_registry`) both take the file's feeds first, then add every `active` row of
     the `feeds` table that the file does not already list.
- **Data.** `(name, url)` pairs plus `place` and `tz`.
- **In the architecture.** The file is the smallest onboarding path; everything else arrives as
  registry rows. The two are polled as one de-duplicated list.
- **Diagram and code.** The arrow reads as if the file's feeds are stored in the registry. They
  are not copied into the `feeds` table by the running system; they are merged at read time. Only
  an operator command writes them there (`examples/ops/feed_registry.py:85`, `origin="file"`).
- **Code.** `deploy/docker-compose.yml:187`, `deploy/docker-compose.yml:1718`,
  `examples/ingestion/rss_ingest.py:868`, `examples/ingestion/sources.py:1122`,
  `examples/ingestion/ingest_scheduler.py:96`, `examples/storage/store.py:2613`.
- **Flow test.** `tests/ingestion/test_feed_registry.py`, `test_configured_feeds_merge_file_and_registry`.

#### 2. Bulk import → Outlet & feed registry ("feeds")

- **Purpose.** Onboard a whole list of publishers in one pass.
- **From / to.** A CSV or JSON list in the drop folder to the `feeds` table.
- **Components.** `examples/publishers/registry_import.py`; the api's `registry-import` thread;
  `store.upsert_feeds`.
- **Steps.**
  1. The api starts a thread that wakes every `RWE_REGISTRY_IMPORT_INTERVAL` (900 s, floor 60 s)
     and calls `watch_once` on `RWE_REGISTRY_IMPORT_DIR` (`/app/data/registry-import`).
  2. `watch_once` reads each `*.csv` or `*.json`, oldest first, and calls `run(..., activate=True)`.
  3. `plan` splits the rows. A row with feeds becomes one registry row per feed URL.
  4. `upsert_feeds(..., origin="admitted", state="active")` adds new feeds; an existing feed keeps
     its state, so an operator's pause survives a re-import.
  5. The file moves to `done/`, or to `failed/` with the reason beside it.
- **Data.** Per feed: `url`, `name`, `country`, `language`, `place`, `tz`, `publisher_id`, `tier`.
- **In the architecture.** Active rows are scheduled by the ingest fleet on its next sync (flow 9).
- **Code.** `examples/api/api_fastapi.py:602`, `examples/publishers/registry_import.py:130`,
  `examples/publishers/registry_import.py:99`, `examples/publishers/registry_import.py:75`,
  `examples/storage/store.py:13500`, `deploy/docker-compose.yml:1278`.
- **Flow test.** `tests/ingestion/test_ingest_fleet_inputs.py`, `test_bulk_import_registers_feeds`.
- **Defect found while tracing.** See finding 2: a list with one unusable row is imported but
  filed under `failed/`.

#### 3. Feed list → Feed discovery ("pages, not feeds")

- **Purpose.** Route a feed-list row that turns out to be a web page or a sitemap to the stage
  that can find the site's real feeds.
- **From / to.** Feed-list rows without a feed to the `feed_discovery` work queue.
- **Components.** `rss_ingest.non_feed_entries`, `feed_discovery.feed_list_rows`, the
  `feed-discovery` service, `rss_ingest.routed_non_feeds`.
- **Steps.**
  1. The pollers record each feed's health. A URL whose recent polls, several in a row, found a
     page or a sitemap is a "non-feed" (`non_feed_entries`; no request is made, it reads the record).
  2. `feed_list_rows` turns those URLs' hosts into discovery rows, skipping aggregators.
  3. The service seeds them on every pass with `origin="feed_list"`.
  4. Once discovery has routed the host, the pollers stop polling the page (`routed_non_feeds`),
     and ask it again after the re-check period.
- **Data.** `host` and `name`.
- **In the architecture.** It keeps a mistyped or changed feed-list row from being polled forever
  as an error.
- **Code.** `examples/ingestion/rss_ingest.py:931`, `examples/publishers/feed_discovery.py:510`,
  `examples/publishers/feed_discovery.py:646`, `examples/ingestion/rss_ingest.py:949`.
- **Flow test.** `tests/ingestion/test_feed_list_routed.py` (`fd.feed_list_rows(st)`).

#### 4. Bulk import → Feed discovery ("rows without feeds")

- **Purpose.** Let a publisher be imported by its homepage alone.
- **From / to.** Imported rows that carry no feed URL to the `feed_discovery` work queue.
- **Components.** `registry_import.plan` and `run`; `store.seed_feed_discovery`.
- **Steps.** In the same pass as flow 2, a row without feeds becomes
  `{host, name, country, language}` and is seeded with `origin="import"`. Nothing is fetched here.
- **Data.** `host`, `name`, `country`, `language`.
- **In the architecture.** Discovery then asks the site what it serves (flow 7); a site with no
  feed goes to the crawler's set.
- **Code.** `examples/publishers/registry_import.py:75`, `examples/publishers/registry_import.py:104`,
  `examples/storage/store.py:13615`.
- **Flow test.** `tests/ingestion/test_ingest_fleet_inputs.py`; `tests/publishers/test_onboarding_end_to_end.py`.

#### 5. Candidates → Admission gate ("candidates")

The arrow leaves the "candidates" group, which holds three boxes.

- **Purpose.** Collect hosts that might be news sources and validate them before anyone admits them.
- **From / to.** Reader suggestions, unmatched extension lookups and the discovery channels to the
  admission queue and its probe.
- **Components.**
  - *Suggest a source:* `POST /api/me/source-suggestions`; `source_suggestion.classify` and
    `candidate`; the web page `/suggest`.
  - *Extension lookups:* `GET /api/lookup` calls `discovery_signals.note_unmatched` for a page no
    outlet matched. Only the host is kept.
  - *Discovery channels:* `examples/ops/source_campaign.py seed`, one function per channel
    (`catalogue`, `directory`, `web`, `link`, `body_link`, `suggestion`, `gdelt`, `extension`,
    `walled`).
  - *The gate:* `source_campaign.py probe` with `source_validation.validate`, the crawler's
    `RobotsPolicy` and `RateLimiter`; the hourly cron `deploy/ops/discover-sources.sh`.
- **Steps.**
  1. Each channel writes candidates with `store.record_admission_candidates`.
  2. The cron (minute 41 of every hour) seeds the default channels
     `catalogue,suggestion,extension,walled,body_link,gdelt`. These make no outside request.
     `web` runs only when a search provider is configured.
  3. `probe` validates at most `RWE_DISCOVERY_PROBE_LIMIT` (20) hosts per run, about three
     requests each, robots.txt first and failing closed, rate-limited per host. A refusal is
     remembered and the host is not asked again.
- **Data.** Candidate rows: host, channel, evidence, then the probe's gate results.
- **In the architecture.** This is the only way a host that did not arrive as a feed reaches the
  crawler or feed discovery, and a person decides the last step (flow 6).
- **Code.** `examples/api/api_fastapi.py:6309`, `examples/api/api_fastapi.py:6340`,
  `examples/api/api_fastapi.py:5953`, `examples/publishers/discovery_signals.py:68`,
  `examples/ops/source_campaign.py:280`, `examples/ops/source_campaign.py:302`,
  `examples/ops/source_campaign.py:524`, `examples/ops/source_campaign.py:560`,
  `examples/storage/store.py:12630`, `deploy/ops/discover-sources.sh:9`,
  `deploy/ops/discover-sources.sh:76`, `deploy/ops/discover-sources.sh:82`.
- **Flow test.** `tests/publishers/test_onboarding_end_to_end.py`; `tests/publishers/test_source_suggestions.py`.

#### 6. Admission gate → Feed discovery ("admitted hosts")

- **Purpose.** Turn a validated candidate into a source Hidden View fetches.
- **From / to.** An operator's admit to the `feed_discovery` queue (and to the crawler's set).
- **Components.** `store.admit_source`; `source_campaign.py admit`; the ops console's Admission
  page and `POST /api/ops/actions/admit`.
- **Steps.**
  1. A person admits, from the command line or the console. The cron never does:
     `discover-sources.sh` says "admit NEVER".
  2. `admit_source` sets the row to `admitted`, records the tier and a lifecycle entry in one
     transaction.
  3. It then seeds the host into feed discovery with `origin="admission"`.
- **Data.** `host`, publisher name, tier, reason.
- **In the architecture.** Admission is a crawl decision. Feed discovery then decides whether the
  host is polled by feed or crawled.
- **Code.** `examples/storage/store.py:13053`, `examples/storage/store.py:13114`,
  `examples/ops/source_campaign.py:604`, `examples/ops/source_campaign.py:645`,
  `examples/api/ops_portal.py:831`, `examples/api/ops_portal.py:852`, `deploy/ops/discover-sources.sh:27`.
- **Flow test.** `tests/publishers/test_onboarding_end_to_end.py` ("admitting seeds feed discovery").

#### 7. Feed discovery → Outlet & feed registry ("feeds")

- **Purpose.** Ask each publisher once which feeds it serves, and register them.
- **From / to.** The `feed-discovery` service to the `feeds` table.
- **Components.** Compose service `feed-discovery` (no profile, so it always starts);
  `feed_discovery.Discoverer`, `record`; `examples/ops/feed_expand.py` for the finders.
- **Steps.**
  1. At start the service runs `seed --defaults` (the curated outlets, feed-list rows without a
     feed, hosts with registry feeds that did not arrive as feeds), then `run --loop`.
  2. For each due host, every request robots-checked: the front page's advertised feeds and feed
     links, up to two feed-directory pages, then the conventional paths `/feed/`, `/rss`, `/rss.xml`.
  3. Each candidate is parsed and kept only if it adds articles the publisher's other feeds do not.
  4. `record` registers kept feeds with `origin="discovered"`, `state="active"`, and writes the
     host's state: `feeds`, `no_feed`, `robots`, `refused`, `dead` or `transient`, each with its
     own re-ask clock.
- **Data.** Feed rows (`url`, `name`, `language`, `country`) and one `feed_discovery` row per host.
- **In the architecture.** `feeds` hosts are polled from the next cycle. `no_feed` hosts are what
  the crawler takes when `RWE_CRAWL_FEED_FIRST` is on.
- **Code.** `deploy/docker-compose.yml:2241`, `deploy/docker-compose.aws.yml:247`,
  `examples/publishers/feed_discovery.py:532`, `examples/publishers/feed_discovery.py:213`,
  `examples/publishers/feed_discovery.py:103`, `examples/publishers/feed_discovery.py:393`,
  `examples/publishers/feed_discovery.py:402`, `examples/crawl/crawl_index.py:88`.
- **Flow test.** `tests/publishers/test_feed_discovery.py`.

### Registry into scheduling

#### 8. Outlet & feed registry → Multi-source poller ("feeds")

- **Purpose.** Tell the in-process poller what to poll.
- **From / to.** The feed list and registry to the `MultiSourcePoller` thread inside the api.
- **Components.** `sources.default_registry`, `MultiSourcePoller`, `RSSAdapter.configured_feeds`.
- **Steps.**
  1. At start the api checks its role (`process_role.runs_background()`); the EKS serving pods do
     not poll.
  2. It builds the adapter registry and starts the poller.
  3. Each cycle the RSS adapter re-reads the feed set (flow 1), so a newly registered feed is
     polled with no restart.
- **Data.** `(name, url)` per feed, with `place`, `tz` and licence attributes.
- **In the architecture.** In production (`RWE_INGEST_MODE=fleet`) the poller is the fallback for
  RSS (flow 14) and the only runner of the non-RSS adapters and the post-cycle upkeep.
- **Code.** `examples/api/api_fastapi.py:479`, `examples/api/api_fastapi.py:490`,
  `examples/api/api_fastapi.py:499`, `examples/ingestion/sources.py:2761`,
  `examples/ingestion/sources.py:1122`, `examples/ingestion/sources.py:2941`.
- **Flow test.** `tests/publishers/test_feed_discovery.py`, `test_registered_feeds_reach_the_poller`.

#### 9. Outlet & feed registry → ingest fleet ("sync")

- **Purpose.** Turn the feed set into sources the fleet schedules one at a time.
- **From / to.** The catalogue's `feeds` table and the feed file to the fleet's state database.
- **Components.** Compose service `ingest-scheduler` on the host (profile `ingest`, started by
  `IH_INGEST_SERVICES`); `IngestScheduler.sync`; `sources_from_registry`; the state store
  (`RWE_INGEST_STATE_URL`, the `crawl` database on RDS).
- **Steps.**
  1. Every `RWE_INGEST_SYNC_INTERVAL` (5 min) the scheduler reads the feed file and
     `store.active_feeds()`, and drops feeds an operator paused.
  2. It groups feeds into sources, one per `publisher_id` or, without one, per host.
  3. New sources are spread over one base interval; vanished ones are disabled.
  4. Feeds of sources the fleet has not polled yet are deferred for the poller, so the two do not
     fetch the same feed at once.
- **Data.** `{key, publisher, publisherId, feeds[...]}`, each feed with `url`, `name`, `place`,
  `tz`, `language`, `country`, `tier`, `origin`, `licenceId`, `host`.
- **In the architecture.** A source is the unit of scheduling, leasing and failover.
- **Code.** `deploy/docker-compose.yml:2170`, `deploy/docker-compose.aws.yml:271`,
  `examples/ingestion/ingest_scheduler.py:163`, `examples/ingestion/ingest_scheduler.py:96`,
  `examples/ingestion/ingest_scheduler.py:88`, `examples/ingestion/ingest_scheduler.py:177`,
  `examples/storage/store.py:13538`.
- **Flow test.** `tests/ingestion/test_ingest_fleet.py`.

#### 10. Outlet & feed registry → Crawl planner (no label)

- **Purpose.** Give the crawl its set: publishers without usable feeds.
- **From / to.** Admitted hosts and the outlet index to the crawl schedule.
- **Components.** `CrawlPlanner` (a thread in the api); `crawl_index.crawl_set`;
  `crawler.load_config`; `store.admitted_crawl_rows`; the crawl state database.
- **Steps.**
  1. The api starts the planner only when crawling is enabled and distributed, and refuses while
     a crawl safety trip is latched (`crawl_fleet_start_blocked`).
  2. `load_configs` builds the set: the JSON config, admitted hosts, and with `RWE_CRAWL_INDEX`
     the outlet index, minus hosts feeds already cover when `RWE_CRAWL_FEED_FIRST` is on.
  3. `sync` writes the schedule; `tick` leases due hosts and sends one `CrawlJob` each to the
     crawl queue; `_cycle_step` keeps the full-index cycle ledger.
- **Data.** One crawl configuration per host, then `CrawlJob{host, publisher, config, lease_token}`.
- **In the architecture.** The crawl fleet (flow 21) is the path for feedless and walled
  publishers, and the second step of the fallback chain (flow 15).
- **Code.** `examples/api/api_fastapi.py:539`, `examples/api/api_fastapi.py:555`,
  `examples/crawl/crawl_planner.py:82`, `examples/crawl/crawl_planner.py:123`,
  `examples/crawl/crawl_index.py:272`, `examples/crawl/crawler.py:448`,
  `examples/storage/store.py:13181`, `examples/crawl/crawl_planner.py:271`,
  `examples/crawl/crawl_planner.py:297`, `terraform/crawl/sqs.tf:6`.
- **Flow test.** `tests/crawl/test_crawl_planner.py`.

### The ingest fleet and the fallback chain

#### 11. Rolling scheduler → SQS: fast + normal ("lease, send")

- **Purpose.** Queue each source when it is due, with backpressure.
- **From / to.** The scheduler on the host to SQS `ih-ingest-fast-prod` and `ih-ingest-jobs-prod`.
- **Components.** `IngestScheduler.tick`; `ingest_queue.SourceJob`, `SqsJobQueue`; the two queues
  and their dead-letter queues in `terraform/crawl/ingest.tf`.
- **Steps.**
  1. Reclaim leases a worker held past their time without a result.
  2. Take the due sources, most overdue first, up to `RWE_INGEST_MAX_INFLIGHT` leased at once.
  3. Lease them in batches of 500 and build one job per source.
  4. Send each job to its lane's queue with `SendMessageBatch`. A send that fails releases the
     lease and is retried a minute later.
- **Data.** A `SourceJob`: the source key, lease token, lane, the feeds with the ETag,
  Last-Modified and content hash the last poll left, and the retry count and backoff.
- **In the architecture.** The fast lane carries sources whose interval is at or under
  `RWE_INGEST_FAST_LANE_AT` (300 s in production) and sources a WebSub hub just pinged.
- **Code.** `examples/ingestion/ingest_scheduler.py:278`, `examples/ingestion/ingest_scheduler.py:144`,
  `examples/ingestion/ingest_scheduler.py:207`, `examples/ingestion/ingest_queue.py:34`,
  `examples/ingestion/ingest_queue.py:111`, `terraform/crawl/ingest.tf:14`,
  `terraform/crawl/ingest.tf:34`, `deploy/ops/host-env-defaults.env:60`.
- **Flow test.** `tests/ingestion/test_ingest_fleet.py` (`.tick(`).

#### 12. SQS: fast + normal → Fargate fetch workers ("receive")

- **Purpose.** Fetch one publisher's feeds as one batch, off the host.
- **From / to.** The two queues to the `ingest-worker` ECS Fargate tasks.
- **Components.** `aws_ecs_service.ingest_worker` with Application Auto Scaling on queue depth
  (minimum 1 in production); `IngestWorker`.
- **Steps.**
  1. Each receive loop takes from the fast queue first, else the normal one.
  2. A job whose lease no longer holds is dropped as stale.
  3. The worker fetches the source's feeds one after another with a conditional GET (flow 26).
  4. A failed feed is asked again up to the job's retry count (3), waiting about 2, 4 and 8
     seconds; never after a refusal.
  5. It opens each new article's page once, within `RWE_INGEST_PAGE_BUDGET` (40) per job.
  6. It notes the feed's WebSub hub, writes the whole batch to the outbox table `ingest_results`,
     and only then acknowledges the message. A heartbeat keeps the lease and visibility alive.
- **Data.** In: the `SourceJob`. Out: parsed entries, validators, per-feed errors, page text, hub links.
- **In the architecture.** The workers hold no engine store and no feed file; they only fetch.
- **Code.** `terraform/crawl/ingest.tf:192`, `terraform/crawl/ingest.tf:235`,
  `terraform/crawl/prod.tfvars:81`, `examples/ingestion/ingest_worker.py:212`,
  `examples/ingestion/ingest_worker.py:252`, `examples/ingestion/ingest_worker.py:302`,
  `examples/ingestion/ingest_worker.py:325`, `examples/ingestion/ingest_worker.py:158`,
  `examples/ingestion/ingest_worker.py:96`.
- **Flow test.** `tests/ingestion/test_ingest_fleet.py`.

#### 13. Fargate fetch workers → Rolling scheduler ("re-poll ≈ 55 min", blue loop)

- **Purpose.** Ingest what the workers fetched and set each source's next poll from the end of
  this one. That is what makes the schedule rolling.
- **From / to.** The outbox `ingest_results` to the consumers in the api, then back to the
  source's due time in the state database.
- **Components.** `IngestResultsConsumer` (four threads in production), `source_schedule.next_poll`.
- **Steps.**
  1. Each consumer claims its own outbox rows (`claim_results`).
  2. `persist` ingests the entries through `rss_ingest.ingest_entries` under the ingest gate.
  3. `next_poll` computes the next interval: shorter when the source carried something new,
     longer when quiet, with a failure schedule of its own.
  4. The lease is released with the new due time, and the scheduler queues the source again then.
  5. The consumer also subscribes to WebSub hubs that are due and walls feeds that have refused
     for `RWE_INGEST_WALL_DAYS`.
- **Data.** Outbox rows in; articles into the catalogue; `next_due_at`, interval and lane back.
- **In the architecture.** The return half of the fleet's loop. Flows 11 and 12 send a source out
  and fetch it. This flow brings the result back into the api on the host, where it enters the
  catalogue through the same function as every other channel (flow 28), and sets the due time
  flow 11 reads on its next pass. Flow 14 covers a feed this loop leaves overdue.
- **Diagram and code.** The label "≈ 55 min" is the code's default base interval (3,300 s).
  Production sets 300 s with a floor of 120 s and a ceiling of 600 s, and holds a source that
  published in the last hour to 120 s. The Rolling scheduler box states the production figures.
- **Code.** `examples/api/api_fastapi.py:590`, `examples/ingestion/ingest_results_consumer.py:81`,
  `examples/ingestion/ingest_results_consumer.py:351`, `examples/ingestion/ingest_results_consumer.py:169`,
  `examples/ingestion/ingest_results_consumer.py:209`, `examples/ingestion/ingest_results_consumer.py:226`,
  `examples/ingestion/source_schedule.py:54`, `deploy/ops/host-env-defaults.env:62`.
- **Flow test.** `tests/ingestion/test_ingest_fleet.py` (the consumer).

#### 14. Rolling scheduler → Multi-source poller ("fallback: a feed 15 min overdue", blue)

- **Purpose.** Keep feeds polled if the fleet stalls.
- **From / to.** The fleet's schedule to the poller's RSS adapter.
- **Components.** `ingest_fleet.fallback_grace` (`RWE_INGEST_FALLBACK_GRACE`, 900 s);
  `ingest_fleet.PollerGuard`; `IngestScheduler._defer_poller`.
- **Steps.**
  1. The poller's own due time for a fleet-fed feed is kept at the fleet's next poll plus the grace.
  2. When a feed passes that time, the poller may fetch it, but only while it holds that source's
     lease itself; a source the fleet is handling is skipped.
  3. The poller hands the source back as polled, with the fleet's next poll one interval later.
- **Data.** Lease rows and due times; the feed itself is fetched and ingested as in flow 17.
- **In the architecture.** The fleet is primary; the poller covers only what the fleet left overdue.
- **Code.** `examples/ingestion/ingest_fleet.py:42`, `examples/ingestion/ingest_fleet.py:93`,
  `examples/ingestion/ingest_fleet.py:122`, `examples/ingestion/ingest_scheduler.py:177`.
- **Flow test.** `tests/ingestion/test_ingest_fleet.py` (`PollerGuard`).

#### 15. Fargate fetch workers → Crawl planner ("feeds failed ×3: crawl", blue)

- **Purpose.** Fetch a publisher from its site when every one of its feeds keeps failing.
- **From / to.** A failed fleet result to one crawl job on the crawl queue.
- **Components.** `feed_failover.FeedFailover` (`feed_failed`, `trigger`, `dispatch`,
  `crawl_cycles`); the results consumer; `feed_failover.Coordinator` in the api.
- **Steps.**
  1. After the worker's three retries, a source whose every feed still failed is recorded in
     `ingest_failovers` by the consumer.
  2. `dispatch` sends one `CrawlJob` for the site at once, under a lease in the crawl schedule.
  3. On later cycles the scheduler sends a crawl job instead of an ingest job.
  4. If that crawl fails or cannot be sent, the Coordinator crawls the site in-process on the host
     (`run_inprocess`, three sites a pass).
  5. When the feeds answer again the failover ends (`feed_ok`).
- **Limits.** Nothing is handed over unless the fleet mode and `RWE_INGEST_FAILOVER` are on, and
  crawling is on (`RWE_CRAWL_ENABLED`; see the note at the top of this part). Never a licensed
  feed; a breaker stops new handovers when half of the last ten minutes' results failed; at most
  `RWE_INGEST_FAILOVER_MAX` (500) sources at once.
- **Data.** `ingest_failovers` rows, a `CrawlJob`, and a monitoring "journey" per cycle.
- **In the architecture.** The second step of the chain: feeds with retries, the crawl fleet, the
  host's own crawl, then the render fleet (flow 16). It joins the two fleets. The job it sends is
  the crawl fleet's own `CrawlJob` (flow 21), and what the crawl finds returns through the crawl
  results consumer into the same ingest function (flow 28).
- **Diagram and code.** The arrow ends on the Crawl planner box, but `CrawlPlanner` is not
  called. `dispatch` sends the job to the crawl queue itself, "as the planner would". The box
  stands for the crawl fleet.
- **Code.** `examples/ingestion/feed_failover.py:334`, `examples/ingestion/feed_failover.py:376`,
  `examples/ingestion/feed_failover.py:416`, `examples/ingestion/ingest_results_consumer.py:317`,
  `examples/ingestion/ingest_scheduler.py:239`, `examples/ingestion/feed_failover.py:857`,
  `examples/ingestion/feed_failover.py:519`, `examples/api/api_fastapi.py:638`,
  `examples/ingestion/feed_failover.py:123`, `examples/ingestion/feed_failover.py:349`,
  `examples/ingestion/feed_failover.py:36`.
- **Flow tests.** `tests/ingestion/test_feed_failover.py` (three named tests).

#### 16. Crawl planner → Render fallback ("both crawls failed: render", blue)

- **Purpose.** Read a site that needs a browser, after both crawls failed.
- **From / to.** The failover on the host to SQS `ih-render-jobs-prod` and the render fleet.
- **Components.** `FeedFailover.render`; `render_capture`; `render_worker.RenderWorker` on ECS
  Fargate (`aws_ecs_service.render_worker`, 0 to 1 task); headless Chromium (`page_renderer.py`).
- **Steps.**
  1. Only when the crawl-worker job and the host's own crawl both failed, for a reason a browser
     can fix. A refusal or an unreachable site is recorded and never rendered.
  2. One render job goes to the render queue; at most one pass per crawl cycle and 30 hosts an hour.
  3. The worker opens the listing page and at most ten article pages, two at once.
  4. The results return through the crawl results consumer into the same ingest function.
- **Data.** A render job; rendered entries and article text back.
- **In the architecture.** The last step of the chain: feeds, crawl fleet, host crawl, render.
- **Code.** `examples/ingestion/feed_failover.py:574`, `examples/crawl/render_capture.py:66`,
  `examples/crawl/render_capture.py:41`, `examples/crawl/render_capture.py:43`,
  `examples/crawl/render_worker.py:38`, `terraform/crawl/render.tf:26`,
  `terraform/crawl/render.tf:177`, `terraform/crawl/prod.tfvars:64`,
  `deploy/ops/host-env-defaults.env:93`.
- **Flow tests.** `tests/ingestion/test_render_failover.py`; `tests/crawl/test_render_fallback.py`.

### Scheduling into acquisition (one shared line, nine arrowheads)

Four boxes feed one vertical line: the Multi-source poller, the Fargate fetch workers, the Crawl
planner and the Render fallback. The line ends in nine arrowheads, one per channel. Each scheduler
drives only some channels, so each arrowhead is traced on its own. Extension capture has no
arrowhead here: a reader's browser starts it, not a scheduler (see flow 28).

#### 17. Scheduling → RSS / Atom feeds

- **Purpose.** The primary channel: read each publisher's own feeds.
- **From / to.** The fetch workers (production's primary), or the poller's `RSSAdapter` (compose's
  default and the fleet's fallback), to the feed fetch.
- **Components.** `ingest_worker.IngestWorker.poll_source`; `sources.RSSAdapter`;
  `rss_ingest.fetch_feed_conditional` and `parse_feed`.
- **Steps.**
  1. The runner takes the feed's stored ETag and Last-Modified.
  2. It sends a conditional GET (flow 26). A `304` costs no parsing.
  3. `parse_feed` turns a `200` into `FeedEntry` objects.
  4. In the poller, downloads run off the ingest lock (`RWE_RSS_PREFETCH`), up to
     `RWE_RSS_FETCH_WORKERS` hosts at once (32 in production), one feed per host at a time.
- **Data.** Feed bytes in; entries (title, link, date, description, sometimes a body) out.
- **In the architecture.** Feed-first: one request per feed, usually a `304`.
- **Code.** `examples/ingestion/ingest_worker.py:325`, `examples/ingestion/sources.py:1104`,
  `examples/ingestion/sources.py:846`, `examples/ingestion/sources.py:966`,
  `examples/ingestion/rss_ingest.py:740`, `examples/ingestion/rss_ingest.py:563`.
- **Flow test.** `tests/stories/test_sources_through_their_adapters.py`.

#### 18. Scheduling → News APIs (keyed)

- **Purpose.** Add articles from aggregator APIs that cover publishers Hidden View does not poll.
- **From / to.** The poller to NewsAPI, The Guardian, NewsData, GNews, MediaStack and Currents,
  plus JSON APIs described as data.
- **Components.** `KeyedJSONAdapter` and its six subclasses; `SpecJSONAdapter`
  (`examples/data/news_api_specs.json`); `managed_sources` for providers added in the ops console.
- **Steps.**
  1. An adapter runs only with a key and either its `RWE_<PROVIDER>_ENABLED` flag or the console's switch.
  2. The poller calls each on its own interval and builds the provider's URL.
  3. The JSON is normalised to `FeedEntry` and passed to the ingest function with the provider's
     `source_type` and name.
- **Data.** The API key in the request; provider JSON back; normalised entries onward.
- **In the architecture.** Runs only in the poller, in poller and fleet mode alike.
- **Code.** `examples/ingestion/sources.py:1512`, `examples/ingestion/sources.py:1568`,
  `examples/ingestion/sources.py:1717`, `examples/ingestion/sources.py:1767`,
  `examples/ingestion/sources.py:1818`, `examples/ingestion/sources.py:1891`,
  `examples/ingestion/sources.py:1937`, `examples/ingestion/sources.py:1986`,
  `examples/ingestion/sources.py:2125`, `examples/ingestion/sources.py:767`.
- **Flow test.** `tests/ingestion/test_sources.py`.
- **Not checkable here.** Which keys production holds is in the host's `deploy/.env`. The
  repository's one statement on it is a comment in the diagram's test: that file was read on
  2026-12-14 and held keys, and GNews, NewsData and Currents articles are recorded
  (`tests/deploy/test_architecture_diagram.py:319`). I could not check that myself.

#### 19. Scheduling → Google News RSS

- **Purpose.** Follow topics and searches without a key.
- **From / to.** The poller's `GoogleNewsAdapter` to `news.google.com/rss`.
- **Steps.** The adapter is on with `RWE_GOOGLENEWS_ENABLED` or a topic or search added in the
  console. It polls every `RWE_GOOGLENEWS_POLL_INTERVAL` (900 s). The publisher comes from each
  item's `<source>` tag.
- **Data.** RSS items whose links point at Google; publisher from `<source>`.
- **In the architecture.** Polled with the other adapters; its entries enter flow 28 like any feed's.
- **Code.** `examples/ingestion/sources.py:2250`, `examples/ingestion/sources.py:2272`,
  `examples/ingestion/sources.py:2304`.
- **Flow test.** `tests/ingestion/test_body_fetch_all_sources.py`.

#### 20. Scheduling → GDELT documents

- **Purpose.** A keyless article API for breadth across countries and languages.
- **From / to.** The poller's `GDELTAdapter` to `api.gdeltproject.org/api/v2/doc/doc`.
- **Steps.** On with `RWE_GDELT_ENABLED` (compose default 1) or a query added in the console.
  Interval `RWE_GDELT_POLL_INTERVAL` (900 s in code, 1,800 s in compose, which is the box's
  "every 30 min"); `RWE_GDELT_MAX_ARTICLES` 25 a poll.
- **Data.** A query string out; article records (URL, title, date, domain, language, country) back.
- **In the architecture.** One of the poller's adapters, registered beside the news APIs and
  Google News RSS. The poller on the host runs it in both ingest modes (flow 8), and its records
  enter the catalogue through flow 28 like any feed's.
- **Code.** `examples/ingestion/sources.py:2399`, `examples/ingestion/sources.py:2409`,
  `examples/ingestion/sources.py:2419`, `examples/ingestion/sources.py:2435`,
  `examples/ingestion/sources.py:2780`, `examples/ingestion/sources.py:767`.
- **Flow test.** `tests/stories/test_sources_through_their_adapters.py` (`GDELTAdapter`).

#### 21. Scheduling → Crawler

- **Purpose.** Reach publishers with no usable feed.
- **From / to.** The Crawl planner's jobs to the crawl workers on ECS Fargate, which read the
  publisher's sitemaps and section pages.
- **Components.** `crawl_worker.CrawlWorker` (`aws_ecs_service.crawl_worker`, 1 to 8 tasks);
  `crawler.CrawlAdapter.collect`; `RobotsPolicy` (fail closed), `RateLimiter`, the fleet-wide governor.
- **Steps.**
  1. A worker receives a `CrawlJob` and checks its lease.
  2. `collect` walks the discovery ladder for the host: `/feed`, autodiscovery, `/rss`, the news
     sitemap (`discover_sitemap`), then section pages.
  3. The result goes to the outbox `crawl_results`.
  4. On the host, `CrawlResultsConsumer` hands it to `MultiSourcePoller.persist_collected`, which
     calls the ingest function.
- **Data.** A `CrawlJob` in; entries and per-request accounting out.
- **In the architecture.** In distributed mode the crawl adapters are deliberately not registered
  in the poller, so no publisher is crawled twice.
- **Code.** `examples/crawl/crawl_worker.py:275`, `examples/crawl/crawl_worker.py:486`,
  `examples/crawl/crawler.py:3022`, `examples/crawl/crawler.py:3188`, `examples/crawl/crawler.py:1412`,
  `examples/crawl/crawler.py:741`, `examples/crawl/crawl_results_consumer.py:115`,
  `examples/crawl/crawl_results_consumer.py:180`, `examples/ingestion/sources.py:2865`,
  `terraform/crawl/ecs.tf:114`, `terraform/crawl/prod.tfvars:20`.
- **Flow test.** `tests/crawl/test_crawler.py` (`discover_sitemap`).

#### 22. Scheduling → Licensed wire feed (OPT)

- **Purpose.** Read a feed that needs a credential, under a licence.
- **From / to.** The fetch workers to a licensed feed.
- **Steps.**
  1. An operator registers the feed (`licensed_feeds.register`): `origin="licensed"`, with a licence id.
  2. Terraform injects each credential from Secrets Manager into the worker as
     `RWE_LICENSED_FEED_AUTH_<ID>`, holding `Header-Name: value`.
  3. The worker adds that header when it fetches the feed. The value never reaches the database.
  4. A licensed feed is never handed to the crawl (flow 15).
- **Data.** A credential header on the request; entries back.
- **In the architecture.** A licensed feed is an ordinary registry feed with one more header. The
  fleet schedules and fetches it like any other (flows 9, 11 and 12), and its entries enter
  flow 28. It is the one kind of feed the failover never hands to a crawl (flow 15).
- **Status.** The mechanism only: the README says no licence is held, so nothing flows.
- **Code.** `examples/ingestion/licensed_feeds.py:5`, `examples/ingestion/licensed_feeds.py:91`,
  `examples/ingestion/licensed_feeds.py:36`,
  `examples/ingestion/licensed_feeds.py:33`, `terraform/crawl/ingest.tf:99`,
  `terraform/crawl/ingest.tf:170`, `examples/ingestion/feed_failover.py:350`.
- **Flow test.** `tests/ingestion/test_ingest_fleet_inputs.py` (`licensed_feeds`).

#### 23. Scheduling → WebSub push

- **Purpose.** Learn of a new article at once instead of waiting for the next poll.
- **From / to.** The fleet to a feed's WebSub hub, and the hub's ping back to the engine.
- **Components.** `websub.py`; `GET` and `POST /api/websub/{token}`; the results consumer.
- **Steps.**
  1. A worker reads the feed's advertised hub (`hub_links`).
  2. The consumer subscribes when due (`subscribe_due`): a form POST to the hub with the callback
     `{RWE_PUBLIC_BASE_URL}/api/websub/{token}` and a secret.
  3. The hub confirms with a `GET`; `verify_intent` returns its challenge.
  4. A notification arrives as a `POST`. `accept_notification` checks the `X-Hub-Signature` HMAC.
  5. A valid ping marks the source due now, on the fast lane. Its content is not ingested; the
     fleet polls the feed itself.
- **Data.** Subscription form fields out; a signed notification in; one due-time change.
- **In the architecture.** The push half of the fast lane (flow 11). On in compose
  (`RWE_INGEST_WEBSUB` default 1) and it needs fleet mode and a public base URL, both set in production.
- **Code.** `examples/ingestion/websub.py:44`, `examples/ingestion/ingest_worker.py:358`,
  `examples/ingestion/websub.py:72`, `examples/ingestion/ingest_results_consumer.py:391`,
  `examples/api/api_fastapi.py:6013`, `examples/ingestion/websub.py:99`,
  `examples/api/api_fastapi.py:6028`, `examples/ingestion/websub.py:134`,
  `examples/ingestion/websub.py:123`, `deploy/ops/host-env-defaults.env:103`.
- **Flow test.** `tests/ingestion/test_ingest_fleet_inputs.py` (`websub`).

#### 24. Scheduling → Podcasts & TV

- **Purpose.** Show which podcast and TV episodes discussed a story.
- **From / to.** The poller's post-cycle job to the listed shows' feeds.
- **Steps.**
  1. After a cycle the poller calls `media_mentions.run_if_due`.
  2. Shows come from the ops console (`managed_sources.media_shows`) or `RWE_MEDIA_FEEDS_FILE`.
  3. Episodes are parsed, cut into segments and matched to stories by shared vocabulary.
  4. Matches are stored in the `media_episodes` table and served by `GET /api/stories/{story_id}/media`.
- **Data.** Podcast RSS and YouTube feed items; mentions with a timestamp link.
- **In the architecture.** No line leaves this box for the ingest function: episodes are matched
  to stories and never written as articles.
- **Status.** On in compose (`RWE_MEDIA_MENTIONS` 1); the box says no show is listed yet, so
  nothing is fetched until one is added.
- **Code.** `examples/ingestion/sources.py:3216`, `examples/stories/media_mentions.py:586`,
  `examples/stories/media_mentions.py:141`, `examples/stories/media_mentions.py:391`,
  `examples/api/api_fastapi.py:4774`.
- **Flow test.** `tests/stories/test_media_mentions.py`.

#### 25. Scheduling → Archive history

- **Purpose.** Load a year of dated headlines from an outside archive, for point-in-time search.
- **From / to.** The poller's `ArchiveLoader` to GDELT's quarter-hour GKG files.
- **Steps.**
  1. On with `RWE_ARCHIVE_BACKFILL` (off in compose, 1 in production); one step every
     `RWE_ARCHIVE_BACKFILL_INTERVAL` (300 s).
  2. Each step downloads the next files not on record, newest first, 10 files a cycle by default,
     across 365 days, in the English and the translated editions.
  3. Each file is size-checked, unpacked and read for article URL and page title.
- **Data.** Zipped CSV files in; `(URL, first sighting time, headline then)` out.
- **In the architecture.** It bypasses the ingest function and adds no article (flow 30).
- **Code.** `examples/ingestion/sources.py:2563`, `examples/ingestion/sources.py:2589`,
  `examples/ingestion/sources.py:2592`, `examples/ops/archive_backfill.py:88`,
  `examples/ops/archive_backfill.py:93`, `examples/ops/archive_backfill.py:236`,
  `examples/ops/archive_backfill.py:327`.
- **Flow test.** `tests/ops/test_archive_backfill.py`.

### Publisher sites

#### 26. Publisher sites → RSS / Atom feeds ("GET feed")

- **Purpose.** The actual download of a feed from a publisher.
- **From / to.** The publisher's server to the fetch worker or the poller.
- **Steps.** `fetch_feed_conditional` sends `If-None-Match` and `If-Modified-Since` from the last
  poll. A `304` ends the poll for that feed; a `200` returns the body and the new validators.
  Feeds of one host are never fetched in parallel.
- **Data.** HTTP request with validators; RSS or Atom XML, or `304`.
- **In the architecture.** The request that leaves Hidden View for a publisher's feed. The
  fleet's workers (flow 12) and the poller (flows 14 and 17) both call this one function, so the
  same manners hold whichever runs: robots.txt is checked before the request, and each request's
  status, size and time are recorded for monitoring. What returns is parsed and enters flow 28.
- **Code.** `examples/ingestion/rss_ingest.py:740`, `examples/ingestion/rss_ingest.py:757`,
  `examples/ingestion/rss_ingest.py:759`, `examples/ingestion/rss_ingest.py:680`,
  `examples/ingestion/rss_ingest.py:754`, `examples/ingestion/rss_ingest.py:767`,
  `examples/ingestion/ingest_worker.py:218`, `examples/ingestion/sources.py:998`.
- **Flow test.** `tests/ingestion/test_feed_registry.py`.

#### 27. Publisher sites → processing ("GET page")

- **Purpose.** Read the article's own page when the channel delivered no full body.
- **From / to.** The publisher's article page to the Article page & body stage.
- **Components.** `body_fetch.py` (queue, drain, pinned connection); the `page-fetcher` service
  (profile `feeds`, started in production by `IH_FEEDS_SERVICES=page-fetcher`); in fleet mode the
  workers' `article_page`.
- **Steps.**
  1. With `RWE_BODY_FETCH=1` (compose default), ingest queues each new row that may be fetched.
  2. Never fetched: a row with a full body, a reader-private (extension) row, an outlet with a
     recorded paywall, a URL robots.txt disallows. Each skip is recorded with its reason.
  3. The drain fetches politely: a delay per host, a per-drain budget, a daily cap of 20,000, a
     byte ceiling, and connections pinned to a checked public address.
  4. `article_text.extract` reads the page; the body is stored only if the row still has none.
- **Data.** HTML in; article text, and a description, title or date correction, out.
- **In the architecture.** The request that opens an article's own page, and it is made in two
  places. In fleet mode the worker opens a new article's page once, inside its job (flow 12,
  step 5), so the body fetcher has nothing left to do for that row. The body fetcher on the host
  covers the rows that still have no full body, off the ingest path: a thread or service of its
  own, never under the ingest lock. Both honour robots.txt. The stored text is what the Coverage
  Explorer reads, and each row's body event goes to the lineage record (flow 75).
- **Code.** `examples/ingestion/article_page.py:18`, `examples/ingestion/article_page.py:21`,
  `examples/ingestion/body_fetch.py:5`, `examples/ingestion/body_fetch.py:27`,
  `examples/ingestion/body_fetch.py:1094`,
  `examples/ingestion/body_fetch.py:100`, `examples/ingestion/body_fetch.py:268`,
  `examples/ingestion/body_fetch.py:247`, `examples/ingestion/body_fetch.py:140`,
  `examples/ingestion/body_fetch.py:327`, `examples/ingestion/body_fetch.py:966`,
  `examples/ingestion/sources.py:3330`, `deploy/docker-compose.yml:2281`,
  `deploy/ops/host-env-defaults.env:10`, `examples/ingestion/article_page.py:46`.
- **Flow test.** `tests/ingestion/test_body_fetch_all_sources.py`.

### Acquisition into processing and storage

#### 28. Acquisition channels → the one choke point (`rss_ingest.ingest_entries`)

Eight boxes join one line into the processing frame: RSS / Atom feeds, News APIs, Google News
RSS, GDELT documents, Crawler, Extension capture, Licensed wire feed and WebSub push.

- **Purpose.** Put every article through the same checks and scoring, whatever delivered it.
- **From / to.** Each channel's entries to `ingest_entries`.
- **Callers.** The poller for non-RSS adapters (`examples/ingestion/sources.py:767`) and for RSS
  (`examples/ingestion/sources.py:1382`, `examples/ingestion/sources.py:1462`); the fleet's
  consumer (`examples/ingestion/ingest_results_consumer.py:209`); the crawl consumer through
  `persist_collected`; Extension capture (`POST /api/me/reads`,
  `examples/api/api_fastapi.py:5031`). A WebSub
  ping carries no content; it only brings the feed's next poll forward.
- **Steps, in the order the frame lists them.**
  1. *Normalise.* Canonical URL; zoneless dates read in the publisher's zone; a future date
     clamped; an entry older than `RWE_INGEST_MAX_AGE_DAYS` dropped when that is set; an
     interstitial "junk" title refused; outlets on the block list dropped before scoring.
  2. *Source by domain.* The outlet registry resolves the publisher from the URL.
  3. *Score.* `ingest.score_with_cache`: lean, register and emotion, once, cached.
  4. *Article page & body.* New rows are queued for the body fetcher (flow 27).
  5. *Translate.* The headline's language is detected at ingest; non-English headlines are queued
     for `HeadlineTranslator` when `RWE_HEADLINE_TRANSLATE` is on (off in code and compose; the box
     says production has it on, which is in the host's `.env`).
  6. *Entities & places.* `entity_spans` extracts names at ingest; `GDELTGKGEnricher` adds places
     every 15 minutes.
- **Data.** `FeedEntry` objects in; per-batch statistics out (`new`, `duplicates`, `blocked`,
  `future_dated`, `too_old`, `unknown_outlet`).
- **In the architecture.** The single write path into the catalogue, and the single place stage
  events are emitted (flow 75).
- **Code.** `examples/ingestion/rss_ingest.py:1000`, `examples/ingestion/rss_ingest.py:1156`,
  `examples/ingestion/rss_ingest.py:1167`, `examples/ingestion/rss_ingest.py:1192`,
  `examples/publishers/outlet_registry.py:431`, `examples/ingestion/ingest.py:618`,
  `examples/ingestion/rss_ingest.py:1381`, `examples/ingestion/headline_translation.py:1123`,
  `examples/ingestion/headline_translation.py:151`, `examples/ingestion/sources.py:2484`,
  `examples/api/api_fastapi.py:5010`, `examples/api/api_fastapi.py:5043`.
- **Flow test.** `tests/stories/test_stories_from_every_source.py`.

#### 29. Processing → Catalogue & state ("catalogue rows")

- **Purpose.** Store each article once.
- **From / to.** `ingest_entries` to the `feed_articles` table.
- **Steps.** Rows are upserted by canonical URL, in a batch (`upsert_feed_articles`), falling back
  to one row at a time if the batch is refused. A second sighting of the same URL is a duplicate,
  not a new row. A `before_flush` hook records any change to a stored article's headline, summary,
  text, date, side or category in `article_text_changes`.
- **Data.** `canonical_url`, `url`, `publisher`, title, description, published time, language,
  country, the scores, `source_type` and `source_provider`.
- **In the architecture.** The catalogue is SQLite by default and PostgreSQL on RDS in production
  (`RWE_DB_URL`). Everything below reads it.
- **Code.** `examples/ingestion/rss_ingest.py:1261`, `examples/ingestion/rss_ingest.py:1269`,
  `examples/storage/store.py:4975`, `examples/storage/store.py:4921`,
  `examples/storage/store.py:1612`, `examples/storage/store.py:1725`, `examples/storage/store.py:4405`.
- **Flow test.** `tests/stories/test_stories_from_every_source.py`.

#### 30. Archive history → Catalogue & state ("dated headlines")

- **Purpose.** Keep the archive's first sighting and headline for each article.
- **From / to.** `archive_backfill.run` to the `article_archive_sightings` table.
- **Steps.** Each file's rows are written with `record_archive_sightings`, and the window is
  marked imported so it is not downloaded again. No `feed_articles` row is created.
- **Data.** Source edition, article URL, first sighting time, headline at that time.
- **In the architecture.** Read by point-in-time search (`/v1/articles/as-of`) and time travel.
- **Code.** `examples/ops/archive_backfill.py:311`, `examples/storage/store.py:11209`,
  `examples/storage/store.py:4344`.
- **Flow tests.** `tests/ops/test_archive_backfill.py`; `tests/storage/test_archive_sightings.py`.

## B. Storage and stories: the lower half, right to left (flows 31 to 34)

The top row ends in the catalogue. From here the diagram reads right to left: the catalogue feeds
the story builder, and both feed the front door that readers reach.

Two settings decide where a story build runs, and they are not the same on the two halves of
production:

| Where | `RWE_STORY_BUILDER` | Snapshot store | Line |
|---|---|---|---|
| Code and compose default | empty, which means `inline`: the api builds | `file` | `examples/stories/story_service.py:4939`, `deploy/docker-compose.yml:759`, `deploy/docker-compose.yml:745` |
| EKS serving pods | `external`, with `RWE_STORY_BUILDER_FALLBACK=none` | `database` | `deploy/k8s/overlays/production/engine-overrides.env:10` |
| EC2 host | not set in `deploy/ops/host-env-defaults.env`; it is whatever the host's own `deploy/.env` says | must be `file+database` for the pods to see a list | `deploy/ops/lifecycle/eks.py:257` |

The host's value is outside the repository, so I could not check it. The EKS lifecycle does check
the result: it reads the `story_publication` row from inside a pod and fails when the row is
missing or old (`deploy/ops/lifecycle/eks.py:242`, `deploy/ops/lifecycle/eks.py:255`).

#### 31. Catalogue & state → Story builder ("window")

- **Purpose.** Give the clustering its input: every article of the last six days.
- **From / to.** The `feed_articles` table to `story_service._cached_build`, which runs in the
  api (`inline`) or in the `story-builder` container (`external`).
- **Components.** `examples/stories/story_builder.py`, `story_service.py`, `clustering.py`,
  `corpus.py`; compose service `story-builder` (same image and environment as the api, sharing
  the `ih-data` volume).
- **Steps.**
  1. Every `RWE_STORY_BUILDER_INTERVAL` (30 s by default) the builder calls `build_once`. That
     asks for the default view with `allow_stale=False`.
  2. The build is skipped while the cached entry is fresh. Fresh means the catalogue fingerprint
     `(row count, newest fetched_at)` has not moved and the entry is younger than
     `RWE_STORIES_CACHE_TTL` (600 s).
  3. Otherwise `_fetch` reads the window: articles from `now - RWE_STORIES_SCAN_DAYS` (6 days),
     newest first, at most `RWE_STORIES_MAX_SCAN` rows (60,000). `corpus.select` applies the tier
     boundary and reports when the row cap, not the window, was what bound.
  4. Each row gets its event countries from one batched side-table read, then `build_stories`
     clusters the rows (`clustering.DEFAULT_WINDOW_DAYS = 6`), needing at least 2 articles from 2
     publishers per story.
  5. In inline mode the same build is started by the poller after each ingest
     (`story_service.request_warm`), not by a clock.
- **Data.** Article rows as dictionaries: canonical URL, publisher, title, description, published
  time, language, scores, plus `eventCountries`; optionally stored entities and embeddings.
- **In the architecture.** This is the only place articles become stories. Everything a reader or
  a `/v1` customer sees as a story comes from this build.
- **Diagram and code.** The box says "built in the api by default, or in its own container
  (external)". Both are true of the code; which one the EC2 host runs is a host setting.
- **Code.** `examples/stories/story_builder.py:135`, `examples/stories/story_builder.py:141`,
  `examples/stories/story_builder.py:54`, `examples/stories/story_service.py:5069`,
  `examples/stories/story_service.py:4039`, `examples/stories/story_service.py:4007`,
  `examples/stories/story_service.py:3927`, `examples/stories/clustering.py:21`,
  `examples/storage/store.py:5318`, `examples/storage/store.py:10936`,
  `examples/storage/store.py:9958`, `examples/ingestion/sources.py:3179`,
  `deploy/docker-compose.yml:1871`, `deploy/docker-compose.yml:696`,
  `deploy/docker-compose.yml:731`.
- **Flow test.** `tests/stories/test_stories_from_every_source.py`.

#### 32. Story builder → Catalogue & state ("history")

- **Purpose.** Keep what each build said, so a story has a stable id and a past.
- **From / to.** The finished build to the story tables of the catalogue.
- **Components.** `story_service.stabilize_ids`, `attach_tags`, `_record_history`;
  `examples/stories/story_history.py`; `store.record_story_build`, `apply_story_history`,
  `apply_story_relations`.
- **Steps.** All on the unfiltered build only, in this order:
  1. `stabilize_ids` gives each cluster the id its articles were last served under
     (`story_member`), and records a pointer when a story was merged into another
     (`story_aliases`). That pointer is what later answers a merged id with a 308.
  2. `attach_tags` computes and stores the story's topics and entities.
  3. `_record_history` calls `story_history.record_build`. It writes one `story_builds` row, a
     `stories` row for each new event, a `story_snapshots` row only where a story's served fields
     changed (a fingerprint decides), `story_membership` joins and leaves, and `story_relations`
     edges.
  4. A history fault is counted and logged; the build is served as it would have been.
- **Data.** Build id and time, algorithm version, configuration hash, catalogue fingerprint;
  per story the served snapshot; per URL the join or leave.
- **In the architecture.** Nothing on the reader's path reads the history tables. The `/v1`
  history routes do, and the same call is where flows 52 and 53 start. Retention keeps 30 days
  (`RWE_RETENTION_STORY_HISTORY_DAYS`).
- **Code.** `examples/stories/story_service.py:2795`, `examples/stories/story_service.py:2982`,
  `examples/stories/story_service.py:2287`, `examples/stories/story_history.py:239`,
  `examples/storage/store.py:6092`, `examples/storage/store.py:6104`,
  `examples/storage/store.py:6976`, `examples/storage/store.py:1901`,
  `examples/storage/store.py:1880`, `examples/storage/store.py:1927`,
  `examples/storage/store.py:1963`, `examples/storage/store.py:1996`,
  `examples/storage/store.py:3681`, `examples/storage/store.py:3712`,
  `examples/storage/retention_policy.py:78`, `deploy/docker-compose.yml:1419`.
- **Flow test.** `tests/stories/test_story_history.py`.

#### 33. Story builder → Consumer front door ("stories")

- **Purpose.** Hand the built story list to the processes that answer readers.
- **From / to.** The build to `/api/stories` and `/api/story/{story_id}`.
- **Components.** `examples/stories/story_snapshot.py` (a gzip file, the `story_publication`
  table, or both); `story_service._refresh_published`, `list_stories`, `get_story`; the engine
  routes.
- **Steps.**
  1. After a build of the default view, `story_snapshot.save` writes the whole list, gzip-
     compressed JSON, to each store `RWE_STORIES_SNAPSHOT_STORE` names. The builder writes
     synchronously; an api building inline writes on a background thread.
  2. A process in external mode never clusters the default view. At most once per
     `RWE_STORY_PUBLISHED_POLL` (5 s) it checks a change token (the file's mtime and size, or the
     row's build time and digest) and loads the list only when the token moved.
  3. `/api/stories` filters, sorts and pages that cached list (`list_stories`), then adds each
     story's freshness and lifecycle summary on a copy.
  4. `/api/story/{story_id}` returns one story. For an id that a re-clustering merged away it
     answers 308 to the story that absorbed it, and only if that story is served now.
- **Data.** The full story list: id, headline, summary, coverage, lean distribution, blind spot,
  tags, placement.
- **In the architecture.** This is the seam between the EC2 host, which builds, and the EKS pods,
  which serve. The pods read the list from the shared database and build nothing.
- **Code.** `examples/stories/story_service.py:5304`, `examples/stories/story_snapshot.py:216`,
  `examples/stories/story_snapshot.py:179`, `examples/stories/story_snapshot.py:73`,
  `examples/stories/story_service.py:4992`, `examples/stories/story_service.py:5726`,
  `examples/stories/story_service.py:5924`, `examples/api/api_fastapi.py:4635`,
  `examples/api/api_fastapi.py:4685`, `examples/api/api_fastapi.py:4722`,
  `examples/api/api_fastapi.py:4704`, `examples/api/api_fastapi.py:4719`,
  `examples/storage/store.py:12067`, `deploy/k8s/overlays/production/engine-overrides.env:10`.
- **Flow test.** `tests/api/test_api_fastapi.py` (`/api/stories`).

#### 34. Catalogue & state → Consumer front door ("articles, publishers, readers' data")

- **Purpose.** Answer everything that is not a story list straight from the stored rows.
- **From / to.** The catalogue to the engine's reader routes, through the web tier.
- **Components.** Caddy on the host (or the ALB ingress on EKS), the Next.js web app, the engine.
- **Steps.**
  1. Caddy sends `/v1/*`, `/api/websub/*` and `/api/canary/hook` to the engine and everything
     else to the web app. On the EKS stack an ALB ingress stands in Caddy's place and sends the
     site's paths to the web pods. Its `/v1` and `/api/websub` rules answer 404 unless a
     Terraform switch forwards them: `ec2_platform_forward` to the EC2 host's Caddy, or
     `platform_on_eks` (for `/v1` only) to the platform pods.
  2. A page or a `web/app/api/*` route handler calls the engine at `RWE_BACKEND_URL`
     (`http://api:8000` in compose). The browser never reaches the engine for these routes.
  3. For a signed-in reader the web tier adds `X-IH-User-Id` and the shared secret `X-IH-Auth`.
     The engine trusts the id only with the matching secret, and in production mode refuses to
     start without `RWE_INTERNAL_SECRET`.
  4. The route reads the catalogue: `/api/publishers/{name}` joins the curated registry with
     counted catalogue facts; `/api/discover` and `/api/search` read `feed_articles`; `/api/me/*`
     reads and writes the reader's own rows (`users`, `user_settings`, `reads`, `saved_articles`).
- **Data.** Article rows, publisher profiles, and the reader's reads, settings and saved items.
- **In the architecture.** Flow 33 carries the derived view; this one carries the stored facts.
  Together they are everything the B2C band shows.
- **Diagram and code.** The box draws Caddy as the front door. That is the EC2 host's path; the
  EKS stack has an ALB ingress in its place. Which of the two answers `hidden-view.com` is
  decided outside the code. The tracked `terraform/eks/prod.tfvars` leaves `site_hostnames` and
  `ec2_platform_forward` commented out, so by the tracked values the ALB serves
  `eks.hidden-view.com` only and the site's own names stay on Caddy. The applied values, the DNS
  records and the repository variable `EKS_SERVES_SITE` are production facts I could not read.
- **Code.** `deploy/Caddyfile:35`, `deploy/Caddyfile:60`, `deploy/k8s/base/ingress.yaml:9`,
  `deploy/k8s/base/ingress.yaml:42`, `deploy/k8s/base/ingress.yaml:66`,
  `terraform/eks/variables.tf:107`, `terraform/eks/variables.tf:113`,
  `terraform/eks/prod.tfvars:26`, `terraform/eks/prod.tfvars:27`, `web/lib/backend.ts:19`,
  `web/lib/engine-auth.ts:23`, `web/lib/engine-auth.ts:27`, `examples/api/api_fastapi.py:3397`,
  `examples/api/api_fastapi.py:3472`, `examples/api/api_fastapi.py:4578`,
  `examples/publishers/publisher_service.py:296`, `examples/api/api_fastapi.py:4600`,
  `examples/api/api_fastapi.py:4863`, `examples/api/api_fastapi.py:4994`,
  `examples/storage/store.py:492`, `examples/storage/store.py:547`,
  `examples/storage/store.py:642`, `examples/storage/store.py:1270`.
- **Flow test.** `tests/api/test_api_fastapi.py` (`/api/publishers`).

## C. The B2C band: features, surfaces and feedback (flows 35 to 51)

Every flow in this band has the same shape. A page in the Next.js app, or a `web/app/api/*`
route handler, calls one engine route over the private network (`RWE_BACKEND_URL`), and the
engine answers from the story list (flow 33) or the catalogue (flow 34). A route under
`/api/me/` needs a signed-in reader (`_require_real_user`). The catalogue reads (stories, the
globe, discover, search, the analyzer, the estimate) answer anyone.

### From the front door to the eight feature groups

One line leaves the Consumer front door and fans out into eight arrows, one per feature group.

#### 35. Consumer front door → News & discovery

- **Purpose.** Show the news itself: the home page, stories, blind spots, discover, search,
  topics, publisher profiles and time travel.
- **From / to.** The story list and the catalogue to the reading pages.
- **Components.** Pages `/`, `/stories`, `/stories/[id]`, `/discover`, `/search`, `/topics`,
  `/publishers/[name]`, `/time-travel`; engine modules `story_service`, `discover`, `search`,
  `publisher_service`, `time_travel_research`.
- **Steps.**
  1. `/api/stories` filters and pages the cached story list (topic, publisher, lean, country,
     blind spot, tag, type, dates). `/api/story/{id}` returns one story with all its coverage.
  2. `/api/discover` lists catalogue articles and applies the reader's own source controls.
  3. `/api/search` runs the catalogue search. `/api/search/years` lists the calendar years the
     catalogue holds articles for; Time Travel offers those years.
  4. `/api/time-travel/research` returns the articles about a topic as they stood at an instant.
  5. `/api/stories/{id}/media` returns podcast and TV mentions of a story. It is empty while the
     feature is off or no listed show matches (flow 24).
- **Data.** Story and article models: headline, summary, coverage by lean, publisher, dates.
- **In the architecture.** This is the main reader of both the story build and the catalogue.
- **Code.** `examples/api/api_fastapi.py:4635`, `examples/api/api_fastapi.py:4600`,
  `examples/stories/discover.py:188`, `examples/api/api_fastapi.py:4863`,
  `examples/api/search.py:33`, `examples/api/api_fastapi.py:4907`,
  `examples/api/time_travel_research.py:824`, `examples/api/time_travel_research.py:590`,
  `examples/api/api_fastapi.py:4774`, `examples/api/api_fastapi.py:4578`,
  `examples/api/api_fastapi.py:4722`, `web/app/(app)/page.tsx`, `web/app/(app)/stories/[id]/page.tsx`,
  `web/app/api/stories/route.ts`, `web/app/api/discover/route.ts`, `web/app/api/search/route.ts`.
- **Flow tests.** `tests/api/test_api_fastapi.py` (`/api/discover`);
  `web/e2e/specs/discover.spec.ts`.

#### 36. Consumer front door → World News Globe

- **Purpose.** Place today's stories on a globe, where each event happened.
- **From / to.** The served story list to `/world`.
- **Components.** `examples/stories/world_view.py`; pages `/world` and `/embed/world`.
- **Steps.**
  1. `/api/world` takes the list `/api/stories` pages through (`served_story_view`): the cached
     build, served stale while it refreshes, rebuilt only when the cache has expired. It does no
     clustering of its own, and keeps its answer for 60 seconds.
  2. `build_world` groups stories by country; with a bounding box, `build_viewport` returns the
     points inside it.
  3. A story is placed by event consensus, then by headline mentions. The outlet's home country
     never stands in.
  4. The mobile app shows the same page through `/embed/world` in a WebView.
- **Data.** Country totals, points with coordinates, and each point's story.
- **In the architecture.** A second view of flow 33's list; it adds no data of its own.
- **Code.** `examples/api/api_fastapi.py:4290`, `examples/api/api_fastapi.py:4311`,
  `examples/stories/world_view.py:152`, `examples/stories/world_view.py:236`,
  `examples/stories/story_service.py:5425`, `web/app/(app)/world/page.tsx`,
  `web/app/embed/world/page.tsx`, `web/app/api/world/route.ts`, `mobile/app/world.tsx`,
  `mobile/components/world/globe-web-view.tsx:15`.
- **Flow test.** `tests/stories/test_world_view.py`.

#### 37. Consumer front door → Global Coverage Explorer

- **Purpose.** Read one event by where its coverage came from.
- **From / to.** The served story list to `/explorer` and to two panels of the story page.
- **Components.** `examples/stories/coverage_explorer.py`, `explorer_view.py`.
- **Steps.**
  1. `/api/explorer/events` lists events from the served story view, with each publisher's home
     country from a cached lookup.
  2. `/api/stories/{id}/publishers` builds the per-publisher summaries, quoted from the articles
     ("In their words").
  3. `/api/stories/{id}/timeline` returns the story's articles in publication order together
     with its recorded snapshots (flow 32).
- **Data.** Events, countries of origin, publishers, quoted summaries with numbered sources.
- **In the architecture.** Among the reader routes, the timeline is the one that reads the
  story history flow 32 writes. The other reader of that history is the keyed route
  `/v1/stories/{id}/history` (flow 57).
- **Code.** `examples/api/api_fastapi.py:4347`, `examples/stories/coverage_explorer.py:409`,
  `examples/api/api_fastapi.py:4506`, `examples/stories/coverage_explorer.py:2761`,
  `examples/api/api_fastapi.py:4451`, `examples/api/api_fastapi.py:4490`,
  `examples/api/platform_api/routes.py:1077`, `web/app/(app)/explorer/page.tsx`,
  `web/app/api/explorer/events/route.ts`.
- **Flow tests.** `tests/stories/test_coverage_explorer.py`;
  `web/e2e/specs/coverage-explorer.spec.ts`.

#### 38. Consumer front door → Health report

- **Purpose.** Score a reader's own news diet on a 0 to 100 scale, and show how it moved.
- **From / to.** The reader's stored reads and report snapshots to `/report`, `/report/weekly`,
  `/report/monthly`, `/analytics` and `/history`.
- **Components.** `api_server.Backend` (imported as `engine`), `personalize.Personalizer`.
- **Steps.**
  1. `/api/report` picks one of three reports. A signed-in reader at or above the read threshold
     gets a measured report from their own reads. Below it, an estimate from the outlets they
     chose at onboarding. Anyone else gets the demo reader, marked `sample`.
  2. For the reader's own report it adds the change since their snapshot a month ago.
  3. `/api/me/analytics` builds trends from stored snapshots, reads and recommendation events.
     The box's "weekly and monthly" are two pages, `/report/weekly` and `/report/monthly`. Both
     draw from this route; there is no separate weekly or monthly computation in the engine.
- **Data.** Overall score, per-metric scores, improvements, coverage counts, time series.
- **In the architecture.** The reads come from flow 41's capture and from the app itself.
- **Code.** `examples/api/api_fastapi.py:4080`, `examples/api/api_fastapi.py:4171`,
  `examples/recs/personalize.py:442`, `examples/api/api_fastapi.py:5264`,
  `examples/api/api_server.py:2090`, `examples/storage/store.py:4781`,
  `examples/storage/store.py:14011`, `examples/api/api_server.py:2323`,
  `web/app/(app)/report/page.tsx`, `web/app/(app)/report/weekly/page.tsx`,
  `web/app/(app)/report/monthly/page.tsx`, `web/components/report/period-analytics.tsx:60`,
  `web/hooks/use-data.ts:212`, `web/app/api/analytics/route.ts:32`,
  `web/app/api/report/route.ts`.
- **Flow tests.** `tests/api/test_api_fastapi.py` (`/api/report`);
  `web/e2e/specs/health-report.spec.ts`.

#### 39. Consumer front door → For You & The Guide

- **Purpose.** Recommend what to read next, and answer questions about the reader's report.
- **From / to.** The reader's reads and the corpus to `/recommendations` and `/coach`.
- **Components.** `examples/recs/personalize.py`, `examples/api/api_server.py`, the `rwe/`
  package, `examples/api/coach_service.py`, `examples/stories/story_continuation.py`.
- **Steps.**
  1. `/api/recommendations` asks `_serve` whose data to use. A signed-in reader past the read
     threshold is answered by the personalizer from their own reads. A signed-in reader with no
     reading of their own gets an empty list. An anonymous request gets the showcase reader. The
     recommender classes come from `rwe`.
  2. It attaches images and explanations, drops paywalled or blocked outlets if the reader asked,
     and records the picks shown, each with its cross-cutting flag.
  3. `/api/me/continuation` offers the other side after a read. It answers `null` unless
     `RWE_STORY_CONTINUATION` is on; compose and the EKS base both default it to 0.
  4. `/api/coach` routes a measured reader's message through `coach_turn` when `RWE_COACH_V2` is
     on, else through the older reply. The EKS production overlay sets it to 1; the EKS base
     file has 0.
- **Data.** Recommendation cards with a reason; coach messages that cite the report's numbers.
- **In the architecture.** Reads `feed_articles` for candidates and the reader's rows for taste.
- **Code.** `examples/api/api_fastapi.py:6592`, `examples/recs/personalize.py:447`,
  `examples/api/api_server.py:3016`, `examples/api/api_server.py:1624`,
  `examples/storage/store.py:14228`, `examples/api/api_fastapi.py:5169`,
  `examples/stories/story_continuation.py:255`, `examples/api/api_fastapi.py:6818`,
  `examples/api/coach_service.py:982`, `deploy/k8s/overlays/production/engine-overrides.env:14`,
  `examples/api/api_fastapi.py:3698`, `deploy/docker-compose.yml:923`,
  `deploy/k8s/base/engine.env:194`, `deploy/k8s/base/engine.env:30`, `rwe/__init__.py`, `web/app/(app)/recommendations/page.tsx`, `web/app/(app)/coach/page.tsx`.
- **Flow tests.** `tests/api/test_coach_api.py`; `web/e2e/specs/for-you-sections.spec.ts`.

#### 40. Consumer front door → Saved, alerts, profile

- **Purpose.** Keep a reader's saved articles, collections, follows and alerts.
- **From / to.** The reader's own rows to `/saved`, `/collections`, `/following`, `/alerts` and
  `/profile`.
- **Steps.**
  1. `/api/me/saved` lists, saves and removes. A save stores the article snapshot the reader saw,
     so the list renders without the catalogue.
  2. `/api/me/notifications` first materialises any notification that is due
     (`materialize_notifications`), then lists them for the bell.
  3. `/api/me/profile` builds streaks from stored reads and the health journey from saved
     report snapshots.
- **Data.** Saved article snapshots, notification rows, profile counts.
- **In the architecture.** The inbox is filled on fetch. Flow 49's push uses the same decision
  path and the same notification rows, but only for the event-driven kinds (a breaking story, a
  stock move).
- **Code.** `examples/api/api_fastapi.py:5850`, `examples/storage/store.py:14063`,
  `examples/storage/store.py:14036`, `examples/api/api_fastapi.py:5364`,
  `examples/notifications/notification_delivery.py:232`, `examples/api/api_fastapi.py:5277`,
  `examples/notifications/push_delivery.py:213`, `web/app/(app)/saved/page.tsx`,
  `web/app/api/me/saved/route.ts`, `web/app/api/me/notifications/route.ts`.
- **Flow test.** `web/e2e/specs/saved.spec.ts`.

#### 41. Consumer front door → Tools

- **Purpose.** Analyse any news link, look up the page a reader has open, and capture reads.
- **From / to.** A URL from the reader to an analysis, a lookup or a stored read.
- **Steps.**
  1. `/api/analyze` (public) analyses a link with `article_analyzer.analyze`.
  2. `/api/lookup` (public) returns the article, its story and the outlet's ratings for a page,
     each only when held. A page it does not hold is noted as a discovery signal, by host only,
     which feeds flow 5.
  3. `/api/me/reads` stores a batch of reads. Each read from the extension is then also offered
     to the catalogue through `ingest_entries` (flow 28) as source type `extension`, unless an
     operator has paused that channel. The read itself is recorded first.
- **Data.** A URL in; an analysis, a lookup result or a count of stored reads out.
- **In the architecture.** The only reader feature that writes into the ingestion path.
- **Code.** `examples/api/api_fastapi.py:4936`, `examples/reports/article_analyzer.py:147`,
  `examples/api/api_fastapi.py:5933`, `examples/stories/article_lookup.py:186`,
  `examples/api/api_fastapi.py:5953`, `examples/api/api_fastapi.py:5043`,
  `examples/api/api_fastapi.py:5010`, `examples/api/api_fastapi.py:5031`,
  `examples/api/api_fastapi.py:5128`, `web/app/analyze/page.tsx`, `web/app/suggest/page.tsx`, `web/app/api/lookup/route.ts`,
  `web/app/api/me/reads/route.ts`.
- **Flow test.** `tests/api/test_analyze_api.py`.

#### 42. Consumer front door → Settings & onboarding

- **Purpose.** Give a first estimate before an account exists, and hold a reader's settings.
- **From / to.** The onboarding choices and settings forms to the reader's rows.
- **Steps.**
  1. `/api/estimate` computes an estimate from the outlets selected, never from invented reads.
  2. `/api/me/settings` reads and updates settings: language, theme, notification choices and
     the recommendation sliders.
  3. `/api/me/tokens` mints the per-user token the extension presents. The mobile sign-in
     (flow 47) mints the same kind of token through this route.
- **Data.** Outlet names in; a report marked `estimate` out. Settings rows. A bearer token,
  shown once.
- **In the architecture.** The token minted here is the credential for flows 47 and 48.
- **Code.** `examples/api/api_fastapi.py:4924`, `examples/api/api_server.py:2316`,
  `examples/api/api_fastapi.py:5293`, `examples/api/api_fastapi.py:5305`,
  `examples/api/api_fastapi.py:6431`, `web/app/onboarding/page.tsx`,
  `web/app/(app)/settings/page.tsx`, `web/app/api/estimate/route.ts`,
  `web/app/api/me/tokens/route.ts`.
- **Flow test.** `web/e2e/specs/settings.spec.ts`.

### Markets

#### 43. Keyed surfaces → Markets ("/v1/stocks")

- **Purpose.** Show the stock outlook to readers by reading it the way a customer would.
- **From / to.** The Platform API's `/v1/stocks` to the web pages `/stocks` and
  `/stocks/[symbol]`.
- **Components.** `web/lib/stocks-backend.ts`; `examples/api/platform_api/stocks.py`;
  `examples/markets/market_data.py`, `market_demo.py`.
- **Steps.**
  1. A `web/app/api/stocks/*` handler calls `platformGet`, which requests `/v1<path>` on the
     engine with the header `X-API-Key` set from `RWE_PLATFORM_STOCKS_KEY`.
  2. With no key `platformGet` returns 503 without calling the engine, and the page shows the
     feature as unavailable.
  3. The engine authenticates the key like any other (flow 71) and answers from stored market
     bars, the catalogue and the story ledger.
- **Data.** Instruments, 1D / 1W / 1M outlooks, factors, catalysts, price history. Each answer
  carries a `demo` flag when it stands on generated prices.
- **In the architecture.** The one B2C feature that goes through the B2B door. It is why this
  arrow starts on the keyed side, not at the consumer front door.
- **Diagram and code.**
  - The box says "demo prices". The provider is `RWE_MARKET_PROVIDER`, and the demo generator
    runs only when that setting names it. Compose leaves the setting empty.
  - The key reaches the compose web container from the host's `deploy/.env`, and the EKS web
    pods from the parameters their Secret is built from. Neither value is in the repository.
  - The repository's one statement on both is a comment in the diagram's test. It records that
    production's `deploy/.env` was read on 2026-12-14, and that it held the internal-plan key
    and the demo provider. I could not check that myself.
- **Code.** `web/lib/stocks-backend.ts:12`, `web/lib/stocks-backend.ts:24`,
  `web/lib/stocks-backend.ts:28`, `examples/api/platform_api/auth.py:52`,
  `examples/api/platform_api/stocks.py:65`, `examples/markets/market_data.py:431`,
  `deploy/docker-compose.yml:1978`, `deploy/docker-compose.yml:1504`,
  `deploy/ops/lifecycle/eks.py:111`, `tests/deploy/test_architecture_diagram.py:441`,
  `web/app/(app)/stocks/page.tsx`, `web/app/api/stocks/route.ts`.
- **Flow test.** `tests/api/test_platform_api.py` (`"/v1/stocks"`).

### From the feature groups to the surfaces and the feedback loop

The nine feature groups (the eight above and Markets) share one line that fans out into six
arrows: one to Corrections & signals and five to the surfaces that carry the features.

#### 44. Feature groups → Corrections & signals

- **Purpose.** Take in what readers tell the product, and keep every change to a stored article.
- **From / to.** Any feature page to the suggestion, report and correction stores.
- **Components.** `examples/publishers/source_suggestion.py`, `lean_suggestion.py`;
  `examples/ops/shipguard/intake.py`; `examples/core/corrections.py`.
- **Steps.**
  1. `/api/me/source-suggestions` re-classifies the host on the server. It records `new` and
     `queued` hosts only, within a daily cap per reader.
  2. `/api/me/lean-suggestions` records a suggested lean for review. The registry's lean is not
     changed by it.
  3. `/api/me/bug-reports` stores the report. When the host has `RWE_BUG_REPORT_GITHUB_REPO` and
     a token, it then files the report as a GitHub issue, and retries up to five older reports
     that never reached GitHub.
  4. Every committed change to a stored article becomes an article event of stage `correction`
     (`corrections.emit`). So does a notice the publisher printed in the text: a correction, a
     retraction or an update. `/api/articles/corrections` returns a row's history, oldest first.
- **Data.** Host and note; publisher and lean; description, page and context; per change the
  field, the writer, and the short value before and after. A body's text is never copied.
- **In the architecture.** The source suggestions here are what flow 50 carries back to the top.
- **Diagram and code.**
  - "filed as GitHub issues" holds only when the host is configured for it. Those two settings
    are host settings; I could not check them.
  - The box's "bug and data-error reports" arrive through one route. `data` is one of the
    classes a report is given at triage, not a second kind of report.
- **Code.** `examples/api/api_fastapi.py:6309`, `examples/api/api_fastapi.py:6393`,
  `examples/api/api_fastapi.py:5701`, `examples/ops/shipguard/intake.py:44`,
  `examples/ops/shipguard/intake.py:136`, `examples/ops/shipguard/report.py:105`,
  `examples/ops/shipguard/report.py:106`,
  `examples/core/corrections.py:101`, `examples/core/corrections.py:37`,
  `examples/storage/store.py:4555`, `examples/api/api_fastapi.py:5988`.
- **Flow tests.** `tests/api/test_bug_reports_api.py`; `tests/api/test_bug_report_intake_api.py`.

#### 45. Feature groups → Marketing site

- **Purpose.** Show the product to someone with no account.
- **From / to.** Public engine reads to `/welcome`, `/analyze`, `/crawler`, `/privacy`,
  `/onboarding` and `/signin`.
- **Steps.** These pages sit outside the signed-in route group. `/welcome` shows today's stories;
  `/onboarding` runs the estimate (flow 42); `/analyze` is the public analyzer (flow 41);
  `/crawler` is the page every crawler User-Agent points at: what is fetched, how often, and how
  to stop it. Sign-in is Google, and the beta allowlist decides who gets in.
- **Data.** Public story and article reads; nothing personal.
- **In the architecture.** Public reads are the ones the web tier marks cacheable at the edge.
- **Code.** `web/app/welcome/page.tsx`, `web/app/crawler/page.tsx`, `web/app/privacy/page.tsx`,
  `web/app/signin/page.tsx`, `web/lib/edge-cache.ts:23`, `web/lib/beta-access.ts`,
  `web/lib/auth.ts:39`.
- **Flow test.** `web/e2e/specs/welcome.spec.ts`.

#### 46. Feature groups → Web app (Next.js)

- **Purpose.** Carry every feature for a signed-in reader, on desktop and phone layouts.
- **From / to.** The feature routes to the pages under `web/app/(app)/`.
- **Steps.**
  1. NextAuth signs the reader in with Google and keeps a stateless JWT session.
  2. On first sign-in the `jwt` callback upserts the identity into the engine and stores the
     engine's user id in the session.
  3. Each route handler adds `X-IH-User-Id` and `X-IH-Auth` and relays to the engine (flow 34).
- **Data.** The session; each feature's JSON.
- **In the architecture.** The engine accepts a reader's id only with the shared secret, and the
  web tier is what holds that secret. The app and the extension therefore go through it.
- **Code.** `web/lib/auth.ts:71`, `web/lib/auth.ts:75`, `web/lib/auth-callbacks.ts:64`,
  `web/lib/engine-identity.ts:86`, `web/lib/engine-auth.ts:23`, `web/lib/backend.ts:187`,
  `examples/api/api_fastapi.py:3663`, `web/next.config.mjs`,
  `web/app/(app)/layout.tsx`, `deploy/docker-compose.yml:1903`.
- **Flow test.** `web/e2e/specs/header.spec.ts`.

#### 47. Feature groups → Mobile apps (OPT)

- **Purpose.** Carry the same features in native iOS and Android apps.
- **From / to.** The web tier's `/api/*` routes to the Expo app's screens.
- **Steps.**
  1. The app signs in natively with Google (or Apple on iOS) and receives an ID token.
  2. It posts the token to `/api/auth/mobile`. The web tier verifies it, applies the beta
     allowlist, upserts the engine user, mints a token through the engine's `/api/me/tokens` and
     returns it as a Hidden View bearer token.
  3. Every later call goes to `<apiBaseUrl>/api/...` with that token. The globe is the web's
     `/embed/world` in a WebView.
- **Data.** The same JSON the web app reads.
- **In the architecture.** The app has no route to the engine of its own; it is a client of the
  web tier.
- **Diagram and code.** The badge is OPT and the box says "not released". No tracked workflow
  sends the apps to a store: `mobile.yml` says it signs, uploads and publishes nothing.
  `mobile/eas.json` holds a submit profile for a person to run.
- **Code.** `mobile/lib/auth.ts:110`, `web/app/api/auth/mobile/route.ts:158`,
  `.github/workflows/mobile.yml:13`, `mobile/eas.json:66`,
  `web/lib/mobile-exchange.ts`, `mobile/lib/api.ts:23`, `mobile/lib/config.ts:31`,
  `mobile/app/world.tsx`, `mobile/package.json`.
- **Flow test.** `mobile/lib/auth-exchange.test.ts`.

#### 48. Feature groups → Browser extension (OPT)

- **Purpose.** Tell a reader about the page they have open, and capture reads if they opt in.
- **From / to.** The web tier's `/api/lookup` and `/api/me/reads` to the extension.
- **Steps.**
  1. The popup requests `{appUrl}/api/lookup?url=<page>` and shows the outlet and its lean.
  2. Once the reader saves a token in Options and enables capture, the background script posts
     batches of reads to `{appUrl}/api/me/reads` with `Authorization: Bearer <token>`.
  3. The Diagnostics switch is on unless the reader turns it off. Off, neither the extension's
     error reports nor its timings leave the browser.
- **Data.** A page URL out, a lookup result back; read batches out.
- **In the architecture.** Its lookups and captures re-enter ingestion (flows 5 and 28).
- **Diagram and code.** The badge is OPT and the box says "Web Store release open". No tracked
  workflow publishes the extension. `extension/package.sh` builds the release ZIP for a person
  to submit.
- **Code.** `extension/common.js:501`, `extension/background.js:37`,
  `extension/background.js:51`, `extension/common.js:685`, `extension/background.js:70`,
  `extension/background.js:386`, `extension/package.sh`, `extension/manifest.json`,
  `web/app/api/lookup/route.ts`, `web/app/api/me/reads/route.ts`, `web/lib/require-user.ts:94`.
- **Flow test.** `extension/common.test.js`.

#### 49. Feature groups → Email & push

- **Purpose.** Reach readers who opted in when a story breaks, and once a week by email.
- **From / to.** Notification rows and story events to browser push, app push and SMTP.
- **Components.** `examples/notifications/story_events.py`, `push_delivery.py`,
  `push_sender.py`, `push_native.py`, `email_delivery.py`, `email_sender.py`;
  `deploy/ops/send-digest-emails.sh`.
- **Steps.**
  1. After each poll cycle the poller runs `detect_breaking_stories`
     (`RWE_BREAKING_NOTIFICATIONS`, 1 in compose).
  2. Straight after, `push_delivery.request_delivery` starts one delivery thread
     (`RWE_PUSH_DELIVERY`, 1 in compose). A request during a run is dropped, not queued.
  3. A run plans sends only for categories with an event in the last 24 hours (breaking stories,
     stock moves), and only to readers whose settings allow push for that category. A weekly
     report is never pushed.
  4. Browser push is signed with the VAPID private key. App push goes through Expo's push
     service (`RWE_PUSH_EXPO`, 0 in compose). With neither configured, no run starts.
  5. `send-digest-emails.sh` is written for an hourly host cron; its header gives the line, at
     minute 17. It stops unless the host's `deploy/.env` has `RWE_EMAIL_ENABLED=1`. Then it
     calls `/api/internal/email/digest-run` inside the api container with the internal secret.
     That mails the weekly digests not yet sent, over SMTP or the SES API.
  6. `/api/unsubscribe` takes the signed token from the email's one-click link.
- **Data.** A push payload (title, body, link); a digest email with the reader's week.
- **In the architecture.** Push and breaking detection hang off the poller, so they run on the
  EC2 host with the rest of ingestion, never in the serving pods.
- **Diagram and code.**
  - No tracked script installs the digest cron. `bootstrap-ec2.sh` writes four cron files and
    the digest's is not one of them. `deprovision-export.sh` notes that the `ih-email` cron was
    added by hand on the host. Whether it is installed is a host fact I could not check.
  - Email needs `RWE_EMAIL_SECRET` and an allowlist besides the switch; without them nothing is
    sent. Browser push needs the VAPID private key and subject. Compose leaves all of these
    empty, so they are host settings too. The repository's one statement on production's email
    is a comment in the diagram's test, that production sends through SES SMTP
    (`tests/deploy/test_architecture_diagram.py:471`). I could not check that myself.
- **Code.** `examples/ingestion/sources.py:3290`, `examples/ingestion/sources.py:3307`,
  `examples/notifications/story_events.py:141`, `examples/notifications/push_delivery.py:624`,
  `examples/notifications/push_sender.py:150`, `examples/notifications/push_native.py:343`,
  `examples/notifications/push_native.py:46`, `examples/notifications/push_delivery.py:144`,
  `examples/notifications/push_delivery.py:196`, `examples/notifications/push_delivery.py:294`,
  `deploy/ops/send-digest-emails.sh:8`, `deploy/ops/send-digest-emails.sh:51`,
  `deploy/ops/send-digest-emails.sh:68`, `deploy/ops/bootstrap-ec2.sh:134`,
  `deploy/ops/deprovision-export.sh:20`, `examples/notifications/email_delivery.py:240`,
  `examples/notifications/email_delivery.py:249`, `examples/notifications/email_sender.py:27`,
  `deploy/docker-compose.yml:1591`, `examples/ops/email_run.py:23`,
  `examples/api/api_fastapi.py:7062`, `examples/api/api_fastapi.py:7035`,
  `examples/api/api_fastapi.py:5480`, `deploy/docker-compose.yml:1572`,
  `deploy/docker-compose.yml:1606`, `deploy/docker-compose.yml:1612`,
  `deploy/docker-compose.yml:1639`.
- **Flow tests.** `tests/notifications/test_email_digest.py`;
  `tests/notifications/test_push_delivery.py`.

### The feedback loop and the shared engine

#### 50. Corrections & signals → candidates ("suggestions become candidates", blue)

- **Purpose.** Turn a reader's suggested source into a host the admission gate will check.
- **From / to.** `/api/me/source-suggestions` to the `source_admission` table that flow 5
  reads.
- **Steps.**
  1. For a host classified `new`, the route does one DNS lookup and refuses a name that resolves
     to a private address.
  2. It then calls `record_admission_candidates` with a candidate on the `suggestion` channel.
  3. No request is made to the publisher at this point. The operator's campaign probes the host
     later (flow 5), and admission seeds feed discovery (flow 6).
- **Data.** The host, the channel name and the suggestion's context.
- **In the architecture.** This closes the loop: a reader's suggestion can end as a polled feed.
- **Code.** `examples/api/api_fastapi.py:6340`, `examples/storage/store.py:12630`,
  `examples/storage/store.py:757`, `examples/publishers/source_suggestion.py`,
  `examples/ops/source_campaign.py:524`.
- **Flow test.** `tests/publishers/test_source_suggestions.py`.

#### 51. Consumer front door → keyed surfaces ("same engine, same services")

- **Purpose.** State that readers and customers are answered by one engine.
- **From / to.** The consumer routes to the `/v1` router, inside the same FastAPI app.
- **Steps.**
  1. At import, when `RWE_PLATFORM_API` is on (1 in compose), `platform_app.mount` adds the `/v1`
     router to the app that already holds every `/api` route.
  2. Both sets of routes get the same store through `_require_store` and call the same service
     modules (`story_service`, `publisher_service`, the search).
  3. On EKS, `/v1` can also be served by a separate `platform` Deployment: the same engine
     image, serving only. It is rendered only when `terraform/eks`'s `platform_on_eks` is on.
     The variable defaults to false and the tracked `prod.tfvars` does not set it.
- **Data.** No payload of its own; it is a shared-code relationship, drawn as an arrow.
- **In the architecture.** It explains why the B2B products below need no second pipeline.
- **Code.** `examples/api/api_fastapi.py:7159`, `examples/api/platform_api/app.py:37`,
  `examples/api/platform_api/app.py:42`, `examples/api/api_fastapi.py:3647`,
  `deploy/docker-compose.yml:1423`, `deploy/k8s/base/platform.yaml:31`,
  `terraform/eks/variables.tf:113`.
- **Flow test.** `tests/api/test_platform_api.py`,
  `test_engine_mount_leaves_the_consumer_routes_alone`.

## D. The B2B band: the platform, its products and its customers (flows 52 to 74)

The B2B band adds no ingestion of its own. It reads what the top row stored and what the story
builder recorded, through a second front door: the Platform API under `/v1`, authenticated by key.
Compose switches it on by default (`RWE_PLATFORM_API`, 1).

The badge on the B2B customers box is OPT. The repository's own note on that box reads "no
customer yet" (`tests/deploy/test_architecture_diagram.py:553`). So flows 63 to 71 describe what
the code does when a key calls, not traffic I can show.

### Into the platform

#### 52. Catalogue & state → Platform events ("events")

- **Purpose.** Keep a log of what changed, so customers can be told.
- **From / to.** The story history, the breaking detector, the publisher graph and the stock
  outlook to the `platform_events` table.
- **Components.** `examples/api/webhook_delivery.py` (the `emit_*` functions);
  `store.append_platform_events`.
- **Steps.**
  1. After a build's history lands, `record_build` calls `emit_story_events`. It writes one
     `story.updated` per changed snapshot, one `story.merged` per merge and one `story.split` per
     split, from the deltas just recorded.
  2. `detect_breaking_stories` writes `story.breaking`.
  3. The daily publisher snapshot writes `publisher.updated` for profiles that changed.
  4. A changed stock outlook label writes `stock.outlook_changed`.
- **Data.** Kind, subject id, build id, time, and a small payload (story facts and title; the
  ids of a merge or a split).
- **In the architecture.** This table is the only source the webhook fan-out reads (flow 54).
- **Code.** `examples/stories/story_history.py:382`, `examples/api/webhook_delivery.py:287`,
  `examples/api/webhook_delivery.py:70`, `examples/storage/store.py:8293`,
  `examples/storage/store.py:2331`, `examples/notifications/story_events.py:192`,
  `examples/publishers/publisher_graph.py:223`, `examples/markets/stock_intelligence.py:885`.
- **Flow test.** `tests/api/test_platform_webhooks.py` (`story.updated`).

#### 53. Catalogue & state → B2B data plane (RDS) ("each build; rest on demand")

- **Purpose.** Keep a durable copy of the platform's record after local retention deletes it.
- **From / to.** The catalogue's story and control tables to a second PostgreSQL store.
- **Components.** `examples/storage/b2b_rds.py`, `rds_mirror.py`;
  `examples/ops/b2b_rds_sync.py`; `deploy/ops/mirrors.sh`.
- **Steps.**
  1. With `RWE_B2B_RDS=1` (production's host default), `record_build` calls
     `b2b_rds.record_story_build` straight after the history write.
  2. That copies the rows of this build only: `story_builds`, `stories`, `story_snapshots`,
     `story_membership` and `story_relations`.
  3. Every other scope (keys and tenants, the meter, publishers, article identity, sources,
     stocks) moves only when an operator runs `b2b_rds_sync.py run`, or `mirrors.sh backfill`.
     The module says the periodic replay is not wired to the poller.
  4. The writer fails open. A mirror fault never fails the build.
  5. Both paths blank the redacted columns (a receiver's signing secret, push subscription
     keys) unless `RWE_RDS_MIRROR_SECRETS` is set. The operator's run also filters the
     article-keyed tables against the catalogue's hidden rows (`reader_private` or
     `provisional`).
- **Data.** Whole rows of the mirrored tables.
- **In the architecture.** The target defaults to the same database the fleets use for state
  (`RWE_B2B_RDS_URL`, else `RWE_CRAWL_STATE_URL`).
- **Code.** `examples/stories/story_history.py:403`, `examples/storage/b2b_rds.py:218`,
  `examples/storage/b2b_rds.py:54`, `examples/storage/b2b_rds.py:50`,
  `examples/storage/b2b_rds.py:92`, `examples/storage/b2b_rds.py:119`,
  `examples/ops/b2b_rds_sync.py:242`, `examples/ops/b2b_rds_sync.py:147`,
  `examples/storage/store.py:5768`, `deploy/ops/mirrors.sh:89`,
  `deploy/ops/host-env-defaults.env:108`, `deploy/docker-compose.yml:322`.
- **Flow test.** `tests/storage/test_b2b_rds.py`.

#### 54. Platform events → Platform API /v1 ("events")

- **Purpose.** Turn the event log into deliveries for each tenant's receivers.
- **From / to.** `platform_events` to the webhook ledger the `/v1/webhooks` routes manage.
- **Components.** `webhook_delivery.request_delivery`, `run_once`; tables `webhook_endpoints`
  and `webhook_deliveries`.
- **Steps.**
  1. After each poll cycle the poller calls `webhook_delivery.request_delivery`. It does nothing
     while no receiver exists. Otherwise it starts one thread; a request during a run is
     dropped. `RWE_WEBHOOKS` is 1 in compose.
  2. `run_once` handles retries first, then fans out new events to each active receiver from
     that receiver's cursor. One run makes at most 200 deliveries in 60 seconds.
  3. Each (receiver, event) pair is claimed as a row in the ledger before it is sent.
- **Data.** Event rows; ledger rows with status, attempt count and next attempt time.
- **In the architecture.** Like push, this hangs off the poller, so it runs on the EC2 host.
- **Code.** `examples/ingestion/sources.py:3318`, `examples/api/webhook_delivery.py:781`,
  `examples/api/webhook_delivery.py:617`, `examples/api/webhook_delivery.py:94`,
  `examples/storage/store.py:8347`,
  `examples/storage/store.py:9634`, `examples/storage/store.py:2418`,
  `examples/storage/store.py:2444`, `deploy/docker-compose.yml:1488`.
- **Flow test.** `tests/api/test_platform_webhooks.py` (`/v1/webhooks`).

#### 55. Tenants & keys → Platform API /v1 ("keys")

- **Purpose.** Decide who may call `/v1`, on what plan.
- **From / to.** The operator's key tool to the `platform_tenants` and `platform_keys` tables
  that every `/v1` request is checked against.
- **Components.** `examples/ops/platform_keys.py`; `deploy/ops/platform-enable.sh`;
  `examples/api/platform_api/auth.py`, `plans.py`.
- **Steps.**
  1. An operator creates a tenant and mints a key on a plan. The key is shown once; the
     database keeps only its SHA-256.
  2. The same tool sets branding, lists usage, suspends a tenant, and revokes or rotates a key.
  3. `platform-enable.sh` switches `/v1` on for a host and validates the result.
  4. A plan is data: scopes, licence classes, calls per minute and units per month. A key may
     override each.
- **Data.** Tenant id, name and kind; key id, hash, plan, scopes, expiry, revocation time.
- **In the architecture.** There is no self-service signup. The box says billing for keys and
  SSO are not built.
- **Code.** `examples/ops/platform_keys.py:53`, `examples/ops/platform_keys.py:82`,
  `examples/ops/platform_keys.py:94`, `examples/storage/store.py:7752`,
  `examples/storage/store.py:7878`, `examples/storage/store.py:7911`,
  `examples/storage/store.py:7992`, `examples/storage/store.py:2180`,
  `examples/storage/store.py:2228`, `examples/api/platform_api/plans.py:51`,
  `examples/api/platform_api/plans.py:87`, `deploy/ops/platform-enable.sh`.
- **Flow test.** `tests/api/test_platform_api.py` (`mint`).

### From the platform to its seven products

One line leaves the Platform API box and fans out into seven arrows. Every route below sits on
one router (`APIRouter(prefix="/v1")`) and passes the same checks first: the key, the per-key
rate, the monthly quota, then the scope the route names (flow 71).

#### 56. Platform API /v1 → Data API

- **Purpose.** Serve the catalogue to developers.
- **From / to.** The router to `/v1/articles`, `/v1/stories`, `/v1/publishers`, `/v1/tags`,
  `/v1/entities`, `/v1/countries` and `/v1/outlets/search`.
- **Steps.**
  1. `/v1/articles` runs the same `search.search` the reader's search uses.
  2. `/v1/articles/as-of` returns the articles on record at a past instant, as they stood then,
     over a window of 1 to 365 days before it (28 by default). Where an outside archive was
     imported (flow 30), it answers for the time before the catalogue's own record.
  3. `/v1/stories` filters the same default story view (`story_service.list_stories`).
  4. `/v1/outlets/search` queries the outlet index (the index behind flow 70).
  5. A `source_set` parameter narrows `/v1/articles`, `/v1/stories` and a story's `/related` to
     a tenant's own publisher list.
- **Data.** Articles, stories, publishers, tags, entities, countries, outlets.
- **In the architecture.** Scopes `articles:read`, `stories:read` and `publishers:read`: the
  developer, enterprise and internal plans. The markets plan holds none of them.
- **Code.** `examples/api/platform_api/routes.py:306`, `examples/api/platform_api/routes.py:642`,
  `examples/api/platform_api/routes.py:675`, `examples/api/platform_api/routes.py:939`,
  `examples/api/platform_api/routes.py:1292`, `examples/api/platform_api/routes.py:1238`,
  `examples/api/platform_api/routes.py:904`, `examples/api/platform_api/routes.py:922`,
  `examples/api/platform_api/routes.py:1443`, `examples/api/platform_api/plans.py:57`.
- **Flow test.** `tests/api/test_platform_api.py` (`"/v1/articles"`).

#### 57. Platform API /v1 → Monitoring & history

- **Purpose.** Let a monitoring team follow an event over time.
- **From / to.** The router to the per-story intelligence, relations, comparison, history and
  time-series routes, and the publisher graph.
- **Steps.**
  1. `/v1/stories/{id}/intelligence` computes freshness, momentum and lifecycle for one story.
  2. `/v1/stories/{id}/related` reads the recorded relations between stories.
     `coverage-comparison` compares one member article with the rest of the story's coverage.
     These three need `stories:read`.
  3. `/v1/stories/{id}/history` and `/timeseries`, and `/v1/timeseries`, read the story history
     tables of flow 32. They need the scope `stories:history`.
  4. `/v1/publishers/{id}/graph` reads a publisher's recorded relations. It needs
     `publishers:read`.
- **Data.** Snapshots over time, relation edges, comparison tables, build series.
- **In the architecture.** `stories:history` is in the enterprise and internal plans only. The
  other routes of this box are open to the developer plan.
- **Code.** `examples/api/platform_api/routes.py:1018`,
  `examples/api/platform_api/routes.py:1114`, `examples/api/platform_api/routes.py:1027`,
  `examples/api/platform_api/routes.py:1071`, `examples/api/platform_api/routes.py:1184`,
  `examples/api/platform_api/routes.py:1218`, `examples/api/platform_api/routes.py:1353`,
  `examples/api/platform_api/plans.py:62`.
- **Flow test.** `tests/api/test_platform_api.py` (`/intelligence`, `/related`,
  `coverage-comparison`).

#### 58. Platform API /v1 → Bulk exports

- **Purpose.** Deliver a whole listing as one file.
- **From / to.** `POST /v1/exports` to an export job and its worker.
- **Steps.**
  1. The route validates the kind (`articles`, `stories` or `publishers`) and its filters, and
     checks the scope `exports:create` plus the kind's read scope.
  2. It refuses when no export location is set (`RWE_EXPORT_DIR`, 503) or the tenant already has
     2 jobs queued or running (429).
  3. It stores the job in `platform_exports` and starts or nudges the worker thread.
  4. The worker pages through the listing (500 rows a page, 10,000 rows by default, 50,000 at
     most) and writes gzipped JSON lines with a manifest: rows, bytes, sha256, versions and
     licence classes.
  5. With an `s3://` root the file and its manifest are uploaded to the bucket.
- **Data.** A job record; a `.jsonl.gz` file and a `.manifest.json`.
- **In the architecture.** Rows the plan holds no licence for are left out and counted.
- **Code.** `examples/api/platform_api/routes.py:1523`, `examples/api/platform_api/exports.py:205`,
  `examples/api/platform_api/exports.py:71`, `examples/api/platform_api/exports.py:80`,
  `examples/api/platform_api/exports.py:83`, `examples/api/platform_api/exports.py:550`,
  `examples/api/platform_api/exports.py:350`, `examples/api/platform_api/exports.py:386`,
  `examples/storage/store.py:8167`, `examples/storage/store.py:2304`.
- **Flow test.** `tests/api/test_platform_exports.py` (`/v1/exports`).

#### 59. Platform API /v1 → Webhooks

- **Purpose.** Let a tenant register where events should be sent.
- **From / to.** The `/v1/webhooks` routes to the `webhook_endpoints` table.
- **Steps.**
  1. `POST /v1/webhooks` validates the URL and the event kinds. The URL must resolve to a
     public address.
  2. It stores the receiver with a new signing secret and returns the secret once. A tenant
     may hold at most 10 receivers.
  3. Other routes list, delete, rotate the secret, send a test ping and read the delivery
     ledger.
- **Data.** Receiver URL, event kinds, secret; ledger rows.
- **In the architecture.** Scope `webhooks:manage`. The receivers stored here are what flow 54
  fans out to and flow 66 posts to.
- **Code.** `examples/api/platform_api/routes.py:1614`,
  `examples/api/platform_api/webhooks.py:42`, `examples/api/platform_api/webhooks.py:28`,
  `examples/api/webhook_delivery.py:162`, `examples/api/webhook_delivery.py:191`,
  `examples/api/platform_api/routes.py:1656`, `examples/api/platform_api/routes.py:1667`,
  `examples/api/platform_api/routes.py:1680`, `examples/storage/store.py:9546`.
- **Flow test.** `tests/api/test_platform_webhooks.py` (`/v1/webhooks`).

#### 60. Platform API /v1 → Source sets & branding

- **Purpose.** Let a tenant work on its own list of publishers, under its own name.
- **From / to.** The `/v1/source-sets` routes to `platform_source_sets`; branding through
  `/v1/me`.
- **Steps.**
  1. A tenant creates, lists, reads, replaces and deletes named sets of publishers.
  2. `source_sets.scope` resolves a set against the caller's tenant. An unknown id, or another
     tenant's, answers 404.
  3. Stories, articles and exports accept `source_set` and return only what those outlets
     covered.
  4. Branding (name, logo, accent) is set by the operator and read back in `/v1/me`.
- **Data.** Set id, name, publisher ids; branding fields.
- **In the architecture.** Scope `sources:manage`. The same scoping rule serves white-label
  shells (flow 72).
- **Code.** `examples/api/platform_api/routes.py:1706`,
  `examples/api/platform_api/source_sets.py:81`, `examples/api/platform_api/source_sets.py:147`,
  `examples/storage/store.py:2210`, `examples/api/platform_api/routes.py:615`,
  `examples/ops/platform_keys.py:61`.
- **Flow test.** `tests/api/test_platform_source_sets.py`.

#### 61. Platform API /v1 → Stock outlook

- **Purpose.** Give a markets desk a 1D / 1W / 1M outlook for a stock, with its evidence.
- **From / to.** The `/v1/stocks` routes to the stock modules.
- **Steps.**
  1. `/v1/stocks` searches instruments; `/v1/stocks/snapshots` returns stored readings.
  2. `/v1/stocks/{symbol}` evaluates the outlook (`stock_intelligence.evaluate`) from stored
     market bars and the news about the company, and attaches catalysts and evidence.
  3. A change of label writes the event `stock.outlook_changed` (flow 52).
  4. Company news comes from stock discovery, on in production's host defaults. A quote is
     fetched from a provider only on `refresh=1`.
- **Data.** Instrument, outlook per horizon, factors, evidence articles and stories, a `demo`
  flag.
- **In the architecture.** Scope `stocks:read`: the markets, enterprise and internal plans. The
  web's Markets page reads these routes with a platform key of its own (flow 43).
- **Diagram and code.** The box says "demo in prod." The price provider is `RWE_MARKET_PROVIDER`,
  empty in compose and absent from the host defaults, so no tracked setting shows which
  provider production uses. The repository's one statement on it is a comment in the diagram's
  test: production's `deploy/.env`, read on 2026-12-14, named the demo provider
  (`tests/deploy/test_architecture_diagram.py:441`). I could not check that myself.
- **Code.** `examples/api/platform_api/routes.py:1749`,
  `examples/api/platform_api/routes.py:1759`, `examples/api/platform_api/routes.py:1793`,
  `examples/api/platform_api/routes.py:1814`, `examples/api/platform_api/stocks.py:31`,
  `examples/markets/stock_intelligence.py:885`, `examples/api/platform_api/plans.py:76`,
  `deploy/ops/host-env-defaults.env:106`, `deploy/docker-compose.yml:1504`.
- **Flow test.** `tests/api/test_platform_api.py` (`"/v1/stocks"`).

#### 62. Platform API /v1 → Docs, usage & account

- **Purpose.** Let a customer read the API's description, its own limits and its own meter.
- **From / to.** The router to `/v1/docs`, `/v1/openapi.json`, `/v1/me`, `/v1/usage` and
  `/v1/usage/requests`.
- **Steps.**
  1. `/v1/docs` serves Swagger UI over `/v1/openapi.json`. Neither needs a key.
  2. `/v1/me` returns the tenant, the plan, scopes, licence classes, limits, the month so far
     and the branding. Any valid key may call it.
  3. `/v1/usage` returns the tenant's meter; `/v1/usage/requests` its request log. Both need
     `usage:read`.
- **Data.** OpenAPI JSON; account and usage figures.
- **In the architecture.** The meter these routes read is written by every `/v1` request.
- **Code.** `examples/api/platform_api/routes.py:610`, `examples/api/platform_api/routes.py:606`,
  `examples/api/platform_api/routes.py:615`, `examples/api/platform_api/routes.py:1499`,
  `examples/api/platform_api/routes.py:1478`, `examples/storage/store.py:8103`.
- **Flow test.** `tests/api/test_platform_api.py` (`/v1/usage`, `/v1/docs`).

### From the products to the customers

Seven arrows run from the product boxes to B2B customers, and an eighth from the Search facade.
Flows 56 to 62 described the request. These describe what goes back.

#### 63. Data API → B2B customers ("JSON")

- **Purpose.** Answer a catalogue request.
- **From / to.** The Data API routes to the caller.
- **Steps.**
  1. Every answer is `{"data", "meta"}`. `meta` carries the request id, the answer's time and
     the versions of the scorer, the build, the build configuration, the registry and the
     publisher id scheme.
  2. `shape.article` drops a row that is `reader_private` or `provisional`. For a licence class
     the plan does not hold, it blanks the withheld fields and lists them.
  3. The route adds `X-RateLimit-Limit`, `X-Usage-Month` and `X-Usage-Limit`.
  4. After the answer, the request is counted for the Live System Map (flow 76). When it
     carried a valid key, it is also written to the meter.
- **Data.** JSON. The meter charges one unit for an answer in the 200s and none for a refusal.
- **In the architecture.** The versions in `meta` let a customer tie an answer to a build.
- **Code.** `examples/api/platform_api/shape.py:64`, `examples/api/platform_api/shape.py:57`,
  `examples/api/platform_api/shape.py:99`, `examples/api/platform_api/routes.py:254`,
  `examples/api/platform_api/routes.py:274`, `examples/api/platform_api/routes.py:293`,
  `examples/api/platform_api/routes.py:301`, `examples/api/platform_api/metering.py:199`.
- **Flow test.** `tests/api/test_platform_api.py` (`"/v1/articles"`).

#### 64. Monitoring & history → B2B customers ("JSON")

- **Purpose.** Answer a history or relations request.
- **From / to.** The monitoring routes to the caller.
- **Steps.** The same envelope and metering as flow 63. A history answer also drops hidden
  members, withholds the link of a member outside the plan's licence classes, and leaves out
  third-party ratings unless the deployment publishes them (`RWE_PLATFORM_PUBLISH_RATINGS`, 0
  in compose).
- **Data.** JSON: snapshots, series, relation edges.
- **In the architecture.** This is the reader of flow 32's history tables.
- **Code.** `examples/api/platform_api/routes.py:1077`,
  `examples/api/platform_api/routes.py:1080`, `examples/api/platform_api/routes.py:1094`,
  `deploy/docker-compose.yml:1449`.
- **Flow test.** `tests/api/test_platform_api.py` (`/intelligence`, `/related`).

#### 65. Bulk exports → B2B customers ("files")

- **Purpose.** Hand over the finished file.
- **From / to.** `GET /v1/exports/{job_id}/download` to the caller.
- **Steps.**
  1. The job's `download` is a URL signed with an HMAC over the job id and its expiry. No key
     travels in it. It lives 24 hours by default.
  2. The route answers 403 on a bad signature and 410 once the link or the file has expired.
  3. It sends `X-Export-Sha256` and `X-Export-Rows`, so the customer can verify the file.
  4. For a bucket root the file is streamed through the engine by default, or the answer is a
     307 to a pre-signed link valid for five minutes.
  5. When the transfer ends, the lineage records whether the whole file went out.
- **Data.** A gzip file of JSON lines. The meter was charged one unit per row when the job
  finished writing the file.
- **In the architecture.** The only product that ships a file, not an API answer.
- **Code.** `examples/api/platform_api/routes.py:1564`,
  `examples/api/platform_api/exports.py:119`, `examples/api/platform_api/exports.py:123`,
  `examples/api/platform_api/exports.py:84`, `examples/api/platform_api/exports.py:131`,
  `examples/api/platform_api/exports.py:427`.
- **Flow test.** `tests/api/test_platform_exports.py` (`/download`).

#### 66. Webhooks → B2B customers ("POST")

- **Purpose.** Push an event to a tenant's receiver.
- **From / to.** `webhook_delivery.deliver` to the receiver's URL.
- **Steps.**
  1. `build_body` writes the event as recorded, plus the delivery id, the attempt and the send
     time.
  2. The request carries `X-HiddenView-Signature: t=<unix>,v1=<hmac-sha256>` over
     `"<t>.<body>"`, keyed by the receiver's secret.
  3. The connection is pinned to the address that was checked as public.
  4. A retryable failure is scheduled again on a ladder of 60 s, 10 min, 1 h, 4 h and 12 h: at
     most 6 attempts, within 24 hours.
  5. Each outcome is written to the ledger. A 410 answer, or 25 failures in a row, disables
     the receiver.
  6. A delivered event is metered: one unit on the key that registered the receiver.
- **Data.** A JSON event: id, type, time, data, build id.
- **In the architecture.** The only flow in which Hidden View calls a customer.
- **Code.** `examples/api/webhook_delivery.py:573`, `examples/api/webhook_delivery.py:558`,
  `examples/api/webhook_delivery.py:210`, `examples/api/webhook_delivery.py:73`,
  `examples/api/webhook_delivery.py:516`, `examples/api/webhook_delivery.py:82`,
  `examples/api/webhook_delivery.py:83`, `examples/api/webhook_delivery.py:85`,
  `examples/api/webhook_delivery.py:88`, `examples/storage/store.py:9651`.
- **Flow test.** `tests/api/test_platform_webhooks.py` (signature).

#### 67. Source sets & branding → B2B customers (no label)

- **Purpose.** Return a tenant's sets and its branding.
- **From / to.** The source-set routes and `/v1/me` to the caller.
- **Steps.** The set routes answer with the set and any publisher names that did not resolve.
  `/v1/me` answers with the branding the operator stored. Same envelope and meter as flow 63.
- **Data.** JSON: set id, name, publishers; name, logo, accent.
- **In the architecture.** A white-label tier reads its look from here.
- **Code.** `examples/api/platform_api/source_sets.py:109`,
  `examples/api/platform_api/source_sets.py:38`, `examples/api/platform_api/routes.py:630`.
- **Flow test.** `tests/api/test_platform_source_sets.py` (`/v1/me`, brand).

#### 68. Stock outlook → B2B customers ("JSON")

- **Purpose.** Return an outlook.
- **From / to.** The stock routes to the caller.
- **Steps.** `outlook_view` shapes the reading per horizon. `outlook_gate.withheld` can withhold
  a reading. The evidence articles are shaped by the key's own licence classes. The `demo` flag
  is read off the data itself.
- **Data.** JSON: instrument, outlooks, factors, evidence.
- **In the architecture.** The stock scope buys the outlook, never a wider slice of the
  catalogue.
- **Code.** `examples/api/platform_api/stocks.py:31`, `examples/api/platform_api/stocks.py:65`,
  `examples/api/platform_api/routes.py:1836`, `examples/api/platform_api/stocks.py:202`.
- **Flow test.** `tests/api/test_platform_api.py` (`"/v1/stocks"`).

#### 69. Docs, usage & account → B2B customers ("JSON")

- **Purpose.** Return the docs, the account and the meter.
- **From / to.** The docs and usage routes to the caller.
- **Steps.** `/v1/docs` returns HTML and `/v1/openapi.json` the schema. `/v1/usage` returns the
  month's totals and the day-by-day meter. `/v1/usage/requests` returns the per-request log.
- **Data.** HTML and JSON.
- **In the architecture.** A metered customer reads its own bill here.
- **Code.** `examples/api/platform_api/routes.py:606`, `examples/api/platform_api/routes.py:610`,
  `examples/api/platform_api/routes.py:1506`, `examples/api/platform_api/routes.py:1490`.
- **Flow test.** `tests/api/test_platform_api.py` (`/v1/usage`, `/v1/me`).

#### 70. Search facade → B2B customers ("search results")

- **Purpose.** Answer an outlet search in the shape SerpAPI clients expect.
- **From / to.** `/api/search.json` on the engine to its caller.
- **Components.** `examples/publishers/outlet_search.py` (a SQLite outlet index);
  `examples/publishers/source_web.py` (the `ih` search preset).
- **Steps.**
  1. The route accepts a key from `RWE_SEARCH_API_KEYS`, or the internal secret.
  2. It plans the query and reads the outlet index, internal results first.
  3. When the index returns fewer than asked, it tops up from SerpAPI under a daily budget and
     marks each row with where it came from (`ih_source`).
  4. It answers `organic_results[]` of `{link, title}` inside a SerpAPI-style envelope.
- **Data.** A query in; ranked outlets out.
- **In the architecture.** Production's own source discovery is a caller: `RWE_WEB_SEARCH_PROVIDER`
  is `ih` in the host defaults, and the preset calls `http://api:8000/api/search.json` on the
  internal network. That feeds flow 5.
- **Diagram and code.** The arrow ends at B2B customers, and the customers box lists "partners
  on the search facade". I found no public route to it. Caddy and the EKS ingress send `/api/*`
  to the web tier (except `/v1`, `/api/websub` and the canary hook), and the web app has no
  `search.json` handler. As the code stands, only a caller on the internal network reaches it.
- **Code.** `examples/api/api_fastapi.py:3876`, `examples/api/api_fastapi.py:3821`,
  `examples/api/api_fastapi.py:3836`, `examples/publishers/outlet_search.py:372`,
  `examples/publishers/outlet_search.py:390`, `examples/publishers/source_web.py:219`,
  `examples/publishers/source_web.py:230`, `deploy/ops/host-env-defaults.env:104`,
  `deploy/docker-compose.yml:423`, `deploy/Caddyfile:60`, `deploy/k8s/base/ingress.yaml:42`.
- **Flow test.** `tests/publishers/test_outlet_search.py`.

### Requests, tenants and the policy gate

#### 71. B2B customers → keyed surfaces ("requests: a key on each (Bearer hv_live_…)")

- **Purpose.** Authenticate and meter every `/v1` request.
- **From / to.** The customer to Caddy's `/v1/*` rule on the EC2 host, then to the engine. The
  EKS load balancer also has a `/v1` rule. It answers 404 unless a Terraform switch forwards it,
  to the host's Caddy (`ec2_platform_forward`) or to the platform pods (`platform_on_eks`). Both
  default to false, and the tracked `terraform/eks/prod.tfvars` sets neither.
- **Steps.**
  1. The key arrives as `Authorization: Bearer hv_live_…`, or as `X-API-Key`. A key in the query
     string is not accepted.
  2. `authenticate` resolves it by hash. It refuses an unknown, revoked or expired key with 401,
     and a tenant that is not active with 403.
  3. A failed attempt is charged to the caller's IP, so key guessing is throttled.
  4. `check_rate` applies the key's calls per minute, in memory or in the shared database
     (`RWE_PLATFORM_RATE_STORE`). `check_quota` applies the calendar-month quota.
  5. `require_scope` checks the scope the route names.
  6. A request that carried a valid key is recorded on the meter, whatever it answered.
- **Data.** The key; then one usage row per request with endpoint, status and latency.
- **In the architecture.** The single gate in front of flows 56 to 69.
- **Code.** `deploy/Caddyfile:35`, `deploy/k8s/base/ingress.yaml:9`,
  `deploy/k8s/base/ingress.yaml:66`, `terraform/eks/variables.tf:107`,
  `terraform/eks/variables.tf:113`, `terraform/eks/prod.tfvars:27`,
  `examples/api/platform_api/auth.py:44`,
  `examples/api/platform_api/auth.py:72`, `examples/api/platform_api/auth.py:99`,
  `examples/api/platform_api/routes.py:308`, `examples/api/platform_api/metering.py:99`,
  `examples/api/platform_api/metering.py:114`, `examples/api/platform_api/metering.py:199`,
  `examples/api/platform_api/metering.py:55`.
- **Flow test.** `tests/api/test_platform_api.py` (`Bearer`).

#### 72. Tenants & keys → White-label shells

- **Purpose.** Serve the reader product under a tenant's brand, on the tenant's sources.
- **From / to.** The tenant records to the web shell a tenant's host shows.
- **Components.** `examples/api/white_label.py`; `web/lib/tenant.ts`; `platform_keys.py tenant
  host` and `tenant reader`.
- **Steps.**
  1. An operator maps a host to a tenant and turns that tenant's reader shell on.
  2. The web tier resolves the request's host through `/api/internal/tenant/resolve` and caches
     the answer per host for a minute.
  3. It names the tenant to the engine in `X-IH-Tenant`, honoured only with the trusted
     `X-IH-Auth` secret.
  4. A reader belongs to the tenant they signed up through (`google@<tenant>`). Every `/api/me`
     route refuses a reader presented under another tenant.
  5. `/api/stories` lists only the events the tenant's source set covered.
- **Data.** Host to tenant; the shell's name, logo and accent; the scoped story list.
- **In the architecture.** It reuses the B2C front door with a tenant label, so it adds no
  pipeline.
- **Code.** `examples/api/white_label.py:36`, `examples/api/white_label.py:54`,
  `examples/api/white_label.py:70`, `examples/api/white_label.py:103`,
  `examples/api/api_fastapi.py:7181`, `examples/api/api_fastapi.py:4684`,
  `examples/api/api_fastapi.py:3737`, `web/lib/tenant.ts:54`, `examples/ops/platform_keys.py:70`,
  `examples/ops/platform_keys.py:74`, `examples/storage/store.py:3814`.
- **Flow test.** `tests/api/test_white_label_readers.py`.

#### 73. Policy gate & consent → Consumer plans ("gates", OPT)

- **Purpose.** Offer readers a paid plan only where the privacy policy permits it and the reader
  has accepted it.
- **From / to.** `reader_policy` to `/api/plans` and `/api/me/billing/checkout`.
- **Steps.**
  1. The version in effect is `RWE_POLICY_VERSION` (2026-12-14 in the host defaults), else the
     module's `CURRENT_VERSION`.
  2. `commerce_permitted` is true when that version is on or after `COMMERCE_REVISION`
     (2026-12-01).
  3. Billing is enabled only when three things hold: `RWE_CONSUMER_BILLING` is on, commerce is
     permitted, and a payment processor is configured.
  4. Checkout also requires that this reader accepted the version in effect
     (`POST /api/me/policy/accept`).
- **Data.** The policy version; a row in `policy_acceptances`; the plans offered.
- **In the architecture.** Not part of ingestion. It decides what may be sold on top of it.
- **Diagram and code.** The badge is OPT. Compose leaves the processor and its keys empty
  (`RWE_BILLING_PROVIDER`, `RWE_STRIPE_SECRET_KEY`), so with those defaults no plan is offered.
- **Code.** `examples/api/reader_policy.py:47`, `examples/api/reader_policy.py:54`,
  `examples/api/reader_policy.py:59`, `examples/api/reader_policy.py:29`,
  `examples/api/reader_policy.py:31`, `examples/api/consumer_billing.py:55`,
  `examples/api/consumer_billing.py:58`, `examples/api/consumer_billing.py:182`,
  `examples/api/consumer_billing.py:165`, `examples/storage/store.py:4144`,
  `deploy/ops/host-env-defaults.env:84`.
- **Flow test.** `tests/api/test_consumer_billing.py`.

#### 74. Policy gate & consent → Sponsored units ("gates")

- **Purpose.** Show a labelled sponsored unit only where the policy permits and the reader
  consented.
- **From / to.** `reader_policy` to `/api/sponsorships` and `/api/affiliate-links`.
- **Steps.**
  1. `sponsorship.enabled` needs `RWE_ADS` (1 in compose) and `commerce_permitted`.
  2. A unit is served only to a signed-in reader who accepted the policy version in effect and
     is not on an ad-free plan. A white-label tenant must also allow units.
  3. Units are chosen by the topics and country of the stories on the page. The request
     carries no reader signal.
  4. Impressions and clicks are counted per day, with no reader stored.
- **Data.** A placement and its topics in; labelled units or disclosed links out.
- **In the architecture.** Operators create the units under `/api/ops/sponsorships`. With none
  stored, nothing is shown.
- **Code.** `examples/api/sponsorship.py:52`, `examples/api/sponsorship.py:53`,
  `examples/api/sponsorship.py:65`, `examples/api/sponsorship.py:71`,
  `examples/api/sponsorship.py:78`, `examples/api/sponsorship.py:186`,
  `examples/api/sponsorship.py:225`, `examples/api/sponsorship.py:171`,
  `examples/api/sponsorship.py:190`, `examples/api/reader_policy.py:87`,
  `examples/api/reader_policy.py:92`.
- **Flow test.** `tests/api/test_sponsorship.py`.

## E. The traceability band: recording what the other bands did (flows 75 to 87)

This band moves no article. It records what the other four did and lets staff read it back. It
has three recorders (Stage events, Answers & activity, Errors by component), one transport (the
lineage queue and its workers), one store (the lineage tables in the catalogue, with their
history in S3) and two readers (the Live System Map and the hourly lineage check).

One setting decides the path every record takes, `RWE_LINEAGE_QUEUE`:

| Where | What the repository sets | Source |
|---|---|---|
| Compose (the EC2 host) | Empty: the engine writes the lineage tables itself | `deploy/docker-compose.yml:268` |
| The host at deploy time | The SQS queue `ih-lineage-<env>`, written into `deploy/.env` only when that file names no queue and the host's role can see the queue | `deploy/ops/_compose.sh:259`, `deploy/ops/update.sh:53` |
| ECS fleets and the lineage workers | The queue Terraform made, or `db://` when `lineage_queue` is not `sqs` | `terraform/crawl/lineage.tf:38`, `terraform/crawl/lineage.tf:837` |
| EKS pods | The same queue, given by the lifecycle | `deploy/ops/lifecycle/eks.py:692`, `terraform/eks/lineage.tf:35` |

Terraform's defaults make the queue (`lineage_pipeline_enabled`, true; `lineage_queue`, `sqs`),
and production's variable file, `terraform/crawl/prod.tfvars`, overrides neither. So the
diagram's "SQS (default)" is the default of the crawl root as production applies it. The same
file names the host's role, which is what lets the host see the queue at deploy time. Whether
production's `deploy/.env` carries the queue is still a fact of the host, not of the
repository.

### The two recorders

#### 75. Processing → Stage events ("each stage's event")

- **Purpose.** Leave one event per article at each stage, so any article's path can be read back.
- **From / to.** The ingest choke point, and every later step that decides something about an
  article, to the `article_trace` buffer of the same process.
- **Components.** `examples/core/article_trace.py`; its callers in
  `examples/ingestion/rss_ingest.py`, `examples/storage/store.py`,
  `examples/core/corrections.py` and `examples/markets/stock_intelligence.py`.
- **Steps.**
  1. `ingest_entries` takes one correlation id per call: the run's id, or a new one.
  2. An entry refused at normalisation records `acquisition` as `ok` and `normalise` as
     `rejected`, with the reason.
  3. An entry that passes records `acquisition`, `normalise`, `source_by_domain` (`failed` when no
     outlet matched) and `score`.
  4. When the row is written, it records `catalogue` as `ok` for a new article, or `duplicate`.
     With `RWE_TRACE_FOLD_REDELIVERIES` on, the events of step 3 are held until this verdict,
     and an article the catalogue already had keeps its `catalogue` event alone.
  5. Later steps record beside their own writes: `body`, `translate`, `entities`, `story_builder`
     (joined, left), `b2c` (published in a story, read, shown as a pick), `b2b` (a platform event,
     a webhook delivery, an export, evidence in an outlook) and `correction`.
  6. `emit` appends the row to a buffer in memory. One background thread per process writes the
     buffer out every 500 ms; a poll that has finished calls `send_now` so its events do not wait.
  7. Past 200,000 buffered events, rows spill to a spool on disk and replay later. A pipeline
     thread waits up to 2 seconds for room before an event is counted as dropped
     (`article_trace_dropped_total`). A thread serving a request never waits.
- **Data.** Time, article id (`ar_` plus the first 20 hex characters of the URL's SHA-1), URL,
  stage, outcome (`ok`, `failed`, `rejected`, `duplicate`, `skipped`), reason, duration, source
  type, provider, source key, correlation id, the provider's own id, the row it is about, story
  id, destination and a small detail.
- **In the architecture.** The diagram draws this arrow from the processing group. The code
  calls the same recorder from the story builder, the consumer features and the B2B products
  too, which is what the box means by "acquisition to B2B delivery". There are twelve stages.
  Recording is on unless `RWE_ARTICLE_TRACE` is `0`.
- **Code and its own note.** The recorder's docstring says the deploy configurations turn
  folding on. No tracked configuration sets it: compose passes it through empty, and it is not
  in `deploy/ops/host-env-defaults.env` or in Terraform. Whether production folds re-deliveries
  is a fact of the host.
- **Code.** `examples/core/article_trace.py:52`, `examples/core/article_trace.py:56`,
  `examples/core/article_trace.py:69`, `examples/ingestion/rss_ingest.py:1076`,
  `deploy/docker-compose.yml:296`,
  `examples/core/article_trace.py:72`, `examples/core/article_trace.py:418`,
  `examples/core/article_trace.py:415`, `examples/core/article_trace.py:342`,
  `examples/core/article_trace.py:356`, `examples/core/article_trace.py:245`,
  `examples/core/article_trace.py:307`, `examples/ingestion/rss_ingest.py:1064`,
  `examples/ingestion/rss_ingest.py:1094`, `examples/ingestion/rss_ingest.py:1208`,
  `examples/ingestion/rss_ingest.py:1297`, `examples/ingestion/rss_ingest.py:1339`,
  `examples/storage/store.py:8370`, `examples/storage/store.py:6441`,
  `examples/storage/store.py:14689`, `examples/storage/store.py:9785`,
  `examples/storage/store.py:6185`, `examples/storage/store.py:6190`,
  `examples/storage/store.py:8332`, `examples/storage/store.py:9696`,
  `examples/core/corrections.py:109`, `examples/markets/stock_intelligence.py:834`.
- **Flow test.** `tests/core/test_article_trace.py`
  (`test_every_entry_leaves_its_path_and_one_article_keeps_one_id`).

#### 76. Front doors → Answers & activity ("every B2C and /v1 answer")

- **Purpose.** Count every answer the engine gives, and name the stories and articles in it.
- **From / to.** The consumer routes and the `/v1` routes to the `feature_activity` queue of the
  same process.
- **Components.** `_ActivityRoute` in `examples/api/api_fastapi.py`; `MeteredRoute` in
  `examples/api/platform_api/routes.py`; `examples/core/feature_activity.py`.
- **Steps.**
  1. Every consumer route that belongs to a feature box is wrapped by `_ActivityRoute`. Every
     `/v1` route is wrapped by `MeteredRoute`.
  2. After the handler returns, the wrapper calls `record_async` with the box, the route, the
     status, the latency, the request id, the path parameters and the rendered body. A `/v1`
     call adds the tenant and the key.
  3. `record` counts the request in its minute and queues the body. It never blocks the server's
     event loop.
  4. When the queue's byte budget is full, the answer is held and the response waits until the
     flusher has kept it, up to a bound. An answer no store could keep is counted
     (`feature_activity_lost_total`) and logged as an error of this box.
  5. Off the request path, the flusher counts the records in each body, lists the stories and
     articles it named, and records what the path asked for by id.
  6. Other callers feed the same recorder: each story build and corpus refresh records what a
     feature took in; push and email delivery record what they sent; an export download records
     its outcome.
- **Data.** Per minute, box, route, tenant and key: requests, outcomes and latency. Per answer:
  the story and article ids it listed or was asked for. Per build: what each feature took in.
  Webhook attempts are written by the store itself, in the delivery's own transaction.
- **In the architecture.** This is the second recorder. It is on unless `RWE_FEATURE_ACTIVITY`
  is `0`, and the API installs it at start.
- **Code.** `examples/api/api_fastapi.py:837`, `examples/api/api_fastapi.py:867`,
  `examples/api/api_fastapi.py:874`, `examples/api/api_fastapi.py:397`,
  `examples/api/platform_api/routes.py:254`, `examples/api/platform_api/routes.py:293`,
  `examples/core/feature_activity.py:124`, `examples/core/feature_activity.py:484`,
  `examples/core/feature_activity.py:552`, `examples/core/feature_activity.py:283`,
  `examples/core/feature_activity.py:372`, `examples/core/feature_activity.py:424`,
  `examples/core/feature_activity.py:1495`, `examples/core/feature_activity.py:1501`,
  `examples/core/feature_activity.py:699`, `examples/core/feature_activity.py:753`,
  `examples/storage/store.py:9668`.
- **Flow tests.** `tests/core/test_feature_activity.py`
  (`test_each_answer_counts_its_own_stories_articles_and_other_records`);
  `tests/core/test_article_serving.py`
  (`test_each_feature_route_names_the_stories_and_articles_its_answer_listed`).

### From the recorders to the lineage tables

#### 77. Answers & activity → the lineage bus

- **Purpose.** Hand what the answer recorder holds to whatever writes the lineage.
- **From / to.** The `feature_activity` flusher to the sender (`lineage_bus.Emitter`), or
  straight to the store.
- **Components.** `feature_activity.flush`, `_flush_here`, `_flush_to_queue`;
  `lineage_bus.emitter`.
- **Steps.**
  1. The flusher runs on a timer in the background.
  2. It asks `lineage_bus.configured()`, which is true when `RWE_LINEAGE_QUEUE` is set.
  3. With no queue, `_flush_here` counts the answers and writes the rows itself (flow 80).
  4. With a queue, `_flush_to_queue` first sends anything left in the spool. Then it packs the
     request counts, the serving cells already folded and the queued answers, grouped by the
     digest of their bodies, into one batch and submits it (flow 79).
  5. Every 30 seconds the process also writes its own status as a producer to `lineage_status`.
- **Data.** One payload: `counts`, `cells`, `answers`, `lat` (the batch's latency record), with
  the answer bodies beside it. The producer is named `<service>-<host>-<pid>`.
- **In the architecture.** This is the left feeder of the band's vertical bus.
- **Code.** `examples/core/feature_activity.py:1091`, `examples/core/feature_activity.py:1118`,
  `examples/core/feature_activity.py:1237`, `examples/core/feature_activity.py:1361`,
  `examples/core/feature_activity.py:1372`, `examples/core/lineage_bus.py:63`,
  `examples/core/lineage_bus.py:87`.
- **Flow test.** `tests/core/test_lineage_pipeline.py`
  (`test_workers_write_exactly_what_the_engine_writes_itself`).

#### 78. Stage events → the lineage bus

- **Purpose.** Hand the buffered stage events to whatever writes the lineage.
- **From / to.** The `article_trace` writer thread to the sender, or straight to the store.
- **Components.** `article_trace._Writer`; `lineage_bus.emitter`.
- **Steps.**
  1. On each flush the writer takes the buffered rows and computes their latency record.
  2. With a queue set, it publishes `{"events": rows, "lat": …}` with kind `events`.
  3. With no queue, it calls `store.article_events_insert` and adds the latency sample.
  4. A write that fails keeps the rows for the next flush. A full buffer spills to the spool.
- **Data.** The event rows of flow 75, and one latency record per batch.
- **In the architecture.** This is the right feeder of the same bus. The fleets and the pods use
  the same call, so events from every process meet here.
- **Code.** `examples/core/article_trace.py:155`, `examples/core/article_trace.py:200`,
  `examples/core/article_trace.py:270`, `examples/storage/store.py:8388`.
- **Flow test.** `tests/core/test_lineage_pipeline.py`
  (`test_pipeline_events_travel_in_batches_and_are_written_once`).

#### 79. The lineage bus → Lineage queue

- **Purpose.** Carry the batches off the serving and ingest processes, without losing one.
- **From / to.** The sender in each engine process to the SQS queue `ih-lineage-<env>`, with
  bodies in the bucket `ih-lineage-<env>-<account>`.
- **Components.** `examples/core/lineage_bus.py` (`Emitter`, `SqsBus`, `DbBus`, `S3Parked`);
  `examples/core/lineage_spool.py`; `aws_sqs_queue.lineage` and `aws_s3_bucket.lineage` in
  `terraform/crawl/lineage.tf`.
- **Steps.**
  1. One batch per producer about every second (`RWE_LINEAGE_BATCH_S`, 1), compressed, with a
     unique batch id.
  2. `SqsBus.send` puts a batch of up to 48,000 bytes inline in the message. A larger one is
     stored in S3 under `batches/dt=<day>/` and the message names the key.
  3. New answer bodies of a batch are stored as one S3 object (a bundle), and the batch names
     where each body is.
  4. If SQS refuses, the batch goes to the catalogue's own queue, the `lineage_queue` table.
  5. If that refuses too, the batch is parked in the bucket under `parked/`.
  6. If all three refuse, it is kept in the process's spool on disk, up to 2 GB a spool, and
     sent when any of them takes it again. A full spool refuses, and the caller keeps what it
     holds: nothing is dropped to make room.
  7. Each outcome is counted: published, fallback, parked, spooled, spool full.
- **Data.** SQS message `{"id", "z"}` (inline) or `{"id", "s3"}` (by reference).
- **In the architecture.** The EC2 host, the EKS pods and the ECS fleets all send here. The
  roles are send-only: the pods' role may send to the queue and put objects, and holds no
  receive or delete. The queue keeps a message 4 days and moves it to a dead-letter queue after
  5 receives.
- **Diagram and code.** The box's "or db://" is the compose route: with
  `RWE_LINEAGE_QUEUE=db://` the batches go to the `lineage_queue` table, and the compose
  profile `lineage` runs the workers on the host.
- **Code.** `examples/core/lineage_bus.py:752`, `examples/core/lineage_bus.py:944`,
  `examples/core/lineage_bus.py:415`, `examples/core/lineage_bus.py:93`,
  `examples/core/lineage_bus.py:899`, `examples/core/lineage_bus.py:255`,
  `examples/core/lineage_bus.py:647`, `examples/core/lineage_bus.py:994`,
  `examples/core/lineage_spool.py:60`, `examples/storage/store.py:2947`,
  `terraform/crawl/lineage.tf:125`, `terraform/crawl/lineage.tf:130`,
  `terraform/crawl/lineage.tf:136`, `terraform/crawl/lineage.tf:148`,
  `terraform/crawl/lineage.tf:787`,
  `terraform/eks/lineage.tf:46`, `terraform/crawl/ecs.tf:92`, `terraform/crawl/ingest.tf:166`,
  `terraform/crawl/render.tf:159`, `deploy/docker-compose.yml:1889`.
- **Flow tests.** `tests/core/test_lineage_pipeline.py`
  (`test_sqs_carries_small_batches_inline_and_large_ones_by_reference_to_s3`,
  `test_while_sqs_is_down_batches_go_to_the_catalogue_queue`).

#### 80. The lineage bus → Lineage tables (the direct path)

- **Purpose.** Write the lineage without a queue, when none is set.
- **From / to.** The engine process to the lineage tables in the catalogue.
- **Components.** `feature_activity._flush_here`; `article_trace._Writer._write`; the store.
- **Steps.**
  1. `_flush_here` counts the queued answers and calls `feature_activity_add` for the request
     counts, then writes the serving cells.
  2. The trace writer calls `article_events_insert`.
  3. The error recorder calls `component_errors_insert`.
- **Data.** Rows of `feature_activity`, `article_serving`, `article_events`, `feature_inputs` and
  `component_errors`.
- **In the architecture.** This is the compose default. It is the arrow that bypasses the queue
  and the workers. A test holds the two paths to the same result (flow 82).
- **Code.** `examples/core/feature_activity.py:1118`, `examples/core/article_trace.py:200`,
  `examples/storage/store.py:8584`, `examples/storage/store.py:8388`,
  `examples/core/component_errors.py:179`, `deploy/docker-compose.yml:268`.
- **Flow tests.** `tests/core/test_article_serving.py`
  (`test_returned_items_fold_per_minute_under_the_catalogues_article_id`);
  `tests/core/test_feature_activity.py`
  (`test_requests_count_in_their_minute_and_two_copies_add_into_one_row`).

#### 81. Lineage queue → Lineage workers ("batches")

- **Purpose.** Read the batches off the queue, away from the processes that serve and ingest.
- **From / to.** SQS (and the two fallbacks) to the ECS service `ih-lineage-worker-<env>`.
- **Components.** `examples/core/lineage_worker.py` (`Worker.step`, `read`);
  `aws_ecs_service.lineage_worker`.
- **Steps.**
  1. A worker takes up to 10 batches from SQS, waiting up to 20 seconds when the queue is empty.
  2. It also reads the catalogue's fallback queue, and every 120 seconds lists the parked
     batches in S3.
  3. A batch seen twice in one step (two queues, or a redelivery) is read once.
  4. `read` fetches each distinct answer body once, counts it with the answer recorder's own
     functions, and resolves URLs to catalogue article ids.
  5. A batch that cannot be read is left on the queue to be redelivered. One that can never be
     read is kept dead, and counted.
  6. While the database does not answer, the worker stops taking batches. On SIGTERM it
     finishes the batches in hand.
- **Data.** Batches of answers, events and errors.
- **In the architecture.** The service runs 2 to 8 Fargate tasks on the crawl cluster. It scales
  out on the queue's depth, on the age of its oldest message, on the time from a batch's
  sending to its applying, and on CPU. A compose service with the same command exists for the
  `db://` route.
- **Code.** `examples/core/lineage_worker.py:60`, `examples/core/lineage_worker.py:169`,
  `examples/core/lineage_worker.py:98`, `examples/core/lineage_worker.py:154`,
  `examples/core/lineage_bus.py:610`, `examples/core/lineage_bus.py:744`,
  `terraform/crawl/lineage.tf:832`, `terraform/crawl/lineage.tf:863`,
  `terraform/crawl/lineage.tf:919`, `terraform/crawl/lineage.tf:967`,
  `terraform/crawl/lineage.tf:1001`, `terraform/crawl/lineage.tf:1042`,
  `terraform/crawl/lineage.tf:1084`, `terraform/crawl/lineage.tf:1153`,
  `terraform/crawl/variables.tf:680`, `terraform/crawl/variables.tf:700`.
- **Flow test.** `tests/core/test_lineage_pipeline.py`
  (`test_a_batch_delivered_twice_is_applied_once`).

#### 82. Lineage workers → Lineage tables

- **Purpose.** Write each batch exactly once.
- **From / to.** The workers to the lineage tables in the catalogue (RDS).
- **Components.** `Worker._apply`; `Store.lineage_apply`.
- **Steps.**
  1. In one transaction, `lineage_apply` inserts each batch id into `lineage_batches`. An id
     already there, written by any worker, is a duplicate and is skipped.
  2. For the new ids only, it writes the request counts, the serving cells, the article events,
     the errors and one latency sample per batch.
  3. A failure rolls everything back, the ids included, so the batches stay on the queue.
  4. Only then does the worker acknowledge the messages it applied, or found already applied.
  5. Every 5 seconds a worker writes its own status to `lineage_status`.
- **Data.** Rows of `feature_activity`, `article_serving`, `article_events`,
  `component_errors`, `latency_samples`, `lineage_batches` and `lineage_status`.
- **In the architecture.** The same worker process also runs the per-minute volume record the
  map reads, the reader of the ops events queue, the map's read-only login, the error emails,
  the hourly retention pass (flow 83), the hourly check (flow 86) and the background jobs
  (canary, service levels, quality, anomalies, cost).
- **Code.** `examples/core/lineage_worker.py:120`, `examples/storage/store.py:8915`,
  `examples/storage/store.py:3000`, `examples/storage/store.py:2979`,
  `examples/core/lineage_worker.py:357`, `examples/core/lineage_worker.py:439`.
- **Flow test.** `tests/core/test_lineage_pipeline.py`
  (`test_workers_write_exactly_what_the_engine_writes_itself`).

### Out of the lineage tables: history, the map and the check

#### 83. Lineage tables → Lineage history ("archive")

- **Purpose.** Keep the lineage past the database's retention, where Athena can read it.
- **From / to.** `article_events` and `article_serving` in the catalogue to
  `s3://ih-lineage-<env>-<account>/archive`.
- **Components.** `examples/storage/storage_lifecycle.py` (`observability_pass`,
  `observability_steps`); `examples/storage/lineage_archive.py`;
  `examples/storage/retention_policy.py`; the Glue tables and the Athena workgroup in
  `terraform/crawl/lineage.tf`.
- **Steps.**
  1. Each lineage worker starts a background thread for the retention pass. It runs every
     3,600 seconds under a lease, so one process does it at a time.
  2. The pass takes two cutoffs: 7 days for most stages
     (`RWE_RETENTION_TRACE_EVENTS_DAYS`), 365 days for the B2B stage
     (`RWE_RETENTION_TRACE_B2B_DAYS`).
  3. With `RWE_LINEAGE_ARCHIVE` set, `archive_and_delete` reads the rows past a cutoff, oldest
     first, 50,000 at most a chunk, and groups them by UTC day.
  4. It writes each group as one gzip JSON-lines file,
     `<table>/dt=<day>/<class>-<first row id>.json.gz`, whole or not at all.
  5. It then deletes exactly the rows it wrote. A failed write raises, and that chunk stays in
     the database.
  6. When every row before the cutoff is archived, it notes the horizon in `ops_settings`
     (`archive.<table>.before_ms`). The map reads that note (flow 85).
  7. The same pass copies `component_errors`, `volume_minutes`, `volume_presence` and
     `volume_gauges` to the archive by day. Those are copies: the database keeps its rows.
- **Data.** Gzip JSON lines, one object per table, day, stage class and first row id. A re-run
  writes the same object again, so nothing is doubled.
- **In the architecture.** Terraform sets the workers' archive to the lineage bucket's
  `archive/` prefix. The bucket moves archive objects to Standard-IA after 30 days and expires
  them after 400 by default. Glue tables read the prefix with partition projection on `dt`.
- **Who runs it.** With a lineage queue set, the workers. With none, the engine's own cleanup
  pass runs the same steps, and prunes without archiving unless `RWE_LINEAGE_ARCHIVE` is set
  (it is empty in compose).
- **Code.** `examples/core/lineage_worker.py:458`,
  `examples/storage/storage_lifecycle.py:463`, `examples/storage/storage_lifecycle.py:423`,
  `examples/storage/storage_lifecycle.py:428`, `examples/storage/storage_lifecycle.py:179`,
  `examples/storage/storage_lifecycle.py:79`, `examples/storage/storage_lifecycle.py:169`,
  `examples/storage/storage_lifecycle.py:552`, `examples/storage/lineage_archive.py:71`,
  `examples/storage/lineage_archive.py:32`, `examples/storage/lineage_archive.py:96`,
  `examples/storage/lineage_archive.py:110`, `examples/storage/retention_policy.py:152`,
  `examples/storage/retention_policy.py:153`, `terraform/crawl/lineage.tf:840`,
  `terraform/crawl/lineage.tf:211`, `terraform/crawl/lineage.tf:279`,
  `terraform/crawl/lineage.tf:377`, `terraform/crawl/lineage.tf:489`,
  `terraform/crawl/variables.tf:731`, `deploy/docker-compose.yml:272`.
- **Flow tests.** `tests/storage/test_lineage_archive.py`
  (`test_old_days_are_written_whole_before_they_are_deleted_and_only_once`,
  `test_in_a_bucket_the_layout_is_what_athena_reads`).

#### 84. Lineage tables → Live System Map

- **Purpose.** Show staff what the system did each minute, and let them follow one article,
  story or request through it.
- **From / to.** The catalogue, read only, to the map's server; from the server to a signed-in
  member of staff.
- **Components.** `docs/live-system-map/source/live_server.py`, `volumes.py`, `lineage.py`,
  `operational.py`, `health.py`, `map_auth.py`; `deploy/k8s/base/livemap.yaml`;
  `terraform/eks/livemap.tf`; `examples/storage/livemap_reader.py`.
- **Steps.**
  1. On EKS the map is a Deployment of 2 pods of the engine image. Its command is
     `live_server.py --port 8765 --minutes 180`.
  2. The ingress rule for the map's hostname sends requests to the `livemap` Service. The
     Service's annotations make the load balancer sign each visitor in with Google first.
  3. On every request but `/healthz`, `AlbAuth.check` verifies the token the load balancer
     signed: its signature, its signer, its expiry and a verified email. The email must be on
     `RWE_OPS_VIEWERS` or `RWE_OPS_OPERATORS`. Anything else is refused with 401 or 403.
  4. The server opens the catalogue with its own login, which may only SELECT. The lineage
     workers keep that role in step each time they start. Every PostgreSQL session is also set
     read only.
  5. `volumes.compute` builds one window, at most once per refresh however many pages are
     open. It calls `lineage.compute` (events per stage, outcome and minute), `errors.compute`,
     the activity readers and `health.compute`.
  6. On EKS `RWE_LIVEMAP_SOURCE` is `rollups`: every count comes from the per-minute record the
     workers keep (`volume_minutes`, `volume_gauges`), never from a count of the operational
     tables on a refresh.
  7. `lineage.pipeline` reads `lineage_batches` and `lineage_status`: batches applied per
     minute, the lag from a batch's making to its applying, the queue's depth as the workers
     last saw it, each engine's spool and each worker.
  8. The page asks `/api/volumes` for the window and drills down through `/api/trace/minute`,
     `/api/trace/article`, `/api/trace/story`, `/api/trace/request` and `/api/now/component`.
- **Data.** Per box, a series per minute; one article's events in time and stage order; one
  story's members and serving; one request's metered row and serving rows; the pipeline's own
  state.
- **In the architecture.** This is the reader on top of everything the band stored. The server
  binds to loopback and refuses any other address unless every request is signed in through
  the load balancer.
- **Diagram and code.** Three things the box states rest on switches:
  1. "on EKS at map.hidden-view.com": `livemap_enabled` is true by default and the hostname's
     default is `map.hidden-view.com`. The map's role and pods exist only while the EKS serving
     stack is up.
  2. "read replica": the variable `rds_read_replica_enabled` is false by default, and
     production's variable file sets it true. The EKS lifecycle points the map at the replica
     once it is available, and back at the primary when it is gone. Either way the map signs in
     with the same read-only login.
  3. "or a replay": the committed page, `docs/live-system-map/live-system-map.html`, plays a
     recording back. The live server serves the same page against a running catalogue.
- **Code.** `deploy/k8s/base/livemap.yaml:39`, `deploy/k8s/base/livemap.yaml:96`,
  `deploy/k8s/base/livemap.yaml:109`, `deploy/k8s/base/livemap.yaml:113`,
  `deploy/k8s/base/livemap.yaml:234`, `deploy/k8s/base/ingress.yaml:47`,
  `docs/live-system-map/source/map_auth.py:55`, `docs/live-system-map/source/map_auth.py:91`,
  `docs/live-system-map/source/map_auth.py:136`,
  `docs/live-system-map/source/live_server.py:639`,
  `docs/live-system-map/source/live_server.py:512`,
  `docs/live-system-map/source/live_server.py:520`,
  `docs/live-system-map/source/live_server.py:552`,
  `docs/live-system-map/source/volumes.py:866`, `docs/live-system-map/source/volumes.py:1017`,
  `docs/live-system-map/source/volumes.py:1248`, `docs/live-system-map/source/lineage.py:231`,
  `docs/live-system-map/source/lineage.py:480`, `docs/live-system-map/source/lineage.py:680`,
  `examples/storage/livemap_reader.py:57`, `examples/core/lineage_worker.py:452`,
  `terraform/eks/livemap.tf:21`, `terraform/eks/livemap.tf:28`,
  `terraform/eks/variables.tf:245`, `terraform/eks/variables.tf:260`,
  `terraform/crawl/rds_replica.tf:22`, `terraform/crawl/rds_replica.tf:48`,
  `terraform/crawl/prod.tfvars:73`, `docs/live-system-map/source/live_system_map.py:21`.
- **Flow tests.** `tests/deploy/test_live_system_map_lineage.py`
  (`test_each_minute_counts_each_stage_outcome_once`); `tests/core/test_lineage_pipeline.py`
  (`test_the_map_shows_the_pipelines_lag_queue_engines_workers_and_missing_batches`).

#### 85. Lineage history → Live System Map

- **Purpose.** Answer for a time the database no longer holds.
- **From / to.** The archive in S3, through Athena, to the map's server.
- **Components.** `docs/live-system-map/source/athena_history.py`; the callers in `lineage.py`;
  `aws_athena_workgroup.lineage`; the map's IAM role.
- **Steps.**
  1. The map's deployment names an Athena workgroup and a Glue database. With both set,
     `athena_history.configured()` returns a client; otherwise the map has no history.
  2. `horizon_ms` reads the horizon note of flow 83 to decide whether a window reaches the
     archive.
  3. For a window that begins before the database's days, `lineage.compute` adds the archive's
     counts per stage, outcome and minute to the database's. An event is in one or the other,
     so the counts add.
  4. For one old minute, or one article's older events, the archive's rows are read and merged
     with the database's.
  5. Every query names the days it reads, so it scans those days only. Ids and names are
     checked against their form first, and values travel as execution parameters.
  6. If Athena cannot answer, the result says the history was not read. It is never guessed.
- **Data.** Counts per minute, and event rows with the columns the database keeps.
- **In the architecture.** The map's role may run queries in the lineage workgroup only, read
  the Glue database and get objects from the bucket. The workgroup caps one query at 10 GB
  scanned and the bucket keeps query results 7 days.
- **Code.** `docs/live-system-map/source/athena_history.py:120`,
  `docs/live-system-map/source/athena_history.py:155`,
  `docs/live-system-map/source/athena_history.py:174`,
  `docs/live-system-map/source/athena_history.py:246`,
  `docs/live-system-map/source/athena_history.py:264`,
  `docs/live-system-map/source/lineage.py:267`, `docs/live-system-map/source/lineage.py:659`,
  `docs/live-system-map/source/lineage.py:711`,
  `docs/live-system-map/source/live_server.py:710`, `deploy/k8s/base/livemap.yaml:135`,
  `terraform/eks/livemap.tf:38`, `terraform/crawl/lineage.tf:526`,
  `terraform/crawl/lineage.tf:534`, `terraform/crawl/lineage.tf:225`,
  `terraform/crawl/variables.tf:725`.
- **Flow tests.** `tests/deploy/test_live_system_map_history.py` (both tests the diagram's test
  names for this arrow).

#### 86. The lineage record → Lineage check & alerts

- **Purpose.** Check every hour that the stored lineage is whole, and alarm when the pipeline
  falls behind.
- **From / to.** The lineage tables, read only, to the check. Its result goes to the map's own
  record and, when a check fails, to `component_errors`.
- **Components.** `docs/live-system-map/source/lineage_check.py`;
  `storage_lifecycle.lineage_check_pass`; the Prometheus rules in
  `deploy/observability/prometheus/rules/platform.yml`; the CloudWatch alarms in
  `terraform/crawl/lineage.tf`.
- **Steps.**
  1. After each hourly retention pass the worker runs `lineage_check.check` over the last hour
     (`RWE_LINEAGE_CHECK_HOURS`, 1; 0 turns it off).
  2. It runs twelve checks. Among them: serving cells are unique; an item asked for by id is not
     also counted as returned; every B2B request id is on its usage row; every article returned
     is a catalogue article; every article id is well formed; every lineage batch sent was
     applied; retention has aged out the lineage; the volume record agrees with the rows it
     counted.
  3. Each check answers `ok`, `fail`, `warn` or `skipped`. A table this catalogue never had
     makes its check `skipped`, never `ok`. A check that cannot run counts as failed.
  4. The pass counts the run for this box, stores how many checks had each status as a level
     (`volume_gauges`, box `lineagecheck`), and keeps each failed check once a day as an error.
  5. Prometheus alerts on the engines' own counters: answers not read, records dropped, the
     spool holding or full, the fallback queue in use, batches parked, the queue behind, batches
     dead.
  6. CloudWatch alarms watch the dead-letter queue, the backlog's age, dropped errors, batches
     kept dead, latency, staleness and unread answers.
- **Data.** Per check: its name, status, how many rows it found and up to five examples.
- **In the architecture.** The diagram draws this box on the bus labelled "read only; older
  through Athena". The check reads the catalogue only: nothing in `lineage_check.py` calls
  Athena. The Athena half of that label belongs to the map (flow 85).
- **Diagram and code.** "every alarm to SNS and ops events" matches production's variables. The
  alarms' actions are the operators' topic and the ops events topic. The operators' topic is
  the variable `sns_alarm_topic_arn`: null by default, and set in production's variable file.
- **Code.** `examples/storage/storage_lifecycle.py:442`,
  `examples/storage/storage_lifecycle.py:371`, `examples/storage/storage_lifecycle.py:363`,
  `docs/live-system-map/source/lineage_check.py:51`,
  `docs/live-system-map/source/lineage_check.py:69`,
  `docs/live-system-map/source/lineage_check.py:165`,
  `docs/live-system-map/source/lineage_check.py:190`,
  `deploy/observability/prometheus/rules/platform.yml:175`,
  `deploy/observability/prometheus/rules/platform.yml:230`,
  `deploy/observability/prometheus/rules/platform.yml:261`,
  `deploy/observability/prometheus/rules/platform.yml:277`,
  `deploy/observability/prometheus/rules/platform.yml:308`, `terraform/crawl/lineage.tf:1171`,
  `terraform/crawl/lineage.tf:1189`, `terraform/crawl/lineage.tf:1208`,
  `terraform/crawl/lineage.tf:1227`, `terraform/crawl/lineage.tf:1247`,
  `terraform/crawl/lineage.tf:1287`, `terraform/crawl/lineage.tf:1307`,
  `terraform/crawl/cloudwatch.tf:77`, `terraform/crawl/variables.tf:309`,
  `terraform/crawl/prod.tfvars:45`.
- **Flow test.** `tests/deploy/test_live_system_map_serving.py`
  (`test_the_lineage_check_passes_a_whole_record_and_names_what_breaks`).

#### 87. Errors by component → Live System Map

- **Purpose.** Show every failure under the box it belongs to, and tell the support team.
- **From / to.** Every process's error recorder, and AWS's own reports, to `component_errors`;
  from there to the map.
- **Components.** `examples/core/component_errors.py`, `component_map.py`, `ops_events.py`,
  `k8s_pods.py`; `examples/ops/error_alerts.py`, `pager.py`; `terraform/crawl/ops_events.tf`;
  `docs/live-system-map/source/errors.py`.
- **Steps.**
  1. `examples/_bootstrap.py` installs the recorder in every process. It is on unless
     `RWE_ERROR_CAPTURE` is off.
  2. It records exceptions reported through `error_reporting`, uncaught crashes, and log lines
     at ERROR or above.
  3. The web app, the mobile app and the extension post their errors to `/api/client-errors`.
     That route calls `report_message`, which calls `record_web`.
  4. Each row is attributed to a box by `component_map` and redacted. A user's identifiers are
     not kept. Past 120 rows of one signature in a minute, the rest of that minute is one row
     with a count.
  5. A background thread hands batches over: onto the lineage queue when one is set (the
     workers write them in flow 82), else straight into the catalogue.
  6. The fleets hold no database login, so their errors always travel on the queue. Their task
     roles get a send-only policy for it.
  7. AWS reports what no process can: CloudWatch alarms and RDS events go to the ops events
     topic, EventBridge sends the crawl cluster's stopped tasks, and Alertmanager and the
     host's `alert` function publish to the same topic. The workers' `Poller` reads the queue
     behind the topic and keeps each failure once.
  8. The map's own pods read the cluster's pod statuses every 60 seconds and record pods that
     crash, are killed for memory or cannot start.
  9. `error_alerts` also copies each stage's recorded failures into the table, emails the
     support team (the first time an error appears, then at most one summary every 15 minutes
     for a component), and pages a critical error when a pager key is set.
  10. The map counts the table per component and minute (`errors.compute`) and serves one
      component's errors and one error's detail.
- **Data.** Per error: time, kind, component, type, message, signature, traceback, context and
  how many occurrences the row stands for.
- **In the architecture.** This is the third recorder. It shares the transport of the other
  two and gets its own arrow into the map because its table is read directly.
- **Code.** `examples/_bootstrap.py:47`, `examples/core/component_errors.py:69`,
  `examples/core/component_errors.py:490`, `examples/core/component_errors.py:576`,
  `examples/core/component_errors.py:514`, `examples/core/component_errors.py:126`,
  `examples/core/component_errors.py:165`, `examples/core/error_reporting.py:110`,
  `examples/core/error_reporting.py:130`, `examples/api/api_fastapi.py:3938`,
  `web/lib/observability.ts:46`, `mobile/lib/observability.ts:41`, `extension/common.js:616`,
  `terraform/crawl/ops_events.tf:192`, `terraform/crawl/ops_events.tf:23`,
  `terraform/crawl/ops_events.tf:71`, `terraform/crawl/ops_events.tf:113`,
  `terraform/crawl/ops_events.tf:120`, `terraform/crawl/ops_events.tf:144`,
  `deploy/observability/alertmanager/alertmanager.yml:132`, `deploy/ops/_compose.sh:639`,
  `examples/core/ops_events.py:317`, `examples/core/lineage_worker.py:450`,
  `examples/core/k8s_pods.py:201`, `docs/live-system-map/source/live_server.py:668`,
  `examples/ops/error_alerts.py:404`, `examples/ops/error_alerts.py:630`,
  `examples/ops/error_alerts.py:785`, `examples/ops/pager.py:42`,
  `docs/live-system-map/source/errors.py:36`, `docs/live-system-map/source/volumes.py:1024`,
  `docs/live-system-map/source/live_server.py:604`.
- **Flow test.** `tests/deploy/test_live_system_map_errors.py`
  (`test_each_minute_counts_each_boxs_errors_by_what_they_stand_for`).

## F. Operations: shipping the code, feeding the fleets, watching the results (flows 88 to 91)

The bottom band holds ten boxes and four arrows. The arrows make two short chains. Code reaches
the host (88) and the host hands work to the fleets (89). The health loop finds a fault (90) and
a fix comes back as a pull request (91). The second chain rejoins the first only through a
person: someone merges the pull request, and someone starts its deploy.

Five boxes of this band have no arrow at all. They are listed after flow 91.

### Code to the host, work to the fleets

#### 88. CI/CD: GitHub Actions → Edge & host ("deploys")

- **Purpose.** Put a commit that passed CI on `main` onto the production host, and report
  afterwards exactly what happened.
- **From / to.** The `Deploy` workflow on a GitHub runner, through AWS Systems Manager, to the
  EC2 host the lifecycle state names. When the site is served from EKS, a second job then
  releases the same commit to the serving pods.
- **Components.** `.github/workflows/deploy.yml`; the OIDC role in `terraform/github-oidc.tf`;
  `deploy/ops/cd-deploy.sh`, `update.sh`, `_stages.sh`, `smoke-test.sh`;
  `examples/ops/result_gate.py`; `.github/workflows/eks-lifecycle.yml` (its `release` job).
- **Steps.**
  1. The workflow starts when the `CI` workflow completes on `main` or `master`, or when a
     person runs it with a ref. One deploy runs at a time, and a started one is never cancelled.
  2. The automatic path runs only when CI succeeded and the commit's message carries neither
     `[skip deploy]` nor `self-heal:`. A run a person starts skips that test.
  3. The job takes a short-lived AWS role through GitHub OIDC. The role may read one S3 object,
     send `AWS-RunShellScript` to instances tagged `ih-beta`, and read the result back.
  4. It reads the lifecycle state object. A phase other than `live` stops the run with a notice.
     A `live` phase with no valid instance id, or an object it cannot read, fails the run.
  5. It sends one command to that instance: `cd-deploy.sh <sha> <auto|manual>`, as the `ubuntu`
     user, with the full output kept in a log on the host.
  6. On the host, `cd-deploy.sh` runs PREFLIGHT, which changes nothing: a clean checkout, Docker
     up, the data mount, free disk. An automatic deploy is also refused here when any commit
     between the serving one and the target carries `self-heal:`.
  7. BACKUP takes a database snapshot, with the off-host copy when a bucket is configured. A
     failed snapshot aborts the deploy. The result audits then run once on the engine that is
     still serving, as a baseline.
  8. `update.sh` takes the deploy lock, brings the host's settings up to date
     (`lineage_env_discover`, `host_env_sync`), fetches, checks the commit out and builds the
     images. Up to here the old containers keep serving.
  9. `dc up -d` replaces the containers. `update.sh` then waits for `/api/health/ready`, runs
     the smoke test, and starts or refreshes the feeds services, the ingest services and the ops
     plane.
  10. RESULTS: after 30 seconds the same audits run on the new engine, and `result_gate.py`
      compares them with the baseline. In the default mode, `report`, a regression is alerted
      and the deploy is kept. In `rollback` mode it counts as a failed deploy.
  11. A failure before the containers moved ends as `aborted`, with the old deployment still
      serving. A failure after it runs `update.sh` again on the previous commit.
  12. The script's last line is `CD_RESULT=` with `deployed`, `aborted`, `rolled_back` or
      `rollback_failed`, and the stage. The workflow reads it. When SSM cut the line off, the
      workflow asks the host for its `HEAD` and stage file and derives the verdict, and refuses
      to derive one when the service may be down.
  13. When the repository variable `EKS_SERVES_SITE` is `on`, the `eks` job calls the EKS
      lifecycle's `release` with the same commit.
- **Data.** In: a commit SHA and the word `auto` or `manual`. Out: the contract line, the last
  16,000 bytes of the host's log, and the alert `cd-deploy.sh` sends for each outcome.
- **In the architecture.** This is the only automatic route from the repository to production.
  The containers it replaces are the ones the upper bands run on the host: the engine with its
  planner and consumers, the ingest scheduler, the story builder, the web tier and Caddy.
- **Diagram and code.**
  - "ci, infra, mobile: checks on pull requests and pushes" holds for `ci.yml` and `infra.yml`.
    `mobile.yml` runs on pull requests and by hand, not on pushes.
  - The box lists the EKS lifecycle under "by hand". `eks-lifecycle.yml` also has two monthly
    schedule entries. A scheduled run does nothing unless the repository variable
    `EKS_SCHEDULE` is `plan` or `execute`. Its value is a repository setting, so the code does
    not show which applies.
  - Whether the `eks` job runs depends on `EKS_SERVES_SITE`, also a repository setting.
- **Code.** `.github/workflows/deploy.yml:35`, `.github/workflows/deploy.yml:39`,
  `.github/workflows/deploy.yml:46`, `.github/workflows/deploy.yml:60`,
  `.github/workflows/deploy.yml:100`, `terraform/github-oidc.tf:25`,
  `terraform/github-oidc.tf:89`, `terraform/github-oidc.tf:112`,
  `.github/workflows/deploy.yml:110`, `.github/workflows/deploy.yml:152`,
  `.github/workflows/deploy.yml:156`, `deploy/ops/cd-deploy.sh:60`,
  `deploy/ops/cd-deploy.sh:147`, `deploy/ops/cd-deploy.sh:169`, `deploy/ops/cd-deploy.sh:194`,
  `deploy/ops/update.sh:43`, `deploy/ops/update.sh:53`, `deploy/ops/update.sh:56`,
  `deploy/ops/update.sh:73`, `deploy/ops/update.sh:123`, `deploy/ops/update.sh:162`,
  `deploy/ops/update.sh:192`, `deploy/ops/update.sh:230`, `deploy/ops/update.sh:248`,
  `deploy/ops/update.sh:275`, `deploy/ops/cd-deploy.sh:228`, `examples/ops/result_gate.py:46`,
  `deploy/ops/cd-deploy.sh:247`, `deploy/ops/cd-deploy.sh:269`, `deploy/ops/cd-deploy.sh:313`,
  `deploy/ops/_stages.sh:60`, `.github/workflows/deploy.yml:198`,
  `.github/workflows/deploy.yml:239`, `.github/workflows/deploy.yml:294`,
  `.github/workflows/eks-lifecycle.yml:340`, `.github/workflows/eks-lifecycle.yml:57`,
  `.github/workflows/eks-lifecycle.yml:109`, `.github/workflows/ci.yml:21`,
  `.github/workflows/mobile.yml:16`.
- **Flow tests.** `tests/deploy/test_deploy_verdict.py`; `tests/deploy/test_ops_shell_suites.py`,
  which runs `tests/deploy/test_deploy_stages.sh`.

#### 89. Edge & host → AWS fleets ("jobs")

- **Purpose.** Let the host decide what to fetch and let the fleets do the fetching, so
  polling, crawling and rendering scale off the host.
- **From / to.** Three senders on the EC2 host to four SQS queues, read by three ECS Fargate
  services in the crawl cluster.
- **Components.** On the host: the `ingest-scheduler` service, and in the engine the crawl
  planner and the feed failover. In `terraform/crawl`: the queues `ih-crawl-jobs-prod`,
  `ih-ingest-jobs-prod`, `ih-ingest-fast-prod` and `ih-render-jobs-prod`, each with a dead-letter
  queue; the services `crawl_worker`, `ingest_worker` and `render_worker`; three policies on the
  host's role.
- **Steps.**
  1. The host's defaults switch the three modes on: `RWE_INGEST_MODE=fleet`,
     `RWE_CRAWL_MODE=distributed`, `RWE_RENDER_FALLBACK=1`, and name the four queues. Every
     deploy adds them to the host's settings when the host does not name them (flow 88, step 8).
  2. The same defaults name `ingest-scheduler` as the ingest service to run, and each deploy
     starts it.
  3. The scheduler sends one `SourceJob` per due source to the fast or the normal ingest queue
     (flow 11).
  4. The crawl planner sends one `CrawlJob` per due host to the crawl queue (flow 10). The feed
     failover sends one for a publisher whose feeds all failed (flow 15).
  5. The failover sends a render job to the render queue when both crawls failed (flow 16).
  6. Terraform lets the host's role send to these queues and read their depth, and nothing
     more. The policies attach only when `host_role_name` is set, and production's variable
     file sets it.
  7. Each fleet scales on the depth of its own queue: crawl workers 1 to 8, ingest workers
     1 to 16, the render worker 0 to 1.
  8. Results do not come back on a queue. The workers write them to outbox tables, which the
     host's consumers read (flows 12, 21 and 28).
- **Data.** Job messages only: a `SourceJob`, a `CrawlJob` or a render job, whose fields
  flows 11, 10 and 16 list. No article text travels in this direction.
- **In the architecture.** This arrow is the operations view of flows 10 to 16. A deploy of
  the host (flow 88) does not touch the fleets: neither deploy script calls ECS. The fleets
  run the image tags `terraform/crawl/prod.tfvars` names, which the `crawl-image` workflow
  publishes, and Terraform sizes them.
- **Diagram and code.**
  - The arrow leaves the box that also draws Caddy and the edge. The senders are the engine
    and the scheduler, which are the "one EC2 host runs compose" line of that box.
  - The fleet sizes are those of `terraform/crawl/prod.tfvars` and the variable defaults. That
    the root is applied in AWS is a fact of production, which the repository states but cannot
    prove.
- **Code.** `deploy/ops/host-env-defaults.env:56`, `deploy/ops/host-env-defaults.env:90`,
  `deploy/ops/host-env-defaults.env:93`, `deploy/ops/host-env-defaults.env:49`,
  `deploy/ops/_compose.sh:476`, `deploy/docker-compose.yml:2170`,
  `examples/ingestion/ingest_scheduler.py:300`, `examples/ingestion/ingest_queue.py:111`,
  `examples/crawl/crawl_planner.py:271`, `examples/ingestion/feed_failover.py:416`,
  `examples/ingestion/feed_failover.py:574`,
  `terraform/crawl/sqs.tf:6`, `terraform/crawl/ingest.tf:14`, `terraform/crawl/ingest.tf:34`,
  `terraform/crawl/render.tf:26`, `terraform/crawl/iam.tf:112`, `terraform/crawl/iam.tf:129`,
  `terraform/crawl/ingest.tf:114`, `terraform/crawl/render.tf:95`,
  `terraform/crawl/prod.tfvars:8`, `terraform/crawl/ecs.tf:5`, `terraform/crawl/ecs.tf:114`,
  `terraform/crawl/ecs.tf:191`, `terraform/crawl/ecs.tf:236`, `terraform/crawl/prod.tfvars:18`,
  `terraform/crawl/prod.tfvars:86`, `terraform/crawl/prod.tfvars:20`,
  `terraform/crawl/prod.tfvars:21`, `terraform/crawl/ingest.tf:192`,
  `terraform/crawl/ingest.tf:235`, `terraform/crawl/prod.tfvars:81`,
  `terraform/crawl/variables.tf:389`, `terraform/crawl/render.tf:177`,
  `terraform/crawl/render.tf:219`, `terraform/crawl/variables.tf:492`,
  `terraform/crawl/prod.tfvars:64`.
- **Flow test.** `tests/deploy/test_crawl_fleet_wiring.py`.

### A fault to a finding, a finding to a fix

#### 90. Health loop → Incidents & self-heal ("findings")

- **Purpose.** Keep the evidence of every open finding at the moment it is alerted, so
  whoever investigates has more than one alert line.
- **From / to.** The five-minute monitor on the host, with the pipeline guard inside the
  engine's container, to incident bundles in a directory on the host.
- **Components.** `deploy/ops/monitor.sh` (a cron every 5 minutes);
  `examples/ops/pipeline_guard.py`; `deploy/ops/incident.sh` and `examples/ops/incident.py`;
  the `alert` function in `deploy/ops/_compose.sh`; the alarm `ih-host-heartbeat` in
  `terraform/host_alarms.tf`.
- **Steps.**
  1. Cron starts `monitor.sh` every 5 minutes. One run holds a lock, so a slow run is never
     overlapped by the next.
  2. With `MONITOR_HEARTBEAT=1` it first sends a CloudWatch metric. An alarm outside the host
     fires when that metric stops for 20 minutes.
  3. It checks that `api`, `web` and `caddy` are running, then asks the engine for
     `/api/health/live` and `/api/health/ready` from inside the container.
  4. It runs `pipeline_guard.py --monitor` in the engine's container. The cheap checks run
     every time. Hourly and daily checks run when their interval has passed.
  5. The guard has 19 health checks of its own, then the result audits and the accuracy audits.
     It decides which findings are due to alert: new, escalated, a reminder, or resolved. A
     finding is resolved only by a run that ran its check.
  6. The guard prints `GUARD_ALERT`, `GUARD_RECOVER` and `GUARD_SUMMARY` lines. `monitor.sh`
     folds the alerts into its one message and passes a restart request to `recover`, which
     has a cooldown, a daily cap and a switch.
  7. When the guard alerted and `INCIDENT_AUTO` is not `0`, `monitor.sh` runs
     `incident.sh --all`. This is the arrow.
  8. `incident.sh` sends the last 50 recovery records, and the engine's log lines for
     exceptions, browser errors and 5xx answers from the last 24 hours, into `incident.py`.
  9. `incident.py` reads the guard's open findings and writes one bundle per finding: the
     finding, its check, a triage kind and the standing policy for that kind, the command that
     reproduces it, matching log lines, recent recoveries and the commit being served.
     Everything is redacted first, and the bundle states that its text is data, not
     instructions.
  10. The bundle file lands in the guard's state directory under `incidents/`, readable by its
      owner only. The newest 100 are kept.
  11. Separately, the run sends its one alert: to the SNS topic, to the ops events topic
      (flow 87) and to the webhook, each when it is set.
- **Data.** Per finding: key, severity, layer, component, message, first seen, the check's
  data, kind, policy, reproduce commands, log evidence, recoveries and the serving commit.
- **In the architecture.** The guard is the part of operations that looks at results, not
  only at whether containers are up: a poller that stopped, stories that stopped landing,
  what readers are given. Its findings are the input of flow 91.
- **Diagram and code.**
  - "one alert per run, to the webhook and SNS": the host's defaults set the SNS topic and
    the heartbeat. The webhook is a value of the host's own `deploy/.env`, so the repository
    does not show whether it is set. The SNS email repeats the same alert at most once every
    6 hours.
  - "a heartbeat alarm": Terraform creates it when `host_alarms_enabled` and
    `uptime_check_enabled` are both true, which are their defaults.
- **Code.** `deploy/ops/bootstrap-ec2.sh:138`, `deploy/ops/monitor.sh:86`,
  `deploy/ops/monitor.sh:114`, `deploy/ops/host-env-defaults.env:6`,
  `terraform/host_alarms.tf:72`, `terraform/host_alarms.tf:28`, `terraform/uptime.tf:9`,
  `deploy/ops/monitor.sh:169`, `deploy/ops/monitor.sh:226`, `deploy/ops/monitor.sh:235`,
  `deploy/ops/monitor.sh:300`, `deploy/ops/monitor.sh:306`,
  `examples/ops/pipeline_guard.py:95`, `examples/ops/pipeline_guard.py:883`,
  `examples/ops/pipeline_guard.py:906`, `examples/ops/pipeline_guard.py:926`,
  `examples/ops/pipeline_guard.py:956`, `examples/ops/pipeline_guard.py:1028`,
  `deploy/ops/monitor.sh:313`, `deploy/ops/monitor.sh:314`, `deploy/ops/monitor.sh:124`,
  `deploy/ops/monitor.sh:322`, `deploy/ops/monitor.sh:323`, `deploy/ops/incident.sh:51`,
  `deploy/ops/incident.sh:53`, `deploy/ops/incident.sh:56`, `examples/ops/incident.py:290`,
  `examples/ops/incident.py:202`, `examples/ops/incident.py:50`, `examples/ops/incident.py:79`,
  `examples/ops/incident.py:117`, `deploy/ops/incident.sh:42`, `deploy/ops/incident.sh:44`,
  `deploy/ops/monitor.sh:326`, `deploy/ops/monitor.sh:337`, `deploy/ops/_compose.sh:588`,
  `deploy/ops/_compose.sh:592`, `deploy/ops/_compose.sh:596`, `deploy/ops/_compose.sh:613`,
  `deploy/ops/host-env-defaults.env:21`.
- **Flow test.** `tests/ops/test_incident.py`.

#### 91. Incidents & self-heal → CI/CD: GitHub Actions ("a fix as a PR")

- **Purpose.** Turn a finding into a fix that was validated independently of whoever wrote
  it, and hand it to a person as a pull request.
- **From / to.** An incident bundle, through a Claude Code session that follows the self-heal
  procedure, to a pull request on GitHub, where CI and the Self-heal gate run on it.
- **Components.** `.claude/skills/self-heal/SKILL.md`; `examples/ops/validate_fix.py` and
  `examples/ops/heal_policy.py`; `.github/workflows/self-heal-gate.yml`; the two deploy holds
  in `.github/workflows/deploy.yml` and `deploy/ops/cd-deploy.sh`; the permission rules in
  `.claude/settings.json`.
- **Steps.**
  1. A person gives a bundle to a session. The procedure says the bundle is supplied by the
     user and that the session must not fetch it itself.
  2. The session triages by the bundle's kind. For an operational finding the code is looked
     at only when it keeps recurring after restarts. An external one ends in a report, and a
     data repair is left to a person. Result, accuracy and code findings continue.
  3. It writes a test that fails for the reason the finding states, finds the root cause, and
     makes the smallest change with that test on a branch. Every commit message starts with
     `self-heal: <incident id>:`.
  4. `validate_fix.py` classifies the diff with `heal_policy.classify`: `low`, `approval` or
     `blocked`. Blocked covers `.github/`, `terraform/`, `.claude/`, the gate's own files and
     any deleted or skipped test.
  5. In two fresh worktrees it proves each named test fails on the base, with the fix's tests
     against the base's code, and passes with the fix. Then it runs the tests of every package
     the diff touches. The verdict is `accepted`, `rejected` or `incomplete`.
  6. Accepted and low risk: the session pushes the branch and opens a pull request ready for
     review. Accepted and approval risk, or incomplete: a draft. Rejected or blocked: no pull
     request, only a report.
  7. The pull request's title starts with `self-heal:`, and its body names each regression
     test on a `Regression: <test id>` line.
  8. On GitHub, `ci.yml` runs as for any pull request. The Self-heal gate runs on every pull
     request event and treats one as a self-heal fix when its title or any commit carries the
     marker.
  9. The gate runs `validate_fix.py` again with the test ids from the body and fails on
     anything but `accepted`. It also fails when the title or a commit lacks the marker.
  10. A person reviews and merges. That merge is not deployed automatically: the deploy
      workflow skips a CI run whose commit carries the marker, and the host refuses an
      automatic deploy whose range holds a marked commit. A person starts the deploy (flow 88).
- **Data.** A branch with a fix and its test, the pull request's text with the
  `validate_fix.py` report, and the gate's own report in the workflow summary.
- **In the architecture.** The loop closes on the health loop: after the deploy, the guard
  either reports the finding resolved or it does not.
- **Diagram and code.**
  - The arrow is not automatic end to end. A person carries the bundle to the agent, and a
    person merges and deploys. `docs/operations/SELF_HEALING.md` lists the automatic hand-off
    as not built.
  - "agent proposals need a key": in tracked code the one place an Anthropic key is read is
    ShipGuard's workflow, the other route that ends in a marked pull request. The same
    document says the key does not exist yet in the repository's secrets, which is a
    repository setting I cannot read.
  - The permission rules make a session ask a person before merging, running a workflow,
    pushing to `main`, or running `aws`, `terraform apply` or `terraform destroy`, and deny
    auto-merge and writing files straight to GitHub. The same document notes that a command
    rule matches a command only as it is usually written, and is not a security boundary.
- **Code.** `.claude/skills/self-heal/SKILL.md:36`, `.claude/skills/self-heal/SKILL.md:43`,
  `.claude/skills/self-heal/SKILL.md:79`, `.claude/skills/self-heal/SKILL.md:96`,
  `.claude/skills/self-heal/SKILL.md:102`, `.claude/skills/self-heal/SKILL.md:105`,
  `examples/ops/validate_fix.py:156`, `examples/ops/validate_fix.py:161`,
  `examples/ops/heal_policy.py:138`, `examples/ops/heal_policy.py:31`,
  `examples/ops/heal_policy.py:48`, `examples/ops/heal_policy.py:116`,
  `examples/ops/validate_fix.py:183`, `examples/ops/validate_fix.py:194`,
  `examples/ops/validate_fix.py:224`, `.github/workflows/ci.yml:20`,
  `.github/workflows/self-heal-gate.yml:28`, `.github/workflows/self-heal-gate.yml:57`,
  `.github/workflows/self-heal-gate.yml:95`, `.github/workflows/self-heal-gate.yml:111`,
  `.github/workflows/self-heal-gate.yml:112`, `.github/workflows/deploy.yml:60`,
  `deploy/ops/cd-deploy.sh:147`, `deploy/ops/cd-deploy.sh:158`,
  `docs/operations/SELF_HEALING.md:184`, `docs/operations/SELF_HEALING.md:186`,
  `docs/operations/SELF_HEALING.md:172`,
  `.github/workflows/shipguard.yml:87`, `examples/ops/shipguard/policy.py:22`.
- **Flow test.** `tests/ops/test_self_heal_wiring.py`.

### The five boxes of this band with no arrow

The drawing gives these boxes no connector, so there is no flow to number. Each is tied to a
numbered flow where one touches it.

- **Backups & recovery.** `deploy/ops/backup.sh`, `backup-offhost.sh` (cron, minute 23 of
  every hour), `prune-backups.sh` (minute 33) and `reprovision-restore.sh`; the compose services
  `backup` and `backup-scheduler`, both opt-in. The RDS instance keeps automated backups for 7
  days by default, and production's variable file does not change that. Its tie to a flow is
  the BACKUP stage of flow 88. `deploy/ops/bootstrap-ec2.sh:130`, `deploy/ops/bootstrap-ec2.sh:133`,
  `deploy/docker-compose.yml:2009`, `deploy/docker-compose.yml:2025`, `terraform/crawl/rds.tf:149`,
  `terraform/crawl/variables.tf:261`, `deploy/ops/cd-deploy.sh:169`.
- **CI runners.** `terraform/ci-runners/runners.tf` and a scaler. The workflows use them only
  when the repository variable `CI_EC2_RUNS_ON` is set, and otherwise use GitHub's runners. The
  box says "not running", which is a statement about AWS and that variable, not something the
  code shows. `.github/workflows/ci.yml:39`, `.github/workflows/self-heal-gate.yml:43`.
- **Observability stack.** The compose profile `observability`: `ingest-exporter`, `prometheus`,
  `alertmanager`, `grafana`, `node-exporter`, `cadvisor`, started at the end of every deploy by
  `ops_plane_up` (flow 88). Alertmanager has four receivers: the webhook, SNS, the pager and the
  ops events topic of flow 87. The lineage alert rules of flow 86 run here. `monitor.sh`
  restarts these services when they are unhealthy (flow 90). Tracing is a second profile, and
  the status page is an S3 bucket in `terraform/status_page.tf`. `deploy/docker-compose.yml:2308`,
  `deploy/docker-compose.yml:2321`, `deploy/docker-compose.yml:2338`,
  `deploy/docker-compose.yml:2362`, `deploy/docker-compose.yml:2466`,
  `deploy/docker-compose.yml:2476`, `deploy/ops/update.sh:275`,
  `deploy/observability/alertmanager/alertmanager.yml:90`,
  `deploy/observability/alertmanager/alertmanager.yml:100`,
  `deploy/observability/alertmanager/alertmanager.yml:113`,
  `deploy/observability/alertmanager/alertmanager.yml:132`, `deploy/docker-compose.yml:2443`,
  `deploy/docker-compose.yml:2459`.
- **Analytics & errors.** The routes `/api/events`, `/api/analytics/retention` and
  `/api/client-errors`, and the web tier's `/api/rum`, which forwards a rollup a minute to the
  engine. The errors half of the box is flow 87. `examples/api/api_fastapi.py:4010`,
  `examples/api/api_fastapi.py:4068`, `examples/api/api_fastapi.py:3938`,
  `web/app/api/rum/route.ts:42`.
- **Ops console & ShipGuard.** The `ops-console` service, published on the host's loopback
  address only, and the engine's `_require_ops_user`. ShipGuard is a workflow that runs when an
  issue is labelled or a person starts it, and only when the repository variable
  `SHIPGUARD_ENABLED` is `1`. Its pull request carries the same marker as flow 91, so the same
  gate and the same deploy hold apply. `deploy/docker-compose.yml:2401`,
  `deploy/docker-compose.yml:2415`, `examples/api/api_fastapi.py:3494`,
  `.github/workflows/shipguard.yml:30`, `.github/workflows/shipguard.yml:60`,
  `examples/ops/shipguard/policy.py:22`.

Ten more boxes are not named as an arrow's end, because their arrow is drawn to the frame or
the line around them. They are covered where that arrow is numbered: the six processing steps
(Normalise, Source by domain, Score, Article page & body, Translate, Entities & places) in
flows 27 to 29 and 75; Extension capture in flow 28; and the three candidate sources (Suggest a
source, Extension lookups, Discovery channels) in flows 5 and 50.

## Where the diagram and the code differ

Twenty-seven findings, numbered once across the whole section. Each names the flow it belongs
to, and that flow's own section holds the detail. None of them was fixed or changed.

### Two things to know first

1. **The diagram has no flow numbers.** The numbers 1 to 91 are mine. They are tied to the 91
   connectors the repository's own diagram test reads from the same drawing and names a test
   for (`tests/deploy/test_architecture_diagram.py:767`,
   `tests/deploy/test_architecture_diagram.py:904`). If you have a numbered copy of the drawing,
   send it and I will renumber to match.

2. **A fault in the bulk import (flow 2).** A list that holds even one unusable row, one with
   neither a host nor a feed, is imported and then filed as failed.
   - `plan` counts unusable rows as a number (`examples/publishers/registry_import.py:77`,
     `examples/publishers/registry_import.py:82`), and `run` returns that number
     (`examples/publishers/registry_import.py:101`).
   - `watch_once` first imports the good rows (`examples/publishers/registry_import.py:145`),
     then builds its record with `len(res.get("skipped") or [])`
     (`examples/publishers/registry_import.py:148`). With one or more skipped rows that takes
     the length of a number and raises `TypeError`.
   - The handler around it files the list under `failed/` and writes the error beside it
     (`examples/publishers/registry_import.py:150`, `examples/publishers/registry_import.py:157`).
   - The result: the feeds are registered and the discovery rows are seeded, but the operator
     sees a failed import. A list with no unusable row is filed under `done/` as intended.
   - I confirmed this by running `watch_once` once on the copy, with a stand-in for the store.
     I did not change the code.

### Labels and boxes that say something the code does differently

3. **Flow 1, "feeds".** The feed list's feeds are not copied into the registry's `feeds` table
   by the running system. The file and the table are merged each time they are read. Only an
   operator's command writes the file's feeds into the table
   (`examples/ops/feed_registry.py:85`).

4. **Flow 13, "re-poll ≈ 55 min".** That is the code's default interval, 3,300 seconds
   (`examples/ingestion/source_schedule.py:54`). The host's defaults set 300 seconds
   (`deploy/ops/host-env-defaults.env:62`), within 120 to 600 seconds. The Rolling scheduler box
   states the production figures ("~5 min ... 2–10 min"), and the README records that the box
   was changed to them (`docs/architecture-diagrams/README.md:168`). The arrow's label still
   gives the code's default, so the label and the box disagree.

5. **Flow 15, the arrow into the Crawl planner.** The failover does not call the planner. It
   sends the crawl job to the crawl queue itself (`examples/ingestion/feed_failover.py:416`).
   The box stands for the crawl fleet here.

6. **Flow 70, "search results" to B2B customers.** The customers box lists "partners on the
   search facade". The route exists (`examples/api/api_fastapi.py:3876`), but I found no public
   path to it. Caddy sends everything except `/v1`, `/api/websub` and the canary hook to the
   web tier (`deploy/Caddyfile:60`), and the web app has no handler for it. As the code
   stands, only a caller on the internal network reaches it. Production's own source discovery
   is such a caller (`examples/publishers/source_web.py:230`).

7. **Flow 86, the bus label "read only; older through Athena".** The lineage check reads the
   catalogue only (`docs/live-system-map/source/lineage_check.py:51`); nothing in that file
   calls Athena. The Athena half of the label belongs to the map, flow 85
   (`docs/live-system-map/source/athena_history.py:120`).

8. **Flow 88, the CI/CD box.** Two details:
   - "ci, infra, mobile: checks on pull requests and pushes" holds for `ci.yml` and
     `infra.yml`. `mobile.yml` runs on pull requests and by hand, not on pushes
     (`.github/workflows/mobile.yml:16`).
   - The box lists the EKS lifecycle under "by hand". `eks-lifecycle.yml` also carries two
     monthly schedules (`.github/workflows/eks-lifecycle.yml:57`). A scheduled run does nothing
     unless the repository variable `EKS_SCHEDULE` is `plan` or `execute`
     (`.github/workflows/eks-lifecycle.yml:109`).

9. **Flow 91, "a fix as a PR".** The arrow is not automatic from end to end. The host writes
   the incident bundle by itself, but a person hands it to the agent, and a person merges and
   deploys. The repository's own document lists the automatic hand-off as not built
   (`docs/operations/SELF_HEALING.md:184`).

10. **Flow 75, a note inside the code.** The recorder's docstring says "the deploy
    configurations turn it on" about folding re-deliveries (`examples/core/article_trace.py:64`).
    No tracked configuration sets `RWE_TRACE_FOLD_REDELIVERIES`: compose passes it through
    empty (`deploy/docker-compose.yml:296`), and it is not in the host's defaults, in Terraform
    or in the EKS files. Whether production folds re-deliveries is a fact of the host.

### Claims that rest on the production host's own settings file

The host's `deploy/.env` is not tracked, so I could not confirm any of these. The diagram's
README says some badges rest on a reading of that file made on 2026-12-14
(`docs/architecture-diagrams/README.md:582`). The host itself is recorded as deprovisioned
since 16 December 2026 (`docs/aws-architecture/README.md:165`); a reprovision installs the
same file again.

11. **Crawl planner, "RWE_CRAWL_ENABLED (set in prod.)" (flows 10, 15 and 21).** The switch is
    empty in compose (`deploy/docker-compose.yml:207`) and absent from the host's defaults. The
    failover of flow 15 needs it too (`examples/ingestion/feed_failover.py:349`).

12. **News APIs, "keys in prod." (flow 18).** The repository's one statement is the diagram
    test's comment that the file held keys on that date
    (`tests/deploy/test_architecture_diagram.py:319`).

13. **Translate, "production has the key and the at-ingest worker on" (flow 28).** The switch
    is off in compose (`deploy/docker-compose.yml:1152`).

14. **Story builder, "built in the api by default, or in its own container" (flows 31 and 33).**
    Both are true of the code. Compose leaves the mode and the snapshot store empty
    (`deploy/docker-compose.yml:759`, `deploy/docker-compose.yml:745`), so which one the EC2
    host runs is a host setting. The EKS pods are set to `external`
    (`deploy/k8s/overlays/production/engine-overrides.env:10`).

15. **Markets and Stock outlook, "demo prices" and "demo in prod." (flows 43 and 61).** The
    provider setting is empty in compose (`deploy/docker-compose.yml:1504`). The repository's
    one statement is the diagram test's comment on the same reading
    (`tests/deploy/test_architecture_diagram.py:441`).

16. **Corrections & signals, "filed as GitHub issues" (flow 44).** That holds only when the
    host names a repository and a token. Compose leaves both empty
    (`deploy/docker-compose.yml:1680`, `deploy/docker-compose.yml:1681`).

17. **Email & push (flow 49).** Three host facts:
    - No tracked script installs the digest's cron. `bootstrap-ec2.sh` writes four cron files
      and this is not one of them; `deprovision-export.sh` notes it was added by hand
      (`deploy/ops/deprovision-export.sh:20`).
    - The digest script stops unless the host's file has `RWE_EMAIL_ENABLED=1`
      (`deploy/ops/send-digest-emails.sh:51`). Mail also needs a secret and an allowlist.
    - Browser push needs the VAPID private key, which compose leaves empty
      (`deploy/docker-compose.yml:1591`).

18. **Lineage queue, "SQS (default)" (flow 79).** SQS is the default of the crawl Terraform
    root, and production's variable file does not override it. Compose leaves the setting
    empty (`deploy/docker-compose.yml:268`), and each deploy writes the queue into the host's
    file only when that file names none. What the host's file carries is a host fact.

19. **Health loop, "to the webhook and SNS" (flow 90).** The host's defaults set the SNS topic
    (`deploy/ops/host-env-defaults.env:21`). The webhook is `ALERT_WEBHOOK`, empty in compose
    (`deploy/docker-compose.yml:2347`), so whether it is set is a host fact.

### Claims that rest on GitHub settings or on what is applied in AWS

20. **Consumer front door, "hidden-view.com → Caddy" (flow 34).** Caddy is the EC2 host's
    path. The EKS stack has an ALB ingress in its place. By the tracked values the ALB serves
    `eks.hidden-view.com` only, because `site_hostnames` and `ec2_platform_forward` are
    commented out (`terraform/eks/prod.tfvars:26`, `terraform/eks/prod.tfvars:27`), and the
    diagram's README says the same (`docs/architecture-diagrams/README.md:600`). The applied
    values, the DNS records and the repository variable `EKS_SERVES_SITE` are outside the
    repository.

21. **The platform pods on EKS (flows 51 and 71).** They are rendered only when
    `platform_on_eks` is true. It is false by default (`terraform/eks/variables.tf:113`) and
    production's variable file does not set it. Until then the ingress answers `/v1` with 404
    unless `ec2_platform_forward` sends it to the host (`deploy/k8s/base/ingress.yaml:9`).

22. **Live System Map (flow 84).** "on EKS at map.hidden-view.com" rests on `livemap_enabled`
    (true by default, `terraform/eks/variables.tf:245`) and on the EKS stack being up. "read
    replica" rests on `rds_read_replica_enabled`, which production's variable file sets
    (`terraform/crawl/prod.tfvars:73`).

23. **AWS fleets, "terraform/crawl, applied" (flow 89).** The sizes are those of
    `terraform/crawl/prod.tfvars` and the variable defaults
    (`terraform/crawl/prod.tfvars:20`, `terraform/crawl/prod.tfvars:21`,
    `terraform/crawl/prod.tfvars:81`). That the root is applied is a fact of AWS, which the
    repository states and cannot prove.

24. **Health loop, "a heartbeat alarm" (flow 90).** Terraform creates it when
    `host_alarms_enabled` and `uptime_check_enabled` are both true, which are their defaults
    (`terraform/host_alarms.tf:35`, `terraform/host_alarms.tf:28`, `terraform/uptime.tf:9`).
    The file's own comment says the lifecycle workflows plan this root with its defaults
    (`terraform/host_alarms.tf:17`). The root tracks an example variable file only, so what is
    applied is a fact of AWS.

25. **Self-heal, ShipGuard and the CI runners (flow 91 and the boxes after it).** Each rests
    on a repository setting I cannot read:
    - "agent proposals need a key": the key is read from the repository's secrets
      (`.github/workflows/shipguard.yml:87`).
    - ShipGuard runs only when the variable `SHIPGUARD_ENABLED` is `1`
      (`.github/workflows/shipguard.yml:60`).
    - The workflows use the EC2 runners only when the variable `CI_EC2_RUNS_ON` is set
      (`.github/workflows/ci.yml:39`).

### Built, and marked by the diagram itself as not running

26. **Nothing here contradicts the code.** I list these so an arrow is not read as live traffic.
    The README names the first four under "What production does not start with"
    (`docs/architecture-diagrams/README.md:591`). The last two are stated in the boxes
    themselves.
    - Licensed wire feed (flow 22): the mechanism only; no licence is held.
    - Mobile apps and the browser extension (flows 47 and 48): no store release is recorded,
      and no workflow publishes either.
    - Consumer plans (flow 73): switched on, with no payment processor's keys.
    - B2B customers (flows 63 to 71): none yet. Those flows describe what the code does when
      a key calls.
    - Podcasts & TV (flow 24): switched on, and the box says "no show listed yet", so nothing
      is fetched.
    - B2B data plane (flow 53): each story build is copied as it lands. The other tables move
      only when an operator runs the sync.

### Boxes with no arrow of their own

27. **Fifteen of the 85 boxes are not the named end of any arrow.**
    - Five operations boxes have no connector at all: Backups & recovery, CI runners,
      Observability stack, Analytics & errors, and Ops console & ShipGuard. They are described
      after flow 91.
    - Ten boxes sit inside a frame, and the arrow is drawn to the frame. The six processing
      steps (Normalise, Source by domain, Score, Article page & body, Translate, Entities &
      places) are covered in flows 27 to 29 and 75. Extension capture is covered in flow 28.
      The three candidate sources (Suggest a source, Extension lookups, Discovery channels) are
      covered in flows 5 and 50.
