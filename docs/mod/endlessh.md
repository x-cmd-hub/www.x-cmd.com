---
url: /mod/endlessh.md
---
# x endlessh

The endlessh module is a wrapper module based on Docker that provides quick startup and management capabilities for endlessh-go.

endlessh-go (https://github.com/shizunge/endlessh-go) is a honeypot tool implemented in Go. It inherits the powerful features of endlessh, such as delaying responses to put malicious scanning tools or automated attack scripts in a suspended state, thus consuming the attacker's time and resources.

Unlike endlessh, it can export Prometheus metrics and Grafana dashboards, providing users with a more intuitive visualization of attack sources (users who need to use the visual dashboard can find detailed instructions in the endlessh-go Github repository).

## Examples

Create and run a endlessh container using the default configuration

```sh
x endlessh run
```

Create and start a endlessh container named 'test'

```sh
x endlessh run --name test
```

Connect to the endlessh container running on port 2222 using ssh

```sh
x endlessh test
```

Show the running logs of the endlessh container

```sh
x endlessh log
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x endlessh run](/mod/endlessh/run.md) | Create and run the endlessh container |
| [x endlessh test](/mod/endlessh/test.md) | Connecting to the running endlessh container using ssh |
| [x endlessh log](/mod/endlessh/log.md) | Show the running logs of the endlessh container |
| [x endlessh status](/mod/endlessh/status.md) | Show the status of the endlessh container |
| [x endlessh stop](/mod/endlessh/stop.md) | Stop endlessh container |
| [x endlessh restart](/mod/endlessh/restart.md) | Restart endlessh container |
