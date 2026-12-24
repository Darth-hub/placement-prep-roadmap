# 05 · Low-level design (LLD)

Low-level design is about translating requirements into maintainable code: classes, responsibilities, relationships, state and collaboration. Learn [OOP and SOLID](02-language-and-oop.md#oop-before-lld-all-languages) first.

**Primary resource:** [Awesome Low Level Design by Ashish Pratap Singh](https://github.com/ashishps1/awesome-low-level-design). Work through fundamental principles, patterns, then design problems.

## Design patterns to learn first

All patterns recommended in the original advice are included; the duplicate Strategy entry has been consolidated.

| Category | Pattern | Practice application |
| --- | --- | --- |
| Creational | Singleton | One configuration facade; discuss global state/testing and thread safety |
| Creational | Factory Method | Create a notification sender without binding callers to concrete types |
| Creational | Abstract Factory | Produce related families of UI or storage components |
| Creational | Builder | Construct a complex request with optional fields and validation |
| Structural | Composite | File/folder tree with shared interface |
| Structural | Decorator | Add logging or metrics to a service without modifying it |
| Structural | Adapter | Translate an external provider interface into your interface |
| Structural | Facade | Provide a simple checkout interface over several services |
| Structural | Proxy | Controlled access or lazy loading through a wrapper |
| Behavioural | Strategy | Choose pricing or scheduling policy at runtime |
| Behavioural | Iterator | Traverse collection elements without exposing representation |
| Behavioural | Observer | Notify subscribers when state changes |

Supplementary patterns: State (vending machine), Command (undo/redo), Template Method, Chain of Responsibility and Publisher/Subscriber (conceptual distinction from in-process observer).

For each pattern: understand the problem, know when not to use it, draw relationships, implement a tiny example and test an extension. Do not force patterns into every class.

## Design exercises

| Problem | Required model / follow-ups |
| --- | --- |
| Parking lot | Parking spots, vehicle categories, allocation, tickets, pricing, concurrency |
| Elevator system | Requests, elevator state, scheduler, direction, handling multiple elevators |
| Vending machine | Inventory, selection, payment simulation, change/refund, explicit state transitions |
| Library management | Catalogue, members, book copies, loans, availability |
| Tic-tac-toe | Board, players, rules, moves, win/draw detection |
| Movie ticket booking | Shows, seats, reservations, expiration, concurrent booking |
| Split expense tracker | Groups, expenses, allocation strategies, balances |
| Notification system | Channels, templates, preferences, failure handling |
| Cache (LRU) | Eviction, capacity, key operations; discuss thread safety |
| Shopping cart | Products, cart, price rules, discounts, checkout boundaries |

Begin with parking lot, elevator and vending machine, exactly as in the original recommendations. Then practise the other examples rather than memorising finished class diagrams.

## A repeatable 45–60 minute interview approach

1. Clarify functional scope, constraints and assumptions.
2. Identify entities, relationships, state transitions and key operations.
3. Choose responsibilities and interfaces; justify composition or inheritance.
4. Draw a small class diagram; discuss interaction flow and invariants.
5. Implement the core flow in working code; handle invalid transitions and errors.
6. Test success/edge cases; discuss extensibility, concurrency and performance follow-ups.

## Completion checklist

- [ ] Implement each recommended pattern at least once.
- [ ] Write at least three design exercises from scratch and test core flows.
- [ ] Do two time-boxed machine-coding mocks.
- [ ] Explain why each pattern was or was not needed.
- [ ] Can refactor a project feature without changing external behaviour.

Next: [high-level design](06-high-level-design.md).
