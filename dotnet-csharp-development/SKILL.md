---
name: dotnet-csharp-development
description: "Use for any C#/.NET task that writes, generates, refactors or reviews C# code, production code or tests, including code reviews of new and existing code. Modern C# style and idioms for C# 12 to 14, covering layout, naming, var, records, primary constructors, collection expressions, expression-bodied members, ternaries and switch expressions, pattern matching, nullable reference types, async and CancellationToken, exceptions, LINQ and EF Core. Design and test rules stay with the khorikov-testing and functional-core-imperative-shell skills."
---

# Modern C# style and idioms

This skill decides how C# is written: syntax, idioms, naming, layout, nullability and async. What the code does and
how it is structured (functional core, encapsulation, tests) is decided by the `khorikov-testing` and
`functional-core-imperative-shell` skills. Where they overlap, they win on design and this skill wins on syntax.

The rules are binding. The examples show the intended shape, and section 16 puts it all together. The skill is a work
in progress: when a case isn't covered, pick the most modern idiom the project's language version allows that a reader
still understands at a glance, and mention the choice.

## 1. Scope and precedence

- **Applies to** all C# you write or change, production code and tests, and to reviews.
- **Build-enforced repo settings win**: `.editorconfig` rules with warning or error severity, analyzers, StyleCop,
  `TreatWarningsAsErrors`. When one conflicts with this skill, follow the repo and mention the conflict.
- **This skill supersedes softer guidance**: `AGENTS.md`, `CLAUDE.md`, `REVIEW.md` and other repo docs, repo skills, "match the
  surrounding style", and code samples in other skills, which illustrate design rather than formatting.
- **Language version first.** Before using newer syntax, find the project's effective C# version and nullable setting:
  `dotnet msbuild <project>.csproj -getProperty:LangVersion -getProperty:Nullable`. Without an explicit
  `<LangVersion>` (project file or `Directory.Build.props`), the target framework decides: `net8.0` → C# 12,
  `net9.0` → C# 13, `net10.0` → C# 14, .NET Framework and `netstandard2.0` → C# 7.3. Use every stable feature up to
  that version (section 12) and nothing above it. Never raise `LangVersion` or the target framework, and never use
  `preview`, unasked.

## 2. Layout and formatting

- **File-scoped namespaces** (`namespace Billing.Reminders;`) in new files.
- **Usings** at the top, outside the namespace: `System.*` first, then alphabetical, no blank lines between them, none
  unused. Don't add usings that `ImplicitUsings` already provides.
- **One top-level type per file**, named after the type. Exception: small records and enums that exist only as the main
  type's inputs and outputs may share its file, e.g. a policy with its input record and decision type.
- **Member order**: constants, fields, constructors, properties, public methods, private methods. A private helper goes
  below the first method that uses it.
- **Braces** for every `if`, `else`, `for`, `foreach`, `while`, `do`, and `lock` body, also when it is a single
  statement. Allman style (each brace on its own line), four-space indentation, never `{ return; }` on one line:
  ```csharp
  if (invoice is null)
  {
      return InvoiceErrors.NotFound(invoiceId);
  }
  ```
- **Blank lines**: one between members and one after a closing brace that is followed by another statement. Never two
  in a row, and none right after an opening brace or before a closing one. Exceptions: no blank line between consecutive
  one-line properties in a class, record or struct, or between the members of an interface.
- **Guard clauses** instead of nesting: invert the condition and return early. No `else` after a block that ends in
  `return`, `throw`, `break` or `continue`.
- **Short headers stay on one line**: a constructor initializer (`private Run() : base(default)`) and a generic
  constraint (`public abstract class Entity<TId>(TId id) : IEquatable<Entity<TId>> where TId : struct`) go on the
  declaration line when they fit. With one parameter per line, `: base(id)` gets its own line.
- **Long boolean expression bodies** start the next line with `=>`, then one `&&` or `||` operand per line.
- **Very long lines**: lines up to about 150 characters can stay unwrapped. When something doesn't fit, wrap it like this:
  - parameter and argument lists: one per line, indented one level, the closing parenthesis after the last one;
  - expression bodies: break after `=>` and indent one level (long boolean bodies: see above);
  - fluent and LINQ chains: one call per line, each line starting with `.`;
  - ternaries: the `?` and `:` parts start the continuation lines;
  - binary operators (`&&`, `||`, `??`, `+`) start the continuation line.
  ```csharp
  public sealed class ReminderSender(
      BillingDbContext db,
      IEmailGateway emailGateway,
      TimeProvider timeProvider)
  ```
- **No `#region`.** Split the type instead.
- **Comments say why, not what.** No commented-out code and no XML doc comments that repeat the member name. XML docs
  belong on the public API of shared libraries.

## 3. Naming

| Kind | Style | Example |
|---|---|---|
| Namespace, type, method, property, event, enum member, local function | PascalCase | `ReminderPolicy.Decide` |
| Constant (`const`, or `static readonly` used as a constant) | PascalCase | `MaxReminders` |
| Private field, instance or static | `_camelCase` | `_reminders` |
| Local, parameter, primary constructor parameter | camelCase | `dueDate` |
| Interface, type parameter | `I` prefix, `T` prefix | `IEmailGateway`, `TKey` |

- **`Async` suffix** on methods that return `Task`, `ValueTask` or `IAsyncEnumerable<T>`. Not on test methods, MVC/API
  controller actions, event handlers, or names an interface or framework dictates.
- **Booleans** read as a question: `IsPaid`, `HasFiller`, `CanBeCancelled`.
- **Acronyms**: PascalCase (`Html`, `Cpr`, `Id`)
- **Whole words**, also for lambda parameters: `invoice => invoice.DueDate`, not `x => x.DueDate` or `inv`.
- **English** for identifiers.
- **Test methods** are named by the `khorikov-testing` skill (T9): underscored sentences, exempt from PascalCase and the
  `Async` suffix.

## 4. Types and declarations

- **`var`** for every local whose initializer already has the type you want. Write the type only when the initializer
  needs a target type, or when the variable should deliberately have a different type than the expression:
  ```csharp
  var invoice = new Invoice(number, dueDate);          // not: Invoice invoice = new(number, dueDate);
  var overdue = await FindOverdueAsync(today, cancellationToken);
  List<Invoice> selected = [];                         // collection expressions need a target type
  ErrorOr<DateOnly> dueDate = source switch { ... };   // the arms convert to the declared type
  ```
- **Target-typed `new()`** where the type is already written: fields, properties, and the result of an expression-bodied
  member (`=> new() { ... }`). Locals use `var` instead. Avoid `new()` as an argument unless the parameter type is
  obvious.
- **Name the type in a ternary branch**: `: new RunId(value)`, not `: new(value)`.
- **Collection expressions** for empty and literal collections, and to combine collections:
  - `[]` for empty collections, dictionaries included, instead of `new List<T>()`, `Array.Empty<T>()` or
    `Enumerable.Empty<T>()`; `[a, b, c]` instead of `new[] { ... }` or `new List<T> { ... }`. A local then gets an
    explicit type: `List<Invoice> selected = [];`, not `var selected = new List<Invoice>();`.
  - Spreads to combine: `[first, .. rest]`, `[.. existing, added]`.
  - Materializing a query: `[.. query]` when it goes straight into a return value, argument, field or property on one
    line.
- **Records** for immutable data: DTOs, request and response models, messages, domain events, and the value records
  and decision types of a functional core.
  - `sealed record`, positional when there are no invariants; `readonly record struct` for tiny values such as ids;
    `with` for modified copies.
  - A type with invariants gets a private constructor and a static factory that returns a result, because a
    positional record's public constructor skips validation.
  - Closed decision types are an abstract record with a private constructor and nested sealed records
    (`functional-core-imperative-shell` §3).
  - Value equality stops at collection properties, which compare by reference.
  - Never a record for an EF Core entity: value equality confuses change tracking.
- **Classes are `sealed`** unless designed for inheritance. Never seal EF Core entities or their partials while
  lazy-loading or change-tracking proxies are in use, since the proxies derive from them.
- **Pure logic without state** (policies, calculators, mappers) lives in a `static class`. A private helper that uses
  no instance state is `static`.
- **Primary constructors** for dependency injection in services, handlers, controllers, jobs and adapters. Use the
  parameters directly (no `_field` copies) and never assign to them. Types that validate arguments or guard
  invariants use an explicit constructor or a factory.
- **Members**:
  - always write the accessibility modifier (interface members excepted) and use the smallest one that works;
  - fields are `private`, and `readonly` whenever possible; data is exposed through properties (`{ get; }`,
    `{ get; init; }`, `{ get; private set; }`);
  - `required` with `init` for DTOs and options classes that object initializers or binders populate.
- **`field` keyword** (C# 14) instead of a hand-written backing field when an accessor needs logic:
  ```csharp
  public string Name
  {
      get;
      set => field = value.Trim();
  }
  ```
- **Extension members**: from C# 14, new extensions are `extension(...)` blocks, which also allow extension properties.
  Existing `this`-parameter extension methods stay as they are.
- **Constants** instead of magic values (`private const string DefaultCulture = "da-DK";`). Static lookup tables that
  never change are `FrozenDictionary`/`FrozenSet` (.NET 8+).
- **Enums**: singular names, plural for `[Flags]`. Persisted or externally visible enums get explicit values and are
  never renumbered.
- **Tuples** only in private helpers and deconstruction; public members return records.
- **Dates**: `DateOnly` and `TimeOnly` for pure dates and times in new code where the surrounding types allow it.
- **No `dynamic`**, and `object` only when the value really can be anything.

## 5. Expressions and control flow

- **Expression-bodied members** whenever the body is a single expression: methods, properties, indexers, operators,
  local functions and single-assignment constructors. Don't contort multi-step logic into one expression to get one.
- **Ternaries** for every choice between two values, in a return, an assignment, an argument or an expression body.
  That includes an `if` that returns early followed by a single `return`:
  ```csharp
  return user is null ? UserErrors.NotFound(userId) : user;
  ```
  - Never nest ternaries. Three or more outcomes are a switch expression.
  - Keep the `if` when a branch is itself a multi-line expression, such as a switch expression or a long LINQ chain.
  - Never `condition ? true : false`.
- **Switch expressions** to map values, **switch statements** only for side effects, and patterns instead of
  `if`/`else if` chains on the same value.
- **Exhaustive switches.** A switch over a closed set (an enum, a decision type) ends in an arm that can't swallow a new
  case: `_ => throw new UnreachableException()` (`default: throw new UnreachableException();` in a statement) when the
  case is impossible, or an error value (`_ => ReminderErrors.UnknownType(type)`) when an unknown value can come from
  stored data or input. Never a quiet fallback value.
- **Pattern matching**:
  - `is null` and `is not null` instead of `== null` and `!= null`;
  - type patterns instead of `as` plus a null check, or `is` plus a cast;
  - property patterns (`{ Status: Status.Open, Lines.Count: > 0 }`), relational and logical patterns
    (`is >= 0 and < 10`, `is Status.Open or Status.Pending`), list patterns (`is [var single]`).
- **Expression trees** (EF Core `IQueryable` lambdas) support none of the above, nor `?.`, switch expressions or
  collection expressions. Use `== null`, `!= null` and plain operators there.
- **Null operators**: `?.`, `??`, `??=`, `?? throw`, and from C# 14 null-conditional assignment
  (`invoice?.Note = note;`).
- **Object initializers** instead of setting members one by one after `new`. State with rules changes through methods
  (functional-core-imperative-shell D5).
- **Strings**:
  - interpolation instead of concatenation or `string.Format`; raw string literals (`"""`) for multi-line text, JSON,
    SQL and text with quotes; `nameof(...)` for member and parameter names;
  - compare with `==` (ordinal) or an explicit `StringComparison` (`OrdinalIgnoreCase` for identifiers), never by
    calling `ToLower()` or `ToUpper()`;
  - machine-readable text (keys, file names, protocol values) is formatted with `CultureInfo.InvariantCulture`; the
    current culture is for text that users read;
  - constant regular expressions use `[GeneratedRegex]` (.NET 7+), not `new Regex(...)`.
- **Loops and LINQ**: method syntax to filter, map and aggregate, with method groups where they read well
  (`.Select(ToField)`); `foreach` for side effects, never `.ToList().ForEach(...)`; index and range operators
  (`items[^1]`, `text[..5]`); `out var`, deconstruction and discards (`_`).
- **`using` declarations** (`using var stream = ...;`, `await using var connection = ...;`) instead of `using` blocks,
  unless the resource must be released before the end of the scope.
- **Result types** (`ErrorOr`, `Result`): check `IsError`/`IsFailure` in a guard clause and return early, rather than
  building long fluent `Then`/`Bind` chains. For `ErrorOr` specifically, see the `error-or` skill for its full API
  (`Then`/`Match`/`Switch`/`Else`/`FailIf` and the rest) — this section is about when to prefer the guard-clause
  style over the fluent chain, not the chain's own syntax.

## 6. Nullable reference types

- New projects enable them (`<Nullable>enable</Nullable>`).
- In a project where they are disabled, don't switch them on project-wide unasked. New files start with
  `#nullable enable`. In files without it, write no `?` on reference types (warning CS8632).
- Annotate honestly: `T?` only where null is a valid value. Return empty collections, never null. Lookups that can miss
  are named `Find…` and return null when nothing matches; `Get…` throws.
- No `!` to silence a warning: fix the flow or the annotation. The exception is a value the framework sets, such as
  `= null!` on an EF Core navigation property.
- `[NotNullWhen(true)]` on the `out` parameter of a `TryX` method.
- Guard arguments only where null can arrive from unannotated code (oblivious callers, deserialization):
  `ArgumentNullException.ThrowIfNull(invoice)`.

## 7. Async and cancellation

- **Async all the way.** No `.Result`, `.Wait()` or `.GetAwaiter().GetResult()` on tasks, no `async void` except event
  handlers, and no `Task.Run` to make request code look asynchronous. If a synchronous caller can't become async, say
  so instead of blocking.
- A pass-through method may return the task directly (`=> inner.GetAsync(id, cancellationToken)`). Await it when the
  method has a `using` or `try`, or does anything after the call.
- `Task` and `Task<T>` by default. `ValueTask` only when an interface demands it or a measured hot path usually
  completes synchronously.
- Independent I/O runs concurrently with `Task.WhenAll`, but never on the same `DbContext`, which isn't thread-safe.
- No `ConfigureAwait(false)` in application code (console apps, services, games and ASP.NET Core all have no
  synchronization context to escape; only classic WinForms/WPF/legacy ASP.NET do). Reusable libraries use it
  consistently.
- **In a real-time game loop, none of this section applies to the hot path.** The fixed-timestep simulation step is
  synchronous end to end (no `async`/`await`, no `Task`, no `CancellationToken`) so that a frame's timing stays
  deterministic and a stray `await` can't let the next step start before the last one finished. This section governs
  everything *around* the loop instead: asset and level loading, save/load, settings I/O, and any networking —
  exactly the boundary a loading screen already implies. Async code there still follows every rule below.
- **CancellationToken**:
  - Every async method that does I/O, or calls something that accepts a token, takes
    `CancellationToken cancellationToken` as its **last** parameter. That includes interface methods: repositories,
    queries, services, gateways, handlers and jobs. Pure and synchronous code takes none.
  - No default value in application code, so the compiler makes every caller pass it on. Exceptions, which you mention
    in your summary: the public API of a reusable library takes `= default`, and so may a token added to an existing
    method whose many callers lie outside the change.
  - Forward it to every call that accepts one: `ToListAsync(cancellationToken)`, `SaveChangesAsync(cancellationToken)`,
    HTTP calls, `Task.Delay`.
  - Take it from the host: the action or endpoint parameter in ASP.NET Core (bound to `HttpContext.RequestAborted`),
    `stoppingToken` in a `BackgroundService`, the job framework's token, or — outside the game loop (see above) — a
    `CancellationTokenSource` owned by whatever UI lets the player cancel a load (a loading screen's cancel button),
    falling back to one tied to the process exiting if nothing finer-grained exists.
  - After the point of no return (an e-mail sent, a payment captured, a message published), the writes that record it
    use `CancellationToken.None`, so a cancellation can't leave the side effect unrecorded.
  - `OperationCanceledException` isn't a failure: let it propagate. A catch-all at a boundary excludes it with
    `catch (Exception ex) when (ex is not OperationCanceledException)`.
  - Long CPU-bound loops call `cancellationToken.ThrowIfCancellationRequested()`.

## 8. Exceptions and logging

- Expected failures are values (`ErrorOr`, `Result`), exceptions are for bugs and broken preconditions, and unexpected
  exceptions bubble up to the boundary (`functional-core-imperative-shell` §2, functional-core-imperative-shell D4 and D13).
- Throw helpers instead of hand-written guards: `ArgumentNullException.ThrowIfNull`,
  `ArgumentException.ThrowIfNullOrWhiteSpace`, `ArgumentOutOfRangeException.ThrowIfNegative` (and `ThrowIfZero`,
  `ThrowIfGreaterThan` and the rest), `ObjectDisposedException.ThrowIf`.
- `UnreachableException` for code that must never run. Throw specific types (`InvalidOperationException`,
  `ArgumentException`), never `Exception` or `ApplicationException`. A custom exception type only when a caller catches
  it specifically.
- Rethrow with `throw;`, never `throw ex;`. Wrap only to add context, with the original as the inner exception. Catch
  specific types, use `when` filters, and never swallow an exception in an empty `catch`.
- With `Microsoft.Extensions.Logging`: message templates with PascalCase placeholders, never interpolation
  (`logger.LogWarning("Invoice {InvoiceId} has no contact", invoiceId)`); the exception goes first
  (`logger.LogError(ex, ...)`); `[LoggerMessage]` source-generated methods for frequent log statements. Other loggers:
  follow the repo. What to log, and where, follows functional-core-imperative-shell D14.

## 9. Collections, LINQ and EF Core

- Parameters take the least specific type the method needs: `IEnumerable<T>` when it is enumerated once,
  `IReadOnlyCollection<T>` or `IReadOnlyList<T>` when it is counted, indexed or enumerated more than once.
- Public members and record properties expose `IReadOnlyList<T>` or `IReadOnlyDictionary<TKey, TValue>`, never a
  mutable internal collection.
- Never enumerate an `IEnumerable<T>` twice; materialize it once.
- On materialized collections use `Count` and `Length` (`Count == 0`), not `Count()` or `Any()`.
- `FirstOrDefault`/`SingleOrDefault` plus a null check when a match may legitimately be missing; `First`/`Single` only
  when a missing match is a bug.
- **Projects with a database (EF Core)**, skip entirely otherwise:
  - async query methods with the token, and `AsNoTracking()` for read-only queries;
  - reads project into records with `Select` instead of loading entity graphs;
  - related data is loaded deliberately (`Include` or a projection), never by lazy loading inside a loop (N+1);
  - filter and page in the query, before `ToListAsync`, not in memory;
  - units of work and saving follow functional-core-imperative-shell D12.

## 10. Dependency injection, configuration and HTTP

- **Interfaces only when needed.** Inject concrete classes by default; don't create an interface for every service
  or repository. Extract one only when:
  - there are, or concretely will be, two or more implementations (a port with a real and a fake or alternative
    adapter);
  - the dependency is an unmanaged out-of-process dependency that tests substitute (khorikov-testing M-rules), so the
    boundary needs a seam;
  - a framework or library contract demands it (`IHostedService`, `IValidateOptions<T>`, `IEquatable<T>`).

  A class with a single implementation and no substitute is registered and injected as itself. Extract the interface at
  the consumer on the day the second implementation appears. Managed collaborators (your own domain and application
  classes, the database) are never mocked, so they never need an interface for testing. A one-implementation
  `IFooService`/`FooService` pair is a finding in reviews.
- Dependencies arrive through (primary) constructors. Resolving from `IServiceProvider` belongs in the composition root,
  not in application code (functional-core-imperative-shell D9).
- **Without a DI container** (a game's `Program.cs`/host wiring everything by hand, per that project's own
  architecture rules): the principle still applies, just without the container. One place — the entry point or the
  host's setup — constructs the object graph with explicit `new`s and passes the results down; game logic still
  never resolves a service locator or reaches for ambient state itself (functional-core-imperative-shell D9, D8 — a container is a
  genuine multi-implementation abstraction only when the project has one; don't add one to get "proper DI").
- Time comes from `TimeProvider` (.NET 8+), read once per operation and passed on as a value (functional-core-imperative-shell D9). A
  fixed-timestep game loop already reads its own clock once per step (the frame's `dt`/`now`) and passes it down
  through the call chain — the same rule, applied once per tick instead of once per request.
- **Projects with configuration validated at startup via the options pattern**, skip otherwise: options are bound
  and validated at startup,
  `services.AddOptions<T>().BindConfiguration(section).ValidateDataAnnotations().ValidateOnStart()` (khorikov-testing
  D13). A project without a DI container validates its config/tuning values the same way in spirit — fail fast at
  load time, in one place, rather than letting a bad value surface as a bug three systems downstream.
- `HttpClient` comes from `IHttpClientFactory` or a typed client, never `new HttpClient()` per call. Applies only to
  projects that make HTTP calls at all.

## 11. Tests

Test design follows `khorikov-testing`. Test code follows every rule above, plus:

- **Frameworks:** test projects use **xUnit** and assert with **Shouldly** (see the `shouldly` skill for the API and
  its traps). Don't mix in other assertion libraries (`Assert.*`, FluentAssertions) in the same project.
- **Test doubles use NSubstitute** (see the `nsubstitute` skill for the API), within the limits of `khorikov-testing`:
  - Only for **unmanaged** out-of-process dependencies, behind the port the application layer declares for them (a
    third-party API, a message bus, a process the system starts). In practice that means integration tests of shells.
  - Never in unit tests of the domain or a pure core (M1), and never for managed dependencies or in-process types:
    repositories, DbContexts, domain services, mappers (M4). Those are used for real.
  - Outgoing commands are mocks: assert the call with its actual message (`Received(1)` with the exact values or
    `Arg.Is<T>(...)`), and that nothing else was sent (M5, M8). Incoming queries are stubs: configure them with `Returns` and
    never assert on them.
  - A hand-written fake is the exception, used only when it clearly reads better than a substitute. Examples: a stateful
    simulation of an external system across many calls (rules it enforces, records it keeps), or a fake that has to do
    real work such as writing files or git commits. Say why in a short comment on the fake. Never double one
    dependency both ways in the same test file.
- **Layout:** production code lives under `src/` and test projects under `tests/`, both at the repository root.
  The test project tree mirrors the production tree: `src/Orders/Orders.Domain` is tested by
  `tests/Orders/Orders.Domain.Tests`, and a test class sits in the same relative folder and namespace as the class it
  tests, named `<Type>Tests`.
- **Internals:** production types stay `internal` unless another project needs them (section 13 says which layers are
  `public`). Never make a type `public` just so a test can reach it. The production project grants access with
  `InternalsVisibleTo`, preferably in the project file so it needs no attribute file:

  ```xml
  <ItemGroup>
    <InternalsVisibleTo Include="Orders.Domain.Tests" />
  </ItemGroup>
  ```

  Only the matching test project gets access, and the test project references the production project directly.
- Names per khorikov-testing T9 (section 3). Async tests return `Task`, never `async void`.
- Arrange, Act and Assert are separated by a blank line, without comments. Only when a section needs blank lines of its
  own, typically in a long integration test, are the sections labelled `// Arrange`, `// Act` and `// Assert`.
- Expected values are literals (`new DateTime(2026, 10, 12)`), never computed (khorikov-testing M10).
- Methods that take a token get `TestContext.Current.CancellationToken` (xUnit v3) or `CancellationToken.None`.

## 12. Features by version

| C# | .NET | Use |
|---|---|---|
| 10 | 6 | file-scoped namespaces, global usings, record structs, extended property patterns (`{ Address.City: "Aarhus" }`) |
| 11 | 7 | raw string literals, `required` members, list patterns, generic attributes, `file`-local types |
| 12 | 8 | primary constructors, collection expressions, `using` aliases for any type, default lambda parameters |
| 13 | 9 | `params` collections (`params ReadOnlySpan<T>`), `System.Threading.Lock` for lock objects, partial properties, `\e` |
| 14 | 10 | `extension` blocks, the `field` keyword, null-conditional assignment, `nameof(List<>)`, modifiers on simple lambda parameters, partial constructors and events |
| 15 | 11 | Preview until .NET 11 ships (November 2026): collection expression arguments, union types, closed hierarchies, extension indexers, labeled `break`/`continue`. Don't use them before the project targets C# 15 without `preview`; then revisit decision types (closed hierarchies, unions). |

Library APIs depend on the target framework, not the language version:

- .NET 6: `ArgumentNullException.ThrowIfNull`, `DateOnly`/`TimeOnly`, `MaxBy`/`MinBy`/`DistinctBy`/`Chunk`.
- .NET 7: `UnreachableException`, `[GeneratedRegex]`, `ArgumentException.ThrowIfNullOrEmpty`, `Order()`.
- .NET 8: `TimeProvider`, `FrozenDictionary`/`FrozenSet`, the `ArgumentOutOfRangeException.ThrowIf…` helpers,
  `ArgumentException.ThrowIfNullOrWhiteSpace`, keyed DI services.
- .NET 9: `Lock`, `CountBy`/`AggregateBy`/`Index()`, `Task.WhenEach`.
- .NET 10: `LeftJoin`/`RightJoin`, LINQ over `IAsyncEnumerable<T>` built in (`System.Linq.AsyncEnumerable`).

## 13. Projects and folders

**Module layout.** A module with real behavior is split into one project per layer, each referencing only the one
below it:

- `Orders.Domain`: entities, value objects, domain events and pure decisions. No package references except a result
  type such as `ErrorOr`.
- `Orders.Application`: use cases and the ports they declare. References `Orders.Domain`.
- `Orders.Infrastructure`: implements the ports (database, HTTP clients, processes, files) and exposes the module's DI
  registration. References `Orders.Application`.
- `Orders.Contracts`, only when other modules need something: the typed IDs and request types they use. Modules
  reference each other's Contracts only, never another module's Domain, Application or Infrastructure.

Because other modules see only Contracts, visibility follows the layer: Contracts and Domain types are `public`, and
so are the application's ports, use cases and the types their signatures use. Use cases then take primary constructors
and DI builds them without factories. Everything else, including the infrastructure's port implementations, stays
`internal`.

**Folders.** Organize a project's folders by feature, not by kind (no `Models/`, `Services/`, `Interfaces/`). A project
with about ten files or fewer stays flat. Past that:

- Application: a folder per use case with its request and result types (`Checkout/` holds `PlaceOrder`,
  `PlaceOrderRequest`, `PlacedOrder`), and a folder per port family with the types its signatures use (`Payments/`
  holds `IPaymentGateway`, `PaymentRequest`).
- Domain: a folder per aggregate, its domain events in `Events/` below it (`Carts/Events/`), and a folder per area of
  pure decisions (`Pricing/`).
- Infrastructure: a folder per technology (`Persistence/`, `Stripe/`, `Smtp/`).

Namespaces match folders (`Orders.Application.Checkout`). Never name a folder like a type inside it: C# then resolves
the simple name to the namespace, so a use-case folder takes an activity or area name (`Checkout/`, not `PlaceOrder/`).
Test projects mirror the same folders (section 11).

**New projects.** Only when you create a project:

- SDK-style, with `<Nullable>enable</Nullable>` and `<ImplicitUsings>enable</ImplicitUsings>`.
- Production projects go in `src/`, test projects in `tests/` at the repository root (section 11). A new test project is
  an xUnit project with Shouldly, mirrors the production project's folder, and gets `InternalsVisibleTo` from it.
- Inside an existing solution: its target framework and shared settings (`Directory.Build.props`, central package
  management); copy the newest comparable project.
- A new standalone solution: the latest LTS target framework (.NET 10 at the time of writing),
  `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`, `<AnalysisLevel>latest-recommended</AnalysisLevel>`,
  `<EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>`, and top-level statements in `Program.cs`.

## 14. Reviews

- Check the added and changed lines against this skill. Untouched code isn't a finding; mention widespread legacy style
  only when asked, as an improvement opportunity.
- Severity:
  - **Should fix**: rules that prevent bugs. Async and cancellation (section 7), exceptions (section 8), nullability
    (section 6), string comparison and culture, multiple enumeration, EF Core query shape, non-exhaustive switches.
  - **Consider**: pure style. Layout, naming, `var`, braces, expression bodies, ternaries, collection expressions.
  - A concrete bug found through these rules (a deadlock, a crash from `async void`, a side effect left unrecorded
    after a cancellation) is **Must fix**.
- Cite the section (`modern-csharp §5`), group repeated findings ("9 `== null` checks, e.g. A, B"), and show the corrected
  code.
- In a repo review skill's format, style findings go under its code quality heading, with Must fix, Should fix and
  Consider mapped to Blocking, Suggestions and Nitpicks, as in the `khorikov-testing` review format.

## 15. Before you finish

- [ ] No syntax or API above the project's language version and target framework.
- [ ] Braces on every block; a blank line after each block that is followed by more code.
- [ ] `var` locals, collection expressions, expression bodies, ternaries for two-way choices, no nested ternaries.
- [ ] `is null`/`is not null` everywhere except in expression trees.
- [ ] Every switch over a closed set ends in `UnreachableException` or an error value.
- [ ] Async methods end in `Async`, take `CancellationToken cancellationToken` last, and forward it.
- [ ] Classes and records are `sealed` unless designed for inheritance (or proxied by EF Core).
- [ ] Untouched code isn't restyled.

## 16. Reference examples

Two shapes, written as the rules above produce them: a back-end request handler, and an ECS
game's handler/system pair. Same rules, same syntax choices — only the collaborators differ.

### 16.1 Back end

```csharp
// ReminderPolicy.cs: a pure decision with its input and output types
namespace Billing.Reminders;

public sealed record ReminderInput(DateOnly DueDate, int RemindersSent, string? ContactEmail);

public abstract record ReminderDecision
{
    private ReminderDecision() { }

    public sealed record Wait : ReminderDecision;
    public sealed record Send(string Email) : ReminderDecision;
    public sealed record GiveUp : ReminderDecision;
}

public static class ReminderPolicy
{
    private const int MaxReminders = 3;

    public static ReminderDecision Decide(ReminderInput input, DateOnly today) => input switch
    {
        _ when today <= input.DueDate => new ReminderDecision.Wait(),
        { RemindersSent: < MaxReminders, ContactEmail: { } email } => new ReminderDecision.Send(email),
        _ => new ReminderDecision.GiveUp()
    };
}
```

```csharp
// ReminderSender.cs: the shell reads, lets the policy decide, then acts
using System.Diagnostics;
using Microsoft.EntityFrameworkCore;

namespace Billing.Reminders;

public sealed class ReminderSender(
    BillingDbContext db,
    IEmailGateway emailGateway,
    TimeProvider timeProvider)
{
    public async Task SendDueRemindersAsync(CancellationToken cancellationToken)
    {
        var today = DateOnly.FromDateTime(timeProvider.GetLocalNow().DateTime);
        var invoices = await db.Invoices
            .Where(invoice => invoice.PaidAt == null) // an expression tree: no `is null` here
            .ToListAsync(cancellationToken);

        foreach (var invoice in invoices)
        {
            switch (ReminderPolicy.Decide(invoice.ToReminderInput(), today))
            {
                case ReminderDecision.Send send:
                    await emailGateway.SendReminderAsync(send.Email, invoice.Number, cancellationToken);
                    invoice.MarkReminderSent(today);
                    await db.SaveChangesAsync(CancellationToken.None); // the e-mail is out, so always record it
                    break;
                case ReminderDecision.Wait or ReminderDecision.GiveUp:
                    break;
                default:
                    throw new UnreachableException();
            }
        }
    }
}
```
