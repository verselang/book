# Documentation Coverage TODO

Rewritten after the update to fortniteMain CL 61776608 (2026-12-17). The items
from the previous list that are now documented and tested have been removed;
`UPDATE_PLAN.md` records how the update was done.

## Open from the previous list

### Verse spec bug: if-without-then rewrite
- **Reference**: Screenshot from John Stiles
- [ ] Spec shows incorrect rewrite with undefined variable `s1` (should be `y`)
- `if(s0){s1}` rewrites to `if(exists y. y=s0){s1}else{}`
- This is a spec documentation bug, not a language feature gap

### String interpolation with custom operator+
- **Test**: Tests/StringInterpolationPlus.versetest
- [ ] When ToString returns a non-string type and operator+ is defined, string
  interpolation calls ToString then operator+. Re-verified as still true;
  chapter 02 now says a user-defined `ToString` makes a class interpolable but
  does not cover the `operator'+'` case.

### Delegating constructors capturing Self
- **Test**: Tests/Classes/Constructor.versetest
- [ ] Delegating constructor calls that reference Self implicitly and
  explicitly. The delegation rules (3627, 3631, 3635) are now in chapter 10;
  the Self-capturing case is not.

### Persona JSON schema
- **Tests**: Tests/PersonaJson.versetest, Tests/PersonaJson/*,
  Tests/PersonaJsonFieldFallback.versetest
- [ ] The Persona schema generator has no home in the book. Optionals use
  `"nullable":true`; uninhabited types are rejected; fields fall back to the
  bound nearest zero; `Persona.Cast` rejects parametric types. This is not the
  persistence format, which chapter 17 covers.

## Open from this update

### Automatic qualification is marked unreleased
- **Tests**: Tests/AutoQualification.versetest, Tests/AutoQualification/*
- [ ] Chapter 16 "Automatic Qualification" carries an "Unreleased Feature"
  warning, but the tests pass on the shipping VM. Decide whether to remove it.

### Statements about the older Blueprint VM
- [ ] No usable BPVM binary exists in the checkout, so these are attributed to
  the compiler's test suite and not compiled: `branch` rejected inside a loop
  (ch. 14), a function-scope `defer` dropped on cancellation (ch. 14),
  unavailable live-variable keywords treated as unknown identifiers (ch. 15),
  `set` through a control-flow result accepted before 44.10 (ch. 07).
- [ ] Case-insensitive name collisions as a link error from 44.10
  (Tests/Bugs/FORT-793952-CaseInsensitiveNameCollisions.versetest) are not
  documented for the same reason.

### Smaller gaps
- [ ] Overloading `logic` against `tuple(a, a)` (types triage item 22) belongs
  in chapter 06.
- [ ] `f(a:)b`, a qualifier after a call, is syntax error 3100
  (Tests/Syntax/QualifierAfterCall.versetest); belongs in chapter 16.
- [ ] A qualified or aliased `abstract` also makes a class non-concrete
  (Tests/Attributes/abstract.versetest).
- [ ] Chapter 07's `case` section does not state the literal-pattern rule
  (3617); chapter 01 does.
- [ ] The markup syntax section sits in chapter 12 "Annotations and Metadata"
  for want of a better home.
- [ ] Chapter 16 snippet 15 shows a module-scoped `var GlobalCounter` that the
  harness compiles as a local inside `assert:`.

### API reference
- [ ] 55 override sections are empty: the `On…Internal` lifecycle overrides and
  the `day_of_week` / `month_of_year` enumerators.
- [ ] New prose for Input, Perception, teams, occupancy, `playable` and `clock`
  was written from the Verse declarations and comments, not from the C++.
- [ ] `DEVELOPMENT.md` says `docs/api/` is gitignored, but
  `docs/api/verse_runtime_api.html` is tracked.

## Compiler issues found while updating

- A parametric function defined inside a function body loses its
  `where t:subtype(comparable)` bound when `t` is used as a map key (3509). The
  same definition at module scope compiles.
- Casting through a parametric class's type parameter,
  `t[Item]` with `t:castable_subtype(component)`, compiles but aborts the VM
  with "VCell subtype without `SubsumesImpl` override called!"
  (VVMCell.cpp:147). Chapter 10 warns about it and shows a field-based
  alternative.
- A second `Signal` on an already-signaled `sticky_event` is a VM assertion.
