---
url: /mod/tea/user.md
---
# x tea user

user management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tea user info](#x-tea-user-info) | Show user information |
| [x tea user repo](#x-tea-user-repo) | user repo management |
| [x tea user email](#x-tea-user-email) | List current user emails |


### x tea user info

Show user information


- **Examples**:

Show current user information

```sh
x tea user info
```

Show &lt;username&gt; user information

```sh
x tea user info <username>
```

- **Usage**:

```sh
x tea user info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login |


### x tea user repo

user repo management


- **Examples**:

List the current user's repositories using an interactive UI

```sh
x tea user repo ls
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea user repo ls](#x-tea-user-repo-ls) | Interactive UI show repo of user |
| [x tea user repo ll](#x-tea-user-repo-ll) | List user repo |
| [x tea user repo create](#x-tea-user-repo-create) | Create current user repo |


### x tea user repo ls

Interactive UI show repo of user


- **Usage**:

```sh
x tea user repo ls
```

### x tea user repo ll

List user repo


- **Usage**:

```sh
x tea user repo ll
```

### x tea user repo create

Create current user repo


- **Usage**:

```sh
x tea user repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x tea user email

List current user emails


- **Usage**:

```sh
x tea user email
```