## matrix-audit

`matrix-audit` computes exact matrix rank and pivot columns, plus determinant and singularity status when the input is square. It is a small scientific-computing utility for checking a matrix whose entries are intended as exact rational values. It is not part of the cited paper and should not be mistaken for a tool the authors propose. Rather, the paper's distinction between producing a result and helping people understand it motivates documenting what this calculation does, what it assumes, and what remains for a researcher to judge.

### Prerequisites and input

The launcher is Bash and invokes Python 3. The Python algorithm is self-contained and has no third-party dependencies. Save the provided implementation as `matrix-audit.sh`, then make it executable if desired:

```bash
chmod +x matrix-audit.sh
```

Pass the matrix as JSON using the required `--matrix` option. For example:

```bash
bash matrix-audit.sh --matrix '[[1,2],[3,4]]'
```

The input must be a rectangular JSON array with 1 to 100 rows and 1 to 100 columns. Entries are converted to Python `Fraction` values from their string representations, each of which must be at most 80 characters long. Rational strings such as `"3/7"` are supported. Booleans are rejected, malformed or unsupported values produce an argument error, and ragged rows are rejected. There is no missing-value imputation: nulls are not matrix values this utility can process. Non-finite values are not meaningful exact rationals and will fail conversion rather than being analyzed.

### Reading the output

The example matrix has rank 2 and pivot columns `[0, 1]`, with indices counted from zero. Its determinant is `"-2"`, and `singular` is `false`. Output is formatted JSON. For a rectangular matrix, `determinant` and `singular` are `null`, because this implementation reports those concepts only for square matrices. For a square matrix, `singular` is true exactly when the computed rank is less than the number of columns. The `arithmetic` field identifies the calculation as exact rational arithmetic.

### Method and limits

The implementation performs forward Gaussian elimination. It scans columns for a nonzero pivot at or below the current rank, swaps rows when necessary, and eliminates entries beneath each pivot using `Fraction` arithmetic. Pivot-column indices are recorded as pivots are found. For a square full-rank matrix, the determinant is the product of pivots adjusted for row-swap sign; a rank-deficient square matrix has determinant zero. This is a straightforward elimination algorithm, with roughly cubic arithmetic-operation count for square matrices. That count does not capture the cost of growing rational numerators and denominators, which can make exact arithmetic expensive.

The fixed dimension bounds and exact arithmetic make this appropriate for small matrices, examples, and checks, not a replacement for optimized large-scale sparse linear algebra. It does not parse matrix-market files, clean scientific data, estimate numerical conditioning, verify data provenance, or determine whether a matrix is scientifically appropriate. A dataset-backed workflow could select small matrices from a public collection, check each source's availability and licence, convert a chosen example to JSON, and compare reported outputs with independently established results. The paper supplies no dataset or benchmark; this workflow is an engineering application inspired by its emphasis on both producing results and making them interpretable. Rank and determinant are descriptive algebraic outputs, not statistical significance or causal claims.

## Reproducible setup and checks

```bash
bash matrix-audit.sh --help
${PYTHON_BIN:-python3} -m unittest test_utility.py -v
```

The example inputs and expected output are in `examples/`. Tests use local fixtures and need no network or credentials.

**Research inspiration:** Widening Mathematics: On the Two Foci of Mathematics in the Age of AI (arXiv:2612.47111), https://arxiv.org/abs/2612.47111. The implementation is an independently written practical utility.
