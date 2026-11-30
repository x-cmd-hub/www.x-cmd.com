---
url: /mod/service.md
---
# x service

Manage system services including start, stop, restart, status check.

Supports viewing service logs, checking alive status, pause/resume services.


::: tip Service name can be with or without .service suffix.
Use the log subcommand to view real-time service log output.
:::


## Examples

Example: start nginx service

```sh
x service start nginx
```

Example: stop nginx service

```sh
x service stop nginx
```

Example: restart nginx service

```sh
x service restart nginx
```

Example: check nginx service status

```sh
x service status nginx
```

Example: view nginx service logs

```sh
x service log nginx
```

Example: check if nginx service is alive

```sh
x service isalive nginx
```

Example: pause nginx service

```sh
x service pause nginx
```

Example: resume nginx service

```sh
x service resume nginx
```

Example: register myservice for boot autostart

```sh
x service install myservice
```

Example: remove myservice from boot autostart

```sh
x service uninstall myservice
```

## Usage

```sh
x service [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Service name |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x service start](/mod/service/start.md) | Start the specified service |
| [x service stop](/mod/service/stop.md) | Stop the specified service |
| [x service restart](/mod/service/restart.md) | Restart the specified service |
| [x service status](/mod/service/status.md) | View service status |
| [x service log](/mod/service/log.md) | View service logs |
| [x service isalive](/mod/service/isalive.md) | Check if service is alive |
| [x service pause](/mod/service/pause.md) | Pause the service |
| [x service resume](/mod/service/resume.md) | Resume the paused service |
| [x service rm](/mod/service/rm.md) | Remove the service |
| [x service install](/mod/service/install.md) | Register service for boot autostart (generates launchd plist or systemd unit) |
| [x service uninstall](/mod/service/uninstall.md) | Remove service from boot autostart |
