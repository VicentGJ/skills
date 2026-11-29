# Adversarial review

Review the diff in rounds. Each round goes to a fresh subagent that judges the
change; you fix it.

## Brief

Give each reviewer:

- The absolute path of `../pragmatic-review/SKILL.md` from this skill's folder
  as its method, and of `references/design.md` and `references/testing.md` as
  its bar.
- The goal and the agreed requirements: the request, or the interview answers.
- The base and head of the diff, and the QA captures.
- From the second round on, the findings you rejected in earlier rounds, each
  with its reason.

Never include your reasoning for the implementation. End the brief with:

> Review as a skeptical but pragmatic reviewer. Assume the change is bigger,
> more complex, or more wrong than it needs to be, or has side effects nobody
> designed for, and prove it. Give each finding a location and evidence. Run
> checks when they settle a doubt, but edit nothing. Raise a rejected finding
> again only by refuting its reason. No findings is a valid result.

## Judge the findings

Fix each defect. Apply each simplification that preserves the outcome. Reject
the rest with a reason. Rerun the verification each fix affects.

## Rounds

Decide after each round by what its fixes changed:

- Nothing applied: stop.
- The fixes added significant code or changed behavior: run another round.
- Otherwise (only simplifications, or fixes under 30 net lines with no
  behavior risk): stop after the second round.
