# Contributing

Thanks for helping make this better. The whole system improves when people who've
actually sat real interviews report back what was accurate and what wasn't.

## Ways to help

| Type | Examples |
|------|----------|
| **Data fixes** | Wrong pattern, prerequisite, or difficulty on a problem |
| **Better signals** | Clearer trigger/clue words on PATTERN RECOGNITION or in a problem's Clues column |
| **New content** | A brute→optimal MASTERY JOURNEY write-up for a non-keystone problem |
| **Tag accuracy** | Correcting a list membership or company-frequency tag — please cite a source |
| **Typos / clarity** | Anything that reads awkwardly |

## Ground rules for editing the workbook

The DASHBOARD reads from the **Problem Database** with live formulas. To avoid
breaking them:

1. **Don't reorder or rename columns** in the Problem Database. Add new data in the
   existing columns.
2. **Keep the dropdown values exact**: Status must stay `Not Started` / `In Progress`
   / `Solved`; revision columns use `Pending` / `Hints` / `No-Hints` / `Can Explain`
   / `Pattern<30s`. The Dashboard counts these literal strings.
3. **Keep problem rows contiguous** (currently rows 6–173). If you add problems,
   insert rows inside that block rather than appending far below, and extend the
   Dashboard ranges if needed.
4. After editing, open in Excel and press **F9** to confirm the Dashboard still
   computes with no errors.

## How to submit

1. Fork the repo.
2. Make your change (edit the `.xlsx`, or the README/docs).
3. Open a pull request describing **what** changed and **why** (and a source if it's
   a factual tag).

Small, focused PRs get merged fastest. Thank you! 🙌
