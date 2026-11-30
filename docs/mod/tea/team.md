---
url: /mod/tea/team.md
---
# x tea team

team management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tea team ls](#x-tea-team-ls) | List current user or org team |
| [x tea team info](#x-tea-team-info) | Get team info by name |
| [x tea team create](#x-tea-team-create) | To create a team |
| [x tea team edit](#x-tea-team-edit) | To edit a team |
| [x tea team rm](#x-tea-team-rm) | To delete a team |
| [x tea team repo](#x-tea-team-repo) | org team repo management |
| [x tea team member](#x-tea-team-member) | team member management |


### x tea team ls

List current user or org team


- **Examples**:

List current user teams

```sh
x tea team ls
```

List &lt;org_path&gt; organization team

```sh
x tea team ls --org <org_path>
```

- **Usage**:

```sh
x tea team ls
```

### x tea team info

Get team info by name


- **Usage**:

```sh
x tea team info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | team ID |


### x tea team create

To create a team


- **Examples**:

Create a team that has access to the code

```sh
x tea team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Usage**:

```sh
x tea team create [OPTIONS] [FLAGS] <#1>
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


### x tea team edit

To edit a team


- **Usage**:

```sh
x tea team edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea team rm

To delete a team


- **Usage**:

```sh
x tea team rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | team slug |


### x tea team repo

org team repo management


- **Examples**:

Lists a team's repositories

```sh
x tea team repo ls --id <team_id>
```

Add &lt;repo&gt; exist repository to team

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea team repo ls](#x-tea-team-repo-ls) | Lists a team's repositories |
| [x tea team repo add](#x-tea-team-repo-add) | Add exist repository to team |
| [x tea team repo rm](#x-tea-team-repo-rm) | remove repo from org team |


### x tea team repo ls

Lists a team's repositories


- **Usage**:

```sh
x tea team repo ls
```

### x tea team repo add

Add exist repository to team


- **Examples**:

Add &lt;repo&gt; exist repository to team

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **Usage**:

```sh
x tea team repo add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x tea team repo rm

remove repo from org team


- **Usage**:

```sh
x tea team repo rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x tea team member

team member management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea team member ls](#x-tea-team-member-ls) | Interactive UI show org member |
| [x tea team member add](#x-tea-team-member-add) | Add team member |
| [x tea team member info](#x-tea-team-member-info) | Show team member info |
| [x tea team member rm](#x-tea-team-member-rm) | Remove team member |


### x tea team member ls

Interactive UI show org member


- **Examples**:

List all tam members with an interactive UI

```sh
x tea team member ls --team x-cmd/yy
```

- **Usage**:

```sh
x tea team member ls
```

### x tea team member add

Add team member


- **Usage**:

```sh
x tea team member add <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | username name |
| `#n` |  |


### x tea team member info

Show team member info


- **Usage**:

```sh
x tea team member info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | username name |


### x tea team member rm

Remove team member


- **Usage**:

```sh
x tea team member rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | username name |
| `#n` |  |
