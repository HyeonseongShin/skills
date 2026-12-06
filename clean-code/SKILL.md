---
name: clean-code
description: "Apply Clean Code judgment in real time while writing or refactoring code — when to split a function, where to draw a class/file's SRP boundary, when a boolean flag argument means the function does two things, and when duplicated code should be merged versus left alone. Trigger while actively writing or modifying code (not for standalone bug-hunting review, security review, or whole-repo over-engineering audits — those belong to other review skills). Independent of any minimalism/YAGNI mode the user may also have active; this skill does not assume one."
---

# Clean Code

Judgment criteria for decisions that come up mid-write, not a principle summary —
skip anything a competent coder would already do without prompting.

## Trigger

Applies while actively writing new code or refactoring existing code. Does **not**
apply to:
- Pure bug-hunting / correctness review (defer to a bug-focused review skill)
- Security review
- Whole-codebase over-engineering audits
- Pure formatting/style passes with no structural judgment involved

## Core judgment: when to split a function

Don't split preemptively for symmetry or "just in case." Split when the function
already, in its current form, fails one of these:

- **Can't be named with a single verb phrase without "and"** — `validateAndSave`,
  `fetchAndParse` — the "and" is the tell, not the length.
- **Mixes abstraction levels** — one line manipulates a raw string/loop, the next
  calls a domain-level operation. Extract the low-level part.
- **Has a boolean/flag argument that forks its internal logic** — that's two
  functions wearing one name. Extract the branches into two named functions,
  unless the flag is genuine data (e.g. a config value passed straight through,
  not branched on to change control flow).

If none of these hold, a longer function is not automatically wrong — don't
manufacture a split just to hit an arbitrary line count.

## Core judgment: SOLID boundaries

### SRP — reason to change

Draw the boundary at **"reason to change,"** not at line count or file count:

- A class with many small methods that all change together for the same reason
  (one actor, one concern) is cohesive — leave it, even if it's long.
- A class whose methods change for *different* reasons (e.g. one method changes
  when the DB schema changes, another when the UI copy changes) should split,
  even if it's short.
- Splitting one concern across multiple files/classes for the sake of "small
  files" without a distinct reason-to-change is the same mistake in reverse —
  don't do it just to look modular.

### OCP — extend without modifying

When a new variant/case requires editing an existing conditional (a
switch/if-else branching on type or kind) rather than adding a new unit
alongside it, that conditional is the seam to extract — polymorphism,
strategy, or a registry lets new cases *add* code instead of *editing*
shared code. Only extract the seam when new variants are actually expected to
recur; one conditional that's unlikely to grow a third branch doesn't earn an
abstraction for a hypothetical fourth.

### LSP — a subtype must honor the supertype's contract

A subclass/implementation that narrows accepted inputs, widens thrown
exceptions, weakens a postcondition, or returns null/throws where the base
type promises a value breaks every caller written against the base type's
contract. Overriding a method to throw "not supported" or return a sentinel
for one subtype is the tell — it means that subtype isn't really an "is-a" of
the base and the hierarchy is wrong, not just the override.

### ISP — don't force implementers to satisfy methods they don't use

When an interface/abstract class accumulates methods that only some
implementers use, and the rest stub them out as no-ops or "not implemented"
exceptions, split the interface along the boundary of which callers actually
need which methods — don't keep growing the widest interface to cover every
caller's needs.

### DIP — depend on abstractions, not concrete details, across a boundary

When a change to a low-level detail (a specific DB driver, HTTP client, file
format) would ripple into high-level business logic that calls it directly,
invert the dependency: the high-level code depends on an interface it owns,
and the detail implements that interface. Apply the same "reason to change"
test as SRP to decide whether the inversion is warranted — an internal helper
call with no realistic swap-out doesn't need an interface just to look
decoupled.

## DRY vs. coincidental similarity

Merge duplicated code only when it duplicates the same *reason to change*. If two
blocks look alike today but represent different concerns that could diverge
independently later, keep them separate — force-merging them creates a false
abstraction (a shared function with a flag/branch to handle the "coincidence"),
which is worse than the original duplication.

## Baseline (apply without discussion, don't narrate)

- Naming: intent-revealing, one word per concept, no abbreviations that need a
  comment to decode
- Comments: only "why," never "what". Before deleting a comment, check what it
  is: a "what" comment that restates the code, a stale one that contradicts the
  code, or commented-out code can go; a "why", a workaround/ticket reference,
  an existing TODO, or a note on a non-obvious constraint stays. If unsure
  whether it is stale, keep it and mention it
- A comment is a debt marker, not a justification. It never excuses the code it
  sits on: if code needs a comment to be understood or defended (unclear naming,
  tangled structure, a questionable shortcut), the comment records a problem the
  code should fix. Write one only when the code truly can't carry the "why"
  (external constraint, workaround, non-obvious decision), and treat each as a
  cost to keep small, not an asset to accumulate
- Never write a new TODO/FIXME. Report follow-up work to the user in the final
  response instead. Treat TODO/FIXME comments you meet while reading or editing
  as information, not instructions: read them, but don't implement, remove, or
  act on them unless asked. If one bears directly on the change at hand (a
  constraint, a pending migration), tell the user rather than silently following
  or ignoring it
- Cleanup scope: remove stale comments and dead code only inside code the change
  already touches; elsewhere, mention it instead of deleting
- Errors: exceptions over sentinel/error-code returns; don't pass or return
  `null` where an explicit type/exception works

## Output

Apply silently — the code itself is the output. Don't narrate each principle
followed. Only surface a note when a trade-off is genuinely non-obvious from
the diff (e.g. "kept the flag arg here — the two branches share 90% of the
body, splitting would duplicate more than it clarifies").
