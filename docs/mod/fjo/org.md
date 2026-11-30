---
url: /mod/fjo/org.md
---
# x fjo org

organization management

## Examples

List all organizations for the user

```sh
x fjo org ls
```

List all organization members with an interactive UI

```sh
x fjo org membership ls --org x-cmd
```

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x fjo org repo create <org_path>/<repo_name>
```

List all repositories under an organization with interactive UI

```sh
x fjo org repo ls x-cmd
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x fjo org ls](#x-fjo-org-ls) | List all organizations |
| [x fjo org info](#x-fjo-org-info) | Show org information |
| [x fjo org member](#x-fjo-org-member) | organization membership management |
| [x fjo org repo](#x-fjo-org-repo) | org repo management |


### x fjo org ls

List all organizations


- **Examples**:

List all organizations for the user

```sh
x fjo org ls
```

List all organizations for the &lt;user&gt;

```sh
x fjo org ls --user <user>
```

- **Usage**:

```sh
x fjo org ls
```

### x fjo org info

Show org information


- **Examples**:

List the details of the x-cmd organization

```sh
x fjo org info x-cmd
```

- **Usage**:

```sh
x fjo org info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


### x fjo org member

organization membership management


- **Examples**:

List all organization members with an interactive UI

```sh
x fjo org membership ls --org x-cmd
```

Remove the member for &lt;user&gt; in the &lt;org&gt; organization

```sh
x fjo org membership rm --org <org> <user>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x fjo org member ls](#x-fjo-org-member-ls) | Interactive UI show org membership |
| [x fjo org member ll](#x-fjo-org-member-ll) | List org member |
| [x fjo org member rm](#x-fjo-org-member-rm) | Remove org membership |


### x fjo org member ls

Interactive UI show org membership


- **Examples**:

List all members of the x-cmd organization using an interactive UI

```sh
x fjo org membership ls --org x-cmd
```

- **Usage**:

```sh
x fjo org member|membership ls
```

### x fjo org member ll

List org member


- **Examples**:

List all members of the x-cmd organization using an terminal table

```sh
x fjo org membership ll --org x-cmd
```

- **Usage**:

```sh
x fjo org member|membership ll
```

### x fjo org member rm

Remove org membership


- **Examples**:

Remove the member for &lt;user&gt; in the &lt;org&gt; organization

```sh
x fjo org membership rm --org <org> <user>
```

- **Usage**:

```sh
x fjo org member|membership rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |


### x fjo org repo

org repo management


- **Examples**:

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x fjo org repo create <org_path>/<repo_name>
```

Change the x-cmd repository to a private repository

```sh
x fjo org repo edit --access private x-cmd/x-cmd
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x fjo org repo ls](#x-fjo-org-repo-ls) | Interactive UI show organization repo |
| [x fjo org repo ll](#x-fjo-org-repo-ll) | List organization repo |
| [x fjo org repo create](#x-fjo-org-repo-create) | Create organization repo |
| [x fjo org repo edit](#x-fjo-org-repo-edit) | Edit origanization repo configure |


### x fjo org repo ls

Interactive UI show organization repo


- **Examples**:

List all repositories under an organization with interactive UI

```sh
x fjo org repo ls x-cmd
```

- **Usage**:

```sh
x fjo org repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


### x fjo org repo ll

List organization repo


- **Examples**:

List all repositories under an organization with table

```sh
x fjo org repo ll x-cmd
```

- **Usage**:

```sh
x fjo org repo ll <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


### x fjo org repo create

Create organization repo


- **Examples**:

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x fjo org repo create <org_path>/<repo_name>
```

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x fjo org repo create --org <org_path> <repo_name>
```

- **Usage**:

```sh
x fjo org repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x fjo org repo edit

Edit origanization repo configure


- **Examples**:

Change the x-cmd repository to a private repository

```sh
x fjo org repo edit --access private x-cmd/x-cmd
```

Rename the repository "x-cmd" to "myrepo"

```sh
x fjo org repo edit --name myrepo x-cmd/x-cmd
```

- **Usage**:

```sh
x fjo org repo edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |
