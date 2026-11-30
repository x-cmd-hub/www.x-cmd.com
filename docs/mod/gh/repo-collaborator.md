---
url: /mod/gh/repo-collaborator.md
---
# x gh repo collaborator

repo collaborator management

## Examples

List &lt;owner&gt;/&lt;repo&gt; repo collaborator

```sh
x gh repo collaborator ls --repo <owner>/<repo>
```

Add &lt;user&gt; collaborator to &lt;org&gt;/&lt;repo&gt;. And the permission is push

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo collaborator ls](#x-gh-repo-collaborator-ls) | Interactive UI show repo collaborator |
| [x gh repo collaborator ll](#x-gh-repo-collaborator-ll) | List repo collaborator |
| [x gh repo collaborator add](#x-gh-repo-collaborator-add) | Add repo collaborator |
| [x gh repo collaborator edit](#x-gh-repo-collaborator-edit) | Edit   repo collaborator role |
| [x gh repo collaborator rm](#x-gh-repo-collaborator-rm) | Remove repo collaborator |
| [x gh repo collaborator invitation](#x-gh-repo-collaborator-invitation) | repo invitations management |


### x gh repo collaborator ls

Interactive UI show repo collaborator


- **Usage**:

```sh
x gh repo collaborator|c ls
```

### x gh repo collaborator ll

List repo collaborator


- **Examples**:

List current user repository's collaborators

```sh
x gh repo collaborator ll --repo <repo>
```

List show &lt;org_path&gt;/&lt;repo&gt; org repository's collaborators

```sh
x gh repo collaborator ll --repo <org_path>/<repo>
```

- **Usage**:

```sh
x gh repo collaborator|c ll
```

### x gh repo collaborator add

Add repo collaborator


- **Examples**:

Add &lt;user&gt; collaborator to &lt;org&gt;/&lt;repo&gt;. And the permission is push

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Usage**:

```sh
x gh repo collaborator|c add <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |
| `#n` | user login path |


### x gh repo collaborator edit

Edit   repo collaborator role


- **Examples**:

Edit &lt;user&gt; collaborator as push permission of &lt;org&gt;/&lt;repo&gt;

```sh
x gh repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **Usage**:

```sh
x gh repo collaborator|c edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |


### x gh repo collaborator rm

Remove repo collaborator


- **Usage**:

```sh
x gh repo collaborator|c rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |
| `#n` | user login path |


### x gh repo collaborator invitation

repo invitations management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh repo collaborator invitation ls](#x-gh-repo-collaborator-invitation-ls) | List invitation for repo or current user |
| [x gh repo collaborator invitation edit](#x-gh-repo-collaborator-invitation-edit) | Edit repository invitation permission |
| [x gh repo collaborator invitation accept](#x-gh-repo-collaborator-invitation-accept) | Accept invitation for user |
| [x gh repo collaborator invitation rm](#x-gh-repo-collaborator-invitation-rm) | Decline invitation for user |
| [x gh repo collaborator invitation cancel](#x-gh-repo-collaborator-invitation-cancel) | Cancel the invitation by the repository |


### x gh repo collaborator invitation ls

List invitation for repo or current user


- **Usage**:

```sh
x gh repo collaborator|c invitation ls
```

### x gh repo collaborator invitation edit

Edit repository invitation permission


- **Usage**:

```sh
x gh repo collaborator|c invitation edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Invitation ID (obtain by `x gh repo collaborator invitation ls`) |


### x gh repo collaborator invitation accept

Accept invitation for user


- **Usage**:

```sh
x gh repo collaborator|c invitation accept <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Invitation ID (obtain by `x gh repo collaborator invitation ls`) |
| `#n` | Invitation ID |


### x gh repo collaborator invitation rm

Decline invitation for user


- **Usage**:

```sh
x gh repo collaborator|c invitation rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Invitation ID (obtain by `x gh repo collaborator invitation ls`) |
| `#n` | Invitation ID |


### x gh repo collaborator invitation cancel

Cancel the invitation by the repository


- **Usage**:

```sh
x gh repo collaborator|c invitation cancel <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Invitation ID (obtain by `x gh repo collaborator invitation ls`) |
| `#n` | Invitation ID |
