# Somali LID test set

This folder holds the 200-row language-identification test set used in §7.3 of the paper and in `reports/lid_comparison.md`.

- File: `multilingual_samples.csv`
- Columns: `text`, `language`
- 200 rows: 40 each for `en`, `so`, `ar`, `fr`, `sw`
- Covers clean, short, noisy and code-switched text
- Annotated by a single Somali-speaking annotator (the author); see the paper's Limitations section

`phase0_scripts/lid_benchmark.py` reads this file first. It falls back to the original sibling-repo path (`../language-id-practice/data/multilingual_samples.csv`) only if this file is missing.

Status: **published here on 2 December 2026.** In v1.0.0 the script loaded it from a separate, unpublished repository, so the test set was not publicly available until this date.

Note: the `@name` handles in a few rows are made-up social-media style examples, not real accounts.
