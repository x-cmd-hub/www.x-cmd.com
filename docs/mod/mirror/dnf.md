---
url: /mod/mirror/dnf.md
---
# x mirror dnf

setting the dnf mirror

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror dnf ls](#x-mirror-dnf-ls) | List the available mirror source |
| [x mirror dnf current](#x-mirror-dnf-current) | Get the current mirror source url |
| [x mirror dnf set](#x-mirror-dnf-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x mirror dnf unset](#x-mirror-dnf-unset) | Reset the source to the original official |


### x mirror dnf ls

List the available mirror source


- **Usage**:

```sh
x mirror dnf ls
```

### x mirror dnf current

Get the current mirror source url


- **Usage**:

```sh
x mirror dnf current
```

### x mirror dnf set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x mirror dnf set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x mirror dnf unset

Reset the source to the original official


- **Usage**:

```sh
x mirror dnf unset
```