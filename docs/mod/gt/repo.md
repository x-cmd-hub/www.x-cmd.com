---
url: /mod/gt/repo.md
---
# x gt repo

repository management

## Examples

Output as list current user repos

```sh
x gt repo ll
```

Interactive UI show current user repositories

```sh
x gt repo ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo ls](#x-gt-repo-ls) | Interactive UI show repo by owner |
| [x gt repo browse](#x-gt-repo-browse) | Open repo in the web browser |
| [x gt repo ll](#x-gt-repo-ll) | List repo |
| [x gt repo create](#x-gt-repo-create) | Create repo |
| [x gt repo edit](#x-gt-repo-edit) | Edit repo configure |
| [x gt repo rename](#x-gt-repo-rename) | Rename repo |
| [x gt repo info](#x-gt-repo-info) | Show repo detailed information |
| [x gt repo rm](#x-gt-repo-rm) | Remove repo |
| [x gt repo clear](#x-gt-repo-clear) | Clear repo |
| [x gt repo cl](#x-gt-repo-cl) | clone repo from Gitee |
| [x gt repo fork](#x-gt-repo-fork) | Fork repo from Gitee |
| [x gt repo apply](#x-gt-repo-apply) | Manage repo by declare configure |
| [x gt repo collaborator](/mod/gt/repo-collaborator.md) | repo collaborator management |
| [x gt repo pr](/mod/gt/repo-pr.md) | repo pull request management |
| [x gt repo issue](/mod/gt/repo-issue.md) | repo issue management |
| [x gt repo tag](/mod/gt/repo-tag.md) | repo tag management |
| [x gt repo push](/mod/gt/repo-push.md) | repo push rule management |
| [x gt repo hook](/mod/gt/repo-hook.md) | repo webhooks management |
| [x gt repo page](/mod/gt/repo-page.md) | repo pages management |
| [x gt repo commit](/mod/gt/repo-commit.md) | repo commit management |
| [x gt repo branch](/mod/gt/repo-branch.md) | repo branch management |
| [x gt repo release](/mod/gt/repo-release.md) | repo release management |


### x gt repo ls

Interactive UI show repo by owner



`x gt repo ls` is multi-command merge sugar to conveniently use
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`



If you need more control options, Please use them


- **Examples**:

Interactive UI show current user repositories

```sh
x gt repo ls
```

Interactive UI show &lt;org_path&gt; repositories

```sh
x gt repo ls <org_path>
```

- **Usage**:

```sh
x gt repo ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt; (default ownerPath: current user) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |


### x gt repo browse

Open repo in the web browser



::: tip Setting environment variables `BROWSER` can be specified to use a browser to open
`BROWSER = "open -a '/Applications/Google Chrome.app'"`
:::


- **Usage**:

```sh
x gt repo browse|b <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gt repo ll

List repo by owner



`x gt repo ls` is multi-command merge sugar to conveniently use
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`

If you need more control options or using in script, Please use them


- **Examples**:

Output as list current user repos

```sh
x gt repo ls
```

Output as list &lt;org_path&gt; repos

```sh
x gt repo ls <org_path>
```

- **Usage**:

```sh
x gt repo ll [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt; (default ownerPath: current user) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |


### x gt repo create

Create repo



`x gt repo create` is multi-command merge sugar to conveniently use
* `x gt user repo create`
* `x gt org repo create`
* `x gt enterprise repo create`

If you need more control options or using in script, Please use them


- **Examples**:

Create a repo named &lt;repo_name&gt; for current user

```sh
x gt repo create <repo_name>
```

Create a repo named &lt;repo_name&gt; for &lt;org_path&gt; organization

```sh
x gt repo create <org_path>/<repo_name>
```

- **Usage**:

```sh
x gt repo create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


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


### x gt repo edit

Edit repo configure


- **Examples**:

Change the x-cmd repository to a private repository

```sh
x gt repo edit --access private user/x-cmd
```

Rename the repository "x-cmd" to "myrepo"

```sh
x gt repo edit --name myrepo user/x-cmd
```

Change the default branch of the x-cmd repository to 'main' and disable issue creation

```sh
x gt repo edit --default_branch main --no_issues user/x-cmd
```

- **Usage**:

```sh
x gt repo edit|ed [FLAGS] <#1>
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


### x gt repo rename

Rename repo


- **Usage**:

```sh
x gt repo rename [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Repo Rename |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | output raw JSON data |
| `--yes`, `-y` | Ignore rename prompt interception |


### x gt repo info

Show repo detailed information


- **Usage**:

```sh
x gt repo info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json`, `-j` | output raw JSON data |


### x gt repo rm

Remove repo


- **Usage**:

```sh
x gt repo rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yes`, `-y` | Ignore remove prompt interception |


### x gt repo clear

Clear repo


- **Usage**:

```sh
x gt repo clear [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yes`, `-y` | Ignore remove prompt interception |


### x gt repo cl

clone repo from Gitee


- **Usage**:

```sh
x gt repo cl|clone <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `#2` | directory |


### x gt repo fork

Fork repo from Gitee


- **Examples**:

Fork &lt;owner/repo&gt; repo to current user repositories

```sh
x gt repo fork <owner/repo>
```

- **Usage**:

```sh
x gt repo fork [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Target repo &lt;ownerPath&gt;/&lt;RepoPath&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Forking into an organization |
| `-p`, `--path` &lt;path&gt; | fork repo path. (default source repo path) |
| `--name` &lt;name&gt; | fork repo name. (default source repo name) |
| `--json`, `-j` | output raw JSON data |


### x gt repo apply

Manage repo by declare configure


- **Examples**:

Use repo.yml declare configure manage repo

```sh
x gt repo apply ./repo.yml
```

Use repo.yml declare configure manage repo, And alias configure's user 'bot' to 'x-cmd-bot'

```sh
x gt repo apply ./repo.yml bot=x-cmd-bot
```

Use stdin declare configure data manage repo

```sh
cat ./repo.yml | x gt repo apply -
```

- **Usage**:

```sh
x gt repo apply <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | declare file path(yml, json), stdin '-' |
| `#n` | alias name list |
