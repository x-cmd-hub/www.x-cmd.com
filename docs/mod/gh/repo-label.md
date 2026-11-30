---
url: /mod/gh/repo-label.md
---
# x gh repo label

repo issue labels management

## Examples

List all labels for the x-cmd/x-cmd repository

```sh
x gh repo label ls -r x-cmd/x-cmd
```

Create an "enhancement" label for x-cmd/x-cmd

```sh
x gh repo label create -r x-cmd/x-cmd enhancement
```

Remove the "enhancement" label from x-cmd/x-cmd

```sh
x gh repo label rm --repo user/myrepo enhancement
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo label ls](#x-gh-repo-label-ls) | List all labels for repo |
| [x gh repo label create](#x-gh-repo-label-create) | Create a label for repo |
| [x gh repo label edit](#x-gh-repo-label-edit) | Update a label for repo |
| [x gh repo label rm](#x-gh-repo-label-rm) | Remove a label for repo |


### x gh repo label ls

List all labels for repo


- **Usage**:

```sh
x gh repo label ls
```

### x gh repo label create

Create a label for repo


- **Usage**:

```sh
x gh repo label create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Label name |


### x gh repo label edit

Update a label for repo


- **Usage**:

```sh
x gh repo label edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Label name |


### x gh repo label rm

Remove a label for repo


- **Usage**:

```sh
x gh repo label rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Label name |
