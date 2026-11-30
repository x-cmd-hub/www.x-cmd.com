---
url: /mod/mirror/pacman.md
---
# x mirror pacman

setting the pacman mirror

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror pacman ls](#x-mirror-pacman-ls) | List the available mirror source |
| [x mirror pacman current](#x-mirror-pacman-current) | Get the current mirror source url |
| [x mirror pacman set](#x-mirror-pacman-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x mirror pacman unset](#x-mirror-pacman-unset) | Restoring the mirror configuration |


### x mirror pacman ls

List the available mirror source


- **Usage**:

```sh
x mirror pacman ls
```

### x mirror pacman current

Get the current mirror source url


- **Usage**:

```sh
x mirror pacman current
```

### x mirror pacman set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x mirror pacman set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x mirror pacman unset

Restoring the mirror configuration


- **Usage**:

```sh
x mirror pacman unset
```