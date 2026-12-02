---
name: quality
description: Use to see which checks failed or warned, what was quarantined, how fresh the tables are, and whether each table is safe to use today.
argument-hint: "[date or period]"
---

# Quality

The job: say what the checks stopped and why, and whether each table can be trusted today. It reads, it never changes a check.

Input: a date or a period, the last month by default.

## Steps

1. The status of the runs: succeeded or failed, the check that failed a run, and the tasks that were skipped.
2. Every check, layer by layer: passed, warned or failed, with the table and the rows it affects.
3. The quarantine: every stopped file and row, with the rule it broke.
4. Freshness: when every table the consumers read was last rebuilt, against its service level.
5. The reconciliation with the source, when the project has one: the counts and the totals on both sides.
6. The checks that fail most, and the ones that warn every day and nobody looks at anymore.
7. The checks that never failed: when each one was last tested with bad data, so you know it still works.
8. The verdict per table: safe to use, use with care, or do not use, with the reason.
9. Give the result as one web page.
10. Run the final check below, and put its result on the page.

## Output

One HTML file, like [references/quality.html](references/quality.html): the numbers of the period, the verdict per table, when the data was ready, every check on every day, the checks that failed most, the quarantine per day and the stale tables. Read it for the layout before you write the page.

## Final check

Measure every line on the finished page and show it as passed or failed, with the numbers. Fix what fails and check again. What still fails is reported as failed, never left out.

1. The checks on the page equal the passed, warned and failed checks in the check results of the period.
2. The quarantined rows on the page equal the rows in the quarantine.
3. Every table has exactly one verdict, with its reason.
4. Every table the consumers read has its last rebuild and its service level status.
5. The HTML file opens, and the checks and the quarantine are the same as before the run (0 changes).

## Reads

- the run records, the check results, the quarantine, the reconciliation

## Writes

- the web page only

## Never

- Never changes a check, never reruns a job, never releases a quarantined row.
