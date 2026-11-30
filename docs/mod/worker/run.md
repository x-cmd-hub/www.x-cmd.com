---
url: /mod/worker/run.md
---
# x worker run

Start a background worker process


::: tip
Got a long-running script? Name it with --name and run in background; logs are auto-saved under runner.$name
:::


## Usage

```sh
x worker run [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | Specify namespace |
| `--name` |  | Specify worker name |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--` | Separator between options and the command to run |
