---
url: /mod/sleep/schd.md
---
# x sleep schd

Schedule command execution with specified interval

## Usage

```sh
x sleep schd [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Interval (time format like 5s, 1m, 2h)<br>`1s` &#124; `5s` &#124; `10s` &#124; `1m` &#124; `5m` ... |
| `#2` | Command to execute |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-i`, `--interval` | Interval between executions (default 5s) |
| `-n` | Number of executions (default 0 = infinite) |
