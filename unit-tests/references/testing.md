# Writing tests

Companion to SKILL.md (rules M1-M10, T1-T15). Read before writing or changing tests. Examples are neutral pseudocode; the language skill gives the framework, fake and assertion specifics. `[chN]` = chapter in Khorikov's book.

## 1. Choosing what and how to test [ch4, ch7, ch8, ch10]

| Code (see D2) | Test type | Preferred style | Test doubles |
|---|---|---|---|
| Domain model, value objects, algorithms, factories with hidden branching | Unit tests, all meaningful edge cases | Output-based, then state-based | None (M1) |
| Shells: handlers, application services, endpoints, jobs, consumers | Integration tests: longest happy path per scenario, plus edge cases unit tests can't reach | State-based on the database, communication-based for unmanaged dependencies | Mocks/spies for unmanaged commands, stubs for unmanaged queries, never for managed or in-process |
| Trivial code | None | | |
| Overcomplicated code | None until split (design.md, humble object) | | |

- **Balance:** cover as many edge cases as possible with unit tests; one or two integration tests per scenario prove the pieces work together. Pyramid shape; simple CRUD apps form a rectangle, and that's fine.
- **Longest happy path:** the success path touching the most out-of-process dependencies. If no single path touches all, add tests until each external system is exercised once.
- **Fail fast instead of a test:** an edge case whose wrong handling crashes immediately and can't corrupt data needs no integration test (the shell forgets `canX()`; the precondition in `x()` fails on the first run). The precondition itself gets a unit test.
- **End-to-end** only for the most critical functionality and only when unit plus integration can't give the same protection. Run against the deployed app, check unmanaged dependencies directly and the database only through the application. Run them late in the build. Exception: an API whose only out-of-process dependency is its database can afford more.
- **Writes vs reads:** test writes thoroughly; test only complex or important reads, with integration tests.
- **Repositories and event dispatchers:** no tests of their own; shell integration tests run through them. Extract real complexity into a pure function or factory and unit test that.
- **No real database possible:** don't write integration tests with a mocked database (they verify which repository methods the shell calls). Invest in domain unit tests and say so.

## 2. The three styles [ch6]

| | Output-based | State-based | Communication-based |
|---|---|---|---|
| Verifies | the return value of a pure function | final state of the unit, its collaborators or the database | calls the unit made to mocks |
| Resistance to refactoring | Best | Needs care: bigger API surface | Needs the most care: unmanaged, inter-system calls only |
| Maintainability | Best: tiny tests | Medium | Worst: setups, verifications, mock chains |
| Typical target | functional core, calculators, policies | domain objects, the database in integration tests | message bus, SMTP, third-party APIs, support logs |

```
test "discount_for_a_customer_with_gold_status_is_ten_percent":
  discount = calculateDiscount(customer(status = Gold), now = FIXED_NOW)    // one-line Act
  assert discount == 10

test "changing_email_to_a_corporate_domain_makes_the_user_an_employee":    // state-based, no doubles
  company = aCompany(domain = "corp.com", employees = 1)
  sut = aUser(email = "u@example.com", type = Customer)
  sut.changeEmail("u@corp.com", company)
  assert sut.type == Employee
  assert company.employeeCount == 2
  assert sut.events == [EmailChanged(userId = sut.id, newEmail = "u@corp.com")]
```

The real `Company` is used: no fake and no check of which `Company` methods `User` called.

## 3. Test doubles [ch5, ch8, ch9, ch11]

What to do with each dependency of a shell under integration test:

| Dependency | Treatment |
|---|---|
| Domain objects, value objects, domain services, factories, mappers | Real |
| Own database, repositories, query classes, sessions, caches | Real (a cache is just another implementation detail) |
| Unmanaged, outgoing command (send email, publish message, charge card, write support log) | Mock or spy at the edge; verify payload and exact count |
| Unmanaged, incoming query (look up address, exchange rate) | Stub; never verify |
| Time, IDs, randomness | Fixed values or a fake clock |
| Diagnostic logger | No-op logger, never asserted |

- **Mock at the edge** (M5). If a `MessageBus` type formats the text and calls a low-level `Bus` adapter, double the `Bus` and assert the text external systems receive. Doubling the `MessageBus` would leave formatting untested and couple the test to your own types.
- **Spies at the edge** read better than call-verification DSLs and are reusable. A hand-written recording fake is usually best.
- A double that is both stub and mock (answers a query and receives a command) is a mock: verify only the command.
- **Tests are auditors** (M10): a spy compares to literals, not to the production message builder. Duplicate constants rather than reference production code, or you get tautologies.
- **Logging:** verify support logging through the domain logger interface (the fact and data matter, not exact wording). Never verify diagnostic logging.
- **Only mock types you own** (M6): never HTTP client internals, SDK clients or ORM sets.
- Avoid: partial mocks (M9), simulating side effects of in-process code, "any argument" matchers where the argument is part of the contract, doubles for anything marked Real above.

```
spy = RecordingBus()                       // edge adapter implemented by hand
shell = ChangeEmailHandler(db = realDb, messageBus = MessageBus(spy), logger = fakeDomainLogger)
shell.handle(userId, "u@corp.com")
assert spy.sent == [ "The user u@corp.com has changed email to ..." ]    // literal, exact count
```

## 4. Test structure [ch3]

- **Arrange, Act, Assert** (Given-When-Then is the same). In TDD, writing the assertion first can help.
- **One Act per test.** Several act/assert pairs mean several behaviors: split. Integration tests may have several acts only when an out-of-process dependency is hard to bring into the needed state (T14).
- **The Act is one line.** Two or more lines mean the API leaks and the client must remember to call things together. Fix production (D5).
- **No conditionals, loops or try/catch** in tests, not even integration tests. Use table tests and the framework's expect-error assertion.
- **Arrange** is usually largest. When it exceeds act plus assert combined, extract factory helpers.
- **Assert:** several assertions are fine for one unit of behavior. A long list of field assertions suggests a missing value type or equality; compare whole values (only when the type is genuinely a value).
- Name the unit under test **`sut`**.
- Blank lines between sections in short tests; `// Arrange` `// Act` `// Assert` comments when a section has internal blank lines.
- **No teardown** in unit tests; integration tests clean up at the start.

## 5. Naming [ch3]

- No rigid `[Method]_[Scenario]_[Result]` policy. Describe the scenario to a non-programmer who knows the domain.
- Normal grammar, including articles, words separated per language convention.
- Leave out the method name (an implementation detail that breaks on rename). Exception: utility code without domain meaning.
- State a fact ("is"), not a wish ("should be").
- Be specific about what makes the case special ("past date", not "invalid date").
- Walk-through: `isDeliveryValid_invalidDate_returnsFalse` -> `delivery_with_invalid_date_should_be_considered_invalid` -> `delivery_with_past_date_should_be_invalid` -> `delivery_with_past_date_is_invalid` -> `delivery_with_a_past_date_is_invalid`.

## 6. Fixtures and reuse [ch3, ch10]

- Shared fixtures in setup methods or fields couple tests (changing shared setup breaks others) and hide the arrange step. A test must be readable alone, and changing one test must not affect another.
- Use **factory helpers** that let each test state what matters, with defaults for the rest:

```
aUser(email = "user@example.com", type = Customer, isEmailConfirmed = false)
test: sut = aUser(type = Employee)          // only the relevant value is visible
```

- This is the **Object Mother** pattern. A Test Data Builder reads slightly better but costs boilerplate; prefer Object Mother with named/default arguments where the language has them.
- Helpers live in the test file by default; move to a shared helper only when duplication across files hurts. Not in a base class.
- Use setup/base classes/shared fixtures only for what virtually every test needs and doesn't influence the outcome: the database connection and per-test cleanup in integration tests.
- Avoid magic values: name them through parameters or constants.

## 7. Parameterized (table) tests [ch3]

- Group facts that differ only in data; each row is a test case in its own right.
- Keep positive and negative cases together only when the input makes each row's meaning obvious. An `expected` boolean that flips between rows usually means split. For complex behavior, don't parameterize.
- Where the framework limits data to constants, pass simple offsets (`daysFromNow`) instead of runtime objects, or use the framework's data-provider mechanism.

## 8. Assertions

- One logical assertion (one behavior) per test; several physical assertions are fine.
- Compare value objects and records as whole values.
- Don't assert exact error messages unless the message is part of the contract. Assert the error type or a domain property such as an error code.
- Prefer result values over thrown errors for expected failures: output-based tests are simpler.
- Don't assert order unless order is in the contract.

## 9. Integration tests with a real database [ch8, ch10]

Infrastructure checklist:
- The **same DBMS vendor** as production (version or edition may differ). Never an in-memory provider or a different engine as a stand-in: they behave differently and cause false positives and false negatives.
- A **separate database per developer or run**, ideally local (a container is fine). Schema and reference data come from the migrations.
- Data is cleaned **at the start** of each test, by a hand-written delete script in foreign-key order that removes regular data and keeps reference data. Not at the end (skipped when a run crashes), not by restoring backups (slow), not by wrapping the test in a never-committed transaction (differs from production). Isolated schemas per test are an acceptable alternative that avoids cleanup.
- Database tests run **sequentially** (one group, parallelism off), or in isolated databases/schemas so they can't interfere.
- One unit of work per section (T13): arrange data saved through its own session, the shell runs in a fresh session exactly as in production, assertions read through another fresh session (otherwise ORM caching can hide missing writes).
- Assert database state by reading it back independently of the input objects, using the same repositories and mappings production uses: that exercises writes and reads.

```
test "changing_email_from_corporate_to_non_corporate":
  // Arrange: own session
  withSession(s -> { company = createCompany("corp.com", 1, s); createUser("u@corp.com", Employee, company, s) })
  spy = RecordingBus(); logger = fakeDomainLogger()
  // Act: fresh session, as in production
  withSession(s -> ChangeEmailHandler(s, MessageBus(spy), logger).handle(userId, "new@gmail.com"))
  // Assert: fresh session, read back
  withSession(s -> { user = users(s).find(userId); company = companies(s).find(companyId)
                     assert user.email == "new@gmail.com" and user.type == Customer and company.employeeCount == 0 })
  assert spy.sent == [ "The user new@gmail.com has changed email ..." ]
  assert logger.events == [ UserTypeChanged(userId, from = Employee, to = Customer) ]
```

Notes:
- Only the edge (`RecordingBus`) is replaced; the production `MessageBus` runs.
- The test covers the longest happy path only. The "confirmed email" case is covered by unit tests plus fail fast.
- If the repo already has integration test infrastructure, follow it. Where it falls short of the checklist, keep new tests as close to it as possible and mention the gap.
- If there is none, say so and ask before building it. Never fall back to mocking the database.
- **Tables shared with other applications** are unmanaged: verify writes with mocks or by asserting the exact rows the other application relies on.

## 10. Time in tests [ch11]

- Domain code receives time as a value, so tests pass fixed values (`2026-10-01T12:00:00Z`). Never read the real clock in a test.
- Shell code that takes a clock service gets a fake clock you can advance.
- No sleeps, real timers or waiting for wall-clock time. Language skills name the facility for fake time and concurrency.

## 11. Canonical examples

**Classical vs London.** A London test of `Customer.purchase(store, product, quantity)` would double `Store`, stub `hasEnoughInventory` and verify `removeInventory`. **Don't write that:** `Store` is an in-process collaborator, `removeInventory` is an intermediate step, not a client goal, and the test breaks on any internal reshuffle. Classical: real `Store` with stock, assert `success` and the store's remaining stock.

**Output-based calculator.** Expected values are hard-coded, precomputed results, not the algorithm repeated in the test (`min(count * 0.01, 0.2)`). Get expected values from a domain expert, a specification or the legacy system's output.

**A stub used correctly.** In a shell's integration test, an unmanaged read-only dependency (an exchange-rate service) is stubbed to return a rate; the test asserts the converted amount in the database and never "was the rate service called". The conversion itself (`money.convertTo(currency, rate)`) is a pure function with its own unit tests and no doubles.

## 12. Anti-patterns

| Anti-pattern | Why it hurts | Instead |
|---|---|---|
| Doubles for domain types, value objects, calculators, validators, mappers | Couples tests to intra-system calls: false positives | Real instances (M1, M4) |
| Mocking or stubbing the database, repositories, query classes, sessions, caches | Managed dependency: implementation detail, little protection | Integration test on a real database (M4, T12), or move logic into the domain |
| "Was called" check on a query or stub | Over-specification | Assert on the result (M3) |
| Mocks in unit tests of the domain | The domain shouldn't have out-of-process dependencies | Refactor (D3) |
| Mocking an intermediate wrapper (message bus type, event dispatcher) | Less protection, more coupling | Mock or spy the last owned type (M5) |
| Mocking SDK or framework types | You don't control their behavior; upgrades ripple | Own adapter (M6) |
| No check for unexpected calls | Extra messages break the contract too | Exact counts (M7) |
| Partial mocks, mocking concrete types | The type has two responsibilities | Split it (M9) |
| Testing private members (reflection, loosening visibility) | Couples to implementation | Test through the public API, or extract a type |
| Exposing private state for assertions | Same | Assert what production observes |
| Recomputing the expected value with the algorithm | Leaks domain knowledge; can't tell bugs from changes | Hard-code precomputed values |
| Building expected messages with production code | Tautology | Literals (M10) |
| Asserting internal structure (call order, sub-component types), generated SQL text, source code | Brittle: tests how, not what | Assert the end result |
| Test-only code in production | Code pollution | D10 |
| Several acts, conditionals, loops in a test | Verifies several things, hard to read | Split, table tests (T8) |
| Multi-line Act | The API leaks | Fix the production API (D5) |
| Shared fixtures in setup or fields; a "god" base class | Coupled tests, hidden arrange | Factory helpers (T10) |
| `Method_Scenario_Expected` names, "should" | Coupled to code, hard to read | T9 |
| Assertion-free tests, tautologies, tests of trivial code, tests for coverage | No value, real cost | Delete (T3) |
| In-memory or different-engine database | Different behavior | Same vendor (T12) |
| One session across arrange, act and assert | Differs from production; caching hides bugs | T13 |
| Cleanup at the end, or a never-committed wrapping transaction | Skipped cleanup; differs from production | Clean at the start (T12) |
| Database tests running in parallel against one database | Tests interfere | Sequential or isolated (T12) |
| Separate tests for repositories or event dispatchers | High cost, overlapping protection | Covered by shell tests (T5) |
| Asserting diagnostic log calls | Implementation detail | Only support logging via the domain logger (D14) |
| Global clocks or loggers set up by tests | Shared state, code pollution | Explicit injection (D9) |
| Real clock, sleeps, real timers in tests | Nondeterministic and slow | Fixed values, fake clock |
| Order assertions when order isn't in the contract | Brittle | Order-insensitive comparison |
| Exact error-message checks not in the contract | Brittle | Error type and domain properties |
| "One mock per test" | A myth based on "unit = class" | One mock per unmanaged dependency involved (M8) |
| Skipped tests hiding failures | Erodes trust | Fix or delete; if skipping briefly, give a reason and a tracking issue |

## 13. Existing London-style suites [ch2, ch5]

- Don't rewrite existing tests unless asked, or unless you change that code and they fail on a refactoring that kept behavior. Such a test proved it was coupled to implementation: replace it with a classical one instead of fixing the mock setup.
- Write new tests by this skill even when surrounding tests don't follow it.
- To improve such a suite, start with tests that cause false positives most often: verification of queries and repository calls, doubles for domain types, tests of private members. Replace them with domain unit tests plus one shell integration test per scenario.
