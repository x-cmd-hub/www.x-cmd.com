---
url: /mod/yum/mirror.md
---
# x yum mirror

Setting the yum mirror for debian/ubuntu

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x yum mirror ls](#x-yum-mirror-ls) | List the available mirror source |
| [x yum mirror current](#x-yum-mirror-current) | Get the current mirror source url |
| [x yum mirror set](#x-yum-mirror-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x yum mirror unset](#x-yum-mirror-unset) | Reset the source to the original official |


### x yum mirror ls

List the available mirror source


- **Usage**:

```sh
x yum mirror|--xmirror ls
```

### x yum mirror current

Get the current mirror source url


- **Usage**:

```sh
x yum mirror|--xmirror current
```

### x yum mirror set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x yum mirror|--xmirror set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x yum mirror unset

Reset the source to the original official


- **Usage**:

```sh
x yum mirror|--xmirror unset
```