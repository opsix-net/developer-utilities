## Purpose

`duplicate-report` scans a directory tree and prints a JSON report of byte-identical files and their potential redundant storage. It is a read-only reporting tool: it never deletes, moves, or modifies files. This is useful for research groups, build engineers, and data stewards who accumulate repeated artifacts such as exported figures, cached inputs, model checkpoints, or copied release bundles. A report can inform a later, separately reviewed cleanup process.

The paper motivating this edition studies a different engineering problem: how to allocate scarce human audits when monitors have different blind spots. Its abstract emphasizes labeled decisions, monitor scores, and violation-type labels as inputs to per-type evaluation. That motivates a general habit shared by research tooling: preserve auditable records and inspect the shape of a report rather than relying on one aggregate number. This utility is not specified by the paper, does not evaluate LLM monitors, and does not make audit-allocation decisions. It addresses duplicate files in asset pipelines and storage engineering.

## Requirements and input

The launcher is Bash and invokes Python 3. The Python algorithm uses only the standard library; there are no third-party dependencies. Provide a directory to inspect. Files in same-size groups of two or more are read as bytes. The tool skips symlinks, non-files, and any path whose relative components include a name beginning with a dot. It does not follow a symlink as a file candidate. Hidden directories are traversed by the recursive listing but their contents are excluded by the path check.

Run the exact command from the directory containing the script:

```bash
bash duplicate-report.sh --root ./assets
```

`--root` is required and must identify a directory. The script writes formatted JSON to standard output. Redirect it if you want to retain a snapshot:

```bash
bash duplicate-report.sh --root ./assets > duplicate-report.json
```

## Reading the output

The `duplicate_groups` array contains one entry per set of identical files. Each entry includes a SHA-256 digest, `bytes_each`, the relative `paths`, and `redundant_bytes`. For a group of three identical 100-byte files, `redundant_bytes` is $100 \times (3-1)=200$: one copy is treated as retained for this estimate. `potential_redundant_bytes` sums that estimate across groups. It is potential savings, not a promise that deleting files is safe or that storage systems will reclaim exactly that amount. Review paths and dependencies before taking any action. The tool itself takes no such action.

## How it works and limitations

The script groups candidate files by byte size first, so files with different sizes do not need content hashing. For each size group with at least two files, it computes SHA-256 in 1 MiB chunks, then groups matching digests. This avoids loading entire files into memory. If there are $N$ candidate files and $B$ bytes across files that need hashing, the scan is broadly $O(N)$ for traversal and size grouping plus $O(B)$ byte processing for eligible size groups, with additional sorting and memory for paths and hash records. Exact runtime depends on storage and how many files share sizes.

This is byte identity, not semantic equivalence. Two images that look the same but have different metadata will not match. Hard links may be reported as duplicate paths because the utility does not compare inode identity. Files can change during a scan, and concurrent writes can make results stale. I/O errors raised while checking or hashing files, or a nonexistent root, produce an argparse error; traversal errors may be suppressed by pathlib. Hidden paths and symlinks are intentionally outside the scan, and the tool has no options for exclusions or alternate hashing. Treat the JSON as a descriptive inventory, not proof that a file is safe to remove.

## Reproducible setup and checks

```bash
bash duplicate-report.sh --help
${PYTHON_BIN:-python3} -m unittest test_utility.py -v
```

The example inputs and expected output are in `examples/`. Tests use local fixtures and need no network or credentials.

**Research inspiration:** Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It (arXiv:2612.41276), https://arxiv.org/abs/2612.41276. The implementation is an independently written practical utility.
