# 06 · High-level design (HLD)

For fresher roles, a solid understanding of components and your own project's architecture is often more useful than memorising large-scale solutions. Some companies go deeper, so six-month preparation should cover the complete foundation and practise multiple designs.

## Resources in the senior's suggested order

1. [Awesome System Design Resources](https://github.com/ashishps1/awesome-system-design-resources) — primary reading. Start with core concepts, networking, API, databases and caching; then work through the remaining architecture/reliability topics.
2. [System Design Interview – An Insider's Guide, Volume 1 by Alex Xu](https://blog.bytebytego.com/p/system-design-interview-books-volume) — read the opening chapters on scaling, estimation, interview framework and rate limiting first; with six months, continue the relevant case studies instead of stopping at the opening 3–4 chapters. Use a legitimate copy; this repo does not redistribute the book.
3. [System Design Interview Prep for Beginners (Full Course) — KodeKloud](https://youtu.be/oz5c88cO5P8) — the original advice particularly recommended this for common fresher-level questions. The title and link were verified; watch the full beginner course and practise its case-study approach.

## Topics

| Area | What to learn |
| --- | --- |
| Requirements | Functional/nonfunctional, constraints, throughput, latency, availability, storage, simple capacity estimates |
| Request path | DNS, HTTP/TLS, reverse proxy, API gateway concepts, load balancer, service and database |
| API/data modelling | REST, status codes, idempotency, schema, indexes, read/write patterns, pagination |
| Scaling | Vertical vs horizontal, stateless services, bottlenecks, connection pools, health checks |
| Caching | Cache-aside, TTL, invalidation, Redis, stale reads, stampede concept, CDN |
| Databases | SQL/NoSQL, replication, sharding, consistency, transaction boundaries, partitioning |
| Distributed fundamentals | CAP under partition, eventual consistency, replication lag, failure modes, network timeouts |
| Async work | Message queues, workers, event-driven flows, retries with backoff, duplicate delivery/idempotency |
| Architecture | Monolith vs microservices; modular monolith, service boundaries and deployment complexity |
| Reliability | Rate limiting, retries, timeouts, circuit breakers concept, observability, logs/metrics, graceful degradation |
| Security | Authentication/authorization, HTTPS, input validation, secrets, basic abuse controls |
| Optional depth | Consistent hashing, distributed IDs, search indexing, object storage, leader election concept |

## Case studies

| Design | Main questions to reason about |
| --- | --- |
| URL shortener | ID generation, collisions, redirects, datastore and cache |
| Rate limiter | Scope, fixed/sliding window or token bucket, concurrency limits, local vs shared state |
| Notification service | Channel routing, queues, retries, deduplication and user preferences |
| Key-value storage | Data placement, reads/writes, replication and consistency choices |
| Chat | Delivery, persistence, connections and offline users |
| News feed | Fan-out choices, pagination, cache and freshness |
| File sharing | Metadata/object storage, access controls, upload/download flow |
| Search autocomplete | Prefix queries, ranking, cache and updates |

Practise explaining the first three well, then the rest to increase breadth. Draw your own designs instead of memorising diagrams.

## Interview structure

- Clarify what the system must and must not do.
- Estimate a plausible workload with stated assumptions; calculate request/storage scale.
- Define APIs, data model and main request paths.
- Draw a minimal architecture and trace a successful request.
- Identify bottlenecks before adding infrastructure.
- Discuss failure cases, freshness/consistency, security, operational cost and trade-offs.
- Summarise what you would build first and what you would add only when needed.

## Project architecture defence

For each project, draw an actual diagram first, then a hypothetical scaled version. Know why your framework/data store is appropriate; how auth and request flow work; how data is stored and indexed; how failures are detected; what happens if traffic grows; and which components you did **not** implement. Do not pretend a hypothetical feature exists.

Completion: design a URL shortener end-to-end, perform at least two HLD mocks, and describe your own project architecture under follow-up questions without reading the repository.
