# 07 · Projects and practical engineering

A strong project proves you can solve a problem, make sound decisions, write tests and explain what you own. Build **one substantial project and a second independent project or significant extension** rather than collecting tutorial clones. Use your own designs and code; credit libraries and references.

## Project options

| Project | What to build | Engineering depth |
| --- | --- | --- |
| Placement practice tracker | Users, problem lists, revision schedule, topic progress, search/filter | Auth, SQL schema, query indexes, reminders, progress calculations |
| Campus resource hub | Searchable resources, submissions, moderation, tags and bookmarks | Authorization, pagination, caching, search and abuse handling |
| Event reservation system | Events, capacity, reservations, status | Transactions, concurrency, idempotency and validation |
| Team issue tracker | Tasks, comments, assignment, filters, activity history | Access control, state transitions, relational modelling |
| URL shortener | Create and redirect links, expiration, analytics | Unique ID generation, storage design, cache, rate limit |

Pick based on an actual need. An AI/ML project is also valid if you can explain the data, model choice, evaluation, API integration, limitations and failures. Avoid adding LLMs just for a buzzword.

## Milestones

1. **Define:** write problem statement, user journeys, success criterion and features that are out of scope. Sketch architecture, schema and API.
2. **MVP:** implement a complete flow with minimal dependencies; use version control. Define validation, constraints, correct errors and auth if required.
3. **Reliability:** add unit/integration tests, permissions, edge cases, failure handling, logging, reproducible data/setup.
4. **Interface:** ship a usable UI or API demonstration, include loading/empty/error states. Test on different screen sizes if relevant.
5. **Deploy:** configure environment variables and secrets correctly, deploy where feasible, verify endpoints and document setup. If hosting is unavailable, provide a reproducible local demo.
6. **Improve:** select one real bottleneck; measure before and after an improvement. Do not assume adding Redis or microservices is automatically better.
7. **Defend:** prepare a diagram, a two-minute explanation, one debugging story, one design trade-off and a demonstration. Keep hypothetical improvements separate from shipped features.

## Project README checklist

- [ ] Problem, target users, screenshots or demo.
- [ ] Features actually implemented.
- [ ] Stack and reasons for major technology choices.
- [ ] Architecture diagram, data model, main request flow.
- [ ] Setup instructions, environment variable names, database migration/setup and test commands.
- [ ] API endpoints or usage examples.
- [ ] Testing and error handling; known limitations.
- [ ] Contributions and attributions.

## Practical follow-up questions

- What problem does it solve? Who would use it?
- What did you personally implement? How did you choose the architecture?
- Walk me through a request from client to database and back.
- What happens on incorrect input, permission failure, or database/network timeout?
- How are duplicate requests or concurrent writes handled?
- Which queries are slow, and what did you measure?
- What bugs did you find? How did you reproduce and fix them?
- What data is sensitive? Where are secrets stored? How do you test authorization?
- How would you scale to 10x traffic? What would you *not* change yet?
- If you had another week, what would you improve and why?

Use the [project defence template](../templates/interview-kit.md#project-defence). Never manufacture usage numbers or impact metrics. Include measured metrics only when you can explain what they mean.
