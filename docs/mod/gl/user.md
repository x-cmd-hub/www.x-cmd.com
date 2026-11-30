---
url: /mod/gl/user.md
---
# x gl user

user management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl user info](#x-gl-user-info) | Show user information |
| [x gl user email](#x-gl-user-email) | Get current user email |
| [x gl user ssh](#x-gl-user-ssh) | User SSH key management |
| [x gl user gpg](#x-gl-user-gpg) | User GPG key management |
| [x gl user repo](#x-gl-user-repo) | User's repo management |


### x gl user info

Show user information


- **Usage**:

```sh
x gl user info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_login_path&gt; or .id=&lt;user_id&gt; (empty is current user) |


### x gl user email

Get current user email


- **Usage**:

```sh
x gl user email
```

### x gl user ssh

User SSH key management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl user ssh ls](#x-gl-user-ssh-ls) | List public SSH keys for user |
| [x gl user ssh info](#x-gl-user-ssh-info) | Output a public SSH key information |
| [x gl user ssh create](#x-gl-user-ssh-create) | Create a public SSH key for user |
| [x gl user ssh rm](#x-gl-user-ssh-rm) | Remove a public SSH key for user |


### x gl user ssh ls

List public SSH keys for user


- **Usage**:

```sh
x gl user ssh ls
```

### x gl user ssh info

Output a public SSH key information


- **Usage**:

```sh
x gl user ssh info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | key id of SSH |


### x gl user ssh create

Create a public SSH key for user


- **Usage**:

```sh
x gl user ssh create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The public SSH key. stdin ("-"") |


### x gl user ssh rm

Remove a public SSH key for user


- **Usage**:

```sh
x gl user ssh rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | key id of SSH |


### x gl user gpg

User GPG key management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl user gpg ls](#x-gl-user-gpg-ls) | List GPG keys for user |
| [x gl user gpg info](#x-gl-user-gpg-info) | Output a GPG key information |
| [x gl user gpg create](#x-gl-user-gpg-create) | Create a GPG key for user |
| [x gl user gpg rm](#x-gl-user-gpg-rm) | Remove a GPG key for user |


### x gl user gpg ls

List GPG keys for user


- **Usage**:

```sh
x gl user gpg ls
```

### x gl user gpg info

Output a GPG key information


- **Usage**:

```sh
x gl user gpg info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | key id of GPG |


### x gl user gpg create

Create a GPG key for user


- **Usage**:

```sh
x gl user gpg create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The GPG key. stdin ("-"") |


### x gl user gpg rm

Remove a GPG key for user


- **Usage**:

```sh
x gl user gpg rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | key id of GPG |


### x gl user repo

User's repo management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl user repo ls](#x-gl-user-repo-ls) | List user's repo |


### x gl user repo ls

List user's repo


- **Usage**:

```sh
x gl user repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user path (default the authenticated user) |
