---
name: nsubstitute
description: Use whenever writing, generating, reviewing, or debugging C#/.NET test code that uses NSubstitute — `Substitute.For`, `.Returns(...)`, `Arg.Any`/`Arg.Is`/`Arg.Do`/`Arg.Invoke`, `Received()`/`DidNotReceive()`/`Received.InOrder`, `When(...).Do(...)`, `Throws`/`ThrowsAsync`, `Raise.Event`, `Configure()`, `ForPartsOf`, `ClearReceivedCalls` — even when the package isn't named ("stub this interface", "assert the email was sent once", "why does my Received() always pass", "make the mock throw", "fake this async call"). Documents the real API verified against NSubstitute 6.2.0 (namespaces, async/Task overloads, quantities, auto-values, matcher rules) plus the gotchas that make tests silently pass or fail in a later test. Whether to use a test double at all, and on which dependency, is the `unit-tests` skill's call, not this one's.
---

# NSubstitute

NSubstitute (NuGet `NSubstitute`, latest **6.2.0**; docs https://nsubstitute.github.io/help/getting-started/,
source https://github.com/nsubstitute/NSubstitute) creates test doubles with a "call the member, then say
what it should do" syntax. Everything below was checked against 6.2.0 on .NET 10.

**Scope.** This skill covers *how* to use the library correctly. It does not decide *what* to substitute:

- **What to mock or stub, and what to assert** (mock only unmanaged out-of-process dependencies, never
  `Received()` on a query, no partial mocks, exact counts) is `unit-tests` (rules M2–M9 and
  `references/testing.md` §3). Where that skill forbids a feature this one documents (e.g. `ForPartsOf`),
  that skill wins. This skill documents the feature so you can read and fix existing code.
- Assertions other than `Received` use Shouldly; the test framework is xUnit (per `unit-tests`).

Read [references/advanced.md](references/advanced.md) when you need partial subs, `ForTypeForwardingTo`,
custom argument matchers, the `Callback` builder, `ReturnsForAll`, protected members, internal types,
compat matchers, or threading rules.

## 1. Setup

```xml
<PackageReference Include="NSubstitute" Version="6.2.0" />
<PackageReference Include="NSubstitute.Analyzers.CSharp" Version="1.0.17" PrivateAssets="all" />
```

Add the analyzers whenever you add NSubstitute. They turn the silent failures in §10 into compile
warnings (NS1000-series: non-virtual or internal members; NS5003: synchronous throw from an async member).
Treat their warnings as bugs, not noise.

6.x targets .NET 8+ and .NET Standard 2.0, and has nullable annotations on .NET 8+. `Arg.*` matchers need
C# 7+ (they `ref`-return).

Most API is in `using NSubstitute;`. The rest is in sub-namespaces that are easy to miss:

| Namespace | Brings in |
|---|---|
| `NSubstitute` | `Substitute`, `Arg`, `Received.InOrder`, `Raise`, `Callback`, `Returns*`, `Received*`, `DidNotReceive*`, `When*`, `Configure`, `ReceivedCalls`, `ClearReceivedCalls`, `ClearOptions` |
| `NSubstitute.ExceptionExtensions` | `.Throws(...)`, `.ThrowsAsync(...)`, `*ForAnyArgs` variants |
| `NSubstitute.ReturnsExtensions` | `.ReturnsNull()`, `.ReturnsNullForAnyArgs()` |
| `NSubstitute.ReceivedExtensions` | `Quantity.Exactly/AtLeastOne/Within/None` for `Received(Quantity)` |
| `NSubstitute.ClearExtensions` | `.ClearSubstitute(ClearOptions)` |
| `NSubstitute.Extensions` | `.ReturnsForAll<T>()`, `.Protected(...)`, `.When(methodName, ...)` |
| `NSubstitute.Exceptions` | `ReceivedCallsException`, `CallSequenceNotFoundException`, `AmbiguousArgumentsException`, `RedundantArgumentMatcherException` |
| `static NSubstitute.ArgMatchers` | `EqualTo<T>(v)`, `Matching<T>(pred)`, `Any<T>()` for use inside `Arg.Is(...)` |

## 2. Creating substitutes

```csharp
var gateway = Substitute.For<IEmailGateway>();               // the normal case: an interface
var both    = Substitute.For<ICommand, IDisposable>();        // extra interfaces; cast to reach them
var func    = Substitute.For<Func<string>>();                 // delegates: func().Returns("hi")
var cls     = Substitute.For<SomeClass>(5, "ctor arg");       // classes: emergencies only, see §10
```

Up to three generic types (`For<T1,T2,T3>`), at most one of them a class. For more, use
`Substitute.For(Type[] types, object[] ctorArgs)`. A delegate substitute cannot implement anything else.

**Interfaces are always safe. Classes are not**: only overridable (`virtual`/`abstract`) members are
intercepted. Non-virtual members and constructors run real code, and configuring or asserting on them
does nothing (§10.1).

## 3. Return values

```csharp
calc.Add(1, 2).Returns(3);                         // only for exactly these args; others get defaults
calc.Mode.Returns("DEC");                          // properties too; or just set a read/write property
calc.Mode.Returns("DEC", "HEX", "BIN");            // sequence; the last value repeats after it runs out
calc.Add(Arg.Any<int>(), 5).Returns(10);           // with argument matchers (§4)
calc.Add(default, default).ReturnsForAnyArgs(100); // ignore all args; `default` reads best
calc.Add(Arg.Any<int>(), Arg.Any<int>())
    .Returns(ci => ci.ArgAt<int>(0) + ci.ArgAt<int>(1));   // computed from the call
calc.Mode.Returns(_ => "DEC", _ => throw new Exception()); // sequence of functions
```

`CallInfo` (the `ci` above, also passed to `Do`, `AndDoes` and `Throws(Func<CallInfo, Exception>)`):
`ci[i]` (object, settable for out/ref), `ci.ArgAt<T>(i)` (zero-based), `ci.Arg<T>()` (the single argument
of type `T`; throws if there are two), `ci.Args()`, `ci.ArgTypes()`.

`.Returns(...).AndDoes(ci => ...)` adds a side effect to a configured return.

Returning null: `sub.Find("x").ReturnsNull()` (`NSubstitute.ReturnsExtensions`). It works for reference
types and `Nullable<T>`, and for `Task<T>`/`ValueTask<T>` of those.

**Which configuration wins**: the most recently configured one that matches. Configuring
`Add(Arg.Any<int>(), Arg.Any<int>()).Returns(5)` *after* `Add(1, 2).Returns(3)` makes `Add(1, 2)` return
5. Configure general cases first and specific ones after. Calling `Returns` again on the same call
replaces the value.

### Async members

`Returns` has overloads for `Task<T>` and `ValueTask<T>` that take the plain `T`. Don't wrap the value
in `Task.FromResult` yourself (it also works, but it's noise):

```csharp
repo.GetAsync(id).Returns(customer);          // Task<Customer>
repo.CountAsync().Returns(3, 4);              // sequences work too
cache.TryGetAsync(key).Returns(ci => ...);    // Func<CallInfo, T>, not Func<CallInfo, Task<T>>
```

Unconfigured `Task` members return an already-completed task, and `Task<T>` returns a completed task
whose result is the auto-value for `T` (§8): `0`, `""`, an empty array, or a recursive substitute. So
`await` on an unconfigured call never hangs and never throws a null-reference exception.

## 4. Argument matchers

```csharp
Arg.Any<T>()                         // any T, including subtypes and null
Arg.Is<T>(x => x.Total > 100)        // predicate; it's an Expression, so its text appears in failure messages
Arg.Is(42)                           // equality (Equals); records compare by value
Arg.Same(order)                      // reference equality
Arg.Do<T>(x => captured.Add(x))      // like Any<T>, plus run an action with the arg (capture)
Arg.Invoke(true)                     // like Any<Action<bool>>, plus invoke the callback arg with true
Arg.InvokeDelegate<MyHandler>(a, b)  // same for custom delegate types
Arg.Any<Arg.AnyType>()               // any generic type argument: sub.Store(Arg.Any<Arg.AnyType>())
```

Where matchers are allowed: inside the call you put before `.Returns`/`.ReturnsForAnyArgs`/`.Throws`,
after `.Received*()`/`.DidNotReceive*()`, inside `Received.InOrder(...)`, inside
`When(...)`/`WhenForAnyArgs(...)`, and as a bare statement for `Arg.Do`/`Arg.Invoke`
(`sub.Process(Arg.Do<Order>(o => seen.Add(o)));`). Using them anywhere else is a bug (§10.3).

Mixing literals and matchers usually works: `calc.Add(1, Arg.Any<int>())`. When a literal equals the
type's default value, NSubstitute can't tell which argument the matcher belongs to and throws
`AmbiguousArgumentsException`. `Add(0, Arg.Any<int>())` is the classic case. Fix it by wrapping the
literal (`Arg.Is(0)`), and if needed by using matchers for every argument.

If an `Arg.Is` predicate throws (for example `x.Length` on null), NSubstitute treats it as a non-match
and swallows the exception.

**Optional parameters count.** Leaving out an optional argument in a `Received()` or `Returns` call means
"its default value", not "anything". If production code passes a real `CancellationToken`,
`sub.Received().SendAsync(msg)` fails. Write
`sub.Received().SendAsync(msg, Arg.Any<CancellationToken>())`.

**Capturing beats complex predicates** for rich assertions. Capture with `Arg.Do` and assert with
Shouldly, so the failure says which property differed:

```csharp
Email? sent = null;
gateway.SendAsync(Arg.Do<Email>(e => sent = e), Arg.Any<CancellationToken>());
await sut.RegisterAsync(user);
sent.ShouldNotBeNull();
sent.To.ShouldBe("a@b.dk");
```

## 5. Checking received calls

```csharp
gateway.Received().Send(msg);                // at least once
gateway.Received(1).Send(msg);               // exactly once; Received(0) == DidNotReceive()
gateway.DidNotReceive().Send(Arg.Any<Email>());
gateway.ReceivedWithAnyArgs(2).Send(default!);   // args ignored; also DidNotReceiveWithAnyArgs()
gateway.Received(Quantity.Within(1, 3)).Send(msg);   // using NSubstitute.ReceivedExtensions
await gateway.Received(1).SendAsync(msg, Arg.Any<CancellationToken>());   // awaiting is fine
_ = calc.Received().Mode;                    // property getter (needs the discard)
calc.Received().Mode = "HEX";                // property setter
dict.Received()["key"] = Arg.Is<int>(v => v < 5);   // indexer
cmd.Received().Executed += Arg.Any<EventHandler>(); // event subscription
gateway.ReceivedCalls().Count().ShouldBe(1); // all calls to the sub: "nothing unexpected"
```

`ReceivedCalls()` returns every call to the substitute, property getters included. A count assertion
breaks if production code reads a property of that substitute.

Failures throw `ReceivedCallsException`. The message lists the expected call, the actual calls to that
member, and marks non-matching arguments with `*`.

Order (only where order is the behaviour; see `unit-tests`):

```csharp
Received.InOrder(() =>
{
    connection.Open();
    command.Run(connection);
    connection.Close();
});   // throws CallSequenceNotFoundException on a different order
```

`sub.ClearReceivedCalls()` forgets calls but keeps configuration.
`sub.ClearSubstitute(ClearOptions.ReceivedCalls | ReturnValues | CallActions)` (`NSubstitute.ClearExtensions`;
default `All`) can also reset returns and callbacks. Needing either mid-test usually means the test is
checking two behaviours.

## 6. Callbacks: When..Do, AndDoes

```csharp
logger.When(x => x.Write(Arg.Any<string>())).Do(ci => lines.Add(ci.Arg<string>()));   // void members
calc.When(x => x.Add(1, 2)).Do(_ => count++);         // non-void: runs without changing the configured return
sub.WhenForAnyArgs(x => x.Send(default!)).Do(...);    // ignore args
gateway.When(x => x.SendAsync(Arg.Any<Email>(), Arg.Any<CancellationToken>())).Do(...);   // Task members: no discard needed
```

`Do(Func<CallInfo, Task>)` is also accepted. For call-by-call sequences, `Do(Callback.First(...).Then(...))`
(see advanced.md).

## 7. Throwing exceptions

```csharp
using NSubstitute.ExceptionExtensions;

calc.Add(-1, -1).Throws(new ArgumentException());     // non-void; or .Throws<ArgumentException>()
calc.Add(default, default).ThrowsForAnyArgs<OverflowException>();
logger.When(x => x.Write("boom")).Throw<IOException>();   // void: When(...).Throw, singular
repo.GetAsync(id).ThrowsAsync(new TimeoutException()); // async: returns a faulted Task
gateway.SendAsync(default!, default).ThrowsAsyncForAnyArgs<HttpRequestException>();
```

**Use `ThrowsAsync` for `Task`/`ValueTask` members.** `.Throws` on an async member throws synchronously
at the call, before any `await`, which isn't how a real async method fails. Code that starts the task
and awaits it later, or `Task.WhenAll`, behaves differently (analyzer NS5003 flags this).

Once a call is configured to throw, re-configuring an overlapping call throws *during setup*. Use
`Configure()` (§9).

## 8. Auto-values and recursive mocks

When a member isn't configured, it returns:

- an **empty** `string` or array (not null);
- for an **interface, delegate, or purely virtual class**, a **substitute**, and the same one each time
  for the same arguments. So `context.CurrentRequest.Identity.Name.Returns("Eric")` works without setting
  up the middle links. Long chains break the Law of Demeter; prefer passing what's needed;
- a completed `Task`, or a `Task<T>` with the auto-value for `T` inside;
- empty `IQueryable<T>`/`IObservable<T>`;
- otherwise `default` (`0`, `false`, null for a non-substitutable class).

So a test can pass with an unconfigured dependency returning `""` or a dummy substitute. If the test
depends on a value, configure it explicitly.

## 9. Configure() — safe re-configuration

```csharp
calc.Add(Arg.Any<int>(), Arg.Any<int>()).Throws<InvalidOperationException>();
// calc.Add(1, 2).Returns(3);         // would THROW here: calling Add(1, 2) runs the existing config
calc.Configure().Add(1, 2).Returns(3);   // tells NSubstitute "this call is setup, not a real call"
```

Use it whenever you configure a call that an earlier, broader configuration already covers with a
callback or exception, and always before configuring a member of a partial substitute (otherwise the
real method runs first). A matcher in the call (e.g. `Arg.Is(1)`) also implies configuration, but write
`Configure()` explicitly.

## 10. Gotchas

These make a test pass when it shouldn't, or fail somewhere unrelated. Check for them when debugging or
reviewing NSubstitute code.

1. **Non-virtual class members are invisible.** `classSub.Received().NonVirtual()` **always passes**
   (verified: no exception even with zero calls). `.Returns` on it misconfigures whichever call comes next.
   The real code runs. Substitute an interface instead, or make the member virtual only if the design
   allows it (`unit-tests` D8 says don't add `virtual` just for mocking). The analyzers catch this
   (NS1000-series).
2. **Class constructors run for real.** `Substitute.For<SomeClass>()` executes the constructor.
3. **Stray argument matchers poison later calls.** A matcher used with a real object, a non-virtual
   member, or as a value (`.Returns(Arg.Any<string>())`, `sut.Do(Arg.Any<int>())`) is left pending. The
   *next* substitute interaction throws `RedundantArgumentMatcherException`, possibly in a different
   test. When that exception appears in an innocent test, look at the test that ran before it.
4. **Arguments are stored by reference.** Assertions see an argument's state *now*, not at call time. If
   production code mutates the object after passing it, `Arg.Is(p => p.Name == "Carrot")` fails. Capture
   the values you care about with `Arg.Do` at call time.
5. **Matchers on out/ref vars you assign to.** `out Arg.Is(value)` captures `value` at setup. After the
   callback assigns it, later calls stop matching.
6. **Last configuration wins**, including a later broad `Arg.Any` that overrides an earlier specific
   setup (§3).
7. **Omitted optional parameters mean `default`**, not "any" (§4). This is the usual cause of an
   unexpected `ReceivedCallsException` on async methods with a `CancellationToken`.
8. **Literal default values next to matchers** throw `AmbiguousArgumentsException` (§4).
9. **`Throws` on async members throws synchronously** (§7).
10. **Auto-values hide missing setup** (§8).
11. **Internal types/members** need `InternalsVisibleTo("DynamicProxyGenAssembly2")` (advanced.md).
12. **Threads**: finish configuring before running code that calls the substitute on other threads, and
    wait for that code to finish before calling `Received()`.
13. **Matchers in expression trees** (`Expression<Action>`) won't compile (CS8153), because matchers
    `ref`-return. Move the assertion out of the lambda.

## 11. Shape of a typical test

```csharp
[Fact]
public async Task Registering_a_user_sends_a_welcome_email()
{
    var gateway = Substitute.For<IEmailGateway>();              // unmanaged dependency: mock
    var users = new InMemoryUserStore();                         // managed/intra-system: real or fake
    var sut = new RegistrationService(users, gateway);

    await sut.RegisterAsync("a@b.dk");

    await gateway.Received(1).SendAsync(
        Arg.Is<Email>(e => e.To == "a@b.dk" && e.Subject == "Welcome"),
        Arg.Any<CancellationToken>());
    gateway.ReceivedCalls().Count().ShouldBe(1);                 // and nothing else was sent
}
```

For stubs (incoming queries), configure `Returns` and assert on the SUT's result, never on
`Received()` (`unit-tests` M3).
