---
url: /mod/apk/mirror.md
---
# x apk mirror

Setting the apk mirror for debian/ubuntu

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x apk mirror ls](#x-apk-mirror-ls) | List the available mirror source |
| [x apk mirror current](#x-apk-mirror-current) | Get the current mirror source url |
| [x apk mirror set](#x-apk-mirror-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x apk mirror unset](#x-apk-mirror-unset) | Reset the source to the original official |


### x apk mirror ls

List the available mirror source


- **Usage**:

```sh
x apk mirror ls
```

### x apk mirror current

Get the current mirror source url


- **Usage**:

```sh
x apk mirror current
```

### x apk mirror set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x apk mirror set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x apk mirror unset

Reset the source to the original official


- **Usage**:

```sh
x apk mirror unset
```