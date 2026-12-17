# Operators

Operators are functions that perform actions on their operands. They provide concise syntax for common operations like arithmetic, comparison, logical operations, and assignment.

## Operator Formats

Verse operators come in three formats, distinguished by their position relative to their operands.

#### Prefix Operators

Prefix operators appear before their single operand:

- `not Expression` - Logical negation
- `-Value` - Numeric negation
- `+Value` - Numeric positive (for alignment)

#### Infix Operators

Infix operators appear between their two operands:

- `A + B` - Addition
- `A * B` - Multiplication
- `A = B` - Equality comparison
- `A and B` - Logical AND

#### Postfix Operators

Postfix operators bind to the expression on their left. While some (like `.`) appear between two elements, they are classified as postfix because they operate on the left-hand expression:

- `Value?` - Query operator for logic values
- `Object.Member` - Member access (the `.` operates on the object to its left)
- `Array[Index]` - Array indexing (the `[]` operates on the array to its left)
- `Function()` - Function call (the `()` operates on the function to its left)
- `Constructor{}` - Object construction (the `{}` operates on the type to its left)

Although `.` appears *between* `Player` and `Respawn` in `Player.Respawn()`, it is considered postfix because it binds to `Player` and selects a member from it. The right side (`Respawn`) is not a separate operand but a member selector.

#### Spellings From Other Languages

Verse spells several familiar operators differently from the C family of languages, and the parser rejects the borrowed spellings outright rather than guessing at a meaning. Equality is a single `=`, so `A == B` is a syntax error. The logical operators are the keywords `not`, `and` and `or`, so `!A`, `A && B` and `A || B` are syntax errors as well. A comment starts with `#`, which means that `A // B` is neither a comment nor an integer division. Each of these is reported as a syntax error, and the fix is always to write the Verse spelling:

<!--versetest
assert_syntax_error(3100){"A == B"}
assert_syntax_error(3100){"!A"}
assert_syntax_error(3100){"A \&\& B"}
assert_syntax_error(3100){"A || B"}
assert_syntax_error(3100){"A // B"}
assert_syntax_error(3101){"A over B"}
assert_syntax_error(3101){"A when B"}
assert_syntax_error(3101){"A while B"}
-->
<!-- 34 -->
```verse
A := 1
B := 2

A = 1               # equality, where C writes A == 1
not A = B           # negation, where C writes !(A == B)
A = 1 and B = 2     # conjunction, where C writes A == 1 && B == 2
A = 2 or B = 2      # disjunction, where C writes A == 2 || B == 2
```

The parser also recognizes the words `over`, `when` and `while` between two expressions, as in `A over B`. No construct in the language uses them in that position yet, so each is rejected as unimplemented.

## Precedence

When multiple operators appear in the same expression, Verse evaluates them according to their precedence level. Higher precedence operators evaluate first. Operators with the same precedence group according to their associativity: the arithmetic operators, `<>` and `=` group left to right, while the ordering comparisons, `and`, `or` and assignment group right to left.

The precedence levels from highest to lowest are:

| Precedence | Operators | Category | Format | Associativity | Example |
|------------|-----------|----------|--------|---------------|--|
| 14 | `.`, `[]`, `()`, `{}`, `?` (postfix) | Member access, Indexing, Call, Construction, Query | Postfix | Left | `BossDefeated?`, `Player.Respawn()`|
| 13 | `+`, `-` (unary) | Unary operations | Prefix | Right | `+Score`, `-Distance` |
| 12 | `*`, `/` | Multiplication, Division | Infix | Left | `Score * Multiplier` |
| 11 | `+`, `-` (binary) | Addition, Subtraction | Infix | Left | `X + Y`, `Health - Damage` |
| 10 | `..` | Range | Infix | None | `0..100`, `-15..50` |
| 9 | `>`, `>=` | Greater-than comparison | Infix | Right | `Score > 100`, `Level >= 5` |
| 8 | `<`, `<=` | Less-than comparison | Infix | Right | `Health <= 0.0`, `0 <= X < 10` |
| 7 | `<>` | Inequality | Infix | Left | `Player <> Target` |
| 6 | `=` (relational) | Equality | Infix | Left | `Name = "Player1"` |
| 5 | `not` | Logical negation | Prefix | Right | `not HasCooldown?`, `not X = 5` |
| 4 | `and` | Logical AND | Infix | Right | `HasPotion? and TryUsePotion[]` |
| 3 | `or` | Logical OR | Infix | Right | `IsAlive? or Respawn()` |
| 2 | `:=`, `set =`, `set +=`, `set -=`, `set *=`, `set /=` | Definition, Assignment | Infix | Right | `X := 15`, `set Y = 25` |
| 1 | `=>` | Pair arrow in `map{}` and `case`; ~~function literals~~ (not yet supported) | Infix | Right | `"Alice" => 100` |

The arithmetic rows hold no surprises. Postfix operators bind most tightly, then the unary sign, then multiplication and division, then addition and subtraction, and the binary arithmetic operators group left to right. The range operator sits just below them, which is why both bounds of a range can be arithmetic expressions without parentheses:

<!--versetest
assert_semantic_error(3552, 3552):
    ChainedRange():[]int = for (I := 1..2..3) { I }
-->
<!-- 35 -->
```verse
Values := array{1, 2, 3}
-Values[1] = -2                 # postfix before prefix: -(Values[1])
2 + 3 * 4 = 14                  # * before +
10 - 4 - 3 = 3                  # left to right: (10 - 4) - 3
24.0 / 4.0 / 2.0 = 3.0          # left to right: (24.0 / 4.0) / 2.0

Steps := for (I := 1..2 * 2) { I }
Steps = array{1, 2, 3, 4}       # the upper bound is 2 * 2
```

A range has no associativity to speak of. It is not a value, so one range cannot be the bound of another, and `1..2..3` is rejected by the compiler.

The comparison operators are where Verse differs from most languages. They do not share one level: the six of them occupy four. `>` and `>=` bind most tightly, then `<` and `<=`, then `<>`, and finally `=`. The four ordering comparisons group right to left, while `<>` and `=` group left to right. Recall that a comparison which succeeds evaluates to its left operand; together with the right-to-left grouping, that is what makes a chain such as `0 <= X < 10` read the way a mathematician would expect. `X < 10` runs first and yields `X`, and then `0 <= X` is checked.

<!--versetest
assert_syntax_error(3100){"1 < 3 > 2"}
assert_syntax_error(3100){"1 <> 2 < 3"}
assert_syntax_error(3100){"1 <> 3 > 2"}
assert_syntax_error(3101){"A | B"}
-->
<!-- 36 -->
```verse
# The ordering comparisons group right to left
5 > 3 > 1            # 5 > (3 > 1): the inner comparison yields 3
not 3 > 1 > 2        # 3 > (1 > 2): the inner comparison fails
1 < 3 < 5            # 1 < (3 < 5)
not 1 < 3 < 2        # 1 < (3 < 2): fails, where (1 < 3) < 2 would succeed

# > and >= bind more tightly than < and <=
not 3 > 1 < 2        # (3 > 1) < 2, which is 3 < 2

# <> binds more tightly than =, and groups left to right
1 <> 2 = 1           # (1 <> 2) = 1
not 1 = 2 <> 2       # 1 = (2 <> 2): the inner comparison fails
not 1 <> 2 <> 1      # (1 <> 2) <> 1, which is 1 <> 1

# The ordering comparisons bind more tightly than <> and =
1 < 2 <> 3           # (1 < 2) <> 3
1 < 2 = 1            # (1 < 2) = 1

# 1 < 3 > 2          # Error: > cannot follow < without parentheses
# 1 <> 2 < 3         # Error: nor can an ordering comparison follow <>
```

The practical advice is to chain comparisons only in one direction, as in `Low <= X <= High` or `High >= X >= Low`. A chain that changes direction does not mean what it appears to mean. `3 > 1 < 2` asks whether 3 is less than 2, because `3 > 1` is evaluated first and yields 3. Written the other way round, `1 < 3 > 2` does not parse at all: the right operand of `<` may not be a `>` comparison, and the right operand of `<>` may not be an ordering comparison of either kind. When two different comparison operators meet, parentheses or `and` say what is meant.

The grammar also reserves a level between the range and the comparisons for an infix `|` operator. It is not implemented, and `A | B` is rejected as unimplemented.

Below the comparisons come the logical operators. `not` binds more loosely than any comparison and more tightly than `and`, which in turn binds more tightly than `or`. Definition and assignment bind more loosely still, so the whole of an expression to the right of `:=` or `set =` becomes the value. Loosest of all is the arrow `=>` that pairs a key with a value in a `map{}` literal and a pattern with a result in `case`:

<!--versetest
assert_semantic_error(3502):
    Arrow()<transacts>:void =
        K := 1 => 2
-->
<!-- 37 -->
```verse
X := 3
not X = 5 and X = 3                     # (not (X = 5)) and (X = 3)
logic{X = 3 or X = 5 and X = 4} = true  # X = 3 or (X = 5 and X = 4)

Empty:[]int = array{}
First := Empty[0] or 7                  # First := (Empty[0] or 7)
First = 7

var Total:int = 1
set Total += 2 * 3                      # set Total += (2 * 3)
Total = 7

Fallbacks := map{Empty[0] or 5 => Empty[0] or 6}
Fallbacks = map{5 => 6}                 # (Empty[0] or 5) => (Empty[0] or 6)
```

Outside `map{}` and `case` the arrow is reserved for function literals, which are not yet supported: `K := 1 => 2` is a compile error.

The associativity recorded for `=`, `and` and `or` is the parser's, and it has no observable consequence. `A = B = C` succeeds exactly when all three are equal however it is grouped, and `and` and `or` evaluate their operands from left to right and stop at the same point either way.

The `=` symbol serves two distinct purposes in Verse:
- **Relational comparison** (precedence 6): When used as an operator in expressions, `A = B` tests equality and returns a logic value
- **Assignment** (precedence 2): When used with the `set` keyword, `set X = Value` assigns a new value to an existing variable

This is different from `:=`, which always means "define and initialize" for new variables. The context determines which meaning of `=` applies.

## Arithmetic Operators

Arithmetic operators perform mathematical operations on numeric values. They work with both `int` and `float` types, with some special behaviors for type conversion and integer division.

### Basic Arithmetic

| Operator | Operation | Types | Notes |
|----------|-----------|-------|-------|
| `+` | Addition | `int`, `float` | Also concatenates strings and arrays |
| `-` | Subtraction | `int`, `float` | Can be used as unary negation |
| `*` | Multiplication | `int`, `float` | Converts `int` to `float` when mixed |
| `/` | Division | `int` (failable), `float` | Integer division returns `rational` |

<!--versetest-->
<!-- 01 -->
```verse
# Basic arithmetic
10 + 20 = 30
50 - 15 = 35
6 * 7 = 42
20.0 / 4.0 = 5.0

# Unary operators
Delta := 5 - 12
-Delta = 7    # negation
+Delta = -7   # unary plus, purely for alignment

# Integer division is failable and yields a rational
9 / 3 = 3         # a rational compares equal to an int
Floor(10 / 3) = 3
not (10 / 0 = 0)  # division by zero fails rather than erroring
```

### Compound Assignments

Compound assignment operators combine an arithmetic operation with assignment:

| Operator | Equivalent To | Types |
|----------|---------------|-------|
| `set +=` | `set X = X + Y` | `int`, `float`, `string`, `array` |
| `set -=` | `set X = X - Y` | `int`, `float` |
| `set *=` | `set X = X * Y` | `int`, `float` |
| `set /=` | `set X = X / Y` | `float` only |

<!--versetest-->
<!-- 02 -->
```verse
var Score:int = 100
set Score += 50
Score = 150
set Score -= 25
Score = 125
set Score *= 2
Score = 250

var Health:float = 100.0
set Health /= 2.0
Health = 50.0

# Arrays can use += with both arrays and tuples
var Items:[]int = array{1, 2, 3}
set Items += array{4, 5}
set Items += (6, 7)
Items = array{1, 2, 3, 4, 5, 6, 7}

# set /= does not work with integers, because integer division is failable
# var Count:int = 10
# set Count /= 2  # Compile error!
```

A compound assignment is always written with `set`. A bare `Score += 50`, as it would be spelled in most other languages, is a syntax error, and so are bare `-=`, `*=` and `/=`. An assignment or definition whose right-hand side is missing altogether, such as `set Score +=` at the end of a line, is a syntax error as well.

Spacing matters in one case. `set Score =-1` is valid and assigns `-1`, but the compiler issues a warning for it, because an `=` immediately followed by a sign looks like a mistyped `set Score -= 1`. Put a space between the `=` and the sign, as in `set Score = -1`, and the warning goes away:

<!--versetest
assert_syntax_error(3100){"Score += 50"}
assert_syntax_error(3100){"Score -= 50"}
assert_syntax_error(3100){"Score *= 50"}
assert_syntax_error(3100){"Score /= 50"}
assert_syntax_error(3104){"set Score +=\n"}
assert_syntax_error(3104){"Score :=\n"}
assert_syntax_error(2301){"set Score =-1"}
assert_syntax_error(2301){"set Score =+1"}
assert_valid_syntax{"set Score = -1"}
-->
<!-- 38 -->
```verse
var Score:int = 100
# Score += 50       # Error: write set Score += 50
set Score += 50
Score = 150

# set Score =-1     # Warning: reads like a misspelled set Score -= 1
set Score = -1
Score = -1
```

### Bitwise Operations

Verse provides bitwise operations for integers through four intrinsic
functions: `BitAnd`, `BitOr`, `BitXor`, and `BitNot`. These operate on
the two's complement binary representation of integers.

!!! note "Available from Fortnite 42.00"
    Before 42.00 the names `BitAnd`, `BitOr`, `BitXor` and `BitNot` are
    not defined, and using one of them is reported as an unknown identifier.

<!--versetest
assert_valid:
    vpackage(BitwiseNew, /BitwiseNew, ?Scope:=InternalUser, ?UploadedAtFNVersion:=4200):
        vmodule(BitwiseNewModule):
            snippet:
                A():int = BitAnd(12, 10)
                B():int = BitOr(12, 10)
                C():int = BitXor(12, 10)
                D():int = BitNot(12)
assert_semantic_error(3506, 3506, 3506, 3506):
    vpackage(BitwiseOld, /BitwiseOld, ?Scope:=InternalUser, ?UploadedAtFNVersion:=4199):
        vmodule(BitwiseOldModule):
            snippet:
                A():int = BitAnd(12, 10)
                B():int = BitOr(12, 10)
                C():int = BitXor(12, 10)
                D():int = BitNot(12)
-->
<!-- 03 -->
```verse
# Bitwise AND - sets a bit only if both inputs have it set
BitAnd(12, 10) = 8      # 1100 & 1010 = 1000
BitAnd(-1, 42) = 42     # -1 has all bits set, so it acts as the identity

# Bitwise OR - sets a bit if either input has it set
BitOr(12, 10) = 14      # 1100 | 1010 = 1110
BitOr(-1, 42) = -1      # -1 absorbs everything

# Bitwise XOR - sets a bit if the inputs differ
BitXor(12, 10) = 6      # 1100 ^ 1010 = 0110
BitXor(42, 42) = 0      # same values cancel out

# Bitwise NOT - inverts all bits: BitNot(X) = -X - 1
BitNot(0) = -1
BitNot(12) = -13        # -(12 + 1)
```

Bitwise operations work only with the `int` type, not `float` or
`rational`. They follow two's complement arithmetic, where negative
numbers are represented with the sign bit set and remaining bits
inverted plus one.

Common patterns using bitwise operations:

<!--versetest-->
<!-- 04 -->
```verse
# Check if a bit is set (test bit at position N)
Flags := 10                         # 10 = binary 1010: bits 1 and 3 set
BitAnd(Flags, 2) = 2                # Bit 1 is set (2 = binary 0010)
BitAnd(Flags, 4) = 0                # Bit 2 is clear (4 = binary 0100)

# Set a bit
BitOr(Flags, 1) = 11                # 1011: bit 0 turned on

# Clear a bit
BitAnd(Flags, BitNot(8)) = 2        # 0010: bit 3 turned off

# Toggle a bit
BitXor(Flags, 2) = 8                # 1000: bit 1 was set, so it flipped off

# Test even/odd (check if the lowest bit is set)
BitAnd(Flags, 1) = 0                # even (lowest bit clear)
```

De Morgan's laws apply to bitwise operations:

<!--versetest-->
<!-- 05 -->
```verse
# NOT(A AND B) = (NOT A) OR (NOT B)
BitNot(BitAnd(15, 9)) = BitOr(BitNot(15), BitNot(9))

# NOT(A OR B) = (NOT A) AND (NOT B)
BitNot(BitOr(15, 9)) = BitAnd(BitNot(15), BitNot(9))
```

On the Verse VM, bitwise operations support arbitrarily large integers
(bignums beyond 2^64). On the Blueprint VM, values must fit within the
64-bit signed integer range (-2^63 to 2^63-1).

### Bit Shift Operations

Verse provides bit shifts for integers through two functions:
`BitShiftLeft` and `BitShiftRight`. Each takes a value and a shift
count, and operates on the two's complement binary representation of
the value. Unlike the bitwise operations, the shifts are failable: they
fail when the shift count is negative, so they are called with square
brackets.

!!! note "Available from Fortnite 44.00"
    Before 44.00 the names `BitShiftLeft` and `BitShiftRight` are not
    defined, and using one of them is reported as an unknown identifier.

<!--versetest
assert_valid:
    vpackage(ShiftNew, /ShiftNew, ?Scope:=InternalUser, ?UploadedAtFNVersion:=4400):
        vmodule(ShiftNewModule):
            snippet:
                A()<decides>:int = BitShiftLeft[1, 10]
                B()<decides>:int = BitShiftRight[1024, 10]
assert_semantic_error(3506, 3506):
    vpackage(ShiftOld, /ShiftOld, ?Scope:=InternalUser, ?UploadedAtFNVersion:=4399):
        vmodule(ShiftOldModule):
            snippet:
                A()<decides>:int = BitShiftLeft[1, 10]
                B()<decides>:int = BitShiftRight[1024, 10]
-->
<!-- 06 -->
```verse
# Shift left - moves bits toward the high end, filling with zeros
BitShiftLeft[1, 10] = 1024      # 1 << 10 = 10000000000
BitShiftLeft[3, 5] = 96         # 11 << 5 = 1100000
BitShiftLeft[1, 0] = 1          # a count of 0 leaves the value unchanged

# Shift right - moves bits toward the low end, dropping the bits shifted out
BitShiftRight[1024, 10] = 1
BitShiftRight[96, 5] = 3        # 1100000 >> 5 = 11
BitShiftRight[1, 1] = 0         # the only set bit is shifted out
```

Shifting left by `N` multiplies by 2^N, and shifting right by `N`
divides by 2^N, rounding down:

<!--versetest-->
<!-- 07 -->
```verse
BitShiftLeft[12345, 8] = 12345 * 256
BitShiftRight[12345, 3] = 1543  # 12345 / 8 = 1543.125, rounded down
```

Both shifts are arithmetic: they preserve the sign of the value. A
negative value shifted left is still `X * 2^N`. A negative value
shifted right rounds toward negative infinity, not toward zero:

<!--versetest-->
<!-- 08 -->
```verse
BitShiftLeft[-5, 2] = -20       # -5 * 4
BitShiftRight[-96, 5] = -3      # -96 / 32 = -3 exactly
BitShiftRight[-97, 5] = -4      # -97 / 32 = -3.03..., rounded down to -4
BitShiftRight[-1, 1] = -1       # -1 has all bits set, so it stays -1

# Shifting right undoes shifting left
BitShiftRight[BitShiftLeft[-12345, 8], 8] = -12345
```

Shifting right by a count at least as wide as the value shifts out
every bit, leaving only the sign: `0` for non-negative values and `-1`
for negative ones. The count can be arbitrarily large:

<!--versetest-->
<!-- 09 -->
```verse
BitShiftRight[12345, 1000] = 0
BitShiftRight[-12345, 1000] = -1
BitShiftLeft[0, 1000000000] = 0 # zero stays zero, however far it shifts
```

A negative shift count fails, for both shifts. The value itself may be
negative; only the count must be non-negative. Like any failable
expression, a shift can supply a fallback with `or`:

<!--versetest-->
<!-- 10 -->
```verse
not BitShiftLeft[5, -2]         # fails: negative count
not BitShiftRight[5, -2]        # fails: negative count
BitShiftRight[-5, 2] = -2       # succeeds: a negative value is fine

(BitShiftLeft[5, -2] or 7) = 7  # falls back to 7
```

Bit shifts work only with the `int` type, not `float` or `rational`.

Shifts combine naturally with the bitwise operations for building masks
and packing several small fields into one integer:

<!--versetest-->
<!-- 11 -->
```verse
# Build a mask for bit N
Bit3 := BitShiftLeft[1, 3]      # 8 = binary 1000
Flags := 10                     # 10 = binary 1010
BitAnd(Flags, Bit3) = 8         # bit 3 is set

# Pack two 4-bit fields into one value
Packed := BitOr(BitShiftLeft[5, 4], 10)
Packed = 90                     # 0101 1010

# Unpack them again
BitAnd(BitShiftRight[Packed, 4], 15) = 5    # high field
BitAnd(Packed, 15) = 10                     # low field
```

Integers in Verse are arbitrary precision, so shifting left grows the
result beyond 64 bits rather than wrapping around:

<!--versetest-->
<!-- 12 -->
```verse
BitShiftLeft[1, 64] = (9223372036854775807 + 1) * 2  # 2^64
BitShiftRight[BitShiftLeft[1, 200], 200] = 1
```

## Comparison Operators

Comparison operators test relationships between values and are failable expressions that succeed or fail based on the comparison result.

### Relational Operators

| Operator | Meaning | Supported Types | Example |
|----------|---------|-----------------|---------|
| `<` | Less than | `int`, `float` | `Score < 100` |
| `<=` | Less than or equal | `int`, `float` | `Health <= 0.0` |
| `>` | Greater than | `int`, `float` | `Level > 5` |
| `>=` | Greater than or equal | `int`, `float` | `Time >= MaxTime` |

### Equality Operators

| Operator | Meaning | Supported Types | Example |
|----------|---------|-----------------|---------|
| `=` | Equal to | All comparable types | `Name = "Player1"` |
| `<>` | Not equal | All comparable types | `State <> idle` |

<!--versetest
HandlePlayerDeath():void={}
ShowMenu():void={}
UnlockAchievement():void={}
game_state := enum{Playing, Paused}
Score:int = 1500
HighScore:int = 1000
Health:float = 0.0
CurrentState:game_state = game_state.Paused
Level:int = 15
-->
<!-- 13 -->
```verse
# Numeric comparisons
if (Score > HighScore):
    Print("New high score!")

if (Health <= 0.0):
    HandlePlayerDeath()

# Enums, and every other comparable type, support = and <>
if (CurrentState <> game_state.Playing):
    ShowMenu()

# Comparison in complex expressions
if (Level >= 10 and Score > 1000):
    UnlockAchievement()
```

The following types support equality comparison operations (`=` and `<>`):

- Numeric types: `int`, `float`, `rational`
- Boolean: `logic`
- Text: `string`, `char`, `char32`
- Enumerations: All `enum` types
- Collections: `array`, `map`, `tuple`, `option` (if elements are comparable)
- Structs: If all fields are comparable
- Unique classes: Classes marked with `<unique>` (identity equality only)

Comparisons between different types still compile, but they always fail:

<!--versetest-->
<!-- 14 -->
```verse
not (0 = 0.0)   # int is never equal to float
not ("5" = 5)   # string is never equal to int
```

## Logical Operators

Logical operators work with failable expressions and control the flow of success and failure.

### Query Operator (`?`)

The query operator checks if a `logic` value is `true` (see [Failure](08_failure.md#failable-expressions) for how `?` works with other types):

<!--versetest
StartGame():void={}
-->
<!-- 15 -->
```verse
IsReady:logic = true

if (IsReady?):
    StartGame()

# `IsReady?` is equivalent to comparing against true
IsReady = true
```

### Not Operator

The `not` operator negates the success or failure of an expression:

<!--versetest
ContinuePlaying()<computes>:void={}
-->
<!-- 16 -->
```verse
IsGameOver:logic = false

if (not IsGameOver?):
    ContinuePlaying()

# The effects of a failing expression are rolled back
var X:int = 0
if (not (set X = 5, IsGameOver?)):
    X = 0  # the assignment was undone when IsGameOver? failed
```

Unlike unary `+` and `-`, `not` binds more loosely than comparison, so `not X = 5` means `not (X = 5)`. The other reading would be useless: `not` produces no value, so `(not X) = 5` could never be compared, and the compiler rejects it because `X` cannot fail. `not` still binds more tightly than `and` and `or`:

<!--versetest-->
<!-- 17 -->
```verse
X:int = 3
not X = 5                  # not (X = 5): succeeds
not (not X = 3)            # not X = 3 fails, because X = 3 succeeds
not (not X = 5 and X = 4)  # (not (X = 5)) and (X = 4): fails
```

### And Operator

The `and` operator succeeds only if both operands succeed:

<!--versetest
EnterRoom()<computes>:void={}
ProcessResult()<computes>:void={}
HasKey:?int = option{1}
DoorUnlocked:?int = option{1}
QuickCheck()<computes><decides>:void = {}
ExpensiveCheck()<computes><decides>:void = {}
-->
<!-- 18 -->
```verse
if (HasKey? and DoorUnlocked?):
    EnterRoom()

# Short-circuit evaluation - second operand not evaluated if first fails
if (QuickCheck[] and ExpensiveCheck[]):
    ProcessResult()
```

### Or Operator

The `or` operator succeeds if at least one operand succeeds:

<!--versetest
OpenDoor()<computes>:void={}
ProcessResult()<computes>:void={}
HasKeyCard:?int = false
HasMasterKey:?int = option{1}
QuickCheck()<computes><decides>:void = {}
ExpensiveCheck()<computes><decides>:void = {}
-->
<!-- 19 -->
```verse
if (HasKeyCard? or HasMasterKey?):
    OpenDoor()

# Short-circuit evaluation - second operand not evaluated if first succeeds
if (QuickCheck[] or ExpensiveCheck[]):
    ProcessResult()
```

### Truth Table

Consider two expressions `P` and `Q` which may either succeed or fail, the following table shows the result of logical operators applied to them:

| Expression P | Expression Q | P and Q | P or Q | not P |
|--------------|--------------|---------|---------|-------|
| Succeeds | Succeeds | Succeeds (Q's value) | Succeeds (P's value) | Fails |
| Succeeds | Fails | Fails | Succeeds (P's value) | Fails |
| Fails | Succeeds | Fails | Succeeds (Q's value) | Succeeds |
| Fails | Fails | Fails | Fails | Succeeds |

## Assignment and Initialization

When initializing constants and variables, both `=` and `:=` can be used if an explicit type is provided. For type inference (no type annotation), you must use `:=`.

<!--versetest
assert_semantic_error(3601, 3549){ Speed:int:float = 0 }
-->
<!-- 20 -->
```verse
# Constant initialization with explicit types - both = and := work
MaxHealth:int = 100
PlayerName:string := "Hero"

# Variable initialization with explicit types - both = and := work
var CurrentHealth:int = 100
var Score:int := 0

# Type inference requires := (no type annotation)
AutoTyped := 42  # Inferred as int

# Note: var requires explicit type - var X := value is not allowed
```

A definition takes a single type annotation. Writing two, as in `Speed:int:float = 0`, is rejected, and the compiler reports two errors for it.

The `set =` operator updates variable values:

<!--versetest
vector3:=struct{X:float, Y:float, Z:float}
-->
<!-- 21 -->
```verse
var Points:int = 0
set Points = 100

var Position:vector3 = vector3{X := 0.0, Y := 0.0, Z := 0.0}
set Position = vector3{X := 10.0, Y := 20.0, Z := 0.0}
```

## Special Operators

### Indexing

The square bracket operator is used for multiple purposes in Verse:

1. Indexing arrays, maps, and strings to access their elements
2. Calling functions which may fail

<!--versetest
Damage(Base:int, ?Bonus:int = 0)<computes><decides>:int = Base + Bonus
-->
<!-- 22 -->
```verse
# Array indexing (failable)
Scores := array{10, 20, 30}
Scores[1] = 20
not (Scores[9] = 0)  # out of bounds fails

# Map lookup (failable)
Ranks := map{"Alice" => 100, "Bob" => 85}
Ranks["Alice"] = 100

# String indexing (failable), yielding a char
Name:string = "Verse"
Name[0] = 'V'

# Calling a function that can fail
Damage[10] = 10                # optional argument omitted
Damage[10, ?Bonus := 5] = 15   # named argument
```

### Member Access

The dot operator accesses fields and methods of objects:

<!--versetest-->
<!-- 23 -->
```verse
weapon := class<computes>{Damage:float = 25.0}
player := class<computes>{Weapon:weapon = weapon{}, GetName()<computes>:string = "Hero"}

Player := player{}
Player.GetName() = "Hero"    # method call
Player.Weapon.Damage = 25.0  # member access chains left to right
```

### Range

The range operator creates ranges for iteration:

<!--versetest-->
<!-- 24 -->
```verse
# Ranges are inclusive at both ends
Indices := for (I := 0..4) { I }
Indices = array{0, 1, 2, 3, 4}
```

### Object Construction

Verse provides multiple syntaxes for constructing objects. All of the following are equivalent:

<!--versetest-->
<!-- 25 -->
```verse
point := struct{X:int = 0, Y:int = 0}

# Curly braces with commas
Point1 := point{X := 10, Y := 20}

# Curly braces with semicolons
Point2 := point{X := 10; Y := 20}

# Curly braces with newlines - no separator needed
Point3 := point{
    X := 10
    Y := 20  # a trailing comma here would be an error
}

# Colon syntax with newlines and no braces
Point4 := point:
    X := 10
    Y := 20

Point1 = Point2
Point2 = Point3
Point3 = Point4

# Dot syntax for a single field, the rest take their defaults
Point5 := point . X := 10
Point5 = point{X := 10, Y := 0}
```

### Tuple Access

Round braces when used with a single argument after a tuple expression, accesses tuple elements:

<!--versetest-->
<!-- 26 -->
```verse
MyTuple := (10, 20, 30)
MyTuple(0) = 10
MyTuple(2) = 30
```

## Type Conversions

Verse has limited implicit type conversion. Most conversions must be explicit:

<!--versetest-->
<!-- 27 -->
```verse
# No implicit int to float conversion
Count:int = 42
# Ratio:float = Count        # Error!
Ratio:float = Count * 1.0    # OK: explicit conversion
Ratio = 42.0

# No implicit numeric to string conversion
Score:int = 100
# Message:string = "Score: " + Score  # Error!
Message:string = "Score: {Score}"     # OK: string interpolation
Message = "Score: 100"
```

When operators work with mixed types, specific rules apply:

<!--versetest-->
<!-- 28 -->
```verse
# int and float mix under *, and the result is a float
5 * 2.0 = 10.0
Result:float = 5 * 2.0

# but they do not mix under + or -
# 5 + 2.0  # Error: no operator'+' overload takes (int, float)
```

## Operator Overloading

Operators are functions, and each one has a name. The infix `A + B` calls
`operator'+'(A, B)`, and the prefix `-A` calls `prefix'-'(A)`. Defining a
function with one of these names for your own type gives the operator a
meaning for that type:

<!--versetest-->
<!-- 29 -->
```verse
vec2 := struct{X:int, Y:int}

operator'+'(A:vec2, B:vec2):vec2 = vec2{X := A.X + B.X, Y := A.Y + B.Y}
operator'-'(A:vec2, B:vec2):vec2 = vec2{X := A.X - B.X, Y := A.Y - B.Y}
operator'*'(A:vec2, S:int):vec2 = vec2{X := A.X * S, Y := A.Y * S}
operator'*'(S:int, A:vec2):vec2 = vec2{X := S * A.X, Y := S * A.Y}
prefix'-'(A:vec2):vec2 = vec2{X := -A.X, Y := -A.Y}

V := vec2{X := 1, Y := 2} + vec2{X := 3, Y := 4}
V = vec2{X := 4, Y := 6}
(2 * V) = vec2{X := 8, Y := 12}
(V * 2) = (2 * V)
(-V) = vec2{X := -4, Y := -6}

# An overload is an ordinary function and can be called by name
operator'+'(V, V) = vec2{X := 8, Y := 12}
```

The compiler chooses among overloads by the types of the operands, exactly
as it does for any other overloaded function. That is why `vec2 * int` and
`int * vec2` need separate definitions: neither one is derived from the
other. A parameter of class type also accepts subclasses, so an overload
written for a base class applies to every class derived from it.

Overloading changes what an operator does, not how it parses. An
overloaded `*` still binds more tightly than `+`, and `-V + W * 2` groups
the same way for `vec2` as it does for numbers.

### Which Operators Can Be Overloaded

Only five operators can be overloaded: the binary arithmetic operators `+`,
`-`, `*` and `/`, and prefix `-`. Every other operator name is reserved.
Defining one is rejected with "Cannot use reserved identifier", and calling
one by name is an error as well. The reserved names include:

- the comparisons `operator'='`, `operator'<>'`, `operator'<'`,
  `operator'<='`, `operator'>'` and `operator'>='`
- the compound assignments `operator'+='`, `operator'-='`, `operator'*='`
  and `operator'/='`
- the logical operators `operator'and'`, `operator'or'` and `prefix'not'`
- prefix `+`, the query operator `postfix'?'`, and indexing `operator'()'`
- invented operators such as `operator'dot'` or `operator'^'`

<!--versetest
assert_semantic_error(3514):
    t := class{}
    operator'<'(A:t, B:t)<transacts><decides>:void = {}
assert_semantic_error(3514):
    t := class{}
    operator'+='(A:t, B:t):void = {}
assert_semantic_error(3514):
    t := class{}
    operator'and'(A:t, B:t):t = A
assert_semantic_error(3514):
    t := class{}
    prefix'+'(A:t):t = A
assert_semantic_error(3514):
    t := class{}
    operator'dot'(A:t, B:t):int = 0
assert_semantic_error(3518, 3532):
    operator'+'(A:int, B:int):int = 42
    F():int = 1 + 1
-->
<!-- 30 -->
```verse
t := class{}

# operator'<'(A:t, B:t)<transacts><decides>:void = {}   # Error
# operator'+='(A:t, B:t):void = {}                       # Error
# operator'and'(A:t, B:t):t = A                          # Error
# prefix'+'(A:t):t = A                                   # Error
# operator'dot'(A:t, B:t):int = 0                        # Error

# Built-in operand types cannot be given a new meaning either
# operator'+'(A:int, B:int):int = 42                     # Error
```

The last line shows that an overload cannot replace a built-in one. A
definition of `operator'+'` for two `int`s is ambiguous with the
intrinsic, and the compiler rejects it.

Equality is not overloadable, but it does not need to be. A struct whose
fields are all comparable is itself comparable, and `=` compares it field
by field, which is what the asserts above rely on. The Types chapter
describes which types are comparable.

### Compound Assignment

Since `operator'+='` cannot be defined, `set X += Y` does not work for a
type that only overloads `+`. The compound form is not rewritten into
`set X = X + Y`; the compiler looks for an `operator'+='` that takes a
reference, finds none, and reports an error. Write the assignment out
in full instead:

<!--versetest
assert_semantic_error(3509):
    money := struct{Cents:int}
    operator'+'(A:money, B:money):money = money{Cents := A.Cents + B.Cents}
    F():void =
        var Total:money = money{Cents := 0}
        set Total += money{Cents := 5}
-->
<!-- 31 -->
```verse
money := struct{Cents:int}
operator'+'(A:money, B:money):money = money{Cents := A.Cents + B.Cents}

var Total:money = money{Cents := 100}
# set Total += money{Cents := 50}        # Error: no operator'+='
set Total = Total + money{Cents := 50}   # OK
Total = money{Cents := 150}
```

### Effects

An overloaded operator carries the effects of the function that implements
it. An overload can be failable, just like the built-in integer division,
and then every use of it must sit in a failure context:

<!--versetest
assert_semantic_error(3512):
    ratio := struct{N:int, D:int}
    operator'/'(A:ratio, K:int)<transacts><decides>:ratio =
        K <> 0
        ratio{N := A.N, D := A.D * K}
    F(R:ratio):ratio = R / 2
-->
<!-- 32 -->
```verse
ratio := struct{N:int, D:int}

operator'/'(A:ratio, K:int)<transacts><decides>:ratio =
    K <> 0
    ratio{N := A.N, D := A.D * K}

Half := ratio{N := 1, D := 1} / 2      # in a failure context: OK
Half = ratio{N := 1, D := 2}
not (ratio{N := 1, D := 1} / 0)        # fails, so `not` succeeds

# F(R:ratio):ratio = R / 2   # Error: this division can fail
```

Because an overloaded operator is a function call, it is subject to the
rules for calls. In particular, a data-member initializer may not call
anything, so a field default can use the built-in `1 + 2` but not an
overloaded `+`, which the compiler rejects.

### Visibility

An overload is found the same way as any other function: it must be
visible where the operator is used. An overload declared `<internal>` in
one module is ignored in another, even if the operand types are public,
and `A + B` there fails to compile. A library that defines a public
type with operators should mark the overloads `<public>` as well.

### Overloads Must Be Free Functions

Only functions declared outside a class are used for operator syntax. A
method named `operator'+'` inside a class compiles, as does an extension
method with that name, but neither is ever chosen for `A + B`. They can be
called only with dot syntax, like any other method:

<!--versetest
assert_semantic_error(3509):
    point := class{X:int; operator'+'(B:point):int = X + B.X}
    F():int = point{X := 1} + point{X := 2}
assert_semantic_error(3509):
    point := class{X:int}
    (A:point).operator'+'(B:point):int = A.X + B.X
    F():int = point{X := 1} + point{X := 2}
-->
<!-- 33 -->
```verse
point := class:
    X:int
    operator'+'(B:point):int = X + B.X

# point{X := 1} + point{X := 2}          # Error: no matching operator'+'
point{X := 1}.operator'+'(point{X := 2}) = 3   # OK: an ordinary method call
```

The compiler also does not check that an operator overload has the right
number of parameters. A three-parameter `operator'+'` compiles and can be
called by name, but no infix expression can ever reach it.

Both behaviors are surprising, and they may change. For now, define
operators as free functions with one parameter for a prefix operator and
two for an infix operator.
