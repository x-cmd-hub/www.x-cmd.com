---
url: /mod/gh/user.md
---
# x gh user

user management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh user info](#x-gh-user-info) | Show user information |
| [x gh user email](#x-gh-user-email) | List current user emails |
| [x gh user issue](#x-gh-user-issue) | List user issue |
| [x gh user repo](#x-gh-user-repo) | user repo management |
| [x gh user ssh](#x-gh-user-ssh) | user public SSH key management |
| [x gh user gpg](#x-gh-user-gpg) | user GPG key management |


### x gh user info

Show user information


- **Examples**:

Show current user information

```sh
x gh user info
```

Show &lt;username&gt; user information

```sh
x gh user info <username>
```

- **Usage**:

```sh
x gh user info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login |


### x gh user email

List current user emails


- **Usage**:

```sh
x gh user email
```

### x gh user issue

List user issue


- **Usage**:

```sh
x gh user issue
```

### x gh user repo

user repo management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh user repo ls](#x-gh-user-repo-ls) | Interactive UI show repo of user |
| [x gh user repo ll](#x-gh-user-repo-ll) | List user repo |
| [x gh user repo create](#x-gh-user-repo-create) | Create current user repo |


### x gh user repo ls

Interactive UI show repo of user


- **Usage**:

```sh
x gh user repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login |


### x gh user repo ll

List user repo


- **Examples**:

List current user repos

```sh
x gh user repo ls
```

List &lt;username&gt; user repos

```sh
x gh user repo ls <username>
```

- **Usage**:

```sh
x gh user repo ll <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login |


### x gh user repo create

Create current user repo


- **Usage**:

```sh
x gh user repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo name |


### x gh user ssh

user public SSH key management


- **Examples**:

List current user SSH public key

```sh
x gh user ssh ls
```

Use stdin pass public key to create public SSH key

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh user ssh ls](#x-gh-user-ssh-ls) | List public SSH keys for user |
| [x gh user ssh create](#x-gh-user-ssh-create) | Create a public SSH key for user |
| [x gh user ssh info](#x-gh-user-ssh-info) | Output a public SSH key information |
| [x gh user ssh rm](#x-gh-user-ssh-rm) | Remove a public SSH ssh for user |


### x gh user ssh ls

List public SSH keys for user


- **Usage**:

```sh
x gh user ssh ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Specify username. default is current user |


### x gh user ssh create

Create a public SSH key for user


- **Examples**:

Create a public SSH key and the key title is &lt;title&gt;

```sh
x gh user ssh create --title <title> "ssh-rsa ..."
```

Use stdin pass public key to create public SSH key

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **Usage**:

```sh
x gh user ssh create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The public SSH key, stdin '-' |


### x gh user ssh info

Output a public SSH key information


- **Usage**:

```sh
x gh user ssh info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The public SSH key ID (obtain by `x gh user ssh ls`) |


### x gh user ssh rm

Remove a public SSH ssh for user


- **Usage**:

```sh
x gh user ssh rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The public SSH key ID (obtain by `x gh user ssh ls`) |


### x gh user gpg

user GPG key management


- **Examples**:

List GPG keys for current user

```sh
x gh user gpg ls
```

use stdin pipeline to add a GPG key for cureent user

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh user gpg ls](#x-gh-user-gpg-ls) | List GPG keys for user |
| [x gh user gpg create](#x-gh-user-gpg-create) | Create a GPG key for user |
| [x gh user gpg info](#x-gh-user-gpg-info) | Output a GPG key information |
| [x gh user gpg rm](#x-gh-user-gpg-rm) | Remove a GPG key for user |


### x gh user gpg ls

List GPG keys for user


- **Usage**:

```sh
x gh user gpg ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Specify username. default is current user |


### x gh user gpg create

Create a GPG key for user



::: tip * About Generating a new GPG key:
https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key
* ASCII-armored format e.g like: `-----BEGIN PGP PUBLIC KEY BLOCK-----...`
:::


- **Examples**:

Add a GPG key for cureent user

```sh
x gh user gpg create --name <key_name> '-----BEGIN PGP PUBLIC KEY BLOCK----- ...'
```

use stdin pipeline to add a GPG key for cureent user

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **Usage**:

```sh
x gh user gpg create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | A GPG key in ASCII-armored format. stdin(-) |


### x gh user gpg info

Output a GPG key information


- **Usage**:

```sh
x gh user gpg info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The GPG key ID (obtain by `x gh user gpg ls`) |


### x gh user gpg rm

Remove a GPG key for user


- **Usage**:

```sh
x gh user gpg rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The GPG key ID (obtain by `x gh user gpg ls`) |
