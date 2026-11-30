---
url: /mod/mirror/apt.md
---
# x mirror apt

Setting the apt mirror for debian/ubuntu

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror apt ls](#x-mirror-apt-ls) | List the available mirror source |
| [x mirror apt current](#x-mirror-apt-current) | Get the current mirror source url |
| [x mirror apt set](#x-mirror-apt-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x mirror apt unset](#x-mirror-apt-unset) | Restoring the mirror configuration |


### x mirror apt ls

List the available mirror source


- **Usage**:

```sh
x mirror apt ls
```

### x mirror apt current

Get the current mirror source url


- **Usage**:

```sh
x mirror apt current
```

### x mirror apt set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x mirror apt set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x mirror apt unset

Restoring the mirror configuration


- **Usage**:

```sh
x mirror apt unset
```