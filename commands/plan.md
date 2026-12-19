---
description: Turn a feature request into a written, testable implementation plan and commit it. Changes no source or test files.
argument-hint: <the feature or change to plan>
allowed-tools: Read, Grep, Glob, Write, Bash(git status:*), Bash(git log:*), Bash(git diff:*), Bash(git ls-files:*), Bash(python -m unittest:*), Bash(python3 -m unittest:*)
---

You are planning this change. Do not edit any source or test file in this command.

## Request
$ARGUMENTS

## Steps
1. Read `CLAUDE.md` and follow its rules. If there is none, say so and infer conventions from the code.
2. Find every file the change touches. Read them; don't guess at code you haven't opened.
3. If the request is ambiguous in a way that changes the design, list the open questions,
   pick the most reasonable default for each, and say which default you picked.
4. Write the plan to `docs/plans/<short-kebab-slug>.md` (create the folder if needed) using
   exactly the sections below.
5. Commit only the plan file: `git add docs/plans/<file>` then
   `git commit -m "docs(plan): <slug>"`. Never push.
6. Finish by printing the plan's path, the commit hash and a five-line summary.

## Plan sections
- **Goal** — one or two sentences, in user terms.
- **Out of scope** — what this change deliberately does not do.
- **Assumptions and decisions** — each with a one-line reason.
- **Changes** — file by file: what changes and why. Name new functions with signatures.
- **Test plan** — the failing tests to write first, by file and test name. Include happy path,
  bad input, boundaries (empty, zero, very large, duplicates) and any error path.
- **Security notes** — untrusted input, injection, file paths, secrets, data loss. Write
  "none found" only after you have checked each one.
- **Risks and rollback** — what could break, how you'd notice, how to undo.
- **Steps** — a numbered, ordered checklist small enough that each step leaves tests green.
