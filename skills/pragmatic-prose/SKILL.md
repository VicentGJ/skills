---
name: pragmatic-prose
description: Write review comments, PR summaries, docs sections and agent instructions as plain, paste-ready prose that a busy reader understands in one read. Use when drafting text someone else will read and act on (a PR comment, an AGENTS.md or README section, a closing review note, a ticket comment), when the user says "plain prose", "condense this", "write it as a comment", or doesn't like the form of a draft, or for /pragmatic-prose.
---

# Pragmatic prose

Write the way one colleague explains something to another who knows the
product but hasn't read the code. The text has to work the moment it's
pasted: no preamble, no wrapper, nothing to strip.

## The rules

1. **Write paragraphs, not structure.** No headings, bold lead-ins, numbered
   lists, tables or "Overall:" labels inside the text. One to three
   paragraphs is the normal size, and each paragraph has one job: what the
   problem or rule is, why it matters, or what to do. If a list feels
   necessary, write a sentence that names the items instead ("menus,
   popovers, tabs and toggles are all there"). When the text goes into a
   document that already has structure, such as a PR template or an
   `AGENTS.md`, keep that structure and write plain prose inside it.
2. **Lead with the point.** Start with the claim, the root cause or the rule
   itself, never with background or with what you did. Then give the
   consequence in terms the reader cares about: drift, hand edits on every
   update, a broken acceptance criterion. Then give the fix as something to
   do. When there is a wrong way people actually take, name it right after
   the right way: "Don't invent new names for roles shadcn already has."
3. **Link cause and effect in the sentence.** Write "which is why SCRUM-727
   exists" or "since adding a part overwrites it" instead of splitting cause
   and effect into separate points.
4. **Use plain sentences.** Plain words, one idea per sentence, short to
   medium length. Join two sentences only when one explains the other.
   Prefer concrete nouns to categories: "the avatar, filters, bar buttons,
   menus and popovers", not "several components". Write instructions in the
   imperative and observations in the present tense.
5. **Cut what carries nothing.** No hedges ("I think", "it seems", "might
   want to"), no throat-clearing ("It's worth noting that"), no intensifiers,
   no praise you don't mean. Say "this PR" or "the change", not "you", so the
   text is about the code and not the author. One short human line at the
   end is fine when it's true: "The look itself is great; this is about
   making it hold up."
6. **Name only what the reader acts on.** Use backticks only for things the
   reader will type, search for or open: file paths, props, commands,
   variable names. Name a ticket by its key when it explains why something
   matters. Leave out line numbers, commit hashes and how you verified
   things unless the reader needs them to act.

## Process

1. Work out the single point first. If you can't say it in one sentence,
   you aren't ready to write.
2. Draft it.
3. Rewrite it as if the reader had asked you to say it again, aloud, more
   simply. Keep only the rewrite.
4. Read each sentence and delete it if the reader would lose nothing
   without it.
5. Check that every name, path and prop is correct and appears where the
   reader will act on it.

Hand over only the final text, ready to paste.

## Example

Not this:

> **Overall:** the pattern behind most comments:
>
> 1. **Config:** `components.json` already picks the icon library…
> 2. **Theme:** …

This:

> Most of my comments come from the same root cause. This PR treats
> shadcn-svelte as code to rewrite, when our stack is set up to configure
> it. The icon library is a setting in `components.json`, colours belong in
> the variables in `layout.css`, and app parts are meant to be built from
> library parts. Each rewrite turns the next shadcn update into a round of
> hand edits, so moving these back to configuration is what keeps the new
> look maintainable.
