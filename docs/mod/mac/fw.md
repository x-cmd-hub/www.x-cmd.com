---
url: /mod/mac/fw.md
---
# x mac fw

Manage the firewall

## Examples

Display firewall information

```sh
x mac fw info
```

Enable the firewall

```sh
x mac fw enable
```

Add the Raycast application to the firewall rules

```sh
x mac fw app add /Applications/Raycast.app
```

Enable Stealth Mode to prevent the host from responding to ping and certain scans

```sh
x mac fw stealth enable
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac fw info](#x-mac-fw-info) | Display firewall information |
| [x mac fw enable](#x-mac-fw-enable) | Enable the firewall |
| [x mac fw disable](#x-mac-fw-disable) | Disable the firewall |
| [x mac fw blockall](#x-mac-fw-blockall) | Control the firewall's "Block All Connections" mode |
| [x mac fw app](#x-mac-fw-app) | Manage applications in the firewall rules |
| [x mac fw logging](#x-mac-fw-logging) | Managing Firewall Logging |
| [x mac fw stealth](#x-mac-fw-stealth) | Manage the firewall's Stealth Mode |


### x mac fw info

Display firewall information


- **Usage**:

```sh
x mac fw info
```

### x mac fw enable

Enable the firewall


- **Usage**:

```sh
x mac fw enable
```

### x mac fw disable

Disable the firewall


- **Usage**:

```sh
x mac fw disable
```

### x mac fw blockall

Control the firewall's "Block All Connections" mode


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac fw blockall enable](#x-mac-fw-blockall-enable) | Enable "Block All Incoming Connections" mode to reject all incoming connections |
| [x mac fw blockall disable](#x-mac-fw-blockall-disable) | Disable "Block All Incoming Connections" mode to allow permitted connections |
| [x mac fw blockall status](#x-mac-fw-blockall-status) | Check the current status of "Block All Incoming Connections" mode |


### x mac fw blockall enable

Enable "Block All Incoming Connections" mode to reject all incoming connections


- **Usage**:

```sh
x mac fw blockall enable
```

### x mac fw blockall disable

Disable "Block All Incoming Connections" mode to allow permitted connections


- **Usage**:

```sh
x mac fw blockall disable
```

### x mac fw blockall status

Check the current status of "Block All Incoming Connections" mode


- **Usage**:

```sh
x mac fw blockall status
```

### x mac fw app

Manage applications in the firewall rules


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac fw app ls](#x-mac-fw-app-ls) | List applications managed by the firewall |
| [x mac fw app add](#x-mac-fw-app-add) | Add an application to the firewall rules |
| [x mac fw app rm](#x-mac-fw-app-rm) | Remove a specified application from the firewall rules |


### x mac fw app ls

List applications managed by the firewall


- **Usage**:

```sh
x mac fw app ls
```

### x mac fw app add

Add an application to the firewall rules


- **Usage**:

```sh
x mac fw app add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Application path |


### x mac fw app rm

Remove a specified application from the firewall rules


- **Usage**:

```sh
x mac fw app rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Application path |


### x mac fw logging

Managing Firewall Logging


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac fw logging status](#x-mac-fw-logging-status) | Display the current logging status and options |
| [x mac fw logging enable](#x-mac-fw-logging-enable) | Enable logging |
| [x mac fw logging disable](#x-mac-fw-logging-disable) | Disable logging |
| [x mac fw logging opt](#x-mac-fw-logging-opt) | Options for modifying log records |


### x mac fw logging status

Display the current logging status and options


- **Usage**:

```sh
x mac fw logging status
```

### x mac fw logging enable

Enable logging


- **Usage**:

```sh
x mac fw logging enable
```

### x mac fw logging disable

Disable logging


- **Usage**:

```sh
x mac fw logging disable
```

### x mac fw logging opt

Options for modifying log records


- **Usage**:

```sh
x mac fw logging opt <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 防火墙日志记录的选项<br>`throttled` &#124; `brief` &#124; `detail` |


### x mac fw stealth

Manage the firewall's Stealth Mode


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac fw stealth status](#x-mac-fw-stealth-status) | Check the current status of Stealth Mode |
| [x mac fw stealth enable](#x-mac-fw-stealth-enable) | Enable Stealth Mode to prevent the host from responding to ping and certain scans |
| [x mac fw stealth disable](#x-mac-fw-stealth-disable) | Disable Stealth Mode |


### x mac fw stealth status

Check the current status of Stealth Mode


- **Usage**:

```sh
x mac fw stealth status
```

### x mac fw stealth enable

Enable Stealth Mode to prevent the host from responding to ping and certain scans


- **Usage**:

```sh
x mac fw stealth enable
```

### x mac fw stealth disable

Disable Stealth Mode


- **Usage**:

```sh
x mac fw stealth disable
```