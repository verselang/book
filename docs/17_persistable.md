# Persistable Types

Persistable types allow you to store data that persists beyond the
current game session. This is essential for saving player progress,
preferences, and other game state that should be maintained across
multiple play sessions.

Persistable data is stored using module-scoped `weak_map(player, t)`
variables, where `t` is any persistable type. When a player joins a
game, their previously saved data is automatically loaded into all
module-scoped variables of type `weak_map(player, t)`. The examples in
this chapter use `persistent_key` rather than `player`, because it is
the key type available outside a Fortnite island; everything shown
applies unchanged to `weak_map(player, t)`.

<!-- 01 -->
```verse
progress := module:
    # Persistent storage is a module-scoped var weak_map
    var Levels:weak_map(persistent_key, int) = map{}

    # A player with nothing saved yet gets the default
    GetLevel(Key:persistent_key)<transacts>:int =
        if (Level := Levels[Key]) then Level else 1

    # Writing one entry saves it for the next session
    SetLevel(Key:persistent_key, Level:int)<transacts><decides>:void =
        set Levels[Key] = Level
```

## Built-in Persistable Types

The following primitive types are persistable by default:

- Numeric Types:

   - `logic` - Boolean values (true/false)
   - `int` - Integer values (must fit in 64-bit signed range for persistence)
   - `float` - Floating-point numbers

- Character Types:

   - `string` - Text values
   - `char` - Single UTF-8 character
   - `char32` - Single UTF-32 character

- Container Types:

   - `array` - Persistable if element type is persistable
   - `map` - Persistable if both key and value types are persistable
   - `option` - Persistable if the wrapped type is persistable
   - `tuple` - Persistable if all element types are persistable

`void` is persistable too, but only as the element of one of these
containers. A map with `void` values, `[int]void`, is the usual way to
save a set: the keys are the data and the values carry nothing. `?void`
and `[]void` are accepted on the same terms. A field whose own type is
`void` is not, and neither is `true`, the type with a single value that
`void` otherwise resembles, in any position:

<!--versetest
assert_semantic_error(3662):
    bare_void := class<final><persistable>:
        Nothing:void = {}
assert_semantic_error(3662):
    true_values := class<final><persistable>:
        Flags:[int]true = map{}
-->
<!-- 10 -->
```verse
explored := class<final><persistable>:
    Rooms:[int]void = map{}   # a set of room numbers
    Secret:?void = false
    Steps:[]void = array{}

    # ERROR: Nothing:void = {}         - void is not a field type by itself
    # ERROR: Flags:[int]true = map{}   - true is not persistable anywhere

Visited := explored{Rooms := map{3 => {}, 7 => {}}}
Visited.Rooms[7]
not Visited.Rooms[4]
Restored := Persistence.FromJson[Persistence.ToJson[Visited], explored]
Restored.Rooms[3]
Restored.Rooms.Length = 2
```

!!! warning
    Persistence stores integers as 64-bit values. Serializing an integer outside
    that range fails at runtime (`IntegerBoundsExceeded` on VerseVM), even
    though VerseVM itself can represent it. Do not persist values produced by
    arbitrary-precision arithmetic without range-checking them first.

## Custom Persistable Types

You can create custom persistable types using the `<persistable>`
specifier with classes, structs, and enums.

Classes must meet specific requirements to be persistable:

<!--versetest
assert_semantic_error(3664):
    is_unique := class<final><unique><persistable>:
        XP:int = 0
assert_semantic_error(3665):
    some_base := class:
        XP:int = 0
    has_super := class<final><persistable>(some_base){}
assert_semantic_error(3665):
    some_marker := interface{}
    has_interface := class<final><persistable>(some_marker):
        XP:int = 0
assert_semantic_error(3502):
    is_parametric(t:type) := class<final><persistable>:
        XP:int = 0
assert_semantic_error(3662):
    has_var := class<final><persistable>:
        var XP:int = 0
assert_semantic_error(3582):
    StartingXP():int = 0
    calls_function := class<final><persistable>:
        XP:int = StartingXP()
-->
<!-- 02 -->
```verse
player_profile := class<final><persistable>:
    Version:int = 1
    Title:string = ""
    Unlocked:[]string = array{}
    BestTimes:[string]float = map{}
    LastScore:?int = false
```

Requirements for persistable classes:

- Must have the `<persistable>` specifier
- Cannot be `<unique>`
- Can only inherit from another persistable class, defined in the same package
- Cannot implement interfaces
- Cannot be parametric (generic)
- Can only contain persistable field types
- Cannot have variable members (`var` fields)
- Field initializers cannot call functions

Two of those rules are less separate than they look. A `var` field is
rejected not on its own account but because a mutable member's type is
never persistable, so it reports the same diagnostic as any other
unpersistable field. And the restriction on initializers is not about
effects: the compiler rejects every call in a data-member initializer,
effect-free ones included and in ordinary classes as much as persistable
ones, because it cannot prove the call terminates. Initializers are
limited to literals and constants.

### Inheritance Between Persistable Classes

!!! note "Available from Fortnite 45.00"
    Before 45.00 a persistable class had to be `<final>` and could not
    have a superclass at all. Leaving out `<final>` was error 3663, which
    the compiler no longer reports. The change belongs to the 45.00
    compiler and does not depend on when a project was uploaded: once the
    project is built with that compiler, the new rules apply to it
    whatever version it was first published under.

A persistable class does not have to be `<final>`, and it may extend
another persistable class. That lets saved data share structure the same
way ordinary classes do: a base class carries the fields every variant
has, and each subclass adds its own.

<!--versetest
assert_semantic_error(3665):
    plain := class:
        Name:string = ""
    saved := class<persistable>(plain) {}
assert_semantic_error(3709):
    saved_base := class<persistable> {}
    forgetful := class(saved_base) {}
assert_semantic_error(3665):
    marker := interface {}
    saved_base := class<persistable> {}
    tagged := class<persistable>(saved_base, marker) {}
assert_semantic_error(3662):
    saved_base := class<persistable> {}
    mutable := class<persistable>(saved_base):
        var Uses:int = 0
assert_semantic_error(3664):
    saved_base := class<persistable> {}
    distinct := class<unique><persistable>(saved_base) {}
assert_semantic_error(3708):
    vpackage(Library, /Verse.org/VerseTests/Library, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            saved_base<public> := class<persistable> {}
    vpackage(Game, /Verse.org/VerseTests/Game, ?Dependencies:=(Library), ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            using { /Verse.org/VerseTests/Library }
            borrowed := class<persistable>(saved_base) {}
assert_valid:
    vpackage(Old, /Old, ?Scope:=PublicUser, ?UploadedAtFNVersion:=3000):
        snippet:
            saved_base := class<persistable>:
                Name:string = ""
            saved_leaf := class<final><persistable>(saved_base):
                Uses:int = 0
-->
<!-- 11 -->
```verse
item := class<persistable>:
    Name:string = ""
    Weight:int = 1

weapon := class<persistable>(item):
    Damage:int = 10

legendary_weapon := class<final><persistable>(weapon):
    Perk:string = "none"
    Weight<override>:int = 5    # an inherited field may be overridden
```

Persistence runs through the whole chain, in both directions. The
superclass of a persistable class must itself be persistable, and every
subclass of a persistable class must be persistable too, so there is no
way to slip an unsaved field into a saved object by subclassing. The
other requirements apply to each class in the chain as they would to a
class standing alone: no `<unique>`, no interfaces, no `var` fields, no
type parameters. The superclass must also be defined in the same package
as the subclass. A persistable class published by one package cannot be
extended by another.

Each broken link has its own diagnostic. A persistable class whose
superclass is not persistable, or that lists an interface, is error 3665.
A subclass of a persistable class that leaves out `<persistable>` is error
3709. A persistable subclass of a persistable class that lives in another
package is error 3708. The same-package rule exists because the package
that owns a saved field must be able to see every class that field can
hold, both to write the data and to check that later versions can still
read it.

`<abstract>` and `<final>` keep their usual meanings. An abstract
persistable class cannot be instantiated, and so can never be the class
of a saved value, but it is a perfectly good field type. A `<final>`
persistable class ends the chain.

A field whose type is a persistable class can hold an instance of any of
its subclasses, and the value that comes back from storage has the class
that went in. The saved data records which class each object was, so a
cast on the loaded value succeeds or fails exactly as it would have
before saving:

<!--versetest
item := class<persistable>:
    Name:string = ""
    Weight:int = 1
weapon := class<persistable>(item):
    Damage:int = 10
legendary_weapon := class<final><persistable>(weapon):
    Perk:string = "none"
    Weight<override>:int = 5
-->
<!-- 12 -->
```verse
backpack := class<final><persistable>:
    Main:item = item{}
    Slots:[]item = array{}

Pack := backpack{
    Main := legendary_weapon{Name := "Dawn", Perk := "fire"},
    Slots := array{item{Name := "rope"}, weapon{Name := "club", Damage := 3}}}

# Save and load again
Json := Persistence.ToJson[Pack]
Loaded := Persistence.FromJson[Json, backpack]

# Each object comes back as the class it was saved as
legendary_weapon[Loaded.Main].Perk = "fire"
weapon[Loaded.Slots[1]].Damage = 3
not weapon[Loaded.Slots[0]]            # the rope is still only an item
not legendary_weapon[Loaded.Slots[1]]  # and the club only a weapon
```

Which class a loaded object becomes is decided by the class the saved
data names, checked against the type of the field it is loaded into. If
the name is a subclass of the field's type, the object is built as that
subclass. If the name is unknown, or names a class that is not a subclass
of the field's type, the object is built as the field's declared class
instead, and whatever fields it shares with that class are filled in. This
is what happens to data saved before subclasses existed, which did not
record a usable class name: it always loads as the declared class. The one
case with no fallback is an abstract declared class. An abstract class
cannot be built, so if the data does not name a concrete subclass the
whole load fails:

<!--versetest
item := class<persistable>:
    Name:string = ""
    Weight:int = 1
weapon := class<persistable>(item):
    Damage:int = 10
-->
<!-- 13 -->
```verse
crate := class<final><persistable>:
    Held:item = item{}

shape := class<abstract><persistable>:
    Sides:int = 0

square := class<final><persistable>(shape) {}

drawing := class<final><persistable>:
    Outline:shape = square{}

# The data names a subclass of the field's type: it loads as a weapon
Named := Persistence.FromJson[
    "\{\"x_Held\":\{\"$class_name\":\"/Verse.org/VerseTests/weapon\",\"x_Name\":\"club\"\}\}", crate]
weapon[Named.Held].Damage = 10

# The data names a class this program does not have: it loads as an item
Unknown := Persistence.FromJson[
    "\{\"x_Held\":\{\"$class_name\":\"/Verse.org/VerseTests/halberd\",\"x_Name\":\"club\"\}\}", crate]
Unknown.Held.Name = "club"
not weapon[Unknown.Held]

# The data names no class at all, as older saves did: again an item
Unnamed := Persistence.FromJson["\{\"x_Held\":\{\"x_Name\":\"club\"\}\}", crate]
not weapon[Unnamed.Held]

# An abstract field type has nothing to fall back on
not Persistence.FromJson["\{\"x_Outline\":\{\"x_Sides\":4\}\}", drawing]
Persistence.FromJson[
    "\{\"x_Outline\":\{\"$class_name\":\"/Verse.org/VerseTests/square\",\"x_Sides\":4\}\}", drawing]
```

The names in this example begin with `/Verse.org/VerseTests` because that
is the package the book's examples are compiled in; your own classes are
named by the path of your project. The format is described under
[JSON Serialization](#json-serialization).

Because the class hierarchy is now part of what is saved, it is also part
of what must stay compatible after publication. The superclass of a
published persistable class cannot be added, removed or changed, a
published subclass cannot be removed, and a published class cannot become
abstract. [Persistable Class Hierarchies](18_evolution.md#persistable-class-hierarchies)
lists these rules in full.

Fields are saved by name, without the name of the class that declared
them, so two different fields in one chain can never share a name. The
ordinary rule against shadowing an inherited member already guarantees
this. Overriding an inherited field with `<override>` is allowed, because
an override is the same field with a new default or a narrower type.

Structs are ideal for simple data structures that will not change after
publication:

<!--versetest
assert_semantic_error(3502):
    parametric_pair(t:type) := struct<persistable>:
        Value:int
assert_semantic_error(3607, 3662):
    mutable_point := struct<persistable>:
        var X:float = 0.0
-->
<!-- 03 -->
```verse
coordinates := struct<persistable>:
    X:float = 0.0
    Y:float = 0.0
```

Requirements for persistable structs:

- Must have the `<persistable>` specifier
- Cannot be parametric (generic)
- Can only contain persistable field types (see Prohibited Field Types below)
- Field initializers cannot call functions
- Cannot be modified after island publication

Enums represent a fixed set of named values:

<!-- 04 -->
```verse
# A closed enum's set of values is fixed once published
difficulty := enum<persistable><closed>:
    Easy
    Normal
    Hard

# An open enum can gain new values in a later release
achievement := enum<persistable><open>:
    FirstWin
```

Important notes:

- `<closed>` persistable enums cannot be changed to open after publication
- Only `<open>` persistable enums can have new values added after publication

## Prohibited Field Types

Persistable types have strict restrictions on what field types they
can contain. The following types cannot be used as fields in
persistable classes or structs:

- Abstract and Dynamic Types:

   - `any` - Cannot be persisted (too dynamic)
   - `comparable` - Abstract interface type
   - `type` - Type values cannot be persisted

- Non-Serializable Types:

   - `rational` - Exact rational numbers (not persistable)
   - Function types (e.g., `int -> int`) - Functions cannot be serialized
   - `weak_map` - Weak references are not persistable
   - Interface types - Abstract interfaces cannot be persisted
   - `castable_subtype(t)` and `concrete_subtype(t)` - A field that holds a class rather than an instance cannot be persisted
   - `generator(t)` - A sequence that is produced on demand has no stored form
   - `void` as the field's own type, and `true` anywhere - see [Built-in Persistable Types](#built-in-persistable-types)

- Non-Persistable User Types

   - Non-persistable enums - Enums without `<persistable>` specifier cannot be used
   - Non-persistable classes - Classes without `<persistable>` specifier cannot be used
   - Non-persistable structs - Structs without `<persistable>` specifier cannot be used

Every one of these produces the same diagnostic: the data member of a
persistable type must itself be persistable.

<!--versetest
assert_semantic_error(3662):
    f_any := class<final><persistable>:
        Anything:any
assert_semantic_error(3662):
    f_comparable := class<final><persistable>:
        Key:comparable
assert_semantic_error(3662):
    f_type := class<final><persistable>:
        Shape:type
assert_semantic_error(3662):
    f_rational := class<final><persistable>:
        Exact:rational
assert_semantic_error(3662):
    f_function := class<final><persistable>:
        Scale:type{_(:int):int}
assert_semantic_error(3662):
    f_weak_map := class<final><persistable>:
        Cache:weak_map(int, int)
assert_semantic_error(3662):
    marker := interface{}
    f_interface := class<final><persistable>:
        Plugin:marker
assert_semantic_error(3662):
    some_kind := class<castable>{}
    f_castable := class<final><persistable>:
        Kind:castable_subtype(some_kind)
assert_semantic_error(3662):
    some_kind := class<concrete>{}
    f_concrete := class<final><persistable>:
        Kind:concrete_subtype(some_kind)
assert_semantic_error(3662):
    f_generator := class<final><persistable>:
        Stream:generator(int)
assert_semantic_error(3662):
    plain_enum := enum:
        Solo
    f_enum := class<final><persistable>:
        Mode:plain_enum
assert_semantic_error(3662):
    plain_class := class:
        Value:int = 0
    f_class := class<final><persistable>:
        Owner:plain_class
assert_semantic_error(3662):
    plain_struct := struct:
        Value:int = 0
    f_struct := class<final><persistable>:
        Point:plain_struct
-->
<!-- 05 -->
```verse
save_slot := class<final><persistable>:
    Label:string = ""
    Scores:[]int = array{}

    # ERROR: Anything:any              - too dynamic to serialize
    # ERROR: Key:comparable            - abstract interface type
    # ERROR: Shape:type                - type values cannot be persisted
    # ERROR: Exact:rational            - not serializable
    # ERROR: Scale:type{_(:int):int}   - functions cannot be serialized
    # ERROR: Cache:weak_map(int, int)  - weak references are not persistable
    # ERROR: Plugin:marker             - interface types are abstract
    # ERROR: Kind:castable_subtype(k)  - a class, not an instance
    # ERROR: Kind:concrete_subtype(k)  - a class, not an instance
    # ERROR: Stream:generator(int)     - produced on demand, never stored
    # ERROR: Mode:plain_enum           - enum without <persistable>
    # ERROR: Owner:plain_class         - class without <persistable>
    # ERROR: Point:plain_struct        - struct without <persistable>
```

## Example

Putting the pieces together, here is a persistable struct behind a
module that reads and updates one player's saved progress. Because a
persistable type has no `var` fields, an update replaces the whole
stored value rather than assigning into it:

<!-- 06 -->
```verse
player_stats := struct<persistable>:
    Level:int = 1
    Experience:int = 0

progress_tracker := module:
    var Stats:weak_map(persistent_key, player_stats) = map{}

    # A player with nothing saved yet gets the struct's defaults
    GetStats(Key:persistent_key)<transacts>:player_stats =
        if (Existing := Stats[Key]) then Existing else player_stats{}

    AddExperience(Key:persistent_key, Points:int)<transacts><decides>:void =
        Current := GetStats(Key)
        set Stats[Key] = player_stats:
            Level := Current.Level
            Experience := Current.Experience + Points
```

## Limits on Persistent Variables

A project cannot declare persistent `weak_map` variables without bound.
The compiler counts them for each package, which in UEFN means for each
project module rather than for each Verse `module` or for the island as a
whole, and refuses the declarations once the count passes the limit. The
limit itself is not part of the language. It is a project setting that
the platform supplies when it invokes the compiler, so the number that
applies to your island is the one UEFN reports. The environment the
book's examples are compiled in sets it to four.

Two further rules steer you towards maps whose value is a class. A
package that uses its whole allowance must give at least one of its
persistent maps a class value type, and at most three persistent maps in a
package may have a value type that is not a class, however large the
allowance is. The reason is evolution. A `weak_map(player, int)` can
never hold anything but one integer per player, whereas a
`weak_map(player, player_profile)` can gain fields for as long as the
project lives, since adding a field with a default to a persistable class
is a compatible change. One map of a class with many fields is also a
better use of a small allowance than many maps of single values.

!!! note "Enforced from Fortnite 43.00"
    Before 43.00 the cap of three persistent maps with a non-class value
    was not checked. Only the overall limit applied, together with the
    rule that a package at the limit must have at least one map with a
    class value.

In the example the allowance is four. Three maps of plain values and one
of a class fit within it. Replacing the class-valued map with a fourth
map of integers is rejected, and the compiler reports the error on every
persistent variable in the package rather than on the one that tipped
the count:

<!--versetest
assert_semantic_error(3502, 3502, 3502, 3502):
    account := class<unique><allocates><computes><persistent><module_scoped_var_weak_map_key> {}
    var Wins:weak_map(account, int) = map{}
    var Losses:weak_map(account, int) = map{}
    var Nickname:weak_map(account, string) = map{}
    var Coins:weak_map(account, int) = map{}
-->
<!-- 14 -->
```verse
loadout := class<final><persistable>:
    Coins:int = 0
    Gems:int = 0

records := module:
    var Wins:weak_map(persistent_key, int) = map{}
    var Losses:weak_map(persistent_key, int) = map{}
    var Nickname:weak_map(persistent_key, string) = map{}
    var Loadouts:weak_map(persistent_key, loadout) = map{}

    # ERROR: var Coins:weak_map(persistent_key, int) = map{}
    #   in place of Loadouts: four maps and none with a class value
```

## JSON Serialization

!!! note "Unreleased Feature"
    JSON Serialization have not yet been released and is not publicly available.

Verse provides JSON serialization functions for persistable types,
enabling manual serialization and deserialization of data. While the
primary persistence mechanism uses `weak_map(player, t)` for automatic
player data, JSON serialization can be useful for debugging, data
migration, or integration with external systems.

`ToJson` converts a persistable value to a JSON string, and `FromJson`
deserializes a JSON string back to a typed value:

<!-- 15 -->
```verse
player_data := class<final><persistable>:
    Level:int = 1
    Score:int = 100

Data := player_data{Level := 5, Score := 250}
Json := Persistence.ToJson[Data]
Json = "\{\"$class_name\":\"/Verse.org/VerseTests/player_data\",\"x_Level\":5,\"x_Score\":250\}"

Restored := Persistence.FromJson[Json, player_data]
Restored.Level = 5
Restored.Score = 250
```

A serialized class instance carries one metadata field ahead of its data:

```json
{
  "$class_name": "/Verse.org/VerseTests/player_data",
  "x_Level": 5,
  "x_Score": 250
}
```

`$class_name` is the full Verse path of the object's class: the path of
the package, then any enclosing modules, then the class name. Here the
package is the one the book's examples are compiled in. Recording the
whole path is what allows a field typed as a superclass to be loaded back
as the subclass that was saved, as described under
[Inheritance Between Persistable Classes](#inheritance-between-persistable-classes).
Field names are prefixed with `x_` in the current format; an older format
used mangled names like `i___verse_0x123_FieldName`.

Earlier releases wrote two metadata fields instead of one, a
`$package_name` holding the package path and a `$class_name` holding the
class name relative to that package. Nothing writes that form any more,
but data saved in it still loads, and so does data that names no class at
all. In both cases the object is built as the class the caller asked for,
or the class the field declares:

<!--versetest
player_data := class<final><persistable>:
    Level:int = 1
    Score:int = 100
-->
<!-- 16 -->
```verse
# Saved by an earlier release
Legacy := "\{\"$package_name\":\"/SolIdeDataSources/_Verse\",\"$class_name\":\"player_data\",\"x_Level\":7\}"
Persistence.FromJson[Legacy, player_data].Level = 7

# No class name at all
Bare := "\{\"x_Level\":8\}"
Persistence.FromJson[Bare, player_data].Level = 8
```

Only class instances are labelled. Every class-typed value nested inside
another carries its own `$class_name`, including each element of an
array, because any of them might be a subclass of the declared type. A
struct carries none, since a struct has no subtypes and the field's type
already says exactly what it is:

<!-- 17 -->
```verse
coordinates := struct<persistable>:
    X:int = 0
    Y:int = 0

badge := class<final><persistable>:
    Rank:int = 0

career := class<final><persistable>:
    Home:coordinates = coordinates{}
    Best:badge = badge{}

Persistence.ToJson[career{}] =
    "\{\"$class_name\":\"/Verse.org/VerseTests/career\",\"x_Home\":\{\"x_X\":0,\"x_Y\":0\},\"x_Best\":\{\"$class_name\":\"/Verse.org/VerseTests/badge\",\"x_Rank\":0\}\}"
```

### Type-Specific Serialization

Each persistable type has its own JSON encoding:

| Field                                | JSON                                                   |
| ------------------------------------ | ------------------------------------------------------ |
| `Value:int = 42`                     | `"x_Value":42`                                         |
| `Value:?int = false`                 | `"x_Value":false`                                      |
| `Value:?int = option{42}`            | `"x_Value":{"":42}`                                    |
| `Pair:tuple(int, int) = (4, 5)`      | `"x_Pair":[4,5]`                                       |
| `Empty:tuple() = ()`                 | `"x_Empty":[]`                                         |
| `Values:[]int = array{1, 2, 3}`      | `"x_Values":[1,2,3]`                                   |
| `Lookup:[string]int = map{"a" => 1}` | `"x_Lookup":[{"k":{"":"a"},"v":{"":1}}]`               |
| `Mode:difficulty = difficulty.Easy`  | `"x_Mode":"difficulty::Easy"`                          |

A primitive becomes the corresponding JSON scalar. An `option` is
`false` when empty and an object with a single empty key when present.
Tuples and arrays become JSON arrays, a map becomes an array of
key/value pairs, and an enum becomes its qualified name as a string.

Text is written as UTF-8 exactly as it is stored, without `\u` escapes,
so a character outside ASCII costs as many bytes in the saved data as it
does in the string: three for each of the Japanese characters below.

<!-- 18 -->
```verse
note := class<final><persistable>:
    Text:string = ""

Ascii := Persistence.ToJson[note{Text := "abc"}]
Kanji := Persistence.ToJson[note{Text := "日本語"}]
Kanji.Length - Ascii.Length = 6
Persistence.FromJson[Kanji, note].Text = "日本語"
```

### Default Value Handling

When deserializing, missing fields are automatically filled with their default values:

<!-- 08 -->
```verse
versioned_data := class<final><persistable>:
    Version:int = 1
    NewField:int = 0

# Old JSON, written before NewField existed, carries no x_NewField
OldJson := "\{\"x_Version\":1\}"

Data := Persistence.FromJson[OldJson, versioned_data]
Data.Version = 1
Data.NewField = 0   # filled in from the field's default
```

This enables forward-compatible schema evolution - new fields with
defaults can be added without breaking old saved data.

The default is used only when a field is absent. A field that is present
but whose value does not have the shape its type is written in does not
fall back to the default: the whole load fails. `FromJson` is a
`<decides>` function, so the failure is an ordinary Verse failure that
the caller must handle. A tuple with too few or too many elements, an
array nested one level too deep, an option that is neither `false` nor an
object with a single empty key, and an enum value the enum does not have
are all rejected this way:

<!-- 19 -->
```verse
mood := enum<persistable>:
    Calm
    Angry

snapshot := class<final><persistable>:
    Position:tuple(int, int) = (0, 0)
    Scores:[]int = array{}
    Bonus:?int = false
    Mood:mood = mood.Calm

# Well-formed values load, and absent fields take their defaults
Good := Persistence.FromJson["\{\"x_Position\":[3,4]\}", snapshot]
Good.Position(1) = 4
Good.Scores.Length = 0

# A malformed value fails the whole load rather than taking the default
not Persistence.FromJson["\{\"x_Position\":[3]\}", snapshot]        # too few elements
not Persistence.FromJson["\{\"x_Position\":[3,4,5]\}", snapshot]    # too many
not Persistence.FromJson["\{\"x_Scores\":[[1],[2]]\}", snapshot]    # nested too deep
not Persistence.FromJson["\{\"x_Bonus\":true\}", snapshot]          # not an option
not Persistence.FromJson["\{\"x_Mood\":\"mood::Sleepy\"\}", snapshot]  # no such value
```

This is the reason a persisted tuple cannot gain an element: every value
saved under the old type has one element too few for the new one, and
none of them would load.

### Block Clauses During Deserialization

Block clauses do not execute when deserializing from JSON:

<!-- 09 -->
```verse
audited := class<final><persistable>:
    Value:int = 0
    block:
        Print("constructed")

# Normal construction runs the block clause
Instance := audited{Value := 1}

# Deserialization does not: nothing is printed here
Loaded := Persistence.FromJson["\{\"x_Value\":2\}", audited]
Loaded.Value = 2
```

Block clauses are only executed during normal construction, not during
deserialization. This means initialization logic in blocks will not run
for loaded data.

### Integer Range Limitations

Verse protects against integer overflow during serialization. Integers
that exceed the safe serialization range cause runtime errors, so a
field holding a value produced by arbitrary-precision arithmetic can
serialize correctly in testing and fail in the field.

This prevents silent precision loss that could occur with
floating-point representation of large integers.

## Best Practices

- Design your persistable types carefully for schema stability, as
they cannot be easily changed after publication. Consider versioning
strategies for future updates.

- For data that will not need inheritance or complex behavior, prefer
persistable structs over classes. When variants of a record do share
structure, persistable classes can now express that with inheritance,
at the price of freezing the hierarchy once it is published.

- Prefer one persistent map whose value is a class over several maps of
single values. The number of persistent maps in a package is limited, and
a class can gain fields later where an `int` cannot.

- Keep bulky data out of arrays of classes. Every class instance in saved
data repeats its `$class_name` and the name of each of its fields, so an
array of small objects is mostly labels. One object holding parallel
arrays stores each name once.

- Always check if data exists for a player before accessing it, and
provide appropriate defaults for missing data.

- When updating persistent data, create new instances rather than
trying to modify existing ones (Verse uses immutable data structures),
which makes every update atomic.

- Persistent data is loaded for all players when they join, so be
mindful of the memory used by the amount of data stored per player.
