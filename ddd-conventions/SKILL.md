---
name: ddd-conventions
description: Use when adding or changing domain types in a C#/.NET project that uses tactical DDD: aggregates, entities, value objects, strongly typed IDs, domain events, factory methods, and their EF Core mapping. Defines the shared base types, the aggregate shape, validation with ErrorOr, how events leave the aggregate, and what not to model as DDD. Complements functional-core-imperative-shell (design), khorikov-testing (tests), error-or (results), dotnet-csharp-development (syntax).
---

# DDD conventions (C#/.NET)

Tactical DDD is how the domain core is modeled in modules that have behavior. It is not applied everywhere (section 1). Design rules live in `functional-core-imperative-shell`, test rules in `khorikov-testing`/`shouldly`, the `ErrorOr` API in `error-or`, syntax in `dotnet-csharp-development`. This skill only decides the domain shapes.

## 1. Where to apply it

- **Aggregates, value objects, typed IDs, events** in modules with real rules: task and run lifecycle, workflow evaluation, project configuration values with constraints.
- **Plain records or tables** for data without behavior: transcript rows (`run_event`), artifact metadata, queue rows, read models, DTOs, config files. Don't force an aggregate around them.
- A module may mix both. Decide per type, and say why in the PR when it isn't obvious.

## 2. Shared kernel

One small project holds the base types (for example `src/SharedKernel`). It has no dependency on EF, ASP.NET or any module. Keep it to these types; add another only when a second module needs it.

```csharp
public interface IEntityId<TSelf> where TSelf : struct, IEntityId<TSelf>
{
    Guid Value { get; }
    static abstract TSelf From(Guid value);
}

public static class EntityId
{
    public static Guid NotEmpty(Guid value) => value == Guid.Empty
        ? throw new ArgumentException("An ID cannot be empty.", nameof(value))
        : value;
}

public interface IDomainEvent;

public abstract class Entity<TId>(TId id) : IEquatable<Entity<TId>> where TId : struct, IEntityId<TId>
{
    public TId Id { get; } = id;

    public bool Equals(Entity<TId>? other) =>
        other is not null && GetType() == other.GetType() && Id.Equals(other.Id);

    public override bool Equals(object? obj) => obj is Entity<TId> other && Equals(other);
    public override int GetHashCode() => HashCode.Combine(GetType(), Id);
}

public abstract class AggregateRoot<TId>(TId id) : Entity<TId>(id) where TId : struct, IEntityId<TId>
{
    private readonly List<IDomainEvent> _domainEvents = [];

    public IReadOnlyList<IDomainEvent> DomainEvents => _domainEvents;

    protected void Raise(IDomainEvent domainEvent) => _domainEvents.Add(domainEvent);

    public void ClearDomainEvents() => _domainEvents.Clear();
}
```

- Identity is assigned at creation (section 3), so there is no transient state and equality by `Id` is always valid.
- **Value objects need no base class.** A `sealed record` already has value equality; the validating factory (section 4) carries the rules. Add a base type only if a concrete need appears (for example a shared validation helper), not for symmetry.
- A second aggregate-wide concern (audit fields, soft delete, concurrency token) goes in an interface or an EF configuration, not in `Entity`.

## 3. Strongly typed IDs

Every entity has its own ID type. `Guid` and `string` never appear as an ID in a domain or application signature.

```csharp
public readonly record struct TaskId(Guid Value) : IEntityId<TaskId>
{
    public static TaskId New() => new(Guid.CreateVersion7());

    public static TaskId From(Guid value) => new(EntityId.NotEmpty(value));

    public override string ToString() => Value.ToString();
}
```

- An ID is a struct, so it can't inherit shared members; keep each one to these three and put shared checks in the kernel
  (`EntityId.NotEmpty`), not in a base type.
- Add `IParsable<TaskId>` (`Parse` and a `TryParse` that rejects `Guid.Empty`) when an ID first crosses a string
  boundary, such as an ASP.NET route or query value or a CLI argument. Until then, leave it out.
- An ID that other modules use lives in the owning module's Contracts project (`dotnet-csharp-development` section 13);
  the rest live in the domain.

- IDs are generated in the domain (`TaskId.New()` inside the aggregate's factory), not by the database. They are time-ordered (`CreateVersion7`, .NET 9+; on .NET 8 use a version 7 generator or `Guid.NewGuid()` and accept random index order).
- `default(TaskId)` holds `Guid.Empty`; treat it as invalid at boundaries. Boundary parsing goes through `From` or, once an ID is parsed from text, `TryParse`.
- Wiring, once, in shared infrastructure (not per type):
  - **EF Core:** register a generic value converter for every `IEntityId<>` type in `ConfigureConventions` (scan the module's domain assembly and every Contracts assembly whose IDs it stores), mapping to `uuid`.
  - **System.Text.Json:** one `JsonConverterFactory` for `IEntityId<>` types, writing the bare GUID string.
  - **ASP.NET Core:** `IParsable<T>`, added as above, is enough for route, query and minimal-API binding.
- IDs don't carry behavior beyond creation and parsing. No `TaskId.Next()` sequences, no embedded type prefixes.

## 4. Value objects and validation

- A value object is a `sealed record` (or `readonly record struct` when small) with a **private constructor and a public static factory returning `ErrorOr<T>`**. The invalid state is unrepresentable after construction.
- Validation of one value lives in its factory. Rules that span several values of one aggregate live in the aggregate. Rules that need other data are decided in the core and passed in as values (functional-core rules).
- Expected failures are `Error.Validation`/`Conflict`/etc. with a stable code, never exceptions. A constructor guard throws only for a broken precondition (a bug).
- Reconstitution from the database (EF) bypasses the factory and trusts stored data, through the private constructor or an EF-only path. Don't re-validate on load.

```csharp
public sealed record MaxTurns
{
    private MaxTurns(int value) => Value = value;

    public int Value { get; }

    public static ErrorOr<MaxTurns> Create(int value) => value is < 1 or > 500
        ? Error.Validation("max_turns.range", "Max turns must be between 1 and 500.")
        : new MaxTurns(value);
}
```

- Prefer a value object over a primitive when the value has a rule, a unit, or is easy to swap by mistake (`Budget` in USD, `ImageKind`, a branch name). Don't wrap a primitive that has no rule just to have a type.

## 5. Aggregates

- **Boundary = consistency boundary = one unit of work.** One command changes one aggregate and saves once (D12). Aggregates reference each other by ID only, never by object.
- **Private constructor, static factory returning `ErrorOr<T>`.** The factory assigns the ID, validates, sets the initial state and raises the creation event.
- **State changes through intention-revealing methods**, not setters: `task.Approve(now)`, not `task.Status = Approved`. Setters are `private`/`init` and only EF writes them.
- **Guard and execute:** a transition is `CanX` plus `X()` with the precondition checked inside (D7), or `X()` returns `ErrorOr<Success>` when the caller needs the reason. The shell never checks the status and then flips it.
- **No hidden inputs:** time and IDs of other things come in as parameters (`DateTimeOffset now`). No `DateTime.UtcNow`, no `TimeProvider`, no services inside the aggregate (D9).
- **Events record facts, in the past tense:** `TaskApproved`, `RunFailed`. They are immutable records implementing `IDomainEvent`, raised with `Raise(...)` inside the transition, carrying IDs and the data the consumers need. Only the aggregate raises its own events.
- **Collections** are exposed read-only (`IReadOnlyList<T>`) over a private backing list; children are entities that can only be changed through the root.

```csharp
public sealed class Task : AggregateRoot<TaskId>
{
    private Task() : base(default) { }                       // EF only

    private Task(TaskId id, ProjectId projectId, Title title, DateTimeOffset now) : base(id)
    {
        ProjectId = projectId;
        Title = title;
        Status = TaskStatus.Backlog;
        CreatedAt = now;
    }

    public ProjectId ProjectId { get; private set; }
    public Title Title { get; private set; } = null!;
    public TaskStatus Status { get; private set; }
    public DateTimeOffset CreatedAt { get; private set; }

    public static ErrorOr<Task> Create(ProjectId projectId, string title, DateTimeOffset now)
    {
        var validTitle = Title.Create(title);
        if (validTitle.IsError)
        {
            return validTitle.Errors;
        }

        var task = new Task(TaskId.New(), projectId, validTitle.Value, now);
        task.Raise(new TaskCreated(task.Id, projectId, now));

        return task;
    }

    public ErrorOr<Success> MarkReady(DateTimeOffset now)
    {
        if (Status != TaskStatus.Refining)
        {
            return Error.Conflict("task.not_refining", "Only a task in Refining can become Ready.");
        }

        Status = TaskStatus.Ready;
        Raise(new TaskMarkedReady(Id, now));

        return Result.Success;
    }
}
```

(The sketch shows shape, not final style; follow the C# skill for formatting. Don't call a domain type `Task`, it collides with `System.Threading.Tasks.Task` and with `TaskStatus`; use a name such as `WorkItem` and `WorkItemStatus`.)

## 6. Events: how they leave the aggregate

- The shell loads the aggregate, calls the method, then saves **once**. Persisting the aggregate, writing the `task_event` history row for each event, and enqueuing any outbox message all happen in **that same transaction**.
- One place does this: the module's `DbContext` (a single `SaveChangesAsync` override, or one concrete `DomainEventWriter` the shell calls before saving) collects `DomainEvents` from tracked aggregates, maps each to its `task_event`/outbox row, then calls `ClearDomainEvents()`. Don't scatter this over handlers.
- **In-transaction effects** (history rows, outbox rows) happen at save time. **After-commit effects** (notifications, `LISTEN/NOTIFY`) are triggered from the outbox, never directly from the aggregate or before commit.
- Events are part of the module's contract once they are persisted. Treat their shape as append-only: add fields as optional, introduce a new event type instead of changing the meaning of an old one.

## 7. EF Core mapping

- The mapping lives in the adapter (`IEntityTypeConfiguration<T>`), not in the domain. The domain has no EF attributes and no EF reference.
- All table, column, index and constraint names are lowercase snake_case (project rule); schema per module.
- Map private setters and fields through the configuration (backing fields, `UsePropertyAccessMode`). Value objects map as `ComplexProperty` or owned types, or with a value converter when they wrap one primitive. Typed IDs use the convention from section 3.
- Concurrency: a `xmin`-based or explicit version token on aggregate roots whose concurrent updates matter.
- Load the whole aggregate the operation needs and nothing more; no lazy loading. Query-side reads (lists, board) bypass the aggregate and project straight to read records.
- No repository interface per aggregate. Use the module's concrete `DbContext` or a concrete repository class; extract an interface only for a real second implementation or a unit-test seam on an unmanaged dependency.

## 8. Testing

- Test the aggregate through its public methods, with output-based and state-based tests, no mocks (khorikov-testing). Arrange with the factory or a test builder, never reflection.
- Assert on events with whole-record equality: `task.DomainEvents.ShouldBe([new TaskMarkedReady(task.Id, now)])`.
- Test every factory and value-object rule at its boundary values and one failing case per rule; test every illegal transition returns the expected `Error` code.
- Persistence: one integration test per aggregate against the real database (managed dependency), covering the round trip, the snake_case names and the concurrency token.

## 9. Review checklist

- A `Guid` or `string` used as an ID in a domain, application or API-contract signature.
- A public setter, or a setter used from the shell, on an aggregate or value object.
- The shell checks state and then changes it; the rule should be a method on the aggregate.
- An aggregate that holds another aggregate object, calls a service, reads the clock, or does I/O.
- A factory that throws for an expected validation failure instead of returning `ErrorOr`.
- Events missing for a state change, raised from outside the aggregate, or mutable.
- A save that touches two aggregates, or two saves per command (D12).
- An `IFooRepository` with one implementation and no unit-test seam.
- Domain types referencing EF, ASP.NET or serialization attributes.
- DDD ceremony around a type with no behavior (section 1).
