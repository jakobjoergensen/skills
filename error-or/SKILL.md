---
name: error-or
description: Use whenever writing, generating, reviewing, or refactoring C#/.NET code that returns a result instead of throwing for expected failures — anywhere `ErrorOr`, `Error.Validation`/`NotFound`/`Unexpected`, `Result.Success`/`Created`/`Updated`/`Deleted`, or railway-oriented chaining (`Then`, `Match`, `Switch`, `Else`, `FailIf`) comes up, even without naming the package ("return an error instead of throwing", "a Result type for this"). Documents the real library API — creation, properties, every method and its `*First`/`*Async`/`*Do` variants, error types, the `IRecordable` outcome API — so generated code uses real signatures, not guesses. Whether to use ErrorOr at all vs. a decision type or a bare enum is `functional-core-imperative-shell`'s call, not this skill's.
---

# ErrorOr

`ErrorOr<TValue>` (package `ErrorOr`, https://github.com/amantinband/error-or) is a discriminated
union: a result is either a `TValue` or a non-empty `List<Error>`, never both, never neither.
This skill documents the library's actual API. It does not re-litigate *when* to use it:

- **Design fit** (`ErrorOr` vs. a closed decision type vs. a plain outcome) is
  `functional-core-imperative-shell` §3's call.
- **Hot-path vs. cold-path:** per-entity-per-frame decisions want an `enum`, not `ErrorOr`, even
  when the shape looks similar.
- **Precedence**: this skill, like the others, supersedes softer guidance in `AGENTS.md`,
  `CLAUDE.md`, and repo docs where they conflict on *how* the library is used — not on whether
  to adopt it in the first place, which is a project-level decision this skill doesn't make.

Reach for the sections below once you already know you're using `ErrorOr` for a given operation.

## 1. Creating an instance

Four ways in, all producing the same `ErrorOr<TValue>`:

```csharp
// Implicit conversion from TValue, Error, or List<Error>
ErrorOr<int> ok = 5;
ErrorOr<int> oneError = Error.Unexpected();
ErrorOr<int> manyErrors = [Error.Validation(), Error.Validation()];

// ErrorOrFactory — useful when implicit conversion is ambiguous or you want it explicit
ErrorOr<int> viaFactory = ErrorOrFactory.From(5);
ErrorOr<int> viaFactoryAsync = await ErrorOrFactory.FromAsync(5);

// ToErrorOr() / ToErrorOrAsync() extension methods, on a value, an Error, or a List<Error>
ErrorOr<int> viaExtension = 5.ToErrorOr();
ErrorOr<int> viaExtensionAsync = await Task.FromResult(5).ToErrorOrAsync();
ErrorOr<int> fromError = Error.Unexpected().ToErrorOr<int>();
```

Multiple errors are first-class — a failing operation can return every validation error at once
instead of only the first:

```csharp
public static ErrorOr<User> Create(string name)
{
    List<Error> errors = [];

    if (name.Length < 2) errors.Add(Error.Validation(description: "Name is too short"));
    if (name.Length > 100) errors.Add(Error.Validation(description: "Name is too long"));

    return errors.Count > 0 ? errors : new User(name);
}
```

## 2. Reading the result

| Member | Meaning |
|---|---|
| `IsError` | `true` when the result holds one or more errors |
| `IsSuccess` | `true` when the result holds a value |
| `Value` | the `TValue` — only meaningful when `IsError` is `false`; check first |
| `Errors` | the full `List<Error>` — only meaningful when `IsError` is `true` |
| `FirstError` | `Errors[0]`, for callers that only act on one reason |
| `ErrorsOrEmptyList` | `Errors` if `IsError`, otherwise an empty list — for code that always wants a list, never a null/undefined read |

```csharp
ErrorOr<User> result = User.Create(name);

if (result.IsError)
{
    result.Errors.ForEach(error => Console.WriteLine(error.Description));
    return;
}

Console.WriteLine(result.Value.Name);
```

Always branch on `IsError`/`IsSuccess` before reading `Value` or `Errors` — same discipline as
checking `TryGetValue`'s `bool` before trusting the `out` parameter. Prefer the functional methods
below over this `if`/branch style once more than one step is involved; the `if` form is for the
boundary where the result finally gets consumed (an endpoint, a UI callback, a log line).

## 3. The functional pipeline

These are what make `ErrorOr` worth its name over a hand-rolled `(bool, T, string)` tuple: a
chain that short-circuits on the first error, so the "decide" code never needs its own `if
(result.IsError) return result;` boilerplate between steps.

### `Then` / `ThenAsync` — map the value, short-circuiting on error

```csharp
ErrorOr<string> foo = result
    .Then(val => val * 2)
    .Then(val => $"The result is {val}");
```

If any step returns an error (or the input already was one), every later `Then` is skipped and
the error(s) flow straight through to whatever reads the result next. `ThenAsync` is the same for
an `async` step; `Then`/`ThenAsync`/`ThenDo`/`ThenDoAsync` chain together freely in any order.

### `ThenDo` / `ThenDoAsync` — side effect, not a map

Same short-circuiting, but the callback is an `Action`/returns nothing useful, and the original
value passes through unchanged:

```csharp
ErrorOr<string> foo = result
    .ThenDo(val => Console.WriteLine(val))
    .ThenDo(val => Console.WriteLine($"The result is {val}"));
```

### `ThenEnsure` / `ThenEnsureAsync` — a step that can introduce a *new* failure

The one with a non-obvious rule: the ensure callback returns its own `ErrorOr<TValue>`, but **on
success the original value is kept, not the ensure callback's value** — only its errors can
affect the result:

```csharp
ErrorOr<User> CacheUser(User user)
{
    ErrorOr<Success> result = _cache.Set(user);
    return result.IsError ? result.Errors : user;     // success case returns the ORIGINAL user
}

ErrorOr<User> userOrError = _userRepository.GetById(userId).ThenEnsure(CacheUser);
// Success: userOrError is the user from GetById, unchanged by CacheUser's own return value.
// Failure: userOrError carries CacheUser's cache errors instead.
```

### `FailIf` — turn a successful value into an error based on a predicate

```csharp
ErrorOr<int> foo = errorOrInt
    .FailIf(val => val > 2, val => Error.Validation(description: $"{val} is too big"));
```

The error argument can be a fixed `Error` or a `Func<TValue, Error>` (as above, when the message
needs the value). Once `FailIf` fails, the chain breaks exactly like a `Then` step returning an
error — later steps are skipped.

### `Else` / `ElseAsync` — recover from an error

```csharp
ErrorOr<string> foo = result.Else("fallback value");
ErrorOr<string> foo = result.Else(errors => $"{errors.Count} errors occurred.");
```

Only runs when the result is an error; a successful result passes through untouched. The callback
(or fixed value) can itself return a plain value or another `Error`/`ErrorOr`, so `Else` can
convert one kind of failure into a different, more specific one before the chain continues.

### `ElseDo` / `ElseDoAsync` — side effect on the error path

```csharp
ErrorOr<string> foo = result
    .Else(errors => Error.Unexpected())
    .ElseDo(error => Console.WriteLine(error.FirstError.Description));
```

### `Switch` vs. `Match` — the two ways to finally consume a result

Both take an `onValue` and an `onError`/`onFirstError` callback and run exactly one of them.
**`Switch` takes actions (returns nothing); `Match` takes functions (returns a value).** Both have
an `*Async` variant and a `*First` variant (`MatchFirst`/`SwitchFirst`) that hands the error
callback only `FirstError` instead of the full `Errors` list — use the `First` variant whenever
the caller only ever reports/acts on one reason, which is the common case at a UI or log boundary.

```csharp
// Match: produces a value
string foo = result.Match(
    value => value,
    errors => $"{errors.Count} errors occurred.");

// MatchFirst: produces a value, using only the first error
string foo = result.MatchFirst(
    value => value,
    firstError => firstError.Description);

// Switch: side effect, no return value
result.Switch(
    value => Console.WriteLine(value),
    errors => Console.WriteLine($"{errors.Count} errors occurred."));
```

### Mixing all of the above

`Then`, `FailIf`, `Else`, `Switch` and `Match` compose freely into one pipeline — this is the
idiomatic shape for a multi-step operation, and the shell side of `functional-core-imperative-shell`
§1's "read, decide, act" once the decision itself is expressed this way:

```csharp
return await _userRepository.GetByIdAsync(id)
    .Then(user => user.IncrementAge()
        .Then(_ => user)
        .Else(_ => Error.Unexpected("Not expected to fail")))
    .FailIf(user => !user.IsOverAge(18), UserErrors.UnderAge)
    .ThenDo(user => _logger.LogInformation($"User {user.Id} incremented age to {user.Age}"))
    .ThenAsync(user => _userRepository.UpdateAsync(user))
    .Match(
        _ => NoContent(),
        errors => errors.ToActionResult());
```

## 4. Error types

Every `Error` has an `ErrorType`:

```csharp
public enum ErrorType { Failure, Unexpected, Validation, Conflict, NotFound, Unauthorized, Forbidden }
```

A static factory method exists per type, each optionally taking `code`, `description`, and
`metadata`:

```csharp
var error = Error.NotFound();
var error = Error.Unexpected(
    code: "User.ShouldNeverHappen",
    description: "A user error that should never happen",
    metadata: new Dictionary<string, object> { { "user", user } });
```

**Custom error types**, when the built-in seven don't categorize your domain well enough: use
`Error.Custom`, with your own `int` type codes, and read them back via `.NumericType`:

```csharp
public static class MyErrorTypes { public const int ShouldNeverHappen = 12; }

var error = Error.Custom(type: MyErrorTypes.ShouldNeverHappen, code: "User.ShouldNeverHappen",
    description: "A user error that should never happen");

var message = error.NumericType switch
{
    MyErrorTypes.ShouldNeverHappen => "Consider replacing dev team",
    _ => "An unknown error occurred.",
};
```

**Organizing errors**: a `static partial class` per area, holding the expected errors as fields —
the library's own recommended pattern, and a natural fit alongside a handler/area split:

```csharp
public static partial class DivisionErrors
{
    public static Error CannotDivideByZero =
        Error.Unexpected(code: "Division.CannotDivideByZero", description: "Cannot divide by zero.");
}

public ErrorOr<float> Divide(int a, int b) =>
    b == 0 ? DivisionErrors.CannotDivideByZero : a / b;
```

## 5. Built-in result types for operations with no payload

For an operation whose success carries no data worth returning — a delete, an update applied
in-place — `ErrorOr` ships marker types instead of making every caller invent `ErrorOr<bool>` or
`ErrorOr<Unit>`:

```csharp
ErrorOr<Success> result = Result.Success;
ErrorOr<Created> result = Result.Created;
ErrorOr<Updated> result = Result.Updated;
ErrorOr<Deleted> result = Result.Deleted;
```

```csharp
public ErrorOr<Deleted> DeleteUser(Guid id)
{
    var user = _userRepository.GetById(id);
    if (user is null)
    {
        return Error.NotFound(description: "User not found.");
    }

    _userRepository.Delete(user);
    return Result.Deleted;
}
```

## 6. Recording outcomes across heterogeneous results (`IRecordable`)

A cross-cutting concern — logging, auditing, a diagnostics/dev-tool overlay — often needs to
print *some* `ErrorOr<T>` without knowing `T` at that call site. Every `ErrorOr<T>` implements
`IErrorOr`, which inherits `IRecordable`, so `GetRecording(serializer)` is callable through the
non-generic reference with no cast:

```csharp
public interface IRecordingSerializer<TOutput>
{
    TOutput SerializeValue<TValue>(TValue value);
    TOutput SerializeErrors(List<Error> errors);
}
```

Implement it once per output shape you need (the library calls `SerializeValue<TValue>` with the
real type, so no boxing leaks into your implementation):

```csharp
public class SystemTextJsonRecordingSerializer : IRecordingSerializer<string>
{
    private static readonly JsonSerializerOptions JsonOptions = new() { WriteIndented = true };

    public string SerializeValue<TValue>(TValue value) => JsonSerializer.Serialize(value, JsonOptions);
    public string SerializeErrors(List<Error> errors) => JsonSerializer.Serialize(errors, JsonOptions);
}

void Log(IErrorOr result) => Console.WriteLine(result.GetRecording(new SystemTextJsonRecordingSerializer()));
```

`TOutput` can be anything — `string`, `byte[]` for a binary format, or a custom type — by writing
a different `IRecordingSerializer<TOutput>`. In this project's terms, a dev-tool panel that wants
to print "what did the last N operations return" generically (without a `switch` per result type)
is the plausible use; a web app's cross-cutting request logger is the enterprise one.

## 7. Testing (`khorikov-testing` T7, M10)

`ErrorOr<T>` is the output-based testing target `khorikov-testing` T7 asks for: a pure value to assert
on, no test doubles needed. With Shouldly:

```csharp
// Success
result.IsError.ShouldBeFalse();
result.Value.ShouldBe(expectedUser);          // compare the whole value (records give this for free)

// Failure, caller acts on one reason
result.IsError.ShouldBeTrue();
result.FirstError.ShouldBe(UserErrors.NotFound);

// Failure, caller genuinely cares about every reason (e.g. a form showing all validation errors)
result.Errors.ShouldBe([UserErrors.NameTooShort, UserErrors.NameTooLong]);
```

Per M10 ("tests are auditors"), compare against the same `Error` literal/constant the production
code returns (`UserErrors.NotFound`), not a freshly-built `Error.NotFound()` with a different code
or description that happens to `Equals` by accident — `Error` has value equality, so the
production constant is both the simplest and the most honest literal to assert against. Don't
assert `result.Errors.Count` or a specific error's `Code`/`Description` unless something
downstream actually branches on it or shows it to a user — otherwise that's asserting an
implementation detail the caller never relied on (SKILL.md's own observable-behavior rule, not a
library-specific one).
