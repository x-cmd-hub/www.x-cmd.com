---
url: /mod/git/sy.md
---
# x git sy

git command sync action

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x git sy track](#x-git-sy-track) | Sync track and connect remote branch |
| [x git sy pull](#x-git-sy-pull) | Sync pull remote |
| [x git sy push](#x-git-sy-push) | Sync push remote |
| [x git sy run](#x-git-sy-run) | Sync remote repository |


### x git sy track

Sync track and connect remote branch


- **Usage**:

```sh
x git sy|sync track <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | local branch |
| `#2` | remote branch |


### x git sy pull

Sync pull remote


- **Usage**:

```sh
x git sy|sync pull <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | remote name |


### x git sy push

Sync push remote


- **Usage**:

```sh
x git sy|sync push <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | remote name or url |


### x git sy run

Sync remote repository


- **Usage**:

```sh
x git sy|sync run [FLAGS] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | remote name or url |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--clean`, `-c` | stash current uncommitted changes if there are any |
