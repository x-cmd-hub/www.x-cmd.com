---
url: /mod/gh/org.md
---
# x gh org

organization management

## Examples

List all organizations for the user

```sh
x gh org ls
```

Add the &lt;user&gt; member to the &lt;org&gt; and grant them admin privileges

```sh
x gh org membership add --org <org> --role admin <user>
```

List all public repositories under an organization with interactive UI

```sh
x gh org repo ls --type public x-cmd
```

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x gh org repo create <org_path>/<repo_name>
```

View closed issues with the label "bug" in the x-cmd organization

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh org ls](#x-gh-org-ls) | List all organizations |
| [x gh org info](#x-gh-org-info) | Show org information |
| [x gh org membership](#x-gh-org-membership) | org membership management |
| [x gh org repo](#x-gh-org-repo) | org repo management |
| [x gh org issue](#x-gh-org-issue) | List organization issue |
| [x gh org apply](#x-gh-org-apply) | Manage org by declare configure |


### x gh org ls

List all organizations


- **Examples**:

List all organizations for the user

```sh
x gh org ls
```

List all organizations for the &lt;user&gt;

```sh
x gh org ls --user <user>
```

- **Usage**:

```sh
x gh org ls
```

### x gh org info

Show org information


- **Examples**:

View the information about the x-cmd organization

```sh
x gh org info x-cmd
```

- **Usage**:

```sh
x gh org info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


### x gh org membership

org membership management


- **Examples**:

List all organization members with an interactive UI

```sh
x gh org membership ls --org x-cmd
```

Add the &lt;user&gt; member to the &lt;org&gt; and grant them admin privileges

```sh
x gh org membership add --org <org> --role admin <user>
```

Remove the member for &lt;user&gt; in the &lt;org&gt; organization

```sh
x gh org membership rm --org <org> <user>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh org membership ls](#x-gh-org-membership-ls) | Interactive UI show org membership |
| [x gh org membership ll](#x-gh-org-membership-ll) | List org membership |
| [x gh org membership add](#x-gh-org-membership-add) | Add org membership |
| [x gh org membership edit](#x-gh-org-membership-edit) | Update org membership role |
| [x gh org membership info](#x-gh-org-membership-info) | Show team membership info |
| [x gh org membership rm](#x-gh-org-membership-rm) | Remove org membership |


### x gh org membership ls

Interactive UI show org membership


- **Examples**:

List all members of the x-cmd organization using an interactive UI

```sh
x gh org membership ls --org x-cmd
```

- **Usage**:

```sh
x gh org membership|member ls
```

### x gh org membership ll

List org membership


- **Examples**:

List all members of the x-cmd organization using an terminal table

```sh
x gh org membership ll --org x-cmd
```

- **Usage**:

```sh
x gh org membership|member ll
```

### x gh org membership add

Add org membership


- **Examples**:

Add the &lt;user&gt; member to the &lt;org&gt;

```sh
x gh org membership add --org <org> <user>
```

Add the &lt;user&gt; member to the &lt;org&gt; and grant them admin privileges

```sh
x gh org membership add --org <org> --role admin <user>
```

- **Usage**:

```sh
x gh org membership|member add <#n> <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | user login path |
| `#1` | user login path |


### x gh org membership edit

Update org membership role


- **Examples**:

Edit the &lt;user&gt; member in the &lt;org&gt; organization to admin privileges

```sh
x gh org membership edit --org <org> --role admin <user>
```

- **Usage**:

```sh
x gh org membership|member edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |


### x gh org membership info

Show team membership info


- **Examples**:

View the member information for &lt;user&gt; in the &lt;org&gt; organization

```sh
x gh org membership info --org <org> <user>
```

- **Usage**:

```sh
x gh org membership|member info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |


### x gh org membership rm

Remove org membership


- **Examples**:

Remove the member for &lt;user&gt; in the &lt;org&gt; organization

```sh
x gh org membership rm --org <org> <user>
```

- **Usage**:

```sh
x gh org membership|member rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |
| `#n` | user login path |


### x gh org repo

org repo management


- **Examples**:

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x gh org repo create <org_path>/<repo_name>
```

Change the x-cmd repository to a private repository

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh org repo ls](#x-gh-org-repo-ls) | Interactive UI show organization repo |
| [x gh org repo ll](#x-gh-org-repo-ll) | List org repo |
| [x gh org repo create](#x-gh-org-repo-create) | Create origanization repo |
| [x gh org repo edit](#x-gh-org-repo-edit) | Edit origanization repo configure |


### x gh org repo ls

Interactive UI show organization repo



::: tip `--type` return specifies the type of repositories:
* forks: Return fork type repositories
* sources: Return self-built source except fork type repositories
* member: Return as member repositories
:::


- **Examples**:

List all public repositories under an organization with interactive UI

```sh
x gh org repo ls --type public x-cmd
```

- **Usage**:

```sh
x gh org repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


### x gh org repo ll

List org repo



::: tip `--type` return specifies the type of repositories:
* forks: Return fork type repositories
* sources: Return self-built source except fork type repositories
* member: Return as member repositories
:::


- **Examples**:

List all public repositories under an organization with table

```sh
x gh org repo ll --type public x-cmd
```

- **Usage**:

```sh
x gh org repo ll <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


### x gh org repo create

Create origanization repo


- **Examples**:

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x gh org repo create <org_path>/<repo_name>
```

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x gh org repo create --org <org_path> <repo_name>
```

- **Usage**:

```sh
x gh org repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x gh org repo edit

Edit origanization repo configure


- **Examples**:

Change the x-cmd repository to a private repository

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

Rename the repository "x-cmd" to "myrepo"

```sh
x gh org repo edit --name myrepo x-cmd/x-cmd
```

- **Usage**:

```sh
x gh org repo edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh org issue

List organization issue


- **Examples**:

List the issues in the x-cmd organization

```sh
x gh org issue --org x-cmd
```

View closed issues with the label "bug" in the x-cmd organization

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

- **Usage**:

```sh
x gh org issue
```

### x gh org apply

Manage org by declare configure


- **Examples**:

Use org.yml declare configure manage org

```sh
x gh org apply ./org.yml
```

Use org.yml declare configure manage org, And replace configure's user 'bot' alias name to 'x-cmd-bot'

```sh
x gh org apply ./org.yml bot=x-cmd-bot
```

Use stdin declare configure data manage org

```sh
cat ./org.yml | x gh org apply -
```

- **Usage**:

```sh
x gh org apply <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | declare file path(yml, json), stdin '-' |
| `#n` | alias replace list |
