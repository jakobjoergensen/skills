# Design for testability: reasoning, shapes, checklist

Companion to SKILL.md (rules D1-D14). Examples use neutral pseudocode; the language skill shows the idiomatic form. `[chN]` = chapter in Khorikov's book.

Testable design and maintainable design are the same thing: separating business logic from orchestration makes tests cheap and keeps the code base understandable as it grows. [ch7]

## 1. Read, decide, act [ch6, ch7]

1. **Read**: the shell (handler, application service, job) gathers what the decision needs: database, clock, config, external queries.
2. **Decide**: domain objects or pure functions make every business decision over values.
3. **Act**: the shell persists in one unit of work and turns domain events into calls to unmanaged dependencies (messages, email, support logs).

The domain keeps side effects in memory until the end. Changes to domain objects abstract the coming database writes; domain events abstract the coming messages. Abstractions are easier to test than the things they abstract.

### Worked example (the book's)

When a user changes email: the user becomes an employee if the new address is on the company domain (else customer), the company's employee count follows, a confirmed email can't change, external systems get a message when email changed, support wants a log entry when the user type changes.

```
shell ChangeEmail(userId, newEmail):
  user    = users.find(userId)            // read
  company = companies.find(user.companyId)
  if !user.canChangeEmail(): return error  // precondition guards x()
  user.changeEmail(newEmail, company)      // decide: updates own state, records events
  commit()                                 // act: one unit of work
  dispatch(user.events)                    // act: events -> bus message, support log
```

Resulting tests: `User` and `Company` unit tests with no doubles, asserting state and recorded events; **one** integration test of the shell for the longest happy path with the real database, a spy on the bus edge and a double of the domain logger. The "confirmed email" case is covered by the unit test of `canChangeEmail` and the precondition. Repositories, the message-bus wrapper and the event dispatcher get no tests of their own. The database is written unconditionally (the ORM skips unchanged objects); messages depend on events, because the bus is observable and must only hear about real changes.

### Before, and how to get there [ch7]

Typical "before": decisions mixed with database and SMTP calls (overcomplicated, D2), public setters that let anyone break the employee count (D5), a hidden clock (D4, D9), an unconditional message (D7). Refactoring path:
1. Making dependencies explicit is **not enough**: injecting a repository or bus into the domain and mocking it still lets the domain talk to out-of-process dependencies.
2. Move the I/O into a **humble shell**. Domain types depend only on other domain types and values.
3. Move reconstruction logic (raw data to domain objects) into the ORM mapping or a domain factory. Such factories have hidden branches (casts, indexing, parsing): unit test them.
4. Introduce the missing abstraction when a responsibility feels misplaced (a method returning another object's new count: bundle data and operations in a `Company` type; tell, don't ask).
5. Handle conditional logic with canX/x and domain events (section 5).

Don't let shells instantiate out-of-process dependencies themselves: inject them, so the integration test can supply the real database and doubles for unmanaged ones.

## 2. The functional core [ch6]

A pure function has all inputs and outputs in its signature and returns the same output for the same input. Only pure functions allow output-based tests, the cheapest and least brittle kind.

| Hidden input/output | Examples | Instead |
|---|---|---|
| Input: ambient or external state | current time, random, generated IDs, globals, config read inside, DB/HTTP reads | Pass the value in |
| Input: mutable instance state | a private mutable field read during the decision | Pass what is needed, or make the object immutable |
| Output: side effect | mutating arguments or shared state, writing files/rows, sending messages, support logging | Return a value describing the change (new state, decision, instruction, domain event); the shell applies it |
| Output: exception for an expected outcome | throwing on invalid user input | Return a result value; keep exceptions for bugs and broken preconditions |

**Referential transparency check:** if replacing the call with its return value would change program behavior, there is a hidden output.

- **Return decisions instead of performing them** (the book's audit-log example: the core decides what to write, a trivial shell reads and writes files). Keep the shell's data types close to what the framework gives you; do parsing and preparation in the core. The decision type must hold everything the shell needs; when several outcomes are possible (update, delete, error) the type expresses them. Instructions are values with value equality.
- **Values vs collaborators:** the core works with values (products of collaborators' work), never with collaborators. A field set once at construction and never changed is a value. A database handle parameter is a collaborator and a hidden input: fetch in the shell, pass the data.
- **Value objects:** model domain concepts with rules (email, money, national ID, date range) as immutable value objects that validate once at creation. Avoid transparent record constructors for types with invariants: they bypass validation.
- **Errors as values:** expected failures (validation, business rules) return a result, or live in the decision type. Exceptions remain right for bugs, broken invariants and preconditions (D13).
- **Pragmatism:** functional architecture is hexagonal architecture taken to the extreme. You'll usually land in between: domain objects mutate their own in-memory state (tested state-based) but never do I/O. It costs some performance (the shell may read more than needed) and code (more types). Apply where logic is complex or important. The goal is as many output-based tests as reasonable, not purity at any cost.

## 3. Encapsulation and API design [ch3, ch5, ch11]

Encapsulation protects against invariant violations: you can't trust yourself to always do the right thing, so make the wrong thing impossible.

| | Observable behavior | Implementation detail |
|---|---|---|
| **Public** | Good | Bad: a leak |
| **Private** | n/a | Good |

Rule of thumb: if a client needs **more than one operation for one goal**, details are leaking.
- Expose the minimum. Every public member serves a client goal.
- Operations that must happen together belong in one public method (purchase and inventory removal; email change and employee count).
- No public mutators on state with rules. Use intention-revealing methods that enforce rules (`approve(now)`, `cancel()`).
- Don't expose mutable internal collections: return read-only views or copies; add through methods.
- Immutability reaches the same goal: an immutable object needs validation only at creation. (Michael Feathers: OO makes code understandable by encapsulating moving parts; FP by minimizing moving parts.)
- A constructor may be non-public because only the ORM or a factory uses it. If tests need it, a public constructor is acceptable when it enforces all preconditions.
- A private method too complex to test via the public API is a **missing abstraction**: extract it into its own type (often a pure calculator) instead of exposing it. Private code no public path reaches is **dead code**: delete it.
- Never widen the API for tests. If production code doesn't read a private status field, tests don't either: they assert the behavior production uses (for instance the discount the status implies).

## 4. The four types of code and the Humble Object [ch7, ch11]

| Type | Examples | Tests |
|---|---|---|
| **Domain model and algorithms** (deep, few collaborators) | entities, aggregates, value objects, domain services, policies, calculators, parsers, factories rebuilding objects from raw data | Unit tests, many |
| **Shells** (wide, shallow) | HTTP handlers, command/query handlers, application services, background jobs, message consumers, event dispatchers, repositories | Integration tests, few |
| **Trivial code** | DTOs, plain accessors, plain constructors, pass-through methods | None |
| **Overcomplicated** (deep and wide) | fat handlers, Active Record entities, services that query, decide and write in one method | Split first |

Complexity counts decision points, including hidden ones inside libraries called. Domain significance is independent of complexity: an order-total calculation without a single branch still deserves tests. Collaborators count whether explicit (parameters) or implicit (globals); values don't count. Out-of-process collaborators are a no-go in deep code.

**Humble Object recipe:**
1. Find the decisions: branching on domain data, calculations, business-rule validation, state transitions.
2. Identify each decision's inputs and make them explicit values.
3. Move each decision into the domain type that owns the data, or into a pure policy/calculator when no entity owns it.
4. Make the output complete (new state, result, events, instructions) so the caller decides nothing more.
5. What's left is the humble object: read inputs, call the core, apply outputs. Its only branching is acting on a result.
6. Unit test the core; cover the humble object with an integration test of the happy path.

Needing to mock a concrete type signals a missing split (single responsibility): the type mixes domain logic with an out-of-process call.

## 5. Conditional logic in shells [ch6, ch7]

Read-decide-act breaks down when the decision needs more data halfway through. You can have two of three:

| Option | Domain testability | Shell simplicity | Performance |
|---|---|---|---|
| Push all reads and writes to the edges (load everything up front) | Yes | Yes | No |
| Inject out-of-process dependencies into the domain | **No** | Yes | Yes |
| Split the decision into steps | Yes | No (mitigate with canX/x and domain events) | Yes |

Use the first when extra reads are cheap, the third otherwise. Never the second: it makes the domain overcomplicated.

**canX/x (CanExecute/Execute):** for each `x()` add `canX()` holding all the checks and make its success a precondition of `x()`. The shell can't skip the check, so decisions stay in the domain. The shell's condition on the result only acts and needs no test. Unit test `canX()` and the precondition.

**Domain events:** the domain records what happened; the shell (or a dispatcher) converts events into calls to unmanaged dependencies after the operation.
- Past tense (`EmailChanged`), immutable, carry the data the external call needs.
- Raised only when something really happened, so external systems never get messages for non-changes.
- Persistence doesn't depend on events: save the changed objects.
- Unit tests assert events on the domain object; the shell's integration test verifies the resulting messages with mocks.

Some logic can't live in the domain without out-of-process dependencies (email uniqueness against the database, a different course of action when an external call fails). Keep it in the shell and cover it with integration tests. The fragmentation is acceptable.

Domain types may have one to three in-process collaborators; never mock them.

## 6. Dependencies, interfaces and adapters [ch8, ch9, ch11]

- **Inject explicitly**, through the constructor or as an argument. No global loggers, service locators or global clocks. If explicit injection feels inconvenient, you log too much or have too many layers: fix that.

| Dependency | Interface? | Why |
|---|---|---|
| Unmanaged out-of-process (SMTP, bus, third-party API) | Yes: an owned adapter at the edge | It is mocked to verify the contract |
| Managed out-of-process (own database, repositories, sessions) | No: inject the concrete type, unless a repo rule demands it | Never mocked, so the interface buys nothing |
| Domain types, value objects | Never | Interactions between them are implementation details |
| In-process service with one implementation | No | YAGNI: abstractions are discovered, not invented |
| Genuine abstraction with two or more implementations | Yes | It is an abstraction regardless of tests |

- An interface with one implementation isn't an abstraction and gives no looser coupling. Writing code "for future implementations" violates YAGNI.
- **Adapters for unmanaged dependencies:** a thin wrapper over the vendor SDK in your domain's terms. It acts as an anti-corruption layer: hides library complexity, exposes only what you use, confines upgrades to one type. Keep two responsibilities apart: the low-level adapter that hides the SDK, and the type that holds your application's messages. Tests mock the low-level one; the higher-level type needs no interface.
- Libraries that don't reach unmanaged dependencies (date helpers, the ORM over your own database) need no wrappers.
- **Database tables shared with other applications** are unmanaged (rows act like messages): treat writes as a contract and verify them. Integrating through a shared database is a last resort; prefer an API or a bus.

## 7. Time, randomness and identifiers [ch8, ch11]

- Best: pass time as a **value** into domain methods.
- If a DI container can't inject plain values well, inject a time service at the start of the operation in the shell and pass values from there on. Fakes of the time service are acceptable in shell tests.
- Never an ambient global clock: it pollutes production code and shares state between tests.
- Generate IDs and random numbers in the shell and pass them in.

## 8. Structure [ch8]

- **Explicit domain boundary:** one package/module holds the domain model, so it's obvious which code gets unit and which integration tests.
- **Few layers:** domain, application services (shells) and infrastructure (repositories, ORM mappings, gateways, non-domain algorithms) suffice for most back ends. Extra indirection blurs the boundary and invites low-value tests that check one layer with the layers below mocked.
- **No circular dependencies** (typically callbacks). An interface only hides the cycle from the compiler. Return a value instead. If cycles can't all go, keep the interdependent groups small.

## 9. Persistence [ch7, ch10]

- A business operation changes data **atomically**. Separate "what to change" (repositories) from "keep or roll back" (the transaction/unit of work).
- One **unit of work** per business operation; the shell commits once at the very end, only on success. Repositories work on top of it and are short-lived. Several transactions in a read-only operation are fine.
- **Reads** don't need the domain model; plain queries or projections are fine and often faster.
- Reconstruction logic belongs in the ORM mapping or a domain factory, not in the shell.
- The **schema lives in source control** as migrations, including **reference data** the app needs but can't modify. Apply every change through a new migration; never edit a committed one except to avoid data loss. Each developer gets their own database instance.
- Document databases: design documents so one business operation modifies one document.

## 10. Errors, preconditions, failing fast [ch7, ch8]

- Guard invariants with preconditions that fail loudly: a failing precondition reveals a bug; stop before corrupted state reaches the database.
- Validate configuration at startup.
- Test preconditions that carry domain meaning (an employee count can't go negative); skip purely technical ones.
- Expected business failures are outcomes, not exceptions (section 2).

## 11. Logging [ch8]

- **Support logging** (support staff, administrators, auditors) is a business requirement and observable behavior. List it in a domain logger with one method per business event, in domain language.
- Domain types don't call the domain logger: they raise a domain event and the dispatcher logs it. Shells may call it directly.
- **Diagnostic logging** is for developers and an implementation detail: out of domain types, added temporarily when debugging, ideally only for unhandled errors. Excess logging ruins signal to noise.
- Inject loggers explicitly.

## 12. Code pollution [ch11]

| Pollution | Instead |
|---|---|
| `if (isTestEnvironment)` switches, test flags in constructors | Separate implementations: real in production code, a fake in the test code |
| Test-only constructors, overloads or public mutators | Build objects in tests through the public API with factory helpers |
| Overridable members only so they can be mocked | Split the type (section 4) |
| Visibility hacks to reach private logic | Extract the logic into a type with its own public API |
| Global init/reset hooks for tests | Explicit dependency injection |

An interface that exists for a test fake is a much milder form: no code paths can run by accident.

## 13. Self-review checklist for code you generate

- [ ] Every business decision lives in a domain type or pure function that takes values (D1, D3, D4).
- [ ] Shells only read, call the core, commit once and dispatch (D1, D2, D12).
- [ ] No clock, random, ID generator, globals or I/O inside domain code (D3, D9).
- [ ] Each client goal is one public call; invariants can't be bypassed; no needless public mutators (D5).
- [ ] Commands return nothing (or only an outcome); queries change nothing (D6).
- [ ] Messages to unmanaged dependencies go out only when something happened (D7).
- [ ] New interfaces exist only for unmanaged dependencies or genuine multiple implementations (D8).
- [ ] Third-party SDKs for unmanaged dependencies sit behind an owned adapter (D8).
- [ ] No ambient context, test-only code, circular dependencies or extra layers (D9, D10, D11).
- [ ] Support logging goes through a domain logger; no diagnostic logging in the domain (D14).
- [ ] Unit tests for the core and an integration test for the shell's happy path are part of the change (T1, T2).
