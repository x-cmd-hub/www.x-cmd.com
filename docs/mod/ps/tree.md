---
url: /mod/ps/tree.md
---
# x ps tree

Display process tree using BFS traversal.

Supports multiple output formats and can auto-detect based on stdout.

## Examples

Example: Show process tree of PID 1 (default TSV output)

```sh
x ps tree 1
```

Example: Output in CSV format

```sh
x ps tree 1 --csv
```

Example: Output only child PIDs

```sh
x ps tree 1 --pidlist
```

Example: Reverse output (from leaf to root)

```sh
x ps tree 1 --reverse
```

Example: View with interactive UI

```sh
x ps tree 1 --app
```

## Usage

```sh
x ps tree <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Root PID for tree traversal (default: 1) |
