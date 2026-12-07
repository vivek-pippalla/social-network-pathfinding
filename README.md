# Social Network Pathfinding Engine

How many friendships connect two people, and whom might they already know? This FastAPI backend and browser application answer both questions on the Stanford SNAP Facebook combined graph. The original dataset has **4,039 simulated users and 88,234 undirected connections**. Registration adds a private login account and a new graph user. Friendships can change the graph after ingestion.

![Six-hop path between graph users 40 and 4000](evidence/reviewed/path.png)

The interface shows each person on the route. The Fresh result label describes this lookup. The AWS timing experiment used a different pair.

## How it works

```mermaid
flowchart LR
    Browser --> API[FastAPI routers]
    API --> Services[Auth and graph services]
    Services --> Repos[Neo4j repositories]
    Repos --> Graph[(Neo4j)]
    Services --> Redis[(Redis)]
```

Python 3.11, FastAPI and Pydantic handle HTTP requests, validated inputs and public response shapes. Routers obtain the authenticated caller through a dependency. Services apply ownership rules, orchestrate graph reads and manage caching. Repositories execute parameterized Cypher in Neo4j transactions. One application serves both the API and the vanilla JavaScript interface with vendored vis-network.

Users can register, sign in, edit their own display name, search profiles, add or remove their own friendships, and list mutual friends. Neo4j finds a shortest path within the configured depth (six hops by default). Recommendations rank friends of friends by distinct mutual connections. Redis stores versioned positive and negative path results and enforces rate limits. A cache hit saves the traversal. Neo4j still verifies the authenticated subject and both endpoints.

## Recorded results

| Verification | Observation |
|---|---|
| AWS pathfinding, 2 December 2026 | **173.34 ms** for the initial HTTPS request, then **13.19 ms p50** and **19.90 ms p95** over 30 sequential repeats for users 0 and 4038. Initial cache state was uncontrolled. This one-pair benchmark does not isolate Redis or measure concurrent throughput. |
| GitHub Actions, 21 November 2026 | All seven jobs passed, including real-service integration and a Chromium browser smoke journey. [CI run 20](https://github.com/vivek-pippalla/social-network-pathfinding/actions/runs/44915352635) |
| Recovery, 21 November 2026 | An S3 download matched the local dump checksum in the operator's integrity check. An isolated Neo4j restore matched all three production counts. [Backup evidence and size reconciliation](docs/aws-deployment-demo.md#backup-and-isolated-restore) |
| Reliability | Recorded drills covered Redis degradation, Neo4j readiness failure and recovery, persistence across container recreation, and rollback to the prior API image. [Testing record](docs/TESTING.md) |

## Deployment and operations

The single-host AWS demonstration ran on EC2 in Sydney with Docker Compose, Caddy HTTPS, Neo4j, Redis, IAM role-based access, S3 backups and CloudWatch container logs. Prometheus scraped internal metrics and Grafana displayed service health and latency. The operator reported Amazon ECR as the image registry. The current CI image job builds locally, and the manual release workflow packages tagged source to S3. **The instance was stopped after final verification and the application is offline.** It remains available to the operator for a future restart.

Passwords use Argon2id. Protected routes require a signed, expiring JWT. Redis failure degrades readiness and permits pathfinding to continue, while login and registration fail closed. Neo4j failure makes readiness return 503. The deployment has a single host and database with planned downtime for physical backups.

## Run locally

From a fresh checkout with Docker Engine and Compose v2, copy `.env.example` to `.env`. Set independent random values for `SECRET_KEY`, `NEO4J_PASSWORD` and `REDIS_PASSWORD`. Use at least 32 characters for the signing key. Keep an existing configured environment file if present.

```sh
docker compose config -q
docker compose up -d --build
curl -fsS http://127.0.0.1:5000/health/ready
docker compose run --rm api python -m app.cli ingest
```

Open `http://127.0.0.1:5000/`, register an account and try a path from `0` to `4038`. Ingestion verifies the archive checksum before changing Neo4j. The development override binds host ports to loopback. For an authenticated command-line query, submit the OAuth2 login form and supply the resulting token as a bearer credential. [API reference](docs/API.md)

## Documentation

| For | Guide |
|---|---|
| Graph model, queries, cache and ingestion | [Database](docs/DATABASE.md) |
| Routes, schemas, limits and errors | [API](docs/API.md) · [OpenAPI](docs/openapi.json) |
| Development environment and quality checks | [Development](docs/DEVELOPMENT.md) · [Security](SECURITY.md) |
| Tests, CI, failure drills and AWS latency | [Verification](docs/TESTING.md) |
| Compose, rollback and local backups | [Deployment](docs/DEPLOYMENT.md) · [Local runbook](deploy/local/README.md) |
| AWS restart, monitoring and recovery | [Operator runbook](deploy/aws/README.md) · [Deployment record](docs/aws-deployment-demo.md) |
| Implementation and visual evidence | [Status](docs/IMPLEMENTATION_STATUS.md) · [Screenshot index](evidence/README.md) |
