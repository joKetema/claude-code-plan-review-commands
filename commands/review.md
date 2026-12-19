---
description: Code review of everything since the last release (or a given ref). Security first. Writes and commits a review file, edits no code.
argument-hint: "[base git ref, defaults to the latest tag]"
allowed-tools: Read, Grep, Glob, Write, Bash(git describe:*), Bash(git diff:*), Bash(git log:*), Bash(git show:*), Bash(python -m unittest:*), Bash(python3 -m unittest:*)
---

Review the changes between the base and HEAD. Don't edit source or tests.

Argument (blank means none was given): $ARGUMENTS

Base: the argument if one was given, otherwise `git describe --tags --abbrev=0`.

## Steps
1. `git log --oneline <base>..HEAD` and `git diff <base>..HEAD`. Read every changed file in
   full, not only the diff hunks, plus anything the changed code calls.
2. Run the test command from `CLAUDE.md` once and note the result.
3. Check, in this order:
   - **Security**: untrusted input reaching files, shells, SQL, HTML, terminals or
     spreadsheets (CSV formula injection counts), path traversal, secrets in code or logs,
     unsafe deserialisation, missing size limits, over-broad tool permissions in `.claude/`.
   - **Correctness**: logic errors, off-by-one, wrong types, money rounding, time zones and
     dates, error paths that swallow failures.
   - **Tests**: does each new behaviour have a test? Name the edge cases that are missing.
   - **Project rules**: anything that breaks a rule in `CLAUDE.md`.
   - **Clarity**: names, dead code, duplication. Keep this section short.
4. Write `docs/reviews/<YYYY-MM-DD>-<short HEAD sha>.md` with the findings, then commit only
   that file: `git add docs/reviews/<file>` and `git commit -m "docs(review): <short sha>"`.

## Output format
Each finding: severity (BLOCKER / SHOULD FIX / NIT), `file:line`, what's wrong, why it
matters, and a concrete fix. Report pre-existing problems you notice in touched files too,
marked "pre-existing". End with a verdict line: `VERDICT: ship`, `VERDICT: fix first`, or
`VERDICT: needs discussion`, and print the review file's path.
