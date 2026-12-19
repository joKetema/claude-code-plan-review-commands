Plan written and committed.

  docs/plans/category-monthly-budgets.md
  commit 18bfe0f  docs(plan): category-monthly-budgets   (not pushed)

Summary:
1. A new `budget` command sets a category's monthly limit (`budget food 300`), lists all limits (`budget` with no arguments) and removes one (`budget food --clear`). Limits are stored in a sidecar file, `<stem>.budgets.csv`, so the expenses CSV schema doesn't change.
2. `summary --by category` sends warnings to stderr when a category's spending in one calendar month is over its limit. That month is the current one unless you pass the new `--month YYYY-MM`. "Over" means strictly greater than the limit, and the exit code stays 0.
3. Validation goes in models.py as `Budget.from_strings` and `parse_month`. It shares `_parse_amount` and `_parse_category` with `Expense.from_strings`. CLAUDE.md says all validation lives in `Expense.from_strings`, so this is my reading of that rule. It's flagged in the plan in case you want the rule reworded.
4. Two existing bugs turned up while reading the code, and I confirmed both by running them. An amount of "1e30" crashes with an uncaught `decimal.InvalidOperation`, and a short row in the expenses CSV crashes the CLI with a traceback. The plan fixes the first one along the way and also adds an upper limit of one billion on amounts. The second is left for a separate /bugfix.
5. The test plan names 40 tests across all four test files. It covers the exact-budget boundary, the same month in two different years, very large amounts, duplicate rows, a corrupt budgets file, and checks that output stays the same for users who set no budgets. There are 9 steps, and every step keeps the tests passing.

Security points to note: `export` already has a CSV formula-injection risk, and categories aren't checked for terminal control characters. This change makes neither of them worse. Both are recorded in the plan as follow-ups. The baseline suite passes (13 tests). No source or test files were changed.
