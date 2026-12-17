# Verse Code Evolution and Compatibility

Verse is designed so that published code keeps working. Because code in a persistent, shared world may be depended on long after it was written, the language enforces backward compatibility rather than leaving it to convention: the compiler rejects changes that would break existing users.

Three ideas shape the rules that follow. Avoid inheriting features from older languages that would be hard to keep stable. Treat persistence and compatibility as primary constraints rather than later concerns. Verify as much as possible at compile time, so incompatibilities surface before publication rather than after.

## The Nature of Code Publication

When developers publish code to the Verse metaverse, they enter into a social contract with all future users of that code. This contract is more than just a convention—it is enforced by the language itself. Consider what happens when you publish a simple value from a module:

<!-- 01 -->
```verse
game_api := module:
    Thing<public>:int = 777
```
<!--versetest
game_api.Thing = 777
-->

This seemingly straightforward declaration carries profound implications. By marking `Thing` as public, you are making a commitment that extends indefinitely into the future. An access specifier is only meaningful on a definition that something outside can reach, which is why the value sits at module scope rather than inside a function. Users can depend on `Thing` always existing and always being an integer. While you retain the freedom to change its actual value, the existence and type of `Thing` become permanent fixtures in the metaverse's landscape.

This permanence extends beyond simple values to encompass the entire structure of published code. Persistable structs, once published to an island, become immutable schemas that cannot be altered. Closed enums remain closed forever, unable to accept new values after publication. A class published without `<final>` stays open forever, because another package may already have subclassed it, and a published persistable class keeps its superclass for as long as saved data names it.

The publication model distinguishes between two contexts: the live metaverse and islands. In the envisioned live metaverse, publishing an update that attempts to change an immutable variable's value has no effect—the variable already exists with its original value. However, in the current island-based implementation, new instances of an island will adopt the updated value, providing a practical migration path while maintaining conceptual consistency.

## The Architecture of Backward Compatibility

Backward compatibility in Verse goes beyond simple syntactic preservation—it encompasses semantic guarantees about how code behaves. The language enforces these guarantees through multiple mechanisms that work together to create a robust compatibility framework.

Function effects exemplify this approach. When a function is published with specific effects like `<reads>`, indicating it may read mutable heap data, this becomes part of its contract. Future versions of the function can have fewer effects—evolving from `<reads>` to `<computes>`—but never more. This restriction ensures that code depending on the function's effect profile continues to work correctly, as the function only becomes more pure, never less.

Type evolution follows similar principles. Types can become more specific over time, such as changing from `rational` to `int`, as this represents a refinement rather than a fundamental change. Structures must maintain all existing fields, though new fields can be added. Classes marked with `<final_super>` commit to their inheritance hierarchy permanently, ensuring that code relying on specific inheritance relationships remains valid.

The enforcement of these rules happens at publication time, not just at compile time. Verse actively prevents developers from publishing updates that would violate compatibility guarantees, turning what might be runtime failures in other systems into publication-time errors that must be resolved before code can be deployed.

## Managing Breaking Changes

Despite the strong emphasis on compatibility, Verse recognizes that some breaking changes are occasionally necessary. The language provides two mechanisms for managing such changes: a deprecation system for gradual migration and special privileges for essential breaking changes.

The deprecation system operates as a multi-phase process that gives developers ample time to adapt. When code patterns become deprecated, they first generate warnings rather than errors. These warnings appear when saving code, alerting developers to practices that will not be supported in future versions. The code continues to compile and run, allowing projects to function while migration plans are developed. Only when developers explicitly upgrade to a new language version do deprecations become errors, and even then, the option to remain on older versions provides an escape hatch.

Version 1 introduced several significant deprecations that illustrate this process. The prohibition of failure in set expressions, which previously allowed with warnings, now requires explicit handling of failable expressions. Mixed separator syntax, which created implicit blocks and confusing scoping rules, must now use consistent separation. The introduction of local qualifiers provides a new tool for disambiguating identifiers while deprecating the use of 'local' as a regular identifier name.

For truly exceptional circumstances, Epic Games and potentially other future authorities retain "superpowers" to make breaking changes outside the normal compatibility framework. These powers include the ability to delete published entities, change types in non-backward-compatible ways, and rewrite modules for legal or safety reasons. These capabilities acknowledge that being good stewards of the metaverse namespace sometimes requires violating the usual compatibility rules, though such actions should remain rare and justified by compelling reasons.

## Catalog of Compatibility Rules

When you publish code in Verse, many aspects of your definitions become permanent commitments. Understanding exactly what can and cannot change is essential for designing APIs that can evolve gracefully. This catalog documents both the changes that Verse prohibits and the changes it allows to ensure backward compatibility.

The rules follow a general principle: changes that make types more specific (narrowing), add new capabilities, or relax restrictions are often allowed, while changes that make types more general (widening), remove capabilities, or impose new restrictions are typically forbidden. However, the rules vary significantly between final/non-instance members and non-final instance members, with the latter having much stricter requirements.

### Definitions

- **Cannot remove public definitions.** Once a public variable, function, class, or other definition is published, it must remain available. Removing it would break any code that depends on it.
- **Cannot change the kind of a definition.** A class cannot become a struct, interface, enum, or function. A function cannot become a class or type alias. These fundamental changes alter how code interacts with your definitions.
- **Cannot rename definitions.** Renaming is equivalent to deletion plus addition, which breaks existing references.

### Enums

- **Cannot add or remove enumerators from closed enums.** Closed enums (the default) commit to a fixed set of values forever. Code can exhaustively match all cases without a wildcard, so adding cases would break such matches.
- **Closed enums cannot become open.** An enum published as closed cannot become open. This affects whether exhaustive matching is possible.
- **Cannot reorder the enumerators of a closed enum.** The order of a closed enum's values is part of the public contract. Open enums may be reordered.
- **Cannot rename enumerators.** Each enumerator name is a permanent identifier.
- **Open enums can add new enumerators.** This is the main evolution path for enums—open enums trade the guarantee of exhaustive matching for the ability to grow.

### Unions

!!! note "Unreleased Feature"
    Unions have not yet been released and are not publicly available.

Unions follow the rules for enums, applied to variants. The full table, including the rules for payload types, is in [Union Evolution](09_structs_enums.md#union-evolution).

- **Cannot add variants to closed unions.** As with closed enums, code can match every variant without a wildcard, so adding one would break such matches.
- **Cannot remove or rename variants of any union.** Each variant name is a permanent identifier, and renaming is a removal plus an addition.
- **Cannot reorder the variants of a closed union.** Open unions may be reordered.
- **Cannot change a closed union's payload types.** Changing an open union's payload type is currently accepted by the compiler, but it breaks existing `case` arms and persisted values, so avoid it.
- **Closed unions cannot become open.** Open unions can become closed.
- **Open unions can add new variants.** Open unions trade exhaustive matching for the ability to grow, so every `case` over them needs a fallback.

### Classes and Inheritance

#### Class Specifiers

A class's finality, uniqueness, and abstractness can each change in one direction only, and the permitted direction differs from one to the next. Concreteness is the exception, and can change either way:

- **Can make final class non-final.** Removing the `<final>` specifier only permits something that was forbidden before. No published code can have subclassed a final class, so opening it breaks nobody.
- **Cannot make non-final class final.** Once a class has been published without `<final>`, another package may already inherit from it, and sealing the class would leave that subclass without a legal parent.
- **Can make non-unique class unique.** Adding the `<unique>` specifier enables identity-based equality, which does not break existing code.
- **Cannot make unique class non-unique.** Removing `<unique>` would change the equality semantics from identity to undefined, breaking code that relies on identity comparison.
- **Can make abstract class non-abstract.** Allowing instantiation of a previously abstract class is a safe expansion of capabilities.
- **Cannot make non-abstract class abstract.** Preventing instantiation of a previously concrete class breaks code that creates instances.
- **Can add or remove `<concrete>`.** The specifier is a check on the one class that carries it, namely that every field has a default so the class can be constructed as `c{}`. It makes no promise about subclasses, which may add fields without defaults and simply are not concrete themselves, so adding or removing it is allowed on final and non-final classes alike.

Dropping `<concrete>` does not put existing `c{}` expressions at risk, because that guarantee is carried by the fields rather than by the specifier: a published field cannot lose its default, and a new field must come with one (see [Fields and Data Members](#fields-and-data-members)).

The direction of the `<final>` rule is easy to get backwards, because sealing a class feels like the cautious change. Here `potion` was published final and `scroll` was published open, and the update tries to swap them:

<!--versetest
assert_valid:
    vpackage(P0,/Verse.org/VerseTests/Module,?Role:=GeneralCompatConstraint,?Scope:=InternalUser):
        snippet:
            potion<public> := class<final>{}
            scroll<public> := class{}
    vpackage(P1,/Verse.org/VerseTests/Module,?Role:=Source,?Scope:=InternalUser):
        snippet:
            potion<public> := class{}
            scroll<public> := class{}
assert_semantic_error(3648):
    vpackage(P0,/Verse.org/VerseTests/Module,?Role:=GeneralCompatConstraint,?Scope:=InternalUser):
        snippet:
            potion<public> := class<final>{}
            scroll<public> := class{}
    vpackage(P1,/Verse.org/VerseTests/Module,?Role:=Source,?Scope:=InternalUser):
        snippet:
            potion<public> := class{}
            scroll<public> := class<final>{}
assert_valid:
    vpackage(P0,/Verse.org/VerseTests/Module,?Role:=GeneralCompatConstraint,?Scope:=InternalUser):
        snippet:
            shield<public> := class<concrete>{}
            helmet<public> := class{}
    vpackage(P1,/Verse.org/VerseTests/Module,?Role:=Source,?Scope:=InternalUser):
        snippet:
            shield<public> := class{}
            helmet<public> := class<concrete>{}
assert_semantic_error(3648):
    vpackage(P0,/Verse.org/VerseTests/Module,?Role:=GeneralCompatConstraint,?Scope:=InternalUser):
        snippet:
            shield<public> := class<concrete>{Armor<public>:int = 0}
    vpackage(P1,/Verse.org/VerseTests/Module,?Role:=Source,?Scope:=InternalUser):
        snippet:
            shield<public> := class{Armor<public>:int}
<#
-->
<!-- 03 -->
```verse
# Published
potion<public> := class<final>{}
scroll<public> := class{}

# Update
potion<public> := class{}          # allowed: nothing could have subclassed potion
scroll<public> := class<final>{}   # ERROR 3648: scroll may already have subclasses
```
<!-- #> -->

#### Inheritance Changes

- **Can add inheritance to non-abstract classes.** Adding a parent class or interface extends capabilities without breaking existing functionality.
- **Cannot remove or change inheritance from non-abstract classes.** Removing a parent breaks code that depends on the inheritance relationship.
- **Cannot add, remove, or change inheritance on abstract classes.** Abstract class hierarchies must remain fixed to prevent conflicts and maintain subtype relationships.
- **Cannot add, remove, or change inheritance on interfaces.** Interface hierarchies must remain stable for the same reasons.

#### Special Attributes

- **Can add or remove the `<castable>` attribute.** The attribute no longer decides which classes can be the target of a dynamic cast or satisfy `castable_subtype`, as [Castable](10_classes_interfaces.md#castable) explains, so its presence is not part of a class's or an interface's published contract and it can be added or removed freely.
- **Cannot remove `<final_super>` once added.** Derived types marked with `<final_super>` must continue inheriting from the same parent to maintain the type hierarchy that `GetCastableFinalSuperClass` depends on.
- **Derived types with `<final_super>` must remain derived from the same parent.** Changing the parent type would break runtime type queries.

#### Special Transformations

- **Can change final class with no inheritance to struct.** This is a safe transformation since both are value-like and the class cannot have subclasses.
- **Can potentially change abstract class with no class inheritance to interface.** This transformation maintains the same contract, but the compiler does not yet accept it.

### Structs

- **Cannot add any fields to structs.** Structs are immutable value types with a fixed memory layout. Adding fields would change this layout and break binary compatibility.
- **Cannot change between class and struct.** These are fundamentally different types with different semantics—classes are references, structs are values.

### Fields and Data Members

#### Adding and Removing Fields

- **Can add fields with default values to classes.** New fields with defaults do not break existing construction code since the defaults are used automatically.
- **Cannot add fields without default values to classes.** Existing code that constructs instances would break since it does not provide values for the new fields.
- **Cannot remove fields from classes or structs.** All published fields must remain available since code may reference them.

Structs are stricter still: as noted above, they admit no new fields at all.

#### Field Mutability

- **Can change final instance field to non-final.** Allowing mutation where it was previously prohibited is a safe expansion of capabilities.
- **Cannot change non-final instance field to final.** Once code depends on being able to mutate a field, making it immutable breaks that code.

#### Field Type Changes

For **final or non-instance data** (fields that can't be overridden):
- **Can narrow the type (make more specific).** For example, changing from `any` to `int` strengthens the guarantee about what values the field holds.
- **Cannot widen the type (make more general).** For example, changing from `int` to `any` violates the guarantee that callers could read a specific type.

For **non-final instance data** (fields that can be overridden in subclasses):
- **Cannot narrow or widen the type.** These must maintain their exact type to prevent breaking overrides in subclasses or calling code.

#### Default Initializers

- **Can add a default initializer to a class field.** This makes construction easier without breaking existing code.
- **Cannot remove a default initializer from a class field.** Removing a default breaks construction code that relied on it.

#### Overrides

- **Can add an override to a field.** Providing a more specific implementation in a subclass is allowed.
- **Can remove an override if it didn't narrow the type.** If the override maintained the same type, removing it is safe.

### Functions and Methods

Function signature changes follow different rules depending on whether the function is **final/non-instance** (can't be overridden) or a **non-final instance method** (can be overridden). The rules reflect fundamental principles of type safety: functions can become more flexible about what they accept (contravariance) and more specific about what they return (covariance), but only when overriding is not involved.

#### Overload Management

- **Cannot remove function overloads.** Each published function signature must remain available since code may call it.
- **Function overloads are matched by signature.** When checking compatibility, functions with the same parameters are compared to ensure compatible types and effects.

#### Return Types (Covariance)

For **final or non-instance functions** (module functions, static methods, final methods):
- **Can narrow the return type (make more specific).** Changing from `any` to `int` means the function now guarantees a more specific return value, which is always safe for callers.
- **Cannot widen the return type (make more general).** Changing from `int` to `any` means the function might return different types, breaking code that expects an integer.

For **non-final instance methods** (overridable methods):
- **Cannot narrow or widen the return type.** These must maintain their exact return type to ensure subclass overrides remain compatible.

#### Parameter Types (Contravariance)

For **final or non-instance functions**:
- **Can widen parameter types (make more general).** Changing from `int` to `any` means the function accepts more inputs, which never breaks existing calls with integers.
- **Cannot narrow parameter types (make more specific).** Changing from `any` to `int` means the function rejects some previously valid arguments.
- **Can relax type parameter constraints.** Changing from `t:subtype(comparable)` to `t:type` allows more type arguments.
- **Cannot strengthen type parameter constraints.** The reverse change restricts valid type arguments.

For **non-final instance methods**:
- **Cannot narrow or widen parameter types.** These must maintain their exact parameter types to ensure subclass overrides and calls remain compatible.

#### Optional Parameters

- **Can add optional named parameters with defaults.** This does not break existing calls since the parameters are optional.
- **Can change default values of optional parameters.** New callers get the new defaults while existing compiled code continues using the values it was compiled with.

#### Effects (Covariance)

For **final or non-instance functions**:
- **Can narrow effects (reduce).** Changing from `<transacts>` to `<reads>` to `<computes>` makes the function more pure, which is always safe since code expecting more effects can handle fewer.
- **Cannot widen effects (increase).** Changing from `<computes>` to `<reads>` violates the contract that the function has limited effects.

For **non-final instance methods**:
- **Cannot narrow or widen effects.** These must maintain their exact effects to ensure overrides work correctly.

#### Conversions Between Callable Forms

- **Cannot convert between normal functions and constructors.** These are fundamentally different callable entities with different calling conventions.
- **Cannot convert between functions and parametric types.** A function cannot become a type parameter or vice versa, since these are fundamentally different constructs.

#### Function Body

- **Cannot change the body of transparent functions.** Verification of callers might depend on the function body of transparent functions, so changes could break callers.
- **Cannot change the body of opaque functions without the `<reads>` effect.** A function without `<reads>` guarantees referential transparency — the same inputs always produce the same outputs. Although the body is not visible to callers, the compiler cannot verify that a modified body preserves this mapping for all inputs, so it conservatively forbids body changes to ensure that `NonReadsFunction() = NonReadsFunction()` holds across versions.
- **Can change the body of opaque functions that have the `<reads>` effect.** Code evolution can be observed by the `<reads>` effect.

#### Understanding Variance

The asymmetry in these rules reflects *variance* in type theory. Parameters are contravariant, so accepting more general types (widening) is safe. Returns are covariant, so returning more specific types (narrowing) is safe. Effects are covariant too, so having fewer effects is safe.

These rules only apply to final/non-instance functions because overridable methods must maintain exact signatures to preserve the Liskov Substitution Principle—any subclass override must be callable wherever the base method is called.

### Access Specifiers

Increasing accessibility is allowed. You can increase the accessibility of definitions: making a private definition public, or protected to public, expands access without breaking existing code. You can equally make constructors more accessible, since allowing more code to construct instances is a safe capability expansion.

Reducing accessibility is forbidden. You cannot reduce the accessibility of definitions, because making a public definition protected, internal, or private breaks all external code using it, and making a protected definition private breaks subclass access. Nor can you make constructors less accessible: a class constructor that was public cannot become private or protected.

### Persistable Types

Persistable types require stricter compatibility rules because they define the format of saved player data that must remain loadable indefinitely. Changes to persistable types risk corrupting or losing saved data.

#### Persistable Attribute Changes

- **Can add the `<persistable>` attribute after publication.** A class or struct that already meets the requirements for persistable types can be marked later. Nothing has been saved under the type yet, so there is no stored data to disagree with.
- **Can remove the `<persistable>` attribute from a struct or from a class with no persistable superclass.** The compatibility check itself does not object, because the only places such a type can be saved are fields and persistent variables declared with that type, and those are checked on their own account: a persistable class cannot keep a field whose type has stopped being persistable, and a persistent `weak_map` cannot keep it as its value type. Removing the attribute therefore only succeeds once nothing saves the type any more.
- **Cannot remove the `<persistable>` attribute from a subclass of a persistable class.** Every subclass of a persistable class must itself be persistable, and saved data held in a field typed as the superclass may name the subclass.

<!--versetest
assert_valid:
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            badge<public> := class<final>:
                Rank<public>:int = 0
            stamp<public> := struct<persistable> {}
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            badge<public> := class<final><persistable>:
                Rank<public>:int = 0
            stamp<public> := struct {}
assert_valid:
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            badge<public> := class<final><persistable>:
                Rank<public>:int = 0
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            badge<public> := class<final>:
                Rank<public>:int = 0
assert_semantic_error(3662):
    badge := class<final>:
        Rank:int = 0
    trophy_case := class<final><persistable>:
        Best:badge = badge{}
assert_semantic_error(3502):
    Progress := module:
        account := class<persistent><module_scoped_var_weak_map_key><unique> {}
        badge := class<final>{}
        var Best:weak_map(account, badge) = map{}
assert_semantic_error(3709, 3648):
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            badge<public> := class<persistable>:
                Rank<public>:int = 0
            gold_badge<public> := class<persistable>(badge) {}
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            badge<public> := class<persistable>:
                Rank<public>:int = 0
            gold_badge<public> := class(badge) {}
<#
-->
<!-- 04 -->
```verse
# Published
badge<public> := class<persistable>:
    Rank<public>:int = 0
gold_badge<public> := class<persistable>(badge) {}

# Update
gold_badge<public> := class(badge) {}   # ERROR 3709, 3648: a subclass must stay persistable
```
<!-- #> -->

#### Persistable Class Fields

- **Can add fields with default values to persistable classes.** Saved data without the new field will load successfully using the default.
- **Cannot add fields without defaults to persistable classes.** Old saved data wouldn't have values for these fields.
- **Cannot remove any fields from persistable classes.** Saved data may contain these field values and must be able to load them.

#### Persistable Class Hierarchies

A persistable class may inherit from another persistable class, as described in [Inheritance Between Persistable Classes](17_persistable.md#inheritance-between-persistable-classes). Saved data names the class of each object it holds, and a value stored through a field typed as the superclass is loaded back as the subclass it was saved as. The hierarchy is therefore part of the saved format, and it is frozen more tightly than the hierarchy of an ordinary class.

- **Cannot add, remove, or change the superclass of a published persistable class.** An ordinary non-abstract class may gain a parent after publication. A persistable one may not, because its place in the hierarchy decides which fields its saved objects carry and which fields may hold them.
- **Cannot make a published persistable class abstract.** Saved data may already contain instances of the class, and an abstract class cannot be built when that data is loaded. The opposite change, abstract to non-abstract, is allowed.
- **Can make a final persistable class non-final.** This is the ordinary `<final>` rule, and it is what lets a class published before subclassing was available grow subclasses later.
- **Can add new persistable subclasses.** Old saved data never names them, and a field typed as the superclass accepts them from then on.
- **Cannot remove a published persistable subclass.** Saved data held by a field of the superclass's type may name it.
- **Cannot move a field between a subclass and its superclass.** The compatibility check compares each class with its own published definition, so the field counts as removed from the class that lost it.
- **Can add an override that changes a default, but not one that narrows the type.** Once a subclass is published, its saved instances hold values of the inherited field's published type, so a new override in that subclass may supply a different default and nothing more. A subclass that has not been published yet has no saved instances and may narrow freely.

<!--versetest
assert_semantic_error(3648):
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            item<public> := class<persistable>:
                Weight<public>:int = 1
            weapon<public> := class<persistable> {}
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            item<public> := class<persistable>:
                Weight<public>:int = 1
            weapon<public> := class<persistable>(item) {}
assert_semantic_error(3648):
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            item<public> := class<persistable>:
                Weight<public>:int = 1
            weapon<public> := class<persistable>(item) {}
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            item<public> := class<persistable>:
                Weight<public>:int = 1
            weapon<public> := class<persistable> {}
assert_semantic_error(3648):
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            item<public> := class<persistable>:
                Weight<public>:int = 1
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            item<public> := class<abstract><persistable>:
                Weight<public>:int = 1
assert_valid:
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            item<public> := class<final><persistable>:
                Weight<public>:int = 1
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            item<public> := class<persistable>:
                Weight<public>:int = 1
            weapon<public> := class<persistable>(item):
                Weight<override>:type{_X:int where 0 <= _X, _X <= 10} = 5
assert_semantic_error(3643):
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            item<public> := class<persistable>:
                Weight<public>:int = 1
            weapon<public> := class<persistable>(item) {}
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            item<public> := class<persistable>:
                Weight<public>:int = 1
assert_semantic_error(3643):
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            item<public> := class<persistable>:
                Weight<public>:int = 1
            weapon<public> := class<persistable>(item):
                Damage<public>:int = 0
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            item<public> := class<persistable>:
                Weight<public>:int = 1
                Damage<public>:int = 0
            weapon<public> := class<persistable>(item) {}
assert_valid:
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            item<public> := class<persistable>:
                Weight<public>:int = 1
            weapon<public> := class<persistable>(item) {}
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            item<public> := class<persistable>:
                Weight<public>:int = 1
            weapon<public> := class<persistable>(item):
                Weight<override>:int = 5
assert_semantic_error(3645):
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            item<public> := class<persistable>:
                Weight<public>:int = 1
            weapon<public> := class<persistable>(item) {}
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            item<public> := class<persistable>:
                Weight<public>:int = 1
            weapon<public> := class<persistable>(item):
                Weight<override>:type{_X:int where 0 <= _X, _X <= 10} = 5
<#
-->
<!-- 05 -->
```verse
# Published
item<public> := class<persistable>:
    Weight<public>:int = 1
weapon<public> := class<persistable>(item) {}

# Update: a new override in the published subclass
weapon<public> := class<persistable>(item):
    Weight<override>:int = 5    # allowed: only the default changes

weapon<public> := class<persistable>(item):
    # ERROR 3645: saved weapons may hold a Weight outside this range
    Weight<override>:type{_X:int where 0 <= _X, _X <= 10} = 5
```
<!-- #> -->

#### Persistable Field Types

The type of a saved field is fixed along with the field, with one family of exceptions. `void`, which is persistable only as the element of a container, and the empty tuple `tuple()` are the same type as far as saved data is concerned, so a field may move between `[int]void` and `[int]tuple()`. Moving to any other element type, `logic` included, is a change of type like any other.

<!--versetest
assert_valid:
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            visited := class<persistable><final>:
                Rooms:[int]void = map{}
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            visited := class<persistable><final>:
                Rooms:[int]tuple() = map{}
assert_semantic_error(3645):
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            visited := class<persistable><final>:
                Rooms:[int]void = map{}
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            visited := class<persistable><final>:
                Rooms:[int]logic = map{}
<#
-->
<!-- 06 -->
```verse
# Published
visited := class<persistable><final>:
    Rooms:[int]void = map{}

# Update
visited := class<persistable><final>:
    Rooms:[int]tuple() = map{}   # allowed: void and tuple() are interchangeable

visited := class<persistable><final>:
    Rooms:[int]logic = map{}     # ERROR 3645: a different element type
```
<!-- #> -->

#### Persistable Struct Fields

- **Cannot add any fields to persistable structs.** Structs have fixed layouts and saved data expects the exact structure.
- **Cannot remove any fields from persistable structs.** All fields in saved data must be loadable.

#### Persistable Enum Changes

For **closed persistable enums**:
- **Cannot add enumerators.** Case statements may exhaustively match all values, and saved data deserialization depends on the fixed set.
- **Cannot remove enumerators.** Saved data may contain removed values, making it unloadable.

For **open persistable enums**:
- **Can add new enumerators.** Open enums are designed to grow, and the persistence system handles unknown values.
- **Cannot remove enumerators.** Saved data may still reference removed values.

#### Type Lifecycle

- **Can add new persistable types.** Publishing new types for data persistence is always allowed.
- **Cannot remove persistable types once published.** They must remain available to deserialize old saved data.
- **Cannot change the structure of persistable types.** Field types, inheritance relationships, and other structural changes break deserialization.

#### Module and Type Aliases

- **Can add module or type aliases to persistable types.** This provides additional ways to reference existing types without changing them.
- **Can remove module or type aliases to persistable types.** Removing an alias does not affect the underlying type's persistence.
- **Module aliases must reference the same path.** Changing the target breaks all code using the alias.
- **Type aliases must reference the same type.** Changing the aliased type breaks all code using the alias.

Non-persistable changes are unconstrained. You can freely add or remove non-persistable types, because types without `<persistable>` do not affect saved data and can be added or removed as needed.

#### Persistent Variables

Verse supports persistent variables that maintain values across sessions, but only in one shape: a persistent variable is a module-scoped `var` whose type is a `weak_map` keyed by a session or a player. A module-scoped `var` of any other type is rejected outright — the compiler asks for a "`session` or `player` key type" — and even a `weak_map` may only be read or written one key at a time. The example below uses `persistent_key`, the key type available outside a Fortnite island.

<!--versetest
assert_semantic_error(3502):
    m18 := module:
        var Score:int = 0
-->
<!-- 02 -->
```verse
progress := module:
    var Levels:weak_map(persistent_key, int) = map{}
```

Within that shape, the same add-but-never-remove discipline applies:

- **Can add new persistent variables.** New variables are initialized with their default values. The number of persistent variables whose value type is not a class is capped for each package, as described under [Limits on Persistent Variables](17_persistable.md#limits-on-persistent-variables), so an addition can still be refused on that account.
- **Cannot remove persistent variables.** The metaverse expects these variables to exist persistently.
- **Cannot change persistent variable types.** Saved values must match the expected type.
- **Non-persistent variables can be freely changed.** Local or instance variables do not persist and can be modified.

The rule against changing a persistent variable's type is stricter than it may sound, because it covers the shape of the value as well as its content. A value type may not be wrapped in a container or an option, unwrapped from one, or nested one level deeper or shallower, even when every element would still have the type that was saved. Nor may a tuple be exchanged for an array. This last case is worth noticing because the saved JSON writes a tuple and an array the same way, so the data would look loadable. The compiler compares the declared types, not the bytes.

<!--versetest
assert_semantic_error(3645):
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            Progress := module:
                account := class<persistent><module_scoped_var_weak_map_key><unique> {}
                var Best:weak_map(account, tuple(int, int)) = map{}
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            Progress := module:
                account := class<persistent><module_scoped_var_weak_map_key><unique> {}
                var Best:weak_map(account, []int) = map{}
assert_semantic_error(3645):
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            Progress := module:
                account := class<persistent><module_scoped_var_weak_map_key><unique> {}
                var Level:weak_map(account, int) = map{}
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            Progress := module:
                account := class<persistent><module_scoped_var_weak_map_key><unique> {}
                var Level:weak_map(account, ?int) = map{}
assert_semantic_error(3645):
    vpackage(P0,/Verse.org/VerseTests/Module, ?Role:=PersistenceCompatConstraint, ?Scope:=InternalUser):
        snippet:
            Progress := module:
                account := class<persistent><module_scoped_var_weak_map_key><unique> {}
                var Level:weak_map(account, int) = map{}
    vpackage(P1,/Verse.org/VerseTests/Module, ?Role:=Source, ?Scope:=InternalUser):
        snippet:
            Progress := module:
                account := class<persistent><module_scoped_var_weak_map_key><unique> {}
                var Level:weak_map(account, []int) = map{}
<#
-->
<!-- 07 -->
```verse
# Published
var Best:weak_map(account, tuple(int, int)) = map{}
var Level:weak_map(account, int) = map{}

# Update: each of these is ERROR 3645
var Best:weak_map(account, []int) = map{}    # a tuple is not an array
var Level:weak_map(account, ?int) = map{}    # wrapped in an option
var Level:weak_map(account, []int) = map{}   # wrapped in a container
```
<!-- #> -->

### Parametric Types

Parametric types (generic types with type parameters) have additional compatibility considerations.

#### Type Parameter Constraints

- **Can widen type parameter constraints in parametric type domains.** Making constraints more permissive (e.g., from `t:subtype(comparable)` to `t:type`) allows more type arguments.
- **Cannot narrow type parameter constraints.** Restricting valid type arguments breaks existing code using the parametric type.
- **Type parameters are treated as rigid when checking functions inside parametric types.** This ensures type safety within the generic context.

A parametric type and an ordinary one are also not interconvertible. You cannot convert between parametric and non-parametric forms: a parametric type cannot lose its type parameters, and a regular type cannot gain them.

#### Variance

- **Variance is inferred from usage, not declared.** How type parameters are used (in input positions, output positions, or both) determines their variance.
- **Cannot change inferred variance.** Once a type parameter's usage pattern is published, it establishes a variance contract that must be maintained.

### Summary

This catalog represents the core compatibility guarantees that Verse enforces. While these restrictions may seem extensive, they ensure that published code remains a stable foundation for the metaverse ecosystem.

Seven principles are worth remembering. Additions are usually safe: new optional fields, new overloads, new enumerators in open enums. Removals are usually forbidden, because removing public definitions breaks dependent code. Narrowing is often safe, as with more specific return types and fewer effects. Widening is selectively safe, as with more general parameter types (contravariance). Final and non-instance members are the more flexible of the two kinds, since they can evolve types and effects, while non-final instance members are rigid and must maintain exact signatures. Persistable types are strictest of all, because saved data imposes permanent constraints.

The key to working within these constraints is thoughtful initial design—choosing the right visibility, finality, effects, and type properties from the start. Consider future evolution needs when making these irreversible decisions.

## Design Philosophy for Longevity

Creating code that remains viable across extended timescales requires a different approach to software design. Developers must think beyond immediate functionality to consider how their code will evolve and interact with future systems. This forward-thinking approach influences every aspect of development, from initial design to ongoing maintenance.

Schema planning becomes critical when working with persistable types. Since these cannot be changed after publication, developers must carefully consider not just current requirements but potential future needs. This might mean including optional fields that are not immediately necessary or choosing open enums over closed ones when future expansion seems likely. The cost of getting these decisions wrong—being locked into inflexible schemas—encourages thorough upfront design.

Effect specification offers an interesting trade-off. While Verse allows and sometimes encourages over-specification of effects, marking a function as having effects it does not currently use, this provides flexibility for future implementation changes. A function marked as `<reads>` can later be optimized to `<computes>` without breaking compatibility, but the reverse is not true. This asymmetry encourages conservative effect declarations that leave room for future modifications.

The choice between open and closed constructs represents another long-term decision. Open enums allow new values to be added after publication, providing extensibility at the cost of preventing exhaustive pattern matching. Closed enums offer the opposite trade-off. Understanding when flexibility or completeness is more valuable requires thinking about how the code will be used not just today, but years into the future.
