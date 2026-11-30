---
url: /mod/gl/repo.md
---
# x gl repo

repo management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo ls](#x-gl-repo-ls) | List repo of owner |
| [x gl repo export](#x-gl-repo-export) | Export repo's CSV data |
| [x gl repo create](#x-gl-repo-create) | Create repo |
| [x gl repo edit](#x-gl-repo-edit) | Setup repo configure |
| [x gl repo cl](#x-gl-repo-cl) | clone repo from Gitlab |
| [x gl repo member](/mod/gl/repo-member.md) | repo member management |
| [x gl repo release](/mod/gl/repo-release.md) | repo release management |
| [x gl repo mr](/mod/gl/repo-mr.md) | repo merge requests management |
| [x gl repo hook](/mod/gl/repo-hook.md) | repo hook management |
| [x gl repo rename](#x-gl-repo-rename) | Rename repo |
| [x gl repo apply](#x-gl-repo-apply) | Manage repo by declare configure |
| [x gl repo branch](/mod/gl/repo-branch.md) | repo branch management |
| [x gl repo info](#x-gl-repo-info) | Show detailed information of repo |
| [x gl repo rm](#x-gl-repo-rm) | Remove repo |
| [x gl repo tag](/mod/gl/repo-tag.md) | repo tag management |
| [x gl repo label](/mod/gl/repo-label.md) | repo label management |


### x gl repo ls

List repo of owner


- **Usage**:

```sh
x gl repo ls [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | owner path (default is current user) |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--visibility` |  | repo visibility |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--owned` | User owned |
| `--page` | target page |
| `--per_page` | per page data number |
| `--json`, `-j` | output raw JSON data |


### x gl repo export

Export repo's CSV data


- **Usage**:

```sh
x gl repo export [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user path (default the authenticated user) |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--visibility` |  | repo visibility |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--owned` | User-owned |


### x gl repo create

Create repo


- **Examples**:

create a &lt;repo_name&gt; public repo for the current user

```sh
x gl repo create --visibility public <repo_name>
```

create a &lt;repo_name&gt; repo for the &lt;group_path&gt; groups

```sh
x gl repo create --group <group_path> <repo_name>
```

create a &lt;repo_name&gt; repo for the &lt;group_path&gt; groups

```sh
x gl repo create <group_path>/<repo_name>
```

- **Usage**:

```sh
x gl repo create [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--visibility` &lt;level&gt; |  | See repo visibility level |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-p`, `--path` &lt;path&gt; | repo path |
| `--group`, `-g` &lt;group_path&#124;.id=group_id&gt; | Namespace for the new repo or .id=Namespace ID |
| `--default_branch` &lt;branch&gt; | Default branch of the project |
| `--tag_list` &lt;tag1,tag2&gt; | The list of tags for a project |
| `--description` &lt;str&gt; | Description of the project |
| `--ci_config_path` &lt;path&gt; | The path to CI configuration file |
| `--initialize_with_readme` &lt;path&gt; | Whether to create a Git repository with just a README.md file |
| `--json`, `-j` | output raw JSON data |


### x gl repo edit

Setup repo configure


- **Usage**:

```sh
x gl repo edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--visibility` |  | See repo visibility level |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--tag_list` &lt;tag1,tag2&gt; | The list of tags for a repo |
| `--description` | Short repo description |
| `--default_branch` | The default branch name |
| `--name` | The name of the repo |
| `-p`, `--path` | Custom repository name for the repo |
| `-ci_config_path` | The path to CI configuration file |
| `--yes`, `-y` | Ignore remove prompt interception |
| `--json`, `-j` | output raw JSON data |


### x gl repo cl

clone repo from Gitlab


- **Usage**:

```sh
x gl repo cl|clone <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;/&lt;repoPath&gt; (default ownerPath: current user) |
| `#2` | directory |


### x gl repo rename

Rename repo


- **Usage**:

```sh
x gl repo rename [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | New repo name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--yes`, `-y` | Ignore rename prompt interception |


### x gl repo apply

Manage repo by declare configure


- **Usage**:

```sh
x gl repo apply
```

### x gl repo info

Show detailed information of repo


- **Usage**:

```sh
x gl repo info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--license` | Include project license data |
| `--statistics` | Include project statistics. Only available to Reporter or higher level role members |
| `--with_custom_attributes` | Include custom attributes in response. (administrator only) |


### x gl repo rm

Remove repo


- **Usage**:

```sh
x gl repo rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yes`, `-y` | Ignore remove prompt interception |
