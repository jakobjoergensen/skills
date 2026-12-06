# NSubstitute: less common API

Verified against NSubstitute 6.2.0. Several of these features (`ForPartsOf`, protected-member
configuration, heavy callbacks) are signs of a design problem by the `unit-tests` skill's rules (M9: no
partial mocks). This file documents them so existing code can be read, fixed, or migrated off them. It
doesn't recommend them for new tests.

Contents: 1. Raising events · 2. out/ref arguments · 3. Callback builder · 4. ReturnsForAll ·
5. Partial substitutes · 6. ForTypeForwardingTo · 7. Protected members · 8. Custom argument matchers ·
9. Internal types · 10. Compat matchers and expression trees · 11. Threading

## 1. Raising events

Events can only be raised through the `+=` syntax:

```csharp
engine.Idling += Raise.Event();                                   // EventHandler: sender and args auto-created
engine.Idling += Raise.EventWith(new object(), EventArgs.Empty);  // explicit sender and args
engine.LowFuel += Raise.EventWith(new LowFuelEventArgs(10));      // EventHandler<T>: args without a default ctor
engine.RevvedAt += Raise.Event<Action<int>>(123);                 // Action / custom delegate events
sub.PropertyChanged += Raise.Event<PropertyChangedEventHandler>(this, new PropertyChangedEventArgs("Name"));
```

To check that the SUT raises *its own* event, either subscribe a lambda that sets a flag, or subscribe a
delegate substitute and assert on it:

```csharp
var handler = Substitute.For<EventHandler<LowFuelEventArgs>>();
fuel.LowFuelDetected += handler;
fuel.Check();
handler.Received().Invoke(fuel, Arg.Is<LowFuelEventArgs>(e => e.PercentLeft < 20));
```

## 2. out and ref arguments

Set them by index through `CallInfo`, in `Returns` or `When..Do`:

```csharp
lookup.TryGet("key", out Arg.Any<string>())
      .Returns(ci => { ci[1] = "value"; return true; });

lookup.TryGet("key", out var v).ShouldBeTrue();
v.ShouldBe("value");
```

See SKILL.md §10.5 for the matcher-on-an-assigned-variable trap.

## 3. Callback builder

A different action on each call, for `When(...).Do(...)`:

```csharp
sub.When(x => x.Poll()).Do(
    Callback.First(_ => log.Add("1"))
            .Then(_ => log.Add("2"))
            .ThenThrow(new TimeoutException())       // 3rd call throws
            .ThenKeepDoing(_ => log.Add("+"))        // every call after that
            .AndAlways(_ => count++));               // every call, even ones that throw
```

The entry points are `Callback.First`, `FirstThrow`, `Always` and `AlwaysThrow`. For non-void members, a
sequence of functions in `Returns(f1, f2, f3)` is usually simpler.

## 4. ReturnsForAll

`using NSubstitute.Extensions;`. Sets a fallback for every call returning exactly type `T` that isn't
configured explicitly. Explicit `Returns` still wins. Useful for fluent builders:

```csharp
var builder = Substitute.For<IQueryBuilder>();
builder.ReturnsForAll<IQueryBuilder>(builder);   // every chained call returns the same sub
```

The type must match exactly: `ReturnsForAll<Cat>` doesn't cover a member that returns `Animal`. There's
also a `Func<CallInfo, T>` overload.

## 5. Partial substitutes (ForPartsOf)

A real instance whose *virtual* members can be overridden. Real code runs by default, **including while
you configure**, unless you use `Configure()`:

```csharp
var reader = Substitute.ForPartsOf<SummingReader>();
reader.Configure().ReadFile("foo.txt").Returns("1,2,3");   // without Configure, the real ReadFile runs first
reader.Read("foo.txt").ShouldBe(6);

var server = Substitute.ForPartsOf<EmailServer>();
server.WhenForAnyArgs(x => x.Send(default!, default!)).DoNotCallBase();   // void: stop the base call
```

`When(...).CallBase()` goes the other way: it makes a regular class substitute call the real
implementation for that member. A partial sub records calls to virtual members, so `Received()` works on
it (a "spy").

**Migrating off it** (`unit-tests` M9): a partial mock usually means one class mixes decision logic with
I/O. Extract the I/O (here, `ReadFile`) behind an interface you own and inject it, or make the logic a
pure function of the data.

## 6. ForTypeForwardingTo

```csharp
var sub = Substitute.ForTypeForwardingTo<IConcrete, ConcreteImpl>();
sub.NonVirtual();                          // forwards to the real ConcreteImpl (works for sealed classes too)
sub.Configure().Virt().Returns(7);         // override chosen interface members
```

Calls go to a real `TClass` instance through the interface, so this works with sealed classes and
non-virtual implementations. Calls the object makes to itself go straight to the real methods, so they
aren't intercepted or recorded. It's a partial substitute in disguise, so the M9 objections apply.

## 7. Protected members

`using NSubstitute.Extensions;`. These are string-based, for protected virtual members of class
substitutes:

```csharp
sub.Protected("GetValue", Arg.Any<string>()).Returns(5);  // configure by name
sub.When("DoWork", Arg.Any<int>()).DoNotCallBase();       // When/Do by name
```

Pass the arguments as **matchers** (`Arg.Any<string>()`, `Arg.Is("x")`), not plain values. NSubstitute
works out the method's signature from the matcher types. `Protected("GetValue", "x")` throws
`ProtectedMethodNotFoundException ... GetValue()`. These calls aren't refactor-safe. Prefer testing
through the public surface.

## 8. Custom argument matchers (6.0+)

Implement `IArgumentMatcher<T>` (`NSubstitute.Core.Arguments`), and optionally `IDescribeSpecification`
and `IDescribeNonMatches` (`NSubstitute.Core`) for good failure messages. Use it through `Arg.Is(matcher)`:

```csharp
class GreaterThan<T>(T value) : IArgumentMatcher<T>, IDescribeSpecification, IDescribeNonMatches
    where T : IComparable<T>
{
    public bool IsSatisfiedBy(T argument) => argument.CompareTo(value) > 0;
    public string DescribeSpecification() => $">{value}";
    public string DescribeFor(object? argument) => $"{argument} is not > {value}";
}

// Factory typed as IArgumentMatcher<T>, so Arg.Is picks the matcher overload:
static IArgumentMatcher<T> Gt<T>(T v) where T : IComparable<T> => new GreaterThan<T>(v);

calc.Received().Add(1, Arg.Is(Gt(10)));
calc.Received().Add(1, Arg.Is<int>(new GreaterThan<int>(10)));   // or give the type argument explicitly
// Failure: "Add(1, >10)" ... "arg[1]: 2 is not > 10"
```

`Arg.Is(new GreaterThan<int>(10))` **doesn't compile** (CS1503). Inference picks `Arg.Is<T>(T value)`
with `T = GreaterThan<int>`. Return the matcher as `IArgumentMatcher<T>`, or write `Arg.Is<int>(...)`.

For one-offs, `Arg.Is(ArgMatchers.Matching<T>(pred))` and `Arg.Is(ArgMatchers.EqualTo(v))` (`using static
NSubstitute.ArgMatchers;`) build matchers without a class. Usually `Arg.Is<T>(pred)` is enough.

## 9. Internal types and members

The proxy lives in a generated assembly. To substitute `internal` interfaces or classes, add to the
production project:

```xml
<ItemGroup>
  <InternalsVisibleTo Include="DynamicProxyGenAssembly2" />
  <InternalsVisibleTo Include="MyProject.Tests" />
</ItemGroup>
```

(or `[assembly: InternalsVisibleTo("DynamicProxyGenAssembly2")]`). Non-virtual internal members still
can't be intercepted.

## 10. Compat matchers and expression trees

`Arg.Compat.*` and `NSubstitute.Compatibility.CompatArg` exist for pre-C# 7 compilers. They are
**obsolete** and scheduled for removal in v7. Don't write new code with them. Their one remaining use is
inside an `Expression<...>` lambda, where `ref`-returning `Arg.*` matchers fail with CS8153. Better: move
the NSubstitute call out of the expression.

## 11. Threading

Production code may call a substitute from many threads. The test must not configure or assert while
that is happening. Arrange everything first, run the code and await it to completion, and only then call
`Received()`.
