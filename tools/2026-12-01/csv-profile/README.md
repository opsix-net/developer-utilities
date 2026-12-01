## Overview

`csv-profile` is a small command-line utility for checking a CSV file before analysis or a reporting run. It profiles blank values, row shape, and numeric statistics by column, then writes a JSON summary to standard output. It is useful for a researcher receiving instrument exports, an analyst validating a recurring finance extract, or an engineer adding a quick input check to an automation workflow. The KPI topic motivates this kind of quality gate: a calculation is only as dependable as its input. This utility is an engineering aid inspired by that workflow, not a tool specified by the book.

## Requirements and launch

The launcher is a Bash script that invokes Python 3. The Python algorithm is self-contained and has no third-party dependencies. Use a UTF-8 CSV file with a unique header row. Run:

```bash
bash csv-profile.sh --file measurements.csv
```

The required `--file` argument is the only data option; argparse also provides its standard `--help` option. The file is opened as UTF-8 with an optional byte-order mark accepted. The first CSV record is treated as the header. Header names must be nonempty after trimming whitespace and unique as written. Data should be comma-separated in the format understood by Python's standard CSV reader.

## Reading the output

The JSON object contains `ok`, `rows`, `ragged_rows`, and `columns`. `rows` counts data records after the header. `ragged_rows` lists their record numbers, starting with 2 for the first data record, when field counts differ from the header. A ragged record is skipped for all column statistics. `ok` is false if any such record was found, and the script exits with status 1 after printing the JSON.

Each column reports `missing`, `numeric_count`, `numeric_min`, `numeric_max`, and `numeric_mean`. A value containing only whitespace increments `missing`. Other values are tested by conversion to a floating-point number. Non-numeric values are ignored for numeric statistics, as are nonfinite values such as NaN or infinity. Only finite parsed values are included, but summing very large finite values can overflow and prevent JSON output. If there are no such values, the numeric count is zero and minimum, maximum, and mean are null. A blank is not interpreted as zero, and the tool does not infer why a value is absent.

## Method, cost, and limitations

The script reads records once, updates per-column counters and numeric summaries, then emits formatted JSON. For R data records and C columns, processing is O(RC) in the worst case. It stores per-column summaries plus the list of ragged record numbers, so memory is O(C + Q), where Q is the number of ragged records. It does not retain all rows.

This is a structural and descriptive profile, not schema validation or statistical inference. It does not detect duplicate records, enforce expected ranges or units, infer date formats, distinguish sentinel codes from valid numbers, or decide whether missingness is acceptable. Numeric parsing follows Python `float()` behavior. Column names are checked for exact uniqueness, so differently spaced names can remain distinct. Review the source data and domain rules before using these summaries to calculate KPIs or make decisions.

## Reproducible setup and checks

```bash
bash csv-profile.sh --help
${PYTHON_BIN:-python3} -m unittest test_utility.py -v
```

The example inputs and expected output are in `examples/`. Tests use local fixtures and need no network or credentials.

**Research inspiration:** Python & R- The dynamic duo for Finance- A comprehensive, Chapter 15: Performance Metrics and KPIs. The implementation is an independently written practical utility.
