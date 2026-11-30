---
url: /mod/worker.md
---
# x worker

Background worker process manager with start, stop, query, alive check, and list.

Isolates workers by namespace and name, uses process fingerprint for alive verification.


::: tip Three-way comparison: worker = persistent background process (e.g. daemon); bgjob = one-shot background task; cron = recurring scheduled task.
See x bgjob --help for full comparison.
:::


## Examples

Example: Start a background worker named mytask

```sh
x worker run --name mytask -- my_command arg1
```

Example: Stop the background worker named mytask

```sh
x worker stop --name mytask
```

Example: Check if worker is alive

```sh
x worker isalive --name mytask
```

Example: Show worker info (PID, start time, status)

```sh
x worker info --name mytask
```

Example: List all workers

```sh
x worker ls
```

Example: Start worker in custom namespace

```sh
x worker run --ns myapp --name worker1 -- my_script.sh
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x worker run](/mod/worker/run.md) | Start a background worker process |
| [x worker stop](/mod/worker/stop.md) | Stop the specified worker process and remove its state file |
| [x worker isalive](/mod/worker/isalive.md) | Check if the specified worker process is still running |
| [x worker info](/mod/worker/info.md) | Show worker details |
| [x worker ls](/mod/worker/ls.md) | List all workers |
