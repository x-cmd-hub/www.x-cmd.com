---
url: /mod/cb/issue.md
---
# x cb issue

repo issue management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cb issue ls](#x-cb-issue-ls) | List repo issue |
| [x cb issue create](#x-cb-issue-create) | Create issue |
| [x cb issue edit](#x-cb-issue-edit) | Edit issue |
| [x cb issue close](#x-cb-issue-close) | Close issue |
| [x cb issue reopen](#x-cb-issue-reopen) | Reopen issue |


### x cb issue ls

List repo issue


- **Examples**:

View closed issues with the label "bug" in the x-cmd/x-cmd repository

```sh
x cb issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **Usage**:

```sh
x cb issue ls
```

### x cb issue create

Create issue


- **Examples**:

Created an issue in the ollama/ollama repository with the title "A new bug", the content "it is a new bug"

```sh
x cb issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **Usage**:

```sh
x cb issue create
```

### x cb issue edit

Edit issue


- **Usage**:

```sh
x cb issue edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The number that identifies the issue |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | issue state |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--title` &lt;string&gt; | issue title |
| `--ref` &lt;base&gt; | base branch name or .sha=&lt;ref_SHA&gt; |
| `--body` &lt;string&gt; | The contents of the issue |
| `--assignees` &lt;Array&gt; | User responsible for this pull request |
| `--milestone` &lt;id&gt; | milestone number |
| `--due_date` &lt;timestamp&gt; | due date |
| `--unset_due_date` | unset due date |
| `--json`, `-j` | output raw JSON data |


### x cb issue close

Close issue


- **Examples**:

Close issue with ID 20.

```sh
x cb issue close -r x-cmd/x-cmd 20
```

- **Usage**:

```sh
x cb issue close <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The number that identifies the issue |


### x cb issue reopen

Reopen issue


- **Examples**:

Reopen the issue with ID 20 in the x-cmd/x-cmd repository

```sh
x cb issue reopen -r x-cmd/x-cmd 20
```

- **Usage**:

```sh
x cb issue reopen <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The number that identifies the issue |
