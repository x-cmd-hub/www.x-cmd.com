---
url: /mod/ps.md
---
# x ps

PS process status viewer for displaying information about running processes.

Supports interactive viewing, multiple output formats (CSV, JSON, TSV) and more.

## Examples

Example: View processes with interactive csv app

```sh
x ps
```

Example: Interactively view processes using fzf

```sh
x ps fz
```

Example: Get current process start time

```sh
x ps stime
```

Example: Get start time of PID 1234

```sh
x ps stime 1234
```

Example: Output in CSV format

```sh
x ps --csv
```

Example: Convert ps data to JSON format

```sh
ps -ef | x ps --tojson
```

Example: Output process info in JSON format

```sh
x ps --json
```

Example: Convert ps aux output to CSV

```sh
ps aux | x ps --tocsv
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ps fz](/mod/ps/fz.md) | Interactively view processes using fzf |
| [x ps stime](/mod/ps/stime.md) | Get process start time as timestamp |
| [x ps tree](/mod/ps/tree.md) | Display process tree using BFS traversal.

Supports multiple output formats and can auto-detect based on stdout. |
| [x ps monitor](/mod/ps/monitor.md) | Poll CPU/memory usage of a single PID once per second, emit a YAML summary with min/max/avg for cpu, rss_kb, threads, and (on Linux) children. Default sample count is 5; pass -c 0 to run until Ctrl-C or the PID exits. |
| [x ps --tocsv](/mod/ps/--tocsv.md) | Convert ps data to CSV format |
| [x ps --tojson](/mod/ps/--tojson.md) | Convert ps data to JSON format |
