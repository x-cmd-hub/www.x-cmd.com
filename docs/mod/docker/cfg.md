---
url: /mod/docker/cfg.md
---
# x docker cfg

Manage configuration files and preferences related to the Docker module

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker cfg clear](#x-docker-cfg-clear) | Clear all session defaults and revert to config file defaults |
| [x docker cfg cat](#x-docker-cfg-cat) | Show all current session default values |
| [x docker cfg set](#x-docker-cfg-set) | Set default values for the current Docker session used by the module |


### x docker cfg clear

Clear all session defaults and revert to config file defaults


- **Usage**:

```sh
x docker cfg|--cfg clear
```

### x docker cfg cat

Show all current session default values


- **Usage**:

```sh
x docker cfg|--cfg cat
```

### x docker cfg set

Set default values for the current Docker session used by the module


- **Usage**:

```sh
x docker cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker cfg set refitcnmirror=](#x-docker-cfg-set-refitcnmirror) | Use China mirror during image refit (enable or disable) |
| [x docker cfg set snapdefault=](#x-docker-cfg-set-snapdefault) | Default image used for snap-based execution |


### x docker cfg set refitcnmirror=

Use China mirror during image refit (enable or disable)


- **Usage**:

```sh
x docker cfg|--cfg set refitcnmirror=
```

### x docker cfg set snapdefault=

Default image used for snap-based execution


- **Usage**:

```sh
x docker cfg|--cfg set snapdefault=
```