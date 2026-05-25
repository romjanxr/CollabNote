# CollabNote — Phase 0 Infrastructure Requirements Document

> **Project:** CollabNote — A Hybrid, Scalable Collaborative Notes API  
> **Course:** FastAPI Basics Capstone · Backend Engineering with Python & AWS (Poridhi)  
> **Submitted by:** Romjan  

---

## Section A — Service Inventory

| Service | Docker Image | Port(s) | Role |
|---|---|---|---|
| PostgreSQL | `postgres:16` | `5432` | Relational store for user profiles and hashed passwords |
| MongoDB | `mongo:7` | `27017` | Document store for notes and activity logs |
| Redis | `redis:7-alpine` | `6379` | Cache layer for hot note reads with TTL-based invalidation |
| Kafka (KRaft) | `confluentinc/cp-kafka:7.6.0` | `9092` | Event bus for publishing and consuming activity stream events |
| Elasticsearch | `docker.elastic.co/elasticsearch/elasticsearch:8.11.1` | `9200` | Full-text search index for fuzzy note search with highlighted snippets |
| FastAPI Instance 1 | Custom build (`Dockerfile`) | `8001` | Primary application layer — REST endpoints and `/graphql` |
| FastAPI Instance 2 | Custom build (`Dockerfile`) | `8002` | Secondary application layer — round-robin peer behind Nginx |
| Nginx | `nginx:1.25-alpine` | `80` | Load balancer and reverse proxy distributing traffic across both FastAPI instances |
| Kafka Consumer | Custom build (`consumer/Dockerfile`) | — | Standalone background process consuming `collabnote_events` topic and writing to MongoDB `activity_logs` |

---

## Section B — Resource Estimate

| Service | Min RAM (MB) | Min CPU (cores) | Notes |
|---|---|---|---|
| PostgreSQL | 128 | 0.25 | Default `shared_buffers`; light workload for user profiles only |
| MongoDB | 128 | 0.25 | WiredTiger cache capped; stores notes and activity logs |
| Redis | 64 | 0.10 | `appendonly yes`; single-digit MB data at this scale |
| Kafka (KRaft) | 256 | 0.25 | Single broker in KRaft mode; no Zookeeper overhead |
| Elasticsearch | 512 | 0.50 | JVM flags `-Xms256m -Xmx256m` required to stay within VM limits |
| FastAPI Instance 1 | 128 | 0.25 | Single uvicorn worker; async I/O keeps footprint low |
| FastAPI Instance 2 | 128 | 0.25 | Identical to Instance 1 |
| Nginx | 32 | 0.10 | Alpine image; minimal footprint as a pure proxy |
| Kafka Consumer | 64 | 0.10 | Single Python process; no HTTP server overhead |
| OS + Docker overhead | 512 | 0.50 | Buffer for OS scheduler, Docker daemon, and inter-container networking |
| **TOTAL** | **~1952 MB (~2 GB)** | **~2.55 cores** | **Request VM with 4 GB RAM / 4 vCPU** |

> **Requested VM size:** 4 GB RAM, 4 vCPU  
> **Rationale:** The ~2 GB estimate leaves ~2 GB headroom for JVM GC spikes in Elasticsearch, Docker image layer caching, and burst traffic during test runs. Elasticsearch is the dominant consumer and its JVM heap is capped at 256 MB each direction to keep the full stack stable on a 4 GB VM.

---

## Section C — Data Model Summary

### PostgreSQL — `users` table (owned by FastAPI via SQLAlchemy + Alembic)

| Column | Type | Notes |
|---|---|---|
| `id` | `SERIAL PRIMARY KEY` | Auto-incrementing integer PK |
| `email` | `VARCHAR UNIQUE NOT NULL` | Login identifier |
| `username` | `VARCHAR UNIQUE NOT NULL` | Display name |
| `password_hash` | `VARCHAR NOT NULL` | bcrypt hash; plain-text password never stored |
| `created_at` | `TIMESTAMP` | UTC creation time, defaulted server-side |
| `is_active` | `BOOLEAN` | Added in second Alembic migration; demonstrates schema evolution |

### MongoDB — `notes` collection (owned by FastAPI via Motor)

| Field | Type | Notes |
|---|---|---|
| `_id` | `ObjectId` | MongoDB auto-generated document ID |
| `user_id` | `str` | String representation of the owning PostgreSQL user `id` |
| `title` | `str` | Note title; indexed in Elasticsearch |
| `content` | `str` | Rich-text body; indexed in Elasticsearch |
| `tags` | `[str]` | Array of tag strings; indexed in Elasticsearch |
| `created_at` | `datetime` | UTC creation timestamp |

### MongoDB — `activity_logs` collection (owned by Kafka Consumer)

| Field | Type | Notes |
|---|---|---|
| `_id` | `ObjectId` | Auto-generated |
| `event_type` | `str` | e.g. `user_signup`, `note_created`, `note_deleted` |
| `user_id` | `int` | PostgreSQL user ID of the actor |
| `resource_id` | `str \| null` | MongoDB ObjectId of the affected note, where applicable |
| `timestamp` | `str` | ISO 8601 UTC string |
| `metadata` | `dict` | Arbitrary context, e.g. `{"title": "My Note", "tags": ["api"]}` |

### Elasticsearch — `notes` index (written by FastAPI on note create/update/delete)

Mirrors the MongoDB `notes` collection fields (`title`, `content`, `tags`, `created_at`) to support fuzzy full-text search and highlighted snippet responses. The index is kept in sync via explicit index/update/delete calls in the note write path — it is not a replica of MongoDB.

---

## Section D — Endpoint Inventory

### Phase 1 — Auth, Users, and Notes

| Method | Path | Auth | Purpose |
|---|---|---|---|
| `POST` | `/auth/signup` | Public | Register a new user; store in PostgreSQL |
| `POST` | `/auth/login` | Public | Verify credentials; return JWT Bearer token |
| `GET` | `/profile` | Bearer | Return authenticated user's profile from PostgreSQL |
| `POST` | `/notes` | Bearer | Create a new note; store in MongoDB |
| `GET` | `/notes` | Bearer | List all notes belonging to the authenticated user |
| `GET` | `/notes/{id}` | Bearer | Fetch a single note by MongoDB ObjectId |
| `PUT` | `/notes/{id}` | Bearer | Update note fields; owner only |
| `DELETE` | `/notes/{id}` | Bearer | Delete a note; owner only |
| `GET` | `/users/{user_id}/notes` | Bearer | Hybrid: verify user in PostgreSQL, then fetch notes from MongoDB |

### Phase 2 — Search and Caching

| Method | Path | Auth | Purpose |
|---|---|---|---|
| `GET` | `/search?q={term}` | Optional | Fuzzy full-text search across notes via Elasticsearch with highlighted snippets |

*(Phase 2 also extends `POST`, `PUT`, `DELETE /notes` for Elasticsearch indexing and Redis cache invalidation.)*

### Phase 3 — Event Streaming

| Method | Path | Auth | Purpose |
|---|---|---|---|
| `GET` | `/activity` | Bearer | Return last 20 activity log entries for the authenticated user, sorted by timestamp descending |

### Phase 4 — GraphQL

| Type | Operation | Auth | Purpose |
|---|---|---|---|
| Query | `me` | Bearer | Return the authenticated user's profile |
| Query | `user(id: ID!)` | Bearer | Return a user by PostgreSQL ID |
| Query | `users` | Bearer | Return all users |
| Query | `note(id: ID!)` | Bearer | Return a single note by MongoDB ObjectId |
| Query | `notes` | Bearer | Return all notes for the authenticated user |
| Mutation | `createNote(title, content, tags)` | Bearer | Create a note (mirrors `POST /notes` including Elasticsearch + Kafka) |
| Mutation | `updateUser(id, username?, email?)` | Bearer | Update user profile in PostgreSQL |

### Phase 5 — Infrastructure

No new application endpoints. Phase 5 adds Nginx (port 80) in front of the two FastAPI instances and the GitHub Actions CI/CD pipeline.

---

## Section E — Architecture Decision Log (ADL)

### ADL-1: Notes stored in MongoDB rather than PostgreSQL

**Context:** Notes have a flexible, semi-structured shape — the `tags` field is a variable-length array, and `content` may later evolve to support nested block structures (similar to Notion). PostgreSQL can store arrays and JSONB, but schema changes to a growing notes table would require migrations that lock the table and slow writes at scale.

**Decision:** Store notes in MongoDB as documents, while keeping the strictly relational `users` table in PostgreSQL.

**Rationale:** MongoDB's document model is a natural fit for heterogeneous, write-heavy note data. Each document is self-contained, so adding a new optional field (e.g. `cover_image`, `pinned`) requires no migration. The hybrid architecture also provides a realistic learning exercise in combining relational and document stores — a pattern common in production systems at companies like Notion and Linear. PostgreSQL remains the source of truth for user identity and authentication because those guarantees (unique email, referential integrity) are exactly what a relational database is designed to enforce.

---

### ADL-2: Redis TTL set to 3600 seconds rather than indefinitely caching notes

**Context:** Note reads are cacheable, but notes can be updated or deleted at any time by the owner. An indefinite cache would serve stale data until the next cache invalidation event. However, even with explicit invalidation on `PUT` and `DELETE`, a crash or missed invalidation could leave stale data in Redis permanently.

**Decision:** Set `CACHE_TTL = 3600` seconds (configurable via environment variable) as a safety net on top of explicit key deletion on every write.

**Rationale:** Explicit invalidation handles the common case (owner edits or deletes a note). The TTL handles the edge case — if the API crashes mid-write after updating MongoDB but before deleting the Redis key, the worst outcome is serving a stale note for at most one hour rather than indefinitely. Making `CACHE_TTL` an environment variable means it can be tuned per environment: shorter in staging for faster feedback, longer in production for higher cache hit rates.

---

### ADL-3: Kafka consumer runs as a separate process rather than a FastAPI background task

**Context:** Activity events (signup, login, note CRUD) need to be written to MongoDB's `activity_logs` collection. The two obvious options are: (a) write to MongoDB directly inside the request handler, or (b) publish to Kafka and have a background consumer write asynchronously.

**Decision:** Use Kafka with a standalone consumer process (`consumer/consumer.py`) rather than a FastAPI `BackgroundTask` or in-process asyncio task.

**Rationale:** A FastAPI `BackgroundTask` runs in the same process as the API. If the activity log write is slow (MongoDB under load, network hiccup), it would hold references in the API process memory and could delay garbage collection. More critically, it does not survive an API crash — any queued tasks are lost. Kafka decouples the producer (FastAPI) from the consumer entirely: events are durably persisted in the broker, and the consumer can lag, crash, restart with `auto_offset_reset=earliest`, and catch up without losing a single event. Running the consumer as a separate Docker service also allows it to be scaled, redeployed, or debugged independently of the API — a key operational advantage in production systems.
