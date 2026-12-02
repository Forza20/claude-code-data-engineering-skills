---
name: profile
description: Use when a new source or new files arrive, to profile them before any data contract or pipeline code is written, the file formats, the schema, the data quality, the bad records, the relationships, the gaps and the personal data.
argument-hint: "[folder, file or table]"
---

# Profile

The job: understand new data before anything is built on it. It writes nothing but the report.

Input: the folder of the new source, a feed file, or a table.

## Steps

1. Run a profiler on what arrived, with scripts that count. Never guess a number.
2. File format: delimiter, quoting, encoding, null tokens, decimal separators, date and timestamp formats.
3. Schema: tables, columns, data types, row counts, and the schema drift between the files.
4. Data quality: null values, empty columns, constant columns, duplicate rows, and the uniqueness of the primary key.
5. Bad records: corrupt records, outliers, values out of range, and placeholder values such as 9999-12-31.
6. Relationships: for every foreign key, the orphans, the child rows whose parent is not in the delivery.
7. Gaps and deletes: business days without rows, tables that never change, and how the source marks a deleted row.
8. Personal data: the columns that hold personal or bank data, with their values masked on the page.
9. Compare with the metadata, if there is one: columns the metadata does not know, and columns that did not arrive.
10. Rank the findings, each with the rows it affects and the decision it needs, marked for the data contract or for the pipeline.
11. Give the result as one web page, with the input for the data contract and the pipeline at the end.
12. Run the final check below, and put its result on the page.

## Output

One HTML file, like [references/profile.html](references/profile.html): the numbers on top, one section per check with a chart or a table, the findings ranked, and the input for the contract and the pipeline last. Read it for the layout before you write the page.

## Final check

Measure every line on the finished page and show it as passed or failed, with the numbers. Fix what fails and check again. What still fails is reported as failed, never left out.

1. Every number on the page comes from the output of a script (0 typed by hand).
2. The row count of every file equals its lines minus the header, counted again now.
3. 0 unmasked personal values on the page: no email, national ID or bank account number matches.
4. Every finding has the rows it affects, the decision it needs, and its mark: contract or pipeline.
5. The HTML file opens with a section for every check of steps 2 to 9, and `git status` shows 0 changed project files.

## Reads

- the files or tables, read-only, and the metadata if there is one

## Writes

- the web page only

## Never

- Never changes a file of the project.
- Never guesses a format: a format is what the values show.
- Never shows personal data unmasked.
