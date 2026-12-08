# AWS deployment verification

The operator verified a single Sydney EC2 instance (`graph-project-server`, `m7i-flex.large`, Ubuntu 24.04). Docker Compose ran Caddy, FastAPI, Neo4j and Redis. The operator recorded ECR as the registry. The captured Compose listing shows a local API image tag. Registry provenance requires the image digest or publishing record.

HTTPS served application traffic. Both `/health` and `/health/ready` returned 200, Neo4j and Redis reported healthy, and Caddy blocked public `/metrics` while internal scraping worked. The operator stopped the instance after the 2 December benchmark. Its public IP may change on restart. [Restart and hostname procedure](../deploy/aws/README.md#2-resume-the-stopped-instance)

![Compose startup status for the graph application](../evidence/reviewed/compose-health.png)

The startup output shows Redis, Neo4j and API health and the Caddy container starting. The operator separately verified Caddy health and public HTTPS.

## Monitoring

Current-source qualification (8 December review): the runtime defaults to two Uvicorn worker processes, but the metric setup has no explicit Prometheus multiprocess aggregation. A scrape can therefore observe one worker's registry. This is a possible contributor to incomplete samples, not a reproduced explanation of the December observation.

Docker's non-blocking `awslogs` driver delivered API, Caddy, Neo4j and Redis streams to CloudWatch using the instance role. The CloudWatch Agent was unnecessary for these container logs. The November console capture shows one-week retention. Historical events may have expired. The API emits timestamped JSON access events with log level, request ID, method, route, status and duration in milliseconds. Live Tail and Logs Insights displayed request and infrastructure events.

![CloudWatch requests aggregated by minute on 21 November](../evidence/reviewed/request-counts.png)

This historical count includes health probes and metrics scrapes alongside user traffic. Saved analyses covered request count per minute, average duration, status, popular routes and path activity. [Query examples](../deploy/aws/README.md#4-cloudwatch-logs-and-queries)

Prometheus scraped itself and `api:5000/metrics` every 15 seconds. Both targets were UP. Grafana reported its database healthy and served the provisioned Social Network API Observability dashboard. The monitoring profile binds both UIs to loopback for access through SSH tunnels. HTTP counters and duration histograms support traffic, status-class and latency panels. Application instrumentation also records Neo4j operation duration, path-cache outcomes, path-service duration, friendship mutations, auth failures and rate-limit rejections. The provisioned panels query request rate, HTTP 5xx percentage, HTTP p50/p95/p99 latency, path-cache hit ratio and per-operation Neo4j p95. The December metrics inspection yielded no cache samples from which to calculate a ratio. [Dashboard queries](../monitoring/grafana/dashboards/sample-dashboard.json)

## Backup and isolated restore

On 21 November 2026, the operator uploaded `backups/20261121T053645Z/neo4j-20261121T053645Z-39731.dump` to S3, independently downloaded it, compared hashes and loaded the dump into a separate Docker volume using Neo4j 5.12.0. A temporary Neo4j server accepted Cypher reads against the restored graph.

| Snapshot measurement | Production | Restored |
|---|---:|---:|
| Total nodes | 4,043 | 4,043 |
| Total relationships | 88,242 | 88,242 |
| SNAP users | 4,039 | 4,039 |

![Live and restored graph counts compared across three measures](../evidence/reviewed/counts.png)

These counts include the mutable application graph. They establish aggregate agreement. The operator removed the temporary container and volume, preserved the production volume and verified API, database, Redis and Caddy health after the drill.

**Size reconciliation.** The supplied notes call 261.7 MiB the dump size. The summary explicitly labels it as data *processed* by the dump operation. The host listing reports `4.5M` for the named dump. The exact S3 object length in bytes was unavailable. [Processed size](../evidence/reviewed/dump-processed.png) · [File listing](../evidence/reviewed/dump-listing.png)

The operator compared the local file and independent S3 download. Both displayed SHA-256 `d0b5335f59b35a6fc25f84538bc5a9374b3cf22c5e1ce88998cd77548cdea996`, consistent with the supplied notes. This audit reviewed the comparison screenshot. The original November dump was unavailable for a new hash calculation.

[Integrity comparison](../evidence/reviewed/digest.png) · [Isolated restore summary](../evidence/reviewed/restore.png) · [Operational scripts and target selection](../deploy/aws/README.md#6-operational-scripts-and-data-safety)
