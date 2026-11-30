---
url: /mod/cb/org.md
---
# x cb org

organization management

## Examples

List all organizations for the user

```sh
x cb org ls
```

List all organization members with an interactive UI

```sh
x cb org membership ls --org x-cmd
```

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x cb org repo create <org_path>/<repo_name>
```

List all repositories under an organization with interactive UI

```sh
x cb org repo ls x-cmd
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cb org ls](#x-cb-org-ls) | List all organizations |
| [x cb org info](#x-cb-org-info) | Show org information |
| [x cb org member](#x-cb-org-member) | organization membership management |
| [x cb org repo](#x-cb-org-repo) | org repo management |


### x cb org ls

List all organizations


- **Examples**:

List all organizations for the user

```sh
x cb org ls
```

List all organizations for the &lt;user&gt;

```sh
x cb org ls --user <user>
```

- **Usage**:

```sh
x cb org ls
```

### x cb org info

Show org information


- **Examples**:

List the details of the x-cmd organization

```sh
x cb org info x-cmd
```

- **Usage**:

```sh
x cb org info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


### x cb org member

organization membership management


- **Examples**:

List all organization members with an interactive UI

```sh
x cb org membership ls --org x-cmd
```

Remove the member for &lt;user&gt; in the &lt;org&gt; organization

```sh
x cb org membership rm --org <org> <user>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb org member ls](#x-cb-org-member-ls) | Interactive UI show org membership |
| [x cb org member ll](#x-cb-org-member-ll) | List org member |
| [x cb org member rm](#x-cb-org-member-rm) | Remove org membership |


### x cb org member ls

Interactive UI show org membership


- **Examples**:

List all members of the x-cmd organization using an interactive UI

```sh
x cb org membership ls --org x-cmd
```

- **Usage**:

```sh
x cb org member|membership ls
```

### x cb org member ll

List org member


- **Examples**:

List all members of the x-cmd organization using an terminal table

```sh
x fjo org membership ll --org x-cmd
```

- **Usage**:

```sh
x cb org member|membership ll
```

### x cb org member rm

Remove org membership


- **Examples**:

Remove the member for &lt;user&gt; in the &lt;org&gt; organization

```sh
x cb org membership rm --org <org> <user>
```

- **Usage**:

```sh
x cb org member|membership rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |


### x cb org repo

org repo management


- **Examples**:

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x cb org repo create <org_path>/<repo_name>
```

Change the x-cmd repository to a private repository

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb org repo ls](#x-cb-org-repo-ls) | Interactive UI show organization repo |
| [x cb org repo ll](#x-cb-org-repo-ll) | List organization repo |
| [x cb org repo create](#x-cb-org-repo-create) | Create organization repo |
| [x cb org repo edit](#x-cb-org-repo-edit) | Edit origanization repo configure |


### x cb org repo ls

Interactive UI show organization repo


- **Examples**:

List all repositories under an organization with interactive UI

```sh
x cb org repo ls x-cmd
```

- **Usage**:

```sh
x cb org repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


### x cb org repo ll

List organization repo


- **Examples**:

List all repositories under an organization with table

```sh
x cb org repo ll x-cmd
```

- **Usage**:

```sh
x cb org repo ll <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


### x cb org repo create

Create organization repo


- **Examples**:

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x cb org repo create <org_path>/<repo_name>
```

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x cb org repo create --org <org_path> <repo_name>
```

- **Usage**:

```sh
x cb org repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x cb org repo edit

Edit origanization repo configure


- **Examples**:

Change the x-cmd repository to a private repository

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

Rename the repository "x-cmd" to "myrepo"

```sh
x cb org repo edit --name myrepo x-cmd/x-cmd
```

- **Usage**:

```sh
x cb org repo edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |
