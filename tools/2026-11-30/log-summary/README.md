## Purpose

`log-summary.sh` counts recognized severity labels and lines matching a regular expression, then prints aggregate JSON. It does not print or copy log messages. This is useful when a researcher, developer, or reliability engineer needs an initial count from an application log without placing sensitive message text in a report. Aggregate counts can guide a later investigation, but they do not explain root cause or establish service quality on their own.

The statistical ideas behind summaries motivate a practical workflow: define what is being counted, preserve the distinction between a count and an explanation, and record how the result was produced. The source book passage discusses numerical summaries of financial data; it does not specify this utility. Here, the same careful approach to summarizing observations is applied to log lines.

## Prerequisites and input

The launcher is Bash and invokes Python 3. No third-party Python packages are required. Provide a readable UTF-8 text log, normally one event or record per line. The tool opens the file with UTF-8 decoding and replaces invalid byte sequences rather than failing on them. It does not parse structured fields, timestamps, or multiline records. Keep access to the original log governed by your organization’s data-handling rules.

Run the documented command:

```bash
bash log-summary.sh --file application.log
```

The required `--file` option names the input. An optional `--pattern` accepts a Python regular expression and is matched case-insensitively. Its default is `ERROR|CRITICAL|FATAL`. For example:

```bash
bash log-summary.sh --file application.log --pattern 'timeout|connection reset'
```

The regular expression is searched in each line. Invalid expressions are reported as command-line errors. Quote patterns in the shell when they contain characters that the shell might interpret.

## Output and interpretation

The program writes formatted JSON with three fields. `lines` is the number of lines read. `severity_counts` contains counts for recognized labels: `DEBUG`, `INFO`, `WARN`, `WARNING`, `ERROR`, `CRITICAL`, and `FATAL`, with `WARNING` normalized to `WARN`. Only the first recognized severity label on a line is counted. `matching_lines` counts lines containing at least one match for the selected pattern. It counts matching lines, not the number of separate matches within a line. A line can contribute to both a severity count and `matching_lines`.

Severity recognition and pattern matching are separate operations. The pattern can match text that is not a severity label, and a recognized severity line need not match a custom pattern. Treat the JSON as descriptive counts for this input and these rules, not as a statistical test, causal finding, or measure of incident impact.

## Algorithm and limits

The script reads the file one line at a time. For each line it searches once for the first severity label and once for the configured pattern, updating counters without retaining or printing message contents. The script reads each input line once, while regular-expression search cost depends on the pattern and line contents. Apart from counters and the current line, memory use is constant with respect to the number of lines, excluding the output dictionary of severity categories, which is bounded by the fixed label set.

The utility does not redact, anonymize, validate, or archive the source log. It does not deduplicate events, interpret JSON logs, group by time, count repeated matches within one line, or infer incident causes. Regexes can be computationally expensive on some inputs, so use patterns you trust. File and decoding behavior can affect what is counted; replacement characters may alter a match. Review results alongside the logging format and the relevant operational context.

## Reproducible setup and checks

```bash
bash log-summary.sh --help
${PYTHON_BIN:-python3} -m unittest test_utility.py -v
```

The example inputs and expected output are in `examples/`. Tests use local fixtures and need no network or credentials.

**Research inspiration:** Python Libraries for Finance_ Power Precision -- Publishing, Reactive & Van Der Post, Hayden -- 2024 -- Reactive Publishing, 0.00806452 0.008 0.00793651 0.00787402 0.0078125 ]. The implementation is an independently written practical utility.
