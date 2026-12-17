# Live Variables

!!! note "Unreleased Feature"
    Live variables have not yet been released. This chapter documents planned
    functionality that is not currently available. The constructs it describes,
    `live`, `var live`, `set live`, `await`, `upon`, `when` and `batch`, exist
    only in the new Verse VM, behind a switch that is off in shipping builds.
    The compiler's own test suite records that where a construct is not
    available its keyword is not a keyword at all, so the compiler reports it
    as an unknown identifier. With the switch on, the constructs need no
    special access, and the examples in this chapter are compiled and run
    against that VM. Where a form is still rejected even there, the text says
    so.

A live variable recomputes its value whenever something it depends on
changes. You state the relationship once, and Verse tracks which
variables were read while evaluating it and re-evaluates when any of
them is updated.

If `A` is defined in terms of `B`, you do not write a callback or an
observer to keep them in step, and you cannot forget to. The intent
that `A` always reflects some function of `B` is in the declaration
itself.

Live variables build a foundation for reactive programming constructs,
including `await`, `upon`, and `when`. Understanding live variables is
essential for working with Verse's event-driven programming model,
particularly for game development scenarios where many values must
stay synchronized.

## Live Expressions

A *live expression* establishes a dynamic relationship between a
variable and a guard. Once established, the target is automatically
re-evaluated whenever any of the guard's dependencies change, keeping
the variable in sync.

<!--versetest-->
<!-- 01 -->
```verse
var X:int = 0
var Y:int = 0
set live X = Y+1  # X now tracks Y

set Y = 5
X = 6             # X followed Y without being assigned
```

In the above, `set live X = Y+1` is a live expression, the target is
the previously declared variable `X` and the guard is the expression
`Y+1` with a dependency on variable `Y`.

Live variables extend mutable variables (see
[Mutability](05_mutability.md)) with automated dependency tracking:
any variable read during the evaluation of the guard expression is
tracked. When any of those variables change, the guard is
re-evaluated, and the target variable updates automatically.

### Declaration Forms

Live variables can be declared in several ways, each suited to different use cases:

<!--NoCompile-->
<!-- 02 -->
```verse
# Live variable declaration
var live X:int = Exp

# Live assignment to existing variable
var X:int = 0
# ... later ...
set live X = Exp

# Immutable live variable
live Y:int = Exp

# Variable with a function type (with <reads> effect)
var X: F = Exp            # Initial value computed normally
var live X: F = Exp       # Initial value tracked for dependencies

# Immutable variable with a function type
X: F = Exp                # Initial value computed normally (F may not have <reads>)
live X: F = Exp           # Initial value tracked for dependencies

# Input-output variable pairs
var In->Out: F = Exp      # Initial value computed normally
var live In->Out: F = Exp # Initial value tracked for dependencies

In->Out: F = Exp          # Initial value computed normally
live In->Out: F = Exp     # Initial value tracked for dependencies
```

The most common form, `var live X = Exp`, creates a mutable variable
whose initial value comes from evaluating the guard and subsequently
updates whenever dependencies change. The guard expression can read
other variables, and those reads are tracked to establish the
dependency relationship.

The assignment form, `set live X = Exp`, converts an existing variable
into a live variable by attaching a guard. This is useful when you
need to make a variable reactive after initialization or conditionally
based on program state.

Immutable live variables, declared with just `live Y = Exp`, cannot be
directly written but still update automatically when their guard's
dependencies change. This provides a read-only reactive value, useful
for derived computations that should never be manually overridden.

Those three forms differ only in how the guard is attached; once
attached, they all behave alike:

<!--versetest-->
<!-- 03 -->
```verse
var Source:int = 1

var live Mutable:int = Source + 1  # live from its declaration
live Immutable:int = Source + 2    # never assigned, still tracks Source

var Attached:int = 0
set live Attached = Source + 3     # made live after initialization

set Source = 10
Mutable = 11
Immutable = 12
Attached = 13
```

When a variable's type is a function with the `<reads>` effect, as in
`X: F = Exp` or `var X: F = Exp`, the variable becomes live through its
type (assignments are filtered through the function, and changes to the
function's dependencies trigger recalculation). The `live` keyword in the
declaration determines whether the initial expression `Exp` is also tracked
for dependencies. Without `live`, `Exp` is evaluated once; with `live`,
dependencies in `Exp` are tracked and can trigger updates before the
first assignment. The one combination that is rejected is the plain
immutable form `X: F = Exp` with a function that has the `<reads>`
effect: such a variable would have to change when the function's
dependencies do, yet nothing in its declaration says it can, so the
compiler asks for `live X: F = Exp` or `var X: F = Exp` instead.

Input-output pairs, written `In->Out: F = Exp` or `var In->Out: F = Exp`,
create two variables where one captures raw values and the other holds
transformed values. Again, the `live` keyword controls whether the initial
expression `Exp` is tracked for dependencies. The pair syntax is part of
the design but is not accepted by the compiler yet.

The following sections detail these more complex forms.

### Functions as Types

Verse allows functions to be used as types for variables. When a
function with the `<reads>` effect is used as a type, the variable
automatically becomes live, updating whenever the function's
dependencies change.

<!--versetest
assert_semantic_error(3547):
    FunctionAsType()<transacts>:void =
        var Mult:int = 2
        Multiply(Arg: int)<reads>:int = Arg * Mult
        var X : Multiply = 0
        set X = 10
        set Mult = 1
assert_semantic_error(3532):
    Twice(X:int)<closed><computes>:int = X * 2
    Twice(X:float)<computes>:float = X * 2.0
-->
<!-- 27 -->
```verse
var Mult:int = 2

Multiply(Arg:int)<closed><reads>:int = Arg * Mult

var X:Multiply = 0

set X = 10
X = 20            # the write went through Multiply
set Mult = 1
X = 10            # Multiply reads Mult, so X was recomputed
```

In this example, `Multiply` serves dual roles: it is both a function
and a type for variable `X`.

A function can stand as a type only if it is marked `<closed>`. A
closed function is one that promises never to be overloaded: giving a
second definition of the same name, with whatever parameter types, is
error 3532. That promise is what lets the name denote a single
function, and so a single parameter type and a single result type,
which is everything a declaration such as `var X:Multiply` needs to
know. Leave the specifier off and the declaration is rejected with
error 3547, however suitable the function otherwise is.

When `Multiply` is used as a type, as in `var X : Multiply`, several
things happen:

- The storage type of `X` becomes `int` (the function's return type)
- Values assigned to `X` must be `int` (the function's parameter type)
- Each assignment passes through the function: `set X = 10` calls `Multiply(10)` and stores the result

`Multiply` also acts as a live expression: because it has a `<reads>`
effect (it reads mutable variable `Mult`), the variable declaration
becomes a live expression with `Multiply` as its guard. This creates
two ways the value changes:

1. **Direct assignment:** `set X = 10` filters the value through `Multiply`, storing 20
2. **Dependency updates:** `set Mult = 1` triggers recalculation, updating `X` to 10

This pattern elegantly combines transformation (every write is
filtered) with reactivity (changes to dependencies trigger updates).

The value that was written is not lost when it is filtered. Verse
keeps it, and each recalculation applies the function to that original
input again, which is why `X` could go from 20 back to 10 above rather
than staying at whatever `Multiply` had last produced. Whether the
*initial* expression is also watched is what the `live` keyword in the
declaration decides:

<!--versetest
assert_semantic_error(3552):
    ImmutableReads()<transacts>:void =
        var Mult:int = 2
        Multiply(Arg:int)<closed><reads>:int = Arg * Mult
        Fixed:Multiply = 0
assert_semantic_error(3512):
    Scale(Arg:int)<closed><reads>:int = Arg
    scaled := class:
        var Value:Scale = 1
-->
<!-- 28 -->
```verse
var Mult:int = 2
var Base:int = 5

Multiply(Arg:int)<closed><reads>:int = Arg * Mult

var Plain:Multiply = Base         # Base is read once
var live Tracked:Multiply = Base  # Base is a dependency too
live Constant:Multiply = Base     # as Tracked, but never assigned

set Base = 6
Plain = 10                        # still Multiply(5)
Tracked = 12
Constant = 12

set Mult = 3                      # all three depend on Mult through their type
Plain = 15
Tracked = 18
Constant = 18
```

A function with the `<reads>` effect makes its variable live, so the
variable has to be one that is allowed to change. Declaring an
immutable local `Fixed:Multiply = 0`, with neither `var` nor `live`,
is error 3552. A `<reads>` function also cannot yet type a field of a
class: `var Value:Scale = 1` in a class body is error 3512. Only a
function that reads no mutable state can be the type of a field.

A closed function that reads nothing mutable is simpler. It only
transforms what is stored, at the declaration and at every later
write, and since nothing can ever trigger a recalculation it may type
an immutable definition as well. A compound assignment is a write like
any other: the operation is applied to the stored value and the result
is passed through the function again.

<!--versetest-->
<!-- 29 -->
```verse
Label(N:int)<closed><computes>:string = "#{N}"
Bump(N:int)<closed><computes>:int = N + 1

Tag:Label = 7        # stores Label(7); the type of Tag is string
Tag = "#7"

var Level:Bump = 1   # stores Bump(1)
Level = 2
set Level += 3       # stores Bump(2 + 3)
Level = 6
```

### Input-Output Variables

Input-output variable pairs capture both raw input values and their
transformed outputs. The syntax `var In->Out:F=Exp` creates two
related variables where `Out` is the writable variable and `In`
automatically stores the untransformed value before it passes through
function `F`.

This pattern elegantly handles common game scenarios where values must
stay within dynamic constraints. Consider health that must remain
within bounds:

<!--versetest
assert_semantic_error(3549):
    health_clamp := class:
        var Lower:int = 0
        var Upper:int = 100
        Evaluate(Value:int)<closed><reads>:int =
            if (Value < Lower) then Lower else if (Value > Upper) then Upper else Value
    BindHealth()<transacts>:void =
        Bounds := health_clamp{}
        var BaseHealth->Health: Bounds.Evaluate = 50
<#
-->
<!-- 05 -->
```verse
health_clamp := class:
    var Lower:int = 0
    var Upper:int = 100
    Evaluate(Value:int)<closed><reads>:int =
        if (Value < Lower) then Lower else if (Value > Upper) then Upper else Value

Bounds := health_clamp{}
var BaseHealth->Health: Bounds.Evaluate = 50

set Health = 75       # BaseHealth = 75, Health = 75
set Health = 120      # BaseHealth = 120, Health = 100 (clamped)
set Bounds.Upper = 60 # BaseHealth = 120, Health = 60 (reclamped)
```
<!-- #> -->

When you write to `Health`, two things happen:

 1. The raw value is stored in `BaseHealth`
 2. The value is passed through `Bounds.Evaluate`, and the result is stored in `Health`

Because `Bounds.Evaluate` has a `<reads>` effect (it reads the mutable
variables `Lower` and `Upper`), this becomes a live expression. When
the constraints change, `Health` is automatically recalculated from
`BaseHealth`.

#### How It Works

The declaration `var BaseHealth->Health: Bounds.Evaluate = 50` creates a live expression where:

- `BaseHealth` stores the raw input value (read-only from external perspective)
- `Health` stores the clamped value (read-write)
- `Bounds.Evaluate` is the transformation function with a `<reads>` effect

The object `Bounds` is an instance of class `health_clamp` with mutable bounds `Lower` and `Upper`. Because `Evaluate` reads these mutable variables, changes to them trigger recalculation:

- `set Health=75` — The value passes through unchanged, so both `BaseHealth` and `Health` become 75
- `set Health=120` — Exceeds `Upper`, so `BaseHealth` becomes 120 but `Health` becomes 100
- `set Bounds.Upper=60` — The constraint changes, triggering recalculation: `Health` updates to 60 while `BaseHealth` remains 120

Using an instance method like `Bounds.Evaluate` allows multiple
independent clamps in the same context, each with its own dynamic
bounds.

The pair declaration itself is not accepted by the compiler yet: the
`BaseHealth->Health` on the left of the colon is reported as error
3549, a left-hand side that cannot be defined. Everything else in the
example already works. A method can be used as a type just as a
function can, provided it is `<closed>`, so the clamped half of the
pair can be declared on its own:

<!--versetest
health_clamp := class:
    var Lower:int = 0
    var Upper:int = 100
    Evaluate(Value:int)<closed><reads>:int =
        if (Value < Lower) then Lower else if (Value > Upper) then Upper else Value
-->
<!-- 30 -->
```verse
Bounds := health_clamp{}
var Health:Bounds.Evaluate = 50

set Health = 75
Health = 75

set Health = 120
Health = 100            # clamped

set Bounds.Upper = 60
Health = 60             # reclamped when the bound moved

set Bounds.Upper = 200
Health = 120            # the value written earlier was kept all along

Tight := health_clamp{Upper := 10}
var Armor:Tight.Evaluate = 50
Armor = 10              # a second clamp with bounds of its own
```

The last assertion on `Health` shows that the raw input is still
there: raising the bound brings back the 120 that was written, not the
100 or the 60 the variable held in between. What the pair syntax will
add is a name, `BaseHealth`, through which a program can read that raw
value.

#### Access Control

The scope of input and output variables can be controlled
independently by adding access specifiers: for example `var
In<private>->Out<public>:t` makes the base value private while
exposing the constrained value publicly.

### Restricted Effects and Stability

Live variable guards cannot have the `<writes>` effect. This
fundamental restriction prevents side effects during guard
evaluation, which Verse must be able to perform freely whenever
dependencies change.

<!--versetest
assert_semantic_error(3512):
    GuardWrites()<transacts>:void =
        var X:int = 0
        var Calls:int = 0
        set live X = block:
            set Calls += 1
            Calls
<#
-->
<!-- 06 -->
```verse
var X:int = 0
var Calls:int = 0
set live X = block:
    set Calls += 1  # ERROR: a guard cannot have the writes effect
    Calls
```
<!-- #> -->

For the same reason a guard may not transfer control out of itself. A
guard is evaluated again and again, long after the statement that
declared it has finished, so a `return` or a `break` inside it would
have no function call or loop iteration left to leave. The compiler
rejects both, with error 3685 in the value of a `set live` and error
3686 in the value of a `var live` or `live` declaration:

<!--versetest
assert_semantic_error(3685):
    Main():void =
        var X:int = 0
        var Y:int = 0
        set live X = if (Y = 0) then { return } else 1
assert_semantic_error(3685):
    Main():void =
        var X:int = 0
        var Y:int = 0
        loop:
            set live X = if (Y = 0) then { break } else 1
            break
assert_semantic_error(3686):
    Main():void =
        var Y:int = 0
        var live X:int = if (Y = 0) then { return } else 1
assert_semantic_error(3686):
    Main():void =
        var Y:int = 0
        loop:
            var live X:int = if (Y = 0) then { break } else 1
            break
assert_semantic_error(3502):
    F():void =
        var Y:int = 0
        Z:int = live Y
assert_semantic_error(3552):
    Main():void =
        var X:int = 0
        set live X += 1
<#
-->
<!-- 31 -->
```verse
var X:int = 0
var Y:int = 0
set live X = if (Y = 0) then { return } else 1       # ERROR 3685

var live Z:int = if (Y = 0) then { return } else 1   # ERROR 3686
```
<!-- #> -->

The word `live` itself belongs to those three forms and to nothing
else. It is part of a declaration, `live Y:int = Exp` or `var live
X:int = Exp`, or of an assignment, `set live X = Exp`; it is not an
operator that turns an expression into a live one. Writing it anywhere
else, as in `Z:int = live Y` or as a function argument, is error 3502.
The assignment form must also be a plain `=`: there is no live
compound assignment, and `set live X += 1` is error 3552.

Live variables with interdependencies can form cycles. When target
expressions use idempotent operations and values are comparable, these
cycles can naturally converge to fixed points.

<!--versetest-->
<!-- 07 -->
```verse
var X:int = 2
var Y:int = 2

set live X = if (Y < 0) then 0 else Y - 1
set live Y = if (X < 0) then 0 else X - 1

X = -1  # stabilized
Y = 0
```

If the type of the variable is comparable, the guards are re-evaluated
until values stabilize. In this example, `X` decrements to -1, `Y`
clamps to 0, and `X` would recompute but produces -1 again, so the
system stabilizes.

However, cycles without proper termination conditions can
diverge. Verse cannot prevent all divergence—care must be taken when
designing interdependent live variables.

This has a subtle implication: since any variable might become live
after creation, reading any variable must be assumed to potentially
trigger guard evaluation and, in the worst case, trigger a cycle. The
effect system accounts for this: the `<writes>` effect implies
`<diverges>` because any write might trigger cyclic live variable
evaluation. The following illustrates a cyclic definition when `X` is
larger than 0:

<!--versetest
Diverge()<transacts>:void =
    var X:int = 1
    var live Y:int = if (X>0) then X+1 else 0
    set live X = Y
<#
-->
<!-- 08 -->
```verse
var X:int = 1
var live Y:int = if (X>0) then X+1 else 0

set live X = Y  # Y feeds X feeds Y: never stabilizes
```
<!-- #> -->

### Tracking Dependencies

Live variables track dependencies dynamically at runtime, not statically from source code. 
A variable becomes a dependency only when it is actually read during evaluation, not merely when it appears in the guard expression:

1. *Runtime tracking:* Dependencies are determined by which variables are actually accessed during each evaluation
2. *Transitive tracking:* Dependencies include variables read in called functions
3. *Dynamic changes:* The dependency set can change from one evaluation to the next

Consider this example:

<!--versetest-->
<!-- 09 -->
```verse
var X:int = 1
var Y:int = 2
var Z:int = 3

Choose(Value:int)<reads>:int =
   if (Value > 0) then X else Y

var live W:int = Choose(Z)
W = 1                         # dependencies: {Z, X}

set Z = 0
W = 2                         # dependencies: {Z, Y}
```

Initially, `Choose(Z)` reads `Z` (which is 3) and evaluates the `then` branch, reading `X`, yielding `W=1` with dependencies `{Z, X}`.

After `set Z=0`, the change to `Z` triggers re-evaluation. Now
`Choose(Z)` reads `Z` (which is 0) and evaluates the `else` branch,
reading `Y`. This results in `W=2` with new dependencies `{Z, Y}`.

Notice how `Y` became a dependency only when the execution path
changed. If `X` is subsequently modified, `W` will *not* update
because `X` is no longer in the dependency set. This dynamic tracking
ensures that live variables only react to changes that actually affect
their current value.

Tracking reaches inside containers as well. A guard that reads the
`Length` of a map depends on the set of keys, so it is re-evaluated
when a key is added, while overwriting the value of an existing key
leaves the length, and therefore the live variable, as it was:

<!--versetest-->
<!-- 32 -->
```verse
var Inventory:[string]int = map{"Sword" => 1}
var live Kinds:int = Inventory.Length
Kinds = 1

set Inventory["Shield"] = 1  # a new key
Kinds = 2

set Inventory["Sword"] = 3   # an existing key: same length
Kinds = 2
```

### Turning Off Liveness

A live variable established through its guard (not its type) can be
turned off by a subsequent regular assignment.

<!--versetest-->
<!-- 10 -->
```verse
var X:int = 0
var Y:int = 5
set live X = Y  # X is now live, tracking Y

set Y = 10
X = 10
set X = 20      # X is now a regular variable again
set Y = 15
X = 20          # no longer tracking Y
```

This allows temporary reactive behavior that can be disabled when no
longer needed. However, variables that are live through their type
expression remain live permanently—their reactive behavior is
intrinsic to their type.

## Reactive Constructs

Live variables form the foundation for three reactive constructs that
handle asynchronous events without explicit callbacks: `await`,
`upon`, and `when`.

### The await Expression

The `await` expression suspends execution until a target expression
succeeds, providing a synchronization primitive for asynchronous
programming.

<!--versetest-->
<!-- 11 -->
```verse
gauge := class:
    var Level:int = 0

DoubleWhenFull(Source:gauge, Target:gauge)<suspends>:void =
    await{Source.Level > 10}   # suspends until the guard succeeds
    set Target.Level = Source.Level * 2
```

The target expression is evaluated immediately. If it fails, the
task suspends. Verse tracks which variables were read during
evaluation. Whenever those variables change, the guard is re-evaluated.
If it succeeds, execution resumes immediately.

If the guard already succeeds when the `await` is reached, there is
nothing to wait for: the expression completes at once and the task
carries on without suspending. Otherwise the task resumes at the first
write after which the guard succeeds. A write that leaves the guard
failing is invisible to the waiting task, whether it stores a new
value that still does not satisfy the condition or stores the value
the variable already held.

An `await` is an expression, and its value is the value of its guard
from the evaluation that succeeded. The task therefore does not need
to read the variables a second time to learn what it was waiting for:

<!--versetest-->
<!-- 33 -->
```verse
gauge := class:
    var Level:int = 0

WaitForPressure(Source:gauge, Target:gauge)<suspends>:void =
    Level := await{Source.Level > 10}  # the guard's value: the level that passed
    set Target.Level = Level

Boiler := gauge{}
Seen := gauge{}
spawn{WaitForPressure(Boiler, Seen)}

set Boiler.Level = 5
Seen.Level = 0       # the guard still fails: the task stays suspended

set Boiler.Level = 12
Seen.Level = 12      # resumed by this write, with the guard's value

AlreadyTrue(Out:gauge)<suspends>:void =
    var X:int = 3
    set Out.Level = await{X + 1}       # succeeds at once: no suspension

Result := gauge{}
spawn{AlreadyTrue(Result)}
Result.Level = 4
```

The same dynamic tracking that serves live variables serves the guard
of an `await`. A guard that looks up a key in a map fails while the
key is absent and is re-evaluated when the key is inserted, and a
guard on the length or on an element of an array wakes when the array
grows:

<!--versetest-->
<!-- 34 -->
```verse
gauge := class:
    var Level:int = 0

WaitForEntry(Out:gauge)<suspends>:void =
    var Scores:[string]int = map{}
    branch:
        set Out.Level = await{Scores["Ada"]}  # fails: no such key yet
    if (set Scores["Bob"] = 1) {}             # another key: still waiting
    if (set Scores["Ada"] = 7) {}             # the key appears

Found := gauge{}
spawn{WaitForEntry(Found)}
Found.Level = 7
```

The practical implications are that you can write code that naturally
expresses "wait for this condition" without manually managing event
handlers or callback registration. The code suspends at the await
point and resumes exactly when the condition becomes true.

The guard expression must have effects `<reads><computes><decides>`
(see [Effects](13_effects.md))—it can read and compute but cannot
write. This ensures re-evaluation is side-effect free.
The body of `await` also cannot contain `branch` expressions, since
`branch` requires a `<suspends>` context and the guard must remain
side-effect free.

The restriction on the guard should not be mistaken for the
requirement on the code around it. Registering a watcher is itself an
effectful act, and one that is undone if the enclosing transaction
fails (see [Failures and Liveness](#failures-and-liveness)).
The function containing an `await` must therefore allow all of
`<transacts>` as well as `<suspends>`. Declaring it with only part of
that set, such as `<reads><suspends>` or `<computes><suspends>`, is
error 3512, even though the guard itself does no more than read. A
function declared without effect specifiers qualifies, so this is only
noticed in functions whose effects have been deliberately narrowed.
The same rule applies to `upon` and `when`, described next.

<!--versetest
assert_semantic_error(3512):
    Main()<reads><suspends>:void =
        await{1}
assert_semantic_error(3512):
    Main()<computes><suspends>:void =
        await{1}
assert_semantic_error(3512):
    Main()<reads>:void =
        upon(1){}
assert_semantic_error(3512):
    Main()<reads><writes>:void =
        when(1){}
assert_semantic_error(3512):
    Main()<writes><allocates>:void =
        when(1){}
-->
<!-- 35 -->
```verse
gauge := class:
    var Level:int = 0

WaitUntilFull(Source:gauge)<transacts><suspends>:void =
    await{Source.Level > 10}
```

### The upon Expression

The `upon` expression provides one-shot reactive behavior: when a
condition becomes true, execute some code once. Unlike `await`, which
resumes the current task, `upon` creates a new concurrent task that
runs when triggered.

<!--versetest-->
<!-- 12 -->
```verse
var Health:int = 100
var IsDead:logic = false

upon(Health <= 0):
    set IsDead = true

set Health = 50
IsDead = false  # the guard still fails

set Health = 0
IsDead = true   # the body ran

set IsDead = false
set Health = -10
IsDead = false  # the upon is spent; it fires only once
```

The `upon` expression evaluates its guard immediately and records the variables read. It then yields a `task(t)` where `t` is the result type of the body, representing the pending reactive behavior. When dependencies change, the guard is re-evaluated. If it succeeds, the body executes once, as that task, and the upon completes.

What fires an `upon` is the guard going from failing to succeeding. The body runs as part of the write that causes that transition, so its effects are already visible to the statement after the write, as the example shows. A write after which the guard still fails does nothing, and that includes a write that stores the value the variable already had. If the guard already succeeds when the `upon` is reached, there is no transition to wait for: the body runs right there, synchronously, before the `upon` expression returns, and the task it yields is already complete.

<!--versetest-->
<!-- 36 -->
```verse
var Ammo:int = 0
var Reloads:int = 0

upon(Ammo = 0):
    set Reloads += 1
Reloads = 1     # the guard held at registration: the body has already run

var Shots:int = 0
var Alerts:int = 0

upon(Shots > 0):
    set Alerts += 1

set Shots = Shots
Alerts = 0      # a write that changes nothing is not a transition

set Shots = 1
Alerts = 1      # failure to success: the body runs within this write
```

This one-shot behavior makes `upon` perfect for state transitions and event notifications. When a threshold is crossed, when a resource becomes available, when a timer expires—these scenarios naturally map to `upon`'s "fire once when condition becomes true" semantics.

The body must have the `<transacts>` effect (see [Effects](13_effects.md)), allowing it to read and write variables (including other live variables), with execution guaranteed to be atomic with respect to notifications. The function in which the `upon` appears must allow `<transacts>` in full as well, for the reason given for `await` above; an `upon` in a function declared `<reads>` is error 3512.

The body is not part of the function that registered it in any other sense. It may run long after that function has returned, so it cannot contain a `return` or a `break` that would leave the enclosing function or loop; either is error 3684.

<!--versetest
assert_semantic_error(3684):
    Main():void =
        loop:
            upon(1):
                break
            break
assert_semantic_error(3684):
    Watch(Health:int):void =
        upon(Health <= 0):
            return
<#
-->
<!-- 37 -->
```verse
Watch(Health:int):void =
    upon(Health <= 0):
        return          # ERROR 3684: nothing left to return from
```
<!-- #> -->

### The when Expression

The `when` expression provides continuous reactive behavior: every time a condition *becomes* true, execute some code. This creates a persistent observer that runs each time its guard goes from failing to succeeding.

<!--versetest-->
<!-- 38 -->
```verse
var Score:int = 0
var Updates:int = 0

when(Score > 10):
    set Updates += 1

Updates = 0      # the guard fails at registration, so nothing has run

set Score = 5
Updates = 0      # a write, but the guard still fails

set Score = 100
Updates = 1      # failure to success: the body runs

set Score = 200
Updates = 1      # the guard was already succeeding: no transition

set Score = 200
Updates = 1      # nor does writing the same value produce one

set Score = 0    # the guard fails again...
set Score = 50
Updates = 2      # ...so this write is a new transition
```

The `when` expression evaluates its guard immediately. If the guard succeeds, the body executes. Then it records the variables read by the guard and yields a `task(void)`. Whenever one of those dependencies is written, the guard is evaluated again, and the body executes again if the guard, which was failing before the write, now succeeds, creating a continuous observation loop. The trigger is this transition in the guard's outcome. It is not the write itself, and it is not a change in value: a write after which the guard is still failing, or still succeeding, runs nothing, whether the value stored is new or is the one the variable already held. For the body to run a second time, the guard has to fail first and then succeed again. Inside a `batch`, only the state at the end of the batch counts, as described under [The batch Expression](#the-batch-expression).

A guard that holds when the `when` is registered runs the body once, there and then. After that it behaves like any other: it must fail before it can fire again.

<!--versetest-->
<!-- 39 -->
```verse
var Lives:int = 3
var Greetings:int = 0

when(Lives > 0):
    set Greetings += 1

Greetings = 1    # the guard held at registration: the body ran at once

set Lives = 2
Greetings = 1    # still succeeding

set Lives = 0    # failing
set Lives = 1
Greetings = 2    # succeeding again
```

The transition rule has a consequence that is easy to trip over. A guard that cannot fail can never make a transition, so its body runs once at registration and never again. A bare variable is such a guard: `when(Score)` merely reads `Score`, which succeeds whatever value it holds, so it does *not* mean "whenever `Score` is written". Write the condition you are waiting for, as in `when(Score > 10)`; and if what you want is a value that follows another on every change, that is what a live variable is for (see [Derived Synchronization](#derived-synchronization)).

<!--versetest-->
<!-- 40 -->
```verse
var Score:int = 0
var Updates:int = 0

when(Score):         # always succeeds
    set Updates += 1

Updates = 1          # ran once, at registration

set Score = 100
Updates = 1          # and never again
```

This makes `when` ideal for responding to conditions that come and go as the program runs. Showing a warning each time health drops below a threshold, updating AI behavior each time a player comes into range, or restoring consistency each time two related variables drift apart all benefit from `when`'s persistent reactivity. Maintaining derived state that must mirror its source on every change is a job for a live variable instead.

The body executes with the `<transacts>` effect, and the when immediately re-registers after each execution, creating the continuous observation pattern. In fact the observer is armed again before the body starts, so a body whose own writes make its guard fail and then succeed is run again for the transition it caused, and two observers can drive each other through separate variables. Such chains need a condition that stops them, exactly as cyclic live variables do:

<!--versetest-->
<!-- 41 -->
```verse
var Ping:int = 0
var Pong:int = 0
var Rallies:int = 0

when(Ping = 1):
    set Rallies += 1
    set Ping = 0          # clear this guard before triggering the other
    if (Rallies < 4):
        set Pong = 1

when(Pong = 1):
    set Rallies += 1
    set Pong = 0
    if (Rallies < 4):
        set Ping = 1

set Ping = 1
Rallies = 4               # the two bodies ran alternately, then stopped
```

When one write completes the transition of several observers, their bodies run one after the other. For observers that were registered and have simply been waiting since, the order is the order of registration:

<!--versetest-->
<!-- 42 -->
```verse
var Stage:int = 0
var Order:[]int = array{}

when(Stage = 1):
    set Order += array{1}

when(Stage = 1):
    set Order += array{2}

set Stage = 1
Order = array{1, 2}
```

Do not build on more than that. When guards read several variables and are re-evaluated by intermediate writes, the order in which the current implementation delivers them can depart from registration order, and it is better to write observers whose results do not depend on which runs first.

As with `upon`, the function in which a `when` appears must allow `<transacts>` in full (error 3512 otherwise), and its body cannot contain a `return` or `break` aimed at the enclosing function or loop, which is error 3683.

<!--versetest
assert_semantic_error(3683):
    Main():void =
        loop:
            when(1):
                break
            break
assert_semantic_error(3683):
    Watch(Health:int):void =
        when(Health <= 0):
            return
assert_semantic_error(3512):
    Watch(Health:int)<reads>:void =
        when(Health <= 0) {}
<#
-->
<!-- 43 -->
```verse
Watch(Health:int):void =
    when(Health <= 0):
        return          # ERROR 3683
```
<!-- #> -->

### Cancellation

All three reactive constructs—`await`, `upon`, and `when`—return a `task` that can be canceled, allowing dynamic control over reactive behavior.

<!--versetest-->
<!-- 15 -->
```verse
StopObserving()<suspends>:void =
    var X:int = 0
    var Y:int = 0

    Watch := upon(X > 5):
        set Y = X

    Watch.Cancel()  # drops the dependency on X
    set X = 10      # Y remains 0
```

Canceling a task immediately removes all dependency tracking and prevents the associated code from running. This provides fine-grained control over the lifecycle of reactive behaviors, allowing you to enable and disable observations based on game state or user actions.

## The batch Expression

The `batch` expression groups multiple variable updates together, delaying notifications until the entire group completes. This prevents intermediate states from triggering reactive behaviors and ensures observers see consistent snapshots of related changes.

<!--versetest-->
<!-- 44 -->
```verse
var X:int = 0
var Y:int = 0
var Notices:int = 0
var NoticesInBatch:int = 0

when(X > 1 and Y < 10):
    set Notices += 100  # never fires: at the end of the batch Y is 10

when(X > 1):
    set Notices += 1

Notices = 0             # both guards fail at registration

batch:
    set X = 2           # X > 1 and Y < 10 holds here, but nobody is told
    set Y = 10
    set X += 5
    set NoticesInBatch = Notices

X = 7
NoticesInBatch = 0      # nothing was notified inside the batch
Notices = 1             # only the second guard holds in the final state
```

Inside a `batch` block, variable updates occur immediately but notifications to awaiting tasks and reactive constructs are deferred. When the batch completes, every guard that depends on a variable written in the batch is evaluated against the final state, so observers see the final consistent state rather than intermediate values.

What is delivered at the end of a batch is the *net* transition of each guard: its outcome before the batch compared with its outcome after it. Whatever the guard would have done in between does not count. In the example the first guard would have succeeded after `set X = 2`, while `Y` was still 0, but by the end of the batch it fails again, as it did before the batch, so its body never runs. Without the `batch`, the same three writes are three separate steps, the intermediate state is visible, and both bodies run:

<!--versetest-->
<!-- 45 -->
```verse
var X:int = 0
var Y:int = 0
var Notices:int = 0

when(X > 1 and Y < 10):
    set Notices += 100

when(X > 1):
    set Notices += 1

set X = 2               # both guards go from failing to succeeding
set Y = 10
set X += 5

Notices = 101
```

The net-transition rule cuts both ways. A guard that fails before the batch and succeeds after it fires exactly once, however many times it flipped inside. A guard that succeeds inside the batch but fails again by the end does not fire. And a guard that succeeded before the batch and succeeds after it does not fire either, even if the batch made it fail for a while, because from the outside it never stopped succeeding:

<!--versetest-->
<!-- 46 -->
```verse
var Door:int = 0
var Opened:int = 0

when(Door = 1):
    set Opened += 1

batch:
    set Door = 1
    set Door = 0
Opened = 0        # opened and closed inside the batch: no net transition

batch:
    set Door = 1
    set Door = 0
    set Door = 1
Opened = 1        # failing before, succeeding after: one transition

batch:
    set Door = 0
    set Door = 1
Opened = 1        # succeeding before and after: no transition
```

Live variables are observers too, and a batch defers their updates in the same way. Inside the batch a live variable still reads as it did before the batch began, and it is recomputed once, against the final state, when the batch ends. Code inside a batch must therefore not expect a live variable to reflect writes made earlier in the same batch.

<!--versetest-->
<!-- 47 -->
```verse
var Base:int = 0
var live Double:int = Base * 2

batch:
    set Base = 5
    Double = 0    # not yet recomputed: still the value from before the batch
    set Base = 7

Double = 14       # recomputed once, from the final value of Base
```

One thing is not deferred. Turning off liveness by a plain assignment (see [Turning Off Liveness](#turning-off-liveness)) is part of the write itself rather than a notification, so it takes effect immediately even inside a batch. When the batch ends, the deferred update finds the live relationship already gone and the assigned value stands:

<!--versetest-->
<!-- 48 -->
```verse
var X:int = 0
var Y:int = 0
set live X = Y

batch:
    set Y = 5
    set X = 9   # ends the live relationship at once

X = 9           # not overwritten by the deferred update from Y
set Y = 6
X = 9           # and no longer tracking Y
```

Batch expressions nest: notifications are delayed until all enclosing batches complete, so a batch nested in another behaves exactly as if its writes had been written directly in the outer one. This composability ensures that no matter how deeply nested your code, you can guarantee atomic updates of related variables. A batch also takes part in transactions like any other code: if it runs inside a failure context that fails, its writes are rolled back and no transition is delivered at all.

<!--versetest-->
<!-- 49 -->
```verse
var Door:int = 0
var Opened:int = 0

when(Door = 1):
    set Opened += 1

batch:
    set Door = 1
    batch:
        set Door = 0
    Opened = 0    # the inner batch ended, but the outer one is still open
    set Door = 1
Opened = 1

set Door = 0
if:
    batch:
        set Door = 1
    false?        # the transaction fails, taking the batch with it
Opened = 1
```

The body of a batch must not have the `<suspends>` effect—all operations must complete immediately. This ensures batch blocks have well-defined boundaries and can't leave the system in an inconsistent state by suspending mid-update.

## Issues and Patterns

### API Design

Any variable appearing in the public interface of a class or module
can be made live by external code, potentially violating class
invariants. To avoid this, one could limit the exposure of mutable
variables or at least use access modifiers to control this:

<!--versetest
assert_semantic_error(3552, 3502):
    score_board := class:
        var Raw:int = 0
        var<private> live Shown<public>:int = Raw + 1
<#
-->
<!-- 17 -->
```verse
score_board := class:
    var Raw:int = 0
    var<private> live Shown<public>:int = Raw + 1
```
<!-- #> -->

Here `Shown` is publicly visible for reading but can only be updated by
the class itself. This prevents external code from attaching arbitrary guards that might break the class's
invariants.

The compiler does not accept `live` on a field of a class yet; the
declaration above is rejected with error 3552. Until it does, a class
can establish the same relationship for itself from a `block` clause,
using `set live` on an ordinary `var` field. The guard is attached
while the object is being constructed, and the access specifiers on
the field still decide who else may write to it:

<!--versetest-->
<!-- 50 -->
```verse
score_board := class:
    var Raw:int = 0
    var<private> Shown<public>:int = 0
    block:
        set live Shown = Raw + 1

Board := score_board{}
Board.Shown = 1

set Board.Raw = 4
Board.Shown = 5
```

### Failures and Liveness

Live variable updates and reactive construct triggers are integrated
in the failure semantics of Verse.  When there is a failure, live
variable updates are rolled back and their notifications are
suppressed.

<!--versetest-->
<!-- 18 -->
```verse
var X:int = 0
var Y:int = 0
var Fired:int = 0

upon(X > 0):
    set Fired += 1

if:
    set live X = Y + 5  # establishes the live relationship
    false?              # ...but the transaction fails

set Y = 10
X = 0                   # the live relationship was rolled back
Fired = 0               # and its notification was suppressed
```

This ensures that reactive behaviors only observe committed changes,
maintaining consistency even in the presence of speculative execution
and failure.

Runtime errors are a different matter from failure (see
[Failure](08_failure.md#runtime-errors)). Reactive code does not run at
some later, unrelated moment: a guard is re-evaluated, a live variable
recomputed and a `when` or `upon` body executed as part of the write
that triggers them. A runtime error raised by any of that code
therefore propagates out of the triggering write, to whoever performed
it, and the author of an innocent-looking `set` can find it
terminating with an error that originates in an observer registered
elsewhere. Inside a `batch` the observers run when the batch ends, so
that is where the error surfaces.

<!--versetest
assert_runtime_error:
    var Health:int = 100
    when(Health <= 0):
        Err("no handler for death")
    set Health = 0
assert_runtime_error:
    var Health:int = 100
    when(Health <= 0):
        Err("no handler for death")
    batch:
        set Health = 0
assert_runtime_error:
    var X:int = 0
    var Y:int = 0
    set live X = if (Y > 0) then Err("live recompute") else 0
    set Y = 1
<#
-->
<!-- 51 -->
```verse
var Health:int = 100

when(Health <= 0):
    Err("no handler for death")   # raises a runtime error

set Health = 0                    # the error propagates out of this write
```
<!-- #> -->

### Derived Synchronization

A common pattern is for multiple UI elements to reflect the same 
game state; live variables provide automatic synchronization:

<!--versetest-->
<!-- 19 -->
```verse
var PlayerScore:int = 0
var live DisplayedScore:int = PlayerScore
var live ScoreText:string = "Score: {PlayerScore}"

set PlayerScore = 42
DisplayedScore = 42
ScoreText = "Score: 42"

set PlayerScore = 43
DisplayedScore = 43
ScoreText = "Score: 43"
```

Every change to `PlayerScore` automatically updates both the numeric
display value and the formatted text, keeping the UI consistent
without manual coordination.

It is tempting to write this with an observer instead, copying the
score in the body of `when(PlayerScore):`. That does not work. The
guard merely reads the variable and so can never fail, which means the
body runs once, when the `when` is registered, and the display is
never updated again (see [The when Expression](#the-when-expression)).
A `when` reacts to a condition becoming true; a value that should
follow another is a live variable.

### Conditional Reactivity

Live variables can track different sources based on conditions:

<!--versetest-->
<!-- 20 -->
```verse
var UseAlternate:logic = false
var PrimaryValue:int = 10
var AlternateValue:int = 20
var CurrentValue:int = 0

set live CurrentValue =
    if (UseAlternate?) then AlternateValue else PrimaryValue
CurrentValue = 10

set UseAlternate = true
CurrentValue = 20

set AlternateValue = 30
CurrentValue = 30

set PrimaryValue = 15
CurrentValue = 30  # PrimaryValue is no longer a dependency
```

The dependency tracking is dynamic: when the condition changes, the
set of tracked variables changes accordingly, allowing flexible
reactive routing.

### Resource Loading

Use `upon` for one-time initialization when resources become available:

<!--versetest
StartGame()<transacts>:void = {}
-->
<!-- 21 -->
```verse
resource_manager := class:
    var TextureLoaded:logic = false
    var ModelLoaded:logic = false

    Initialize()<suspends>:void =
        upon(TextureLoaded? and ModelLoaded?):
            StartGame()
```

This pattern eliminates manual tracking of loading state. When both
resources finish loading, the game starts automatically.

### Modifier Stack (Under Consideration)

!!! warning "Not Finalized"
    The design of `modifier_stack` has not been finalized; material
    presented here is likely to change. The interface `modifier` and the
    class `modifier_stack` are declared in the engine, marked as
    available from Fortnite 41.00, but in a plugin that is not part of
    the VM this book's examples are tested against, where the names are
    unknown. The code in this section follows the current declarations
    and has not been compiled.

Game development often requires applying multiple modifiers to a single value. For instance, a player's health might need to be
clamped to a valid range, temporarily boosted by a health potion and automatically recomputed when dependencies change.

The `modifier_stack` pattern provides a composable solution using live variables and function-as-type, allowing ordered transformations that automatically update when any modifier's dependencies change.

The modifier stack consists of three components:

1. **`modifier(t)`** - An interface for modifiers that transform values of type `t`
2. **`modifier_stack(t)`** - A container that orders and composes modifiers
3. **Live variable** - Uses `modifier_stack.Evaluate` as its type for automatic reactivity

When you assign to a live variable with a modifier stack type, the value flows through each modifier in the order the modifiers were added, and the final result is stored. Because `modifier_stack.Evaluate` has the `<reads>` effect, changes to any modifier's dependencies (or adding/removing modifiers) trigger automatic recalculation.

The public API is as follows:

<!--NoCompile-->
<!-- 22 -->
```verse
modifier(t:type) := interface<computes>:
   Evaluate(InValue:t)<reads> : t

modifier_stack(t:type) := class(modifier(t)):
   # Add a Modifier to the end of the stack, so it is evaluated after all existing modifiers.
   # Returns a cancelable which can be used to remove Modifier from the stack.
   AddModifier(Modifier:modifier(t))<transacts> : cancelable

   # Returns the input evaluated against each modifier in the stack, in stack order.
   Evaluate<override>(InValue:t)<reads> : t
```

The `AddModifier` method returns a `cancelable` which can be used to remove the inserted modifier.
Removing a modifier triggers recalculation of any live variable associated with this stack.

`AddModifier` always appends. There is no position argument and no way
for creator code to insert a modifier ahead of those already present,
so the order of application is the order of the calls: a modifier that
must act first has to be added first. Because `modifier_stack(t)` itself
implements `modifier(t)`, a whole stack can be added to another stack as
a single entry, which is the way to keep a group of modifiers together
at one place in a larger sequence.

For example, consider the following, which creates a live variable `Health`
filtered through a modifier stack. It demonstrates two modifiers working
together: a `magic_potion` that multiplies health, and a `clamp` that bounds
values within a range. The variable automatically recomputes when the
multiplier changes or when modifiers are added to the stack.

<!--NoCompile-->
<!-- 23 -->
```verse
magic_potion := class(modifier(float)):
   var Value:float
   Evaluate<override>(Arg:float)<reads>:float = Arg * Value

clamp := class(modifier(float)):
   var Low:float
   var High:float
   Evaluate<override>(Arg:float)<reads>:float =
       if (Arg<Low) then Low else { if (Arg>High) then High else Arg }

Potion := magic_potion{ Value:= 2.0 }
Bounds := clamp{Low:=1.0, High:= 12.0 }

HealthStack := modifier_stack(float){}
RevokePotion := HealthStack.AddModifier(Potion)  # Added first, so applied first
HealthStack.AddModifier(Bounds)                  # Added second, so applied second

var Health : HealthStack.Evaluate = 5.0  # 5.0 * 2.0 = 10.0 (then clamped to [1.0, 12.0])
set Potion.Value = 3.0                   # 5.0 * 3.0 = 15.0 (clamped to 12.0)
RevokePotion.Cancel()                    # 5.0 (no potion, just clamp to [1.0, 12.0])
```

The value flows through modifiers in the order they were added:

1. **Initial:** 5.0 → Potion (×2.0) → 10.0 → Bounds → 10.0
2. **After changing `Potion.Value`:** 5.0 → Potion (×3.0) → 15.0 → Bounds → 12.0
3. **After removing potion:** 5.0 → Bounds → 5.0

The last step of the example, declaring `Health` with
`HealthStack.Evaluate` as its type, relies on the rule described in
[Functions as Types](#functions-as-types), which asks for a `<closed>`
function. The engine's current declaration of `Evaluate` does not carry
that specifier, so this is the part of the design most likely to
change before the pattern can be used as written.

There are plans to enforce via the compiler that: each modifier instance can only be added to one stack, and 
each stack instance can be associated with one variable.  This will enable future features
where modifier stacks maintain state specific to their associated live variable.

### Common Errors

#### Live Without Dependencies

Defining a live variable with no dependencies that can change is unnecessary and misleading.
Similarly, a live variable that only depends on immutable values will never update:

<!--versetest-->
<!-- 24 -->
```verse
var live X:int = 10    # X is 10 and will never change
X = 10

Limit:int = 10
var live Y:int = Limit+1    # Y is 11 and will never change
Y = 11
```

In both cases, the variable does not update automatically, so the program
behaves identically without the `live` keyword. The `live` annotation
falsely suggests reactive behavior where none exists.

Since `Limit` is immutable, `Y` has no mutable dependencies and will
remain at 11 forever. The `live` declaration is pointless.

#### Function-as-Type Confusion

A subtle error occurs when trying to make a variable live through a
function type:

<!--versetest
assert_semantic_error(3512, 3512, 3547):
    Confused()<transacts>:void =
        var Mult:int = 10
        Multiply(Value:int):type{_(:int):int} =
            Fun(Arg:int):int = Value * Arg
            Fun
        var X:Multiply(Mult) = 10
        set Mult = 20
<#
-->
<!-- 25 -->
```verse
var Mult:int = 10

Multiply(Value:int):type{_(:int):int} =
    Fun(Arg:int):int = Value * Arg
    Fun

var X:Multiply(Mult) = 10    # X = 100

set Mult = 20                 # X is still 100 (not live!)
```
<!-- #> -->

This code is mistaken. The programmer likely thought that
`Multiply(Mult)` would make `X` live because the expression has a
`<reads>` effect (it reads `Mult`) and returns a function type
`int->int`.

The error is this: for a variable to be live through its type, the
*returned function itself* must have the `<reads>` effect, not the
expression that produces the function.

To see why, consider this equivalent transformation:

<!--versetest
assert_semantic_error(3512, 3547):
    NotLive()<transacts>:void =
        var Mult:int = 10
        Multiply(Value:int):type{_(:int):int} =
            Fun(Arg:int):int = Value * Arg
            Fun
        MFun := Multiply(Mult)
        var X:MFun = 10
<#
-->
<!-- 26 -->
```verse
MFun := Multiply(Mult)
var X:MFun = 10
```
<!-- #> -->

Now it is clear that `X` is not live—`MFun` is just a function value
with type `int->int`, and that function does not have a `<reads>`
effect.

The correct approach is the one shown in [Functions as
Types](#functions-as-types), where the function used as a type
directly has the `<reads>` effect: there `Multiply` itself has
`<reads>`, so using it as a type makes `X` live.

If the same function has to be reused with different variables as
dependent, one can package it in an object as shown earlier.

## Evolution 

When publishing a new version of a system, it is allowed to remove
`live` from a variable definition. This forward compatibility
guarantee means that reactive behavior is an implementation detail
that can be optimized away without breaking client code.

Converting a regular variable to a live variable in a new version is
generally safe if the computed value matches what the previous version
maintained manually. However, if external code depends on being able
to set arbitrary values, this could break expectations.

The ability to cancel reactive constructs provides an important
upgrade path: code that creates `when` or `upon` observers can later
be modified to cancel them under different conditions without breaking
existing behavior.
