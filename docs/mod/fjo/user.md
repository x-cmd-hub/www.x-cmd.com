---
url: /mod/fjo/user.md
---
# x fjo user

user management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x fjo user info](#x-fjo-user-info) | Show user information |
| [x fjo user repo](#x-fjo-user-repo) | user repo management |
| [x fjo user email](#x-fjo-user-email) | List current user emails |


### x fjo user info

Show user information


- **Examples**:

Show current user information

```sh
x fjo user info
```

Show &lt;username&gt; user information

```sh
x fjo user info <username>
```

- **Usage**:

```sh
x fjo user info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login |


### x fjo user repo

user repo management


- **Examples**:

List the current user's repositories using an interactive UI

```sh
x fjo user repo ls
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x fjo user repo ls](#x-fjo-user-repo-ls) | Interactive UI show repo of user |
| [x fjo user repo ll](#x-fjo-user-repo-ll) | List user repo |
| [x fjo user repo create](#x-fjo-user-repo-create) | Create current user repo |


### x fjo user repo ls

Interactive UI show repo of user


- **Usage**:

```sh
x fjo user repo ls
```

### x fjo user repo ll

List user repo


- **Usage**:

```sh
x fjo user repo ll
```

### x fjo user repo create

Create current user repo


- **Usage**:

```sh
x fjo user repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x fjo user email

List current user emails


- **Usage**:

```sh
x fjo user email
```