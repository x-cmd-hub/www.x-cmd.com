---
url: /mod/mac/appid.md
---
# x mac appid

List all applications installed in the /Applications directory, along with their respective App ID.

## Examples

List the applications installed in the /Applications directory

```sh
x mac appid ls
```

Find the App ID for Docker Desktop

```sh
x mac appid get Docker.app
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac appid ls](#x-mac-appid-ls) | List the App IDs for all applications |
| [x mac appid get](#x-mac-appid-get) | Retrieve the App ID for a specific application |


### x mac appid ls

List the App IDs for all applications


- **Usage**:

```sh
x mac appid ls
```

### x mac appid get

Retrieve the App ID for a specific application


- **Usage**:

```sh
x mac appid get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Application Name |
