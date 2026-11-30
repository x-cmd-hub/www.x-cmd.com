---
url: /mod/mirror/go.md
---
# x mirror go

Setting the go mirror

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror go ls](#x-mirror-go-ls) | List the available mirror source |
| [x mirror go current](#x-mirror-go-current) | Get the current mirror source url |
| [x mirror go set](#x-mirror-go-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x mirror go unset](#x-mirror-go-unset) | Reset the source to the original official |


### x mirror go ls

List the available mirror source


- **Usage**:

```sh
x mirror go ls
```

### x mirror go current

Get the current mirror source url


- **Usage**:

```sh
x mirror go current
```

### x mirror go set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x mirror go set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x mirror go unset

Reset the source to the original official


- **Usage**:

```sh
x mirror go unset
```