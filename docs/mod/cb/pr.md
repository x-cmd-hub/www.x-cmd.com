---
url: /mod/cb/pr.md
---
# x cb pr

repo pull request management

## Examples

List state is open pull requests

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

Created an pull request in the x-cmd/x-cmd repository with the title "The bug is fixed"

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cb pr ls](#x-cb-pr-ls) | List pull requests |
| [x cb pr create](#x-cb-pr-create) | Create pull request |
| [x cb pr edit](#x-cb-pr-edit) | Edit pull request |
| [x cb pr info](#x-cb-pr-info) | Show pull request info |
| [x cb pr merge](#x-cb-pr-merge) | Merge pull request |
| [x cb pr view](#x-cb-pr-view) | Use browser to open the pull request |


### x cb pr ls

List pull requests


- **Examples**:

List state is open pull requests

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

- **Usage**:

```sh
x cb pr ls [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | Filter pulls by state |
| `--sort` &lt;way&gt; |  | Sort pull requests |
| `--labels` &lt;labels&gt; |  | issue labels |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--milestone` &lt;id&gt; | milestone number |
| `--page` &lt;num&gt; | target page |
| `--limit` &lt;num&gt; | per page data number |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x cb pr create

Create pull request


- **Examples**:

Created an pull request in the x-cmd/x-cmd repository with the title "The bug is fixed"

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Usage**:

```sh
x cb pr create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--title` &lt;title&gt; | pull request title |
| `--head` &lt;branch&gt; | source branch |
| `--base` &lt;branch&gt; | target branch |
| `--body` &lt;content&gt; | pull request content |
| `--due_date` &lt;timestamp&gt; | due date |
| `--assignee` &lt;assignee&gt; | User responsible for this pull request |
| `--assignees` &lt;array&gt; | User responsible for this pull request |
| `--milestone` &lt;id&gt; | milestone number |
| `--labels` &lt;labels&gt; | labels |
| `--json`, `-j` | output raw JSON data |


### x cb pr edit

Edit pull request


- **Usage**:

```sh
x cb pr edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | pull request state |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--title` &lt;title&gt; | pull request title |
| `--base` &lt;branch&gt; | target branch |
| `--body` &lt;content&gt; | pull request content |
| `--due_date` &lt;timestamp&gt; | due date |
| `--unset_due_date` | unset due date |
| `--assignee` &lt;assignee&gt; | User responsible for this pull request |
| `--assignees` &lt;array&gt; | User responsible for this pull request |
| `--milestone` &lt;id&gt; | milestone number |
| `--labels` &lt;labels&gt; | labels |
| `--allow_maintainer_edit` | allow maintainer edit |
| `--json`, `-j` | output raw JSON data |


### x cb pr info

Show pull request info


- **Usage**:

```sh
x cb pr info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x cb pr merge

Merge pull request


- **Examples**:

Squash Merge &lt;pr_number&gt; PR on &lt;owner/repo&gt;

```sh
x cb repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Usage**:

```sh
x cb pr merge [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--merge_method` &lt;merge_method&gt; |  | merge method |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--MergeCommitID` &lt;string&gt; | Merge commit ID |
| `--MergeMessageField` &lt;string&gt; | Merge message field |
| `--MergeTitleField` &lt;string&gt; | Merge title field |
| `--head_commit_id` &lt;string&gt; | Head commit id |
| `--force_merge` | Force merge |
| `--delete_branch_after_merge` | Delete branch after merge |
| `--merge_when_checks_succeed` | merge when checks succeed |


### x cb pr view

Use browser to open the pull request


- **Usage**:

```sh
x cb pr view <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |
