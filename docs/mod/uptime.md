---
url: /mod/uptime.md
---
# x uptime

Enhanced `uptime` command with structured YAML output.

Displays system uptime, logged-in users, and load averages (1/5/15 min).

Supports native uptime, busybox, and cosmo (for Windows) backends.



Load averages indicate how busy the system is - the number of processes

waiting for CPU or I/O. Three values show short-term (1m), medium-term (5m),

and long-term (15m) trends.


::: tip Windows doesn't have native uptime. x uptime automatically uses cosmo binary.
Use `x cosmo -h` for more info about cosmo.
:::


## Examples

Display uptime and load in YAML format (default)

```sh
x uptime
```

Show raw uptime command output

```sh
x uptime --raw
```

Print uptime in seconds

```sh
x uptime get
```

Print cumulative idle seconds since boot (total across all cores)

```sh
x uptime idle
```

Show uptime, core count, and idle percentage

```sh
x uptime summary
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x uptime get](/mod/uptime/get.md) | Print system uptime in seconds |
| [x uptime get_](/mod/uptime/get_.md) | Internal interface, returns uptime seconds via variable x_ |
| [x uptime idle](/mod/uptime/idle.md) | Print cumulative idle seconds since boot (total across all cores) |
| [x uptime idle_](/mod/uptime/idle_.md) | Internal interface, returns idle seconds via variable x_ |
| [x uptime summary](/mod/uptime/summary.md) | Show system uptime, CPU core count, and idle percentage |
