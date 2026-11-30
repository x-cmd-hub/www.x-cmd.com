---
url: /mod/gh/pr.md
---
# x gh pr

repo pull request management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh pr ls](#x-gh-pr-ls) | List pull requests |
| [x gh pr merge](#x-gh-pr-merge) | Merge pull request |
| [x gh pr create](#x-gh-pr-create) | Create pull request |
| [x gh pr edit](#x-gh-pr-edit) | Edit pull request |
| [x gh pr info](#x-gh-pr-info) | Show pull request info |


### x gh pr ls

List pull requests


- **Examples**:

List ollama/ollama state is open PR

```sh
x gh pr ls --repo ollama/ollama
```

List ollama/ollama state is closed PR

```sh
x gh pr ls --state closed --repo ollama/ollama
```

- **Usage**:

```sh
x gh pr ls
```

### x gh pr merge

Merge pull request


- **Examples**:

Squash merge the pull request with ID 1 from the repository `x-cmd/x-cmd`

```sh
x gh pr merge --repo x-cmd/x-cmd --merge_method squash 1
```

- **Usage**:

```sh
x gh pr merge <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gh pr create

Create pull request


- **Examples**:

Create a new PR in the x-cmd-pkg/x-cmd-pkg repository with the title "fix bug", the description "fix a bug", targeting the `my_branch` branch from the `main` branch.

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" --base main --body "fix a bug"  --head my_branch
```

- **Usage**:

```sh
x gh pr create
```

### x gh pr edit

Edit pull request


- **Examples**:

Change the title of pull request number 1 to "fix bug"

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" 1
```

- **Usage**:

```sh
x gh pr edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gh pr info

Show pull request info


- **Examples**:

Check out the pull request with number 1 in the ollama/ollama repository

```sh
x gh pr info --repo ollama/ollama 1
```

- **Usage**:

```sh
x gh pr info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |
