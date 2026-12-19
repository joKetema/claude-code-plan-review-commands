# Free Claude Code Slash Commands for Planning and Code Review

Two Claude Code slash commands and a CLAUDE.md template, free to use. Each command's prompt was run once on a small demo repo, and the saved output of both runs is in `outputs/`, so you can read what they actually produced before you try them.

This is a free sample of a paid kit. The full **Claude Code Production Starter Kit** has eight commands, a 19-page walkthrough, the demo repo with its git history, and the saved output of every run. It costs $19 on Gumroad: https://steadyfern.gumroad.com/l/claude-code-starter-kit

You don't need the paid kit to use anything in this repo.

## What's here

| Path | What it is |
|---|---|
| `commands/plan.md` | `/plan`: turns a feature request into a written, testable plan and commits only the plan file. Changes no source or test files. |
| `commands/review.md` | `/review`: reviews everything since the last tag (or a ref you give it), security first, and commits a review file. Edits no code. |
| `CLAUDE.md.template` | A project memory file. Both commands read it first for your test command, layout and rules. |
| `outputs/` | The exact prompt, Claude's reply and the repo state for each of the two runs, plus `00-run-harness.md`, which explains how the runs were done. |

## Install

1. Copy `commands/plan.md` and `commands/review.md` to `.claude/commands/` in your repo.
2. Copy `CLAUDE.md.template` to `CLAUDE.md` at your repo root and fill in every section, above all the test command.
3. Open each command and edit its `allowed-tools` line for your stack. As shipped, its shell entries pre-approve only read-only git commands and the Python test runner. Anything else is not pre-approved, but whether Claude Code then asks you depends on your own permission settings, so check them. A Node project, for example, would swap the `python -m unittest` entries for its own test command.
4. Try it on a branch:

```
/plan add a CSV export for invoices
/review
```

Neither command pushes. Each commits only the one file it writes (`docs/plans/<slug>.md` or `docs/reviews/<date>-<sha>.md`).

## What the two runs showed

The demo repo is Expensely, a small Python command-line expense tracker. It is part of the paid kit, not this repo, so file and line references in the outputs point at code you won't find here.

`/plan` was asked to add a monthly budget per category. Its reply (`outputs/01-plan.output.md`):
- wrote and committed a plan with 9 steps and 40 named tests;
- found two existing bugs while reading the code and confirmed both by running them: an amount of "1e30" crashed with an uncaught `decimal.InvalidOperation`, and a short CSV row crashed the CLI with a traceback;
- flagged that its design stretched one of the project's own CLAUDE.md rules, and said so rather than quietly bending it.

`/review` then reviewed the feature after it was built. Its reply (`outputs/04-review.output.md`) ended `VERDICT: fix first`, with one BLOCKER: an amount below one cent rounded to 0.00 after the "must be positive" check had passed, which left the budgets file in a state only a hand edit could fix. It also flagged terminal control characters in category names, missing size limits, CSV formula injection in an existing export, and over-broad `allowed-tools` lines in the commands themselves.

That last finding was about these command files. The `allowed-tools` lines were then narrowed by hand to read-only git commands and the test runner, and the files in this repo are the narrowed versions. The review's output still describes the older lines, because the outputs are saved unedited.

## Good to know

- The prompts were run in a Claude session, not typed as live slash commands, so the `allowed-tools` lines were not exercised. `outputs/00-run-harness.md` says exactly how the runs were done.
- Claude Code's output varies between runs. Read what it writes before you commit or ship.

## License

MIT, see `LICENSE`. This covers the files in this repo only. The paid kit has its own license.
