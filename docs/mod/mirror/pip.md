---
url: /mod/mirror/pip.md
---
# x mirror pip

Setting the pip mirror for Python development

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror pip ls](#x-mirror-pip-ls) | List the available mirror source |
| [x mirror pip set](#x-mirror-pip-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x mirror pip current](#x-mirror-pip-current) | Get the current mirror source url |
| [x mirror pip unset](#x-mirror-pip-unset) | Reset the source to the original official |


### x mirror pip ls

List the available mirror source


- **Usage**:

```sh
x mirror pip ls
```

### x mirror pip set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x mirror pip set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x mirror pip current

Get the current mirror source url


- **Usage**:

```sh
x mirror pip current
```

### x mirror pip unset

Reset the source to the original official


- **Usage**:

```sh
x mirror pip unset
```