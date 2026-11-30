---
url: /mod/sleep.md
---
# x sleep

Pause execution for a specified time, or schedule periodic tasks.

Supports human-readable time formats like 1s, 1m, 1h, 1d.

Also provides beacon for periodic timestamp output and schd for scheduled command execution.


::: tip Time formats: s (seconds), m (minutes), h (hours), d (days)
Examples: 30s, 5m, 2h, 1d
:::


## Examples

Example: Pause for 5 seconds

```sh
x sleep 5s
```

Example: Pause for 30 seconds

```sh
x sleep 30s
```

Example: Pause for 1 minute

```sh
x sleep 1m
```

Example: Pause 1 minute then execute command

```sh
x sleep 1m echo "Hello"
```

Example: Pause for 5 minutes

```sh
x sleep 5m
```

Example: Pause for 1 hour

```sh
x sleep 1h
```

Example: Pause for 2 hours

```sh
x sleep 2h
```

Example: Pause for 1 day

```sh
x sleep 1d
```

Example: Pause for compound time (1 hour 30 minutes)

```sh
x sleep 1h 30m
```

Example: Output timestamp every 5 seconds (infinite loop)

```sh
x sleep beacon
```

Example: Output timestamp every second

```sh
x sleep beacon 1s
```

Example: Output timestamp every 10 seconds

```sh
x sleep beacon 10s
```

Example: Output timestamp every minute

```sh
x sleep beacon 1m
```

Example: Execute command every 5 seconds (infinite)

```sh
x sleep schd -i 5s echo "tick"
```

Example: Execute command every 5 seconds for 10 times

```sh
x sleep schd -i 5s -n 10 echo "tick"
```

Example: Run ls every minute (infinite)

```sh
x sleep schd -i 1m -- ls -la
```

Example: Run tests every 10 seconds for 5 times

```sh
x sleep schd -i 10s -n 5 -- make test
```

Example: Run backup script every hour

```sh
x sleep schd -i 1h -- backup.sh
```

Example: Sleep then chain with another command

```sh
x sleep 5s && echo "Done"
```

Example: Use in loop with counter

```sh
for i in 1 2 3; do x sleep 1s; echo $i; done
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x sleep beacon](/mod/sleep/beacon.md) | Output timestamp periodically (infinite loop, use Ctrl-C to stop) |
| [x sleep schd](/mod/sleep/schd.md) | Schedule command execution with specified interval |
