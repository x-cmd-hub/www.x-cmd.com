---
url: /mod/gt/repo-collaborator.md
---
# x gt repo collaborator

repo collaborator management

## Examples

List &lt;owner&gt;/&lt;repo&gt; repo collaborator

```sh
x gt repo collaborator ls --repo <owner>/<repo>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo collaborator ls](#x-gt-repo-collaborator-ls) | Interactive UI show repo of collaborator |
| [x gt repo collaborator ll](#x-gt-repo-collaborator-ll) | List   repo collaborator |
| [x gt repo collaborator add](#x-gt-repo-collaborator-add) | Add    repo collaborator |
| [x gt repo collaborator edit](#x-gt-repo-collaborator-edit) | Edit   repo collaborator role |
| [x gt repo collaborator rm](#x-gt-repo-collaborator-rm) | Remove repo collaborator |


### x gt repo collaborator ls

Interactive UI show repo of collaborator


- **Examples**:

Interactive UI show current user repository's collaborators

```sh
x gt repo collaborator ls --repo <repo>
```

Interactive UI show &lt;org_path&gt;/&lt;repo&gt; org repository's collaborators

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **Usage**:

```sh
x gt repo collaborator ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt repo collaborator ll

List   repo collaborator


- **Examples**:

List current user repository's collaborators

```sh
x gt repo collaborator ls --repo <repo>
```

List show &lt;org_path&gt;/&lt;repo&gt; org repository's collaborators

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **Usage**:

```sh
x gt repo collaborator ll [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt repo collaborator add

Add    repo collaborator


- **Examples**:

Add &lt;user&gt; collaborator to &lt;org&gt;/&lt;repo&gt;. And the permission is push

```sh
x gt repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Usage**:

```sh
x gt repo collaborator add [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--permission`, `-p` | collaborator permission |
| `--repo`, `-r` | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | output raw JSON data |


### x gt repo collaborator edit

Edit   repo collaborator role



::: danger
Limited by the Gitee interface, personal permissions cannot be edit
:::


- **Examples**:

Edit &lt;user&gt; collaborator as push permission of &lt;org&gt;/&lt;repo&gt;

```sh
x gt repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **Usage**:

```sh
x gt repo collaborator edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--permission`, `-p` &lt;pull,push,admin&gt; | collaborator permission |
| `--json`, `-j` | output raw JSON data |


### x gt repo collaborator rm

Remove repo collaborator


- **Usage**:

```sh
x gt repo collaborator rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--yes`, `-y` | Ignore remove prompt interception |
