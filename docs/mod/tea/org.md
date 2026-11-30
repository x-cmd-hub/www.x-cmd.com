---
url: /mod/tea/org.md
---
# x tea org

organization management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tea org ls](#x-tea-org-ls) | List all organization |
| [x tea org info](#x-tea-org-info) | Show organization detail information |
| [x tea org member](#x-tea-org-member) | organization membership management |
| [x tea org repo](#x-tea-org-repo) | List all repos |


### x tea org ls

List all organization


- **Usage**:

```sh
x tea org ls
```

### x tea org info

Show organization detail information


- **Examples**:

List the details of the x-cmd organization

```sh
x tea org info x-cmd
```

- **Usage**:

```sh
x tea org info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


### x tea org member

organization membership management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea org member ls](#x-tea-org-member-ls) | Interactive UI show org membership |
| [x tea org member ll](#x-tea-org-member-ll) | List org member |
| [x tea org member rm](#x-tea-org-member-rm) | Remove org membership |


### x tea org member ls

Interactive UI show org membership


- **Examples**:

List all organization members with an interactive UI

```sh
x tea org membership ls --org mnnnx
```

- **Usage**:

```sh
x tea org member|membership ls
```

### x tea org member ll

List org member


- **Examples**:

List all organization members with terminal table

```sh
x tea org membership ll --org mnnnx
```

- **Usage**:

```sh
x tea org member|membership ll
```

### x tea org member rm

Remove org membership


- **Usage**:

```sh
x tea org member|membership rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |


### x tea org repo

List all repos


- **Examples**:

List all private repositories under an organization with interactive UI

```sh
x tea org repo ls x-cmd
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea org repo ls](#x-tea-org-repo-ls) | Interactive UI show organization repo |
| [x tea org repo ll](#x-tea-org-repo-ll) | List organization repo |
| [x tea org repo create](#x-tea-org-repo-create) | Create organization repo |


### x tea org repo ls

Interactive UI show organization repo


- **Usage**:

```sh
x tea org repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


### x tea org repo ll

List organization repo


- **Usage**:

```sh
x tea org repo ll <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | organization path |


### x tea org repo create

Create organization repo


- **Examples**:

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x tea org repo create <org_path>/<repo_name>
```

Create &lt;repo_name&gt; repo on &lt;org_path&gt; organization

```sh
x tea org repo create --org <org_path> <repo_name>
```

- **Usage**:

```sh
x tea org repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |
