---
url: /mod/gh/team.md
---
# x gh team

team management

## Examples

List current user teams

```sh
x gh team ls
```

List &lt;org_path&gt; organization team

```sh
x gh team ls --org <org_path>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh team ls](#x-gh-team-ls) | List current user or org team |
| [x gh team info](#x-gh-team-info) | Get team info by name |
| [x gh team create](#x-gh-team-create) | To create a team |
| [x gh team edit](#x-gh-team-edit) | To edit a team |
| [x gh team rm](#x-gh-team-rm) | To delete a team |
| [x gh team child](#x-gh-team-child) | Lists the child teams of the team specified |
| [x gh team repo](#x-gh-team-repo) | org team repo management |


### x gh team ls

List current user or org team


- **Examples**:

List current user teams

```sh
x gh team ls
```

List &lt;org_path&gt; organization team

```sh
x gh team ls --org <org_path>
```

- **Usage**:

```sh
x gh team ls
```

### x gh team info

Get team info by name


- **Usage**:

```sh
x gh team info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | team slug |


### x gh team create

To create a team


- **Usage**:

```sh
x gh team create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | team name |


### x gh team edit

To edit a team


- **Usage**:

```sh
x gh team edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | target edit team slug |


### x gh team rm

To delete a team


- **Usage**:

```sh
x gh team rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | team slug |


### x gh team child

Lists the child teams of the team specified


- **Usage**:

```sh
x gh team child <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | team slug |


### x gh team repo

org team repo management


- **Examples**:

Lists a team's repositories visible to the authenticated user

```sh
x gh team repo ls --org <org_path> --team <team_slug>
```

Add &lt;repo_1&gt; &lt;repo_2&gt; exist repository to team

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh team repo ls](#x-gh-team-repo-ls) | Lists a team's repositories visible to the authenticated user |
| [x gh team repo check](#x-gh-team-repo-check) | Check team whether permission for repo |
| [x gh team repo add](#x-gh-team-repo-add) | Add exist repository to team |
| [x gh team repo edit](#x-gh-team-repo-edit) | Update the team's permissions to the repository |
| [x gh team repo rm](#x-gh-team-repo-rm) | remove repo from org team |


### x gh team repo ls

Lists a team's repositories visible to the authenticated user


- **Usage**:

```sh
x gh team repo ls
```

### x gh team repo check

Check team whether permission for repo


- **Usage**:

```sh
x gh team repo check <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x gh team repo add

Add exist repository to team


- **Examples**:

Add &lt;repo_1&gt; &lt;repo_2&gt; exist repository to team

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **Usage**:

```sh
x gh team repo add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x gh team repo edit

Update the team's permissions to the repository


- **Usage**:

```sh
x gh team repo edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x gh team repo rm

remove repo from org team


- **Usage**:

```sh
x gh team repo rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |
