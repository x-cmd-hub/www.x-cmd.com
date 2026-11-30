---
url: /mod/gt/enterprise.md
---
# x gt enterprise

enterprise management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt enterprise ls](#x-gt-enterprise-ls) | List all enterprise |
| [x gt enterprise info](#x-gt-enterprise-info) | Show enterprise detail information |
| [x gt enterprise repo](#x-gt-enterprise-repo) | enterprise repo management |
| [x gt enterprise member](#x-gt-enterprise-member) | enterprise member management |
| [x gt enterprise issue](#x-gt-enterprise-issue) | enterprise issue management |


### x gt enterprise ls

List all enterprise


- **Usage**:

```sh
x gt enterprise|ent ls
```

### x gt enterprise info

Show enterprise detail information


- **Usage**:

```sh
x gt enterprise|ent info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | enterprise space address |


### x gt enterprise repo

enterprise repo management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt enterprise repo ls](#x-gt-enterprise-repo-ls) | List enterprise repo |
| [x gt enterprise repo ll](#x-gt-enterprise-repo-ll) | Interactive UI show enterprise repo |
| [x gt enterprise repo create](#x-gt-enterprise-repo-create) | Create enterprise repo |


### x gt enterprise repo ls

List enterprise repo


- **Usage**:

```sh
x gt enterprise|ent repo ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | enterprise space address |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--type` &lt;all,public,internal,private&gt; | filter by repo type |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--direct` | only get direct repo |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt enterprise repo ll

Interactive UI show enterprise repo


- **Usage**:

```sh
x gt enterprise|ent repo ll [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | enterprise space address |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo_type` &lt;all&#124;public&#124;internal&#124;private&gt; | type |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--direct` | only get direct repo |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt enterprise repo create

Create enterprise repo


- **Examples**:

Create &lt;repo_name&gt; repo on &lt;enterprise&gt; enterprise

```sh
x gt enterprise repo create <enterprise>/<repo_name>
```

Create &lt;repo_name&gt; repo on &lt;enterprise&gt; enterprise

```sh
x gt enterprise repo create --enterprise <enterprise> <repo_name>
```

- **Usage**:

```sh
x gt enterprise|ent repo create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--enterprise`, `-e` &lt;enterprise_address&gt; | enterprise space address |
| `-p`, `--path` &lt;repo_path&gt; | repo path |
| `--access` &lt;private,public,innerSource&gt; | repo access |
| `--description` &lt;desc&gt; | description |
| `--homepage` &lt;url&gt; | homepage |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore template |
| `--license_template` &lt;license_name&gt; | License template |
| `--project_creator` &lt;username&gt; | repo manager |
| `--members` &lt;login or email(separator ,)&gt; | members(user login or email) |
| `--no_issue` | Ban repo issue |
| `--no_wiki` | Ban repo wiki |
| `--no_comment` | Ban repo comment |
| `--auto_init` | Initialize the repository with README |
| `--outsourced` | Mark repo is outsourced |
| `--json`, `-j` | output raw JSON data |


### x gt enterprise member

enterprise member management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt enterprise member ls](#x-gt-enterprise-member-ls) | Interactive UI show repo of enterprise member |
| [x gt enterprise member ll](#x-gt-enterprise-member-ll) | List enterprise member |
| [x gt enterprise member add](#x-gt-enterprise-member-add) | Add enterprise member |
| [x gt enterprise member edit](#x-gt-enterprise-member-edit) | Edit enterprise member info |
| [x gt enterprise member info](#x-gt-enterprise-member-info) | Show member user info |
| [x gt enterprise member rm](#x-gt-enterprise-member-rm) | Remove member |


### x gt enterprise member ls

Interactive UI show repo of enterprise member


- **Usage**:

```sh
x gt enterprise|ent member ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | enterprise space address |
| `--role` &lt;all&#124;member&#124;admin&gt; | filter role type |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt enterprise member ll

List enterprise member


- **Usage**:

```sh
x gt enterprise|ent member ll [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | enterprise space address |
| `--role` &lt;all&#124;member&#124;admin&gt; | filter role type |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt enterprise member add

Add enterprise member


- **Usage**:

```sh
x gt enterprise|ent member add [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login address |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | enterprise space address |
| `--role` &lt;member&#124;admin&#124;outsourced&gt; | member role |
| `--email` &lt;email&gt; | member email |
| `--name` &lt;mark_name&gt; | member real name(mark name) |


### x gt enterprise member edit

Edit enterprise member info


- **Usage**:

```sh
x gt enterprise|ent member edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login address |


### x gt enterprise member info

Show member user info


- **Usage**:

```sh
x gt enterprise|ent member info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login address |


### x gt enterprise member rm

Remove member


- **Usage**:

```sh
x gt enterprise|ent member rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login address |


### x gt enterprise issue

enterprise issue management


- **Examples**:

List all open state issue which is from &lt;username&gt; assignee on &lt;enterprise&gt; enterprise

```sh
x gt enterprise issue ls --enterprise <enterprise> --assignee <username>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt enterprise issue ls](#x-gt-enterprise-issue-ls) | List enterprise issue |
| [x gt enterprise issue info](#x-gt-enterprise-issue-info) | Get enterprise issue info |


### x gt enterprise issue ls

List enterprise issue


- **Usage**:

```sh
x gt enterprise|ent issue ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | enterprise space address |
| `--direction` &lt;asc,desc&gt; | sort direction |
| `--sort` &lt;created,updated&gt; | sort way |
| `--state` &lt;open,progressing,closed,rejected&gt; | issue state |
| `--labels` &lt;label(separator ,)&gt; | labels filter |
| `--milestone` &lt;id&gt; | milestone ID |
| `--assignee` &lt;username&gt; | assignee |
| `--creator` &lt;username&gt; | creator |
| `--program` &lt;project_name&gt; | program name |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |


### x gt enterprise issue info

Get enterprise issue info


- **Usage**:

```sh
x gt enterprise|ent issue info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue number(Case sensitive.Not with #) |
