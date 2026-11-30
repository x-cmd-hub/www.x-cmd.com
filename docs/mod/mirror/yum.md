---
url: /mod/mirror/yum.md
---
# x mirror yum

setting the yum mirror for centos/redhat

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror yum ls](#x-mirror-yum-ls) | List the available mirror source |
| [x mirror yum current](#x-mirror-yum-current) | Get the current mirror source url |
| [x mirror yum set](#x-mirror-yum-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x mirror yum unset](#x-mirror-yum-unset) | Reset the source to the original official |


### x mirror yum ls

List the available mirror source


- **Usage**:

```sh
x mirror yum ls
```

### x mirror yum current

Get the current mirror source url


- **Usage**:

```sh
x mirror yum current
```

### x mirror yum set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x mirror yum set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x mirror yum unset

Reset the source to the original official


- **Usage**:

```sh
x mirror yum unset
```