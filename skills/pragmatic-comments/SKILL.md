---
name: pragmatic-comments
description: Cut code comment slop. Remove comments that restate the code or narrate how it was designed, and keep only API docs and clarifications of real ambiguity, written so they cannot go stale. Use when writing or reviewing code, when the user says "comment slop", "too many comments", "clean the comments", or for /pragmatic-comments.
---

# Pragmatic comments

A comment has to earn its place in the diff. Most comments an agent writes
don't: they repeat what the code already says, or they tell the story of how
the code came to be. Both go stale the moment someone edits the code, and both
pollute every diff that touches them.

## The rules

1. **Don't restate the code.** If a comment explains what the next lines do,
   says what a name already says, or copies a value, type, or condition from
   the code, delete it. When the code is the source of truth, a comment that
   repeats it can only drift.
2. **Don't reflect the design process.** No history, no reasoning trail, no
   talking to the reviewer: "now uses X", "changed from Y", "we decided",
   "as discussed", "fix for the review", "previously", "new:", "TODO: maybe".
   That belongs in the commit message or the PR, not in the code.
3. **Keep only two kinds of comment:**
   - **API docs**: the contract of a public function, type, or endpoint that
     callers can't see from the signature: what it guarantees, which errors it
     throws and when, units, side effects.
   - **Real ambiguity**: why the code does something a competent reader would
     otherwise "fix": a workaround for an external bug, a constraint from
     outside the codebase, an ordering that matters, a surprising edge case.
4. **Make every kept comment stale-proof.** State things that stay true as
   long as the code exists. Don't copy numbers, names, or lists from the code.
   Point to the source of an outside constraint (issue link, spec section)
   instead of retelling it. If a comment would need updating when nearby code
   changes, rewrite it or drop it.

Before writing a comment to explain unclear code, try making the code clear
instead: a better name, an extracted function, a named constant. The comment
is the fallback.

## While writing code

Apply the rules as you write. Don't add a comment and plan to clean it later.

## Cleaning up

Scope is the current change: comments the diff adds or edits. Extend to the
whole PR or branch when asked. Leave older comments outside the scope alone
unless the user asks.

1. List every comment the scope adds or changes, docstrings included.
2. For each one, decide: **delete**, **rewrite** to meet rule 4, or **keep**.
   Push back on every comment. The default is delete.
3. Apply the changes. Touch only comments, plus a rename or extraction when
   that replaces a comment. Don't change behavior.
4. Report in a few lines: how many deleted, rewritten, and kept, and for each
   kept one, which of the two kinds it is.
