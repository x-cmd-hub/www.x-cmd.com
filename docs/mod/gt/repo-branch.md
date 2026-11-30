---
url: /mod/gt/repo-branch.md
---
# x gt repo branch

repo branch management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo branch ls](#x-gt-repo-branch-ls) | List repo branch list |
| [x gt repo branch info](#x-gt-repo-branch-info) | Show the branch detail info |
| [x gt repo branch create](#x-gt-repo-branch-create) | Create repo branch |
| [x gt repo branch default](#x-gt-repo-branch-default) | Setup repo default branch |
| [x gt repo branch protection](#x-gt-repo-branch-protection) | repo protection branch management |


### x gt repo branch ls

List repo branch list


- **Usage**:

```sh
x gt repo branch ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt repo branch info

Show the branch detail info


- **Usage**:

```sh
x gt repo branch info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | output raw JSON data |


### x gt repo branch create

Create repo branch


- **Usage**:

```sh
x gt repo branch create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--refs` &lt;branch&gt; | starting branch name |
| `--json`, `-j` | output raw JSON data |


### x gt repo branch default

Setup repo default branch


- **Usage**:

```sh
x gt repo branch default [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | output raw JSON data |


### x gt repo branch protection

repo protection branch management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt repo branch protection set](#x-gt-repo-branch-protection-set) | Set repo protection branch strategy |
| [x gt repo branch protection edit](#x-gt-repo-branch-protection-edit) | Edit repo protection branch strategy |
| [x gt repo branch protection unset](#x-gt-repo-branch-protection-unset) | Remove repo protection branch strategy |


### x gt repo branch protection set

Set repo protection branch strategy


- **Usage**:

```sh
x gt repo branch protection set [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | output raw JSON data |


### x gt repo branch protection edit

Edit repo protection branch strategy


- **Usage**:

```sh
x gt repo branch protection edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | target branch name or wildcard |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--pusher` &lt;admin&#124;none&#124;username(separator ;)&gt; | allow push name list |
| `--merger` &lt;admin&#124;none&#124;username(separator ;)&gt; | allow merge name list |
| `--new_wildcard` &lt;wildcard&gt; | update new wildcard |


### x gt repo branch protection unset

Remove repo protection branch strategy


- **Usage**:

```sh
x gt repo branch protection unset [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | target branch name or wildcard |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
