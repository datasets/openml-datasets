# OpenML Datasets

Most of the classic tables used to benchmark machine-learning methods are small: 61 of these 89 have fewer than 5,000 rows, and only three pass 100,000. From iris (150 rows) and adult (49,000) to airlines (539,000), 1.5 million rows in all, each as CSV and ARFF with its own README, taken from the [OpenML](https://www.openml.org/) repository. The index file lists every table with its rows and columns.

This is a frozen collection; the tables are the versions OpenML served when it was built.

## Contents

- `datapackage.json`: top-level data package descriptor for all CSV resources in this dataset.
- `data/index.csv`: one row per table with its rows, columns and size.
- `data/`: one directory per dataset.
  - Each dataset directory contains:
    - a CSV file
    - an ARFF file
    - a dataset-level `datapackage.json`
    - a dataset-level `README.md`

Two tables are mostly zeros, and OpenML stores only the other values. In `fbis.wc.csv` the zeros are written out. Written out, `IMDB.drama` would be over 200 MB, so `IMDB.drama.csv` has two columns: `Drama` (1 or 0) and `words`, the words that occur, separated by spaces. The ARFF files keep OpenML's form. Before December 2026 these two CSV files couldn't be read as tables.

## Structure

```text
data/
  [DATASET-NAME]/
    [DATASET-NAME].csv
    [DATASET-NAME].arff
    datapackage.json
    README.md
```

## Source

- OpenML: https://www.openml.org/search?type=data

