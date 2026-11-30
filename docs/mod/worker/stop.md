---
url: /mod/worker/stop.md
---
# x worker stop

Stop the specified worker process and remove its state file


::: tip
Process stuck? Increase --timeout (default 3s); SIGKILL kicks in after timeout. Logs and cmd files are preserved
:::


## Usage

```sh
x worker stop [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | Specify namespace |
| `--name` |  | Specify worker name |
| `--timeout` |  | Seconds to wait for SIGTERM before forcing SIGKILL |
