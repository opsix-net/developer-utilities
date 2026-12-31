# Dependency Order

`dependency-order.sh` finds a deterministic topological order for a task dependency graph and flags cyclic graphs. It is a small validation step for build systems and research workflow orchestration. It does not execute tasks, launch jobs, or verify that task definitions correspond to real commands.

## Prerequisites

The launcher requires Bash and Python 3. The Python algorithm is self-contained and has no third-party dependencies. Make the script available in your working tree, then invoke it through Bash. The exact command-line form is:

```bash
bash dependency-order.sh --file dependencies.json
```

The required `--file` argument names a UTF-8 JSON file. There are no other supported flags documented here.

## Input format

Supply a JSON object mapping each task name to a list of dependencies. For example:

```json
{
  "fit": [],
  "render": ["fit"],
  "detect": ["render"],
  "report": ["detect", "fit"]
}
```

Each key and each dependency must be a string, and each value must be a list. A dependency name that is not itself a key is still included as a graph node. Since it has no entry listing prerequisites, it is treated as a node with no dependencies. Keep task names stable and make dependencies complete: the tool cannot infer an omitted relationship.

A real research workflow might use nodes for data preparation, fitting scene representations, running localization, and evaluating boxes. The paper discussed in the accompanying article needs fitted Tri-MipRF models paired with object-box labels for a weight-space reader. That motivates an explicit, data-backed pipeline in which preparation and fitting precede inference and evaluation. This utility can check whether the declared task graph admits an order. It does not implement the paper's reader, read its model weights, or establish that a dataset is licensed or scientifically suitable. The paper does not specify this utility.

## Output and exit status

The program prints an indented JSON object with four fields:

- `ok`: `true` when all nodes can be ordered, otherwise `false`.
- `topological_order`: the deterministic sequence produced by the algorithm. For cyclic input, this contains the nodes that could be removed in a valid sequence before the cycle blocks progress.
- `blocked_nodes`: the remaining node names, sorted lexically. In an acyclic graph this is empty.
- `nodes`: the number of distinct nodes, including dependencies that appeared only in lists.

A cyclic graph exits with status 1. A valid graph exits successfully. Invalid JSON or an input with the wrong structure is reported as a command-line error.

## Algorithm and complexity

The program builds a set of prerequisite counts and reverse lists of dependents. It places nodes with no remaining prerequisites into a min-heap, repeatedly removes the lexically smallest available node, and makes that node available to its dependents when their prerequisites are exhausted. If nodes remain when the heap empties, the remaining nodes are reported as blocked. Heap ordering makes the result deterministic for a fixed graph, even when several tasks are ready at once.

For $V$ distinct nodes and $E$ dependency edges, traversal with heap operations takes $O((V+E)\log V)$ time in the worst case. The graph, reverse relationships, and bookkeeping require $O(V+E)$ space.

## Practical limits

A valid order proves only that the declared graph is acyclic. It does not check scripts, inputs, outputs, resource requirements, data provenance, or whether independent tasks are safe to run concurrently. A missing dependency can produce a valid but operationally wrong order. The tool reports blocked nodes rather than identifying a particular cycle path. Validate the graph, then test actual task execution and review the data and licence conditions independently.

## Reproducible setup and checks

```bash
bash dependency-order.sh --help
${PYTHON_BIN:-python3} -m unittest test_utility.py -v
```

The example inputs and expected output are in `examples/`. Tests use local fixtures and need no network or credentials.

**Research inspiration:** Weight-Space 3D Object Localization on Real-World NeRFs (arXiv:2612.49149), https://arxiv.org/abs/2612.49149. The implementation is an independently written practical utility.
