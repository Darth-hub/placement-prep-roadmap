# 02 · Language fundamentals & object-oriented programming

Pick one language for almost all DSA and interviews. C++ is a good choice if already comfortable with it; Java, Python or another accepted language is fine. Know the internals of the language you actually use rather than memorising equivalent syntax in several languages. The senior's advice also emphasised Java and OOP; learn practical Java fundamentals if relevant to your target roles or your LLD implementations.

## C++ (for C++ interview candidates)

| Area | Checklist |
| --- | --- |
| Language basics | Types, const, scopes, functions, argument passing by value/reference/pointer, overloads, templates |
| Memory | Stack/heap, object lifetimes, dangling pointers/references, ownership, RAII, allocation/deallocation |
| Resource handling | Constructors/destructors, copy/move semantics, Rule of Zero/Three/Five, unique_ptr/shared_ptr/weak_ptr |
| Standard library | vector, deque, list, map, unordered_map, set, priority_queue, stack, queue, iterator categories; complexity and invalidation |
| OOP/runtime | Access modifiers, virtual functions, dynamic dispatch, virtual destructors, abstract classes, slicing, overriding vs overloading |
| Errors | Exceptions, exception safety, boundary checks, assertions, debugging with sanitizers or debugger |
| Concurrency | std::thread, mutex, lock_guard, unique_lock, condition_variable, atomic; data races, deadlocks, lock ordering |
| Build | Compilation stages, headers, linkage, basic build commands, compiler warnings, debug/release builds |

Use [cppreference](https://en.cppreference.com/) as a reference and write examples. Explain why returning a reference to a local is invalid; when a vector reallocates; how unordered_map differs from map; and why RAII is useful.

## Java fundamentals (if relevant)

- [ ] JDK/JVM/JRE concepts; compilation and bytecode.
- [ ] Classes, interfaces, abstract classes, access modifiers, constructors, exceptions.
- [ ] equals/hashCode, String immutability, collections (List, Set, Map, Queue), generics.
- [ ] Heap, stacks, references and garbage collection at a high level.
- [ ] Threads, synchronized, locks, executors and concurrent collections.
- [ ] Build and run a small Java application; implement one LLD exercise.

Start with [Dev.java Learn](https://dev.java/learn/). Do not postpone DSA until you learn Java.

## OOP before LLD (all languages)

| Principle | What to be able to demonstrate |
| --- | --- |
| Encapsulation | Private state, valid invariants, methods that enforce rules |
| Abstraction | A simple interface hiding implementation details |
| Inheritance | Substitutability and when inheritance becomes fragile |
| Polymorphism | Multiple implementations chosen through a common interface |
| Composition | Assemble behaviour without unnecessary inheritance |
| Relationships | Association, aggregation, composition, dependency |
| SOLID | Single responsibility, open/closed, Liskov substitution, interface segregation, dependency inversion |
| Clean code | Cohesive classes, explicit names, small functions, testable contracts, avoiding needless abstraction |

## Practical exercises

1. Implement a small polymorphic payment-method simulator using mock operations only, then test adding a new method.
2. Build a bounded queue using synchronization in your primary language.
3. Demonstrate pass-by-value versus reference and safe object ownership.
4. Create a tiny collection benchmark comparing lookup/removal trade-offs (report test conditions).
5. Refactor an overgrown class into cohesive components without changing behaviour.

## Interview checkpoint

- [ ] Explain language internals and costs without confusing implementation details with language guarantees.
- [ ] Write safe code using appropriate containers and ownership.
- [ ] Implement locking and explain thread safety; distinguish concurrency from parallelism.
- [ ] Apply OOP/SOLID in code and explain one trade-off in your own project.

Next: [low-level design](05-low-level-design.md).
