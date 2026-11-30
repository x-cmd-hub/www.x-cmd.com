---
url: /mod/fjo/team.md
---
# x fjo team

team management

## Examples

Create a team that has access to the code

```sh
x fjo team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

Lists a team's repositories

```sh
x fjo team repo ls --id <team_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x fjo team ls](#x-fjo-team-ls) | List current user or org team |
| [x fjo team info](#x-fjo-team-info) | Get team info by name |
| [x fjo team create](#x-fjo-team-create) | To create a team |
| [x fjo team edit](#x-fjo-team-edit) | To edit a team |
| [x fjo team rm](#x-fjo-team-rm) | To delete a team |
| [x fjo team repo](#x-fjo-team-repo) | org team repo management |
| [x fjo team member](#x-fjo-team-member) | team member management |


### x fjo team ls

List current user or org team


- **Examples**:

List current user teams

```sh
x fjo team ls
```

List &lt;org_path&gt; organization team

```sh
x fjo team ls --org <org_path>
```

- **Usage**:

```sh
x fjo team ls
```

### x fjo team info

Get team info by name


- **Usage**:

```sh
x fjo team info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | team ID |


### x fjo team create

To create a team


- **Examples**:

Create a team that has access to the code

```sh
x fjo team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Usage**:

```sh
x fjo team create [OPTIONS] [FLAGS] <#1>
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


### x fjo team edit

To edit a team


- **Usage**:

```sh
x fjo team edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo team rm

To delete a team


- **Usage**:

```sh
x fjo team rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | team slug |


### x fjo team repo

org team repo management


- **Examples**:

Lists a team's repositories

```sh
x fjo team repo ls --id <team_id>
```

Add &lt;repo&gt; exist repository to team

```sh
x fjo team repo add --org <org_path> --id <team_id> <repo>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x fjo team repo ls](#x-fjo-team-repo-ls) | Lists a team's repositories |
| [x fjo team repo add](#x-fjo-team-repo-add) | Add exist repository to team |
| [x fjo team repo rm](#x-fjo-team-repo-rm) | remove repo from org team |


### x fjo team repo ls

Lists a team's repositories


- **Usage**:

```sh
x fjo team repo ls
```

### x fjo team repo add

Add exist repository to team


- **Examples**:

Add &lt;repo&gt; exist repository to team

```sh
x fjo team repo add --org <org_path> --id <team_id> <repo>
```

- **Usage**:

```sh
x fjo team repo add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x fjo team repo rm

remove repo from org team


- **Usage**:

```sh
x fjo team repo rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x fjo team member

team member management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x fjo team member ls](#x-fjo-team-member-ls) | Interactive UI show org member |
| [x fjo team member add](#x-fjo-team-member-add) | Add team member |
| [x fjo team member info](#x-fjo-team-member-info) | Show team member info |
| [x fjo team member rm](#x-fjo-team-member-rm) | Remove team member |


### x fjo team member ls

Interactive UI show org member


- **Examples**:

List all tam members with an interactive UI

```sh
x fjo team member ls --team x-cmd/yy
```

- **Usage**:

```sh
x fjo team member ls
```

### x fjo team member add

Add team member


- **Usage**:

```sh
x fjo team member add <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | username name |
| `#n` |  |


### x fjo team member info

Show team member info


- **Usage**:

```sh
x fjo team member info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | username name |


### x fjo team member rm

Remove team member


- **Usage**:

```sh
x fjo team member rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | username name |
| `#n` |  |
