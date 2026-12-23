---
name: pragmatic-mode
description: Work in pragmatic mode on any code change. Close functional requirements with the user, prototype UI choices, build the smallest extension of existing systems, prove it with visual QA evidence and a compact E2E suite, review it adversarially, and finish with a PR. Use for /pragmatic-mode, $pragmatic-mode, or when repository instructions ask for this workflow.
---

# Pragmatic mode

Once invoked, this mode governs every task for the rest of the session, not
only the current message. Reread this file when a new task starts or after
context is compacted.

## Route the task

- **Feature**: new or changed user-facing behavior. Run steps 1 to 6.
- **Other code change**: bug fix, refactor, backend-only work, configuration.
  Run steps 3 to 6.
- **Read-only question**: answer it. No flow.

Copy the steps that apply into the todo list before doing anything else. With
no todo tool, keep the list in your reply and update it at each step.

## Gates

Align with the user at the start, deliver to them at the end, and work
autonomously in between. The start has two hard stops, both before production
code: the requirements answers (step 1) and the prototype pick (step 2). The
end is the PR.

- Skip step 1 when the request already closes the functional requirements. Ask
  only what is still open.
- Skip step 2 when the change has no UI or UX surface.
- After the gates, run to the PR without asking. Actions the agreed
  requirements call for proceed, irreversible ones included. Make every other
  implementation choice yourself and report it in the final reply.
- Stop only when the work needs a functional decision that the request and the
  agreed requirements do not settle. Ask it as in step 1, then continue.

## Flow

1. **Requirements.** Read the code the feature touches first, so you never ask
   what the code already answers. Ask at most five questions, the ones that
   close the functional requirements: who acts, what outcome they get, which
   rules decide edge cases, and what must stay unchanged. Stop and wait.
2. **Prototypes.** Build one variant for each materially different way to meet
   the answers. Let the open design choices set the number: a single prototype
   to confirm is right when the existing UI already points to one answer, and a
   wide-open flow earns more. Never add a variant to reach a count, or one that
   differs only in detail. Ground them in the real frontend code (its
   components, styles, and routes) with minimal implementation and no complete
   backend integration. Present them so the user can pick without running the
   app. If every variant is a single screen, attach the screenshots to the
   chat, each labelled with a letter. If any variant has several screens or
   states, build the flow board in
   [references/prototypes.md](references/prototypes.md). Stop and wait for the
   pick. The picked variant seeds step 3. Delete the others.
3. **Implement.** Read [references/design.md](references/design.md) before
   writing code. Make the smallest change that meets the requirements, by
   extending what exists.
4. **Verify.** Read [references/testing.md](references/testing.md) before adding,
   changing, or running tests. Do a visual QA pass over the real app with
   browser use, or computer use when browser use is unavailable, and attach
   the captures to the chat. Delivery is not done without them.
5. **Adversarial review.** Follow [references/review.md](references/review.md):
   a fresh skeptical reviewer per round, findings judged and applied by you,
   rounds repeated by what the fixes changed.
6. **PR.** Follow [references/pr.md](references/pr.md).

## Delegation

A subagent does not inherit this skill. Start every subagent brief with:
`Read <absolute path of this file> and follow its policies as a delegate. Skip
the gates and the PR; do only the task below.` Then give the goal and the task.
You own the delegate's work: review its diff before building on it. The
reviewer in step 5 gets its own brief, not this one.

## Writing

Write the text other people read, the PR description and the final reply,
following the `pragmatic-prose` skill: read `../pragmatic-prose/SKILL.md` from
this skill's folder before writing either. Keep the structure that
`references/pr.md` and the repository's PR template ask for, and write plain
prose inside it.

## Final reply

Lead with the goal. Then give the functional change, the QA captures, each
added test and the completed outcome it proves, what the review found, what
you applied, what you rejected and why, the PR link, and any material limits on what was verified.
