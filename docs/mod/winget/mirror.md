---
url: /mod/winget/mirror.md
---
# x winget mirror

Manage the mirror source of winget

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x winget mirror set](#x-winget-mirror-set) | Set the mirror source of winget |
| [x winget mirror unset](#x-winget-mirror-unset) | Unset the mirror source |
| [x winget mirror ls](#x-winget-mirror-ls) | List all available mirror sources for winget |
| [x winget mirror current](#x-winget-mirror-current) | Display the current winget mirror source. |


### x winget mirror set

Set the mirror source of winget


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x winget mirror set ustc](#x-winget-mirror-set-ustc) | Set the USTC mirror source, which will replace the "ustc" source |


### x winget mirror set ustc

Set the USTC mirror source, which will replace the "ustc" source


- **Usage**:

```sh
x winget mirror set ustc
```

### x winget mirror unset

Unset the mirror source


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x winget mirror unset ustc](#x-winget-mirror-unset-ustc) | Reset the USTC mirror source |
| [x winget mirror unset all](#x-winget-mirror-unset-all) | Force reset all mirror sources |


### x winget mirror unset ustc

Reset the USTC mirror source


- **Usage**:

```sh
x winget mirror unset ustc
```

### x winget mirror unset all

Force reset all mirror sources


- **Usage**:

```sh
x winget mirror unset all
```

### x winget mirror ls

List all available mirror sources for winget


- **Usage**:

```sh
x winget mirror ls
```

### x winget mirror current

Display the current winget mirror source.


- **Usage**:

```sh
x winget mirror current
```