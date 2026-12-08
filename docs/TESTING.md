# Testing Strategy and Verification Record

This document describes the test layers and separates recorded live evidence from checks that have not been supplied or executed.

## Test layers

| Layer | Location | What it covers |
|---|---|---|
| Unit | `tests/unit/`, root `tests/test_*.py` | Validation, auth, services, cache policy, rate limits, metrics, logging, scripts, and configuration |
| Contract | `tests/contract/` | Response models, error envelopes, authentication requirements and UI/API route agreement. CI also checks generated OpenAPI freshness. |
| Integration | `tests/integration/` | Real Neo4j and Redis constraints, Cypher, transactions, caching, auth, friendship, and ingestion |
| End-to-end | `tests/e2e/` | Full Compose and browser journey through Playwright |
| Script/config | `tests/test_deploy_script.py`, `tests/test_caddy_config.py`, `tests/test_dockerfile.py` | Shell behavior, Caddy/Compose boundaries, and container construction |

## Recorded verification

| Scope | Result | Evidence |
|---|---|---|
| Unit/contract suite | PASS | 177 passed, 1 skipped in the recorded Phase 14 run |
| Neo4j/Redis integration suite | PASS | 36 passed, 1 skipped against live Neo4j 5.12.0 and Redis 7 |
| Deployment script suite | PASS | 8 passed |
| Dockerfile quality | PASS | 1 passed |
| Later local suite | Separate run | 200 passed, 38 skipped, 10 subtests passed |
| Backup/restore | PASS | Offline dump and restore executed; graph counts preserved |
| Deployment rollback | PASS | Previous image restored and readiness recovered after a simulated upgrade failure |
| Redis outage | PASS | Redis reported degraded; login/registration failed closed and pathfinding bypassed Redis |
| Neo4j outage | PASS | Readiness returned HTTP 503 and recovery restored healthy status |
| Container restart/persistence | PASS | Graph records and constraints remained after container recreation |
| Corrupt dataset ingestion | PASS | SHA-256 rejection occurred before schema, graph, or cache mutation |
| Dependency audit | PASS | `pip-audit -r requirements.txt` recorded zero known runtime vulnerabilities |
| Secret scan | PASS | `detect-secrets` baseline pass for tracked files |
| Container image audit | PASS/REMEDIATED | Docker Scout recorded 0 critical and 0 PyPI CVEs after remediation; upstream OS high CVEs remained |
| AWS demonstration | PASS/HISTORICAL | EC2/Caddy/HTTPS/CloudWatch/Prometheus/Grafana deployment returned healthy while running |

Treat each row as its own historical verification. Integration fixtures clear a dedicated test graph and Redis database. Missing services skip integration tests locally and fail them with `REQUIRE_INTEGRATION=1`. Other skip gates check for Bash, Docker or Playwright. The supplied summaries lack per-test skip reports, so exact attribution for all 38 skips is unavailable.

## Remote continuous integration

On 21 November 2026, a push to main completed all seven jobs in `ci.yml`. GitHub records a passing Chromium smoke step against the Compose stack. The browser journey exercises registration, search, friendship creation, path rendering and safe display of a hostile name. The image job builds without publishing. The separate manual AWS workflow uploads a tagged release archive to S3. [CI run 20](https://github.com/vivek-pippalla/social-network-pathfinding/actions/runs/44915352635) · [Workflow](../.github/workflows/ci.yml) · [Browser test](../tests/e2e/test_smoke.py)

| Job | Recorded duration | Outcome |
|---|---:|---|
| Lint | 40 s | Passed |
| Unit | 38 s | Passed |
| Integration | 1 min 18 s | Passed |
| Contract | 31 s | Passed |
| E2E | 2 min 11 s | Passed |
| Security | 37 s | Passed |
| Image | 18 s | Passed |

The operator recorded 2 min 15 s elapsed for the workflow. Job durations above come from the supplied timing record. It labels the hardening merge PR #20. Local history identifies the merge as PR #2, and GitHub identifies #20 as a workflow run. The screenshot collection contains no Actions view. Branch-protection settings were outside this verification.

The unit job gates service and repository coverage against the [recorded baselines](../.github/coverage-baseline.json). The integration suite exercises real transactions for account creation, uniqueness, concurrent friendships, cache invalidation and path queries. Recommendation tests cover exclusions, distinct mutual counts and ordering.

## Path correctness

The real-service test seeds Python's random generator with 20261103, builds 200 undirected graphs of 2–10 vertices (edge probability sampled from 0.08–0.65), and samples one ordered pair per graph. It compares the service to an independent bounded Python BFS for reachability and hop count, then verifies endpoints and adjacency. Neo4j executes the production traversal. [Oracle test](../tests/integration/test_pathfinding.py)

## AWS pathfinding benchmark

On 2 December 2026 the EC2 host made authenticated HTTPS requests to `GET /api/v1/path/0/4038`. The benchmark client reported Linux 7.0.0-1017-aws x86_64, glibc 2.39 and Python 3.12.3. Reported settings were localhost:7687, max depth 6 and query timeout 5 seconds. Neo4j version, heap and page-cache settings were not supplied to the client.

| End-to-end measurement | Result |
|---|---:|
| Initial request (one sample) | 173.34 ms |
| Repeated requests | 30 sequential |
| Total path requests | 31 (one initial plus 30 repeats) |
| Repeated p50 | 13.19 ms |
| Repeated p95 | 19.90 ms |
| Initial divided by repeated median | 13.14× |
| Reduction relative to initial | 92.39% |

The initial p50 and p95 coincide because there was one observation. Database and Redis cache states were uncontrolled. The sample covers one pair without concurrency or a Redis-disabled comparison. It establishes neither maximum throughput nor an isolated cache speedup.

Separately, the supplied API log record shows HTTP 200 for this route, a Neo4j shortest-path query on the initial request, **147.805 ms** initial application duration and approximately **5.36–13.84 ms** on subsequent logged requests. The client also measures transport and proxy overhead. The inspected metrics response had HELP/TYPE declarations for `path_cache_operations_total` and `path_request_duration_seconds` without samples. No hit count or ratio can be recovered from that response.

To reproduce against a running, ingested deployment, set `ACCESS_TOKEN` privately to a valid bearer token and `BASE_URL` to the reachable origin, then run:

```sh
python benchmarks/bench_paths.py --base-url "$BASE_URL" --start 0 --end 4038 --iterations 30
```

The supplied December benchmark output and log excerpt are the timing sources. The November UI and monitoring images depict separate sessions.

## Ten representative dataset pairs

These earlier examples were checked against the checksum-matched archive during the documentation audit. Each listed edge exists and each hop count equals the shortest distance in the original undirected graph.

| Pair | Hops | Verified path |
|---|---:|---|
| 0 -> 107 | 1 | `0 -> 107` |
| 0 -> 348 | 2 | `0 -> 34 -> 348` |
| 0 -> 686 | 5 | `0 -> 171 -> 1684 -> 860 -> 698 -> 686` |
| 0 -> 1912 | 2 | `0 -> 58 -> 1912` |
| 0 -> 3437 | 3 | `0 -> 107 -> 1085 -> 3437` |
| 107 -> 348 | 1 | `107 -> 348` |
| 107 -> 1912 | 2 | `107 -> 58 -> 1912` |
| 348 -> 686 | 4 | `348 -> 567 -> 3437 -> 698 -> 686` |
| 686 -> 1912 | 5 | `686 -> 698 -> 860 -> 1684 -> 58 -> 1912` |
| 1912 -> 3437 | 3 | `1912 -> 428 -> 567 -> 3437` |

## Reliability evidence

### Neo4j and Redis outages

- Stopping Neo4j made `/health/ready` return HTTP 503 until the service recovered.
- Stopping Redis made `/health/ready` report `redis: degraded` with HTTP 200.
- Login and registration failed closed when Redis was unavailable.
- Pathfinding continued by bypassing Redis cache operations and querying Neo4j.

### Container persistence

Recreating containers preserved graph records and constraints. The recorded live graph included the SNAP dataset plus registered application users and friendships.

### Backup and restore

The local offline dump and restore flow was executed. Node and relationship counts were preserved after restoration.

The AWS drill used a separate restore volume. Its checksum comparison, snapshot counts and size discrepancy are in the [AWS verification record](aws-deployment-demo.md#backup-and-isolated-restore).

![Operator summary of the isolated Neo4j restore test](../evidence/reviewed/restore.png)

The screenshot records the restored server accepting a Cypher read while the production database was preserved. These earlier recovery exercises were separate from the December benchmark.

## Standard test commands

```bash
pytest -q -m "not integration and not e2e"
pytest -q tests/contract
bash scripts/test-infra.sh up
REQUIRE_INTEGRATION=1 pytest -q -m integration
# With a disposable running application stack and Chromium installed
pytest -q -m e2e tests/e2e
ruff check app tests scripts benchmarks optional_integrations
ruff format --check app tests scripts benchmarks optional_integrations
python scripts/check_doc_links.py
python scripts/export_openapi.py --check
pip-audit -r requirements.txt
```
