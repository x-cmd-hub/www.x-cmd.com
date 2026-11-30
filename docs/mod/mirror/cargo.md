---
url: /mod/mirror/cargo.md
---
# x mirror cargo

Setting the the cargo mirror for Rust development

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror cargo ls](#x-mirror-cargo-ls) | List the available mirror source |
| [x mirror cargo current](#x-mirror-cargo-current) | Get the current mirror source url |
| [x mirror cargo set](#x-mirror-cargo-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x mirror cargo unset](#x-mirror-cargo-unset) | Reset the source to the original official |


### x mirror cargo ls

List the available mirror source


- **Usage**:

```sh
x mirror cargo ls
```

### x mirror cargo current

Get the current mirror source url


- **Usage**:

```sh
x mirror cargo current
```

### x mirror cargo set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x mirror cargo set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x mirror cargo unset

Reset the source to the original official


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mirror cargo unset ls](#x-mirror-cargo-unset-ls) | List the available rollback source |


### x mirror cargo unset ls

List the available rollback source


- **Usage**:

```sh
x mirror cargo unset ls
```