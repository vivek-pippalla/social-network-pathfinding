# Evidence index

All 37 original screenshots were visually reviewed. Nine reviewed PNG copies are available below. Six are cropped to the relevant application or operational output. Three reproduce complete operator summary panels. Originals are retained locally under their original filenames. Dates in the deployment and recovery records come from the supplied session record or visible output. The two UI captures have no independently visible execution date.

| Evidence | Category | What it verifies | Related documentation |
|---|---|---|---|
| [Six-hop path](reviewed/path.png) | Application | The web interface shows the ordered path from 40 to 4000 and labels it fresh. | [Overview](../README.md) |
| [Suggestions](reviewed/suggestions.png) | Application | The UI displays candidates and their mutual-friend counts. | [Graph model](../docs/DATABASE.md) |
| [Compose startup](reviewed/compose-health.png) | Deployment | Redis, Neo4j and API reported healthy as Caddy started. | [AWS record](../docs/aws-deployment-demo.md) |
| [Processed data](reviewed/dump-processed.png) | Backup | The 21 November summary labels 261.7 MiB as processed by the dump operation. | [Size reconciliation](../docs/aws-deployment-demo.md#backup-and-isolated-restore) |
| [Host file listing](reviewed/dump-listing.png) | Backup | The named dump is listed as 4.5M alongside its checksum sidecar. | [Size reconciliation](../docs/aws-deployment-demo.md#backup-and-isolated-restore) |
| [Digest comparison](reviewed/digest.png) | Backup | Operator summary records matching local and downloaded SHA-256 values. | [Backup verification](../docs/aws-deployment-demo.md#backup-and-isolated-restore) |
| [Isolated restore](reviewed/restore.png) | Reliability | Operator summary records the separate volume, temporary server and Cypher read. | [Reliability](../docs/TESTING.md) |
| [Database counts](reviewed/counts.png) | Database | Operator summary compares all three production and restored counts. | [Restore results](../docs/aws-deployment-demo.md#backup-and-isolated-restore) |
| [Requests per minute](reviewed/request-counts.png) | Monitoring | Logs Insights displayed minute buckets for the 21 November request stream. | [Monitoring](../docs/aws-deployment-demo.md#monitoring) |

## Original capture inventory

The identifiers below are the time suffixes in the local filenames. They identify files without assigning events a date from filenames. All original file hashes were distinct. Multiple captures of the same operation provide overlapping evidence.

| Original | Visual content and selection |
|---|---|
| 170335, 170346, 170404 (20 November filenames) | Suggestions and path were selected. The friends/search view includes a registered profile identifier and remains private. |
| 105841 | Compose flags containers healthy and HTTPS returns 200. Only startup rows retained because the shell shows host addresses. |
| 110114 | CLI environment, caller identity and container listings expose account, role and host details. Excluded. |
| 110915, 111220 | Backup summary includes a bucket path, so only the processed-size panel is used. The second panel compares digests. |
| 111427, 112427, Reconstruction Plan Review | Baseline panel shows 4,043 nodes and volume names. The selected restore and comparison panels give fuller context. |
| 170839 | Shell status includes host addresses, health, merge text and backup listing. Only the two file rows are used. |
| 170939 | EC2 console shows instance state, type, addresses and identifiers. Excluded. |
| 171021, 171115, 171142 | Two near-identical IAM role views and a policy editor identify account resources. Excluded. |
| 171226, 171612, 180914 | S3 bucket, CloudWatch group with retention, and inbound rule editor. Resource names, rule identifiers or source addresses are visible. Excluded. |
| 182120, 182128, 182357 | Grafana editor and two Prometheus views show HTTP series and a rate chart. Browser context and overlapping, time-specific panels omitted. |
| 183329, 183627, 183704, 183712 | Grafana editor/dashboard and Prometheus rate, cache and HTTP counter panels overlap earlier views. These November series cannot measure December cache activity. |
| 184418 | HTTPS health headers show host and request details. The operator record and cropped startup evidence cover the check. |
| 184446, 184740 | Completed shutdown-events query and idle Live Tail. The idle view alone does not demonstrate log delivery. |
| 190548, 190743, 190851 | Two overlapping live log streams and a group detail view show request, address or account identifiers. Excluded. |
| 191830, 192003, 192243 | Query editor without results and two overlapping request-count views. Only the result portion of 192003 is used. |
| 192403, 193018 | Most-used routes and path-activity queries. These historical aggregations include monitoring traffic and precede the benchmark. |
| 193455 | Budget console with billing details and personal email. Excluded. |

The collection contains no Actions screenshot, December benchmark output image, or dedicated Redis/Neo4j outage screenshot. The [testing record](../docs/TESTING.md) cites the remote CI result and identifies the operator-supplied timing and drill records.
