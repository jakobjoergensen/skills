---
name: shouldly
description: Use when writing, generating or reviewing C#/.NET test assertions with Shouldly (Should*, ShouldBe, ShouldThrow, ShouldBeEquivalentTo, ShouldSatisfy, etc.) or migrating from FluentAssertions or Shouldly 4 to 5. Documents the real v5 API from docs.shouldly.org, which assertion to pick, what the failure messages look like, and the traps that make a test check less than it seems to.
---

# Shouldly (v5)

Source: https://docs.shouldly.org/. Shouldly assertions are extension methods named `Should…` on the value under test, plus static `Should.*` helpers for delegates. Failure messages are built from the source text of the asserted expression, so write the actual value as a readable expression and put the expected value in the argument:

```csharp
order.Total.ShouldBe(42m);
// order.Total
//     should be
// 42
//     but was
// 40
```

This skill covers the assertion API only. What to test and how is the job of the `khorikov-testing` skill. Syntax and style belong to the C# language skill.

## 1. Pick the assertion

| Intent | Use |
|---|---|
| Equal values | `actual.ShouldBe(expected)`, `ShouldNotBe` |
| Floats, doubles, decimals, dates, time spans within a margin | `actual.ShouldBe(expected, tolerance)` (overloads for float, double, decimal, `DateTime`, `DateTimeOffset`, `TimeSpan`; also on `ShouldNotBe`) |
| Same members, ignoring `Equals` (records with list members, DTOs, anonymous types) | `actual.ShouldBeEquivalentTo(expected)` |
| Null | `ShouldBeNull()`, `ShouldNotBeNull()` (returns the non-null value for chaining; on `T?` structs it returns the unwrapped `T`) |
| Booleans | `ShouldBeTrue()`, `ShouldBeFalse()` |
| Reference identity | `ShouldBeSameAs`, `ShouldNotBeSameAs` |
| Type | `ShouldBeOfType<T>()` (exact), `ShouldNotBeOfType<T>()`, `ShouldBeAssignableTo<T>()` |
| Ordering and ranges | `ShouldBeGreaterThan`, `ShouldBeGreaterThanOrEqualTo`, `ShouldBeLessThan`, `ShouldBeLessThanOrEqualTo`, `ShouldBeInRange(from, to)`, `ShouldNotBeInRange` |
| One of several values | `ShouldBeOneOf([a, b])`, `ShouldNotBeOneOf([...])` |
| Enum flags | `ShouldHaveFlag(flag)`, `ShouldNotHaveFlag(flag)` |
| Several checks, all reported | `subject.ShouldSatisfy([x => ..., x => ...])`, or `Should.Satisfy([() => ..., () => ...])` for unrelated checks |
| Exceptions | `Should.Throw<T>(() => ...)`, `await Should.ThrowAsync<T>(() => ...)`, `Should.ThrowExactly<T>`, `Should.NotThrow(...)` |
| Approval/snapshot text | `text.ShouldMatchApproved()` |

## 2. Collections

```csharp
items.ShouldBe([a, b, c]);                       // element by element, in order; array vs list is fine
items.ShouldBe([c, a, b], ignoreOrder: true);    // any order
items.ShouldHaveCount(3);
items.ShouldHaveSingleItem();                    // returns the item
items.ShouldBeEmpty();  items.ShouldNotBeEmpty();
items.ShouldBeNullOrEmpty();  items.ShouldNotBeNullOrEmpty();
items.ShouldContain(x);                          // by ShouldBe equality, or with an IEqualityComparer<T>
items.ShouldContain(x => x.Salary > 1_000_000);  // predicate
items.ShouldNotContain(x);
items.ShouldAllBe(x => x.IsValid);               // failure lists the items that do not satisfy it
items.ShouldBeUnique();
items.ShouldBeSubsetOf(all);
prices.ShouldBe([1.0, 2.0], tolerance: 0.001);   // tolerance overloads for float/double/decimal elements
names.ShouldBe(["A", "B"], Case.Insensitive);    // string collections take a Case; add ignoreOrder: true as well if needed
```

Equality rules for collections and dictionaries:
- Dictionaries and sets compare in any order, against another dictionary or set, or against a list. Dictionary entries match by key, values compare the way `ShouldBe` compares. A dictionary's own key comparer does not take part, so a case-insensitive dictionary holding `"A"` does not equal one holding `"a"`.
- Sorted or ordered collections (`SortedSet`, `SortedDictionary`, `SortedList`, immutable sorted types, `OrderedDictionary`) compare in order against a list.
- `dictionary.Keys` and `.Values` are plain sequences: in order unless `ignoreOrder: true`.
- A type implementing `IEnumerable<T>` compares by its items alone, even if it overrides `Equals` or adds state (a paged list's total count is not compared). `ShouldBeEquivalentTo` does compare extra members of a `List<T>` subclass.

Dictionaries:
```csharp
map.ShouldContainKey("k");   map.ShouldNotContainKey("k");
map.ShouldContainKeyAndValue("k", "v");   map.ShouldNotContainValueForKey("k", "v");
```

## 3. Strings

```csharp
s.ShouldBe("x");            s.ShouldBe("X", Case.Insensitive);
s.ShouldContain("x");       s.ShouldNotContain("x");
s.ShouldContainWithoutWhitespace("a b");
s.ShouldContainAll(["a", "b"]);   s.ShouldContainAny([...]);   s.ShouldNotContainAll(...);   s.ShouldNotContainAny(...);
s.ShouldStartWith("x");     s.ShouldEndWith("x");     s.ShouldNotStartWith / ShouldNotEndWith
s.ShouldMatch("Homer .*");  s.ShouldNotMatch("...");   // regex
s.ShouldBeNullOrEmpty();  s.ShouldBeEmpty();  s.ShouldNotBeNullOrEmpty();  s.ShouldNotBeEmpty();
```
- All string assertions are **case-sensitive by default** in v5 (v4's `ShouldContain`, `ShouldStartWith`, `ShouldEndWith` were insensitive). Pass `Case.Insensitive` deliberately.
- A failing `ShouldBe` shows a difference section with markers at the differing position. Strings that differ only in Unicode normalization (NFC vs NFD) are called out; normalize both sides if the form should not matter.

## 4. Exceptions

```csharp
var ex = Should.Throw<ArgumentException>(() => sut.Do(null!));   // returns the exception: assert on it
ex.ParamName.ShouldBe("input");

var ex2 = await Should.ThrowAsync<InvalidOperationException>(() => sut.DoAsync());
Should.NotThrow(() => sut.Do(valid));
```
- `Throw<T>` accepts `T` **or a derived type** (like a `catch`). Use `Should.ThrowExactly<T>` / `ShouldThrowExactly` / `ThrowExactlyAsync` when the exact type matters. The same now holds for the `Type`-taking overloads.
- **Pass a lambda or method group, never an already-created `Task`.** The `Task`-instance overloads are obsolete (error) because an eager argument check throws before Shouldly can catch it. If you hold a task: `Should.Throw<T>(() => task)`.
- `Should.Throw(Func<Task>)` no longer unwraps `AggregateException`. If the code throws one, assert on it and then on `InnerException`.
- `ShouldNotThrow<TException>` only checks that type; other exceptions propagate.
- Prefer `ThrowAsync` for async code. The synchronous `Should.Throw(Func<Task>)` blocks and has a safeguard timeout (`DefaultTaskTimeout`, 10 s).
- Expected business failures should be values (`ErrorOr`, decision types), not exceptions. Reserve `Should.Throw` for bugs, broken preconditions and guard clauses, as the design skills say.

Tasks:
```csharp
var value = task.ShouldBeCompletedSuccessfully();          // does not wait; returns Task<T>'s result
Should.CompleteIn(() => sut.Run(), timeout: TimeSpan.FromSeconds(1), customMessage: "why");
```
Prefer `await` for anything that is not already complete.

## 5. Equivalence

`ShouldBe` asks the type's own equality (`IEquatable<T>`, then `Equals`, then `IComparable`, then reference equality). Records compare with their own `Equals`, so a record's `List<string>` member compares by reference. When you need member-wise comparison use `ShouldBeEquivalentTo`:

```csharp
actual.ShouldBeEquivalentTo(expected);
result.ShouldBeEquivalentTo(new { Name = "Homer", Address = new { Town = "Springfield" } });
```
- **The expected value decides which members are compared** (subset semantics): every member on the expectation must exist and match; extra members on the actual object are ignored. An anonymous type asserts on just the members you care about. The two types need not match; add `ShouldBeOfType<T>()` if the type matters.
- Lists and arrays compare in order, dictionaries and sets in any order, cyclic graphs are fine. All differences are reported with paths.
- A node with nothing to compare (e.g. `new object()`) **fails** rather than silently passing.
- `float`/`double` leaves honour `ShouldlyConfiguration.DefaultFloatingPointTolerance`. `decimal` and integers compare exactly. `int 1`, `long 1` and `double 1.0` are equivalent, `decimal 0.1` and `double 0.1` are not.
- Options (ignore order, ignore members, etc.) are passed as `EquivalencyOptions`; the docs page lists them. Check IntelliSense for the current names rather than guessing.

## 6. Several assertions, one failure report

```csharp
person.ShouldSatisfy(
[
    p => p.Name.ShouldNotBeNullOrEmpty(),
    p => p.Name.ShouldBe("Mr.Burns")
]);                                  // reports every failing condition at once

Should.Satisfy(
[
    () => a.ShouldBe(1),
    () => b.ShouldBe(2)
]);
```
`ShouldSatisfyAllConditions` still works but is `[Obsolete]` (CS0618, an error under warnings-as-errors). Use `ShouldSatisfy` or `Should.Satisfy`. Use these sparingly: one test usually asserts one behavior, and one `ShouldBeEquivalentTo` often replaces a block.

## 7. Messages and configuration

- Most assertions take a trailing `customMessage` (string or `Func<string>`); it appears under "Additional Info". Use it only to add context the expression text cannot carry.
- Settings in `ShouldlyConfiguration`:
  - `DefaultFloatingPointTolerance` (default 0): a plain static, so a test that changes it must restore it.
  - `DefaultTaskTimeout` (10 s).
  - `UseEquality<T>(rule)` or `UseEquality(comparer)`: say what equality means for a type whose `Equals` or items do not capture it. Register once, before any test runs, from a `[ModuleInitializer]` in the test project. The rule applies everywhere Shouldly compares two values of the type, and replaces member-wise comparison of that type, so it also decides how much `ShouldBeEquivalentTo` compares.
  - `MaxStringLengthInMessages` (1000) and `MaxEnumerableItemsInMessages` (1000): scoped to the async context, safe with parallel tests.
  - `DiffStyle` (`Unicode` or `Ascii`) and `EscapeStyle` (`CStyle`, `ControlPictures`, `Descriptive`).
- JSON: `System.Text.Json` `JsonNode`/`JsonElement` compare as JSON on .NET 8+ with nothing to register. For Newtonsoft.Json register `ShouldlyConfiguration.UseEquality<JToken>(JToken.DeepEquals)` or `JToken` tokens compare by shape only and `{"a":1}` equals `{"b":2}`.

## 8. Custom assertions

A custom assertion is an extension method. Declare `customMessage` and a `[CallerArgumentExpression]` parameter, and **throw** the failure that `ShouldAssertException.For` builds (it only builds it; an unthrown failure lets the test pass):

```csharp
public static class OrderAssertions
{
    public static void ShouldBeShipped(
        this Order? actual,
        string? customMessage = null,
        [CallerArgumentExpression(nameof(actual))] string? actualExpression = null)
    {
        if (actual is not { Status: OrderStatus.Shipped })
            throw ShouldAssertException.For(actual, customMessage, actualExpression)
                .Expected("a shipped order");
    }
}
```
The method name becomes the phrase (`ShouldBeShipped` reads "should be shipped"). Refine with `.Phrase(...)`, `.ExpectedInWords(...)`, `.ActualInWords(...)`, `.WithoutActual()`, `.Context(label, text)`. A phrase containing "not" marks the assertion negated. If your check reads a sequence that can only be enumerated once, call `ToList()` first. Add custom assertions only for a domain concept used in several tests; do not wrap a single `ShouldBe`.

## 9. Approval testing (`ShouldMatchApproved`)

For larger text outputs: `text.ShouldMatchApproved();` compares to `{SourceFile}.{Method}.approved.txt` next to the test source and writes `.received.txt` on mismatch. Line endings are ignored by default. Options: `DoNotIgnoreLineEndings`, `WithDiscriminator` (data-driven tests), `WithFileExtension`, `SubFolder`, `WithScrubber` (strip dates, IDs), `NoDiff`/`Diff` (needs the `Shouldly.DiffEngine` package). A wrapper helper must forward `[CallerMemberName]` and `[CallerFilePath]` or the files are named after the helper. Commit the `.approved.txt` files and review them like code. Do not use approvals for values that a few direct assertions can state.

## 10. Rules for the tests you write

1. **Actual value on the left, expected in the argument.** `result.ShouldBe(expected)`, never the reverse; the message names the left expression.
2. **Assert behavior, not implementation.** One focused concept per test. Prefer `ShouldBe` on a value or a closed decision record (`step.ShouldBe(new ActionStep.ResolveDueDate(7))`) over several property checks.
3. **Use the specific assertion.** `ShouldHaveCount(3)` not `Count.ShouldBe(3)`, `ShouldBeEmpty()` not `Count.ShouldBe(0)`, `ShouldContain` not `Any(...).ShouldBeTrue()`, `ShouldBeNull()` not `(x == null).ShouldBeTrue()`. The specific one prints the contents on failure.
4. **Never `ShouldBeTrue()` on a computed condition** you could state as an equality; the message ("should be True but was False") says nothing.
5. **Do not weaken an assertion to make a test pass** (`ShouldNotBeNull` instead of `ShouldBe`, a broad `ShouldBeEquivalentTo` expectation, `Case.Insensitive`, a wide tolerance). If the expectation is wrong, fix it and say why.
6. **Collection order is a decision.** If order is not part of the behavior, say `ignoreOrder: true` rather than depending on incidental order.
7. **Tolerances only for floating point and time**, as small as the computation justifies. Money is `decimal`, compared exactly.
8. **Never assert on a `Task` you did not await**; use `await Should.ThrowAsync`, or await the call and then assert on the result.
9. **Do not catch to assert.** No `try`/`catch` with `Assert.Fail`; use `Should.Throw` and assert on the returned exception.
10. **Assertions don't replace the review of what is asserted.** A green Shouldly test that asserts too little, or only on mocks, still violates the `khorikov-testing` rules.

## 11. Coming from FluentAssertions or Shouldly 4

| FluentAssertions | Shouldly 5 |
|---|---|
| `x.Should().Be(y)` | `x.ShouldBe(y)` |
| `x.Should().BeEquivalentTo(y)` | `x.ShouldBeEquivalentTo(y)`: expected decides the members, extra actual members ignored; see the docs page "Migrating from FluentAssertions" for the deliberate differences |
| `col.Should().HaveCount(n)` | `col.ShouldHaveCount(n)` |
| `col.Should().BeEquivalentTo(other)` (any order) | `col.ShouldBe(other, ignoreOrder: true)` |
| `act.Should().Throw<T>()` | `Should.Throw<T>(act)` |
| `act.Should().NotThrow()` | `Should.NotThrow(act)` |
| `await act.Should().ThrowAsync<T>()` | `await Should.ThrowAsync<T>(act)` |
| `using (new AssertionScope())` | `subject.ShouldSatisfy([...])` or `Should.Satisfy([...])` |

Shouldly 4 to 5 changes that fail loudly or silently:
- `ShouldBeOneOf`, `ShouldNotBeOneOf` and `ShouldBeOfTypes` take a collection, not `params`: `x.ShouldBeOneOf([a, b])`.
- `ShouldSatisfyAllConditions` is obsolete; use `ShouldSatisfy`/`Should.Satisfy`.
- Exception assertions no longer take a `Task` instance; they take `Func<Task>`.
- Silent changes: string assertions are case-sensitive by default; `Should.Throw(..., typeof(X))` accepts derived types; `ShouldBeEquivalentTo` no longer needs identical types and ignores actual-only members; Newtonsoft `JToken` needs the `UseEquality` line.
- Assemblies built against v4 (shared custom-assertion libraries) must be recompiled against v5.

## 12. Review checklist

- A test asserts nothing, or only that something is not null.
- `Task` passed to `Should.Throw`, or an un-awaited async assertion.
- `ShouldBeTrue()`/`ShouldBeFalse()` on a condition where `ShouldBe`, `ShouldContain`, `ShouldHaveCount` etc. would show the values.
- `ShouldBe` on a record or class holding a collection or reference member where reference equality will decide; use `ShouldBeEquivalentTo`.
- Case-insensitivity, a wide tolerance, `ignoreOrder` or a loose equivalence expectation added without a stated reason.
- `ShouldSatisfyAllConditions` in new code.
- A custom assertion that builds `ShouldAssertException.For(...)` without `throw`.
- A `[ModuleInitializer]`-less `UseEquality` call that runs mid-test and leaks into other tests, or a changed `DefaultFloatingPointTolerance` that is never restored.
