---
url: /mod/dnf/mirror.md
---
# x dnf mirror

Setting the dnf mirror for debian/ubuntu

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x dnf mirror ls](#x-dnf-mirror-ls) | List the available mirror source |
| [x dnf mirror current](#x-dnf-mirror-current) | Get the current mirror source url |
| [x dnf mirror set](#x-dnf-mirror-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x dnf mirror unset](#x-dnf-mirror-unset) | Reset the source to the original official |


### x dnf mirror ls

List the available mirror source


- **Usage**:

```sh
x dnf mirror ls
```

### x dnf mirror current

Get the current mirror source url


- **Usage**:

```sh
x dnf mirror current
```

### x dnf mirror set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x dnf mirror set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x dnf mirror unset

Reset the source to the original official


- **Usage**:

```sh
x dnf mirror unset
```