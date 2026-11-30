---
url: /mod/pacman/mirror.md
---
# x pacman mirror

Display or change the current mirror used for pacman

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pacman mirror ls](#x-pacman-mirror-ls) | List the available mirror source |
| [x pacman mirror current](#x-pacman-mirror-current) | Get the current mirror source url |
| [x pacman mirror set](#x-pacman-mirror-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x pacman mirror unset](#x-pacman-mirror-unset) | Restoring the mirror configuration |


### x pacman mirror ls

List the available mirror source


- **Usage**:

```sh
x pacman mirror ls
```

### x pacman mirror current

Get the current mirror source url


- **Usage**:

```sh
x pacman mirror current
```

### x pacman mirror set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x pacman mirror set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x pacman mirror unset

Restoring the mirror configuration


- **Usage**:

```sh
x pacman mirror unset
```