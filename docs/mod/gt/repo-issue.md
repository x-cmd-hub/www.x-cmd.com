---
url: /mod/gt/repo-issue.md
---
# x gt repo issue

repo issue management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo issue ls](#x-gt-repo-issue-ls) | List repo issue |
| [x gt repo issue info](#x-gt-repo-issue-info) | Get repo issue detail info |
| [x gt repo issue log](#x-gt-repo-issue-log) | List the repo issue logs |
| [x gt repo issue comment](#x-gt-repo-issue-comment) | issue comment management |


### x gt repo issue ls

List repo issue


- **Usage**:

```sh
x gt repo issue ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--direction` &lt;desc,asc&gt; | sort direction |
| `--sort` &lt;created,updated&gt; | sort way |
| `--state` &lt;all,...&gt; | issue state |
| `--labels` &lt;labels(separator ,)&gt; | filter by labels |
| `--assignee` &lt;username&gt; | assignee |
| `--creator` &lt;username&gt; | creator |
| `--program` &lt;project_name&gt; | program name |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |


### x gt repo issue info

Get repo issue detail info


- **Usage**:

```sh
x gt repo issue info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue number(Case sensitive.Not with #) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | output raw JSON data |


### x gt repo issue log

List the repo issue logs


- **Usage**:

```sh
x gt repo issue log [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue number(Case sensitive.Not with #) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--sort` &lt;desc,asc&gt; | sort direction |
| `--json`, `-j` | output raw JSON data |


### x gt repo issue comment

issue comment management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt repo issue comment ls](#x-gt-repo-issue-comment-ls) | List all comment |
| [x gt repo issue comment create](#x-gt-repo-issue-comment-create) | Create comment |
| [x gt repo issue comment edit](#x-gt-repo-issue-comment-edit) | Edit comment |
| [x gt repo issue comment rm](#x-gt-repo-issue-comment-rm) | Remove comment |


### x gt repo issue comment ls

List all comment


- **Usage**:

```sh
x gt repo issue comment ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue number(Case sensitive.Not with #) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--since` &lt;ISO 8601&gt; | since date |
| `--order` &lt;asc,desc&gt; | sort direction |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |


### x gt repo issue comment create

Create comment


- **Usage**:

```sh
x gt repo issue comment create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue number(Case sensitive.Not with #) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--body` &lt;body&gt; | The contents of the comment |
| `--json`, `-j` | output raw JSON data |


### x gt repo issue comment edit

Edit comment


- **Usage**:

```sh
x gt repo issue comment edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue number(Case sensitive.Not with #) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--body` &lt;body&gt; | The contents of the comment |
| `--json`, `-j` | output raw JSON data |


### x gt repo issue comment rm

Remove comment


- **Usage**:

```sh
x gt repo issue comment rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue number(Case sensitive.Not with #) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
