---
url: /mod/gh/repo-pr.md
---
# x gh repo pr

repo pull request management

## Examples

List &lt;owner/repo&gt; state is open PR

```sh
x gh repo pr ls --repo <owner/repo>
```

Squash Merge &lt;pr_number&gt; PR on &lt;owner/repo&gt;

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo pr ls](#x-gh-repo-pr-ls) | List pull requests |
| [x gh repo pr merge](#x-gh-repo-pr-merge) | Merge pull request |
| [x gh repo pr create](#x-gh-repo-pr-create) | Create pull request |
| [x gh repo pr edit](#x-gh-repo-pr-edit) | Edit pull request |
| [x gh repo pr info](#x-gh-repo-pr-info) | Show pull request info |


### x gh repo pr ls

List pull requests


- **Examples**:

List state is open pull requests

```sh
x gh repo pr ls --repo <owner/repo>
```

- **Usage**:

```sh
x gh repo pr ls
```

### x gh repo pr merge

Merge pull request


- **Examples**:

Squash Merge &lt;pr_number&gt; PR on &lt;owner/repo&gt;

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Usage**:

```sh
x gh repo pr merge <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gh repo pr create

Create pull request


- **Usage**:

```sh
x gh repo pr create
```

### x gh repo pr edit

Edit pull request


- **Usage**:

```sh
x gh repo pr edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gh repo pr info

Show pull request info


- **Usage**:

```sh
x gh repo pr info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |
