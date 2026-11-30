---
url: /mod/timeout.md
---
# x timeout

A portable wrapper around the `timeout` command with automatic busybox/cosmo fallback.

Supports signal selection, kill-after timeout, verbose mode, foreground, and preserve-status.


::: tip
To timeout a shell function instead of an external command, use the `tmo` module
:::

::: tip
Duration format: 1s, 1m, 1h, 1d (seconds, minutes, hours, days)
:::

::: tip
If the command finishes before timeout, it exits with the command's own status
:::


## Examples

Example: Run command with 10-second timeout

```sh
x timeout 10s command arg1 arg2
```

Example: Run script with 30s timeout, send TERM signal

```sh
x timeout -s TERM 30s ./script.sh
```

Example: Run script with 30s timeout, force kill after 5s

```sh
x timeout -k 5s 30s ./script.sh
```

Example: Run command with timeout, show verbose output

```sh
x timeout --verbose 10s ping example.com
```

Example: Run command with timeout, preserve exit status

```sh
x timeout --preserve-status 60s some_command
```

## Usage

```sh
x timeout [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-s`, `--signal` |  | Specify the signal to send on timeout |
| `-k`, `--kill-after` |  | Wait for a duration after timeout before force killing |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--verbose`, `-v` | Show verbose output |
| `--preserve-status` | Preserve command exit status even on timeout |
