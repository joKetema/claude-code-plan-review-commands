Reviewed v0.1.0..fd031e5 (3 commits: the slash commands, the budgets plan, and the monthly budgets feature). I ran the test suite once and all 54 tests passed. I reproduced every finding below with the CLI.

**Security**
- SHOULD FIX `expensely/cli.py:65`, `:101`: category names go to the terminal unfiltered. A category containing `\x1b[31m` paints both stdout and stderr, and a hand-edited budgets file can do the same. Fix: in `_parse_category`, reject Unicode `C*` characters and cap the length.
- SHOULD FIX `expensely/models.py:36-41`, `expensely/store.py:63-73`: there are no size limits. `budget` accepts a 100 KB category. A budgets-file field over 131,072 chars raises `csv.Error` and crashes with a traceback, because it isn't caught as a ValidationError. Fix: add `MAX_CATEGORY`, and catch `csv.Error` in `load_budgets` and re-raise it as ValidationError.
- SHOULD FIX `.claude/commands/*.md:4`: several commands allow more than they need:
  - `git tag:*` in release and regress allows `git tag -d`, which breaks the CLAUDE.md "never delete tags" rule.
  - `git commit:*` allows `--amend` and `-a`.
  - `git add:*` allows `-A`.
  - `git branch:*` allows `-D`.
  - regress allows `tar:*` and a wildcard `rm -rf`.

  Fix: narrow each one to the exact form the command uses.
- SHOULD FIX (pre-existing) `expensely/report.py:41-48`: `export` allows CSV formula injection. A description like `=HYPERLINK(...)` is exported as-is.

**Correctness**
- BLOCKER `expensely/models.py:26-31`: an amount below one cent rounds to 0.00 after the "must be positive" check has already passed. `budget food 0.004` saves `food,0.00`, and from then on:
  - `summary` exits 2;
  - `budget food --clear` and `budget food 5` also fail.

  The only way out is editing the file by hand. Expenses have the same flaw (pre-existing): `add ... 0.004` makes every later command crash. Fix: round first, then check that the amount is at least 0.01.
- SHOULD FIX `expensely/cli.py:118`: errors loading the expenses file crash with a traceback (pre-existing). The new one-billion cap makes it worse: an expenses file from 0.1.0 with an amount like `5000000000` now breaks list, summary, add and export.
- SHOULD FIX (pre-existing) `expensely/report.py:20-24`: `by_month` adds up the same month from different years.
- NITs:
  - `--month` is only checked after the expenses file loads.
  - A budgets file with a byte-order mark (BOM), as some spreadsheets save it, is rejected.
  - The rounding mode is implicit (half-even).
  - `--file .` crashes in `budget_path`.

**Tests**: every new behaviour has tests. These edge cases are missing:
- amounts below one cent, with a save/load round trip;
- categories with control characters, and an overlong category;
- a budgets file with an oversized field, and one with a BOM;
- `budget --clear` with no category;
- an exact-output check of the budget listing;
- an existing expense above the one-billion cap;
- `--month` for a month with no expenses.

**Project rules**: `Budget` validation lives outside `Expense.from_strings`. The plan chose this on purpose (decision 9), so I suggest rewording the CLAUDE.md rule. The version numbers match and CHANGELOG has an entry.

**Clarity**: `cli.py` imports the private `_parse_category`. The second `quantize` try/except can no longer fire. The `ValidationError` docstring still talks only about Expense.

I committed only the review file, as `93be7c6 docs(review): fd031e5`. No source or test files were changed.

VERDICT: fix first

<demo-repo>/docs/reviews/2026-12-18-fd031e5.md
