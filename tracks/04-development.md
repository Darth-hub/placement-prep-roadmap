# 04 · Development: minimum practical syllabus

This is the senior's seven-module checklist, expanded into a learning and implementation path for a six-month timeline. Use JavaScript/Node.js/Express as the default backend learning stack. You may choose an equivalent stack, but must be able to explain and implement the same concepts.

## Before Module 1: foundations

- [ ] Git: clone, status, add/commit, branching, merge, pull/push, resolving conflicts; meaningful commit messages.
- [ ] Terminal, file paths, environment variables, package manager, dependency management and a basic debugger.
- [ ] JS: scope, let/const, types, objects, arrays, functions, closures, modules, errors, JSON.
- [ ] HTML/CSS: semantic structure, forms, basic responsive layout; browser devtools and accessibility basics.

Resources: [Git book](https://git-scm.com/book/en/v2), [MDN Learn](https://developer.mozilla.org/en-US/docs/Learn_web_development).

## Module 1 — JavaScript async

- [ ] Callbacks and callback hell; recognise and refactor nested callbacks.
- [ ] Promises: pending/fulfilled/rejected, then/catch/finally, promise chaining.
- [ ] Promise.all(): ordering and fast rejection; it does not cancel remaining operations.
- [ ] Promise.allSettled(): conceptually distinguish all outcomes from all-success requirements.
- [ ] Promise.race(): first settlement; know a timeout wrapper does not automatically cancel underlying work.
- [ ] Event loop: stack, tasks and microtasks; distinguish browser and Node-specific details.
- [ ] Async/await, sequential vs concurrent I/O, rejected promises, error handling.

**Build:** fetch from two mock sources; implement sequential and concurrent flows, handle one failure, and compare elapsed time. Predict execution order in a snippet with a promise and timer.

**Learn:** [MDN promises](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS/Promises), [execution model](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model).

## Module 2 — REST APIs

- [ ] What is an API; client/server contracts and JSON.
- [ ] HTTP methods: GET, POST, PUT, PATCH, DELETE; safety, idempotency, semantics.
- [ ] HTTP status codes: 200, 201, 204, 400, 401, 403, 404, 409, 429, 500, 503.
- [ ] Request/response: headers, body, cookies, content type.
- [ ] URL/path parameters vs query parameters.
- [ ] Build a basic Express server with routing.
- [ ] Middleware in Express: order, validation, logging, authentication.
- [ ] REST principles: resource naming, statelessness, request representation, consistent responses.
- [ ] Error handling: async failures, centralized handlers, safe client messages.
- [ ] Pagination, sorting, filtering, API documentation, validation and integration tests.

**Build:** task CRUD API. Implement list filtering, validation, correct status codes, a consistent error format and a test for each endpoint. Demonstrate through curl or an API client.

**Learn:** [Express](https://expressjs.com/), [middleware](https://expressjs.com/guide/using-middleware/), [error handling](https://expressjs.com/guide/error-handling/), [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP).

## Module 3 — Databases: SQL

- [ ] Databases, tables, rows, columns, schema and constraints.
- [ ] CRUD queries: SELECT, INSERT, UPDATE, DELETE.
- [ ] WHERE, ORDER BY, LIMIT.
- [ ] INNER, LEFT, RIGHT, FULL JOIN.
- [ ] COUNT, SUM, AVG, GROUP BY, HAVING; NULL handling.
- [ ] Indexes: query plans, read/write trade-offs.
- [ ] Normalisation: 1NF, 2NF, 3NF.
- [ ] Transactions and ACID; rollback, isolation and concurrency basics.
- [ ] SQL vs NoSQL: when to choose either (bridge to Module 4).
- [ ] Parameterized queries, primary/foreign keys, migrations and connection pooling.

**Build:** persist the task service in PostgreSQL, add users and relationships, enforce constraints, test rollback and profile a query before/after an index.

**Learn:** [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html); see [DBMS](03-core-cs.md#dbms).

## Module 4 — Databases: NoSQL

- [ ] What NoSQL is and why different data models exist.
- [ ] Document, key-value, wide-column and graph databases.
- [ ] MongoDB: documents, collections, flexible schema and validation.
- [ ] MongoDB CRUD operations, filtering and basic aggregation.
- [ ] Indexes in MongoDB.
- [ ] SQL vs NoSQL trade-offs, access patterns, embedding vs referencing.
- [ ] CAP theorem: the consistency/availability trade-off when a network partition occurs; not a generic “choose any two at all times” rule.

**Build:** create a MongoDB version of one feature; compare the schema, queries, consistency and operational complexity to SQL. Do not add a second database to your final project without a reason.

**Learn:** [MongoDB getting started](https://www.mongodb.com/docs/manual/tutorial/getting-started/), [system design resources](https://github.com/ashishps1/awesome-system-design-resources).

## Module 5 — Authentication & security

- [ ] Authentication vs authorization; enforce access on the server.
- [ ] Sessions vs cookies: session identifiers, expiry, revocation and cookie attributes.
- [ ] JWT tokens: structure, signatures, claims, expiration and storage trade-offs. A signed JWT is not automatically encrypted. Avoid a universal storage rule; choose based on threat model.
- [ ] Password hashing: use a vetted password-hashing library (e.g., bcrypt with appropriate settings or Argon2id); salting; never store plaintext.
- [ ] SQL injection: use parameterized queries and least privilege.
- [ ] XSS: safe output handling; avoid unsafe DOM/HTML insertion; defence in depth.
- [ ] CSRF: appropriate SameSite cookies, CSRF tokens and origin checks for cookie-authenticated state changes.
- [ ] HTTP vs HTTPS, TLS fundamentals.
- [ ] Secret management, CORS vs authorization, rate limiting, validation and safe error messages.
- [ ] Test both authenticated and unauthorized paths; do not log sensitive credentials.

**Build:** secure the task API with signup/login/logout and owner-only task access. Demonstrate that a second test user cannot read or modify another's data. Test invalid input, expiration and protected routes against your own local app.

**Learn:** [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/). Keep dependencies updated and consult current official security guidance before deployment.

## Module 6 — OS & networking concepts

- [ ] Processes vs threads; thread safety.
- [ ] Deadlocks: necessary conditions, prevention, detection/avoidance.
- [ ] Memory management basics, virtual memory, stack/heap.
- [ ] HTTP vs HTTPS.
- [ ] DNS resolution and caching.
- [ ] TCP vs UDP.
- [ ] TCP/IP model.
- [ ] How a request travels from browser to server and back.
- [ ] Connections, timeouts, retry policies, network failure handling.

**Build:** trace one project API request using devtools, curl and logs; identify how slow or failed database calls affect the client. Practise a synchronized queue in your primary language.

**Learn:** [core CS labs](03-core-cs.md).

## Module 7 — System design basics

- [ ] Scalability: vertical vs horizontal scaling; bottlenecks and stateless services.
- [ ] Load balancing and health checks.
- [ ] Caching: locality, TTL, hits/misses, invalidation and stale data.
- [ ] Redis basics: key/value operations, expiry, use cases.
- [ ] CDN: edge delivery, cache behaviour and invalidation.
- [ ] Database sharding and replication; partition keys and lag.
- [ ] Monolith vs microservices; trade-offs; start simple.
- [ ] Message queues: asynchronous tasks, retries, duplicate handling, dead-letter concepts.
- [ ] Design a URL shortener end to end.
- [ ] Basic observability: structured logs, latency/errors, health endpoints and metrics.

**Build:** draw a high-level architecture for your app. Add one justified improvement (pagination, indexing, cache or background worker), measure a baseline and explain the trade-offs.

**Learn:** [Redis documentation](https://redis.io/docs/latest/), [system design resources](https://github.com/ashishps1/awesome-system-design-resources), [HLD track](06-high-level-design.md).

## Frontend, testing and deployment (essential supporting skills)

A backend-only role need not require advanced UI work, but a project should have a usable interface or clear API demo.

- [ ] HTML/CSS/JS; optionally React: component design, state, props, hooks, forms, list rendering.
- [ ] API integration, loading/empty/error states, stale response handling and basic accessibility.
- [ ] Unit and integration tests, test data, repeatable setup, linting.
- [ ] Git branches, environment config, README, example environment file (no real secrets).
- [ ] Deploy frontend, backend and database where feasible; configure HTTPS and environment variables; verify health and logs.
- [ ] Docker fundamentals and simple CI are useful extensions; not mandatory for first working release.

Resources: [MDN Learn](https://developer.mozilla.org/en-US/docs/Learn_web_development), [React Learn](https://react.dev/learn), [Docker Get Started](https://docs.docker.com/get-started/).

**Completion standard:** can reproduce the app locally, demonstrate an end-to-end working flow, explain every major component, test failure cases and describe what would change at greater scale.
