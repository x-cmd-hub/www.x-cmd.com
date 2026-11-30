---
url: /mod/gt/issue.md
---
# x gt issue

issue management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt issue ls](#x-gt-issue-ls) | List issue |
| [x gt issue info](#x-gt-issue-info) | Get issue info |
| [x gt issue create](#x-gt-issue-create) | Create issue |
| [x gt issue edit](#x-gt-issue-edit) | Edit issue |


### x gt issue ls

List issue by owner



`x gt issue ls` is multi-command merge sugar to conveniently use
* `x gt user issue`
* `x gt repo issue ls`
* `x gt enterprise issue ls`

If you need more control options or using in script, Please use them


- **Examples**:

List current user issues

```sh
x gt issue ls
```

List &lt;owner/repo&gt; repo issues

```sh
x gt issue ls <owner/repo>
```

List &lt;enterprise_address&gt; enterprise issues

```sh
x gt issue ls <enterprise_address>
```

- **Usage**:

```sh
x gt issue ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | owner path(enterprise&#124;owner/repo) [optional: use current user] |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--direction` &lt;asc,desc&gt; | sort direction |
| `--state` &lt;open,progressing,closed,rejected&gt; | issue state |
| `--labels` &lt;label(separator ,)&gt; | labels filter |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |


### x gt issue info

Get issue info



`x gt issue info` is multi-command merge sugar to conveniently use
* `x gt repo issue info`
* `x gt enterprise issue info`

If you need more control options or using in script, Please use them


- **Examples**:

Get &lt;issue_number&gt; issue information from &lt;owner&gt;/&lt;repo&gt; repo

```sh
x gt issue info --owner <owner>/<repo> <issue_number>
```

Get &lt;issue_number&gt; issue information from &lt;owner&gt;/&lt;repo&gt; repo

```sh
x gt issue info <owner>/<repo>/<issue_number>
```

Get &lt;issue_number&gt; issue information from &lt;enterprise_address&gt; enterprise

```sh
x gt issue info --owner <enterprise_address> <issue_number>
```

Get &lt;issue_number&gt; issue information from &lt;enterprise_address&gt; enterprise

```sh
x gt issue info <enterprise_address>/<issue_number>
```

- **Usage**:

```sh
x gt issue info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue number(Case sensitive.Not with #) |


### x gt issue create

Create issue


- **Usage**:

```sh
x gt issue create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--owner` &lt;path&gt; | Provide owner name(enterprise,ownerPath/RepoPath) |
| `--title` &lt;title&gt; | issue title |
| `--body` &lt;str&gt; | issue describe (support markdown) |
| `--type` &lt;issue_type&gt; | custom issue type |
| `--assignee` &lt;user_login&gt; | issue assignee |
| `--collaborators` &lt;user_login(separator ,)&gt; | issue collaborators |
| `--milestone` &lt;id&gt; | milestone ID |
| `--labels` &lt;label(separator ,)&gt; | issue labels |
| `--program` &lt;id&gt; | project ID |
| `--security` | Mark private issue |
| `--json`, `-j` | output raw JSON data |


### x gt issue edit

Edit issue


- **Examples**:

Change &lt;enterprise_address&gt; enterprise &lt;issue_number&gt; issue state to progressing

```sh
x gt issue edit --owner <enterprise_address> --state progressing <issue_number>
```

- **Usage**:

```sh
x gt issue edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue number(Case sensitive.Not with #) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--owner` &lt;path&gt; | Provide owner name(enterprise,ownerPath/RepoPath) |
| `--state` &lt;open,progressing,closed&gt; | issue state |
| `--title` &lt;title&gt; | issue title |
| `--body` &lt;str&gt; | issue describe (support markdown) |
| `--type` &lt;issue_type&gt; | custom issue type |
| `--assignee` &lt;user_login&gt; | issue assignee |
| `--collaborators` &lt;user_login(separator ,)&gt; | issue collaborators |
| `--milestone` &lt;id&gt; | milestone ID |
| `--labels` &lt;label(separator ,)&gt; | issue labels |
| `--program` &lt;id&gt; | project ID |
| `--security` | Mark private issue |
| `--json`, `-j` | output raw JSON data |
