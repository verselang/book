# Primitive Data Types

Verse's primitive types are the numeric types `int`, `float`, and
`rational`; `logic` for boolean values; `char`, `char32`, and `string`
for text; and two types with special roles in the hierarchy: `any`, the
supertype of all types, and `void`, which discards whatever it is
given.

## Intrinsics

Some of what looks like ordinary Verse code is not written in Verse at
all. *Intrinsic functions* are operations the compiler synthesises: the
operators, container indexing, and functions such as `Abs`, `Floor`,
and `Ceil`. They cannot be written in Verse because they need access to
runtime internals, and because the compiler recognises each one by name
it can also optimize the call. The [Runtime API
Reference](api/verse_runtime_api.html) catalogues them, alongside the
parts of the runtime that the engine implements in C++.

Most intrinsic functions *cannot be referenced as first-class
values*. This means you can call them directly, but you cannot store
them in variables or pass them as function arguments:

<!--versetest
assert_semantic_error(3502):
    F := Abs
-->
<!-- 01 -->
```verse
Result := Abs(-42)  # Returns 42

# Invalid: Cannot reference without calling
# F := Abs  # ERROR
# Invalid: Cannot pass as parameter
# ApplyFunction(Abs, -42)  # ERROR
```

This restriction exists because intrinsics often require special
calling conventions or optimizations that do not fit the standard
function model. If you need to pass intrinsic functionality around,
wrap it in a regular function or nested function.

## Integers

The `int` type represents integer, non-fractional values. An `int` can
contain a positive number, a negative number, or zero. At runtime,
integers are arbitrary precision and can grow beyond any fixed size.
However, integer *literals* must fit within a 64-bit signed range
(`-9,223,372,036,854,775,808` to `9,223,372,036,854,775,807`), and
integers exceeding 64-bit have limited support (e.g., cannot be used
in string interpolation or persisted). The limit on interpolation is
enforced when the program runs, not when it is compiled: converting such
a value to a string is a runtime error, as [Overflow and VM
Differences](#overflow-and-vm-differences) describes.

You can include `int` values within your code as literals.

<!--versetest-->
<!-- 02 -->
```verse
A :int= -42                    # civilian size
#B := 42424242424242424242424242424242424242424242424242 # scary numbers...
                               # ...can be computed but not written as literals

AnswerToTheQuestion :int= 42   # A variable that never changes
CoinsPerQuiver :int= 100       # A quiver costs this many coins
ArrowsPerQuiver :int= 15       # A quiver contains this many arrows

# Mutable variables (see Mutability chapter for details on var and set)
var Coins :int= 225           # The player currently has 225 coins
var Arrows :int= 3            # The player currently has 3 arrows
var TotalPurchases :int= 0    # Track total purchases
```

You can use the four basic math operations with integers: `+` for
addition, `-` for subtraction, `*` for multiplication, and `/` for
division.

<!--versetest
MyInt:int=10
MyHugeInt:int=1010100101
-->
<!-- 03 -->
```verse
var C :int= (-MyInt + MyHugeInt - 2) * 3   # arithmetic
set C += 1                                 # like saying, set C = C + 1
set C *= 2                                 # like saying, set C = C * 2
```

For integers, the operator `/` is failable, and the result is a
`rational` type if it succeeds.

### Overflow and VM Differences

`int` behaves differently on the two VMs at the edges of the 64-bit range:

- **VerseVM** uses arbitrary precision. Arithmetic that would exceed 64 bits
  simply produces the larger value.
- **BPVM** uses 64-bit integers and raises a runtime error
  (`MathIntrinsicCallFailure`) on overflow — including via `+=`, `*=`, unary
  negation of the minimum value, and the bitwise intrinsics.

Code that must behave identically on both VMs should stay inside the signed
64-bit range.

Arbitrary precision does not mean that nothing can go wrong on VerseVM.
Three groups of operations stop at the 64-bit boundary there too, and
each raises a runtime error. A runtime error is not a failure: it cannot
be caught by `if`, `or`, `not` or any other failure context, so these are
conditions to rule out beforehand rather than to handle afterwards.

`Quotient` and `Mod` raise a runtime error when the minimum 64-bit
integer is divided by `-1`, the one integer division whose result does
not fit in 64 bits. Ordinary division with `/` is not affected, because
it produces an exact `rational`. `Ceil`, `Floor`, `Round` and `Int` raise
one when given a finite `float` outside the 64-bit range, which
[Mathematical Functions](#mathematical-functions) covers. And `ToString`,
together with string interpolation, raises one for an integer outside the
64-bit range. To see such a value, hand it to `ToDiagnostic` instead,
which prints an integer of any size in full.

<!--versetest
assert_runtime_error("IntegerOverflow"):
    MinInt:int = -9223372036854775808
    if (Quotient[MinInt, -1]) {}
assert_runtime_error("IntegerOverflow"):
    MinInt:int = -9223372036854775808
    if (Mod[MinInt, -1]) {}
assert_runtime_error("GeneratedNativeInternal"):
    Big:int = 9223372036854775807 * 1000
    ToString(Big) = ""
assert_runtime_error("GeneratedNativeInternal"):
    Big:int = 9223372036854775807 * 1000
    "{Big}" = ""
-->
<!-- 67 -->
```verse
MinInt:int = -9223372036854775808
# Quotient[MinInt, -1]       # runtime error, not failure
# Mod[MinInt, -1]            # runtime error, not failure
(MinInt / -1) = 9223372036854775807 + 1   # exact as a rational

Big:int = 9223372036854775807 * 1000      # grows beyond 64 bits
# ToString(Big)              # runtime error
# "{Big}"                    # runtime error
Diagnosis := ToDiagnostic(Big)            # prints 9223372036854775807000
```
<!--versetest
Diagnosis.String = "9223372036854775807000"
-->

## Rationals

The `rational` type represents exact fractions as ratios of
integers. Unlike `int` or `float`, you cannot write a `rational`
literal directly—integer division using the `/` operator creates
rationals.

<!--versetest-->
<!-- 04 -->
```verse
X := 7 / 3    # X has type rational, representing exactly 7÷3
```

Rationals provide *exact arithmetic* without the precision loss of
floating-point numbers, making them ideal for game logic requiring
precise fractional calculations (resource distribution, turn-based
systems, probability calculations).

Integer division with `/` produces a rational value. Division by zero fails:

<!--versetest-->
<!-- 05 -->
```verse
Half := 5 / 2           # rational: exactly 5/2
Third := 10 / 3         # rational: exactly 10/3
Quarter := 1 / 4        # rational: exactly 1/4

if (not (1 / 0)):
    # Division by zero fails
```

Rationals are automatically reduced to lowest terms for equality comparisons:

<!--versetest-->
<!-- 06 -->
```verse
# All these are equal - reduced to 5/2
(5 / 2) = (10 / 4)      # true
(5 / 2) = (15 / 6)      # true
(10 / 4) = (15 / 6)     # true
```

This normalization ensures that mathematically equivalent rationals
compare as equal regardless of how they were constructed.

Negative signs are normalized to the numerator:

<!--versetest-->
<!-- 07 -->
```verse
(1 / -3) = (-1 / 3)     # true: negative moves to numerator
(-1 / -3) = (1 / 3)     # true: double negative becomes positive
```

This canonical form simplifies equality checking and ensures
consistent behavior.

An important property: *`int` is a subtype of `rational`*. This means
any integer can be used where a rational is expected:

<!--versetest-->
<!-- 08 -->
```verse
ProcessRational(X:rational):rational = X

# Can pass integers directly
ProcessRational(5) = 5/1     # 5 is implicitly 5/1 (rational)
ProcessRational(0) = 0/1     # 0 is implicitly 0/1 (rational)
```

However, you *cannot* return a rational where an int is expected—that
would be a narrowing conversion:

<!--versetest
assert_semantic_error(3510):
    BadFunction(X:rational):int = X
<#
-->
<!-- 09 -->
```verse
BadFunction(X:rational):int = X  # Error
```
<!-- #> -->

Whole number rationals equal their integer equivalents:

<!--versetest-->
<!-- 10 -->
```verse
(2 / 1) = 2             # true
2 = (2 / 1)             # true
(4 / 2) = 2             # true: 4/2 reduces to 2/1, equals 2
(9 / 3) = 3             # true: 9/3 reduces to 3/1, equals 3
```

This enables seamless mixing of integer and rational values in calculations.

Two functions convert rationals to integers: `Floor` rounds toward
negative infinity, and `Ceil` toward positive infinity.

<!--versetest-->
<!-- 11 -->
```verse
# Positive rationals
Floor(5 / 2)= 2         # 2.5 → 2 (down)
Ceil(5 / 2) = 3         # 2.5 → 3 (up)

# Negative rationals - note direction!
Floor((-5) / 2) = -3    # -2.5 → -3 (toward negative infinity)
Ceil((-5) / 2) = -2     # -2.5 → -2 (toward positive infinity)

# With negative denominator
Floor(5 / -2) = -3      # Same as (-5)/2
Ceil(5 / -2) = -2       # Same as (-5)/2

# Both negative
Floor((-5) / -2) = 2    # 2.5 → 2
Ceil((-5) / -2) = 3     # 2.5 → 3
```

Rounding toward negative infinity is *not* truncation: the two agree
on positive values and part company on negative ones. On a rational
argument neither function can fail; the `float` overloads are
`<decides>`.

When you apply `Floor` or `Ceil` to an integer-valued rational (one
that reduces to a whole number), it returns that integer:

<!--versetest-->
<!-- 12 -->
```verse
# Integer-valued rationals
PositiveRational:rational = 5
NegativeRational:rational = -5

Floor(PositiveRational) = 5   # Returns the integer 5
Ceil(PositiveRational) = 5    # Returns the integer 5
Floor(NegativeRational) = -5  # Returns the integer -5
Ceil(NegativeRational) = -5   # Returns the integer -5

# Also works for rationals that reduce to integers
Floor(10 / 2) = 5             # 10/2 = 5/1, returns 5
Ceil(10 / 2) = 5              # 10/2 = 5/1, returns 5
```

Rationals can be used as parameter and return types:

<!--versetest-->
<!-- 13 -->
```verse
# Function returning rational
Half(X:int)<computes><decides>:rational = X / 2

# Use the result
if (Result := Half[7]):
    Floor(Result) = 3   # 7/2 = 3.5, Floor gives 3
    Ceil(Result) = 4    # 7/2 = 3.5, Ceil gives 4
```


Because `int` is a subtype of `rational`, you *cannot* overload based
solely on these types:

<!--versetest
assert_semantic_error(3532):
    ProcessValue(X:int):void = {}
    ProcessValue(X:rational):void = {}
<#
-->
<!-- 14 -->
```verse
ProcessValue(X:int):void = {}
ProcessValue(X:rational):void = {}  # Error!
```
<!-- #> -->

The compiler sees `int` as more specific than `rational`, so the
signatures would be ambiguous.

Rationals excel at resource distribution and fairness calculations:

<!--versetest-->
<!-- 15 -->
```verse
# Fair resource distribution
DistributeResources(TotalGold:int, NumPlayers:int)<decides>:int =
    GoldPerPlayer := TotalGold / NumPlayers
    Floor(GoldPerPlayer)  # Converts to whole gold pieces (can be 0)

# To fail when there's insufficient gold, check > 0
DistributeResourcesOrFail(TotalGold:int, NumPlayers:int)<decides>:int =
    GoldPerPlayer := TotalGold / NumPlayers
    Floor(GoldPerPlayer) > 0  # Fails if each player gets 0

# Item affordability calculation
Coins:int = 225
CoinsPerQuiver:int = 100
ArrowsPerQuiver:int = 15

if (NumberOfQuivers := Floor(Coins / CoinsPerQuiver)):
    TotalArrows:int = NumberOfQuivers * ArrowsPerQuiver
    # Player can afford 2 quivers = 30 arrows
```

## Floats

The `float` type represents all non-integer numerical values. It can
hold large values and precise fractions, such as `1.0`, `-50.5`, and
`3.14159`. A float is an IEEE 64-bit float, which means it can contain
a positive or negative number that has a decimal point in the range
`[-2^1024 + 1, … , 0, … , 2^1024 - 1]`, or has the value `NaN` (Not a
Number). The implementation differs from the IEEE standard in the
following ways:

- There is only one `NaN` value.
- `NaN` is equal to itself.
- Every number is equal to itself.
- `0` cannot be negative.

You can include float values within your code as literals:

<!--versetest-->
<!-- 16 -->
```verse
A:float = 1.0
B := 2.14
MaxHealth : float = 100.0

var C:float = A + B
C = 3.14              # succeeds
set C -= 3.14
C = 0.0               # succeeds
# C = 0              # compile error; 0 is not a `float` literal
```

You can use the four basic math operations with floats: `+` for
addition, `-` for subtraction, `*` for multiplication, and `/` for
division. There are also combined operators for doing the basic math
operations (addition, subtraction, multiplication, and division), and
updating the value of a variable:

<!--versetest-->
<!-- 17 -->
```verse
var CurrentHealth : float = 100.0
set CurrentHealth /= 2.0    # Halves the value of CurrentHealth
set CurrentHealth += 10.0   # Adds 10 to CurrentHealth
set CurrentHealth *= 1.5    # Multiplies CurrentHealth by 1.5
```

### Special Float Values

Float operations follow IEEE 754 semantics, which include special
values for infinity and Not-a-Number (NaN):

<!--versetest-->
<!-- 18 -->
```verse
# Infinity from division by zero
PosInf := 1.0 / 0.0
NegInf := -1.0 / 0.0

# NaN from invalid operations
NaNFromZeroDiv := 0.0 / 0.0
NaNFromSqrt := Sqrt(-1.0)
NaNFromInfDiv := PosInf / PosInf

# NaN propagates through operations
Result := NaNFromZeroDiv + 100.0  # Result is NaN
Product := NaNFromSqrt * 2.0      # Product is NaN
```

Division by zero produces `Inf` or `-Inf` rather than failing. Invalid
operations like `0.0 / 0.0`, `Sqrt(-1.0)`, or `Inf - Inf` produce NaN
values. Arithmetic operations with NaN propagate the NaN to the
result. Unlike standard IEEE 754, Verse's NaN equals itself when
compared.

Because `0` cannot be negative, the sign of an infinity comes from the
numerator alone. `-0.0` is the very same value as `0.0`, so `1.0 / -0.0`
is `Inf`, where IEEE 754 would answer `-Inf`. No operation can tell the
two spellings of zero apart, which is what "every number is equal to
itself" requires: if `-0.0 = 0.0` succeeds, the two had better behave
identically everywhere.

<!--versetest-->
<!-- 68 -->
```verse
-0.0 = 0.0
-1.0 / 0.0 = -Inf                 # a negative numerator gives -Inf
1.0 / -0.0 = Inf                  # a "negative" zero does not
1.0 / Max(-0.0, 0.0) = Inf        # Max cannot pick out a negative zero
ToString(-0.0) = ToString(0.0)    # and it prints as plain zero
```

To convert an `int` to a `float`, multiply it by `1.0`: `MyFloat:=MyInt*1.0`.

### Bit Representation

The encoding of a float is available as an integer. `X.ToBits()` returns
the 64 bits of the IEEE 754 representation of `X` as a non-negative
`int`, and `Bits.BitsToFloat[]` goes the other way. `BitsToFloat` is
failable: it fails for a negative integer and for one that needs more
than 64 bits.

!!! note "Available from Fortnite 44.00"
    Before 44.00 the names `ToBits` and `BitsToFloat` are not defined,
    and using one of them is reported as an unknown identifier.

The two functions respect Verse's notion of float equality rather than
exposing the raw IEEE 754 encoding. Floats that compare equal have equal
bits, so the departures from the standard listed at the start of this
section show up here as well: both zeroes encode as `0`, and every NaN,
however it was produced, encodes as the single bit pattern
`0x7FF8000000000000`.

<!--versetest
assert_valid:
    vpackage(FloatBitsNew, /FloatBitsNew, ?Scope:=InternalUser, ?UploadedAtFNVersion:=4400):
        vmodule(FloatBitsNewModule):
            snippet:
                A():int = (1.0).ToBits()
                B()<decides>:float = 1.BitsToFloat[]
assert_semantic_error(3506, 3506):
    vpackage(FloatBitsOld, /FloatBitsOld, ?Scope:=InternalUser, ?UploadedAtFNVersion:=4399):
        vmodule(FloatBitsOldModule):
            snippet:
                A():int = (1.0).ToBits()
                B()<decides>:float = 1.BitsToFloat[]
-->
<!-- 69 -->
```verse
(1.0).ToBits() = 0x3FF0000000000000
(0x3FF0000000000000).BitsToFloat[] = 1.0
(2.5).ToBits().BitsToFloat[] = 2.5       # a round trip

(-0.0).ToBits() = 0                      # there is no negative zero
NaN.ToBits() = 0x7FF8000000000000
(0.0 / 0.0).ToBits() = NaN.ToBits()      # there is only one NaN

not (-1).BitsToFloat[]                   # fails: negative
not BitShiftLeft[1, 64].BitsToFloat[]    # fails: needs more than 64 bits
```

A negative float has its sign bit set, which is bit 63, so its encoding
is `2^63` or more. That is larger than the largest 64-bit signed integer,
and the result therefore falls under the caveats of [Overflow and VM
Differences](#overflow-and-vm-differences):

<!--versetest-->
<!-- 70 -->
```verse
(-1.0).ToBits() = BitShiftLeft[1, 63] + 0x3FF0000000000000
(-1.0).ToBits() > 9223372036854775807
```

## Mathematical Functions

The mathematical functions are intrinsics. The [Runtime API
Reference](api/verse_runtime_api.html) lists every one of them with its
signature, its effects, and how it behaves at the edges of its domain; this
section pins down the behaviour that most often catches people out.

`Abs`, `Min` and `Max` are defined for both `int` and `float`. On floats they
follow Verse's rule that `NaN` is a value like any other rather than something
that poisons a comparison, so it propagates out of `Min` and `Max` instead of
being ignored:

<!--versetest-->
<!-- 19 -->
```verse
Abs(5) = 5
Abs(-5) = 5
Abs(3.14) = 3.14

# NaN propagates through comparison
Max(NaN, 5.0) = NaN
Min(NaN, 5.0) = NaN

# Infinity is ordered as you would expect
Max(Inf, 100.0) = Inf
Min(-Inf, 100.0) = -Inf
```

`Sgn` and `Clamp` belong to the same family and are likewise defined for
both `int` and `float`. `Sgn` reduces a number to its sign: `1`, `0` or
`-1` for an `int`, and `1.0`, `0.0` or `-1.0` for a `float`.
`Clamp(Val, A, B)` constrains `Val` to the range between `A` and `B`, and
does not mind which of the two bounds is given first. On floats both
follow the same rule about `NaN`, which comes out when it goes in:

<!--versetest-->
<!-- 71 -->
```verse
Sgn(-10) = -1
Sgn(0) = 0
Sgn(2.5) = 1.0
Sgn(-0.0) = 0.0              # zero has no sign
Sgn(NaN) = NaN

Clamp(5, -2, 2) = 2          # above the range
Clamp(-5, -2, 2) = -2        # below it
Clamp(0.5, 0.0, 1.0) = 0.5   # inside it
Clamp(5, 2, -2) = 2          # the bounds may come in either order
Clamp(NaN, -1.0, 1.0) = NaN
```

`Ceil`, `Floor`, `Round` and `Int` convert a `float` to an `int`, and all four
can fail: a non-finite argument has no integer to round to, which is why they
are written with square brackets. `Round` breaks ties to even rather than away
from zero, so a long run of rounded values does not drift upwards:

<!--versetest-->
<!-- 20 -->
```verse
Round[1.5] = 2     # tie, rounds to even 2
Round[2.5] = 2     # tie, rounds to even 2
Round[-1.5] = -2   # tie, rounds to even -2
Round[0.5] = 0     # tie, rounds to even 0

Round[1.4] = 1     # no tie, rounds down
Round[1.6] = 2     # no tie, rounds up
```

Failure is reserved for the non-finite arguments. A float that is finite
but too large to fit in a signed 64-bit integer is a different matter:
converting it is a runtime error, `IntegerBoundsExceeded`, and not a
failure. No failure context catches it, so `if (N := Floor[Huge])` does
not quietly take its `else` branch. This is so even on VerseVM, whose
integers could otherwise hold the result. When the argument is not known
to be small, check its magnitude before converting it:

<!--versetest
assert_runtime_error("IntegerBoundsExceeded") { Ceil[1.0e300] }
assert_runtime_error("IntegerBoundsExceeded") { Floor[1.0e19] }
assert_runtime_error("IntegerBoundsExceeded") { Round[-1.0e19] }
assert_runtime_error("IntegerBoundsExceeded") { Int[1.0e300] }
assert_runtime_error("IntegerBoundsExceeded") { if (Floor[1.0e19]) {} }
-->
<!-- 72 -->
```verse
Floor[9.0e18] = 9000000000000000000   # just inside the 64-bit range
not Floor[Inf]                        # non-finite: an ordinary failure
not Int[NaN]
# Floor[1.0e19]                       # finite but out of range: runtime error

# Turn the out-of-range case into a failure by testing the magnitude first
SafeFloor(X:float)<transacts><decides>:int =
    Abs(X) < 9.0e18
    Floor[X]

SafeFloor[2.5] = 2
not SafeFloor[1.0e19]
not SafeFloor[NaN]
```

The rest of the floating-point functions never fail. Where a mathematician
would say the answer does not exist, they return `NaN` or an infinity and let
it flow onwards:

<!--versetest-->
<!-- 21 -->
```verse
Sqrt(4.0) = 2.0
Sqrt(-1.0) = NaN   # negative inputs have no real root
Sqrt(Inf) = Inf

Pow(2.0, 3.0) = 8.0     # Pow(Base, Exponent)
Pow(4.0, 0.5) = 2.0     # square root
Pow(2.0, -1.0) = 0.5    # reciprocal
Pow(0.0, 0.0) = 1.0     # by convention
Pow(NaN, 0.0) = 1.0     # a zero exponent always gives 1
Pow(1.0, NaN) = 1.0     # 1 to any power is 1

Exp(0.0) = 1.0
Exp(-Inf) = 0.0
Ln(1.0) = 0.0
Ln(Exp(1.0)) = 1.0      # ln(e) = 1
Ln(0.0) = -Inf
Ln(-1.0) = NaN

Log(10.0, 100.0) = 2.0  # log₁₀(100); the base comes first
Log(2.0, 8.0) = 3.0     # log₂(8)
```

The trigonometric functions work in radians, and `PiFloat` is the nearest
`float` to π rather than π itself. That distinction is visible: angles which
mathematically give exactly zero only come close.

<!--versetest-->
<!-- 22 -->
```verse
Sin(0.0) = 0.0
Sin(PiFloat / 2.0) = 1.0
Cos(0.0) = 1.0
Cos(PiFloat) = -1.0

Sin(NaN) = NaN
Sin(Inf) = NaN          # no meaningful angle

# PiFloat is not π, so these are near zero rather than zero
Sin(PiFloat) > 0.0 and Sin(PiFloat) < 0.000001
Cos(PiFloat / 2.0) > 0.0 and Cos(PiFloat / 2.0) < 0.000001

# The inverses answer an angle: ArcSin and ArcTan in [-π/2, π/2],
# ArcCos in [0, π]
ArcSin(1.0) = PiFloat / 2.0
ArcCos(-1.0) = PiFloat
ArcTan(1.0) = PiFloat / 4.0
```

Beware that `ArcSin` and `ArcCos` do not fail outside `[-1, 1]`, and do not
return `NaN` either: they clamp, so `ArcSin(2.0)` quietly answers π/2. The
engine leaves that behaviour unspecified, so range-check the argument yourself
when a bad input needs to be visible.

`IsFinite` is the guard for all of this. It fails for `Inf`, `-Inf` and `NaN`,
and otherwise succeeds with the value itself, which lets it sit in the middle
of a calculation:

<!--versetest

assert:
    (5.0).IsFinite[]
    (-100.0).IsFinite[]
    not (Inf).IsFinite[]
    not (-Inf).IsFinite[]
    not (NaN).IsFinite[]
    (15.16).IsFinite[] = 15.16
    SafeDivide[10.0, 4.0] = 2.5
    not SafeDivide[10.0, 0.0]
SafeDivide(X:float, Y:float)<computes><decides>:float =
    X.IsFinite[] and Y.IsFinite[]
    Result := X / Y
    Result.IsFinite[]
    Result
<#
-->
<!-- 23 -->
```verse
(5.0).IsFinite[]      # succeeds
(-100.0).IsFinite[]   # succeeds

(Inf).IsFinite[]  # fails
(NaN).IsFinite[]  # fails

# Succeeds with the value, so it can be used inline
(15.16).IsFinite[] = 15.16

# Validation: fails rather than yielding Inf or NaN
SafeDivide(X:float, Y:float)<computes><decides>:float =
    X.IsFinite[] and Y.IsFinite[]
    Result := X / Y
    Result.IsFinite[]
    Result
```
<!-- #> -->

Finally, the named constants:

<!--NoCompile-->
<!-- 24 -->
```verse
PiFloat # 3.14159265358979323846...
Inf     # Positive infinity
-Inf    # Negative infinity (negation of Inf)
NaN     # Not a Number
```
## Booleans

The `logic` type represents the Boolean values `true` and `false`.

<!--versetest-->
<!-- 25 -->
```verse
A:logic = true
B := false

# A = B          # fails
A?                # succeeds
# B?             # fails

true?             # succeeds
# false?         # fails
```

The `logic` type only supports query operations and comparison
operations.  Query expressions use the query operator `?` to check if
a logic value is true and fail if the logic value is `false`.  For
comparison operations, use the failable operator `=` to test if two
logic values are the same, and `<>` to test for inequality.

Many programming languages find it idiomatic to use a type like
`logic` to signal the success or failure of an operation. In Verse, we
use success and failure instead for that purpose, whenever
possible. The conditional only executes the `then` branch if the guard
succeeds:

<!--versetest
ShowTargetLockedIcon():void={}
TargetLocked:?int = option{42}
-->
<!-- 26 -->
```verse
if (TargetLocked?):
    ShowTargetLockedIcon()
```

To convert an expression that has the `<decides>` effect to `true` on
success or `false` on failure, use `logic{ exp }`:

<!--versetest
F()<decides>:void=
    GotIt := logic{5 > 3}
    GotIt?
<#
-->
<!-- 27 -->
```verse
GotIt := logic{5 > 3}    # the comparison succeeds, so GotIt is true
GotIt?                   # so this succeeds
GotIt = false            # and this fails
not GotIt?               # and this fails too
```
<!-- #> -->

## Characters and Strings

Text is represented in terms of characters and strings.  A `char` is a
single **UTF-8 code unit** (not a full Unicode code point). A string
is therefore an array of characters, written as `[]char`. For
convenience, Verse provides the type alias `string` for `[]char`:

<!--versetest-->
<!-- 28 -->
```verse
MyName :string = "Joseph"
MyAlterEgo := "José"
```

Verse uses UTF-8 as the character encoding scheme. Each UTF-8 code unit
is one byte. A Unicode code point may require between one and four
code units. Code points with lower values use fewer bytes, while
higher values require more.

For example:

- `"a"` requires one byte (`{0o61}`),
- `"á"` requires two bytes (`{0oC3}{0oA1}`),
- `"🐈"` (cat emoji) requires four bytes (`{0u1f408}`).

Thus, strings are sequences of code units, not necessarily sequences
of Unicode characters in the abstract sense.

Because strings are arrays of `char`, you can index into them with
`[]`. Indexing has the `<decides>` effect: it succeeds when the index
is valid and fails otherwise.

<!--versetest
MyName:string="J"
-->
<!-- 29 -->
```verse
TheLetterJ := MyName[0]     # succeeds
TheLetterJ = 'J'            # succeeds
# MyName[100]               # fails
```

The length of a string is the number of UTF-8 code units it contains,
accessed via `.Length`. Note that this is *not the same as the number
of Unicode characters*:

<!--versetest-->
<!-- 30 -->
```verse
"José".Length = 5           # succeeds; 5 UTF-8 code units
"Jose".Length = 4           # succeeds; 4 UTF-8 code units
```

Because `string` is just `[]char`, strings declared as `var` can be mutated:

<!--versetest-->
<!-- 31 -->
```verse
var OuterSpaceFriend :string = "Glorblex"
set OuterSpaceFriend[0] = 'F'
```

Like indexing, assigning to an element of a string is failable. It fails,
leaving the string as it was, when the index is past the end or negative:

<!--versetest-->
<!-- 73 -->
```verse
var Word:string = "ab"
set Word[1] = 'z'
Word = "az"
not (set Word[5] = 'x')    # past the end
not (set Word[-1] = 'x')   # negative
Word = "az"                # unchanged
```

Strings can be concatenated using the `+` operator:

<!--versetest
MyName:string="Joe"
MyAlterEgo:string="Jak"
-->
<!-- 32 -->
```verse
MyAttemptAtFormatting := "My name is " + MyName + " but my alter ego is " + MyAlterEgo + "."
```

To put an array of strings together with something between them, use
`Join`. It takes the strings and a separator, and places the separator
between consecutive elements only, never before the first or after the
last. An empty array gives the empty string, and an empty element still
gets its separators:

<!--versetest-->
<!-- 74 -->
```verse
Join(array{"a", "b", "c"}, ", ") = "a, b, c"
Join(array{"solo"}, ", ") = "solo"       # one element, no separator
Join(array{}, ", ") = ""
Join(array{"x", "", "y"}, "+") = "x++y"  # the empty element is still joined
```

Verse also supports string interpolation for more readable formatting:

<!--versetest
MyName:string="3"
MyAlterEgo:string="asdsa"
-->
<!-- 33 -->
```verse
Formatting := "My name is {MyName} but my alter ego is {MyAlterEgo}."
```

Interpolation works for any value that has a `ToString()` function in scope.

Write literal characters with single quotes. The type depends on
whether the character falls within the ASCII range (`U+0000`–`U+007F`)
or not:

- `'e'` has type `char`,
- `'é'` has type `char32`.

<!--versetest-->
<!-- 34 -->
```verse
A :char = 'e'                       # ok
B :char32 = 'é'                     # ok
# C :char = 'é'                     # error: type of 'é' is char32
# D :char32 = 'e'                   # error: type of 'e' is char
```

Character literals can also be written using numeric escape sequences:

<!--versetest-->
<!-- 35 -->
```verse
E :char = 0o65                      # ok; same as 'e'
F :char32 = 0u00E9                  # ok; same as 'é'
```

- `char` represents a single UTF-8 code unit (one byte, `0oXX`).
- `char32` represents a full Unicode code point (`0uXXXXX`).

Hex notation:

- `0oXX` for `char`: two hex digits (0o00 to 0off)
- `0uXXXXX` for `char32`: up to six hex digits (0u00000 to 0u10ffff)

Unlike some languages, Verse does not allow implicit conversion between characters and integers.

The conversions exist, but they are explicit, and they are written as
methods on the value being converted. Going from a character to a number
always succeeds. `ToCodeUnit()` gives the value of a `char`, from 0 to
255, and `ToCodePoint()` gives the Unicode code point of a `char32`.

Going from a number to a character can fail, so those methods are called
with square brackets. `ToChar[]` fails for an integer outside 0 to 255.
`ToChar32[]` fails for a negative integer, for one above `0x10FFFF`, and
for the surrogate range `0xD800` to `0xDFFF`, whose members are code
points but not characters.

Two more methods move between the character types themselves.
`ToAsciiChar32[]` turns a `char` into a `char32`, and succeeds only for
ASCII, that is, for values below `0x80`: a larger code unit is a fragment
of a multi-byte character and stands for no code point on its own.
`ToChars()` turns a `char32` into its UTF-8 encoding, an array of one to
four `char`s, which is the same string that interpolating the `char32`
produces.

!!! note "Available from Fortnite 45.00"
    Before 45.00 none of `ToCodeUnit`, `ToCodePoint`, `ToChar`,
    `ToChar32`, `ToAsciiChar32` and `ToChars` is defined, and using one
    of them is reported as an unknown identifier.

<!--versetest
assert_valid:
    vpackage(CharConvNew, /CharConvNew, ?Scope:=InternalUser, ?UploadedAtFNVersion:=4500):
        vmodule(CharConvNewModule):
            snippet:
                A:int = 'A'.ToCodeUnit()
                B:int = 0u0041.ToCodePoint()
                C:[]char = 0u00E9.ToChars()
                D()<decides>:char32 = 'A'.ToAsciiChar32[]
                E()<decides>:char = 65.ToChar[]
                F()<decides>:char32 = 65.ToChar32[]
assert_semantic_error(3506, 3506, 3506, 3506, 3506, 3506):
    vpackage(CharConvOld, /CharConvOld, ?Scope:=InternalUser, ?UploadedAtFNVersion:=4499):
        vmodule(CharConvOldModule):
            snippet:
                A:int = 'A'.ToCodeUnit()
                B:int = 0u0041.ToCodePoint()
                C:[]char = 0u00E9.ToChars()
                D()<decides>:char32 = 'A'.ToAsciiChar32[]
                E()<decides>:char = 65.ToChar[]
                F()<decides>:char32 = 65.ToChar32[]
-->
<!-- 75 -->
```verse
# Character to number: always succeeds
'a'.ToCodeUnit() = 97
'😀'.ToCodePoint() = 0x1F600

# Number to character: fails outside the valid range
65.ToChar[] = 'A'
not 256.ToChar[]                  # a char is one byte
(0xE9).ToChar32[] = 'é'
not (0xD800).ToChar32[]           # a surrogate is not a character
not (0x110000).ToChar32[]         # beyond the last code point

# Between the two character types
'A'.ToAsciiChar32[] = 0u41
not 0oC3.ToAsciiChar32[]          # a lone byte of a multi-byte character
'é'.ToChars() = "é"
'é'.ToChars().Length = 2          # two UTF-8 code units
'é'.ToChars() = "{'é'}"           # the same as interpolating it
```

**Character escape sequences** work in both character and string literals:

| Escape | Meaning | Codepoint |
|--------|---------|-----------|
| `\t` | Tab | U+0009 |
| `\n` | Newline | U+000A |
| `\r` | Carriage return | U+000D |
| `\"` | Double quote | U+0022 |
| `\'` | Single quote | U+0027 |
| `\\` | Backslash | U+005C |
| `\{` | Left brace | U+007B |
| `\}` | Right brace | U+007D |
| `\<` | Less than | U+003C |
| `\>` | Greater than | U+003E |
| `\&` | Ampersand | U+0026 |
| `\#` | Hash/pound | U+0023 |
| `\~` | Tilde | U+007E |

Examples:

<!--versetest-->
<!-- 36 -->
```verse
Tab := '\t'
Newline := '\n'
Quote := '\"'
Brace := '\{'
```

Strings can be compared using the failable operators `=` (equality)
and `<>` (inequality). Comparison is done by code point, and is case
sensitive.  Equality depends on exact code unit sequences, not visual
appearance. Unicode allows multiple encodings for the same abstract
character. For example, `"é"` may appear as the single code point
`{0u00E9}`, or as the two-code-point sequence `"e"` (`{0u0065}`) plus
a combining accent (`{0u0301}`). These two strings look the same, but
they are not equal in Verse.

Checking whether a player has selected the correct item:

<!--versetest-->
<!-- 37 -->
```verse
ExpectedItemInternalName :string = "RedPotion"
SelectedItemInternalName :string = "BluePotion"

if (SelectedItemInternalName = ExpectedItemInternalName):
    true
else:
    false
```

Padding a timer with leading zeros:

<!--versetest-->
<!-- 38 -->
```verse
SecondsLeft :int = 30
SecondsString :string = ToString(SecondsLeft)    # convert int to string

var Combined :string = "Time Remaining: "
if (SecondsString.Length > 2):
    set Combined += "99"               # clamp to maximum
else if (SecondsString.Length < 2):
    set Combined += "0{SecondsString}" # pad with zero
else:
    set Combined += SecondsString
```

String interpolation supports complex expressions, not just simple variables:

<!--versetest
Format(D:float, ?Decimals:int):string=""
-->
<!-- 39 -->
```verse
# Expression interpolation
Age := 30
Message := "Next year: {Age + 1}"

# Function calls with named arguments
Distance := 5.5
Formatted := "Distance: {Format(Distance, ?Decimals:=2)}"
```

Strings can span multiple lines using interpolation braces for continuation:

<!--versetest-->
<!-- 40 -->
```verse
LongMessage := "This is a multi-line {
}string that continues across {
}multiple lines."

# Attention to whitespace:
AnotherMessage := "This is another {
}  multi-line message with     {
    # This comment is ignored
}    many spaces."
```

Empty interpolants `{}` are ignored, which is useful for line
continuation without adding content.

Since `string` is `[]char`, strings and character arrays can be compared:

<!--versetest-->
<!-- 41 -->
```verse
"abc" = array{'a', 'b', 'c'}    # Succeeds
"" = array{}                     # Succeeds - empty string equals empty array
```

Block comments within strings are removed during parsing:

<!--versetest-->
<!-- 42 -->
```verse
Text := "abc<#this comment is removed#>def"    # Same as "abcdef"
```

### ToString()

The `ToString()` function converts values to their string
representations. It is overloaded, with a version for `int`, for
`float`, for `char`, and one for `string` that hands back what it was
given.

String interpolation implicitly calls `ToString()` on embedded values:

<!--versetest-->
<!-- 43 -->
```verse
Age := 25
Score := 98.5

# These are equivalent:
Message1 := "Age: " + ToString(Age) + ", Score: " + ToString(Score)
Message2 := "Age: {Age}, Score: {Score}"
# Both produce: "Age: 25, Score: 98.5"
```

This makes `ToString()` essential for formatting output, even when you
do not call it directly.

`ToString()` only works on primitive types. User-defined classes and
structs do not have automatic string conversion.

They can be given one, though. Interpolation calls whichever `ToString`
overload is in scope for the type of the embedded value, so defining a
`ToString` for a type of your own is all it takes to make its values
usable inside a string:

<!--versetest-->
<!-- 76 -->
```verse
coin_purse := class:
    Coins:int = 7

ToString(Purse:coin_purse):string = "{Purse.Coins} coins"

"You have {coin_purse{}}." = "You have 7 coins."
```

### ToDiagnostic()

The `ToDiagnostic()` function takes a value of any type and produces a
`diagnostic`, useful for debugging and logging. Where `ToString()` is
overloaded per type and refuses anything it has no overload for,
`ToDiagnostic()` accepts everything and may report more detail:

<!--versetest
SomeValue:int=1
-->
<!-- 44 -->
```verse
Diagnosis := ToDiagnostic(SomeValue)
```

`ToDiagnostic()` is primarily used for debugging output rather than
user-facing strings. The exact format it produces may vary between VM
implementations and is not guaranteed to be stable across versions.

A `diagnostic` is deliberately opaque. Verse code cannot read its text
back or compare it with a string; it can only pass the diagnostic on to
something that writes it out, such as the `Print` overload that accepts
a `diagnostic`. That is what makes `ToDiagnostic()` safe to use on values
`ToString()` cannot handle. An integer beyond the 64-bit range, which
`ToString()` rejects with a runtime error, is printed in full, and a
`rational`, for which `ToString()` has no overload at all, is printed in
lowest terms, as a plain whole number when its denominator is one:

<!--versetest-->
<!-- 77 -->
```verse
Huge := ToDiagnostic(9223372036854775807 * 1000)   # 9223372036854775807000
Whole := ToDiagnostic(10 / 2)                      # 5
Half := ToDiagnostic(3 / 6)                        # 1/2
Negative := ToDiagnostic(10 / -4)                  # -5/2
```
<!--versetest
Huge.String = "9223372036854775807000"
Whole.String = "5"
Half.String = "1/2"
Negative.String = "-5/2"
-->

## Type type

The `type` type is a *metatype* - a type whose values are themselves
types. Every Verse type can be used as a value of type `type`. This
enables powerful generic programming through parametric functions,
where types are parameters that can be passed around and constrained.

You can create variables and parameters that hold type values:

<!--versetest-->
<!-- 45 -->
```verse
# A name can hold a type value
IntType:type = int

# A function can take one as a parameter and use it in its own signature
CreateDefault(t:type):?t = false

X:?int = CreateDefault(int)
Y:?string = CreateDefault(string)
not X? and not Y?
```

Any type at all can be named this way, using `:=` rather than `:type =`
so that the name becomes usable in the positions where a type is expected:

<!--versetest-->
<!-- 46 -->
```verse
# User-defined types
my_class := class {}
my_struct := struct {Value:int}

# Collections
ArrayType := []int
MapType := [string]int
TupleType := tuple(int, string)
OptionType := ?int

# Functions
FuncType := int->string

# Metatypes
SubtypeValue := subtype(my_class)
TypeLiteralValue := type{_(:int):string}

# The names then stand in for the types they were given
Pair:TupleType = (7, "seven")
Pair(0) = 7
Which:SubtypeValue = my_class
```

This universality makes `type` the foundation for Verse's generic
programming - any type can be abstracted over.

### Type Parameters

The most common use of `type` is in **where clauses** to create
parametric (generic) functions:

<!--versetest-->
<!-- 47 -->
```verse
# Identity function - works with any type
Identity(X:t where t:type):t = X

# Usage - type parameter inferred
Identity(42)        # t = int
Identity("hello")   # t = string
Identity(true)      # t = logic
```

The `where t:type` constraint means "`t` can be any Verse type." The
type system infers `t` from the argument and ensures type safety
throughout the function.

While `where t:type` accepts any type, you can use more specific
constraints like `subtype` to limit which types are valid:

<!-- 48 -->
```verse
# Only accepts types that are subtypes of comparable
Sort(Items:[]t where t:subtype(comparable)):[]t =
    Items  # A real implementation can compare elements, because t is comparable
```

For comprehensive documentation on parametric functions, see the
Functions chapter.

### Type as First-Class Values

Unlike many languages where types only exist at compile time, Verse
treats types as *first-class values* that can be computed, stored, and
manipulated:

<!--versetest-->
<!-- 49 -->
```verse
# Function that returns a type value
GetTypeForSize(Size:int):type =
    if (Size <= 8):
        int
    else:
        string

# Store type in data structure
TypeRegistry:[string]type = map{
    "Integer" => int,
    "Text" => string,
    "Flag" => logic
}
```

Types can be passed between functions:

<!-- 50 -->
```verse
# Helper function that takes a type parameter
CreateArray(ElementType:type, Size:int):[]ElementType =
    array{}

# Function that uses the helper
MakeIntArray():[]int =
    CreateArray(int, 10)
```

### Returning Options of Type Parameters

A common pattern is to have functions return `?t` where `t` is a type
parameter, allowing the function to work with any type while
potentially failing:

<!--versetest
MaybeValue(Value:t, Condition:logic where t:type):?t =
    if (Condition?) then option{Value} else false

assert:
    X:?int = MaybeValue(5, false)
    Y:?float = MaybeValue(3.14, true)
<#
-->
<!-- 51 -->
```verse
# return type `t` must be the same type as the `Value` param type
MaybeValue(Value:t, Condition:logic where t:type):?t =
    if (Condition?) then option{Value} else false

# Usage
X:?int = MaybeValue(5, false)  # Returns false as ?int
Y:?float = MaybeValue(3.14, true)  # Returns option{3.14} as ?float
```
<!-- #> -->


<!--versetest
MaybeValueExplicit(T:type, Value:t, Condition:logic where t:subtype(T)):?T =
    if (Condition?):
        option{Value}
    else:
        false

assert:
    X:?int = MaybeValueExplicit(int, 5, false)
    Y:?float = MaybeValueExplicit(float, 3.14, true)
assert_semantic_error(3509):
    Maybe818(T:type, Value:t, Condition:logic where t:subtype(T)):?T =
        if (Condition?) then option{Value} else false
    G818():void =
        Z:?int = Maybe818(int, 3.14, true)
<#
-->
<!-- 52 -->
```verse
# Alternative: explicitly pass the type parameter
MaybeValueExplicit(T:type, Value:t, Condition:logic where t:subtype(T)):?T =
    if (Condition?):
        option{Value}
    else:
        false

# Usage
X:?int = MaybeValueExplicit(int, 5, false)  # Returns false as ?int
Y:?float = MaybeValueExplicit(float, 3.14, true)  # Returns option{3.14} as ?float
# Z:?int = MaybeValueExplicit(int, 3.14, true) # ERROR: float not subtype of int
```
<!-- #> -->

This pattern is particularly useful for generic containers and factory
functions that may or may not be able to produce a value.

### Type Constraints

The `type` constraint in where clauses is the most permissive - it
accepts any Verse type. For more specific requirements, Verse provides
additional constraints:

<!--versetest-->
<!-- 53 -->
```verse
# Most permissive: any type
Generic(X:t where t:type):t = X

# More specific: must be subtype of comparable
RequiresComparison(X:t where t:subtype(comparable))<decides>:void =
    X = X  # Can use = because t is comparable

# Even more specific: must be exact subtype
RequiresExactType(X:t, Y:u where t:type, u:subtype(t)):t =
    X  # Y is guaranteed to be compatible with t
```

The type system enforces these constraints at compile time, preventing
invalid type usage.

### Limitations

While `type` enables powerful abstractions, there are some limitations.

There is no way to construct a value of an arbitrary type:

<!--NoCompile-->
<!-- 54 -->
```verse
# Cannot do this - no way to construct a value of arbitrary type t
MakeValue(T:type):T = ???  # What would this return for T=int? T=string?
```

There is no runtime type introspection:

<!--NoCompile-->
<!-- 55 -->
```verse
# Cannot do this - no runtime type introspection
GetFieldNames(T:type):string = ???
```

A `where` clause cannot open a parameter list, so a type parameter has to
arrive alongside a parameter that mentions it:

<!--versetest
Identity(X:t where t:type):t = X

assert:
    Identity(42)

assert_syntax_error(3100){"MakeDefault85(where t:type):t = false"}
<#
-->
<!-- 56 -->
```verse
# Type parameter must be determinable from usage
Identity(X:t where t:type):t = X

# OK: t inferred from argument
Identity(42)

# ERROR: "Expected expression or ')', got 'where'"
# MakeDefault(where t:type):t = false
```
<!-- #> -->

## Any

The `any` type is the *supertype of all types*. Every type in the
language is a subtype of `any`. Because of this, `any` itself supports
very few operations: whatever functionality `any` provides must also
be implemented by every other type. In practice, there is very little
you can do directly with values of type `any`. Still, it is important
to understand the type, because it sometimes arises when working with
code that mixes different kinds of values, or when the type checker
has no more precise type to assign.

One way `any` appears is when combining values that do not share a
more specific supertype. For example:

<!--versetest
letters := enum:
    A
    B
    C

letter := class:
    Value : char
-->
<!-- 57 -->
```verse
Main(Arg : int) : void =
    X := if (Arg > 0) then:
        letters.A
    else:
        letter{Value := 'D'}
```

In this example, the code assigns `X` either a value of type `letters` or
of type `letter`. Since these two types are unrelated, the compiler
assigns `X` the type `any`, which is their lowest common supertype.

A more useful role for `any` is as the type of a parameter that is
required syntactically but not actually used. This pattern can arise
when implementing interfaces that require a certain method signature.

<!--versetest-->
<!-- 58 -->
```verse
FirstInt(X:int, :any) : int = X
```

Here, the second parameter is ignored. Because it can be any value of
any type, it is given the type `any`.

In more general code, the same idea can be expressed using *parametric
types*, making the function flexible while still precise:

<!--versetest-->
<!-- 59 -->
```verse
First(X:t, :any where t:type) : t = X
```

This version works for any type `t`, returning a value of type `t`
while discarding the unused argument of type `any`.

## Void

The `void` type represents the absence of a meaningful result and is
used in places where no result is returned. Technically, `void` is
a function that accepts any value and evaluates to `false`.

This design allows a function with return type `void` to have a body
that evaluates to any type, while ensuring that callers cannot use
the result. The body passes the value it produces to `void`, which
discards it and returns `false`.

A function whose purpose is to perform an effect, rather than compute
a value, has return type `void`.

<!--versetest-->
<!-- 60 -->
```verse
LogMessage(Msg:string) : void =
    Print(Msg)
```

Here, `LogMessage` performs an action (printing) but does not return a
result. The `void` return type makes that explicit.

### void, true, tuple() and false

Verse has a single "there is nothing interesting here" value. It can be written
`false` or `()`, and the types `void`, `true` and `tuple()` all describe it.
These are interchangeable:

<!--versetest
assert:
    Nothing:void    = false
    Unit:tuple()    = false
    Flag:true       = false
    Unit = ()
    Unit = false
    Nothing = false
    Flag = false
<#
-->
<!-- 61 -->
```verse
Nothing:void    = false
Unit:tuple()    = false
Flag:true       = false

# All the same value
Unit = ()
Unit = false
```
<!-- #> -->

`true` is a subtype of `logic`, so the unit value flows into logic positions:

<!--versetest
assert:
    Flag:true = false
    AsLogic:logic = Flag
<#
-->
<!-- 62 -->
```verse
Flag:true = false
AsLogic:logic = Flag
```
<!-- #> -->

The empty value also stands in for empty containers. `false` is accepted
wherever an empty array or map is expected:

<!--versetest
assert:
    Empty:[]int = false
    Empty.Length = 0
    Empty = false
<#
-->
<!-- 63 -->
```verse
Empty:[]int = false
Empty.Length = 0        # 0 - false is the empty array
Empty = false
```
<!-- #> -->

and `void`/`true` interchange through optionals, arrays and maps:

<!--versetest
assert:
    MaybeVoid:?void = option{0}
    MaybeTrue:?true = MaybeVoid
    MaybeTrue?
<#
-->
<!-- 64 -->
```verse
MaybeVoid:?void = option{0}
MaybeTrue:?true = MaybeVoid     # ?void and ?true interchange
```
<!-- #> -->

#### Write the value, not the type name

`void` names a type; the unit value is `false` (or `()`). A parameter declared
literally `:void` accepts any value, so passing the type name happens to work
there. It does not work when `void` reaches the parameter through a type
parameter, so write the value:

<!--versetest
assert_valid:
    IgA(:void):int = 42
    G909a():void =
        X := IgA(void)
assert_semantic_error(3509):
    holder909(t:type) := interface:
        Method(X:t):t = X
    holder909_void := holder909(void)
    c909 := class(holder909_void) {}
    G909b():void =
        C := c909{}
        C.Method(void)
assert_valid:
    holder909b(t:type) := interface:
        Method(X:t):t = X
    holder909b_void := holder909b(void)
    c909b := class(holder909b_void) {}
    G909c():void =
        C := c909b{}
        C.Method(false)
Ignore(:void):int = 42
assert:
    Ignore(false) = 42
<#
-->
<!-- 65 -->
```verse
Ignore(:void):int = 42

Ignore(false)    # OK - the unit value
Ignore()         # OK

# A `:void` parameter accepts anything, so even the type name is taken here
Ignore(void)     # OK, but misleading - prefer `false`

# Through a type parameter bound to void, the type name is rejected:
holder(t:type) := interface:
    Method(X:t):t = X

# C.Method(void)    # ERROR
# C.Method(false)   # OK
```
<!-- #> -->

!!! warning
    That last error reads *"expects a value of type `true`, but this
    argument is an incompatible value of type `true`"*. Both sides print as
    `true`, because the type of a type expression renders the same way. If you
    see a message that appears to say a type is incompatible with itself, check
    whether you passed a type name where a value belongs.

#### Conversion is one-way

Any value converts to `void`, and that extends through containers in ordinary
parameter positions — `[]int` satisfies `[]void`. A *type parameter* bound to
`[]void` is invariant, though, so only `[]void` (or `[]true`) fits there:

<!--versetest
assert_valid:
    Main():void =
        X:void = 1
assert_valid:
    Sink(:[]void):void = {}
    Main():void =
        Y:[]int = array{1}
        Sink(Y)
assert_semantic_error(3509):
    box(t:type) := class:
        Put(:t):void = {}
    Main():void =
        Y:[]int = array{1}
        box([]void){}.Put(Y)
<#
-->
<!-- 66 -->
```verse
X:void = 1              # OK - any value converts to void

Sink(:[]void):void = {}
Y:[]int = array{1}
Sink(Y)                 # OK - []int satisfies []void

box(t:type) := class:
    Put(:t):void = {}

# box([]void){}.Put(Y)  # ERROR - a type parameter bound to []void is
                        # invariant, so []int does not fit
```
<!-- #> -->
