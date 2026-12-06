---
name: functional-core-imperative-shell
description: Use when designing, writing, refactoring or reviewing production code in any language that combines business decisions with I/O (jobs, handlers, application services, controllers, schedulers, dispatchers, workers). Applies functional core / imperative shell, read -> decide -> act: decisions are pure functions or domain methods over values that return closed decision types or result values; a thin shell gathers inputs, calls the core and carries out the decision. Also holds the production-code design rules D1-D14 (encapsulation, humble objects, domain events, interfaces only where they pay, explicit dependencies, one unit of work). Language-neutral; language skills add syntax and library specifics. Pairs with khorikov-testing.
---

# Functional core, imperative shell (and design for testability)

Every business operation has three stages: the shell **reads** (database, clock, external queries), the core **decides** (pure code over values), the shell **acts** (persists, sends, logs). The core makes every decision; the shell makes none.

Rules D1-D14 below are binding; `references/design.md` has the reasoning, worked shapes and checklists. Tests for this code follow the **khorikov-testing** skill (rules M, T). Language skills say how to express these shapes idiomatically (sum types, result types, interfaces, time injection). If this skill and a language skill disagree on syntax or library choice, the language skill wins; on design rules, this one wins. `[chN]` = chapter in Khorikov's *Unit Testing Principles, Practices, and Patterns*.

## 1. Core rules (the decide part)

1. **Values in, values out.** Inputs are plain values: immutable records, primitives, value objects, results of earlier I/O. No repositories, database sessions, HTTP clients, loggers, service locators or config readers. (D3, D4)
2. **No hidden inputs.** No ambient clock, random numbers, generated IDs, environment, globals. The shell reads the clock **once per operation** and passes `now` in; same for IDs and randomness. (D9)
3. **Small value records in, not entity graphs.** Core functions take small immutable structures holding exactly the data the decision needs; the shell builds them from loaded entities. Inputs are explicit in the signature, and the core can't trigger a hidden lazy query or fail on an unloaded relation.
   - Allowed: methods on a domain object that read and change **that object's own** state.
   - Not allowed: following relations or reaching through a second object it wasn't handed.
   - The core never constructs the framework's or ORM's own persistence type as output. It returns a description of the outcome; mapping is shell work.
4. **Return the decision, don't perform it.** The output tells the shell everything it needs. If the shell must inspect it and decide more, that decision belongs in the core.
5. **Expected outcomes are values.** Success-or-reason as a result type; three or more outcomes as a closed decision type (section 3). Exceptions/panics only for bugs and broken preconditions. (D4, D13)
6. Domain objects may change their **own** in-memory state, as long as they do no I/O.

## 2. Shell rules (the read and act parts)

1. **Gather, call, act.** Load everything the decision needs, call the core, carry out the result. The shell's only branching is dispatch on the decision. No condition on business data.
2. **Exhaustive dispatch.** Handle every case of the decision type; the default branch fails loudly, so a new outcome can't be silently ignored.
3. **One unit of work** per business operation, committed once at the end. (D12)
4. **Side effects stay in the shell:** persistence, messages to unmanaged dependencies (from domain events or decision data), support and diagnostic logging. (D14)
5. **Unexpected errors bubble up to the boundary** (request handler, job loop). Don't catch them mid-stack to log and convert into an error result: that turns bugs into ordinary results and moves logging away from the boundary. The boundary catches, logs once with full detail and shows a safe message. **Expected failures are values**: when a lookup may legitimately find nothing, use a lookup that returns "absent" and map it to an error result; don't catch the exception of a throwing variant. (D4, D13, D14)
6. **Keep it humble.** The shell is wide but shallow. If it grows decisions, move them into the core instead of testing it with mocks. (D2)

## 3. Modelling decisions (language-neutral)

| Situation | Shape |
|---|---|
| Success, or a reason why not | A result/either type (the repo's existing one) |
| Three or more distinct outcomes | A **closed sum type**: tagged union / sealed hierarchy / enum with payload / interface only the package can implement |
| Something happened that external systems must hear about | Domain events, recorded by the domain, dispatched by the shell |
| Yes/no guarding a domain operation | `canX` plus `x` with a precondition (CanExecute/Execute) |
| Several effects to carry out | A list of instruction values the shell interprets (keep the vocabulary small) |

Decision types are immutable values with value equality, so tests compare whole decisions. Pseudocode:

```
type ActionStep = NothingToDo | Cancel | ResolveDueDate(taskId)    // closed: shell must handle all

shell:
  step = decide(snapshot)                       // core
  match step:
    NothingToDo   -> return
    Cancel        -> action.cancel(); commit(); return
    ResolveDueDate(id) -> due = lookupDueDate(id)   // I/O the decision asked for
                          act(whenDue(due, now))    // core step 2
    _             -> fail("unhandled step")     // exhaustive
```

## 4. When the decision needs data halfway through [D7]

1. **Load it up front** if cheap.
2. Otherwise **split the decision into steps**: core step 1, the shell does the I/O step 1 asked for, then core step 2.
3. **Never** inject the out-of-process dependency into the core.

## 5. Design rules (D)

- **D1 Separate decisions from side effects.** Shell reads, core decides, shell acts. The core's output carries everything the shell needs. Keep side effects in memory until the end of the operation. [ch6, ch7]
- **D2 Code is deep or wide, never both.** Classify by complexity/domain significance vs number of collaborators: **domain model and algorithms** (deep, few collaborators), **shells** (wide, no decisions: handlers, application services, endpoints, jobs, consumers, repositories), **trivial code**, **overcomplicated code** (deep and wide). Never produce overcomplicated code; split it with the **Humble Object** pattern. [ch7]
- **D3 The domain model has no out-of-process collaborators**, directly or through an interface: no repositories, DB sessions, HTTP clients, file system, caches, message buses, support loggers, clock, random, global mutable state. Domain types never load or save themselves (no Active Record). One to three in-process collaborators are fine. [ch7]
- **D4 Prefer pure functions with explicit inputs and outputs.** Hidden inputs (time, DB reads, mutable fields, globals) and hidden outputs (mutations, exceptions for expected outcomes) hurt reading and testing. Check: could the call be replaced by its return value? Model domain concepts with rules as immutable value objects validated once at creation. [ch6]
- **D5 Encapsulate.** Make invalid use impossible. The public API equals the observable behavior: minimum operations and state; each client goal takes **one** public call; no public mutators that bypass invariants; no mutable internal collections exposed; tell, don't ask. Never widen the API for tests. [ch3, ch5, ch11]
- **D6 Command-query separation.** A method either changes state or returns data without side effects. [ch5]
- **D7 Conditional logic in shells.** When the core needs data mid-decision you can't have domain testability, shell simplicity and performance all at once. Never trade away testability by injecting I/O into the domain. Load up front when cheap; otherwise split into steps with **canX/x** and **domain events** (immutable, past-tense values recorded by the domain and dispatched by the shell to unmanaged dependencies only when something happened). Logic that can't live in the domain (uniqueness checks against the database, reactions to external call failures) stays in the shell and is covered by integration tests. [ch7]
- **D8 Interfaces only where they pay**: for unmanaged dependencies (so they can be mocked) and for genuine abstractions with two or more implementations. A single-implementation interface over a domain type, in-process service or managed dependency violates YAGNI (unless a repo rule requires it). An interface on a domain type signals domain types are being mocked. Never loosen visibility or add overridability just for mocking. Wrap third-party SDKs for unmanaged dependencies in your own thin adapter. [ch8, ch9, ch11]
- **D9 Inject dependencies explicitly** (constructor or argument). No ambient context (global clocks, global loggers, service locators). Read the time once at the start of the operation in the shell and pass values to the domain. Same for IDs and randomness. [ch8, ch11]
- **D10 No code pollution**: no test-only flags, environment switches, constructors or hooks, and no visibility hacks to reach private logic. [ch11]
- **D11 Structure**: give the domain an explicit boundary (package/module); dependencies point inward (application services depend on the domain, never the reverse; external systems reach the domain only through application services); about three layers (domain, application services, infrastructure) with no pass-through layers; no circular dependencies (return a value instead of calling back). [ch5, ch8]
- **D12 Persistence**: one unit of work (transaction/session) per business operation, committed once by the shell at the end, so writes are atomic. Reconstruction and mapping logic belongs in the ORM mapping or a factory, not in the shell. Reads don't need the domain model; plain queries are fine. Schema and reference data live in versioned migrations under source control. [ch7, ch10]
- **D13 Fail fast**: guard invariants with preconditions, validate configuration at startup. A failing precondition means a bug, not a business outcome. [ch7, ch8]
- **D14 Logging.** **Support logging** (read by support staff, auditors or the business) is observable behavior: express it through a dedicated domain logger with one method per business event, called by shells or dispatched from domain events, never from inside the domain. **Diagnostic logging** (for developers) stays out of domain types, is used sparingly (ideally unhandled errors only) and is never asserted on. [ch8]

## 6. Workflow for generating or changing production code

1. Identify the business operation, its client and the client's goal. Classify the code (D2) and each dependency (see khorikov-testing section 3).
2. Shape it as **read, decide, act** (D1). Name the outcomes and write the decision type first. Work inside-out: core and its unit tests first, then the thin shell.
3. Give each client goal one public operation enforcing all invariants (D5). Use value objects for domain concepts with rules.
4. Introduce interfaces only for unmanaged dependencies or real multiple implementations (D8).
5. Write the tests in the same change, per khorikov-testing: output- or state-based unit tests for the core; one integration test per scenario for the shell if the repo has database test infrastructure (otherwise say so, don't mock the database).
6. In existing code, follow local conventions but don't extend a violation (don't add decisions to a fat handler). Refactor what you touch when cheap and safe; propose larger refactors instead of doing them unasked.
7. Self-check: decisions free of I/O and clock reads? core takes value records, builds no entities? one call per client goal? shell has no business conditionals? dispatch exhaustive? one commit per operation? expected failures are values? no new single-implementation interfaces over in-process or managed code? no test-only production code? no circular dependency? no diagnostic logging in the domain?

## 7. Review checklist

Report in the khorikov-testing review format (`references/review.md` there): Must fix / Should fix / Consider (Blocking / Suggestions / Nitpicks alongside a repo review skill), with rule IDs.

- **Must fix:**
  - The shell decides: a condition on business data in a job, handler or service beyond dispatching on a decision. (D1, D2)
  - A mapper containing rules (filtering on business data, outcome-changing defaults, precedence). Move the rule into the core.
  - The core does I/O or depends on a repository, DB session, HTTP, logger or service locator. (D3)
  - The core reads the clock, random or ID generators. (D9)
  - Expected outcomes thrown as exceptions, or returned as "nothing" when callers need the reason. (D4)
- **Should fix:**
  - A core function takes entity graphs, follows relations, reaches into an object it wasn't handed, or builds ORM entities as output. (D3, D4)
  - The decision type is too thin, so the shell decides further.
  - Dispatch not exhaustive.
  - Several commits in one business operation. (D12)
  - A rule checked in the shell but not enforced by the domain (no canX/x precondition). (D7)
- **Consider:**
  - Ceremony around trivial decisions.
  - A sum type where a result type is enough, or the other way round.
  - Diagnostic logging that could move out of the core. (D14)
  - Code that catches unexpected errors mid-stack to log and convert them, or "not found" handled by catching an exception. (Shell rule 5)

Always propose a concrete rewrite (core signature, decision type, shell dispatch) and point out what is done well.
