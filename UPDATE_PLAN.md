# Updating the book to a new Fortnite sync

A working plan for bringing the book in line with a fresh `fortniteMain` sync:
the compiler's test suite, the VM's behaviour, and the runtime API. The steps
are reusable; the "Current round" section at the bottom records where the
round in progress stands.

## Decisions

- Every feature is documented, including ones gated above the current release
  version. A gated feature carries a version note saying which Fortnite version
  it becomes available in.
- Version notes are kept only for versions above the current public release
  (44.10 as of 2026-12-18). Once a version has shipped, its notes are removed
  and the text describes the current behaviour alone; the history stays in
  git.
- Every new API declaration gets full override prose in
  `verse_api_overrides.md`, not just a stub.
- One chapter per commit, on `main`. Explanatory prose is never cut, and there
  are no bold label lead-ins.
- No compiler error or warning numbers in text a reader sees. The numbers
  live only in the hidden `versetest` harnesses, which pin them.
- The word "macro" is avoided: `class<...>` is "the `class` keyword".
- Snippet ids are never renumbered. `bin/renumber` only gives an id to a block
  that lacks one; do not pass `--all`.
- A finding is a hypothesis until the compiler agrees. Compile-check it as a
  scratch snippet before it becomes a task or is handed to an agent.

## Steps

1. **Freeze the baseline.** Wait for the sync to finish. Record the synced
   changelist, rebuild `VerseTestScriptCmdVM` (see `DEVELOPMENT.md`), and
   confirm the book is clean on `main`.

2. **Refresh `Tests/` as its own commit.** Wholesale copy from
   `Engine/Source/Programs/VerseTestScriptCmd/Tests`, then
   `bin/vtest Tests --verbose`, expecting 0 failures. The commit's diff is the
   worklist of added, removed and modified tests.

3. **Run the book against the new VM before editing anything.**
   `bin/extract_all`, then `bin/vtest` on the snippets. Every new failure is a
   claim in the book that the update made false. These come first.

4. **Re-probe the "can't do this" list.** Everything the book marks
   `NoCompile` or keeps display-only, and everything recorded as missing or
   rejected, may have shipped: `sticky_event`, `subscribable_event`,
   `modifier_stack`, `live` on class members, `GetCastableFinalSuperClass`, map
   comprehensions, the constructor-delegation crash, the operator-overloading
   limits. Each one that now works loses its warning and gets a real example.

5. **Triage the test diff into chapter work items.** Classify each changed
   test: new feature, changed semantics or error code, version-gated, or
   internal-only (`Bytecode`, `Bugs`, `Incremental`, `Native`, digest and
   incremental-build plumbing), which is skipped unless it pins user-visible
   behaviour. Map each item to a chapter. Re-verify the open items in `TODO.md`
   and fold them into the same list.

6. **API pass.** `bin/verse_api --verbose` gives three signals: parse warnings
   (the extractor needs fixing), override headings that match nothing (renames
   and removals), and "engine text changed" warnings (re-read the override).
   Then `bin/verse_api --stubs` appends the new declarations; write prose for
   each. Diff against the previous `build/verse_runtime_api.md` for an
   added/removed list, and save `bin/verse_api --json build/api.json` so the
   next round has a baseline.

7. **Write.** Regressions first, then new features, then the backlog. Every
   snippet tested.

8. **Close out.** Full extract and test run, `mkdocs build`, regenerate the API
   reference, rewrite `TODO.md` to what is still open, push.

## Current round (started 2026-12-17)

- Synced to about CL 61776608. Compiler at 61767421, test suite at 61773681.
- Previous `Tests/` refresh: 2026-09-11, plus a BitShift touch-up on
  2026-10-28.
- Test diff after the refresh: 341 files added, 638 modified, 1 deleted
  (`RuntimeWarningCallstack.versetest`).

Version notes use an admonition, `!!! note "Available from Fortnite 45.00"`,
whose body says what happened before that version.

For a behaviour change the title is "Changed in Fortnite X"; chapters 12 and 16
also use "Enforced from Fortnite X" for restrictions.

Progress:

- [x] 1. Baseline frozen, VM rebuilt
- [x] 2. `Tests/` refreshed and committed (8d2f88a; 976 of 976 pass)
- [x] 3. Book run against the new VM: 9 of 897 snippets failed, all fixed
- [x] 4. "Can't do this" list re-probed as part of the triage
- [x] 5. Test diff triaged: reports in `build/triage_*.md` (gitignored)
- [x] 6. API pass committed (3b35bca)
- [x] 7. Chapters 01 to 18 written, one commit each; 1069 snippets, 0 failures
- [ ] 8. Close out: `TODO.md` rewritten and `mkdocs build` clean; not yet
      pushed, pending the author's review

How the round was run, for next time: one triage agent per chapter area
(read-only, compile-checking each finding), then one writer per area working
from the triage file, then a review of every changed paragraph with
`build/prosecount.py` and `build/gone.py` and an independent re-run of the
snippets before each commit.

Not part of this work: `docs/00_overview.md` and `docs/index.md` carry
uncommitted prose edits made by someone else during the session. Leave them
unstaged.
