---
url: /mod/gt/org.md
---
# x gt org

organization management

## Examples

List all organizations for the user

```sh
x gt org ls
```

Add the &lt;user&gt; member to the &lt;org&gt; and grant them admin privileges

```sh
x gt org membership add --org <org> --role admin <user>
```

List all public repositories under an organization with interactive UI

```sh
x gt org repo ls --type public x-cmd
```

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x gt org repo create <org_path>/<repo_name>
```

View closed issues with the label "bug" in the x-cmd organization

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt org ls](#x-gt-org-ls) | List all organizations |
| [x gt org info](#x-gt-org-info) | Show org information |
| [x gt org create](#x-gt-org-create) | Create org |
| [x gt org membership](#x-gt-org-membership) | org membership management |
| [x gt org repo](#x-gt-org-repo) | org repo management |
| [x gt org issue](#x-gt-org-issue) | List organization issue |
| [x gt org apply](#x-gt-org-apply) | Manage org by declare configure |


### x gt org ls

List all organizations


- **Examples**:

List all organizations for the user

```sh
x gt org ls
```

- **Usage**:

```sh
x gt org ls
```

### x gt org info

Show org information


- **Examples**:

View the information about the x-cmd organization

```sh
x gt org info x-cmd
```

- **Usage**:

```sh
x gt org info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


### x gt org create

Create org


- **Examples**:

Create an organization called &lt;org&gt;

```sh
x gt org create <org>
```

- **Usage**:

```sh
x gt org create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization name |


### x gt org membership

org membership management


- **Examples**:

List all organization members with an interactive UI

```sh
x gt org membership ls --org x-cmd
```

Add the &lt;user&gt; member to the &lt;org&gt; and grant them admin privileges

```sh
x gt org membership add --org <org> --role admin <user>
```

Remove the member for &lt;user&gt; in the &lt;org&gt; organization

```sh
x gt org membership rm --org <org> <user>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt org membership ls](#x-gt-org-membership-ls) | Interactive UI show org membership |
| [x gt org membership ll](#x-gt-org-membership-ll) | List org membership |
| [x gt org membership info](#x-gt-org-membership-info) | Show team membership info |
| [x gt org membership add](#x-gt-org-membership-add) | Add org membership |
| [x gt org membership edit](#x-gt-org-membership-edit) | Update org membership role |
| [x gt org membership rm](#x-gt-org-membership-rm) | Remove org membership |


### x gt org membership ls

Interactive UI show org membership


- **Examples**:

List all members of the x-cmd organization using an interactive UI

```sh
x gt org membership ls --org x-cmd
```

- **Usage**:

```sh
x gt org membership|member ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--org` &lt;org_path&gt; | org space address |
| `--role` &lt;all,member,admin"&gt; | member role filter |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt org membership ll

List org membership


- **Examples**:

List all members of the x-cmd organization using an terminal table

```sh
x gt org membership ll --org x-cmd
```

- **Usage**:

```sh
x gt org membership|member ll [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--org` &lt;org_path&gt; | org space address |
| `--role` &lt;all,member,admin"&gt; | member role filter |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt org membership info

Show team membership info


- **Examples**:

View the member information for &lt;user&gt; in the &lt;org&gt; organization

```sh
x gt org membership info --org <org> <user>
```

- **Usage**:

```sh
x gt org membership|member info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |


### x gt org membership add

Add org membership


- **Examples**:

Add the &lt;user&gt; member to the &lt;org&gt;

```sh
x gt org membership add --org <org> <user>
```

Add the &lt;user&gt; member to the &lt;org&gt; and grant them admin privileges

```sh
x gt org membership add --org <org> --role admin <user>
```

- **Usage**:

```sh
x gt org membership|member add <#n> <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` |  |
| `#1` | user login path |


### x gt org membership edit

Update org membership role


- **Examples**:

Edit the &lt;user&gt; member in the &lt;org&gt; organization to admin privileges

```sh
x gt org membership edit --org <org> --role admin <user>
```

- **Usage**:

```sh
x gt org membership|member edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |


### x gt org membership rm

Remove org membership


- **Examples**:

Remove the member for &lt;user&gt; in the &lt;org&gt; organization

```sh
x gt org membership rm --org <org> <user>
```

- **Usage**:

```sh
x gt org membership|member rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |
| `#n` |  |


### x gt org repo

org repo management


- **Examples**:

Create &lt;repo_name&gt; repo on &lt;org_path&gt; origanization

```sh
x gt org repo create <org_path>/<repo_name>
```

Change the x-cmd repository to a private repository

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt org repo ls](#x-gt-org-repo-ls) | Interactive UI show organization repo |
| [x gt org repo ll](#x-gt-org-repo-ll) | List org repo |
| [x gt org repo create](#x-gt-org-repo-create) | Create origanization repo |
| [x gt org repo edit](#x-gt-org-repo-edit) | Edit origanization repo configure |


### x gt org repo ls

Interactive UI show organization repo


- **Examples**:

List all public repositories under an organization with interactive UI

```sh
x gt org repo ls --type public x-cmd
```

- **Usage**:

```sh
x gt org repo ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | filter type |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |


### x gt org repo ll

List org repo


- **Examples**:

List all public repositories under an organization with table

```sh
x gt org repo ll --type public x-cmd
```

- **Usage**:

```sh
x gt org repo ll [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | filter type |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |


### x gt org repo create

Create origanization repo


- **Examples**:

Create &lt;repo_name&gt; repo on &lt;org_path&gt; origanization

```sh
x gt org repo create <org_path>/<repo_name>
```

Create &lt;repo_name&gt; repo on &lt;org_path&gt; origanization

```sh
x gt org repo create --org <org_path> <repo_name>
```

- **Usage**:

```sh
x gt org repo create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--org` &lt;org_path&gt; | organization space path |
| `-p`, `--path` &lt;path&gt; | repo path |
| `--description` &lt;desc&gt; | repo description |
| `--homepage` &lt;url&gt; | repo homepage |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore template |
| `--license_template` &lt;license_name&gt; | License template |
| `--json`, `-j` | output raw JSON data |
| `--no_issue` | Ban repo issue |
| `--no_wiki` | Ban repo wiki |
| `--no_comment` | Ban repo comment |
| `--auto_init` | Initialize the repository with README |


### x gt org repo edit

Edit origanization repo configure


- **Examples**:

Change the x-cmd repository to a private repository

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

Rename the repository "x-cmd" to "myrepo"

```sh
x gt org repo edit --name myrepo x-cmd/x-cmd
```

- **Usage**:

```sh
x gt org repo edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--name` &lt;rename&gt; | repo rename |
| `--access` &lt;private,public&gt; | repo access |
| `-p`, `--path` &lt;path&gt; | repo path |
| `--description` &lt;desc&gt; | repo description |
| `--homepage` &lt;url&gt; | repo homepage |
| `--default_branch` &lt;branch_name&gt; | repo default branch |
| `--default_merge_method` &lt;way&gt; | repo default merge PR way |
| `--no_issue` | Ban repo issue |
| `--no_wiki` | Ban repo wiki |
| `--no_comment` | Ban repo comment |
| `--no_security_hole` | Ban repo issue public access |
| `--no_pull_requests` | Ban repo pull request |
| `--no_online_edit` | Ban repo online edit |
| `--no_lightweight_pr` | Ban repo lightweight pr |
| `--yes`, `-y` | Ignore edit access private prompt interception |
| `--json`, `-j` | output raw JSON data |


### x gt org issue

List organization issue


- **Examples**:

List the issues in the x-cmd organization

```sh
x gt org issue --org x-cmd
```

View closed issues with the label "bug" in the x-cmd organization

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

- **Usage**:

```sh
x gt org issue [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--org` &lt;org_path&gt; | organization path |
| `--direction` &lt;asc,desc&gt; | sort direction |
| `--sort` &lt;created,updated&gt; | sort way |
| `--state` &lt;open,progressing,closed,rejected&gt; | issue state |
| `--filter` &lt;assigned,created,all&gt; | issue filter |
| `--labels` &lt;label(separator ,)&gt; | labels filter |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |


### x gt org apply

Manage org by declare configure


- **Examples**:

Use org.yml declare configure manage org

```sh
x gt org apply ./org.yml
```

Use org.yml declare configure manage org, And alias configure's user 'bot' to 'x-cmd-bot'

```sh
x gt org apply ./org.yml bot=x-cmd-bot
```

Use stdin declare configure data manage org

```sh
cat ./org.yml | x gt org apply -
```

- **Usage**:

```sh
x gt org apply <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | declare file path(yml, json), stdin '-' |
| `#n` | alias name list |
