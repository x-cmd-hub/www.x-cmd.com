---
url: /mod/mac/systemsetup.md
---
# x mac systemsetup

System Settings

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac systemsetup report](#x-mac-systemsetup-report) | Display the system settings report, including the current time zone, startup disk, remote access status, and more. |
| [x mac systemsetup time](#x-mac-systemsetup-time) | Get or set system time |
| [x mac systemsetup date](#x-mac-systemsetup-date) | Get or set the system date |
| [x mac systemsetup timezone](#x-mac-systemsetup-timezone) | Get or set the current time zone |
| [x mac systemsetup startupdisk](#x-mac-systemsetup-startupdisk) | Get or set the startup disk |
| [x mac systemsetup attr](#x-mac-systemsetup-attr) | Query or set system properties |


### x mac systemsetup report

Display the system settings report, including the current time zone, startup disk, remote access status, and more.


- **Usage**:

```sh
x mac systemsetup|ss report
```

### x mac systemsetup time

Get or set system time


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac systemsetup time get](#x-mac-systemsetup-time-get) | Get system time |
| [x mac systemsetup time set](#x-mac-systemsetup-time-set) | Set system time |


### x mac systemsetup time get

Get system time


- **Usage**:

```sh
x mac systemsetup|ss time get
```

### x mac systemsetup time set

Set system time


- **Usage**:

```sh
x mac systemsetup|ss time set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Time (hh:mm:ss) |


### x mac systemsetup date

Get or set the system date


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac systemsetup date get](#x-mac-systemsetup-date-get) | Get system date |
| [x mac systemsetup date set](#x-mac-systemsetup-date-set) | Set system date |


### x mac systemsetup date get

Get system date


- **Usage**:

```sh
x mac systemsetup|ss date get
```

### x mac systemsetup date set

Set system date


- **Usage**:

```sh
x mac systemsetup|ss date set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Date (mm:dd:yy) |


### x mac systemsetup timezone

Get or set the current time zone


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac systemsetup timezone ls](#x-mac-systemsetup-timezone-ls) | List the time zones supported by the system |
| [x mac systemsetup timezone get](#x-mac-systemsetup-timezone-get) | Get the time zone used by the system |
| [x mac systemsetup timezone set](#x-mac-systemsetup-timezone-set) | Set the time zone used by the system |


### x mac systemsetup timezone ls

List the time zones supported by the system


- **Usage**:

```sh
x mac systemsetup|ss timezone|tz ls
```

### x mac systemsetup timezone get

Get the time zone used by the system


- **Usage**:

```sh
x mac systemsetup|ss timezone|tz get
```

### x mac systemsetup timezone set

Set the time zone used by the system


- **Usage**:

```sh
x mac systemsetup|ss timezone|tz set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | timezone |


### x mac systemsetup startupdisk

Get or set the startup disk


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac systemsetup startupdisk ls](#x-mac-systemsetup-startupdisk-ls) | List all available startup disks |
| [x mac systemsetup startupdisk get](#x-mac-systemsetup-startupdisk-get) | Obtain the startup disk path used by the system |
| [x mac systemsetup startupdisk set](#x-mac-systemsetup-startupdisk-set) | Set the startup disk path used by the system |


### x mac systemsetup startupdisk ls

List all available startup disks


- **Usage**:

```sh
x mac systemsetup|ss startupdisk|sdisk ls
```

### x mac systemsetup startupdisk get

Obtain the startup disk path used by the system


- **Usage**:

```sh
x mac systemsetup|ss startupdisk|sdisk get
```

### x mac systemsetup startupdisk set

Set the startup disk path used by the system


- **Usage**:

```sh
x mac systemsetup|ss startupdisk|sdisk set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | startup disk path |


### x mac systemsetup attr

Query or set system properties


- **Examples**:

Retrieve the idle time of the computer before entering sleep mode

```sh
x mac ss attr sleep
```

Set the idle time before the computer enters sleep mode to 2 minutes.

```sh
x mac ss attr sleep 2
```

- **Usage**:

```sh
x mac systemsetup|ss attr <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | System Properties<br>`networktime` &#124; `wakeon-net` &#124; `wakeon-modem` &#124; `restart-freeze` &#124; `restart-powerfailure` ... |
| `#2` | Attribute values |
