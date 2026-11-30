---
url: /mod/gt/repo-commit.md
---
# x gt repo commit

repo commit management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo commit ls](#x-gt-repo-commit-ls) | List repo all commit information |
| [x gt repo commit info](#x-gt-repo-commit-info) | Show repo detail commit information |
| [x gt repo commit diff](#x-gt-repo-commit-diff) | Show diff between commit information |


### x gt repo commit ls

List repo all commit information


- **Usage**:

```sh
x gt repo commit ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | base commit SHA or branch name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `-p`, `--path` &lt;filer_path&gt; | filter by repo file path |
| `--author` &lt;user&#124;email&gt; | filter by user email or username |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |


### x gt repo commit info

Show repo detail commit information


- **Usage**:

```sh
x gt repo commit info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | base commit SHA or branch name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | output raw JSON data |


### x gt repo commit diff

Show diff between commit information


- **Usage**:

```sh
x gt repo commit diff [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--base` &lt;branch&#124;commit SHA&gt; | base commit SHA or branch name |
| `--head` &lt;branch&#124;commit SHA&gt; | target commit SHA or branch name |
