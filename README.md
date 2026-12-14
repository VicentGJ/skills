# Skills

Personal agent skills for practical engineering work.

## Install

Install every skill for your user with the [skills CLI](https://skills.sh/docs):

```sh
npx skills add VicentGJ/skills -g -a claude-code -a codex -y
```

This puts the skills in `~/.agents/skills/`, which Codex reads, and symlinks them into `~/.claude/skills/` for Claude Code. Selecting `codex` is what places them under `.agents`; with `-a claude-code` alone, the CLI copies them into `~/.claude/skills/` instead. Drop `-g` to install into the current project, or drop `-y` to pick skills and agents interactively.

`pragmatic-mode` runs `pragmatic-review` as its adversarial review step, and both write their reports and PR text with `pragmatic-prose`, so install all three.

## Available skills

- [pragmatic-mode](skills/pragmatic-mode/SKILL.md): a working mode, not a one-off utility. Once invoked, the agent follows it for the rest of the session: requirements interview, UI prototypes to pick from, minimal implementation that extends existing systems, visual QA with captured evidence and a compact E2E suite, adversarial review rounds with `pragmatic-review`, and a PR.
- [pragmatic-review](skills/pragmatic-review/SKILL.md): explain functional changes, assess complexity file by file, challenge unnecessary machinery, and evaluate architectural fit with evidence. Invoke it explicitly with the change or PR to review.
- [pragmatic-comments](skills/pragmatic-comments/SKILL.md): cut code comment slop. Drops comments that restate the code or narrate its design, and keeps only API docs and clarifications of real ambiguity, written so they cannot go stale. Applies while writing code, or cleans up a diff or a whole PR on request.
- [pragmatic-prose](skills/pragmatic-prose/SKILL.md): write review comments, PR summaries, docs sections and agent instructions as plain, paste-ready prose. Leads with the point, links cause and effect, and drops headings, lists, hedges and anything the reader won't act on.

## Turn pragmatic mode on for a repository

Invoke `/pragmatic-mode` (Claude Code, Cursor) or `$pragmatic-mode` (Codex) at the start of a session. To apply it to every session in a repository, add this line to its `AGENTS.md` or `CLAUDE.md`:

```md
For any task that changes code, follow the `pragmatic-mode` skill.
```

## Layout

Each skill lives in `skills/<name>/SKILL.md` with YAML `name` and `description` fields. Optional supporting files belong alongside it. `agents/openai.yaml` preserves Codex-specific invocation settings.
