---
url: /mod/gh/issue.md
---
# x gh issue

repo issue management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh issue ls](#x-gh-issue-ls) | List repo issue |
| [x gh issue close](#x-gh-issue-close) | Close issue |
| [x gh issue create](#x-gh-issue-create) | Create issue |
| [x gh issue edit](#x-gh-issue-edit) | Edit issue |
| [x gh issue reopen](#x-gh-issue-reopen) | Reopen issue |


### x gh issue ls

List repo issue


- **Examples**:

View closed issues with the label "bug" in the x-cmd/x-cmd repository

```sh
x gh issue ls --labels bug --state closed  -r x-cmd/x-cmd
```

- **Usage**:

```sh
x gh issue ls
```

### x gh issue close

Close issue


- **Examples**:

Close issue with ID 20.

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **Usage**:

```sh
x gh issue close <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The number that identifies the issue |


### x gh issue create

Create issue


- **Examples**:

Created an issue in the x-cmd/x-cmd repository with the title "A new bug", the content "it is a new bug", and the label "bug"

```sh
x gh issue create -r ollama/ollama --title "A new bug" --body "it is a new bug" --labels bug
```

- **Usage**:

```sh
x gh issue create
```

### x gh issue edit

Edit issue


- **Usage**:

```sh
x gh issue edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The number that identifies the issue |


### x gh issue reopen

Reopen issue


- **Examples**:

Reopen the issue with ID 20 in the x-cmd/x-cmd repository

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **Usage**:

```sh
x gh issue reopen <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The number that identifies the issue |
