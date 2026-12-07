# Implementation and verification status

The application runs as one FastAPI service with Neo4j and Redis. The most recent supplied execution record is the authenticated AWS benchmark on **2 December 2026**. The EC2 instance was subsequently stopped and retained.

| Area | Implemented behavior | Verification |
|---|---|---|
| Accounts and profiles | Argon2id, expiring HS256 tokens, normalized email, caller-owned profile updates, search | Auth and contract tests, remote browser journey |
| Social graph | Canonically stored friendships, undirected traversal, mutual-friend ranking, interactive path view | Real-service integration, 200 seeded BFS comparisons and [UI evidence](../evidence/README.md) |
| Storage | Checksum-verified additive ingestion, constraints, named Neo4j volume | Live graph, persistence drills and [isolated restore](aws-deployment-demo.md#backup-and-isolated-restore) |
| Redis | Versioned positive and negative path entries, TTLs, atomic rate limits | Cache tests and Redis outage drill |
| HTTP and operations | Validated schemas, request IDs, JSON access logs, liveness, readiness, private metrics | Public HTTPS and internal monitoring verified in the AWS session |
| Delivery | Docker Compose, Caddy, seven CI jobs, optional manual release packaging | [Successful GitHub run](https://github.com/vivek-pippalla/social-network-pathfinding/actions/runs/44915352635), explicit single-host deployment and rollback drills |
| Performance | Authenticated bounded path query | Initial 173.34 ms, repeated p50 13.19 ms and p95 19.90 ms over 30 sequential requests. Initial cache state uncontrolled. |

The [testing record](TESTING.md) keeps individual runs, limitations and security scan results. The [deployment record](aws-deployment-demo.md) distinguishes original dataset size, backup snapshot counts and observed operational measurements. Scaling limits, independent clean-machine reproduction, recurring backup execution and record-by-record restoration equivalence remain unverified.
