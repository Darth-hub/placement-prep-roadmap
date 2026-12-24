# 08 · Online assessments, interviews and applications

Placement processes vary by employer. Check each job description, campus eligibility rule, interview format and allowed tools. Prepare for DSA-heavy rounds **and** practical implementations.

## Online assessments (OA)

- [ ] Standard input/output, fast but readable code, complexity against input bounds.
- [ ] Mixed-topic timed practice with unseen problems rather than topic labels.
- [ ] Edge cases, integer overflow, indexing and input validation.
- [ ] Practice debugging compilation/runtime/wrong-answer errors without external help.
- [ ] If required by the target: numerical aptitude (percentages, ratios, time/work, probability), logical reasoning, verbal comprehension and basic CS MCQs.
- [ ] Review all mistakes after each mock; record patterns and retry.

Suggested mock: 60–90 minutes, 2–3 problems of mixed difficulty; adjust to the actual company's format. Allocate time, read all constraints, secure a correct baseline when feasible, test and optimise.

## Technical rounds

| Type | Prepare |
| --- | --- |
| Coding | Clarify inputs, derive brute force, optimise, implement, test, analyse complexity |
| Core CS | DBMS/OS/CN/OOP concepts plus internals, diagrams and working demonstrations |
| Language | Memory, collections, exceptions, runtime, concurrency and language-specific pitfalls |
| Project deep dive | Architecture, API/data flow, auth, trade-offs, limitations, personal ownership |
| Live debugging | Reproduce, isolate, inspect logs/state, hypothesise, test, fix, regression test |
| Machine coding/LLD | Requirements, classes, interfaces, implementation, tests and extensions |
| HLD | Scope, estimates, API/data, architecture, failure cases and trade-offs |

### Implementation-oriented questions for practice

1. Implement an LRU cache; explain complexity, expiration and thread-safety extensions.
2. Implement a thread-safe counter, producer–consumer queue or lock ordering.
3. Design safe concurrent seat reservations with transaction isolation and retry strategy.
4. Sketch a B+ tree lookup/insert and a simplified synchronization strategy. Be explicit about coarse-grained locking versus realistic node latches and transaction locks.
5. Debug an API that returns duplicates or produces stale results.
6. Investigate a slow DB query and propose a testable index or query improvement.
7. Handle a failed downstream request while preserving a predictable API contract.
8. Design and test an extensible notification dispatcher.
9. Explain an idempotent retry after a successful request whose response was lost.
10. Trace a browser request; investigate whether a failure is DNS, TCP, TLS, HTTP or application logic.

## Resume & portfolio

- One concise page is a good default for freshers, with clear contact details, education, skills, experience and relevant projects.
- Use action + what you did + evidence of impact. Use honest figures and state scope.
- Keep public repositories clean, documented and runnable. Pin relevant work.
- Verify links, spellings, dates and factual claims. Remove skills you cannot discuss.
- Tailor only truthful emphasis to job descriptions; respect campus policy.
- Use the [application log](../templates/application-log.csv) to track company, role, status and follow-up. Keep personal contact details in a private copy.

## Behavioural preparation

Prepare six truthful STAR stories (situation, task, action, result): ownership, difficult bug/failure, collaboration, conflict/feedback, learning quickly, deadline or ambiguity. Explain what you learned. Practise “tell me about yourself”, “why this role/company”, and questions for the interviewer. Avoid memorising a script word-for-word.

## Weekly mock routine (especially final month)

- One timed OA or coding round.
- One oral CS round, with implementation follow-ups.
- One short project or design defence.
- One behavioural or resume review.
- One retrospective: biggest gap, corrective exercise, next retest date.

Use [mock interview kit](../templates/interview-kit.md). A mock is useful only if you act on its feedback.

## Interview day

- Review the job description, your resume, the basics and your mistake log; do not cram an unfamiliar topic just before an interview.
- Check internet, editor, microphone and environment.
- Clarify requirements and communicate your approach. If unsure, state the uncertainty and reason from first principles.
- If stuck, ask a precise question or present a correct baseline and discuss improvement.
- Test your solution, mention assumptions and remain open to follow-up feedback.
- Record what you can ethically remember afterward, without sharing confidential questions or process details.

## Final readiness audit

- [ ] Timed DSA performance is improving and assisted problems can be re-solved.
- [ ] Can explain DBMS, OS, CN and OOP with concrete examples and code.
- [ ] Can write and debug in primary language confidently.
- [ ] Can demonstrate and defend project architecture, code, data and trade-offs.
- [ ] Completed LLD and HLD practice including follow-ups.
- [ ] Resume and GitHub are accurate and reviewed.
- [ ] Completed multiple mock rounds and corrected recurring mistakes.
