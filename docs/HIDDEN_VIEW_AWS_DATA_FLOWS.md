# Hidden View on AWS: the 19 data flows, traced to the code

Source: `main` at `b2893a15`. The diagram is `docs/aws-architecture/hidden-view-aws-architecture-dark.png`,
generated from `docs/aws-architecture/source/aws_architecture.py` (`FLOWS` and `EDGES`). Every flow below was
traced from that model into the Terraform, Kubernetes, compose, workflow and Python code it names. Nothing in the
repository was changed, and nothing was read from AWS.

## Before you read

- **Numbering.** The 19 flows are the model's `FLOWS` list and the README's table, word for word.
  `tests/deploy/test_aws_architecture_diagram.py::test_every_numbered_flow_is_drawn_and_listed` fails if a number
  has no arrow or the README's wording differs.
- **The picture's legend prints 1 to 18.** `render_flows` draws `FLOWS[0:18]` in three columns of six. Flow 19 is
  in the model and the README, and on the picture as the badge on the dashed arrow from CI to the EC2 runners.
- **The diagram shows the final form.** The README says so. Where a flow depends on a switch that the committed
  configuration leaves off, the flow says which switch.
- **Production is deprovisioned** (README: finished on 16 December 2026). This document describes what the code
  does when the stack is provisioned.
- **Line numbers** are at `b2893a15`.

## Where the diagram and the code differ

| # | Finding | Evidence |
|---|---|---|
| A | Flow 7's caption says the hourly cron "finds new sources and admits them". The cron seeds and probes only. Admission is an operator's action | `deploy/ops/discover-sources.sh:155` (probe), `:177` ("NOTHING WAS ADMITTED"); `store.admit_source` is called only by `examples/ops/source_campaign.py:645` (`admit`) and `examples/api/ops_portal.py:852` |
| B | Flows 1 and 3 on the site's own names need two switches that the committed file leaves commented out. As committed, the ALB serves `eks.hidden-view.com` and `map.hidden-view.com`, answers `/v1` and `/api/websub` with 404, and the site's names stay on the EC2 host (flow 2) | `terraform/eks/prod.tfvars:26-27` (`site_hostnames`, `ec2_platform_forward`); `terraform/terraform.tfvars.example:10` (`eks_forward_cidrs`); `deploy/.env.production.example:16` (`CADDY_EKS_FORWARD_BIND`) |
| C | The SNS topic `ih-uptime-alerts` (flow 12) and its email subscription are not created by any Terraform in the repository. Every root refers to it by ARN | `terraform/uptime.tf` (`uptime_alarm_topic_arn` default); only `aws_sns_topic.ops_events` exists (`terraform/crawl/ops_events.tf:23`) |
| D | The Glue tile names five tables and the README says four. The code defines six: `article_events`, `article_serving`, `component_errors`, `volume_minutes`, `volume_presence`, `volume_gauges` | `terraform/crawl/lineage.tf:279`, `:377`, `:479-489` |
| E | Flow 8's "file and `story_publication`" needs two host settings that are not in the repository's defaults: `RWE_STORY_BUILDER=external` and `RWE_STORIES_SNAPSHOT_STORE=file+database`. Compose defaults both to empty (builder idle, file only) | `deploy/docker-compose.yml:745`, `:759`; `docs/operations/EKS_FARGATE.md` step 3 |
| F | The legend lists 18 of the 19 flows | `aws_architecture.py` `render_flows` |

---

## 1. Readers, the apps and the extension → Route 53 → ALB → web pods → engine pods

**Purpose.** Serve the site and the reader API from EKS.

**Source and destination.** Browsers, the iOS and Android apps and the browser extension, to the engine pods.

**AWS services and components.** Route 53, ACM, the Application Load Balancer, AWS WAF, EKS on Fargate (web and
engine pods), the cluster's `api` Service.

**Steps.**
1. Route 53 answers with an alias to the ALB. `eks.hidden-view.com` is set by the EKS lifecycle
   (`deploy/ops/lifecycle/eks.py:1013-1019`, `dns_change`). `map.hidden-view.com` follows it
   (`eks.py:1644-1651`). `hidden-view.com` and `www` are Terraform's records with their target left alone
   (`terraform/route53.tf:17-47`, `ignore_changes`); an operator moves them with `eks.py site-dns --target eks`
   (`eks.py:1165-1208`), one atomic DELETE and CREATE per name.
2. The ALB is made by the AWS Load Balancer Controller from the Ingress (`deploy/k8s/base/ingress.yaml:23-40`):
   internet-facing, ports 80 and 443, HTTP redirected to HTTPS, the ACM certificate
   (`terraform/eks/storage.tf:34-37`, validated by DNS), and the policy `ELBSecurityPolicy-TLS13-1-2-2021-06`
   (TLS 1.3, with 1.2 accepted).
3. WAF guards it: three AWS managed rule groups and a per-address rate rule (`terraform/eks/waf.tf`,
   `waf_enabled = true` in `prod.tfvars:38`).
4. `www` is redirected to the canonical name (`eks.py:402-408`). Everything else goes to the `web` Service
   (`ingress.yaml:80-86`), by pod IP.
5. The web pods (Next.js, port 3000, 1 to 4 replicas at 70% CPU) render pages and answer `/api/*`. Each route
   calls the engine at `RWE_BACKEND_URL=http://api:8000` (`deploy/k8s/base/web.yaml:44-45`,
   `web/lib/backend.ts:19`).
6. The `api` Service sends that to pods labelled `hidden-view/serves-api: "true"`
   (`deploy/k8s/base/services.yaml:17-18`): the engine pods, `RWE_PROCESS_ROLE=serve`, 1 to 4 replicas at 60% CPU
   (`engine.yaml:63-66`, `hpa-engine.yaml`). A serving process starts no background loop
   (`examples/core/process_role.py`).

**Data carried.** HTTPS page and JSON API requests. Browsers carry the NextAuth session cookie. The app and the
extension carry a per-user bearer token (the app trades a Google ID token for one at `POST /api/auth/mobile`). The
web tier names the reader to the engine with `X-IH-User-Id` and the shared secret `X-IH-Auth`
(`web/lib/engine-auth.ts`).

**Place in the architecture.** This is the serving half. The pods hold no data: everything they answer comes from
RDS (flow 9). The apps need no change, because their build points at `https://hidden-view.com`
(`.github/workflows/mobile.yml:61`).

**State of the switches.** See finding B.

## 2. Before the move and on rollback → Route 53 → Elastic IP → Caddy → web → api

**Purpose.** Serve the site from the EC2 host: the path before the move to EKS, and the rollback path.

**Source and destination.** The same clients, to the `api` container on the EC2 host.

**AWS services and components.** Route 53, the Elastic IP, the EC2 host `ih-beta` and its security group, and
three compose services: `caddy`, `web`, `api`.

**Steps.**
1. Route 53's A records hold the Elastic IP (`terraform/route53.tf:22`, `terraform/eip.tf:5-18`).
   `eks.py site-dns --target ec2` writes them back with a 60-second TTL (`eks.py:1093-1097`, `:1189-1199`).
2. The security group admits 80 and 443 from anywhere (`terraform/security.tf:9-20`).
3. Caddy terminates TLS with Let's Encrypt certificates and redirects `www` to the apex
   (`deploy/Caddyfile:25-75`).
4. Caddy sends `/v1/*`, `/api/websub/*` and `/api/canary/hook` straight to `api:8000`, and everything else to
   `web:3000` (`Caddyfile:34-61`).
5. `web` calls the engine at `http://api:8000` (`deploy/docker-compose.aws.yml:81`).

**Data carried.** The same requests as flow 1.

**Place in the architecture.** The host's `api` runs with every background loop on (`RWE_PROCESS_ROLE=all`), so
on this path one process both serves and ingests. The EKS deprovision refuses to run while the site's names point
at the ALB (`eks.py:1214`, `site_gate`), so this path is always restored first.

## 3. /v1 customers and WebSub hubs → ALB → target group over the peering → Caddy :8081 → api

**Purpose.** Keep the two routes that must stay on the EC2 host reachable once the ALB fronts the site. The
platform API reads files on the host's disk, and WebSub pushes are ingestion.

**Source and destination.** B2B API customers and WebSub hubs, to the host's `api` container.

**AWS services and components.** The ALB, the target group `ih-eks-prod-ec2-platform`, the VPC peering, the host's
security group, Caddy's internal listener.

**Steps.**
1. The Ingress routes `/v1` to the action `platform-route` and `/api/websub` to `served-by-ec2`
   (`ingress.yaml:66-79`).
2. `eks.py` writes both actions: a forward to the target group, or a fixed 404 that names `hidden-view.com` while
   the forward is off (`eks.py:375-383`, `:394-399`).
3. The target group is HTTP on 8081, target type `ip`, health check `/api/health`
   (`terraform/eks/platform.tf:14`). The running host's private address is registered in it
   (`platform.tf:52`). The public subnets get a route to the EC2 VPC through the peering (`platform.tf:32`).
4. The host's security group admits 8081 from `eks_forward_cidrs` only (`terraform/security.tf:25-32`). Caddy
   publishes 8081 on `CADDY_EKS_FORWARD_BIND`, loopback unless set (`docker-compose.aws.yml:40`).
5. Caddy's `:8081` listener answers only `/v1/*`, `/api/websub/*` and `/api/health`, marks each answer
   `X-Hidden-View-Origin: ec2`, and returns 404 for anything else (`Caddyfile:84-99`).
6. In the engine, `/v1` is the metered router (`examples/api/platform_api/routes.py:306`), authenticated by an API
   key in `Authorization: Bearer hv_live_…` or `X-API-Key`. WebSub is `GET` and `POST /api/websub/{token}`
   (`examples/api/api_fastapi.py:6013-6050`).

**Data carried.** `/v1` JSON requests and answers. WebSub: the hub's verification challenge (echoed back), and
content notifications signed with the subscription's secret (`X-Hub-Signature`). A notification's content is
never ingested: it only marks the source due on the fast lane (flow 6), and the engine always answers 202.

**Place in the architecture.** Together with PostgreSQL (flow 9) this is the only traffic that crosses the
peering. Plain HTTP inside AWS's network; the caller's TLS ends at the ALB.

**State of the switches.** See finding B. `RWE_PLATFORM_API` and `RWE_INGEST_WEBSUB` default to on in compose
(`docker-compose.yml:1423`, `:1323`).

## 4. The api polls feeds and providers, takes WebSub pushes, ingests into the catalogue on RDS

**Purpose.** Bring news into the catalogue.

**Source and destination.** Publisher feeds and news providers on the internet, to the `catalogue` database on
RDS `ih-crawl-prod`.

**AWS services and components.** The EC2 host's `api` container, its outbound internet path, RDS.

**Steps.**
1. At startup the engine builds the source registry and, when its role runs background loops, starts
   `MultiSourcePoller` (`api_fastapi.py:479-502`).
2. The registry holds one adapter per source: RSS, NewsAPI, Guardian, NewsData, GNews, MediaStack, Currents,
   Google News RSS and GDELT, plus enrichers (`examples/ingestion/sources.py:2761-2791`).
3. Each adapter fetches on its own interval, with per-source health and backoff.
4. Everything passes through one choke point, `rss_ingest.ingest_entries` (`rss_ingest.py:1000`): clamp dates,
   resolve the publisher, score the article, and upsert by canonical URL into `feed_articles`.
5. A WebSub push (flow 3) marks its source due now.

**Data carried.** Inbound: feed XML, provider JSON. Outbound to RDS: article rows (URL, publisher, title,
description, body when the feed has it, publication time, the scored JSON), feed health and schedule rows.

**Place in the architecture.** The database security group admits 5432 from the host
(`terraform/crawl/security.tf:39`). With production's defaults (`deploy/ops/host-env-defaults.env:56`,
`RWE_INGEST_MODE=fleet`), the ingest fleet (flow 6) reads the RSS feeds first and this poller asks a feed only
when the fleet has left it overdue. The poller still owns the providers, Google News and GDELT.

## 5. Crawling via SQS on the ECS crawl fleet, or in-process; the render fleet if both crawls fail

**Purpose.** Read publishers that have no usable feed, and publishers whose feeds failed (flow 6).

**Source and destination.** The host's crawl planner, through SQS, to ECS crawl workers and publisher sites; the
results return through the `crawl` database to the host.

**AWS services and components.** SQS `ih-crawl-jobs-prod` and its dead-letter queue, the ECS cluster
`ih-crawl-prod` (service `crawl-worker`, Fargate, 1 to 8 tasks in `terraform/crawl/prod.tfvars`), RDS database
`crawl`, Secrets Manager, and for rendering SQS `ih-render-jobs-prod` and the service `render-worker`.

**Steps, distributed mode** (`RWE_CRAWL_MODE=distributed`, `host-env-defaults.env:90`).
1. The engine registers no in-process crawl adapters (`sources.py:2881-2890`).
2. `CrawlPlanner` in the api (`examples/crawl/crawl_planner.py:82`) leases each due host in the shared schedule
   and sends one job to SQS. The host's role may only send to that queue
   (`terraform/crawl/iam.tf:112`, `SendCrawlJobs`).
3. A `crawl-worker` task (`terraform/crawl/ecs.tf:114`) takes the job and runs the existing crawler
   (`examples/crawl/crawl_worker.py`): robots.txt failing closed, per-host spacing, a fleet-wide governor.
4. The worker writes its result to the outbox table `crawl_results` and only then acknowledges the message. It
   reads the database URL from Secrets Manager (`ecs.tf:100`).
5. `CrawlResultsConsumer` in the api (`crawl_results_consumer.py:115`) drains the outbox through
   `MultiSourcePoller.persist_collected` (`sources.py:3449`), so a remote fetch is ingested by the same code as a
   local one.

**In-process mode** (`RWE_CRAWL_MODE=inprocess`, the rollback). The crawl adapters run inside the poller on the
host (`sources.py:2865`).

**Render.** When a failed-over publisher's crawl job and the host's own crawl both failed for a reason a browser
can fix, the api sends one render job (`examples/ingestion/feed_failover.py:574`). A headless Chromium task
(`terraform/crawl/render.tf:177`, 0 to 1 task on Fargate Spot) reads the listing page and at most ten article
pages, into the same outbox (`examples/crawl/render_worker.py`). Needs `RWE_RENDER_FALLBACK=1`.

**Data carried.** Jobs: the host's crawl config and a lease token. Results: parsed article entries or the error.

**Place in the architecture.** Workers never open the catalogue: fetching scales on Fargate while ingestion stays
in one place. Crawling at all needs `RWE_CRAWL_ENABLED`, which compose leaves empty
(`docker-compose.yml:207`) and the defaults file does not set.

## 6. Ingest queues → ECS ingest workers → 4 consumers in the api → the catalogue

**Purpose.** Poll every publisher's feeds on a rolling schedule, outside the engine process.

**Source and destination.** The host's ingest scheduler, through SQS, to ECS ingest workers and publisher feeds;
the results return through the `crawl` database to the api, then into `catalogue`.

**AWS services and components.** SQS `ih-ingest-jobs-prod` and `ih-ingest-fast-prod` (each with a dead-letter
queue), the ECS service `ingest-worker` (Fargate Spot, 1 to 16 tasks), RDS.

**Steps.**
1. The compose service `ingest-scheduler` on the host groups active feeds into sources (one per publisher) and,
   when a source falls due, leases it and sends a job to its lane's queue
   (`examples/ingestion/ingest_scheduler.py`). Every production deploy starts it
   (`IH_INGEST_SERVICES=ingest-scheduler`, `deploy/ops/_compose.sh:476`).
2. An `ingest-worker` task (`terraform/crawl/ingest.tf:192`, command `ingest_worker.py`) takes fast-lane jobs
   first. It fetches the source's feeds one after another with conditional GET, fetches each new article's page
   once, and notes any WebSub hub.
3. A feed that fails is retried up to 3 times in the same job, with a growing, jittered wait.
4. The worker writes the whole batch to the outbox `ingest_results`, then acknowledges the message.
5. Four consumers in the api (`RWE_INGEST_CONSUMER_THREADS=4`; `ingest_results_consumer.py:414`,
   `api_fastapi.py:580-597`) ingest the results through `ingest_entries` and set the source's next due time.
6. Application Auto Scaling adds tasks on queue backlog, from `ingest_worker_min_count = 1` to 16.

**Failover to flow 5.** When every feed of a publisher still fails after the retries, the consumer records the
publisher in `ingest_failovers` and sends one crawl job for its site at once. Later cycles are crawl cycles until
a feed answers again (`examples/ingestion/feed_failover.py:221`, `:857`). Needs `RWE_INGEST_FAILOVER=1`
(`host-env-defaults.env:76`). This is new since the review earlier in this conversation, when a failed feed was
never handed to the crawler.

**Data carried.** Jobs: the source's feeds with their ETag, Last-Modified and content hash. Results: entries,
per-feed health, hub links.

**Place in the architecture.** This is production's primary RSS path. The two ECS services never talk to each
other: the hand-off goes through the database and the host.

## 7. feed-discovery registers each outlet's feeds; the hourly cron finds new sources

**Purpose.** Know which feeds each publisher serves, and find publishers Hidden View does not carry yet.

**Source and destination.** Two jobs on the EC2 host, to publisher sites and into the catalogue's registry tables.

**AWS services and components.** The host (compose service `feed-discovery`, host cron), RDS.

**Steps, feed discovery** (`examples/publishers/feed_discovery.py`, `docker-compose.yml:2241-2248`).
1. For each known outlet it reads the front page and up to two feed-directory pages, checked against robots.txt.
2. Each candidate feed is parsed and kept only if it adds articles the publisher's other feeds do not carry
   (`examples/ops/feed_expand.py`'s rules), so section feeds are registered and duplicates are not.
3. A kept feed is registered `origin=discovered`, `state=active`. The pollers read the registry every cycle, so
   it is polled from the next cycle.
4. Each host ends in a state: `feeds`, `no_feed` (the crawl's set), `robots`, `refused`, `dead` or `transient`.

**Steps, the hourly cron** (`deploy/ops/bootstrap-ec2.sh:148`, minute 41; `deploy/ops/discover-sources.sh`).
1. Seed candidates from six offline channels: the catalogue, reader suggestions, extension lookups, walled
   sources, links in stored article bodies, and GDELT's host lists (`discover-sources.sh:82`).
2. Probe at most 20 hosts, about 3 requests each (`:155`).
3. Admit nothing (`:177`). See finding A.

**Data carried.** Feed URLs, discovery states, admission candidates and probe verdicts. The `web` channel, when
an operator enables it, sends search queries to a search provider (`examples/publishers/source_web.py:190-234`).
Publisher facts come from Wikipedia through the poller's enricher (`sources.py:2646`).

**Place in the architecture.** Discovery feeds flows 4 and 6 with feeds, and flow 5 with the hosts that have none.

## 8. story-builder builds the story list and publishes it to a file and to story_publication

**Purpose.** Cluster the catalogue into stories outside the api process, and hand the result to every engine.

**Source and destination.** The `story-builder` container on the host, to a file on the host's data volume and
to the row `default` of `story_publication` in `catalogue`.

**AWS services and components.** The host, its EBS volume, RDS.

**Steps.**
1. The builder checks the catalogue's fingerprint every 30 seconds and builds only when it moved or the list
   expired (`examples/stories/story_builder.py`).
2. It runs the same clustering the api ran, with its own memory limit (`RWE_STORY_BUILDER_MEM_LIMIT=4g`).
3. `story_snapshot.save` (`story_snapshot.py:216-262`) gzips the list once, then writes it to each store the
   setting names: the file by atomic replace, the row by delete and insert in one transaction
   (`_write_row`, `:179-191`).

**Data carried.** One gzip JSON payload: version, store identity, build time, fingerprint, the stories. The row
also holds `built_at`, `sha256` and `size`.

**Place in the architecture.** The host's api reads the file. The EKS engine pods read the row (flow 9). The
store identity is a hash of backend, host, port, database and `options`, so both sides agree although they
connect with different TLS settings (`story_snapshot.py:129-147`). See finding E for the two host settings.

## 9. EKS engine pods read stories and readers' data from RDS over the VPC peering

**Purpose.** Give the serving pods the shared data without a database or disk of their own.

**Source and destination.** Engine pods in the EKS VPC (10.42.0.0/16), to RDS in the default VPC.

**AWS services and components.** The VPC peering and its routes, RDS (and the RDS Proxy when enabled), Secrets
Manager, SSM Parameter Store.

**Steps.**
1. The peering joins the two VPCs, with routes on both sides (`terraform/eks/network.tf:107-134`).
2. The database's security group admits 5432 from `eks_serving_cidrs`
   (`terraform/crawl/security.tf:58`; `prod.tfvars`: `["10.42.0.0/16"]`).
3. The EKS lifecycle builds the pods' `RWE_DB_URL` from the secret `ih/crawl/prod/state-url`: the same login, the
   `catalogue` database, `sslmode=verify-full` with the CA bundle mounted in the pod (`eks.py:792-812`). While
   the RDS Proxy exists (`rds_proxy_enabled = true`), the URL names the proxy and Amazon's root CAs
   (`eks.py:815-821`; `terraform/crawl/rds_proxy.tf:112`, `require_tls = true`).
4. Each pod checks the `story_publication` row's build time and digest every 5 seconds, and loads the payload
   only when they moved (`story_service.py:4963-4966`, `:4992-5020`).
5. Reader requests read articles, stories and the reader's own rows from the same database. The pods also write
   the reader's actions there (`docs/operations/EKS_FARGATE.md`, "Data flow, end to end", step 4).

**Data carried.** SQL over TLS: the story list, articles, accounts, follows, reading history.

**Place in the architecture.** RDS is the one component both tiers share. The lifecycle refuses to start the EKS
stack until the EC2 side is live and its database admits the EKS network, and checks after each release that the
builder's list reaches the pods (`eks.py:270-277`, `publication-check`).

## 10. Enrichment and delivery: translation, market data, email, Web Push, Google sign-in

**Purpose.** The outside services the product calls to enrich articles and reach people.

**Source and destination.** The host's `api` (and the web tier for sign-in), to third parties.

| Part | What happens | Code |
|---|---|---|
| Translation | A worker thread sends non-English headlines to Google Cloud Translation (Basic v2) and writes `title_en` beside the original. Off unless `RWE_HEADLINE_TRANSLATE=1` and a key is set | `examples/ingestion/headline_translation.py:61`, `:206-214`; `docker-compose.yml:1152` |
| Market data | Prices come from Zerodha's Kite API when its two credentials are set, else from CSV files on the data volume. Readers are served from the cache tables only | `examples/markets/market_data.py`; `docker-compose.yml:1496-1508` |
| Readers' email | `send-digest-emails.sh` is written for an hourly host cron (minute 17) and runs the digest pass inside the api container, over SMTP or the SES API. No tracked script installs that cron: `bootstrap-ec2.sh` writes four cron files and this is not one of them, and `deprovision-export.sh` notes it was added by hand on the host. The script stops unless the host's `deploy/.env` has `RWE_EMAIL_ENABLED=1`. Whether the cron is installed is a host fact I could not check (corrected on 16 December 2026: this row first said the cron runs, without that caveat) | `deploy/ops/send-digest-emails.sh:8`, `:51`, `:68`; `deploy/ops/deprovision-export.sh:20`; `examples/notifications/email_sender.py:27` |
| Support email | Each new component error is emailed to the support team at once, then at most one summary every 15 minutes. The api sends by SMTP; the lineage workers send through SES (flow 17) | `examples/ops/error_alerts.py` |
| Web Push | After a poll cycle, the delivery worker sends encrypted payloads to browsers' push services, signed with the VAPID key | `sources.py:3307`; `examples/notifications/push_sender.py` |
| App push | For devices registered with transport `expo`, the engine writes the title and body and hands them to Expo's push service | `examples/notifications/push_native.py:46` |
| Google sign-in | The web tier uses NextAuth's Google provider; the app posts a Google ID token to `/api/auth/mobile` | `web/lib/auth.ts:39-41` |

**Data carried.** Headlines out and translations back; quotes and daily bars; email messages; push payloads;
OAuth tokens.

**Place in the architecture.** All of it leaves through the host's outbound path, on the same arrow as flows 4,
5 and 7. The EKS pods poll nothing.

## 11. A backup before every deploy, synced hourly to S3; RDS keeps 7 days of automated backups

**Purpose.** Keep recoverable copies off the host.

**Source and destination.** The host's data volume, to `s3://hidden-view-ih-backups-…/backups/`; and RDS's own
backups.

**AWS services and components.** The host, its instance role, S3 (versioned, AES256, no public access), RDS.

**Steps.**
1. `cd-deploy.sh` takes a snapshot before any code moves, and aborts the deploy if it fails
   (`deploy/ops/cd-deploy.sh:169-180`).
2. Host cron runs `backup-offhost.sh` at minute 23 (`bootstrap-ec2.sh:130`). It verifies the newest local backup
   inside the `backup` container, then runs `aws s3 sync` to `backups/` with the instance role
   (`backup-offhost.sh:69`). It also ships `archive/` when present.
3. Minute 33 prunes local copies.
4. The bucket's lifecycle moves `backups/` to Glacier Instant Retrieval at 7 days and Deep Archive at 97, and
   expires them at 365 (`terraform/s3.tf:58-90`).
5. RDS keeps 7 days of automated backups (`terraform/crawl/rds.tf:149`, default 7).

**Data carried.** The backup container is pinned to the SQLite file (`docker-compose.aws.yml:312-318`). Since
the PostgreSQL cutover that file is the frozen rollback copy. The live catalogue is covered by RDS.

**Place in the architecture.** The same bucket holds the recovery sets and the lifecycle state that flow 14
uses.

## 12. Alarms, Alertmanager's critical alerts and the host monitor → SNS → email (and PagerDuty)

**Purpose.** One inbox for every critical alert, from sources that do not depend on each other.

**Source and destination.** CloudWatch, the host's monitoring, to the SNS topic `ih-uptime-alerts`, to email.

| Source | What it sends | Code |
|---|---|---|
| Uptime | A Route 53 HTTPS health check of `hidden-view.com/api/stories?limit=1` from three regions; the alarm `ih-site-down` after 3 failed minutes | `terraform/uptime.tf:21`, `:37` |
| Host | Status checks (the system check also recovers the instance) and a heartbeat that `monitor.sh` sends every run | `terraform/host_alarms.tf`; `deploy/ops/monitor.sh:41-42` |
| Load balancer | 5xx rate, no healthy web target, no healthy forward target, p95 latency, a stale story list; put by the EKS lifecycle each cycle | `eks.py:1239-1246`, `alarms` |
| Database | CPU, free storage, connections, memory, credits, and RDS's own events | `terraform/crawl/rds_alarms.tf` |
| Queues | Dead-letter queues not empty, backlog age | `terraform/crawl/cloudwatch.tf:74-139` |
| Alertmanager | Prometheus alerts labelled critical, published with the host's role | `deploy/observability/alertmanager/alertmanager.yml` |
| Host monitor | `monitor.sh` every 5 minutes; the same alert at most once per 6 hours | `deploy/ops/_compose.sh:588-632` |

**PagerDuty.** When its CloudWatch integration URL is in SSM `/hidden-view/pager/cloudwatch-url`, the topic gets
an HTTPS subscription filtered to alarm messages (`terraform/pager.tf:39`).

**Data carried.** Alarm state changes and alert text.

**Place in the architecture.** Every alarm also names the ops events topic, which is flow 17. See finding C for
the topic itself.

## 13. CI on main → Deploy → SSM Run Command → cd-deploy.sh on the host; then the EKS release

**Purpose.** Ship each green commit with no stored AWS key and no SSH.

**Source and destination.** GitHub Actions, to the EC2 host, then to the EKS pods.

**AWS services and components.** GitHub OIDC, the IAM role `hidden-view-github-deploy`, S3 (the lifecycle state),
Systems Manager Run Command, then ECR and EKS.

**Steps.**
1. `ci.yml` runs on every push to `main`. `deploy.yml` starts when CI completes (`deploy.yml:35`).
2. It skips a commit whose message carries `[skip deploy]` or `self-heal:` (`deploy.yml:63-64`).
3. It assumes the deploy role through OIDC (`:100`). The role may only send `AWS-RunShellScript` to instances
   tagged `Name=ih-beta`, and read the lifecycle state (`terraform/github-oidc.tf:89-113`).
4. It reads the lifecycle phase from S3 and stops unless the phase is `live`.
5. It sends one command: `cd-deploy.sh <sha> auto` on the host (`:151`), waits, and parses the `CD_RESULT=` line.
6. On the host, `cd-deploy.sh` runs preflight, backup (flow 11), deploy (`update.sh`: build, start, readiness
   gate, smoke test), a results check, and an automatic rollback on failure.
7. When the repository variable `EKS_SERVES_SITE` is `on`, the job `eks` calls `eks-lifecycle.yml` with
   `action: release` for the same commit (`:294-295`). It builds the images, renders the manifests and applies
   them, then checks the public names and the story list.

**Data carried.** A commit SHA to the host; the host's log and verdict back; image digests to the cluster.

**Place in the architecture.** The host always gets a commit first, and the pods second.

## 14. Reprovision or Deprovision (approval code): Terraform, host steps over SSM, recovery sets, final snapshot

**Purpose.** Take the whole stack down to near-zero cost and rebuild it, with proof at each step.

**Source and destination.** An operator dispatching a workflow, to both Terraform roots, the host, S3 and RDS.

**AWS services and components.** GitHub OIDC with a read role and a write role, S3 (Terraform state, recovery
sets, lifecycle state), Systems Manager, RDS snapshots, and every resource the two roots own.

**Steps.**
1. Only `workflow_dispatch` starts them. A preflight job plans with the read-only role and prints an approval
   code (`deprovision.yml:199-209`; `lifecycle.py digest`: a hash of exactly what the run will delete or create).
2. A second run in `execute` mode must present that code, from a login listed in `LIFECYCLE_OPERATORS`, in a
   protected environment.
3. Terraform runs through `deploy/ops/lifecycle/tf.sh`, which only applies a saved, checked plan.
4. Host steps run through SSM (`lifecycle.py:603`, `ssm-run`): `prepare`, `restore`, `deploy`, `verify`,
   `export`, `resume-service` (`deploy/ops/lifecycle/host/`).
5. **Deprovision:** export on the host (dumps proven by a restore, the data directory, `deploy/.env`, cron
   files) to `recovery/<stamp>/`; copy the lineage bucket beside it; take the final database snapshot; then
   delete the crawl root and the host.
6. **Reprovision:** rebuild the host and its address, restore the database from the final snapshot, restore the
   lineage objects, restore data and configuration with every table's rows counted against the export, deploy,
   and run the tests.

**Data carried.** Terraform plans and state, the recovery set, the lifecycle phase in `lifecycle/state.json`.

**Place in the architecture.** The phase file is what flow 13 reads. `platform=eks` hands over to the EKS
lifecycle workflow, and each side checks the other's phase before it acts.

## 15. Crawl-image and EKS lifecycle builds → ECR; the EKS stack stays up while it serves the site

**Purpose.** Publish the container images the fleets and the pods run.

**Source and destination.** Two workflows, to ECR, then to ECS tasks and EKS pods.

**AWS services and components.** GitHub OIDC, ECR, ECS, EKS.

**Steps.**
1. `crawl-image.yml` (manual) builds the worker image, or the render image with Chromium, and pushes it to
   `ih-crawl-worker-<env>` with a role that may only push there (`crawl-image.yml:136`, `:162`). It defaults to a
   dry run.
2. The EKS lifecycle builds `api` and `web` from the commit and pushes them to `ih-eks-prod/api` and
   `ih-eks-prod/web`, reusing an image already there (`eks-lifecycle.yml:397-422`). Those tags are immutable
   (`terraform/eks/storage.tf:13`).
3. ECS tasks pull by tag (`terraform/crawl/ecs.tf:46`). Fargate pulls the pods' images with the pod execution
   role (`terraform/eks/iam.tf:57-59`), by digest.

**The schedule.** The workflow has two monthly crons, a reprovision on the 1st and a deprovision on the 8th
(`eks-lifecycle.yml:57-59`). A scheduled run does nothing while `EKS_SCHEDULE` is unset or `off`, which is the
setting for a stack that serves the site.

**Data carried.** Container images.

**Place in the architecture.** The ECR repositories are in the persistent tier, so images survive a deprovision.

## 16. Article lineage: engines → SQS and S3 → ECS workers → RDS; archive → Glue, Athena

**Purpose.** Record every article's path and what each feature and API key was served, off the request path.

**Source and destination.** Every engine (the EC2 api, the EKS engine pods), to the lineage queue and bucket, to
the lineage workers, to the lineage tables in `catalogue`; old rows to S3 for Athena.

**AWS services and components.** SQS `ih-lineage-prod` and its dead-letter queue, S3 `ih-lineage-prod-<account>`,
the ECS service `lineage-worker` (2 to 8 tasks), RDS, the Glue database `ih_lineage_prod`, the Athena workgroup
`ih-lineage-prod`, IAM roles.

**Steps.**
1. With `RWE_LINEAGE_QUEUE` set, an engine packs what it recorded into a compressed batch about once a second
   (`examples/core/lineage_bus.py`). New answer bodies go to S3 first as one bundle under `bodies/`.
2. The batch goes to SQS (`lineage_bus.py:295`). If SQS refuses, it goes to the catalogue's own queue table; if
   that refuses, to `parked/` in the bucket (`:647`); only then to the sender's disk.
3. The pods send with a role that may only send messages and put objects under `bodies/`, `batches/` and
   `parked/` (`terraform/eks/lineage.tf:35`). The host's policy is `host_lineage_access`
   (`terraform/crawl/lineage.tf:787`). A deploy writes the queue into the host's `deploy/.env` when it can see it
   (`deploy/ops/_compose.sh:260-281`), which is why the host's arrow is dashed.
4. A worker takes up to ten batches, reads each body once, and writes counts, served items and events with the
   batch ids in one transaction (`examples/core/lineage_worker.py`; `store.py:8915`, `lineage_apply`). A batch
   delivered twice is applied once. After 5 receives a batch goes to the dead-letter queue.
5. One worker at a time, under a 5-second lease, counts the map's per-minute volumes into `volume_minutes`
   (`examples/core/volume_rollup.py`).
6. The retention cleanup writes rows it is about to delete to `archive/` as gzip JSON lines by day, then deletes
   exactly those rows (`examples/storage/lineage_archive.py`).
7. Glue tables read `archive/` by day through partition projection, with no crawler
   (`terraform/crawl/lineage.tf:279-510`). Athena queries them, capped at 10 GB scanned a query (`:526-534`).

**Data carried.** Batches: request counts, answers by digest, article events. In RDS: `article_events`,
`article_serving`, `feature_activity`, `lineage_batches`, `lineage_status`, `volume_minutes`.

**Place in the architecture.** This is what the Live System Map (flow 18) reads. The workers also carry flow 17.

## 17. Errors: the lineage queue; alarms, RDS events, alerts, host checks → SNS; stopped tasks → EventBridge

**Purpose.** Keep every failure, including the ones no process can record about itself, under the component it
belongs to, and tell the support team.

**Source and destination.** Every service and AWS itself, to the lineage workers, to `component_errors` in RDS,
to the support team's inbox.

**AWS services and components.** SQS (the lineage queue and `ih-ops-events-prod`), SNS `ih-ops-events-prod`,
EventBridge, RDS event subscriptions, the lineage workers, SES, Secrets Manager.

**Steps, application errors.**
1. Every process records exceptions, crashes and ERROR log lines (`examples/core/component_errors.py`).
2. With a lineage queue, they are sent as `errors` batches on that queue (`component_errors.py:168-174`). Every
   fleet task role has a send-only policy for it (`terraform/crawl/ops_events.tf:192`).

**Steps, what AWS reports.**
1. Every CloudWatch alarm names the ops events topic beside the operators' own
   (`terraform/crawl/cloudwatch.tf:77-78`; `eks.py:1257-1263`).
2. RDS events publish to it (`ops_events.tf:144`). So do Alertmanager and the host's `alert` function
   (`_compose.sh:639-652`).
3. An EventBridge rule sends each stopped ECS task (`ops_events.tf:120`). More rules send GuardDuty findings,
   sign-ins and audit changes (`terraform/crawl/security_events.tf`).
4. The queue subscribes to the topic (`ops_events.tf:113`).
5. The lineage workers read the queue (`examples/core/ops_events.py:317`) and keep each failure once, under the
   map's box for it. An alarm returning to OK is read and not kept.

**Delivery.** The workers email the support team through SES with their task role, from `@hidden-view.com` only
(`terraform/crawl/lineage.tf:760-764`). A CRITICAL error pages PagerDuty when its routing key is set
(`examples/ops/pager.py`).

**Data carried.** Error rows: component, kind, level, signature, message, occurrences. Redacted before they are
kept; no reader identifiers.

**Place in the architecture.** Flow 12 tells the operators. Flow 17 keeps the same events as records, draws them
on the map and emails the people who fix them.

## 18. Staff on map.hidden-view.com: ALB with Google sign-in → the Live System Map pod → RDS, read only

**Purpose.** Show staff the running system: volumes, errors, each article's journey.

**Source and destination.** Staff browsers, to the map's pods, to RDS and Athena.

**AWS services and components.** Route 53, the ALB's OIDC action, EKS (two `livemap` pods, one per zone), RDS
(the read replica when available), Athena, Glue, S3, CloudWatch.

**Steps.**
1. The Ingress's first rule sends `MAP_HOSTNAME` to the `livemap` Service (`ingress.yaml:47-56`).
2. The Service's annotations make the ALB sign each visitor in with Google before it forwards anything
   (`deploy/k8s/base/livemap.yaml:234-240`), with an 8-hour session.
3. The ALB adds the header `x-amzn-oidc-data`, a token it signs itself. The map checks the signature, the signer,
   the expiry, and that the email is on the ops console's staff lists, on every request
   (`docs/live-system-map/source/map_auth.py`). Only `/healthz` is open.
4. The map reads RDS as `hv_livemap`: SELECT only, sessions read-only by default
   (`examples/storage/livemap_reader.py:88`). The lineage workers keep that role in step with its secret.
5. For a window older than the database keeps, it asks Athena and adds the archive's counts
   (`docs/live-system-map/source/athena_history.py`), with its own role (`terraform/eks/livemap.tf:27`).
6. It publishes each stage's latency to CloudWatch, and sends its own errors on the lineage queue.

**Data carried.** Read-only SQL results, Athena query results, the signed identity header.

**Place in the architecture.** The map is a reader of flows 16 and 17. It can change nothing.

## 19. CI jobs on EC2 runners in a CI account of their own (built, not applied)

**Purpose.** Run CI on throwaway machines in an AWS account that holds nothing else.

**Source and destination.** Queued GitHub Actions jobs, to EC2 runners started for them.

**AWS services and components.** A separate AWS account, Lambda, EventBridge, EC2 (launch template, spot first),
a VPC without NAT, Secrets Manager, Budgets.

**Steps, as built.**
1. `ci.yml` sends a job to the fleet's label only while the repository variable `CI_EC2_RUNS_ON` names it
   (`ci.yml:39`). Otherwise jobs run on GitHub's runners.
2. Every minute an EventBridge schedule runs the Lambda scaler
   (`terraform/ci-runners/scaler.tf:159`, `:198`).
3. The scaler reaps machines past their lifetime, starts one machine per queued job with a just-in-time runner
   registration, up to 8 live machines, and tidies dead registrations (`scaler/scaler.py`).
4. Each machine runs one job and is terminated. It has no IAM role and no inbound port
   (`terraform/ci-runners/runners.tf:15`).
5. The GitHub App's private key is read from Secrets Manager.

**Data carried.** Job metadata from GitHub's API, a one-job registration token to the machine.

**Place in the architecture.** Outside the production account by construction: the provider refuses the
production account's id (`terraform/ci-runners/providers.tf:11`, `variables.tf:26`). Nothing of it has been applied, so
every tile is dashed.
