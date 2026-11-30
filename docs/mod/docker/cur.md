---
url: /mod/docker/cur.md
---
# x docker cur

Manage default values for the current Docker session

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker cur set](#x-docker-cur-set) | Set default values for the current Docker session used by the module |


### x docker cur set

Set default values for the current Docker session used by the module


- **Usage**:

```sh
x docker cur|--cur set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker cur set refitcnmirror=](#x-docker-cur-set-refitcnmirror) | Use China mirror during image refit (enable or disable) |
| [x docker cur set snapdefault=](#x-docker-cur-set-snapdefault) | Default image used for snap-based execution |


### x docker cur set refitcnmirror=

Use China mirror during image refit (enable or disable)


- **Usage**:

```sh
x docker cur|--cur set refitcnmirror=
```

### x docker cur set snapdefault=

Default image used for snap-based execution


- **Usage**:

```sh
x docker cur|--cur set snapdefault=
```