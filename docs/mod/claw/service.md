---
url: /mod/claw/service.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> service

Manage the x claw background service


::: tip Service operations can also be invoked directly via x claw start/stop/restart/status/log.
Use install/uninstall to register or remove startup service entries.
:::


## Examples

Example: Start the claw background service

```sh
x claw service start
```

Example: Register claw as a startup service

```sh
x claw service install
```

Example: Remove claw from startup services

```sh
x claw service uninstall
```

Example: Check claw service status

```sh
x claw service status
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claw service start](#x-claw-service-start) | Start the x claw background service |
| [x claw service stop](#x-claw-service-stop) | Stop the x claw background service |
| [x claw service restart](#x-claw-service-restart) | Restart the x claw background service |
| [x claw service status](#x-claw-service-status) | Show x claw service status |
| [x claw service log](#x-claw-service-log) | Show x claw service logs |
| [x claw service install](#x-claw-service-install) | Register x claw as a startup service |
| [x claw service uninstall](#x-claw-service-uninstall) | Remove x claw from startup services |


### x claw service start

Start the x claw background service



::: tip Start only the x-claw-service daemon; no IM platform is connected automatically.
After startup, connect a platform with `x claw connect <im>`, e.g.:

  x claw connect weixin

  x claw connect telegram

  x claw connect qywx

  x claw connect feishu:groups

  x claw connect feishu:oc_xxx

If active IM chats exist, the service heartbeat will keep them alive.

Otherwise, a recommended ready platform will be logged.
:::


- **Examples**:

Scenario: Start the claw background service

```sh
x claw start
```

Scenario: Manually connect WeChat after starting the service

```sh
x claw connect weixin
```

Scenario: Manually connect all Feishu groups after starting the service

```sh
x claw connect feishu:groups
```

- **Usage**:

```sh
x claw service start
```

### x claw service stop

Stop the x claw background service



::: tip
Stop the X-Claw background service and heartbeat worker. To disconnect IM platforms, use `x claw disconnect`.
:::


- **Examples**:

Scenario: Fully stop the claw background service and heartbeat worker

```sh
x claw stop
```

- **Usage**:

```sh
x claw service stop
```

### x claw service restart

Restart the x claw background service



::: tip Restart the x-claw-service daemon and restore all active IM connections.
If no IM chat is active, no platform will be connected automatically.

Use `x claw connect <im>` / `x claw disconnect <im>` to manage connections.
:::


- **Examples**:

Scenario: Restart service and restore active IM connections

```sh
x claw restart
```

Scenario: Restart the gateway after configuration changes

```sh
x claw restart
```

- **Usage**:

```sh
x claw service restart
```

### x claw service status

Show x claw service status



::: tip Defaults to a human-friendly block format with Overview / Heartbeat / IM Connections / Cron Jobs.
Use `x claw status --yaml` for machine-readable output.
:::


- **Examples**:

Scenario: Quickly check if the gateway is running and review IM connections and Agent status

```sh
x claw status
```

Scenario: Output YAML for script parsing

```sh
x claw status --yaml
```

- **Usage**:

```sh
x claw service status [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yaml` | Output machine-readable YAML (same as the legacy x claw status behavior) |


### x claw service log

Show x claw service logs



::: tip Logs include message processing and heartbeat records for all IM platforms.
Shows the last 50 log entries by default, then follows live output.

Supports multi-line entries (e.g. Agent output).

`D|claw:` debug logs are hidden by default; use --debug to show them.

Heartbeat logs are prefixed with [HB] for easy identification.
:::


- **Examples**:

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

- **Usage**:

```sh
x claw service log [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--since` |  | Show logs since the given time |
| `--last` |  | Show only the last N top-level log entries |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--all` | Output full history (default shows last 50 entries) |
| `--debug` | Show claw module debug logs (hidden by default) |


### x claw service install

Register x claw as a startup service



::: tip If the service is not running, it will be started before registration.
After registration, claw will auto-start on system boot.
:::


- **Examples**:

Example: Register claw as a startup service

```sh
x claw service install
```

Example: Enable auto-start after deployment

```sh
x claw service install
```

- **Usage**:

```sh
x claw service install
```

### x claw service uninstall

Remove x claw from startup services



::: tip
The service will no longer auto-start on boot, but a currently running service is not stopped.
:::


- **Examples**:

Example: Remove claw from startup services

```sh
x claw service uninstall
```

Example: Clean up startup entries before uninstalling

```sh
x claw service uninstall
```

- **Usage**:

```sh
x claw service uninstall
```