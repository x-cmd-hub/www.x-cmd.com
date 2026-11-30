---
url: /mod/claw/log.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> log

Show gateway service log (sorted by timeline)


::: tip Logs include message processing and heartbeat records for all IM platforms.
Shows the last 50 log entries by default, then follows live output.

Supports multi-line entries (e.g. Agent output).

`D|claw:` debug logs are hidden by default; use --debug to show them.

Heartbeat logs are prefixed with [HB] for easy identification.
:::


## Examples

Scenario: View the last 50 log entries in real time to troubleshoot recent message handling or heartbeat issues

```sh
x claw log
```

Scenario: View logs from the last 30 minutes

```sh
x claw log --since 30m
```

Scenario: View the last 100 log entries

```sh
x claw log --last 100
```

Scenario: View full historical logs

```sh
x claw log --all
```

Scenario: View full logs including claw debug information

```sh
x claw log --debug
```

## Usage

```sh
x claw log [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--since` |  | Show logs since the given time |
| `--last` |  | Show only the last N top-level log entries |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--all` | Output full history (default shows last 50 entries) |
| `--debug` | Show claw module debug logs (hidden by default) |
