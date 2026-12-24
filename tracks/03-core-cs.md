# 03 · Core computer science

Prepare each subject at three levels: **definition → internal mechanism → implementation or demonstration**. These are placement-oriented syllabi with practical labs, not substitutes for university courses.

## DBMS

Primary starting points: [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html), [system design resource collection](https://github.com/ashishps1/awesome-system-design-resources) (database section).

| Block | Topics to cover |
| --- | --- |
| Data modelling | DBMS vs RDBMS, schemas, entities, relationships, ER diagrams, cardinality |
| Relational model | Candidate, super, primary, foreign and composite keys; constraints; referential integrity |
| SQL | DDL/DML, SELECT, JOIN types, WHERE, GROUP BY, HAVING, ORDER BY, LIMIT, subqueries, CTEs, aggregation, NULL, basic window functions |
| Normalisation | Functional dependencies, anomalies, 1NF, 2NF, 3NF, BCNF; when denormalisation is justified |
| Transactions | ACID; commit/rollback; dirty/non-repeatable/phantom reads; isolation levels; serialisability |
| Concurrency | Optimistic vs pessimistic locking, row/table locks, deadlocks, MVCC concept, isolation and retries |
| Storage | Pages, B/B+ trees, clustered vs secondary indexes (engine-specific), composite indexes, hash indexes, query plans |
| Reliability | WAL/logging concepts, crash recovery, backups, replication, partitioning/sharding |
| Non-relational | Document, key-value, wide-column, graph; modelling by access pattern; CAP under network partitions |

**Labs**

- [ ] Create users, products, orders and order_items tables with explicit keys and constraints. Query them with JOINs, aggregation, CTEs and ranking.
- [ ] Normalise an unstructured order table; explain which anomalies disappear.
- [ ] Run EXPLAIN before/after an index on realistic sample data; compare plans rather than assuming every index is faster.
- [ ] Use two SQL sessions to observe transaction isolation and conflicting updates. Test rollback and retry behaviour.
- [ ] Draw B+ tree insertion/search. As a stretch exercise, implement a simplified lock-protected tree; distinguish a coarse-grained tree mutex from node-level latches and transactional locks.

**Interview prompts:** Why can indexes slow writes? Why is LEFT JOIN different from INNER JOIN? What happens when two users reserve the same last item? How would you avoid double-booking? What is the difference between isolation and consistency? Why choose SQL over NoSQL for this access pattern?

## Operating systems (OS)

Primary resource: [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) by Remzi and Andrea Arpaci-Dusseau.

| Block | Topics to cover |
| --- | --- |
| Basics | Kernel vs user mode, system calls, interrupts, context switching |
| Processes & threads | Process state, process control block, thread state, multithreading, process vs thread, IPC (pipes, shared memory, sockets) |
| CPU scheduling | FCFS, SJF/SRTF, priority, round robin; response, waiting, turnaround time; starvation |
| Concurrency | Race conditions, critical sections, mutexes, semaphores, condition variables, atomics, readers–writers, producer–consumer |
| Deadlocks | Four necessary conditions, prevention, avoidance, detection/recovery, Banker's algorithm concept, lock ordering |
| Memory | Stack/heap, virtual vs physical address, paging, segmentation, page tables, TLB, virtual memory, demand paging, page faults |
| Page replacement | FIFO, LRU, optimal; thrashing and working sets |
| Persistence | File systems, directories/inodes concept, file descriptors, buffering, disk and I/O scheduling basics |

**Labs**

- [ ] Simulate scheduling algorithms and calculate waiting/turnaround times.
- [ ] Reproduce a data race in a toy concurrent counter and correct it. Avoid relying on undefined behaviour in C++.
- [ ] Implement bounded producer–consumer with a mutex and condition variable; test multiple producers and consumers.
- [ ] Explain how two locks can deadlock; fix using consistent lock order.
- [ ] Simulate FIFO/LRU page replacement and compare misses.
- [ ] Debug a resource lifetime bug in a small local program. Use a debugger/sanitizer where available.

**Interview prompts:** Describe a process vs a thread at memory level. What happens on a context switch? How can a deadlock be prevented? Why does a mutex differ from a semaphore? What happens on a page fault?

## Computer networks (CN)

Prioritised resource from the senior: [Awesome System Design Resources](https://github.com/ashishps1/awesome-system-design-resources) — study its networking, APIs, databases, caching and core-concepts sections. For a fuller treatment, use [An Introduction to Computer Networks](https://intronetworks.cs.luc.edu/).

| Block | Topics to cover |
| --- | --- |
| Foundations | OSI and TCP/IP layers, encapsulation, packets/frames, switching vs routing |
| Link/network | MAC, ARP (IPv4), IP addressing, subnets/CIDR, NAT, routing, IPv4 vs IPv6 basics |
| Transport | TCP vs UDP, ports/sockets, TCP three-way handshake, reliability, flow and congestion control |
| Application | DNS resolution/caching, HTTP requests/responses, methods/status, HTTPS/TLS, cookies, proxies |
| Modern protocols | HTTP/1.1 vs HTTP/2 vs HTTP/3 at a conceptual level, keep-alive, WebSockets, polling/SSE |
| Infrastructure | Reverse proxy, load balancer, CDN, firewall basics, timeouts, retries |
| Debugging | ping/traceroute, dig/nslookup, curl, browser network panel; interpret latency and failure classes |

**Labs**

- [ ] Trace what happens when a URL is typed into a browser. Include DNS, transport, TLS, HTTP, server/database, response and browser rendering.
- [ ] Inspect headers, request methods, status codes and latency using your own API and devtools.
- [ ] Implement a simple TCP client/server locally; contrast with a UDP demonstration.
- [ ] Compare repeated request timing and explain where caching or connection reuse may help.
- [ ] Diagnose simulated timeout, DNS and application-level errors.

**Interview prompts:** Why use TCP rather than UDP? How does DNS work? What does HTTPS protect? What happens before an HTTP request is sent? How are a forward proxy and reverse proxy different?

## Revision method

For every block, prepare: a 30-second explanation, one diagram, one practical example, two follow-up questions and one common misconception. Practise closed-note oral answers. Read beyond these topics in the linked resources as time allows; avoid claims about a fixed percentage of questions covered because company patterns vary.
