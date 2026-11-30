---
url: /mod/cron/run.md
---
# x cron run

Run the cron daemon in the foreground (loop, check and run matching jobs every minute)


::: tip
For debugging, foreground shows real-time output; for production use x cron service start
:::


## Usage

```sh
x cron run [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | Specify the namespace (default DEFAULT) |
| `--fp` |  | Specify the job list directory path |
