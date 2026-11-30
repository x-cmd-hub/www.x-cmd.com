---
url: /mod/gcal/cfg.md
---
# x gcal cfg

Manage configuration files and preferences, such as country code and calendar type

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gcal cfg clear](#x-gcal-cfg-clear) | Clear all setting default in the current session and reback the default value of the config record |
| [x gcal cfg cat](#x-gcal-cfg-cat) | List all current value in the session |
| [x gcal cfg set](#x-gcal-cfg-set) | set default values for the current session, including country code and calendar type |


### x gcal cfg clear

Clear all setting default in the current session and reback the default value of the config record


- **Usage**:

```sh
x gcal cfg|--cfg clear
```

### x gcal cfg cat

List all current value in the session


- **Usage**:

```sh
x gcal cfg|--cfg cat
```

### x gcal cfg set

set default values for the current session, including country code and calendar type


- **Usage**:

```sh
x gcal cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `cc=` &#124; `type=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gcal cfg set cc=](#x-gcal-cfg-set-cc) | Default country code for holiday calendars |
| [x gcal cfg set type=](#x-gcal-cfg-set-type) | calendar format type |


### x gcal cfg set cc=

Default country code for holiday calendars


- **Usage**:

```sh
x gcal cfg|--cfg set cc=
```

### x gcal cfg set type=

calendar format type


- **Usage**:

```sh
x gcal cfg|--cfg set type=
```