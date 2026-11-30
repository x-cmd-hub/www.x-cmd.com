---
url: /mod/cb/user.md
---
# x cb user

user management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cb user info](#x-cb-user-info) | Show user information |
| [x cb user repo](#x-cb-user-repo) | user repo management |
| [x cb user email](#x-cb-user-email) | List current user emails |


### x cb user info

Show user information


- **Examples**:

Show current user information

```sh
x cb user info
```

Show &lt;username&gt; user information

```sh
x cb user info <username>
```

- **Usage**:

```sh
x cb user info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login |


### x cb user repo

user repo management


- **Examples**:

List the current user's repositories using an interactive UI

```sh
x cb user repo ls
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb user repo ls](#x-cb-user-repo-ls) | Interactive UI show repo of user |
| [x cb user repo ll](#x-cb-user-repo-ll) | List user repo |
| [x cb user repo create](#x-cb-user-repo-create) | Create current user repo |


### x cb user repo ls

Interactive UI show repo of user


- **Usage**:

```sh
x cb user repo ls
```

### x cb user repo ll

List user repo


- **Usage**:

```sh
x cb user repo ll
```

### x cb user repo create

Create current user repo


- **Usage**:

```sh
x cb user repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x cb user email

List current user emails


- **Usage**:

```sh
x cb user email
```