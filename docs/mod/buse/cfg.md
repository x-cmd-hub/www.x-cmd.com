---
url: /mod/buse/cfg.md
---
# x buse cfg

Manage configuration files and preferences related to the buse module

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x buse cfg clear](#x-buse-cfg-clear) | Clear all session defaults and revert to config file defaults |
| [x buse cfg cat](#x-buse-cfg-cat) | Show all current session default values |
| [x buse cfg set](#x-buse-cfg-set) | Set default values for the current buse session used by the module |


### x buse cfg clear

Clear all session defaults and revert to config file defaults


- **Usage**:

```sh
x buse cfg|--cfg clear
```

### x buse cfg cat

Show all current session default values


- **Usage**:

```sh
x buse cfg|--cfg cat
```

### x buse cfg set

Set default values for the current buse session used by the module


- **Usage**:

```sh
x buse cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x buse cfg set model=](#x-buse-cfg-set-model) | Model to use |
| [x buse cfg set headless=](#x-buse-cfg-set-headless) | Enable or disable browser headless mode |
| [x buse cfg set mcp=](#x-buse-cfg-set-mcp) | Enable or disable MCP server mode |


### x buse cfg set model=

Model to use


- **Usage**:

```sh
x buse cfg|--cfg set model=
```

### x buse cfg set headless=

Enable or disable browser headless mode


- **Usage**:

```sh
x buse cfg|--cfg set headless=
```

### x buse cfg set mcp=

Enable or disable MCP server mode


- **Usage**:

```sh
x buse cfg|--cfg set mcp=
```