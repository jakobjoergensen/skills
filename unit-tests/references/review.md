# Reviewing code for testable design and valuable tests

Companion to SKILL.md workflow C (language-neutral; language skills add tool-specific checks). Use it for reviews of diffs, pull requests, single files and existing code, in
production code as well as tests. Cite rule IDs: D1 to D14 from the functional-core-imperative-shell skill, M1 to M10 and T1 to T15 from SKILL.md and the chapter
(`[chN]`) so the author can look up the reasoning.

## 1. Procedure

1. **Scope.** For a branch: `git diff <base>...HEAD --stat` (or the VCS equivalent), then the full diff (the base is usually the repo's
   integration branch). For existing code: the files or folders you were asked about. Read the code around each
   change too: a two-line change to a fat handler is still a change to overcomplicated code.
2. **Intent.** Which business operations does the code implement or touch? Who is the client, what is its goal?
3. **Map.** For each non-trivial class or method in scope, note its type of code (D2) and its dependencies
   (managed, unmanaged, in-process, volatile). A short table in your head or in the review helps everyone:

   | Code | Type | Dependencies | How it should be tested |
   |---|---|---|---|
   | `User.changeEmail` | domain | `Company` (in-process) | unit, state-based |
   | `ChangeEmailHandler.handle` | shell | DB (managed), bus (unmanaged), domain logger (unmanaged) | integration, happy path |

4. **Production code** against section 3. Do this first: the design decides whether valuable tests are possible.
5. **Tests** against section 4.
6. **Missing tests** against section 5.
7. **Write the findings** in the format of section 6. Each finding names the location, the rule and chapter, the
   concrete risk, and the smallest change that fixes it.
8. **Check your claims.** If you say a test breaks on refactoring, name a behavior-preserving refactoring that
   breaks it. If you say a branch is untested, point at the branch. If you are unsure whether something is
   observable behavior (who reads this log? which system consumes this table?), ask instead of asserting.

## 2. Severity

| Severity | Use for | Typical examples |
|---|---|---|
| **Must fix** | New or changed code that makes tests worthless (no resistance to refactoring or no protection) or lets callers break invariants | "was called" checks on queries; doubles for domain types, repositories or the database session; tests of private members; in-memory database instead of the production DBMS; assertion-free or tautological tests; expected values computed with production code; a public API that needs two calls for one goal; public setters that bypass a rule; I/O or clock reads added to domain logic; test-only code in production |
| **Should fix** | A clear gain in design or test value | business decisions in a shell, handler or job; CQS violations; new single-implementation interfaces over in-process or managed code; partial mocks; mocks not at the edge or without count checks; missing unit tests for domain edge cases; missing happy-path integration test; several acts in one test; fixtures in constructors; rigid test names; diagnostic logging in domain classes; ambient context; circular dependencies |
| **Consider** | Minor readability and consistency | AAA layout, `sut` naming, factory method defaults, readability of parameterized tests, grouping of assertions |

- Raise "decisions in a shell" to **Must fix** when the logic is domain-significant and has no tests, or is
  tested only through mocks.
- Together with a repo review skill: Must fix maps to **Blocking**, Should fix to **Suggestions**, Consider to
  **Nitpicks**.
- Problems in existing code outside the change are never Must fix. List them under "Improvement opportunities".
- Group repeated findings ("12 handler tests verify repository calls, e.g. A, B, C") instead of repeating them.

## 3. Production code checklist

### 3.1 Decisions vs side effects (D1, D2, D3, D7)

- [ ] **A shell, handler, job or service makes business decisions**: branching on domain data, calculations,
  business-rule validation, state transitions. Why: overcomplicated code that can only be tested through mocks of
  managed dependencies [ch7]. Fix: move the decision into the domain class that owns the data, or into a pure
  policy; the shell reads, calls the core, saves once and dispatches.
- [ ] **Domain code uses an out-of-process dependency**, directly or through an interface: repository, database session,
  an HTTP client, files, cache, bus, email, support logger, service locator. Why: the domain stops being unit
  testable without mocks [ch7]. Fix: the shell loads the data and passes values; outputs leave as return
  values or domain events.
- [ ] **Hidden inputs in decision code**: the ambient clock, ID generators, random numbers,
  environment variables, global mutable state, configuration read inside the method [ch6, ch11]. Fix: pass values in;
  read the clock in the shell.
- [ ] **Active Record**: an entity loads or saves itself [ch7].
- [ ] **Reconstruction or mapping logic in the shell** (raw rows or DTOs to domain objects with casts and
  indexing). Fix: ORM mapping, or a domain factory with unit tests [ch7].
- [ ] **The shell creates out-of-process dependencies itself** (constructing an SMTP client, HTTP client or database session inline), which blocks integration tests from substituting the unmanaged ones. Fix: inject them.
- [ ] **Messages to unmanaged dependencies are sent unconditionally**, or before it's known that something
  changed. Why: external systems receive messages for non-events [ch7]. Fix: domain events.
- [ ] **A rule is checked in the shell but not enforced in the domain** (the domain method can be called
  without the check). Fix: CanExecute/Execute with a precondition [ch7].
- [ ] **An out-of-process dependency was injected into the domain because data is needed only sometimes.** Fix:
  load it up front if cheap; otherwise split the decision into steps (D7).

### 3.2 Encapsulation and API design (D4, D5, D6, D13)

- [ ] **One client goal takes several public calls**, in a particular order, or with preparation on the caller's
  side (normalize, compute, then set) [ch3, ch5]. Fix: one public operation that does all of it.
- [ ] **Public setters or fields on state with rules; mutable internal collections exposed.** Fix: non-public
  mutators and intention-revealing methods; return read-only views or copies.
- [ ] **Public members that serve no client goal**, including members made `public` or `internal` for tests.
- [ ] **Dead code**: private members or branches that no public path reaches [ch11]. Fix: delete them.
- [ ] **Ask-then-act in callers**: code reads several properties of an object, decides, then mutates it. Fix:
  tell, don't ask; move the operation to the object.
- [ ] **Misplaced responsibility / missing abstraction**: awkward signatures (a method returning another object's
  new state), data and behavior split across classes, a complex private method [ch7, ch11]. Fix: introduce the
  class that owns the data and the behavior; extract complex private logic into its own class.
- [ ] **Primitive obsession for concepts with rules** (e-mail, money, personal ID numbers, date ranges). Fix:
  immutable value objects validated at creation (D4).
- [ ] **CQS violations**: queries with side effects, commands that return data the caller then depends on [ch5].
- [ ] **Exceptions for expected business outcomes.** Fix: `Result` values; keep exceptions for bugs (D4, D13).
- [ ] **Invariants without preconditions**, so invalid states are possible [ch7].

### 3.3 Dependencies and interfaces (D8, D9, D10)

- [ ] **A new single-implementation interface over a domain class, in-process service or managed dependency**
  (YAGNI) [ch8], unless a repo rule requires it.
- [ ] **An interface on a domain class** (a `User` interface, an `Order` interface): someone is mocking domain classes [ch8].
- [ ] **Overridable members that exist only for mocking** [ch8, ch11].
- [ ] **Third-party SDK types for unmanaged dependencies used directly** in shells or domain code, or an
  adapter that leaks SDK types [ch9]. Fix: an owned adapter in domain terms.
- [ ] **One adapter with two responsibilities** (SDK plumbing plus the application's message formats), or message
  formats scattered across the code base [ch9].
- [ ] **Ambient context**: static loggers, static clocks, service locators, static accessors for request state [ch8, ch11].
- [ ] **Code pollution**: test flags, test-only constructors, visibility hacks to reach private logic, reset hooks [ch11].

### 3.4 Structure and persistence (D11, D12)

- [ ] **Domain logic outside the domain boundary** (shells, web-layer extension methods, SQL) [ch8].
- [ ] **Pass-through layers** with no responsibility of their own [ch8].
- [ ] **Circular dependencies**, callbacks [ch8]. Fix: return a value.
- [ ] **Non-atomic writes**: several commits or transactions in one business operation, or a commit before
  all steps have succeeded [ch10].
- [ ] **Repositories with their own connections or long lifetimes** outside the unit of work [ch10].
- [ ] **Reads routed through the rich domain model** where a projection would do (Consider) [ch10].
- [ ] **Schema or reference data changed outside migrations**, or a committed migration edited [ch10].
- [ ] **Writes to tables other systems read** changed without treating them as a contract [ch8].

### 3.5 Errors and logging (D13, D14)

- [ ] **Missing preconditions** for invariants; swallowed errors; configuration validated lazily deep in the code [ch8].
- [ ] **Support or audit logging** done with generic generic logger strings scattered in the code or from inside domain
  classes, instead of a domain logger fed by shells and domain events [ch8].
- [ ] **Diagnostic logging clutters domain classes**, or logging stands in for tests [ch8].

## 4. Test checklist

### 4.1 Test doubles (M1 to M10)

- [ ] Doubles for **in-process collaborators**: domain objects, value objects, calculators, validators,
  mappers, factories, in-process services.
- [ ] Doubles for **managed dependencies**: repositories, query classes, database sessions, data access
  classes, caches.
- [ ] "Was called" verification on **queries** (stubs).
- [ ] Any **mock in a unit test of domain code**.
- [ ] Mocks of **intermediate wrappers** instead of the edge; assertions on wrapper calls where the message content
  matters.
- [ ] No **exact count / no-other-calls** check on mocks of unmanaged dependencies.
- [ ] Mocks of **types the team doesn't own** (SDK clients, HTTP transport internals, ORM sets).
- [ ] **Partial mocks** (spying on or overriding parts of a real object).
- [ ] **Expected values built with production code** (formatters, message builders, constants).
- [ ] Contortions to keep **"one mock per test"**.

### 4.2 Coupling to implementation details

- [ ] Private members tested through reflection or visibility hacks; members made public for tests [ch11].
- [ ] Assertions on internal state that production code never reads [ch11].
- [ ] Assertions on call order or on interactions between the team's own classes [ch5].
- [ ] Assertions on internal structure (types of sub-components), generated SQL text, source code, diagnostic log
  calls, or exception messages that aren't part of the contract [ch4].
- [ ] The expected value is computed with the same algorithm as production (leaking domain knowledge) [ch11].
- [ ] The test can't be traced to a business requirement [ch4].

### 4.3 Structure and readability (T8 to T11)

- [ ] Several acts; `if`, `switch`, loops or `try/catch` in a test.
- [ ] An Act longer than one line. Report it also as a production finding (D5).
- [ ] Shared fixtures in the constructor or fields; base classes doing test-specific setup; factory methods in a base class.
- [ ] Names like `method_scenario_expected`, names with "should", method names in test names, vague names.
- [ ] Theories that mix positive and negative cases behind an `expected` flag, or are too generic to state one fact.
- [ ] Huge Assert sections: a missing value object, or several behaviors in one test.
- [ ] The SUT isn't recognizable among many objects (`sut` naming), magic values (Consider).

### 4.4 Value

- [ ] Assertion-free tests and tautologies (`assert true`, asserting a freshly constructed object is non-null) [ch1, ch4].
- [ ] Tests of trivial code: auto-properties, DTOs, plain constructors [ch4, ch7].
- [ ] Tests that exist only to raise coverage [ch1].
- [ ] Slow "unit" tests: file system, network, database, sleeps [ch2].
- [ ] Nondeterminism: the real clock, unseeded randomness, order assumptions, shared static state [ch2, ch11].
- [ ] Skipped tests without a reason and a tracking issue.

### 4.5 Integration tests (T12 to T15)

- [ ] An in-memory provider or SQLite instead of the production DBMS [ch10].
- [ ] One session reused across arrange, act and assert, or assertions through the context the SUT used [ch10].
- [ ] Cleanup at the end, rollback-wrapped tests, no cleanup, dependence on pre-existing data or test order [ch10].
- [ ] Parallel execution against a shared database [ch10].
- [ ] Database state not verified (only the return value is asserted), or verified through the input objects
  instead of being read back [ch8].
- [ ] Integration tests for edge cases that unit tests could cover; a happy path that isn't the longest one; an
  external system never exercised [ch8].
- [ ] Repositories or event dispatchers tested in isolation [ch10].
- [ ] Several acts without a hard-to-manage out-of-process dependency [ch8].
- [ ] End-to-end tests that check the database directly instead of through the application [ch8].

## 5. Missing tests checklist

For each gap, propose the test type and a name in the style of T9.

- [ ] Domain logic in scope without unit tests for its edge cases: each decision branch, boundary values, preconditions
  with domain meaning (T1).
- [ ] New value objects with non-trivial validation rules and no tests.
- [ ] A write scenario in a shell without an integration test of its longest happy path (T2).
- [ ] A new interaction with an unmanaged dependency that no test verifies (content and count) (M5, M7).
- [ ] A support or audit logging requirement that no test verifies (D14).
- [ ] Complex or important read queries without an integration test (T5).
- [ ] A bug fix without a test that reproduces the bug at the lowest sensible level (a unit test when the bug is in
  domain logic).

## 6. Output format

```
## Testable design and test review: <branch, PR or files>

**Summary**: <1 to 2 sentences: what the code does and the overall verdict>
**Code map**: <only non-trivial classes: name, type of code (D2), how it should be tested>

### Must fix
- `path/file:42` (D5, ch5) <What is wrong>. Why: <the risk: which invariant can break, or which refactoring
  causes a false positive, or what bug would slip through>. Fix: <concrete change, with a short code sketch if useful>.

### Should fix
- ...

### Consider
- ...

### Missing tests
- <behavior>: <unit | integration> test, e.g. `Changing_email_from_corporate_to_non_corporate`

### Improvement opportunities in existing code (outside this change)
- <prioritized by domain significance and change frequency; grouped>

### Done well
- <specific good decisions, e.g. "decision logic returned as a value from a pure function, tested output-based">
```

## 7. Reviewing existing code (not a diff)

- Start with a map of the area by type of code (D2). Prioritize: overcomplicated code with high domain significance
  that changes often; tests that break on behavior-preserving refactorings; untested domain logic.
- Propose incremental steps rather than a rewrite: (1) extract decisions into domain classes or pure functions and
  unit test them; (2) thin the shell down to read, decide, act; (3) replace mock-heavy shell tests with one
  integration test per scenario; (4) delete tests without value.
- Don't rewrite unless asked, and don't drown the reader: group similar findings and show two or three examples.

## 8. Writing good findings

Weak:

> This test uses mocks. Use the classical style.

Strong:

> `user_shell_tests:31` verifies that `userRepository.save(...)` was called once (M4, ch8). The repository talks to
> the application's own database, a managed dependency, so the test fails if `Save` is replaced by a bulk update
> even though nothing observable changed, and it doesn't prove the new e-mail was stored. Fix: move the e-mail
> rules into `User.ChangeEmail` and unit test them state-based; cover the shell with one integration test
> that runs against the real database and reads the user back through a fresh session.

Weak:

> Handler has too much logic.

Strong:

> `change_email_handler:18-27` decides the user type and adjusts the company's employee count next to the
> database and SMTP calls (D1, D2, ch7). This is overcomplicated code: the rule can only be tested through a mocked
> database session. Fix: `user.ChangeEmail(newEmail, company)` makes the decision and records `EmailChangedEvent`; the
> handler saves once and dispatches events. Unit test `User`; one integration test for the handler.
