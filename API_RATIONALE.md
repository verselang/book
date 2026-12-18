# Generating the Verse runtime API reference

A note on why the reference is generated from the engine source with a
side-channel of hand-written overrides, rather than written by hand or taken
from the doc comments as they stand.

## Where this started

The public-facing Verse documentation is not in good shape. The intent was
modest: produce a reference for the native and intrinsic functions in the Verse
core packages, since those are the part of the language surface that no chapter
of the book can cover — there is no `.verse` source to read for an intrinsic,
and a `<native>` declaration's behaviour lives in C++.

Having built the extractor for the core packages, widening it to every Verse
module in `Engine/Plugins` cost almost nothing: the same parser, the same
module discovery, one flag. Restricting it to the core would have been a
deliberate choice to publish less. So the reference now covers **20 modules and
1,959 declarations**, of which 65 are compiler intrinsics.

## The starting position

**(0) We want an automated toolchain.** The engine moves. Anything transcribed
by hand is stale the day it is written, and silently so. A generated reference
is wrong only in the ways the generator is wrong, and those are fixable once
rather than per-declaration.

**(1) The doc strings in the code are often empty, or short to the point of
being useless.** This is the finding that shaped everything else. Of the 1,959
declarations:

| | count | share |
|---|---|---|
| carry an `@doc` string | 737 | 38% |
| carry only a plain `#` comment | 214 | 11% |
| carry nothing at all | **1,008** | **51%** |

The extractor falls back to a preceding `#` comment when there is no `@doc`,
which is generous to the engine — those comments were written for whoever next
edits the file, not for a reader, and it shows: `sound` is documented as
`"todo: deprecate"`, `modifier_stack_entry.Stack` as `"Owner stack"`,
`rigid_body.Mass` as `"Mass"`. Counting only real `@doc` strings, **62% of the
surface is undocumented**.

Median length of the `@doc` strings that do exist is 13 words, and 282 of them
are ten words or fewer.

Length is not the real problem, though — redundancy is. 23 `@doc` strings,
measured conservatively, contain no word that the declaration's own name does
not already supply:

```
physics_component.Enable            "Enable this object."
physics_component.Disable           "Disable this object."
text_display_component.Enable       "Enable this object."
sound_component.Enable              "Enable the sound component."
collision_sphere                    "A collision sphere."
collision_sphere.Radius             "The radius of the sphere"
collision_point                     "A collision point."
transform.Scale                     "The scale of this `transform`."
IdentityRotation                    "Makes the identity `rotation`."
rigid_body_component.MassInKg       "The mass to use for component."
rigid_body_component.GravityGroupIndex  "The gravity group index to use for component."
```

A reader who has already seen `Enable<public>():void` printed above learns
nothing from "Enable this object." — and for the physics and sound components,
what they actually need to know is that enabling adds the body to the physics
scene, which is nowhere in the comment.

And the 1,008 undocumented declarations are not an obscure tail. They include
`agent`, `player`, `team`, `mesh_component`, `sound_component`, `contact_point`,
`date_time` and `has_dynamics` — types a creator meets on their first afternoon.
By module, the gaps concentrate in `SceneGraph` (656), `VerseExperimental` (69),
`SceneGraph/RenderSettings` (62) and `Assets` (50).

A reference built only from these comments would be more than half empty and,
where it was full, would often tell the reader what they had already read in
the signature.

**(2) But the doc strings in the code must stay authoritative.** They are
written by the people who own the code. If the engine teams start writing good
ones — and this is worth encouraging, not routing around — the reference must
pick them up automatically, without anyone remembering to delete a duplicate
somewhere else. Any scheme that copies the comments into a second location and
edits them there quietly makes the second location the truth, which is the
failure we are trying to avoid.

**(3) It is not practical to update the real doc strings.** They live in
another team's source tree, across dozens of plugins, on a release cadence we
do not control. Even a warmly received change of this size is months of review,
and would have to be re-litigated for each engine branch.

## What follows from that

Those three constraints leave one shape. The engine comment is the default; a
separate file supplies replacements; the replacement wins where it exists. The
engine tree is never modified, and a comment improved upstream appears in the
reference on the next regeneration without anyone doing anything.

### The mechanism

`bin/verse_api` reads two things and merges them.

From the **engine** it takes signatures and comments:

- `*.native.verse` declarations, parsed directly — name, specifiers, effects,
  parameters, result type, and the `@doc` string attached to each.
- the **intrinsics**, which have no `.verse` source at all. Their signatures are
  reconstructed from `PopulateCoreAPI()` in the compiler's `SemanticProgram.cpp`,
  where each is built and tagged with the private `intrinsic` attribute. Names
  come from `CIntrinsicSymbols::Initialize`, effect sets from the
  `ConvertEffectClassesToEffectSet` locals, parameters and result types from the
  `SSignature` and `GetOrCreateFunctionType` calls. Nothing about them is
  transcribed.

From **`verse_api_overrides.md`** it takes hand-written prose. The file is a
flat list of `##` headings, each naming one declaration, with the replacement
text beneath it:

```markdown
## Quotient

Integer division, rounded so that `Quotient[X, Y] * Y + Mod[X, Y]` always
reconstructs `X` and `Mod` is never negative. …

<!-- engine text:
Returns the quotient `X/Y` as defined by Euclidean division, i.e.:
 * `Quotient[X/Y] = Floor[X/Y]` when `Y > 0`
 …
-->
```

Four properties of that file matter, and each exists because of a way the
scheme could otherwise rot:

**Headings name declarations, not text.** A heading is a selector matched
against the extracted model: `Sqrt` when the name is unique, `ToString(char)`
when it is not, `String:ToString(char)` or `/Verse.org/Verse:Sqrt` to narrow
further. A selector matching nothing, or matching more than one declaration, is
reported on every run rather than silently ignored — which is what catches an
override going stale when the engine renames or re-signatures something.

**The engine's own text is recorded alongside.** Every run compares that record
with what the engine says now and reports any override whose engine text has
changed underneath it. An override is written to answer a question the comment
left open; when the comment changes, the override may have become redundant, or
may now contradict it. Acknowledging the change is a deliberate manual edit, not
something a regeneration does behind your back.

**Empty sections are inert.** A heading with no prose keeps whatever the engine
says. This is what makes constraint (2) real rather than aspirational — the
override file is a sparse patch, not a copy.

**The worksheet is generated.** `bin/verse_api --stubs` writes one heading per
declaration with the engine's current text beside it, and never touches a
section that already exists, so it is safe to re-run after the engine grows a
new function: it appends only the new ones.

### Where the override text came from

Not from imagination, and not from paraphrasing the comment. Each was written
against the implementation — the C++ behind a `<native>` declaration, or the
compiler source for an intrinsic. That is the only place the missing
information exists.

The reference currently ships:

| | count | share |
|---|---|---|
| hand-written override | 689 | 35% |
| engine comment only | 476 | 24% |
| signature only | 794 | 41% |

689 overrides, median 72 words, about 51,000 words in total. 475 of them
replace an existing comment; 214 fill a gap where there was none. The
uncovered 41% is mostly the internal surface, which the page now includes;
the public surface is substantially covered.

## Examples

What reading the implementation buys, in four cases.

**A comment that is simply wrong.** `ToString(time_span)` claims:

> Returns a string representation of the time span in the following format:
> `yyyy.mm.dd-hh.mm.ss`.

That is the `date_time` format. `FTimespan::ToString` emits a leading `+` or
`-` and then `h:m:s.f`, or `d.h:m:s.f` when the days component is non-zero. A
reader formatting a duration from that comment gets it wrong, and no amount of
extraction from the comment would have revealed it.

**A comment describing behaviour the code does not have.**
`transform_component.SetOrigin` says "This method fails if it recognized
dependency recursion". It returns `void` and carries no `<decides>`, so it
cannot fail; and `TransformEntityComponent.cpp` says outright, "We are not
preventing circular dependencies anymore, we just let the user do it". The
override documents what happens instead.

**A gap where the interesting behaviour lives.** `GetRandomInt`'s comment is
accurate as far as it goes — uniformly distributed, cryptographically secure,
bounds in either order. What it does not say is that the draw is taken inside
`AutoRTFM::Open`, deliberately outside the enclosing transaction. Rolling back
a `<transacts>` block does not roll back the random state, so re-running
rolled-back code produces *different* numbers. The source comment explains the
reasoning — with no seed there is no sequence to restore — and that is exactly
the kind of thing a creator needs and cannot infer.

**A trap between two functions that look interchangeable.** `MakeRotation`
guards a degenerate axis and returns identity. `MakeRotationRadians` does not:
it uses an unguarded `InvSqrt`, with the source noting "No check if the
SquareSum is near zero, this should just be math". A zero-length axis yields a
non-finite rotation. Both comments describe making a rotation about an axis.

Three more comments were found to be wrong or stale in the same way
(`Rotation.GetAxis` negates the axis its comment promises; `ArSinh`'s NaN note
is out of date; two component comments are stray copy-paste). Each is now
corrected by an override rather than propagated.

## What this costs, and what it does not

It does not touch the engine tree, and it does not compete with the doc
comments: improve one upstream and the reference follows.

It does carry a maintenance cost, deliberately placed where it is visible. The
override file is hand-maintained prose that can drift from the code it
describes, so the tool reports stale selectors and changed engine text on every
run rather than letting either pass quietly. And because the extractor is a
parser rather than a compiler, an unfamiliar declaration shape is a warning,
not a silent omission — a clean run reports nothing, which is the signal that
the output is complete.

The honest limitation: 41% of declarations still show only a signature, and the
overrides are only as good as the reading behind them. They are grounded in the
implementation and each factual claim was checked against source, but they are
a third-party account of someone else's code. If the engine teams would rather
own this text, the override file is the draft — every entry is a `##` heading
naming a declaration, and moving one upstream means deleting a section here.
