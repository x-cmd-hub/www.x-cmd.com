---
url: /mod/gh/repo-branch.md
---
# x gh repo branch

repo branch management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo branch ls](#x-gh-repo-branch-ls) | Interactive UI show repo branch |
| [x gh repo branch ll](#x-gh-repo-branch-ll) | List repo branch list |
| [x gh repo branch info](#x-gh-repo-branch-info) | Show the branch detail info |
| [x gh repo branch ref](#x-gh-repo-branch-ref) | Show the branch ref info |
| [x gh repo branch create](#x-gh-repo-branch-create) | Create repo branch |
| [x gh repo branch default](#x-gh-repo-branch-default) | Setup repo default branch |
| [x gh repo branch rename](#x-gh-repo-branch-rename) | rename the repo branch |
| [x gh repo branch rm](#x-gh-repo-branch-rm) | Remove repo branch |
| [x gh repo branch protection](#x-gh-repo-branch-protection) | repo protection branch management |


### x gh repo branch ls

Interactive UI show repo branch


- **Examples**:

Using an interactive UI, list all branches of the x-cmd/x-cmd repository

```sh
x gh repo branch ls -r x-cmd/x-cmd
```

Using an interactive UI, list all protected branches in the x-cmd/x-cmd repository

```sh
x gh repo branch ls --protected --repo x-cmd/x-cmd
```

- **Usage**:

```sh
x gh repo branch ls
```

### x gh repo branch ll

List repo branch list


- **Examples**:

List all branches of the x-cmd/x-cmd repository with terminal table

```sh
x gh repo branch ll -r x-cmd/x-cmd
```

List all protected branches in the x-cmd/x-cmd repository with terminal table

```sh
x gh repo branch ll --protected --repo x-cmd/x-cmd
```

- **Usage**:

```sh
x gh repo branch ll
```

### x gh repo branch info

Show the branch detail info


- **Examples**:

List the details of the main branch in the x-cmd/x-cmd repository

```sh
x gh repo branch info --repo x-cmd/x-cmd main
```

- **Usage**:

```sh
x gh repo branch info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


### x gh repo branch ref

Show the branch ref info


- **Examples**:

Show the main branch ref info of x-cmd/x-cmd

```sh
x gh repo branch ref -r x-cmd/x-cmd main
```

- **Usage**:

```sh
x gh repo branch ref <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


### x gh repo branch create

Create repo branch


- **Usage**:

```sh
x gh repo branch create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


### x gh repo branch default

Setup repo default branch


- **Usage**:

```sh
x gh repo branch default <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


### x gh repo branch rename

rename the repo branch


- **Usage**:

```sh
x gh repo branch rename <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch new name |


### x gh repo branch rm

Remove repo branch


- **Usage**:

```sh
x gh repo branch rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


### x gh repo branch protection

repo protection branch management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh repo branch protection ls](#x-gh-repo-branch-protection-ls) | protection branch list |
| [x gh repo branch protection info](#x-gh-repo-branch-protection-info) | protection branch info |
| [x gh repo branch protection set](#x-gh-repo-branch-protection-set) | Set repo protection branch |
| [x gh repo branch protection unset](#x-gh-repo-branch-protection-unset) | Remove repo protection branch strategy |


### x gh repo branch protection ls

protection branch list


- **Usage**:

```sh
x gh repo branch protection ls
```

### x gh repo branch protection info

protection branch info


- **Usage**:

```sh
x gh repo branch protection info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


### x gh repo branch protection set

Set repo protection branch


- **Usage**:

```sh
x gh repo branch protection set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


### x gh repo branch protection unset

Remove repo protection branch strategy


- **Usage**:

```sh
x gh repo branch protection unset <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |
