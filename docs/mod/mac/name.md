---
url: /mod/mac/name.md
---
# x mac name

Manage device names

## Examples

Get the current macOS device name information

```sh
x mac name get
```

Set the device name to "MyMac"

```sh
x mac name set MyMac
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac name get](#x-mac-name-get) | Retrieve the current hostname information, including Computer Name, Host Name, and Local Host Name |
| [x mac name set](#x-mac-name-set) | Set the macOS device name, applied to Computer Name, Host Name, Local Host Name, and NetBIOS Name |


### x mac name get

Retrieve the current hostname information, including Computer Name, Host Name, and Local Host Name


- **Usage**:

```sh
x mac name get
```

### x mac name set

Set the macOS device name, applied to Computer Name, Host Name, Local Host Name, and NetBIOS Name


- **Usage**:

```sh
x mac name set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The new name to be set |
