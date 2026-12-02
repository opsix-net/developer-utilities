# dependency-order

`dependency-order` finds a deterministic topological order for a dependency graph and flags cyclic graphs. It is useful when a build, data pipeline, or research workflow has several steps that must wait for prerequisites. For example, a report-generation task should not run before its source data has been validated and transformed.

The book topic motivates this kind of workflow design: automation can reduce repetitive work, but automated steps still need a reliable sequence. This utility is an independent implementation of that general engineering idea. The book does not specify this utility or its behavior.

## Requirements

The launcher is a Bash script that invokes Python 3. The Python algorithm is self-contained and has no third-party dependencies. Ensure `bash` and `python3` are available. `PYTHON_BIN` can select the Python executable used by the launcher; if unset, the launcher uses `python3`.

## Input format

Provide a UTF-8 JSON file containing an object that maps task names to lists of dependency names. Task names and dependency names must be strings, and each dependency value must be a list. For example:

```json
{
  "fetch": [],
  "validate": ["fetch"],
  "report": ["validate"]
}
```

A task mentioned as a dependency is included as a node even if it has no separate key in the object. Repeated dependencies are treated as one relationship because the implementation stores prerequisites in sets. An empty object represents a graph with no nodes.

## Run it

Save the JSON as `dependencies.json`, then run:

```bash
bash dependency-order.sh --file dependencies.json
```

The CLI requires `--file` and accepts the JSON input path as its value. It prints an indented JSON result. A successful result has `"ok": true`, a `topological_order` array, an empty `blocked_nodes` array, and a `nodes` count. The order places every dependency before its dependent. Multiple valid orders can exist; this tool uses lexicographic selection among ready task names to make its result deterministic.

If a cycle prevents completion, `"ok"` is false, `blocked_nodes` lists nodes that were not placed in the order, and the process exits with status 1. A blocked node may be part of a cycle or may depend on one. It is not necessarily itself in the cycle. File, JSON, and input-shape errors are reported through the argument parser and also produce a nonzero exit status.

## Algorithm and limits

The implementation uses Kahn's algorithm. It tracks each node's remaining prerequisites, repeatedly chooses a prerequisite-free node from a min-heap, and releases its dependents. Sorting and heap selection make the output deterministic for a fixed input. With $V$ nodes and $E$ dependency relationships, the running time is $O((V+E)\log V)$ as an upper bound, and storage is $O(V+E)$.

This utility calculates an ordering; it does not run tasks, schedule parallel work, validate accounting or scientific rules, detect stale outputs, retry failures, or produce audit logs. A valid order proves only that the declared edges are respected. It cannot detect a prerequisite that was omitted from the input. Review the graph, test representative inputs, and handle task execution and monitoring separately.

## Reproducible setup and checks

```bash
bash dependency-order.sh --help
${PYTHON_BIN:-python3} -m unittest test_utility.py -v
```

The example inputs and expected output are in `examples/`. Tests use local fixtures and need no network or credentials.

**Research inspiration:** Python for Accounting- The comprehensive guide, Chapter 4: Automation and Efficiency. The implementation is an independently written practical utility.
