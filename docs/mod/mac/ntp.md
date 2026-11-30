---
url: /mod/mac/ntp.md
---
# x mac ntp

Manage Network Time Protocol (NTP) settings

## Examples

Show the current NTP status

```sh
x mac ntp status
```

Enable network time synchronization to allow the system to automatically sync time

```sh
x mac ntp enable
```

Set the NTP server to time.asia.apple.com

```sh
x mac ntp set time.asia.apple.com
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac ntp status](#x-mac-ntp-status) | Show the current NTP status, including whether it is enabled and the configured time server |
| [x mac ntp enable](#x-mac-ntp-enable) | Enable network time synchronization to allow the system to automatically sync time |
| [x mac ntp disable](#x-mac-ntp-disable) | Disable network time synchronization, stopping automatic time updates |
| [x mac ntp set](#x-mac-ntp-set) | Set the NTP server address |


### x mac ntp status

Show the current NTP status, including whether it is enabled and the configured time server


- **Usage**:

```sh
x mac ntp status
```

### x mac ntp enable

Enable network time synchronization to allow the system to automatically sync time


- **Usage**:

```sh
x mac ntp enable
```

### x mac ntp disable

Disable network time synchronization, stopping automatic time updates


- **Usage**:

```sh
x mac ntp disable
```

### x mac ntp set

Set the NTP server address


- **Usage**:

```sh
x mac ntp set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | NTP server address |
