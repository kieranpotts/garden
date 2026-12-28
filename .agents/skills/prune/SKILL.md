---
name: prune
description: >-
  Make small, self-evident improvements to how one entry reads — cutting
  waffle, smoothing awkward phrasing, dropping repetition, and moving a
  paragraph to a better home — without changing what it says. Use this skill
  when the user says something like "prune agent.adoc", "give this page a
  once-over — prune the waffle and move things about", or asks to prune a
  specific section of an entry. Do not use it to add content, fix links, or
  apply style-guide rules.
compatibility: requires Read, Edit
license: CC0-1.0
---

# Prune

Make small, self-evident improvements to how one entry reads. Pruning cuts
waffle, smooths awkward phrasing, drops repetition, and moves a paragraph to a
better home — changing how the entry reads, never what it says.

## Parameters

Infer the inputs from the conversation, working directory, and environment.
Do not prompt the user. If a required input is missing or ambiguous, stop and
report what you need.

- **Target entry (REQUIRED)** — A single file under `src/modules/ROOT/pages/`.
  The page may be referenced by its title, which you will need to resolve to its
  kebab-case filename.

- **Focus (OPTIONAL)** — A section of the entry the user wants pruned, eg.
  "prune the section on AI agents". Defaults to the whole entry.

## Success criteria

- The entry MUST read tighter and better ordered than before, with no waffle
  or local repetition a careful read would still catch.

- The entry's meaning and voice MUST be unchanged. Only the expression and
  the arrangement move.

- Content MUST NOT have moved to or from another entry, and entries MUST NOT
  have been created, merged, or deleted.

- `xref:` targets, bracketed terms, and maturity emojis MUST NOT have changed.
  These belong to structural and style passes, and mixing them into a freeform
  diff makes the prune impossible to review.

- You MUST NOT stage, commit, or push anything.

## Step-by-step instructions

1.  Read the target entry in full, and understand what it is about before
    touching it.

2.  Work through the entry applying small improvements in place. Keep each
    change small enough that its merit is self-evident on reading the diff.

3.  Report the edits you made and why. Group them where it helps, eg.
    pruned, smoothed, moved, de-duplicated.

## Rules

- You SHOULD make only changes that are self-evidently improvements.

  A prune is approved by reading the diff, so every edit must justify itself
  at a glance. Anything needing an argument is too big for this pass.

- In scope: you MAY cut filler and padding, fix clumsy sentences and tangled
  clauses, remove a sentence that repeats something said elsewhere in the
  entry, reorder paragraphs for flow, pull a stray point into a section it
  sits better in, merge two half-empty bullets, and split a run-on bullet.

- Out of scope: you MUST NOT repair cross-references, pseudo-links, orphans,
  or maturity emoji; you MUST NOT apply style-guide conventions such as dash,
  colon, casing, or bold rules; and you MUST NOT add new content, even where
  the entry is plainly a stub.

  Each of those is a separate pass, and each produces a differently shaped
  diff. Keeping them apart is what makes any of them reviewable.

- You MUST NOT change meaning.

  Where tightening a sentence could shift what it asserts, leave the
  sentence alone. A slightly baggy true statement beats a crisp wrong one.

- You SHOULD preserve the author's voice.

  Match the existing tone and phrasing conventions rather than imposing your
  own register.

- You MUST stay within the target entry.

  Do not edit any other file, and do not create, delete, or merge entries.

- You MUST NOT stage, commit, or push.

  Leave every change in the Git working tree. Reviewing the diff is how the
  user approves the work, so it stands in for any mid-flow prompt.

## Edge cases

- If the entry is too thin to prune, then say so and stop. A stub has no waffle
  to cut, and padding it out is a different job with a different scope.

- If a paragraph would sit better on a different entry entirely, then do not
  move it. Report it as a candidate for a linking or restructuring pass — moving
  content between entries changes both, which is outside this skill's
  single-entry boundary.
