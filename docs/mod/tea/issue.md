---
url: /mod/tea/issue.md
---
# x tea issue

repo issue management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tea issue ls](#x-tea-issue-ls) | List repo issue |
| [x tea issue create](#x-tea-issue-create) | Create issue |
| [x tea issue edit](#x-tea-issue-edit) | Edit issue |
| [x tea issue close](#x-tea-issue-close) | Close issue |
| [x tea issue reopen](#x-tea-issue-reopen) | Reopen issue |


### x tea issue ls

List repo issue


- **Examples**:

View closed issues with the label "bug" in the x-cmd/x-cmd repository

```sh
x tea issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **Usage**:

```sh
x tea issue ls
```

### x tea issue create

Create issue


- **Examples**:

Created an issue in the ollama/ollama repository with the title "A new bug", the content "it is a new bug"

```sh
x tea issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **Usage**:

```sh
x tea issue create
```

### x tea issue edit

Edit issue


- **Usage**:

```sh
x tea issue edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea issue close

Close issue


- **Examples**:

Close issue with ID 20.

```sh
x tea issue close -r x-cmd/x-cmd 20
```

- **Usage**:

```sh
x tea issue close <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The number that identifies the issue |


### x tea issue reopen

Reopen issue


- **Examples**:

Reopen the issue with ID 20 in the x-cmd/x-cmd repository

```sh
x tea issue reopen -r x-cmd/x-cmd 20
```

- **Usage**:

```sh
x tea issue reopen <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The number that identifies the issue |
