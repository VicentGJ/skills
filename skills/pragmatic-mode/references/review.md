# Adversarial review

Review the diff in rounds. Each round goes to a fresh subagent that judges the
change; you fix it.

## Brief

Send the reviewer this, filled in, and nothing else:

```
Method: <absolute path of ../pragmatic-review/SKILL.md>
Bar: <absolute paths of references/design.md and references/testing.md>
Goal: <the user's request, quoted; then the interview answers, if any>
Diff: <repository path>, <base>..<head>
QA captures: <paths>
Rejected: <from round two: "finding: reason", one line each>

Review adversarially: prove the change is bigger or more wrong than it needs
to be. Raise a rejected finding only by refuting its reason. No findings is a
valid result.
```

## Judge the findings

Fix each defect. Apply each simplification that preserves the outcome. Reject
the rest with a reason. Rerun the verification each fix affects.

## Rounds

Decide after each round by what its fixes changed:

- Nothing applied: stop.
- The fixes added significant code or changed behavior: run another round.
- Otherwise (only simplifications, or fixes under 30 net lines with no
  behavior risk): stop after the second round.
