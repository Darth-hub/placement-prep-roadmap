# 24-week roadmap

Six months is approximately 24–26 weeks. Use the final one or two calendar weeks as buffers for exams, unfinished work or actual interviews.

## Weekly rhythm

A workable starting point is 18–24 focused hours per week outside classes, on six days with one flexible/rest day. If you have less time, reduce the number of new tasks, not understanding or sleep. An example 20-hour week:

| Activity | Hours | Typical output |
| --- | ---: | --- |
| DSA & revision | 10 | New problems, re-solves, contest/OA |
| Development / projects | 5 | One small feature or testable milestone |
| Language, core CS, design | 4 | Notes, oral answers, one implementation |
| Review / mock / applications | 1 | Weekly audit and next actions |

Adjust later: shift some new-problem time to timed practice, mocks, applications and revision. On weekdays, use 60–90 minutes for DSA, 45–60 minutes for CS or development, and 15 minutes for review; use longer weekend blocks for building and mocks. Avoid learning three frameworks or programming languages at once.

## Weeks 1–4 · Build the foundation

| Week | DSA | CS / language | Development / deliverable |
| --- | --- | --- | --- |
| 1 | Complexity, basic maths, arrays, hashing | Language syntax, value/reference, standard library | Git, terminal, HTML/CSS/JS foundations; initialise project repo |
| 2 | Sorting, arrays, prefix sums, two pointers | Memory, pointers/references or runtime equivalents | JS callbacks, promises, async/await |
| 3 | Binary search, strings, sliding window | OOP basics, class design | Event loop; HTTP and REST basics |
| 4 | Recursion, backtracking | OS process/thread foundations | Express routes, middleware, errors; build a CRUD API |

**Checkpoint:** solve representative arrays/search problems independently; describe OOP with code; demonstrate your API using curl/Postman and explain the request flow.

## Weeks 5–8 · Data and core concepts

| Week | DSA | CS / language | Development / deliverable |
| --- | --- | --- | --- |
| 5 | Linked lists | DBMS: relational model, keys, joins | SQL CRUD, joins, aggregation |
| 6 | Stacks, queues, monotonic stacks | Normalisation, indexes, transactions | Connect API to SQL; constraints and migrations |
| 7 | Heaps, greedy, bit manipulation | OS scheduling, virtual memory | MongoDB CRUD and modelling |
| 8 | Binary trees | OS concurrency, locks, deadlock | SQL vs NoSQL comparison; validation and tests |

**Checkpoint:** explain an index and transaction with working queries; implement a synchronized counter or queue; build a database-backed API with error handling.

## Weeks 9–12 · Secure and complete a first project

| Week | DSA | CS / language | Development / deliverable |
| --- | --- | --- | --- |
| 9 | BSTs, trees revision | CN layers, IP, DNS, TCP/UDP | Auth concepts, password hashing, cookies/sessions |
| 10 | Graph representation, BFS/DFS, topological sort | HTTP, HTTPS/TLS, connection lifecycle | Authentication, authorization and input validation |
| 11 | Shortest paths, DSU, MST | Security, isolation levels, races | Test permissions, add defensive error handling |
| 12 | Graphs review, introductory DP | OOP / SOLID, Java basics if relevant | Deploy first full-stack project, write a README |

**Checkpoint:** trace a browser request end-to-end; explain a security decision; demonstrate a deployed project (or provide reproducible local setup if hosting is unavailable).

## Weeks 13–16 · Deepen algorithms and LLD

| Week | DSA | CS / design | Development / deliverable |
| --- | --- | --- | --- |
| 13 | DP: 1D, grids | SOLID, class relationships, composition | Improve project code structure; tests |
| 14 | DP: subsequences, knapsack | Creational patterns | Build second project or major extension |
| 15 | DP: LIS, strings, stocks | Structural patterns | API contracts, UI states, integration tests |
| 16 | Tries, advanced strings, remaining A2Z topics | Behavioural patterns; parking lot and vending machine | Deploy or demo second milestone |

**Checkpoint:** complete the first structured A2Z pass, including unfinished categories; design and implement a small extensible system. If A2Z is not complete, use buffer time and finish it before beginning the additional sheet. Do not rush through difficult topics merely to meet Week 16.

## Weeks 17–20 · HLD and applied engineering

| Week | DSA | CS / design | Development / deliverable |
| --- | --- | --- | --- |
| 17 | Begin additional sheet only after A2Z; target weak topics | HLD core: load balancing; estimation, requirements | Project architecture diagram; identify bottlenecks |
| 18 | Mixed medium problems and timed sets | Caching, Redis, CDN; consistency | Implement and measure one useful optimisation |
| 19 | Additional sheet + spaced re-solves | Replication, sharding, queues; idempotency | Logs, failure-handling, integration tests |
| 20 | Mixed contest/OA and review | Design URL shortener and notification system; LLD revision | Finalise second project/demo; prepare architecture explanation |

**Checkpoint:** explain own project HLD, draw a simple scalable system, justify a cache policy and discuss failures; complete meaningful progress on the additional sheet.

## Weeks 21–24 · Interview rehearsal & revision

| Week | DSA | CS / design | Interviews / deliverable |
| --- | --- | --- | --- |
| 21 | Additional sheet, timed mock OA, weak topics | DBMS + OS revision, practical questions | Resume review; project deep dive |
| 22 | Mixed sets, timed OA, re-solves | CN + language/OOP revision; concurrency task | Mock technical interview and debugging |
| 23 | Remaining sheet problems, error-log reattempts | LLD machine-coding; HLD mock | Behavioural stories, application tracker |
| 24 | Mixed mock rounds, revision over new topics | Full CS oral mock, architecture trade-offs | Simulated end-to-end interview; plan buffer |

**Checkpoint:** solve in a timed environment, explain code and tests, answer CS questions with examples, defend project decisions and communicate honestly about unknowns.

## Tracking rules

- Plan a manageable quota of new problems using the sheet's current size and your available hours; typically 15–30 per week as a starting range once comfortable, with separate revision. Hard problems count as meaningful work even if progress is slower.
- Reserve at least one mixed practice/revision session weekly. Aim for every major topic, not just a solved-count milestone.
- If starting from zero, add time to programming fundamentals and finish the first pass during buffer weeks if necessary. Start mocks before it is finished, but reserve the supplementary sheet for afterward.
- A missed week is not a reason to abandon the plan. Carry forward essential concepts; de-prioritise optional advanced exercises.
- Use [weekly tracker](templates/weekly-tracker.md), [problem log](templates/dsa-log.md) and the [interview kit](templates/interview-kit.md).
