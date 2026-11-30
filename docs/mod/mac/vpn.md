---
url: /mod/mac/vpn.md
---
# x mac vpn

Manage VPN connections

## Examples

List all available VPN connections

```sh
x mac vpn ls
```

Start the VPN connection named MyVPN

```sh
x mac vpn start MyVPN
```

Stop the VPN connection named MyVPN

```sh
x mac vpn stop MyVPN
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac vpn ls](#x-mac-vpn-ls) | List available VPN connections |
| [x mac vpn status](#x-mac-vpn-status) | Check the status of a specified VPN connection |
| [x mac vpn show](#x-mac-vpn-show) | Show the configuration of a specified VPN connection |
| [x mac vpn start](#x-mac-vpn-start) | Start a specified VPN connection |
| [x mac vpn stop](#x-mac-vpn-stop) | Stop a specified VPN connection |


### x mac vpn ls

List available VPN connections


- **Usage**:

```sh
x mac vpn ls
```

### x mac vpn status

Check the status of a specified VPN connection


- **Usage**:

```sh
x mac vpn status <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | VPN Name |


### x mac vpn show

Show the configuration of a specified VPN connection


- **Usage**:

```sh
x mac vpn show <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | VPN Name |


### x mac vpn start

Start a specified VPN connection


- **Usage**:

```sh
x mac vpn start <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | VPN Name |


### x mac vpn stop

Stop a specified VPN connection


- **Usage**:

```sh
x mac vpn stop <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | VPN Name |
