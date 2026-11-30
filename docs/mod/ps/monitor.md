---
url: /mod/ps/monitor.md
---
# x ps monitor

Poll CPU/memory usage of a single PID once per second, emit a YAML summary with min/max/avg for cpu, rss_kb, threads, and (on Linux) children. Default sample count is 5; pass -c 0 to run until Ctrl-C or the PID exits.

## Examples

Example: Monitor PID 1234, default 5 samples

```sh
x ps monitor 1234
```

Example: 60 samples (~1 minute)

```sh
x ps monitor --count 60 1234
```

Example: Run continuously, Ctrl-C to quit

```sh
x ps monitor --count 0 1234
```

## Usage

```sh
x ps monitor <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | target process ID |
