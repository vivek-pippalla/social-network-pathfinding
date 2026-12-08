# Database & Data Model Guide

This guide details the Neo4j graph model, constraints, indexes, Cypher query patterns, and Redis caching schemas used throughout the system.

---

## 1. Neo4j Graph Model

The graph database separates public social graph nodes from private credential storage so public graph projections omit credentials.

```mermaid
erDiagram
  Account |o--|| User : OWNS
  User }o--o{ User : CONNECTED

  Account {
    string email_normalized PK "Unique, lowercased, trimmed"
    string email "Display email"
    string password_hash "Argon2id hash"
    datetime created_at "Account creation timestamp"
  }

  User {
    string id PK "Unique string identifier"
    string name "Display name (1-100 chars)"
    string name_lower "Lowercased for search indexing"
    string source "'snap' (dataset) or 'app' (registered)"
    datetime created_at "User node creation timestamp"
  }
```

### 1.1 Node Labels & Properties

#### `(:User)`
Represents public persona and graph connectivity.
- `id` (`STRING`, **Unique**): Identifier used across all graph operations. For Stanford SNAP dataset nodes, IDs are numeric strings (`"0"` to `"4038"`). For web-registered accounts, IDs are 32-character hexadecimal UUIDs (`uuid4().hex`).
- `name` (`STRING`): Display name. Dataset users are seeded as `User_<id>` (e.g., `User_42`). Registered users supply their name on signup.
- `name_lower` (`STRING`): Lowercase copy of `name` utilized by text index search queries.
- `source` (`STRING`): Origin flag: `"snap"` for pre-ingested benchmark graph nodes, `"app"` for interactive user accounts.
- `created_at` (`DATETIME`): Creation timestamp set when the node is first created.

#### `(:Account)`
Represents private authentication credentials. Strictly decoupled from the public graph.
- `email_normalized` (`STRING`, **Unique**): Trimmed, lowercased email string.
- `email` (`STRING`): Email returned on the owner's profile. API registration trims and lowercases it before storage; original formatting is not preserved by that route.
- `password_hash` (`STRING`): Argon2id password hash generated with argon2-cffi defaults.
- `created_at` (`DATETIME`): UTC timestamp of account registration.

### 1.2 Relationship Types

#### `(:Account)-[:OWNS]->(:User)`
Directed ownership relationship. Registration creates an `Account`, `User`, and `OWNS` relationship atomically in one write transaction. The schema does not enforce ownership cardinality; the unique constraints below apply only to node properties.

#### `(:User)-[:CONNECTED]->(:User)`
Represents an undirected friendship connection between two users.
- **Canonical Direction Rule:** Application writes store relationships from the lexicographically smaller ID to the larger ID (`lo < hi`). The configured schema has no endpoint-pair uniqueness constraint. Canonical ordering and the application mutation path implement the single-edge convention; concurrency evidence is recorded in the integration suite.
- **Undirected Query Rule:** All traversal and path queries match undirected patterns: `(a:User)-[:CONNECTED]-(b:User)`.
- `created_at` (`DATETIME`): Added by the application friendship creation query. Imported SNAP edges have no timestamp property.

---

## 2. Schema Constraints & Indexes

Schema bootstrapping is idempotent and managed by `app/db/schema.py`:

```cypher
// Enforce unique node identity
CREATE CONSTRAINT user_id_unique IF NOT EXISTS
FOR (u:User) REQUIRE u.id IS UNIQUE;

// Enforce unique normalized email on credentials
CREATE CONSTRAINT account_email_unique IF NOT EXISTS
FOR (a:Account) REQUIRE a.email_normalized IS UNIQUE;

// Optimize partial-match name search
CREATE TEXT INDEX user_name_lower_text IF NOT EXISTS
FOR (u:User) ON (u.name_lower);
```

---

## 3. Core Cypher Query Shapes

Graph, user and ingestion repositories execute parameterized reads and writes in managed transactions with a configurable timeout (`NEO4J_QUERY_TIMEOUT_SECONDS=5` by default). Account repository and schema callbacks do not use this timeout wrapper. Registration creates both nodes and the ownership edge atomically. Ingestion commits batches independently.

### 3.1 Bounded Shortest Path
The depth limit is inserted as a validated positive integer literal in the current Cypher query syntax. Endpoint IDs are bound parameters:

```cypher
MATCH (a:User {id: $start_id}), (b:User {id: $end_id})
MATCH p = shortestPath((a)-[:CONNECTED*..6]-(b))
RETURN [n IN nodes(p) | {id: n.id, name: n.name}] AS path
```

### 3.2 Friend Recommendations (Triadic Closure)
Finds friends-of-friends not currently connected to the user, ranked by mutual friend count:

```cypher
MATCH (u:User {id: $user_id})-[:CONNECTED]-(f:User)-[:CONNECTED]-(candidate:User)
WHERE candidate <> u AND NOT (u)-[:CONNECTED]-(candidate)
RETURN candidate.id AS user_id, candidate.name AS name, count(DISTINCT f) AS mutual_friends
ORDER BY mutual_friends DESC, user_id ASC
SKIP $offset LIMIT $limit
```

![Suggested SNAP users with three mutual friends](../evidence/reviewed/suggestions.png)

The suggestions view displays mutual-friend counts and actions on each candidate.

### 3.3 Canonical Friendship Creation
Computes `lo, hi = sorted([user_a, user_b])` in Python before invoking Cypher:

```cypher
MATCH (lo:User {id: $lo_id}), (hi:User {id: $hi_id})
MERGE (lo)-[r:CONNECTED]->(hi)
ON CREATE SET r.created_at = datetime()
RETURN lo.id AS low_id, hi.id AS high_id
```

### 3.4 Canonical Friendship Removal
```cypher
MATCH (lo:User {id: $low_id}), (hi:User {id: $high_id})
OPTIONAL MATCH (lo)-[r:CONNECTED]-(hi)
WITH lo, hi, collect(r) AS relationships
FOREACH (relationship IN relationships | DELETE relationship)
RETURN lo.id AS low_id, hi.id AS high_id
```

### 3.5 Name Search
Uses `CONTAINS` on the indexed `name_lower` property. The index is provisioned; inspect the execution plan before claiming a particular query uses it:

```cypher
MATCH (u:User)
WHERE u.name_lower CONTAINS $q_lower
RETURN u.id AS id, u.name AS name, coalesce(u.source, 'snap') AS source
ORDER BY u.name ASC, u.id ASC
SKIP $offset LIMIT $limit
```

---

## 4. Redis Caching & Rate Limiting Schema

Redis acts purely as a volatile cache and rate limiting store. Losing Redis state never corrupts or loses graph data.

| Key Pattern | Type | TTL | Purpose |
|---|---|---|---|
| `graph:version` | `STRING` (Integer) | No TTL (Redis remains volatile) | Global integer counter incremented whenever graph topology mutates. A Redis restart may reset it; this is safe because old path entries are lost with the cache. |
| `path:v{V}:{lo}:{hi}` | `STRING` (JSON) | 300 seconds (5 min) | Validated JSON payload containing the shortest path stored in canonical `lo -> hi` direction. |
| `path:v{V}:{lo}:{hi}` (Negative) | `STRING` | 60 seconds (1 min) | Cached negative-path payload (`{"state": "not_found", "path": null}` via `CachedPathPayload`) indicating no reachable path within max depth. |
| `rate:login:ip:{ip}` | `STRING` (Integer) | 60 seconds | Atomic fixed-window rate limit counter (5 requests / min). |
| `rate:login:email:{ip}:{email_digest}` | `STRING` (Integer) | 60 seconds | Credential-stuffing protection counter (5 requests / min). `email_digest` is `sha256(normalized_email)`. |
| `rate:register:ip:{ip}` | `STRING` (Integer) | 60 seconds | Registration rate limit counter (5 requests / min). |
| `rate:search:ip:{ip}` | `STRING` (Integer) | 60 seconds | Name search query limit counter (30 requests / min). |

The JWT dependency verifies the subject in Neo4j. The path service then looks up both endpoint IDs in one read before consulting Redis. Unknown endpoints return 404. A self-path returns one node and zero hops without cache access.

### 4.1 Global Version Invalidation Flow
1. Query reads current global version: `V = GET graph:version` (defaults to `0` via `int(raw_version or 0)`).
2. Keys are generated using endpoints sorted lexicographically: `lo, hi = sorted([start, end])`.
3. If hit, the path array is reversed if the caller requested `hi -> lo`.
4. A missing or invalid payload falls back to the database traversal. The service writes the result with the version captured at lookup. A stored negative result returns `404 PATH_NOT_FOUND`. Redis errors are logged and counted, and cache write failures allow the database result to proceed.
5. After a committed edge addition, removal, or batch dataset ingestion, the application attempts `INCR graph:version`.
6. A successful bump makes previous versioned keys unreachable. If Redis is unavailable or the bump fails, stale entries may remain usable until their TTL expires. Cached paths include display names. A profile rename does not bump the graph version, so cached names can also lag until expiry.

---

## 5. Dataset Ingestion & Backup Operations

The pinned SNAP archive contains 4,039 simulated users and 88,234 undirected connections. These users have no login by default. Registration creates a separate `Account` and `User`. New accounts and friendships change live totals. Neo4j persists the graph in its named data volume. See the [November snapshot](aws-deployment-demo.md#backup-and-isolated-restore) for counts including application data.

### 5.1 Dataset Pipeline (`app/cli.py ingest`)
- Downloads or reads local archive: `data/facebook_combined.txt.gz`.
- Validates SHA-256 digest (`125e84db872eeba443d270c70315c256b0af43a502fcfe51f50621166ad035d7`).
- Skips comments, empty lines, and filters out self-loops (`a == b`).
- Deduplicates canonically ordered edges across the complete input before batching.
- Writes user batches and then edge batches using parameterized `UNWIND` and `MERGE`. The default batch size is 2,000.
- Reports exact created counts from Neo4j `ResultSummary.counters`.
- Attempts a version bump when writes changed the graph, including after a partially completed load. An unchanged re-ingestion leaves the version alone.

### 5.2 Backup & Restore Procedures
- **Backup (`deploy/local/backup.sh`):** Executes offline database dump via `neo4j-admin database dump neo4j --to-path=/backups`.
- **Restore (`deploy/local/restore.sh <dump-file>`):** Prompts for confirmation, stops the API and Neo4j containers, loads the dump via `neo4j-admin database load neo4j --from-path=... --overwrite-destination=true`, and restarts services.
