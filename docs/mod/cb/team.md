---
url: /mod/cb/team.md
---
# x cb team

team management

## Examples

Create a team that has access to the code

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

Lists a team's repositories

```sh
x cb team repo ls --id <team_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cb team ls](#x-cb-team-ls) | List current user or org team |
| [x cb team info](#x-cb-team-info) | Get team info by name |
| [x cb team create](#x-cb-team-create) | To create a team |
| [x cb team edit](#x-cb-team-edit) | To edit a team |
| [x cb team rm](#x-cb-team-rm) | To delete a team |
| [x cb team repo](#x-cb-team-repo) | org team repo management |
| [x cb team member](#x-cb-team-member) | team member management |


### x cb team ls

List current user or org team


- **Examples**:

List current user teams

```sh
x cb team ls
```

List &lt;org_path&gt; organization team

```sh
x cb team ls --org <org_path>
```

- **Usage**:

```sh
x cb team ls
```

### x cb team info

Get team info by name


- **Usage**:

```sh
x cb team info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | team ID |


### x cb team create

To create a team


- **Examples**:

Create a team that has access to the code

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Usage**:

```sh
x cb team create [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | team name |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | Allow access to repository sections |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--org` &lt;path&gt; | organization path |
| `--description` &lt;desc&gt; | team description |
| `--units_map` &lt;json&gt; | Permissions corresponding to the repository section (--units parameter) |
| `--permission` &lt;permission&gt; | Team Access Permissions |
| `--can_create_org_repo` | Members can create new repositories in organization |
| `--includes_all_repositories` | Team has access to all repositories |
| `--json`, `-j` | output raw JSON data |


### x cb team edit

To edit a team


- **Usage**:

```sh
x cb team edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | team ID |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | Allow access to repository sections |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--name` &lt;name&gt; | team name |
| `--description` &lt;desc&gt; | team description |
| `--units_map` &lt;json&gt; | Permissions corresponding to the repository section (--units parameter) |
| `--permission` &lt;permission&gt; | Team Access Permissions |
| `--can_create_org_repo` | Members can create new repositories in organization |
| `--includes_all_repositories` | Team has access to all repositories |
| `--json`, `-j` | output raw JSON data |


### x cb team rm

To delete a team


- **Usage**:

```sh
x cb team rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | team slug |


### x cb team repo

org team repo management


- **Examples**:

Lists a team's repositories

```sh
x cb team repo ls --id <team_id>
```

Add &lt;repo&gt; exist repository to team

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb team repo ls](#x-cb-team-repo-ls) | Lists a team's repositories |
| [x cb team repo add](#x-cb-team-repo-add) | Add exist repository to team |
| [x cb team repo rm](#x-cb-team-repo-rm) | remove repo from org team |


### x cb team repo ls

Lists a team's repositories


- **Usage**:

```sh
x cb team repo ls
```

### x cb team repo add

Add exist repository to team


- **Examples**:

Add &lt;repo&gt; exist repository to team

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **Usage**:

```sh
x cb team repo add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x cb team repo rm

remove repo from org team


- **Usage**:

```sh
x cb team repo rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x cb team member

team member management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb team member ls](#x-cb-team-member-ls) | Interactive UI show org member |
| [x cb team member add](#x-cb-team-member-add) | Add team member |
| [x cb team member info](#x-cb-team-member-info) | Show team member info |
| [x cb team member rm](#x-cb-team-member-rm) | Remove team member |


### x cb team member ls

Interactive UI show org member


- **Examples**:

List all tam members with an interactive UI

```sh
x cb team member ls --team x-cmd/yy
```

- **Usage**:

```sh
x cb team member ls
```

### x cb team member add

Add team member


- **Usage**:

```sh
x cb team member add <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | username name |
| `#n` |  |


### x cb team member info

Show team member info


- **Usage**:

```sh
x cb team member info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | username name |


### x cb team member rm

Remove team member


- **Usage**:

```sh
x cb team member rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | username name |
| `#n` |  |
