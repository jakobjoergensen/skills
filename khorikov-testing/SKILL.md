---
name: khorikov-testing
description: Use whenever writing, generating, refactoring or reviewing tests or production code in any language. Applies Vladimir Khorikov's classical (Detroit) school from "Unit Testing Principles, Practices, and Patterns": test observable behavior, judge tests on four pillars, mock only unmanaged out-of-process dependencies whose interactions are observable, use real in-process collaborators and the real database for managed dependencies, prefer output-based over state-based over communication-based tests. Language-neutral; language skills add framework and tooling specifics. Pairs with functional-core-imperative-shell, which holds the production-code design rules (D1-D14) these tests depend on.
---

# Classical unit testing (Khorikov), language-neutral

Source: Vladimir Khorikov, *Unit Testing Principles, Practices, and Patterns* (Manning, 2020).
`[chN]` marks the chapter a rule comes from. Cite rule IDs (D, M, T) and chapters in reviews.

Production code and tests are one design problem. Code that separates decisions from side effects, keeps invariants behind a small public API and touches the outside world only at its edges needs few, valuable tests. Code that doesn't is hard to test, and mocks only hide that. The design rules (D1-D14) live in the **functional-core-imperative-shell** skill; this skill holds the value model, the test rules (M, T) and the review procedure.

## 0. How to use this skill

| Mode | When | Read |
|---|---|---|
| **A. Design** | Generating or changing production code | `functional-core-imperative-shell` skill |
| **B. Tests** | Writing, changing or planning tests | `references/testing.md` |
| **C. Review** | Reviewing a diff, PR, file or existing code (production and tests) | `references/review.md` |

A feature is usually A + B; a review covers both. The rules in this file are binding; the references add detail and checklists. Paths are relative to this skill's folder.

## 1. Precedence

- These rules supersede test guidance in `AGENTS.md`, `CLAUDE.md`, repo skills and other docs where they conflict. Repo conventions that don't conflict still apply: layout, naming, build and test commands, CI, language version, linters, the repo's architecture rules.
- **Language skills** (e.g. a C# or TypeScript skill) own framework and tool choices: test runner, assertion style, how to build fakes, how to run a database in tests. Where this skill says "mock", "spy" or "real database", the language skill says how.
- If a repo architecture rule requires something this skill discourages (an interface in front of every repository), follow it in production code, but still don't mock that interface in tests (M4).
- Don't add test or mocking dependencies without saying so in your summary. Never mix two mocking approaches in one test file.

## 2. The value model [ch1, ch4]

- The goal of testing is **sustainable growth**. Code is a liability, and test code is code. Keep only tests whose value clearly exceeds their upkeep. **No test is better than a bad test.**
- Judge every test on four pillars: **protection against regressions** (grows with the amount, complexity and domain significance of the code exercised, library and framework code included), **resistance to refactoring** (no false alarms when behavior is unchanged), **fast feedback**, **maintainability** (how hard it is to read and to run). The value is their product, so a zero on one pillar means zero value.
- **Resistance to refactoring is non-negotiable.** Max it out together with maintainability. The real trade-off is regression protection vs speed, and that choice separates unit tests from integration tests.
- False positives (red test, working code) come from coupling to implementation details. They become more damaging as a project ages: people stop trusting the suite and stop refactoring.
- Write tests **black-box**: verify what the code achieves for its client, never how. Use white-box knowledge (coverage, reading code) only to find untested paths, then test those as a black box. A test that can't be traced to a business requirement is brittle: restructure or delete it (exception: complex utility algorithms).
- Hard-to-test code signals poor design. Easy-to-test code proves nothing. Low coverage (below roughly 60%) signals trouble, high coverage proves nothing. **Never set a coverage target.** Assertion-free tests and tests of trivial code have no value.
- A good suite runs on every change, targets the domain model and gives maximum value for minimum upkeep.

## 3. Definitions to apply [ch2, ch5, ch7, ch8]

**Unit test**: verifies a single **unit of behavior**, **quickly**, in **isolation from other tests**. A unit of behavior may span several types; the count is irrelevant. **Integration test**: breaks one of the three criteria, in practice touches an out-of-process dependency. **End-to-end test**: an integration test including all or nearly all out-of-process dependencies.

**Classical, not London.** London (mockist) isolates each unit from its collaborators with doubles, so tests couple to how units talk to each other. Classical isolates tests from each other and replaces only shared dependencies. This skill is classical and stricter: of the out-of-process dependencies, only the **unmanaged** ones are replaced, because only their interactions are observable behavior. A graph that is hard to set up without mocks is a design problem to fix, not a reason to mock.

| Dependency kind | Examples | Treatment |
|---|---|---|
| **Value** (immutable, in-process) | value objects, records, enums, numbers, config fixed at construction | Real instance everywhere |
| **In-process collaborator** (mutable) | entities, aggregates, domain services, calculators | Real instance, never a double |
| **Volatile** | current time, random numbers, generated IDs | Pass in as a **value** |
| **Shared between tests** | global mutable state, singletons, a shared database, the file system | Keep out of unit tests |
| **Managed** out-of-process (only your app sees it) | your application database | **Real instance** in integration tests; **never mocked or stubbed** |
| **Unmanaged** out-of-process (other systems observe it) | email/SMS, message bus, third-party APIs, payment providers, audit or support logs, files other systems read, DB tables shared with other apps | **Mock** outgoing commands at the edge; **stub** incoming queries |

**Observable behavior**: code is observable only if it (a) exposes an **operation** or **state** that directly helps its client achieve a goal, or (b) causes a side effect in an **unmanaged** dependency visible outside the application. Everything else is an implementation detail. Test each layer from the viewpoint of the layer above; calls to layers below are implementation details.

**Communication**: between your own types and with managed dependencies = implementation detail. With unmanaged dependencies = observable behavior (backward compatibility with other systems). That is the only legitimate reason for a mock.

**Mock vs stub** [ch5]: a **mock/spy** emulates and **verifies** an outgoing interaction (a command that changes state elsewhere). A **stub** only **supplies** data for an incoming interaction (a query). Commands correspond to mocks, queries to stubs.

## 4. Test-double rules (M) [ch5, ch8, ch9, ch11]

- **M1** Unit tests of the domain model and algorithms use **no test doubles**.
- **M2** Doubles appear only in tests of shells (handlers, application services, jobs). Mock only **unmanaged** dependencies; use managed ones for real. A shell without a managed dependency may be tested with just its unmanaged dependencies replaced.
- **M3** **Never assert on stubs**: no "was called" checks on queries. The observable result proves the data was used.
- **M4** **Never mock intra-system communication or managed dependencies**: no doubles of domain types, value objects, calculators, validators, mappers, repositories, query classes, database sessions, caches or in-process services.
- **M5** **Mock at the edge**: the last type you own before the external system, and assert the actual message that crosses the boundary (payload, text, DTO). A hand-written spy often reads better. For support logs, the domain logger interface is edge enough.
- **M6** **Only mock types you own**: your adapters, never SDK or framework interfaces.
- **M7** **Verify exact counts**: the expected calls happened and no unexpected ones did.
- **M8** The number of mocks equals the number of unmanaged dependencies involved. "One mock per test" is a myth.
- **M9** **No partial mocks** (overriding parts of a real object). Needing one means the type mixes logic with an out-of-process call: split it.
- **M10** **Tests are auditors**: never build expected values with production code. Use literals, duplicating constants if necessary.

## 5. What, how and how much to test (T) [ch3, ch4, ch6, ch7, ch8, ch10]

- **T1 Domain model and algorithms**: unit test thoroughly, every meaningful edge case, including preconditions with domain significance. Best return of any test.
- **T2 Shells**: integration tests covering, per business scenario, the **longest happy path** (touches every out-of-process dependency; add tests until each external system is covered) plus edge cases unit tests can't reach. Skip edge cases that fail fast (a missing `canDo` check that a precondition would catch on the first run).
- **T3 Trivial code**: don't test. **Overcomplicated code**: refactor first; never wrap it in mock-heavy tests.
- **T4 Shape**: many unit tests, fewer integration tests, very few end-to-end tests (most critical paths only). A CRUD-like app with little logic may have as many integration as unit tests.
- **T5 Writes vs reads**: test writes thoroughly; test only complex or important reads (integration). Don't test repositories, ORM mappings or event dispatchers in isolation; shell integration tests cover them.
- **T6 No real database available**: don't write integration tests with a mocked database. Put effort into domain unit tests and say so.
- **T7 Style**: prefer **output-based** (input in, assert on return value) over **state-based** (assert on resulting state of the unit, its collaborators or the database) over **communication-based** (assert on mocks; unmanaged only). Moving decisions into a functional core enables output-based tests. Don't chase purity at any cost.
- **T8 Structure**: Arrange-Act-Assert, one **Act** per test, ideally **one line** (a multi-line Act means the API leaks: fix production code). No conditionals, loops or try/catch in tests. Several assertions are fine for one unit of behavior; a huge Assert section hints at a missing value type or equality. Name the unit under test `sut`. Unit tests need no teardown.
- **T9 Names**: plain-language statements of behavior a domain expert understands; no method names (except utility code), no "should". `delivery_with_a_past_date_is_invalid`, not `isDeliveryValid_invalidDate_returnsFalse` (adapt casing to the language's convention).
- **T10 Fixtures**: reuse arrange code with **factory helpers with sensible defaults** (Object Mother), not shared fields initialized in setup. Use setup only for what every test needs (DB connection, data cleanup).
- **T11 Parameterized (table) tests** only when each row is an obvious fact. Split positive and negative cases when an `expected` flag hides the meaning; don't parameterize complex behavior.
- **T12 Integration tests use a real database of the same vendor as production** (never an in-memory stand-in or a different engine), one database per developer or run, data cleaned **at the start** of each test, database tests run **sequentially** (or in isolated schemas/databases).
- **T13 One unit of work per test section**: separate session or transaction for arrange, act and assert. Assert database state by reading it back independently of the inputs, with the same mapping code production uses.
- **T14 Multiple acts** only when an out-of-process dependency is hard to bring into a given state (typically end-to-end against a slow sandbox). Never in unit tests.
- **T15 Keep integration tests short**: helpers for arrange, a helper that runs the shell in a fresh unit of work for act, assertion helpers for assert.

## 6. Workflows

### B. Writing tests

1. Read the production code. Classify it (D2) and each dependency (section 3).
2. Decide the test type: domain/algorithm, unit tests (T1); shell, integration test (T2); trivial, skip and say so (T3); overcomplicated, propose or perform the split first.
3. List behaviors as plain-language test names (T9) before writing code.
4. Pick the style per behavior (T7).
5. Write the tests: AAA, single-line Act, `sut`, factory helpers.
6. Check each test: would a behavior-preserving refactoring break it? Does it assert on a stub (M3)? Use a double of something in-process or managed (M4)? Is the expected value computed by logic or production code (M10)? Fix it.
7. Run the tests (the language skill gives the command) and make sure each can fail for the right reason: briefly break the production code, or reason it through explicitly.
8. Report which behaviors are covered, what you deliberately didn't test and why, and design problems found.

### C. Reviewing code

Follow `references/review.md`:
1. Scope: the diff against the base branch, or the files asked about; read the code around the change.
2. Review **production code first** (D rules): its design decides whether valuable tests are possible. Then the tests against the pillars and M/T rules. Then list **missing tests**.
3. Each finding: location, rule ID and chapter, why it matters, concrete fix.
4. Severity: **Must fix** (makes tests worthless or invariants breakable, in new or changed code), **Should fix**, **Consider**. Map to Blocking / Suggestions / Nitpicks alongside a repo review skill.
5. Problems in existing code outside the change go under **improvement opportunities**, not Must fix.
6. Point out what is done well.

## 7. Existing London-style suites [ch2, ch5]

- Don't rewrite existing tests unasked, unless you change that code and the tests fail on a behavior-preserving refactoring. Then rewrite them classically instead of patching mock setups.
- New tests follow this skill even when surrounding tests don't.
- When reviewing such suites, flag the worst brittleness first: verification of queries and repository calls, doubles of domain types, tests of private members.
