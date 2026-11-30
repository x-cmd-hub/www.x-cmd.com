---
url: /mod/gt/user.md
---
# x gt user

user management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt user info](#x-gt-user-info) | Show user information |
| [x gt user email](#x-gt-user-email) | List current user emails |
| [x gt user issue](#x-gt-user-issue) | List user issue |
| [x gt user ssh](#x-gt-user-ssh) | user public key management |
| [x gt user repo](#x-gt-user-repo) | user repo management |


### x gt user info

Show user information


- **Examples**:

Show current user information

```sh
x gt user info
```

Show &lt;username&gt; user information

```sh
x gt user info <username>
```

- **Usage**:

```sh
x gt user info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json`, `-j` | output raw JSON data |


### x gt user email

List current user emails


- **Usage**:

```sh
x gt user email [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |


### x gt user issue

List user issue


- **Usage**:

```sh
x gt user issue [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--filter` &lt;assigned,created,all&gt; | issue filter |
| `--state` &lt;state&gt; | issue state |
| `--direction` &lt;desc,asc&gt; | sort direction |
| `--labels` &lt;labels(separator ,)&gt; | filter by labels |
| `--since` &lt;ISO 8601&gt; | start update time |
| `--schedule` &lt;ISO 8601&gt; | plan start date |
| `--deadline` &lt;ISO 8601&gt; | plan deadline date |
| `--created_at` &lt;ISO 8601&gt; | issue create time |
| `--finished_at` &lt;ISO 8601&gt; | issue completion time |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |


### x gt user ssh

user public key management


- **Examples**:

List current user SSH public key

```sh
x gt user ssh ls
```

Use stdin pass public key to create public SSH key

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt user ssh ls](#x-gt-user-ssh-ls) | List public SSH keys for user |
| [x gt user ssh create](#x-gt-user-ssh-create) | Create a public SSH key for user |
| [x gt user ssh info](#x-gt-user-ssh-info) | Output a public SSH key information |
| [x gt user ssh rm](#x-gt-user-ssh-rm) | Remove a public SSH ssh for user |


### x gt user ssh ls

List public SSH keys for user


- **Usage**:

```sh
x gt user ssh ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Specify username. default is current user |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt user ssh create

Create a public SSH key for user


- **Examples**:

Create a public SSH key and the key title is &lt;title&gt;

```sh
x gt user ssh create --title <title> "ssh-rsa ..."
```

Use stdin pass SSH public key to create

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **Usage**:

```sh
x gt user ssh create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The public SSH key, stdin '-' |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--title` &lt;title&gt; | A descriptive name for the new key. default is key prefix |
| `--json`, `-j` | output raw JSON data |


### x gt user ssh info

Output a public SSH key information


- **Usage**:

```sh
x gt user ssh info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | public key ID (obtain by `x gt user ssh ls`) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json`, `-j` | output raw JSON data |


### x gt user ssh rm

Remove a public SSH ssh for user


- **Usage**:

```sh
x gt user ssh rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | public key ID (obtain by `x gt user ssh ls`) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yes`, `-y` | Ignore remove prompt interception |


### x gt user repo

user repo management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt user repo ll](#x-gt-user-repo-ll) | List user repo |
| [x gt user repo ls](#x-gt-user-repo-ls) | Interactive UI show repo of user |
| [x gt user repo create](#x-gt-user-repo-create) | Create current user repo |


### x gt user repo ll

List user repo


- **Examples**:

List current user repos

```sh
x gt user repo ls
```

List &lt;username&gt; user repos

```sh
x gt user repo ls <username>
```

- **Usage**:

```sh
x gt user repo ll [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | filter by repo type |
| `--affiliation` &lt;owner,organization_member...&gt; | filter by repo affiliation |
| `--direction` &lt;direction_way&gt; | sort direction |
| `--sort` &lt;sort_way&gt; | sort way |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt user repo ls

Interactive UI show repo of user


- **Examples**:

Interactive UI show repos of current user

```sh
x gt user repo ls
```

Interactive UI show repos of &lt;username&gt; user

```sh
x gt user repo ls <username>
```

- **Usage**:

```sh
x gt user repo ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | filter by repo type |
| `--affiliation` &lt;owner,organization_member...&gt; | filter by repo affiliation |
| `--direction` &lt;direction_way&gt; | sort direction |
| `--sort` &lt;sort_way&gt; | sort way |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |


### x gt user repo create

Create current user repo


- **Usage**:

```sh
x gt user repo create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--access` &lt;private,public&gt; | repo access |
| `-p`, `--path` &lt;path&gt; | repo path |
| `--description` &lt;desc&gt; | repo description |
| `--homepage` &lt;url&gt; | repo homepage |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore template |
| `--license_template` &lt;license_name&gt; | License template |
| `--no_issue` | Ban repo issue |
| `--no_wiki` | Ban repo wiki |
| `--no_comment` | Ban repo comment |
| `--auto_init` | Initialize the repository with README |
| `--json`, `-j` | output raw JSON data |
