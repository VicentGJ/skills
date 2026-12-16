---
name: pragmatic-review
description: Explain what a change does, assess complexity file by file, challenge unnecessary machinery, and evaluate its fit with the codebase and the stack's documented use, with evidence.
disable-model-invocation: true
---

# Pragmatic review

Invoking this skill asks for the full review below, even when there is nothing
to fix. Find the PR, branch, diff, or merge conflict from the invocation and
the conversation. Ask only when the target is unclear. Analyze only, unless
the user also asks you to implement changes or publish the review.

Steps 1 to 3 are your analysis. Keep them internal. Step 4 is the report.

## 1. Find out what the change actually does

Pin the head and base you review. Read the request, any `AGENTS.md` or
`CLAUDE.md`, architecture docs, and the code the change connects to. Follow
each changed operation through its callers and owners, into related
repositories or branches when needed. The code tells you the behavior. The PR
description only tells you the intent, which you check against the code.

Work out what users, operators, and other clients see before and after the
change. Cover state, failures and recovery, compatibility, configuration, and
deployment. Keep apart what the change must achieve and how it chose to
achieve it. Keep apart merged code and behavior someone verified in a
deployment or on real hardware. For a merge conflict, work out what each side
intended and what the resolution must keep.

**Done when:** you can say, with evidence, what each changed operation did
before and does now. Any gap left needs a product decision or evidence you
cannot get.

## 2. Weigh the complexity

Read every changed file, including tests, docs, configuration, and generated
files. For each, note what it does for the outcome and what complexity it adds
or removes. Line counts are context, not the assessment.

For each new mechanism, find the closest existing code, library, or framework
feature that already does this job. Compare extending it with the new
structure: who writes the data, who reads it, how they stay in sync, how it
recovers from failure. When a simpler version exists, make it concrete: what
to remove, inline, merge, or hand to existing code, and why the outcome stays
the same. When complexity is needed, say why. Never recommend deleting
something just because it is code.

Judge each test by the regression it catches, how likely and how costly that
regression is, and whether existing tests already catch it. Count fixtures,
mocks, and production hooks added only for tests as part of its cost. For
trivial rendering or formatting, prefer one assertion in an existing scenario.
Recommend removing tests that only exercise framework states or mirror the
implementation, and any production hook that exists only for them. Keep extra
tests only for the real risk they cover.

Keep docs that explain a constraint the code cannot show. Flag docs that
restate the code. Follow the repository's own testing and docs policies.

Check ownership, boundaries, dependencies, public contracts, and existing
patterns against the documented architecture rules. For a violation, cite the
rule and the location. Mark conventions you inferred, and your own
preferences, as such. Keep apart problems this change introduces and problems
it inherits. Respect tradeoffs the product already accepted.

Check how the change uses the stack's frameworks and libraries against their
official docs, and against their source where the docs are silent. Does it use
the documented mechanism for the job, work around it, or rebuild it? Where the
change stops short of integrating with part of the stack, find out whether
that work is planned elsewhere or simply missing.

**Done when:** every changed file is accounted for, and each important
mechanism is marked keep, simplify, or remove with a reason, or left as a
specific open question.

## 3. Test your findings

For each possible finding, establish what triggers it, what the right behavior
is and where that is defined, what goes wrong, and whether this change causes
it. Try to disprove it with the guards, constraints, and recovery that really
exist. When one finding reveals a pattern, look for it across the rest of the
change and its callers.

Run focused checks, within the project's rules, to settle real doubts. Keep
apart what you read in code, what tests showed, what you saw at runtime, and
what was accepted in production. Weigh how likely, how severe, how recoverable,
and how widespread a problem is against the cost of fixing it. Keep defects,
simplifications, and architecture violations apart. Whether a finding blocks
the merge is a separate question from how urgent it is. Change your
conclusion when new evidence or a clarified intent changes its basis.

**Done when:** each finding is backed and worth acting on, or narrowed to the
exact evidence or decision still needed. Drop discarded candidates and your
investigation notes from the report.

## 4. Write the report

The report has two layers. The explanation tells the reader what to do and
why. The details give them what they need to act on it. Never copy the shape
of your analysis into the report: trigger, expectation, consequence, and
attribution are how you decided, not how you explain.

### Explanation

Write it following the `pragmatic-prose` skill: read
`../pragmatic-prose/SKILL.md` from this skill's folder before drafting. The
reader knows the product but has not read the code. Answer, in the user's
words, every question they asked with the invocation. Cover these points, in
this order:

1. **Decision.** One or two sentences: merge, simplify first, or fix first,
   and the main reason, in terms of what users get. Leave how you verified it
   to the details.
2. **What the change does.** What users and operators get today and after the
   change, as outcomes. Not how the code achieves them.
3. **Each problem**, blocking ones first, in this order:
   - the rule or intent at stake, in plain words;
   - what goes wrong, for whom, and when;
   - why it happens;
   - how you know, in one sentence;
   - the fix, as an idea.

   Simplifications are problems too, and each one belongs here even when it
   is not blocking: what could be simpler, what the simpler version looks
   like in plain words, and why users would see no difference. With no
   problems, say so in one sentence.

Use the words of the product and its users. Leave code names, line numbers,
API fields, commit hashes, and test results to the details. Use the
distinctions from your analysis (new or inherited, blocking or urgent, merged
or deployed) to decide. Mention one only when it changes what the reader
should do.

### Details

Under a `Details` heading, for the reader who acts on the review:

1. **Per problem.** The location as links, the exact code-level fix, a
   before/after `diff` block for each simplification, any test to add, and
   whether it blocks the merge.
2. **Architectural fit.** Does the change follow this codebase's architecture?
   Back each violation or improvement with the rule and location. Without
   documented rules, say what evidence supports the convention you inferred.
   Then, for each framework or library the change leans on, whether it uses
   it the way the docs intend, linking the pages you checked, and any
   integration left for later.
3. **File by file.** A table with columns for file, what it does for the
   change, lines added and removed when available, and keep, simplify, or
   remove. Keep each cell to a few words. Include every changed file. Group
   only equivalent mechanical or generated changes, naming the files.
4. **Verification and limits.** What you checked and how, including the
   docs you read, and what you could not check.

Keep every part even when there is nothing to fix. Scale the length to the
size of the change and to any brevity the user asks for.
