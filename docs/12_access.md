# Access Specifiers

An access specifier controls where a definition can be referenced
from. Verse has five levels, plus one reserved for Epic-authored code.

The choice matters most for code you publish: making something
`<public>` is a commitment you cannot easily withdraw, because other
people's code may come to depend on it.

| Specifier | Visibility | Usage |
|-----------|------------|-------|
| `<public>` | Universally accessible | Members intended for external use |
| `<internal>` | Only within the module (default) | Module-private implementation |
| `<private>` | Only in immediate enclosing scope | Local to class/struct |
| `<protected>` | Current class and subtypes | Inheritance hierarchies |
| `<scoped>` | Current scope and enclosing scopes | Special use cases |
| `<epic_internal>` | Scopes with the /Verse.org, /UnrealEngine.com, and /Fortnite.com domains | `<epic_internal>` is only usable by Epic-authored code |

## Public

The `<public>` specifier represents the broadest level of access,
making an identifier universally accessible from any code that can
reference the containing module or type. When you mark something as
public, you are making a strong commitment about its availability and
stability:

<!--versetest
assert_semantic_error(3593, 3593):
    Game2 := module:
        PlayerManager2 := module:
            MaxPlayers2<public>:int = 100
    Outside2():int = Game2.PlayerManager2.MaxPlayers2
-->
<!-- 01 -->
```verse
Game := module:
    # Public reaches out of Game; without it PlayerManager would be
    # internal and unnameable from here
    PlayerManager<public> := module:
        MaxPlayers<public>:int = 100

        player<public> := class:
            Name<public>:string
            Level<public>:int = 1

Hero := Game.PlayerManager.player{Name := "Aldric"}
Hero.Level = 1
Game.PlayerManager.MaxPlayers = 100
```

Public members form the contract between your code and the outside
world. In the metaverse context, public declarations are particularly
significant because they represent guarantees that extend potentially
forever—once published, removing or incompatibly changing a public
member breaks the promise you've made to other developers who depend
on your code.

The public specifier can be applied to modules, classes, interfaces,
structs, enums, methods, and data members. When applied to a type
definition itself, it makes the type available for use outside its
defining module. When applied to members within a type, it makes those
members accessible to any code that has access to an instance of that
type.

## Protected

The `<protected>` specifier creates a middle ground between public and
private, allowing access within the defining class and any classes
that inherit from it. This level exists specifically to support
inheritance hierarchies while maintaining encapsulation:

<!--versetest
assert_semantic_error(3593):
    entity2 := class:
        var Health2<protected>:int = 100
    Outside2(E:entity2):int = E.Health2
-->
<!-- 02 -->
```verse
game_entity := class:
    var Health<protected>:int = 100

    Damage<protected>(Amount:int):void =
        set Health -= Amount
        OnHealthChanged()

    OnHealthChanged<protected>():void = {}  # Overridable by subclasses

player := class(game_entity):
    TakeHit():void =
        Damage(25)       # Can call a protected method
        set Health += 5  # Can modify a protected variable

    Report():int = Health

Hero := player{}
Hero.TakeHit()
Hero.Report() = 80
```

Protected access enables the template method pattern and other
inheritance-based designs while preventing external code from
accessing implementation details that should remain within the class
hierarchy. This is particularly valuable for game entities and other
hierarchical structures where parent classes need to share behavior
with children without exposing that behavior to the world.

## Private

The `<private>` specifier provides the strictest access control,
limiting visibility to the immediately enclosing scope. Private
members are truly internal implementation details that can be changed
freely without affecting any external code:

<!--versetest
assert_semantic_error(3593, 3593):
    bag2 := class:
        var Items2<private>:[]string = array{}
        HasRoom2<private>()<reads><decides>:void = Items2.Length < 2
    Outside2(B:bag2)<reads><decides>:void =
        B.HasRoom2[]
        B.Items2.Length = 0
-->
<!-- 03 -->
```verse
inventory := class:
    var Items<private>:[]string = array{}
    Capacity<private>:int = 2

    AddItem<public>(Name:string)<transacts><decides>:void =
        ValidateCapacity[]
        set Items += array{Name}

    ValidateCapacity<private>()<reads><decides>:void = Items.Length < Capacity

    Count<public>()<reads>:int = Items.Length

Bag := inventory{}
Bag.AddItem["sword"]
Bag.Count() = 1
```

Private members are the building blocks of encapsulation. They allow
you to maintain invariants, hide complexity, and create clean
abstractions. Changes to private members never break external code,
giving you the freedom to refactor and optimize implementation details
as needed.

Privacy also keeps a name free for subclasses. A subclass cannot see a
private member of its parent, so it may define a member of its own with
the same name, and the two are separate members that merely share a
spelling. The new member need not have the same type, and it does not
replace the parent's: methods of the parent go on using the private one.
What the subclass cannot do is override the hidden member, because
`<override>` has to name something the subclass can see. The same holds
for any inherited member the subclass has no access to, such as an
internal member of a class defined in another module:

<!--versetest
assert_semantic_error(3593):
    account2 := class:
        Balance<private>:int = 100
    savings2 := class(account2):
        Balance<override>:int = 0
assert_semantic_error(3593):
    Bank2 := module:
        account<public> := class:
            Balance:int = 100
    Branch2 := module:
        using{Bank2}
        savings := class(account):
            Balance<override>:int = 0
assert_valid:
    Bank3 := module:
        account<public> := class:
            Balance:int = 100
    Branch3 := module:
        using{Bank3}
        savings := class(account):
            Balance:string = "none"
-->
<!-- 04 -->
```verse
account := class:
    Balance<private>:int = 100
    Report<public>():int = Balance

savings := class(account):
    # A new member, unrelated to account.Balance, which is invisible here
    Balance<public>:string = "none"

    # ERROR: Balance<override>:int = 0   - cannot override an inaccessible member

Nest := savings{}
Nest.Balance = "none"
Nest.Report() = 100
```

## Internal

The `<internal>` specifier, which is the default access level when no
specifier is provided, makes members accessible within the defining
module but not outside it. This creates a natural boundary for
collaborative code that needs to share implementation details without
exposing them publicly:

<!--versetest
assert_semantic_error(3593):
    Physics2 := module:
        Fall2<internal>(V:float):float = V + 9.81
    Outside2():float = Physics2.Fall2(0.0)
-->
<!-- 05 -->
```verse
Physics := module:
    # No specifier, so internal to Physics
    GravityConstant:float = 9.81

    Fall<internal>(Velocity:float, DeltaTime:float):float =
        Velocity + GravityConstant * DeltaTime

    # The one step other modules are allowed to take
    Simulate<public>(Velocity:float):float = Fall(Velocity, 1.0)

Physics.Simulate(0.0) = 9.81
```

Internal access is ideal for module-wide utilities, shared
implementation details, and helper functions that multiple classes
within a module need but shouldn't be exposed to external code. It
provides a clean separation between the module's public interface and
its implementation machinery.

## Scoped

The `<scoped>` specifier creates custom access boundaries between
modules or code locations. Unlike the fixed visibility levels of
`public`, `internal`, and `private`, `scoped` access allows you to
explicitly grant access to particular modules while excluding all
others—creating a kind of "friend" relationship between program
entities.

### Scoped Definitions

A scoped access level is created using the `scoped{...}` expression,
which takes one or more module references:

<!-- 06 -->
```verse
Collaboration := module:
    # Create a scope that includes both ModuleA and ModuleB
    Shared<public> := scoped{ModuleA, ModuleB}

    # This class is only accessible within ModuleA and ModuleB
    shared_resource<Shared> := class:
        Data<public>:int = 42

ModuleA := module:
    using{Collaboration}
    Read<public>():int = shared_resource{}.Data

ModuleB := module{}

ModuleA.Read() = 42
```

The scoped definition creates an access level that can then be used as
a specifier on classes, functions, variables, and other
definitions. Code within any of the listed entities can access the
scoped member, while code outside those modules cannot—even if it can
see the containing scope.

Every entry in the list must be a module. An entry is either the name of
a module that is in scope, which includes an alias made with `import`, or
a module path written out in full. An empty list is an error, an entry
that is some other kind of thing, such as a class or a number, is an
error, and a name that does not resolve is reported as an unknown
identifier in the usual way. A scoped access level is also not a value.
It can be given a name and used as a specifier, but it cannot be stored
in a variable or passed to a function.

A path is treated differently from a name, and the difference is a trap.
A path that names no module in the program is not reported at all. The
compiler has no way to tell a misspelt path from the path of a module
that another project will supply later, so it accepts the specifier, and
since the path matches nothing it grants access to nothing. The
definition quietly behaves as if it were `<internal>`:

<!--versetest
assert_semantic_error(3544):
    empty_scope<scoped{}> := class{}
assert_semantic_error(3614):
    number_scope<scoped{1}> := class{}
assert_semantic_error(3614):
    some_class := class{}
    class_scope<scoped{some_class}> := class{}
assert_semantic_error(3506):
    unknown_scope<scoped{NoSuchModule}> := class{}
assert_semantic_error(3670, 3509):
    Friends := module{}
    Shared := scoped{Friends}
    Misuse():void =
        X:int = Shared
assert_valid:
    Core := import(/Verse.org/Verse)
    alias_scope<scoped{Core}> := class{}
assert_semantic_error(3593):
    Vault2<public> := module:
        ledger<scoped{/Bank.example.com/Auditt}> := class {}
    Audit2<public> := module:
        report := class:
            Source:Vault2.ledger
-->
<!-- 07 -->
```verse
Vault := module:
    # A typo: no module has this path, and the compiler does not object
    ledger<scoped{/Bank.example.com/Auditt}> := class:
        Total<public>:int = 0

    # Inside Vault the class is usable, as an internal class would be
    Count<public>():int = ledger{}.Total

Vault.Count() = 0
```

If a scoped definition turns out to be inaccessible from the module you
meant to share it with, check the spelling of the path first. The error
appears where the definition is used, as an ordinary access error, and
never at the `scoped` itself.

A named scope can also be written inside the `class<...>` macro, in the
position where `class<internal>` or `class<private>` would go. There it
restricts who may construct instances of the class, while the specifier
on the class's name continues to say who may refer to the type:

<!--versetest
assert_semantic_error(3593):
    Factory2<public> := module:
        gadget<public> := class<Builders2>:
            Size<public>:int = 1
    Builders2<public> := scoped{Workshop2}
    Workshop2<public> := module:
        Make<public>():Factory2.gadget = Factory2.gadget{}
    Showroom2<public> := module:
        Fake<public>():Factory2.gadget = Factory2.gadget{}
-->
<!-- 08 -->
```verse
Factory := module:
    Builders<public> := scoped{Workshop}

    # Any module may name gadget, but only Workshop may construct one
    gadget<public> := class<Builders>:
        Size<public>:int = 1

Workshop := module:
    Make<public>():Factory.gadget = Factory.gadget{}

Workshop.Make().Size = 1
```

### Cross-Module Collaboration

The most powerful use of scoped access is enabling controlled
collaboration between modules. A definition can be created in one
module but scoped to another, making it accessible where it is needed
while keeping it hidden elsewhere — the definition itself, not its
members; see [below](#scoping-a-definition-does-not-scope-its-members):

<!-- 09 -->
```verse
bounding_box := class{}

Graphics := module:
    # Define an interface scoped to the physics module. Its members need the
    # same scope, otherwise they stay internal to Graphics and cannot be
    # overridden from Physics.
    collidable_shape<scoped{Physics}> := interface:
        GetBounds<scoped{Physics}>():bounding_box

Physics := module:
    using{Graphics}

    # Physics can implement the interface even though it is defined in graphics
    sphere_collider := class<abstract>(collidable_shape):
        GetBounds<override>():bounding_box
```

This pattern allows graphics to define contracts that physics
implements without exposing those implementation details publicly. The
interface exists at the boundary between the two modules but is not
part of either module's public API.

You can scope a definition to multiple modules, creating a shared
private space for collaboration:

<!-- 10 -->
```verse
Gameplay := module:
    # This scope includes both the inventory and crafting modules
    SharedGameplayScope := scoped{Inventory, Crafting}

    # Items can be accessed by both inventory and crafting
    item<SharedGameplayScope> := class:
        ID<public>:int

    # Factory function available to both systems
    CreateItem<SharedGameplayScope>(TheID:int):item = item{ID := TheID}

Inventory := module:
    using{Gameplay}
    AddToInventory<public>(ItemID:int):int = CreateItem(ItemID).ID

Crafting := module:
    using{Gameplay}
    CraftItem<public>(Recipe:[]int)<decides>:int = CreateItem(Recipe[0]).ID

Inventory.AddToInventory(7) = 7
```

### Scoped Read or Write Access

Like other access specifiers, scoped can be applied separately to read
and write operations on variables:

<!--  BUG?  Or at least unhelpful error message

a:=class<computes>{}
F()<computes>:a= a{}
b := class{ G:a = F() }

Gives:
  Line 8: Verse compiler error V3582: Divergent calls (calls that might not complete) cannot be used to define data-members.
-->


<!--versetest
-->
<!-- 11 -->
```verse
Inventory := module{}
Crafting := module{}

state_manager := class:
    # Public read access, but only inventory and crafting can write
    var<scoped{Inventory, Crafting}> Phase<public>:int = 0

    # Only inventory and crafting can read or write this internal state
    var<scoped{Inventory, Crafting}> SyncCounter<scoped{Inventory, Crafting}>:int = 0

state_manager{}.Phase = 0
```

This pattern is particularly useful for shared state that multiple
modules need to coordinate on without exposing write access publicly.

### Visibility and Access Paths

An important subtlety of scoped access is that it grants access to a
specific member, but does not make intermediate types or modules
visible. To access a scoped member, you must be able to see the entire
path to it:

<!--versetest
assert_semantic_error(3593, 3593, 3593):
    Outer := module:
        # Internal to outer
        Inner := module:
            # Scoped to Target
            shared<scoped{Target}> := class{}

    Target := module:
        using{Outer}

        # ERROR: can't see Outer.Inner because Inner is internal to Outer,
        # even though shared is scoped to us
        UseShared():void = Inner.shared{}
<#
-->
<!-- 12 -->
```verse
Outer := module:
    # Internal to outer
    Inner := module:
        # Scoped to Target
        shared<scoped{Target}> := class{}

Target := module:
    using{Outer}

    # ERROR: can't see Outer.Inner because Inner is internal to Outer,
    # even though shared is scoped to us
    UseShared():void = Inner.shared{}
```
<!-- #> -->

For scoped access to work, either the containing scope must be
accessible (public or also scoped appropriately), or the scoped member
must be accessed through a public interface that exposes it.

A definition can only have one scoped access level—you cannot apply
multiple scoped specifiers:

<!--versetest
assert_semantic_error(3642):
    ModuleA := module{}
    ModuleB := module{}
    # ERROR: Cannot have multiple access level specifiers
    invalid_scope<scoped{ModuleA}><scoped{ModuleB}> := class{}
<#
-->
<!-- 13 -->
```verse
ModuleA := module{}
ModuleB := module{}
# ERROR: Cannot have multiple access level specifiers
invalid_scope<scoped{ModuleA}><scoped{ModuleB}> := class{}
```
<!-- #> -->

### Scoped Access and Inheritance

When a class member has scoped access, overriding members in
subclasses can maintain or narrow that access, following normal
inheritance rules:

<!-- 14 -->
```verse
ModuleA := module{}
ModuleB := module{}

base := class:
    # Accessible only in ModuleA and ModuleB
    ComputeValue<scoped{ModuleA, ModuleB}>():int = 42

derived := class(base):
    # Can override with same or more restrictive access
    ComputeValue<override>():int = 100  # Now internal to this module

derived{}.ComputeValue() = 100
```

#### Scoping a Definition Does Not Scope Its Members

A `<scoped>` grant applies only to the definition that carries it. The members
of that definition keep their own accessibility, which defaults to `internal`.
Granting `A<scoped{B}>` lets `B` name `A` but does not let `B` touch anything
*inside* `A`:

<!--versetest
assert_semantic_error(3593):
    Graphics := module:
        shape<scoped{Physics}> := class:
            Size:int = 1            # internal to Graphics

    Physics := module:
        using{Graphics}
        Report():int =
            S := shape{}
            S.Size                  # ERROR: Size is internal to Graphics
<#
-->
<!-- 15 -->
```verse
Graphics := module:
    shape<scoped{Physics}> := class:
        Size:int = 1            # internal to Graphics

Physics := module:
    using{Graphics}
    Report():int =
        S := shape{}
        S.Size                  # ERROR: Size is internal to Graphics
```
<!-- #> -->

To make a member reachable, mark the member too:

<!-- 16 -->
```verse
Graphics := module:
    shape<scoped{Physics}> := class:
        Size<scoped{Physics}>:int = 1

Physics := module:
    using{Graphics}
    Report<public>():int =
        S := shape{}
        S.Size

Physics.Report() = 1
```

The same applies at every level of nesting: reaching `A.B.C` from a granted
scope needs the grant on `A`, on `B`, and on `C`. A `<scoped>` container holding
an internal member is still an error.

This also governs interface implementation. An `<internal>` member of a
`<scoped>` interface cannot be overridden from the granted scope. Only members
that are themselves `<scoped{...}>` or `<public>` can be overridden:

<!--versetest
assert_semantic_error(3593):
    Graphics2 := module:
        collidable2<scoped{Physics2}> := interface:
            Reset():void
    Physics2 := module:
        using{Graphics2}
        sphere2 := class<abstract>(collidable2):
            Reset<override>():void = {}
-->
<!-- 17 -->
```verse
Graphics := module:
    collidable<scoped{Physics}> := interface:
        Describe<public>():void   # overridable from Physics
        Reset():void              # internal - NOT overridable

Physics := module:
    using{Graphics}
    sphere := class<abstract>(collidable):
        Describe<override>():void = {}
```

### Using Scoped for API Boundaries

Scoped access excels at creating controlled API boundaries where
certain functionality should be shared between specific modules but
not exposed as part of the public interface.

This creates an explicit architectural boundary—only the modules
listed in the scope can access the scoped primitives, while other
code must use higher-level public APIs.

The same idea can be applied to a whole package at once. A package may
declare root module scopes in its project settings, which make everything
in the package accessible only from the listed modules, as though its
root module carried a `<scoped>` specifier. See
[Root Module Scopes](16_modules.md#root-module-scopes).

### Design Considerations

Scoped access represents an architectural commitment between
modules. When using it effectively:

- Use scoped for legitimate cross-module collaboration that does not
  belong in the public API
- Keep scope definitions at the module level where they can be documented and maintained
- Prefer scoping to explicit modules rather than deeply nested scopes
- Consider whether protected or internal access might be simpler for your use case
- Document why particular modules are included in a scope

The scoped specifier fills a unique niche between internal and public
access, enabling sophisticated module architectures where multiple
components need to collaborate intimately without exposing those
implementation details to the wider codebase.

## Separating Read and Write Access

An innovative feature is the ability to apply different access
specifiers to reading and writing operations on the same
variable. This fine-grained control allows you to create variables
that are widely readable but narrowly writable, implementing common
patterns like read-only properties elegantly:

<!-- 18 -->
```verse
game_state := class:
    # Public read, protected write
    var<protected> Score<public>:int = 0

    # Public read, private write
    var<private> PlayerCount<public>:int = 0

    # Internal read, private write
    var<private> SessionID<internal>:string

State := game_state{SessionID := "s1"}
State.Score = 0
```

This dual-specifier system solves a common problem in object-oriented
programming where you want to expose state for reading without
allowing external modification. Rather than requiring getter methods
or property syntax, Verse makes this pattern a first-class language
feature.

The syntax places the write-access specifier on the `var` keyword and
the read-access specifier on the identifier itself. This visual
separation makes the access levels immediately clear when reading
code. The write specifier must be at least as restrictive as the read
specifier — you cannot write to a variable that is privately readable
but publicly writable, as this would violate basic encapsulation
principles.

The two-specifier form is not limited to class fields. A module-scoped
`var` accepts it as well, with the restriction that only the access
levels meaningful for a module may be used; see
[Module-Scoped Variables](16_modules.md#module-scoped-variables).

## Where Specifiers Are Written

An access specifier belongs to a definition, and it is written on the
name being defined. Writing one on a use of that name, as in
`Open<public>(Box)`, is an error: a call cannot change who is allowed to
make it. A specifier may also be written only once, so a repeated
`<constructor>` is rejected rather than ignored.

A class definition has two places for specifiers, and they mean different
things. Specifiers on the name, such as `vault<public>`, say who may refer
to the class. Specifiers inside the `class<...>` macro describe the class
itself: `<final>`, `<abstract>`, `<concrete>`, `<unique>` and the rest,
together with an access level for its constructor. `<final>` on the name
of a class therefore seals nothing, and the compiler rejects it so that
the mistake is not left to be discovered when somebody subclasses the
class. The meaning of `<final>` itself is covered in
[Classes and Interfaces](10_classes_interfaces.md).

!!! note "Enforced from Fortnite 42.40"
    Before 42.40, `<final>` on the name of a class was accepted and
    silently ignored, so a class written `vault<final> := class{}` could
    still be subclassed. A project uploaded before 42.40 keeps that
    behaviour until it is uploaded again.

Interfaces take fewer specifiers than classes. An interface is abstract
by nature and is never constructed, so both `interface<abstract>` and
`interface<concrete>` are errors.

<!--versetest
assert_semantic_error(3596):
    vault2<final> := class{}
assert_valid:
    vpackage(P0, /A, ?UploadedAtFNVersion:=4230, ?Scope:=PublicAPI):
        snippet:
            vault2<public><final> := class {}
            strongroom2<public> := class(vault2) {}
assert_semantic_error(3596):
    vpackage(P0, /A, ?UploadedAtFNVersion:=4240, ?Scope:=PublicAPI):
        snippet:
            vault2<public><final> := class {}
assert_semantic_error(3596):
    Open2(X:int):int = X
    Open2(X:float):float = X
    Use2():int = Open2<public>(1)
assert_semantic_error(3565):
    vault3 := class{Code:int = 0}
    MakeVault3<constructor><constructor>()<transacts> := vault3{}
assert_semantic_error(3596):
    lock2 := interface<abstract>{}
assert_semantic_error(3596):
    lock3 := interface<concrete>{}
-->
<!-- 19 -->
```verse
Bank := module:
    # <public> on the name, <final> in the macro
    vault<public> := class<final>:
        Code<public>:int = 0

    Open<public>(Box:vault):int = Box.Code

    # ERROR: vault<final> := class{}         - <final> on the name seals nothing
    # ERROR: lock := interface<abstract>{}   - not a specifier for interfaces

Bank.Open(Bank.vault{Code := 7}) = 7
# ERROR: Bank.Open<public>(Bank.vault{})     - an access specifier on a use
```

## Access and the Types a Definition Mentions

A definition cannot be more accessible than the things its signature
depends on. A public function that takes a parameter of an internal class
could be named by code that has no way to name the class, and so could
never be called correctly from there. The compiler rejects the function
instead, with the message that the definition should be no more
accessible than its dependencies. The rule covers parameter types, result
types and the types of data definitions alike. Either widen the type's
access or narrow the definition's:

<!--versetest
assert_semantic_error(3593):
    receipt2 := class:
        Total<public>:int = 0
    Show2<public>(R:receipt2):int = R.Total
assert_semantic_error(3593):
    receipt3 := class:
        Total<public>:int = 0
    Latest3<public>:?receipt3 = false
assert_valid:
    vpackage(P0, /A, ?Scope:=PublicUser, ?UploadedAtFNVersion:=4429):
        snippet:
            crate<internal>(t:type) := class {}
            Ship<public>(:crate(int)):void = {}
assert_semantic_error(3593):
    vpackage(P0, /A, ?Scope:=PublicUser, ?UploadedAtFNVersion:=4430):
        snippet:
            crate<internal>(t:type) := class {}
            Ship<public>(:crate(int)):void = {}
-->
<!-- 20 -->
```verse
receipt := class:              # internal
    Total<public>:int = 0

crate(t:type) := class:        # internal and parametric
    Item<public>:?t = false

# Internal functions may mention internal types
Show(R:receipt):int = R.Total
Unpack(C:crate(int)):?int = C.Item

# ERROR: Show<public>(R:receipt):int       - more accessible than receipt
# ERROR: Unpack<public>(C:crate(int)):?int - more accessible than crate

Show(receipt{Total := 3}) = 3
```

The check applies to parametric types as much as to ordinary ones: a
public definition that mentions `crate(int)` depends on `crate`, and is
rejected when `crate` is internal.

!!! note "Enforced from Fortnite 44.30"
    Before 44.30 the check did not look at parametric types, so a public
    definition whose signature mentioned an instantiation of a less
    accessible parametric type was accepted. A project uploaded before
    44.30 keeps that behaviour until it is uploaded again.

## Best Practices

Understanding when to use each access level requires thinking about
your code's architecture and evolution. The principle of least
privilege suggests starting with the most restrictive access that
works and only broadening it when necessary.

For public  APIs, every public  member is a commitment.  Before making
something public, consider  whether it truly needs to be  part of your
module's contract or if it is  an implementation detail that happens to
be  needed elsewhere  temporarily.  Public members  should be  stable,
well-documented, and designed for longevity.

Protected access should be used thoughtfully in inheritance
hierarchies. Not everything in a base class needs to be protected—only
those members that form the inheritance contract between parent and
child classes. Overuse of protected access can create tight coupling
between classes in a hierarchy.

Private access is your default for implementation details. Most helper
functions, intermediate calculations, and state management should be
private. This gives you maximum flexibility to refactor and optimize
without breaking dependent code.

The dual-specifier pattern for variables is particularly powerful for
maintaining invariants. By making variables publicly readable but
privately or protectively writable, you can expose state for
observation while maintaining complete control over modifications:

<!--versetest
-->
<!-- 21 -->
```verse
resource_manager := class:
    var<private> Available<public>:int = 1000

    Allocate<public>(Amount:int)<transacts><decides>:void =
        Amount <= Available
        set Available -= Amount

Manager := resource_manager{}
Manager.Allocate[400]
Manager.Available = 600
```

## Annotations and Metadata

Verse provides an annotation system for attaching metadata to
definitions using the `@` prefix syntax. Annotations provide compiler
directives and metadata that affect how code is treated during
compilation and evolution.

### Built-in Annotations

#### @deprecated

!!! warning "Internal Feature"
    @deprecated attribute is currently an internal feature and cannot be used by end-users.

The `@deprecated` annotation marks definitions that should no longer
be used. When code references a deprecated definition, the compiler
produces a warning, alerting developers to update their code.

Deprecated definitions can use other deprecated definitions without
warnings, but non-deprecated code cannot use deprecated definitions
without triggering warnings. This allows gradual migration of
deprecated APIs:

<!-- 22 -->
```verse
# Mark a definition as deprecated
@deprecated
OldAPI():int = 42

# Valid: deprecated can call deprecated
@deprecated
MigrateOldAPI():int = OldAPI()

# Warning: non-deprecated calling deprecated
NewCode():int = OldAPI()

NewCode() = 42
```

`@deprecated` accepts two optional fields:

- `Message` — text shown alongside the deprecation warning. Passing `false`
  means "no message" and is accepted.
- `DiscontinuedAtFNVersion` — the version at which use stops being a warning and
  becomes a hard error.

The version comparison is `>=`: a package uploaded at **exactly** the cutoff
already counts as discontinued, not merely deprecated.

The two fields are not independent. A definition that sets
`DiscontinuedAtFNVersion` must also set a non-empty `Message`, since an
error that only says a name has been discontinued leaves the reader with
nowhere to go. The fields are always written in braces. The call form
`@deprecated("Use NewSpawn instead.")` is not accepted.

Once a package is at or past the cutoff, the allowance described above no
longer applies. Below the cutoff a deprecated function may call another
deprecated definition without a warning. At or above it the use is an
error wherever it appears, in a deprecated caller as much as anywhere
else.

<!--versetest
assert_semantic_error(3696):
    @deprecated{DiscontinuedAtFNVersion := 9999}
    Unexplained:int = 1
assert_semantic_error(3509, 3547):
    @deprecated("Use NewSpawn instead.")
    CallForm:int = 1
assert_valid:
    @deprecated{Message := false}
    NoMessage:int = 1
assert_semantic_error(2009):
    vpackage(P0, /APath, ?Scope:=InternalUser, ?UploadedAtFNVersion:=1999):
        snippet:
            @deprecated{Message := "Removed.", DiscontinuedAtFNVersion := 2000}
            Older():void = {}
            Caller():void = Older()
assert_semantic_error(3695):
    vpackage(P0, /APath, ?Scope:=InternalUser, ?UploadedAtFNVersion:=2000):
        snippet:
            @deprecated{Message := "Removed.", DiscontinuedAtFNVersion := 2000}
            Older():void = {}
            Caller():void = Older()
assert_valid:
    vpackage(P0, /APath, ?Scope:=InternalUser, ?UploadedAtFNVersion:=1999):
        snippet:
            @deprecated{Message := "Removed.", DiscontinuedAtFNVersion := 2000}
            Older():void = {}
            @deprecated
            Caller():void = Older()
assert_semantic_error(3695):
    vpackage(P0, /APath, ?Scope:=InternalUser, ?UploadedAtFNVersion:=2500):
        snippet:
            @deprecated{Message := "Removed.", DiscontinuedAtFNVersion := 2000}
            Older():void = {}
            @deprecated
            Caller():void = Older()
-->
<!-- 23 -->
```verse
@deprecated{Message := "Use NewSpawn instead."}
OldSpawn():void = {}

@deprecated{Message := "Removed.", DiscontinuedAtFNVersion := 2000}
Older():void = {}
# A package uploaded at FN 20.00 or later gets an error, not a warning.
```

`@deprecated` may also be applied to a module, in which case it covers the
module's members.

Importing a deprecated module is itself a use of it, so a `using` of one
produces the warning even before any member is touched. A package that
has to keep the import for the time being can say so by writing
`@deprecated` on the `using`. That acknowledges the import and silences
the warning for that line only; each member of the module still warns
where it is used. The acknowledgement is checked: `@deprecated` on a
`using` of a module that is not deprecated earns a warning of its own, so
that it does not linger after the module has been replaced.

<!--versetest
assert_semantic_error(2009, 2009):
    vpackage(P, /Verse.org/A, ?Scope:=InternalUser):
        snippet:
            @deprecated{Message := "Use NewModule instead."}
            OldModule<public> := module:
                Helper<public>():void = {}

            using { OldModule }
            Run():void = Helper()
assert_semantic_error(2009):
    vpackage(P, /Verse.org/A, ?Scope:=InternalUser):
        snippet:
            @deprecated{Message := "Use NewModule instead."}
            OldModule<public> := module:
                Helper<public>():void = {}

            @deprecated
            using { OldModule }
            Run():void = Helper()
assert_valid:
    vpackage(P, /Verse.org/A, ?Scope:=InternalUser):
        snippet:
            @deprecated{Message := "Use NewModule instead."}
            OldModule<public> := module:
                Helper<public>():void = {}

            @deprecated
            using { OldModule }
assert_semantic_error(2309):
    vpackage(P, /Verse.org/A, ?Scope:=InternalUser):
        snippet:
            LiveModule<public> := module{}

            @deprecated
            using { LiveModule }
<#
-->
<!-- 24 -->
```verse
@deprecated{Message := "Use NewModule instead."}
OldModule<public> := module:
    Helper<public>():void = {}

# Acknowledged: no warning for the import itself
@deprecated
using { OldModule }

# Warning: Helper is deprecated through its module
Run():void = Helper()
```
<!-- #> -->

An override cannot be deprecated on its own. Like accessibility,
deprecation belongs to the definition being overridden: if the base
member is deprecated then every override of it is deprecated too, and if
it is not, an override has no way to become so. Writing `@deprecated` on
a definition marked `<override>` is therefore an error. A package that
overrides a deprecated member gets the deprecation warning at the
override, since implementing a member is as much a use of it as calling
it.

<!--versetest
assert_semantic_error(3706):
    base2 := class:
        @deprecated{Message := "Use Run instead."}
        Go<public>():void = {}
    child2 := class(base2):
        @deprecated{Message := "Use Run instead."}
        Go<override>():void = {}
assert_semantic_error(2009):
    vpackage(P, /Verse.org/A, ?Scope:=InternalUser):
        snippet:
            base2 := class:
                @deprecated{Message := "Use Run instead."}
                Go<public>():void = {}
            child2 := class(base2):
                Go<override>():void = {}
assert_semantic_error(3596):
    Spawn2(@deprecated{Message := "Use Count instead."} Amount:int):void = {}
assert_semantic_error(3604):
    Spawn3(Amount:int):void =
        @deprecated{Message := "Use Amount instead."}
        Amount
-->
<!-- 25 -->
```verse
base := class:
    @deprecated{Message := "Use Run instead."}
    Go<public>():void = {}
    Run<public>():void = {}

child := class(base):
    # Deprecated because base.Go is. Writing @deprecated here would be an error.
    Go<override>():void = {}

child{}.Run()
```

The `@deprecated` annotation can be applied to:
- Functions and methods
- Classes, interfaces, structs, and enums
- Individual enum values
- Data members
- Modules

It cannot be applied to an override, for the reason just given, nor to a
function parameter or to an expression inside a function body. Those are
not definitions that other code can refer to, so there is nobody to warn.

#### @experimental

!!! warning "Internal Feature"
    @experimental attribute is currently an internal feature and cannot be used by end-users.

The `@experimental` annotation marks features that are not yet stable
and may change or be removed in future versions. Experimental features
can only be used when the `AllowExperimental` package flag is enabled:

<!--versetest
# Mark a feature as experimental
@experimental
experimental_class := class:
    NewFeature:int

# Using experimental features requires the AllowExperimental package flag
UseExperimental(Obj:experimental_class):int = Obj.NewFeature
<#
-->
<!-- 26 -->
```verse
# Mark a feature as experimental
@experimental
experimental_class := class:
    NewFeature:int

# Using experimental features requires the AllowExperimental package flag
UseExperimental(Obj:experimental_class):int = Obj.NewFeature
```
<!-- #> -->

Experimental definitions behave similarly to deprecated
ones—experimental definitions can freely use other experimental
definitions, but stable code cannot use experimental definitions
unless the `AllowExperimental` flag is set.

Like `@deprecated`, `@experimental` on a module covers everything inside
it. A member of an experimental module is experimental whether or not it
carries the annotation itself. Importing the module with `using` is
reported, and a call to one of its unmarked members is reported twice,
once for the module and once for the member, which the compiler describes
as experimental through its enclosing module. The report says that using
the definition will prevent the project from being published:

<!--versetest
assert_semantic_error(2304):
    vpackage(P, /Verse.org/A, ?Scope:=PublicAPI, ?AllowExperimental:=false):
        snippet:
            @experimental
            Prototype<public> := module:
                Probe<public>():void = {}

            using { Prototype }
assert_semantic_error(2304, 2304):
    vpackage(P, /Verse.org/A, ?Scope:=PublicAPI, ?AllowExperimental:=false):
        snippet:
            @experimental
            Prototype<public> := module:
                Probe<public>():void = {}

            Run():void = Prototype.Probe()
<#
-->
<!-- 27 -->
```verse
@experimental
Prototype<public> := module:
    Probe<public>():void = {}     # not marked, but experimental all the same

using { Prototype }               # reported: Prototype is experimental

Run():void = Prototype.Probe()    # reported for Prototype and for Probe
```
<!-- #> -->

The `@experimental` annotation cannot be applied to:
- Local variables
- Override methods (base method's experimental status is inherited)

#### @available

The `@available` annotation controls when a definition becomes
available based on version numbers. A definition marked
`@available{MinUploadedAtFNVersion := 3000}` can be used by other packages
only if they were uploaded at Fortnite 30.00 or later. This lets an API
grow without disturbing projects that were published before the addition
existed, which may well have chosen the same name for something of their
own:

<!--versetest
using { /Verse.org/Native }  # Required for @available

assert_semantic_error(3532):
    vpackage(P0, /APath, ?Scope:=InternalUser, ?UploadedAtFNVersion:=2930):
        snippet:
            using { /Verse.org/Native }
            @available{MinUploadedAtFNVersion := 2900}
            Implementation():int = 42
            @available{MinUploadedAtFNVersion := 3000}
            Implementation():int = 100
assert_valid:
    vpackage(P0, /Own, ?Scope:=InternalUser, ?UploadedAtFNVersion:=2930):
        snippet:
            using { /Verse.org/Native }
            @available{MinUploadedAtFNVersion := 3000}
            NewImplementation():int = 100
            Caller():int = NewImplementation()
assert_semantic_error(3506):
    vpackage(P0, /Own, ?Scope:=InternalUser, ?UploadedAtFNVersion:=2930):
        snippet:
            using { /Verse.org/Native }
            @available{MinUploadedAtFNVersion := 3000}
            NewImplementation<public>():int = 100
    vpackage(P1, /Other, ?Dependencies:=(P0), ?Scope:=InternalUser, ?UploadedAtFNVersion:=2999):
        snippet:
            using { /Own }
            Caller():int = NewImplementation()
assert_valid:
    vpackage(P0, /Own, ?Scope:=InternalUser, ?UploadedAtFNVersion:=3000):
        snippet:
            using { /Verse.org/Native }
            @available{MinUploadedAtFNVersion := 3000}
            NewImplementation<public>():int = 100
    vpackage(P1, /Other, ?Dependencies:=(P0), ?Scope:=InternalUser, ?UploadedAtFNVersion:=3000):
        snippet:
            using { /Own }
            Caller():int = NewImplementation()

# Each definition becomes visible to other packages at its own version
@available{MinUploadedAtFNVersion := 2900}
OldImplementation():int = 42

@available{MinUploadedAtFNVersion := 3000}
NewImplementation():int = 100
<#
-->
<!-- 28 -->
```verse
using { /Verse.org/Native }  # Required for @available

# Each definition becomes visible to other packages at its own version
@available{MinUploadedAtFNVersion := 2900}
OldImplementation():int = 42

@available{MinUploadedAtFNVersion := 3000}
NewImplementation():int = 100
```
<!-- #> -->

What the annotation does is narrower than its name suggests, and three
points are worth stating exactly.

First, `@available` affects only whether other packages can find the
definition. In a package uploaded before the stated version the name does
not resolve, and the compiler reports an unknown identifier. In a package
uploaded at that version or later it resolves normally.

Second, the gate is a rule for other packages. The package that contains
the definition always sees it, whatever version that package was uploaded
at, so a gated function can be called from its own package and a gated
module can use its own members. Epic's API packages likewise see every
definition regardless of its gate.

Third, a gated definition is never removed from the program. It is there
at every version and merely cannot be named from some packages. Two
definitions with the same name are therefore duplicates even when their
versions differ, and the compiler rejects them. `@available` cannot be
used to supply one implementation of `Implementation()` to older projects
and another to newer ones. Give the new definition a new name, as the
example above does.

The `@available` annotation can be applied to the same kinds of
definitions as `@deprecated`. It may also be written on a member of a
class or interface, and on an individual entry in an inheritance list.
The remaining rules concern how those gates combine, and they matter
mostly to authors of API packages.

A member with no annotation of its own takes the gate of the type that
declares it. A member may also state an earlier version than its type.
That has no effect through the type itself, which cannot be named before
its own version, but it does through a subtype: if an ungated class
inherits from a gated one, older packages can name the subclass, and
through it they reach exactly those inherited members whose own gate they
satisfy.

<!--versetest
assert_valid:
    vpackage(P0, /Verse.org/A, ?Role:=External, ?Scope:=PublicAPI, ?UploadedAtFNVersion:=4400):
        snippet:
            using { /Verse.org/Native }
            @available{MinUploadedAtFNVersion := 4500}
            base<public> := class<epic_internal>:
                @available{MinUploadedAtFNVersion := 4400}
                Early<public>():void = external {}
                Late<public>():void = external {}
            sub<public> := class<epic_internal>(base) {}
    vpackage(P1, /Creator, ?Dependencies:=(P0), ?Scope:=PublicUser, ?UploadedAtFNVersion:=4400):
        snippet:
            using {/Verse.org/A}
            G<public>(S:sub):void = S.Early()
assert_semantic_error(3506):
    vpackage(P0, /Verse.org/A, ?Role:=External, ?Scope:=PublicAPI, ?UploadedAtFNVersion:=4400):
        snippet:
            using { /Verse.org/Native }
            @available{MinUploadedAtFNVersion := 4500}
            base<public> := class<epic_internal>:
                @available{MinUploadedAtFNVersion := 4400}
                Early<public>():void = external {}
                Late<public>():void = external {}
            sub<public> := class<epic_internal>(base) {}
    vpackage(P1, /Creator, ?Dependencies:=(P0), ?Scope:=PublicUser, ?UploadedAtFNVersion:=4400):
        snippet:
            using {/Verse.org/A}
            G<public>(S:sub):void = S.Late()
assert_semantic_error(3506):
    vpackage(P0, /Verse.org/A, ?Role:=External, ?Scope:=PublicAPI, ?UploadedAtFNVersion:=4400):
        snippet:
            using { /Verse.org/Native }
            @available{MinUploadedAtFNVersion := 4500}
            base<public> := class<epic_internal>:
                @available{MinUploadedAtFNVersion := 4400}
                Early<public>():void = external {}
                Late<public>():void = external {}
            sub<public> := class<epic_internal>(base) {}
    vpackage(P1, /Creator, ?Dependencies:=(P0), ?Scope:=PublicUser, ?UploadedAtFNVersion:=4400):
        snippet:
            using {/Verse.org/A}
            G<public>(B:base):void = B.Early()
<#
-->
<!-- 29 -->
```verse
# In an API package
@available{MinUploadedAtFNVersion := 4500}
base<public> := class<epic_internal>:
    @available{MinUploadedAtFNVersion := 4400}
    Early<public>():void = external {}
    Late<public>():void = external {}      # takes the gate of base: 45.00

sub<public> := class<epic_internal>(base) {}

# In a project uploaded at 44.00
G<public>(S:sub):void = S.Early()    # allowed: sub is ungated, Early is 44.00
G<public>(S:sub):void = S.Late()     # ERROR: Late is not available until 45.00
G<public>(B:base):void = B.Early()   # ERROR: base cannot be named until 45.00
```
<!-- #> -->

If that exposure is not wanted, the inheritance itself can be gated by
writing `@available` in front of the entry in the inheritance list. To a
package uploaded before the stated version the type then appears not to
have that parent at all, and none of the parent's members are reachable
through it:

<!--versetest
assert_semantic_error(3506):
    vpackage(P0, /Verse.org/Simulation/Tags, ?Role:=External, ?Scope:=PublicAPI, ?UploadedAtFNVersion:=4499):
        snippet:
            using { /Verse.org/Native }
            @available{MinUploadedAtFNVersion := 4500}
            read_tags<public> := interface<internal>:
                ContainsTag<public>()<decides>:void
            has_tags<public> := interface<epic_internal>(@available{MinUploadedAtFNVersion := 4500} read_tags) {}
    vpackage(P1, /Creator, ?Dependencies:=(P0), ?Scope:=PublicUser, ?UploadedAtFNVersion:=4499):
        snippet:
            using {/Verse.org/Simulation/Tags}
            K<public>(X:has_tags)<decides>:void = X.ContainsTag[]
assert_valid:
    vpackage(P0, /Verse.org/Simulation/Tags, ?Role:=External, ?Scope:=PublicAPI, ?UploadedAtFNVersion:=4500):
        snippet:
            using { /Verse.org/Native }
            @available{MinUploadedAtFNVersion := 4500}
            read_tags<public> := interface<internal>:
                ContainsTag<public>()<decides>:void
            has_tags<public> := interface<epic_internal>(@available{MinUploadedAtFNVersion := 4500} read_tags) {}
    vpackage(P1, /Creator, ?Dependencies:=(P0), ?Scope:=PublicUser, ?UploadedAtFNVersion:=4500):
        snippet:
            using {/Verse.org/Simulation/Tags}
            K<public>(X:has_tags)<decides>:void = X.ContainsTag[]
<#
-->
<!-- 30 -->
```verse
# In an API package
@available{MinUploadedAtFNVersion := 4500}
read_tags<public> := interface<internal>:
    ContainsTag<public>()<decides>:void

# The parent is part of has_tags only for packages uploaded at 45.00 or later
has_tags<public> := interface<epic_internal>(@available{MinUploadedAtFNVersion := 4500} read_tags) {}

# In a project uploaded before 45.00
K<public>(X:has_tags)<decides>:void = X.ContainsTag[]   # ERROR: unknown identifier
```
<!-- #> -->

Three consistency checks keep an API package from publishing gates that
no project could satisfy. A function without a body has to be implemented
by whoever implements its type, so it may not be gated later than the
type that declares it, nor later than the route by which a public subtype
inherits it: an implementer who can name the type must be able to see
everything it is obliged to implement. An override belongs to the subtype
that contains it and is reachable by anyone who can name that subtype, so
when the overridden member is gated later than the subtype, the override
must carry an `@available` of its own to show that the difference is
intended. And a definition may not be more available than anything it
depends on, by the same reasoning that stops it being more accessible
(see [Access and the Types a Definition Mentions](#access-and-the-types-a-definition-mentions)).
That last check includes private members, because those are visible to
the compiler when it reads the package on behalf of an older project.

<!--versetest
assert_semantic_error(3700):
    vpackage(P0, /Verse.org/A, ?Role:=External, ?Scope:=PublicAPI, ?UploadedAtFNVersion:=4500):
        snippet:
            using { /Verse.org/Native }
            shape<public> := interface:
                @available{MinUploadedAtFNVersion := 4500}
                Area<public>():int
assert_semantic_error(3702):
    vpackage(P0, /Verse.org/A, ?Role:=External, ?Scope:=PublicAPI, ?UploadedAtFNVersion:=4500):
        snippet:
            using { /Verse.org/Native }
            @available{MinUploadedAtFNVersion := 4500}
            shape<public> := interface:
                Area<public>():int
            polygon<public> := interface(shape) {}
assert_semantic_error(3703):
    vpackage(P, /Verse.org/A, ?Scope:=PublicAPI):
        snippet:
            using { /Verse.org/Native }
            figure<public> := class:
                @available{MinUploadedAtFNVersion := 4500}
                Label<public>:?int = false
            circle<public> := class(figure):
                Label<override>:?int = false
assert_valid:
    vpackage(P, /Verse.org/A, ?Scope:=PublicAPI):
        snippet:
            using { /Verse.org/Native }
            figure<public> := class:
                @available{MinUploadedAtFNVersion := 4500}
                Label<public>:?int = false
            circle<public> := class(figure):
                @available{MinUploadedAtFNVersion := 4500}
                Label<override>:?int = false
assert_semantic_error(3593):
    vpackage(P, /Verse.org/A, ?Scope:=InternalAPI):
        snippet:
            using { /Verse.org/Native }
            @available{MinUploadedAtFNVersion := 4500}
            token<public> := class {}
            Latest<public>:?token = false
assert_semantic_error(3593):
    vpackage(P, /Verse.org/A, ?Scope:=PublicAPI):
        snippet:
            using { /Verse.org/Native }
            @available{MinUploadedAtFNVersion := 4500}
            token<public> := class {}
            holder<public> := class:
                Take<private>(T:token):void = {}
<#
-->
<!-- 31 -->
```verse
# In an API package
shape<public> := interface:
    @available{MinUploadedAtFNVersion := 4500}
    Area<public>():int                 # ERROR 3700: gated later than shape

figure<public> := class:
    @available{MinUploadedAtFNVersion := 4500}
    Label<public>:?int = false

circle<public> := class(figure):
    Label<override>:?int = false       # ERROR 3703: needs its own @available

@available{MinUploadedAtFNVersion := 4500}
token<public> := class {}
Latest<public>:?token = false          # ERROR 3593: more available than token
```
<!-- #> -->

A bodiless function that is gated later than the route by which a public
subtype inherits it is reported separately, as error 3702.

### Custom Attributes

!!! warning "Internal Feature"
    Custom attributes are currently an internal feature and cannot be created by end-users.

You can create custom attributes by inheriting from the special
`attribute` class. Custom attributes allow you to attach
domain-specific metadata to your code:

<!--versetest
# Define a custom attribute
@attribscope_class
gameplay_element := class<computes>(attribute):
    Category:string
    Priority:int

# Use the custom attribute
@gameplay_element{Category := "Combat", Priority := 1}
weapon_system := class:
    Damage:int
<#
-->
<!-- 32 -->
```verse
# Define a custom attribute
@attribscope_class
gameplay_element := class<computes>(attribute):
    Category:string
    Priority:int

# Use the custom attribute
@gameplay_element{Category := "Combat", Priority := 1}
weapon_system := class:
    Damage:int
```
<!-- #> -->

#### Attribute Scopes

When defining custom attributes, you must specify where they can be
applied using scope annotations:

- **@attribscope_class** - Can be applied to regular classes
- **@attribscope_attribclass** - Can be applied to attribute classes (classes that inherit from `attribute`)
- **@attribscope_enum** - Can be applied to enums
- **@attribscope_interface** - Can be applied to interfaces
- **@attribscope_function** - Can be applied to functions and methods
- **@attribscope_data** - Can be applied to data members

Example of scoped custom attributes:

<!--versetest
assert_semantic_error(3596):
    @attribscope_function
    perf2 := class<computes>(attribute):
        MaxMs:int
    @perf2{MaxMs := 16}
    thing2 := class{}

# Attribute that can only be applied to functions
@attribscope_function
performance_critical := class<computes>(attribute):
    MaxExecutionTimeMs:int

# Attribute that can only be applied to data members
@attribscope_data
serializable_field := class<computes>(attribute):
    SerializationKey:string

# Use them appropriately
entity := class<abstract>:
    @serializable_field{SerializationKey := "entity_id"}
    ID:int

    @performance_critical{MaxExecutionTimeMs := 16}
    Update():void
<#
-->
<!-- 33 -->
```verse
# Attribute that can only be applied to functions
@attribscope_function
performance_critical := class<computes>(attribute):
    MaxExecutionTimeMs:int

# Attribute that can only be applied to data members
@attribscope_data
serializable_field := class<computes>(attribute):
    SerializationKey:string

# Use them appropriately
entity := class<abstract>:
    @serializable_field{SerializationKey := "entity_id"}
    ID:int

    @performance_critical{MaxExecutionTimeMs := 16}
    Update():void
```
<!-- #> -->

Attempting to use an attribute in the wrong location produces a
compiler error. For example, a function-scoped attribute cannot be
applied to a class.

Those six scopes name the kind of definition an attribute may decorate.
A further group names the position in which it is written, because an
attribute can appear in more places than in front of a definition.
`@attribscope_struct` does for structs what `@attribscope_class` does for
classes. `@attribscope_attribute` restricts an attribute to the prefix
form, `@my_attr` on the line before a definition, so that it cannot be
written as a suffix specifier. `@attribscope_specifier` and
`@attribscope_name` cover the suffix form on a definition's name,
`Name<my_attr>`, and `@attribscope_effect` the effect position after a
parameter list. The macro position inside `class<...>`, `struct<...>`,
`interface<...>` or `enum<...>` has scopes of its own, of which
`@attribscope_structmacro` and `@attribscope_enummacro` are two.
`@attribscope_identifier` and `@attribscope_expression` allow an attribute
on a use rather than a definition, as in the call `Compute<my_attr>()`.

The positions are checked as strictly as the kinds. An attribute scoped
to classes is accepted in front of a class definition but not inside the
`class<...>` macro, and one scoped to the macro is not accepted in front
of the definition. A name-only attribute cannot be used as a prefix. An
attribute on a callee needs the identifier or expression scope. Every
part of a module that is defined in several pieces is checked, not only
the first.

<!--versetest
assert_semantic_error(3596):
    @attribscope_attribute @attribscope_data @attribscope_name marker2 := class(attribute){}
    Tagged2<marker2>:int = 0
assert_semantic_error(3596):
    @attribscope_class marker3 := class(attribute){}
    tagged3 := class<marker3>{}
assert_semantic_error(3596):
    @attribscope_structmacro marker4 := class(attribute){}
    @marker4 tagged4 := struct{}
assert_semantic_error(3596):
    @attribscope_data @attribscope_name marker5 := class(attribute){}
    @marker5 Tagged5:int = 0
assert_semantic_error(3596):
    @attribscope_function @attribscope_name marker6 := class(attribute){}
    Compute6():int = 1
    Use6():int = Compute6<marker6>()
assert_semantic_error(3596):
    @attribscope_class marker7 := class(attribute){}
    Part7 := module{}
    @marker7 Part7 := module{}

# May only be written as a prefix, and only on data definitions
@attribscope_attribute
@attribscope_data
tracked := class<computes>(attribute){}

settings := class:
    @tracked
    Volume:int = 5

assert:
    settings{}.Volume = 5
<#
-->
<!-- 34 -->
```verse
# May only be written as a prefix, and only on data definitions
@attribscope_attribute
@attribscope_data
tracked := class<computes>(attribute){}

settings := class:
    @tracked
    Volume:int = 5
```
<!-- #> -->

Custom attributes are currently metadata for
external tooling — the compiler, LSP, and the Unreal Editor can read
and act on them, but there is no Verse API to query attributes at
runtime. Attributes are used to apply rules, constraints, or extra
data that tools outside the language consume, such as serialization
hints, editor annotations, or performance directives.

### Getter and Setter Accessors

!!! warning "Internal Feature"
    Getter and setter accessors are currently an internal feature and cannot be used by end-users.

While not strictly annotations, the `<getter(...)>` and
`<setter(...)>` specifiers provide a related form of metadata for
controlling field access. These can be applied to both class and
interface fields to define custom access logic:

<!-- 35 -->
```verse
entity := class:
    # External field with custom accessors
    var Health<getter(GetHealth)><setter(SetHealth)>:int = external{}

    var InternalHealth:int = 100

    GetHealth(:accessor):int = InternalHealth

    SetHealth(:accessor, NewValue:int):void =
        if (NewValue >= 0, NewValue <= 100):
            set InternalHealth = NewValue
```

Constraints on accessors:

- Must include both `<getter(...)>` and `<setter(...)>` - cannot have only one
- The field must have `= external{}` or no default value (with archetype initialization required)
- Fields with accessors cannot be overridden in subclasses
- The field must be mutable (marked with `var`)
- Not all types are supported for accessor fields
- Accessor fields are currently only allowed in epic_internal scopes

Each accessor function takes a first parameter of type `accessor`, which
exists only to mark the function as an accessor and distinguish it from
an ordinary method of the same name. The getter keeps the default effects
or declares `<transacts>`; a getter declared `<computes>` is rejected,
since reading through an accessor is a read of mutable state. The
initializer must be exactly `external{}`, so that any other expression,
even one that would produce the right type, is an error. And the names
inside `<getter(...)>` and `<setter(...)>` are plain identifiers: a
qualified name such as `(entity:)GetHealth` is not accepted.

When the field is a map, access comes in two depths, the whole map and a
single entry, and each depth needs its own overload. The overloads are
told apart by their number of parameters. The whole-map getter takes only
the `accessor`, and the entry getter takes the `accessor` and a key and
must be `<decides>`, because the key may be absent. The setters follow
the same pattern with the new value as a final parameter.

A map field can name a third accessor, `<remover(...)>`. It is called
when an entry is deleted through the field, which is written with the
removal form of `set`, `set Object.Field[Key] : false`. The remover
receives the `accessor` and the key:

<!--versetest
assert_semantic_error<depends_on_library>(3671, 3558):
    gauge2 := class:
        var Level<getter(GetLevel)><setter(SetLevel)>:int = external{}
        GetLevel(:accessor)<computes>:int = 0
        SetLevel(:accessor, :int)<transacts>:void = false
assert_semantic_error<depends_on_library>(3600):
    gauge3 := class:
        var Level<getter(GetLevel)><setter(SetLevel)>:int = block{0}
        GetLevel(:accessor)<transacts>:int = 0
        SetLevel(:accessor, :int)<transacts>:void = false
assert_semantic_error<depends_on_library>(3687, 3558):
    gauge4 := class:
        var Level<getter((gauge4:)GetLevel)><setter((gauge4:)SetLevel)>:int = external{}
        GetLevel(:accessor)<transacts>:int = 0
        SetLevel(:accessor, :int)<transacts>:void = false
-->
<!-- 36 -->
```verse
inventory := class:
    var Items<public><getter(GetItems)><setter(SetItems)><remover(RemoveItem)>:[int]int = external{}

    var Store:[int]int = map{}

    # The whole map, and one entry of it
    GetItems(:accessor)<transacts>:[int]int = Store
    GetItems(:accessor, Slot:int)<transacts><decides>:int = Store[Slot]

    SetItems(:accessor, NewItems:[int]int)<transacts>:void = set Store = NewItems
    SetItems(:accessor, Slot:int, Count:int)<transacts>:void =
        if (set Store[Slot] = Count) {}

    # Called when an entry is removed through Items
    RemoveItem(:accessor, Slot:int)<transacts>:void =
        set Store[Slot] : false

Bag := inventory{}
set Bag.Items[3] = 4
Bag.Items[3] = 4

set Bag.Items[3] : false
not Bag.Items[3]
Bag.Store.Length = 0
```

For more details on accessor patterns, see [Fields with Accessors](10_classes_interfaces.md).

### Markup

Verse reserves a markup syntax, written with angle-bracket tags in the
manner of HTML, for attaching structured text to code. It has three
forms. Paired tags enclose their content, `<b>text</b>`. A single tag
can hold its content after a semicolon, `<b; text>`. And a tag ending in
a colon, `<b:>`, takes an indented block on the following lines. Tags
can nest, a tag can list several names separated by commas, and a tag can
take arguments.

At present markup is parsed and then ignored. It is kept in the syntax
tree, where tools can find it, and takes no part in compilation, much
like a comment. A markup expression consequently has no usable value: it
can be written where an expression is allowed, but passing it to a
parameter of some type is a type error. Its practical use today is as a
structured comment in front of a definition, where it is written after
an `@`. Malformed markup is still a syntax error, so an end tag with
nothing to close is rejected.

The name `markup` is reserved for this feature. A project cannot define
anything called `markup`.

<!--versetest
assert_semantic_error(3509):
    Take2(Count:int):void = {}
    Give2():void = Take2(<b; bold text>)
assert_syntax_error(3100){"X := \</b\>"}
assert_semantic_error(3514):
    vpackage(P0, /P0, ?Scope := PublicUser):
        snippet:
            markup := class{}
-->
<!-- 37 -->
```verse
Scoring := module:
    @<summary; Doubles the points awarded for a bonus round.>
    Bonus<public>(Points:int):int = Points * 2

    Describe<public>():void =
        Banner := <b>Bonus <i>round</i></b>   # parsed, then ignored

Scoring.Bonus(21) = 42
```

### Localization

The `<localizes>` specifier marks definitions as localizable messages
for internationalization. Localized messages use the `message` type
and can be extracted for translation into different languages:

<!--versetest
# Simple localized message
WelcomeMessage<localizes> : message = "Welcome to the game!"

# Call Localize to get the string
ShowWelcome():void =
    Print(Localize(WelcomeMessage))
assert:
    Localize(WelcomeMessage) = "Welcome to the game!"
<#
-->
<!-- 38 -->
```verse
# Simple localized message
WelcomeMessage<localizes> : message = "Welcome to the game!"

# Call Localize to get the string
ShowWelcome():void =
    Print(Localize(WelcomeMessage))
```
<!-- #> -->

#### Message Parameters

Localized messages can accept parameters for dynamic content interpolation.

Three parameter types are supported:
- `string` - Text values
- `int` - Integer values (formatted with comma separators)
- `float` - Floating-point values

The interpolation syntax is minimal:
- Use `{ParameterName}` to insert parameter values
- Parameters can be used multiple times or not at all
- Only parameter names and Unicode code points allowed in braces

<!--versetest
# Message with parameter interpolation
GreetPlayer<localizes>(PlayerName:string) : message = "Hello, {PlayerName}!"

# Multiple parameters, some repeated
ScoreMessage<localizes>(Player:string, Score:int) : message =
    "Congratulations {Player}! Your score is {Score}. Great job, {Player}!"

# Not all parameters required in message text
OptionalParam<localizes>(Name:string, Score:int) : message =
    "Thanks for playing!"  # Score parameter ignored
assert:
    Localize(GreetPlayer("Aldric")) = "Hello, Aldric!"
    Localize(ScoreMessage("Alice", 1500)) =
        "Congratulations Alice! Your score is 1,500. Great job, Alice!"
    Localize(OptionalParam("Bob", 3)) = "Thanks for playing!"
<#
-->
<!-- 39 -->
```verse
# Message with parameter interpolation
GreetPlayer<localizes>(PlayerName:string) : message = "Hello, {PlayerName}!"

# Multiple parameters, some repeated
ScoreMessage<localizes>(Player:string, Score:int) : message =
    "Congratulations {Player}! Your score is {Score}. Great job, {Player}!"

# Not all parameters required in message text
OptionalParam<localizes>(Name:string, Score:int) : message =
    "Thanks for playing!"  # Score parameter ignored
```
<!-- #> -->

#### Integer Formatting

Integer parameters are automatically formatted with comma separators for readability:

<!--versetest
HighScore<localizes>(Points:int) : message = "New record: {Points} points!"

assert:
    Localize(HighScore(190091)) = "New record: 190,091 points!"
<#
-->
<!-- 40 -->
```verse
HighScore<localizes>(Points:int) : message = "New record: {Points} points!"

Localize(HighScore(190091)) = "New record: 190,091 points!"
```
<!-- #> -->

#### Named and Default Parameters

Localized messages support named parameters and default values:

<!--versetest
ConfigMessage<localizes>(?MaxPlayers:int = 8, ?TimeLimit:int = 300):message =
    "Game settings: {MaxPlayers} players, {TimeLimit} seconds"

assert:
    # Can be called with any combination
    Localize(ConfigMessage()) = "Game settings: 8 players, 300 seconds"
    Localize(ConfigMessage(?MaxPlayers := 16)) = "Game settings: 16 players, 300 seconds"
<#
-->
<!-- 41 -->
```verse
ConfigMessage<localizes>(?MaxPlayers:int = 8, ?TimeLimit:int = 300):message =
    "Game settings: {MaxPlayers} players, {TimeLimit} seconds"

# Can be called with any combination
Localize(ConfigMessage()) = "Game settings: 8 players, 300 seconds"
Localize(ConfigMessage(?MaxPlayers := 16)) = "Game settings: 16 players, 300 seconds"
```
<!-- #> -->

#### Tuple Parameters

Messages can accept tuple parameters, which are destructured in the parameter list:

<!--versetest
LocationMessage<localizes>(Player:string, (X:int, Y:int)) : message =
    "{Player} is at position ({X}, {Y})"

assert:
    # Call with tuple
    Localize(LocationMessage("Hero", (10, 20))) = "Hero is at position (10, 20)"
<#
-->
<!-- 42 -->
```verse
LocationMessage<localizes>(Player:string, (X:int, Y:int)) : message =
    "{Player} is at position ({X}, {Y})"

# Call with tuple
Localize(LocationMessage("Hero", (10, 20))) = "Hero is at position (10, 20)"
```
<!-- #>-->

#### String Escaping and Unicode

A message literal may carry a Unicode code point, escaped braces to show
literal braces, and the usual backslash escapes; whitespace and comments are
allowed inside an interpolation. Escaping only suppresses interpolation for a
name that is *not* a parameter — `\{Name\}` still substitutes when `Name` is
one:

<!--versetest
UnicodeMessage<localizes> : message = "The letter is {0u004d}"

EscapedMessage<localizes>(Name:string) : message =
    "Braces \{ and \} around {Name}"

SpecialChars<localizes> : message =
    "Supports: \\r\\n\\t\\\"\\'\\#\\<\\>\\&\\~"

SpacedParam<localizes>(Name:string) : message = "Hello { Name }"
CommentedParam<localizes>(Name:string) : message = "Hello {<# comment #>Name}"
assert:
    Localize(UnicodeMessage) = "The letter is M"
    Localize(EscapedMessage("value")) = "Braces \{ and \} around value"
    Localize(SpacedParam("Aldric")) = "Hello Aldric"
    Localize(CommentedParam("Aldric")) = "Hello Aldric"
<#
-->
<!-- 43 -->
```verse
UnicodeMessage<localizes> : message = "The letter is {0u004d}"

EscapedMessage<localizes>(Name:string) : message =
    "Braces \{ and \} around {Name}"

SpecialChars<localizes> : message =
    "Supports: \\r\\n\\t\\\"\\'\\#\\<\\>\\&\\~"

SpacedParam<localizes>(Name:string) : message = "Hello { Name }"
CommentedParam<localizes>(Name:string) : message = "Hello {<# comment #>Name}"
```
<!-- #> -->

#### Scope Requirements

Localized messages **must be defined at module or snippet scope**. They cannot be defined inside functions:

<!--versetest
# Valid: module scope
MyModule := module:
    ModuleMessage<localizes> : message = "Valid"

# Valid: snippet scope
TopLevelMessage<localizes> : message = "Valid"

assert_semantic_error(3506, 3506, 3651):
    BadFunction():void =
        LocalMessage<localizes> : message = "Invalid"  # ERROR

assert_semantic_error<depends_on_library>(3651):
    vpackage(P0, /LocalizesInInitializer, ?Dependencies:=("Verse/Verse"), ?UploadedAtFNVersion:=3700):
        snippet:
            tooltip := class:
                Text<public><localizes>:message := ""
            panel := class:
                Tip:tooltip = tooltip{Text := Plus<localizes>:message = "+"}  # ERROR
assert_valid<depends_on_library>:
    vpackage(P0, /LocalizesInInitializer, ?Dependencies:=("Verse/Verse"), ?UploadedAtFNVersion:=3699):
        snippet:
            tooltip := class:
                Text<public><localizes>:message := ""
            panel := class:
                Tip:tooltip = tooltip{Text := Plus<localizes>:message = "+"}  # ERROR
<#
-->
<!-- 44 -->
```verse
# Valid: module scope
MyModule := module:
    ModuleMessage<localizes> : message = "Valid"

# Valid: snippet scope
TopLevelMessage<localizes> : message = "Valid"

BadFunction():void =
    LocalMessage<localizes> : message = "Invalid"  # ERROR

tooltip := class:
    Text<public><localizes>:message := ""
panel := class:
    Tip:tooltip = tooltip{Text := Plus<localizes>:message = "+"}  # ERROR
```
<!-- #> -->

The second error in the example is the same rule in a less obvious
place. The initializer of a class member is an expression, and a
`<localizes>` definition written inside it, here to supply the `Text` of
a nested object, is no more at module scope than one written in a
function body. Define the message as a member or at module scope and
refer to it by name.

!!! note "Enforced from Fortnite 37.00"
    Before 37.00 a `<localizes>` definition nested in the initializer of
    a class member was accepted. A project uploaded before 37.00 keeps
    that behaviour until it is uploaded again.

#### Inheritance and Override

Localized messages can be overridden in class hierarchies:

<!-- 45 -->
```verse
base_ui := class:
    Title<localizes>:message = "Base Title"
    Description<localizes>:message = "Base description"

derived_ui := class(base_ui):
    # Override the title message
    Title<localizes><override>:message = "Derived Title"
    # Inherits Description from base

Localize(derived_ui{}.Title) = "Derived Title"
Localize(derived_ui{}.Description) = "Base description"
```

Localized messages can also be abstract:

<!-- 46 -->
```verse
quest_base := class<abstract>:
    # Abstract message - must be implemented by subclasses
    TaskDescription<localizes><public> : message
    # Concrete message with default
    CompletionMessage<localizes><protected> : message = "Quest complete!"

fetch_quest := class<final>(quest_base):
    TaskDescription<localizes><override> : message = "Collect 10 items"

Localize(fetch_quest{}.TaskDescription) = "Collect 10 items"
```

Interfaces can declare localized messages on the same terms. A message
with a default is inherited by every implementing class, and one without
a default must be supplied by the class, using `<localizes>` together
with `<override>`:

<!-- 47 -->
```verse
has_label := interface:
    # Inherited as written unless a class overrides it
    Label<localizes>:message = "Unnamed"
    # Abstract: every implementing class must provide it
    Tooltip<localizes>:message

lever := class(has_label):
    Tooltip<localizes><override>:message = "Pull to open the gate"

Localize(lever{}.Label) = "Unnamed"
Localize(lever{}.Tooltip) = "Pull to open the gate"
```

#### Restrictions and Errors

The type annotation `: message` is required; implicit typing is not
supported. The right-hand side must be a string literal, not an
expression. Not all types are supported as parameters. And only
parameter names and Unicode code points are allowed inside `{}`. Each
of these four definitions is rejected:

<!--versetest
assert_semantic_error(3639, 3560):
    BadMessage<localizes> := "Text"                                # no `: message`
assert_semantic_error(3638, 3560):
    InvalidMessage<localizes> : message = "A" + "B"                # not a literal
assert_semantic_error(3506, 3506):
    OptionalMsg<localizes>(Player:?string) : message = "{Player}"  # optional type
assert_semantic_error(3506, 3506):
    my_class2 := class{Value:int}
    ClassMsg<localizes>(Obj:my_class2) : message = "{Obj}"         # class type
assert_semantic_error(3652, 3506, 3506):
    ExprMessage<localizes>(Name:string) : message = "{"Hello"}"    # expression
<#
-->
<!-- 48 -->
```verse
BadMessage<localizes> := "Text"                                # no `: message`
InvalidMessage<localizes> : message = "A" + "B"                # not a literal
OptionalMsg<localizes>(Player:?string) : message = "{Player}"  # optional type
my_class2 := class{Value:int}
ClassMsg<localizes>(Obj:my_class2) : message = "{Obj}"         # class type
ExprMessage<localizes>(Name:string) : message = "{"Hello"}"    # expression
```
<!-- #> -->

If you reference an identifier that is not a parameter, it gets escaped in the output:

<!--versetest
GlobalName:string = "World"

RefMessage<localizes>(Greeting:string) : message =
    "{Greeting} to {GlobalName}"

assert:
    # GlobalName is escaped because it is not a parameter
    Localize(RefMessage("Hello")) = "Hello to \{GlobalName\}"
<#
-->
<!-- 49 -->
```verse
GlobalName:string = "World"

RefMessage<localizes>(Greeting:string) : message =
    "{Greeting} to {GlobalName}"

# GlobalName is escaped because it is not a parameter
Localize(RefMessage("Hello")) = "Hello to \{GlobalName\}"
```
<!-- #> -->

#### Access Specifiers

Localized messages support standard access specifiers:

<!-- 50 -->
```verse
MyModule := module:
    PublicMessage<localizes><public> : message = "Public message"
    InternalMessage<localizes> : message = "Internal message"

    some_class := class:
        PrivateMessage<localizes><private> : message = "Private message"

Localize(MyModule.PublicMessage) = "Public message"
```

#### Joining Messages

`Join` combines an array of messages into one message, placing a
separator message between consecutive elements. The result is itself a
`message`, so it is localized as a whole when it is finally passed to
`Localize`, and the separator can be translated along with everything
else. This is the supported way to build a list whose length is not known
until the program runs:

<!--versetest
Sword<localizes>:message = "sword"
Shield<localizes>:message = "shield"
ListSeparator<localizes>:message = ", "

assert:
    Localize(Join(array{Sword, Shield}, ListSeparator)) = "sword, shield"
<#
-->
<!-- 51 -->
```verse
Sword<localizes>:message = "sword"
Shield<localizes>:message = "shield"
ListSeparator<localizes>:message = ", "

Localize(Join(array{Sword, Shield}, ListSeparator)) = "sword, shield"
```
<!-- #> -->

#### Best Practices

Keep messages translatable:

- Use complete sentences, not fragments that might be concatenated
- Avoid gender or number assumptions that do not translate well
- Provide context through parameter names

Design for different languages:

- Don't assume word order - let translators rearrange parameter positions
- Allow repeated parameter use for languages that need it
- Keep formatting codes (like comma separators) automated

Organization:

- Group related messages in the same module
- Use descriptive names that indicate message purpose
- Consider using abstract base classes for message families

The advice against fragments does not rule out lists. Where the parts
really are independent items, such as the names in an inventory, keep each
one a complete message and combine them with `Join` and a localized
separator, rather than converting each to a string and concatenating the
strings.

<!--versetest
# Good: Clear, complete, flexible
PlayerJoined<localizes>(PlayerName:string, TeamName:string) : message =
    "{PlayerName} joined team {TeamName}"

# Avoid: Fragments that might be concatenated
# PlayerPrefix<localizes>(Name:string) : message = "Player {Name}"
# JoinedSuffix<localizes>(Team:string) : message = "joined {Team}"
<#
-->
<!-- 52 -->
```verse
# Good: Clear, complete, flexible
PlayerJoined<localizes>(PlayerName:string, TeamName:string) : message =
    "{PlayerName} joined team {TeamName}"

# Avoid: Fragments that might be concatenated
# PlayerPrefix<localizes>(Name:string) : message = "Player {Name}"
# JoinedSuffix<localizes>(Team:string) : message = "joined {Team}"
```
<!-- #> -->

## Evolution

Access specifiers play a crucial role in code evolution. Changing
access levels after publication can break compatibility:

- Narrowing access (public to private) breaks external code that
  depends on the member
- Widening access (private to public) is generally safe but creates
  new commitments
- Changing protected members affects the inheritance contract

The `<castable>` specifier on classes has no compatibility requirements
of its own. It can be added to or removed from a published class or
interface, because it no longer decides which classes a dynamic cast or a
`castable_subtype` accepts; see [Castable](10_classes_interfaces.md#castable)
and the catalog in [Code Evolution](18_evolution.md#special-attributes).
The specifier that does carry a one-way commitment is `<final>`: a class
published without it can never be sealed afterwards, while a final class
may later be opened.

When designing for long-term evolution, consider using internal access
for members that might eventually become public. This allows you to
test and refine APIs within your module before committing to public
exposure.
