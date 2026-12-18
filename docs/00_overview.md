# The Verse Programming Language

## Overview

Verse is a multi-paradigm programming language developed by Epic Games for creating gameplay in Unreal Editor for Fortnite and building experiences in the metaverse. Drawing from functional, logic, and imperative traditions, Verse is designed from the ground up for long-term evolution and stability.

Verse is built on three fundamental principles:

- **It's Just Code**:
Complex concepts that require special syntax or magic in other languages are expressed as regular Verse code. Everything is built from the same small set of primitive constructs.

- **Just One Language**:
The same language constructs work at compile time and runtime. There is no preprocessor: what you write is what executes.

- **Metaverse First**:
Verse is designed for code that runs in a single global simulation—the metaverse. That goal shapes every part of the language, from strict backward-compatibility guarantees to an effect system that tracks side effects and keeps concurrent code safe.

Verse aims to be:

- **Simple enough** for first-time programmers to learn, with consistent rules and minimal special cases.

- **Expressive enough** for sophisticated game logic and distributed systems that scale to large codebases.

- **Safe enough** for untrusted code to run in a shared environment, with strong sandboxing and effect tracking.

- **Fast enough** for real-time games and simulations, allowing the implementation to optimize pure computations aggressively.

- **Stable enough** to last for decades, with strong backward-compatibility guarantees and careful evolution.

#### Why Verse?

Older programming languages carry decades of historical compromises. Verse starts fresh, designed for a world where:

- Code lives forever in a persistent metaverse
- Millions of developers contribute to a shared codebase
- Programs must be safe, concurrent, and composable by default
- Backward compatibility is essential, not optional
- The boundary between compile time and runtime is fluid

Ready to dive in? Start with [Primitive Types](02_primitives.md) to learn Verse's built-in data types, or jump to [Expressions](01_expressions.md) to see how everything in Verse computes values.

For experienced programmers coming from other languages, [Failure](08_failure.md) and [Effects](13_effects.md) highlight some of Verse's most distinctive features.

## Key Features

#### Everything is an Expression

In Verse, there are no statements—everything is an expression that produces a value. Any construct can appear wherever a value is expected.

<!-- 01 -->
```verse
Scores := array{10, 20, 30}

# Even control flow produces a value
Verdict := if (Scores.Length > 2) then "long" else "short"
Verdict = "long"

# So does a loop
Doubled := for (Score : Scores) { Score * 2 }
Doubled = array{20, 40, 60}
```

#### Failure as Control Flow

Instead of boolean conditions and exceptions, Verse uses failure for control flow. Expressions either succeed (producing a value) or fail (producing no value):

<!-- 02 -->
```verse
ValidateName(Name:string)<computes><decides>:void = Name.Length > 0
Greet(Name:string):void = Print("Hello, {Name}")

Welcome(Name:string):void =
    if (ValidateName[Name]):  # Square brackets: this call may fail
        Greet(Name)           # Parentheses: this call must succeed
```

The [Failure](08_failure.md) chapter covers failable expressions and failure contexts in depth, and [Control Flow](07_control.md) explains `if` expressions.

#### Strong Static Typing with Inference

Verse is statically typed, catching type errors at compile time while inferring most types automatically. See [Types](11_types.md) for more on the type system and subtyping.

<!-- 03 -->
```verse
Level := 42                     # int, inferred from the literal
Names := array{"Ada", "Alan"}   # []string, inferred from the elements
```

#### Effect Tracking

Functions declare their side effects through specifiers like `<computes>`, `<reads>`, `<writes>`, `<transacts>`, `<decides>`, and `<suspends>`. These effect specifiers make it immediately clear what a function can do beyond computing its return value:

<!-- 04 -->
```verse
scoreboard := class:
    var Score:int = 0

    BonusFor(Streak:int)<computes>:int = Streak * 100  # No side effects
    CurrentScore()<reads>:int = Score                  # Can read mutable state
    AddPoints(Points:int)<transacts>:void = set Score += Points  # Can read, write, allocate
```

The [Effects](13_effects.md) chapter covers the effect system in detail.

#### Built-in Concurrency

Concurrency is built into the language through structured primitives that tie concurrent work to lexical scopes:

<!--versetest
LoadTerrain()<suspends>:void = {}
LoadTextures()<suspends>:void = {}
ReadFromCache()<suspends>:void = {}
FetchFromServer()<suspends>:void = {}
-->
<!-- 05 -->
```verse
StartLevel()<suspends>:void =
    # Run both and wait for the slower one to finish
    sync:
        LoadTerrain()
        LoadTextures()

    # Run both and keep whichever finishes first
    race:
        ReadFromCache()
        FetchFromServer()
```

#### Speculative Execution

Verse executes failable code speculatively: if an expression fails, any mutations made along the way are rolled back automatically.

<!-- 06 -->
```verse
wallet := class:
    var Gold:int = 100

    # Deducts the price, then fails if that overdrew the account
    Buy(Price:int)<transacts><decides>:void =
        set Gold -= Price
        Gold >= 0

Purse := wallet{}
not Purse.Buy[150]  # Too expensive, so the whole call fails...
Purse.Gold = 100    # ...and the deduction it had already made is rolled back
Purse.Buy[30]
Purse.Gold = 70
```

#### Reactive Programming with Live Variables

Live variables support reactive programming directly in the language: they recompute automatically whenever their dependencies change, removing the need for manual event wiring.

<!--versetest
Log(:string)<transacts>:void={}
-->
<!-- 07 -->
```verse
var MaxHealth:int = 100
var Damage:int = 0
var live Health:int = MaxHealth - Damage

# Reactive constructs for event handling
when(Health < 25):
    Log("Low health warning!")

# Health recomputes whenever a variable it reads changes
set Damage = 20
Health = 80
set MaxHealth = 150
Health = 130
```

## An Example

The following inventory system puts several of Verse's core features together in one example.

<!-- 08 -->
```verse
# An enumeration: type-safe constants, no boilerplate
item_rarity := enum<persistable>:
    common
    rare
    legendary

# A struct: immutable value data, saved and restored with the player's profile
item_stats := struct<persistable>:
    Weight:float = 1.0
    Value:int = 0

game_item := class<final><persistable>:
    Name:string
    Rarity:item_rarity = item_rarity.common
    Stats:item_stats = item_stats{}

    # <decides> marks a function that may fail instead of returning
    GetRarityMultiplier()<computes><decides>:float =
        case(Rarity):
            item_rarity.common => 1.0
            item_rarity.rare => 2.0
            _ => {false?; 0.0}  # Fails on a rarity we have not priced

    GetEffectiveValue()<reads><decides>:int =
        Floor[Stats.Value * GetRarityMultiplier[]]

inventory_system := class:
    var Items:[]game_item = array{}
    var Gold:int = 1000
    MaxWeight:float = 20.0

    GetTotalWeight()<transacts>:float =
        var Total:float = 0.0
        for (Item : Items):
            set Total += Item.Stats.Weight
        Total

    AddItem(NewItem:game_item)<transacts><decides>:void =
        NewWeight := GetTotalWeight() + NewItem.Stats.Weight
        NewWeight <= MaxWeight  # A plain fact: if it is false, nothing below runs
        set Items += array{NewItem}

    # Any failure below rolls back the gold as well as the item
    PurchaseItem(ShopItem:game_item)<transacts><decides>:void =
        Price := ShopItem.GetEffectiveValue[]
        Price <= Gold
        set Gold -= Price
        AddItem[ShopItem]

    RemoveItem(ItemName:string)<transacts><decides>:game_item =
        var Found:?game_item = false
        var Rest:[]game_item = array{}
        for (Item : Items):
            if (Item.Name = ItemName, not Found?):
                set Found = option{Item}
            else:
                set Rest += array{Item}
        set Items = Rest
        Found?  # Fails if no item had that name

    FilterItems(Predicate:type{_(:game_item)<computes><decides>:void})<reads>:[]game_item =
        for (Item : Items, Predicate[Item]):
            Item

Bag := inventory_system{}
Sword := game_item{Name := "Rusty Sword", Stats := item_stats{Weight := 5.0, Value := 50}}
Crown := game_item{Name := "Golden Crown", Rarity := item_rarity.rare, Stats := item_stats{Weight := 90.0, Value := 300}}

Bag.PurchaseItem[Sword]
Bag.Gold = 950

# The crown is affordable but too heavy, so its price is refunded too
not Bag.PurchaseItem[Crown]
Bag.Gold = 950

IsRareOrLegendary(Item:game_item)<computes><decides>:void =
    Item.Rarity = item_rarity.rare or Item.Rarity = item_rarity.legendary

Bag.FilterItems(IsRareOrLegendary).Length = 0
Bag.RemoveItem["Rusty Sword"].Name = "Rusty Sword"
Bag.Items.Length = 0
```

Several aspects of this example are specific to Verse:

**Data modeling.** Many type annotations are omitted because the compiler infers them; when we do write them (like `Items:[]game_item`), they document intent. The `item_rarity` enum defines type-safe constants, the `item_stats` struct is marked `<persistable>` so it can be saved with player data, and `game_item` is marked `<final><persistable>` so instances can be serialized by value (for that reason, persistable classes cannot also be `<unique>`).

**Failure as control flow.** The `<decides>` effect marks functions that can fail, and failure propagates through enclosing expressions. When `GetRarityMultiplier` encounters an unhandled rarity, it neither throws an exception nor returns a sentinel value—it simply fails. In `AddItem`, the check `NewWeight <= MaxWeight` is a plain expression: if it fails, the line after it never runs, so no `if` is needed.

**Transactional rollback.** Methods marked `<transacts>` undo their mutations automatically on failure. In `PurchaseItem`, we deduct `Price` from `Gold` and then call `AddItem[ShopItem]`. When buying the crown fails because it is too heavy, the gold deduction is rolled back, and `Bag.Gold = 950` confirms the refund. Multi-step updates stay consistent without manual cleanup.

**First-class functions.** `FilterItems` takes a predicate function as an argument, and `IsRareOrLegendary` is passed directly as a value. Functional patterns mix freely with imperative and object-oriented code.

**Optional values and `?`.** `RemoveItem` uses an optional type (`?game_item`) to represent a value that may be absent. The query operator `?` unwraps an option and fails if it is empty (`false`), avoiding null-reference errors.

**Expression-oriented control flow.** Both `case` (in `GetRarityMultiplier`) and `if` (in `RemoveItem`) are expressions that produce values. In `case`, `_` acts as a catch-all pattern; in `if`, comma-separated conditions short-circuit on the first failure.

**Modules and access control.** A real Verse file typically begins with `using` clauses that import symbols from path-based modules; this self-contained example relies only on built-in types. Access specifiers such as `<public>` control what external callers can see.

**Immutability by default.** Values are immutable unless marked with `var`, so `MaxWeight` stays fixed for the life of an inventory while `Gold` and `Items` can change. All mutation is explicit and tracked by the effect system; see [Mutability](05_mutability.md) for details on `var` and `set`.

## Naming Conventions

Verse follows a consistent set of naming conventions. The compiler does not enforce them, but following them keeps your code idiomatic and familiar to other Verse developers.

Values, functions, fields, methods, and parameters use `PascalCase` (CamelCase starting with an uppercase letter), while types and enumerators use `snake_case`:

<!-- 09 -->
```verse
# Variables, constants, functions, fields and methods use PascalCase
MaxInventorySize:int = 50
CalculateDamage(Base:float, Multiplier:float):float = Base * Multiplier

# Classes, structs, enums and their enumerators use snake_case
inventory_item := struct:
    ItemId:int
    Quantity:int

game_state := enum:
    main_menu
    in_game
    game_over
```

Generic type parameters use single lowercase letters or short descriptive names:

<!--versetest-->
<!-- 10 -->
```verse
Find(Array:[]t, Target:t where t:type):?int = false

Transform(Input:in_t, Processor:type{_(:in_t):out_t} where in_t:type, out_t:type):?out_t = false
```

Module names always use PascalCase, and so does every segment of a module path, so the modules you define yourself follow the same rule as the ones you import with `using { /Fortnite.com/Characters }` or `using { /Verse.org/Random }`:

<!-- 11 -->
```verse
InventorySystem := module:
    MaxStackSize:int = 64
```

Class and struct fields use PascalCase, and methods follow the same PascalCase convention as functions.

## Code Formatting

Verse code follows consistent formatting patterns to emphasize readability. Use four spaces to indent code blocks, as every example in this chapter does. The colon at the end of a line introduces a block, and the lines indented beneath it are the contents of that block, whether it is the body of an `if`, a `for`, a class, or a function.

Complex expressions benefit from clear formatting that shows structure:

<!--versetest
player := struct{Health:int = 75}
BaseDamage:float = 100.0
LevelMultiplier:float = 1.5
BonusPercentage:float = 10.0
-->
<!-- 12 -->
```verse
Player:player = player{}

# Multi-line conditionals
Condition := if (Player.Health > 50):
    "healthy"
else if (Player.Health > 20):
    "injured"
else:
    "critical"
Condition = "healthy"

# Chained operations with clear precedence
FinalDamage :=
    BaseDamage *
    LevelMultiplier *
    (1.0 + BonusPercentage / 100.0)
```

Functions follow a consistent pattern with effects and return types clearly specified:

<!--versetest
difficulty_level := enum{easy; medium; hard}
ValidateAmount(Amount:int)<transacts><decides>:void = {}
DeductBalance(Amount:int)<transacts>:void = {}
RecordTransaction()<transacts>:void = {}
GetBaseReward(Difficulty:difficulty_level)<decides>:?int = option{100}
CalculateTimeBonus(CompletionTime:float):int = 50
-->
<!-- 13 -->
```verse
ProcessTransaction(Amount:int)<transacts><decides>:void =
    ValidateAmount[Amount]
    DeductBalance(Amount)
    RecordTransaction()

# A long signature splits across lines, one parameter per line
CalculateReward(
    PlayerLevel:int,
    Difficulty:difficulty_level,
    CompletionTime:float
)<decides>:int =
    BaseReward := GetBaseReward[Difficulty]?
    LevelBonus := PlayerLevel * 10
    TimeBonus := CalculateTimeBonus(CompletionTime)
    BaseReward + LevelBonus + TimeBonus
```

## Comments

Comments are ignored at runtime and document code for readers. Verse supports three comment styles. Single-line comments start with `#` and run to the end of the line:

<!--versetest-->
<!-- 14 -->
```verse
CriticalDamage := 100.0 * 1.5   # Apply critical hit multiplier
```

Inline block comments are enclosed between `<#` and `#>` and can sit inside an expression without breaking the line:

<!--versetest
BaseValue:int = 100
Multiplier:int = 2
Bonus:int = 10
-->
<!-- 15 -->
```verse
Result := BaseValue <# original amount #> * Multiplier <# scaling factor #> + Bonus
```

The same delimiters span multiple lines for longer explanations:

<!--versetest-->
<!-- 16 -->
```verse
<# The quadratic damage falloff makes damage decrease smoothly with
   distance, which rewards players for careful positioning. #>
CalculateFalloffDamage(Distance:float, MaxDamage:float):float =
    MaxDamage  # Implementation here
```

Block comments nest, so you can comment out code that already contains block comments without editing the inner ones:

<!--versetest-->
<!-- 17 -->
```verse
<# Temporarily disabled for testing
   OriginalFunction()  <# This had a bug #>
#>
```

Indented comments begin with `<#>` on its own line; every subsequent line indented beneath it is part of the comment:

<!--versetest
DoSomething():void = {}
-->
<!-- 18 -->
```verse
<#>
    This entire block is a comment because it is indented.
    It provides a clean way to write longer documentation
    without cluttering each line with comment markers.

DoSomething()  # Not part of the comment.
```

## Syntactic Styles

Verse supports four block styles for the same underlying expression:

- **Braced** uses curly braces (`{ ... }`), familiar from C-family languages.
- **Indented** uses a colon and indentation, similar to Python.
- **Inline** keeps short expressions on one line with `then`.
- **Dotted** uses a period (`.`) to introduce the body.

Here is the same conditional written in all four styles:

<!-- 19 -->
```verse
Score := 85

Braced := if (Score > 90) { "excellent" } else { "needs improvement" }

Indented := if (Score > 90):
    "excellent"
else:
    "needs improvement"

Inline := if (Score > 90) then "excellent" else "needs improvement"

Dotted := if (Score > 90). "excellent" else. "needs improvement"

Braced = Indented and Indented = Inline and Inline = Dotted
```

You can even mix styles when it makes sense:

<!--versetest
ComplexCondition()<transacts><decides>:void = {}
AnotherCheck()<transacts><decides>:void = {}
YetAnotherValidation()<transacts><decides>:void = {}
-->
<!-- 20 -->
```verse
Result := if:
    ComplexCondition[] and
    AnotherCheck[] and
    YetAnotherValidation[]
then { "condition met" } else { "condition not met" }
```

All four forms produce the same result, as the last line of the first example checks. Choose whichever reads best in context: indentation for vertical layouts, braces when matching brace-heavy code, and inline forms for short expressions.
