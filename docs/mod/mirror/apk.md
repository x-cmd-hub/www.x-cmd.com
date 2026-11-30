---
url: /mod/mirror/apk.md
---
# x mirror apk

setting the apk mirror for alpine

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror apk ls](#x-mirror-apk-ls) | List the available mirror source |
| [x mirror apk current](#x-mirror-apk-current) | Get the current mirror source url |
| [x mirror apk set](#x-mirror-apk-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x mirror apk unset](#x-mirror-apk-unset) | Reset the source to the original official |


### x mirror apk ls

List the available mirror source


- **Usage**:

```sh
x mirror apk ls
```

### x mirror apk current

Get the current mirror source url


- **Usage**:

```sh
x mirror apk current
```

### x mirror apk set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x mirror apk set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x mirror apk unset

Reset the source to the original official


- **Usage**:

```sh
x mirror apk unset
```