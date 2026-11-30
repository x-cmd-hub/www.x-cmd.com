---
url: /mod/gh/repo-tag.md
---
# x gh repo tag

repo tag management

## Examples

Create a v0.0.1 tag for the &lt;commit_sha&gt; of the &lt;owner/repo&gt; remote repository

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo tag ls](#x-gh-repo-tag-ls) | List repo tag list |
| [x gh repo tag info](#x-gh-repo-tag-info) | Show the tag detail info |
| [x gh repo tag ref](#x-gh-repo-tag-ref) | Show the tag ref info |
| [x gh repo tag create](#x-gh-repo-tag-create) | Create repo tag |
| [x gh repo tag rm](#x-gh-repo-tag-rm) | Remove repo tag |


### x gh repo tag ls

List repo tag list


- **Usage**:

```sh
x gh repo tag ls
```

### x gh repo tag info

Show the tag detail info


- **Usage**:

```sh
x gh repo tag info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | tag name e.g (v0.0.1) or .sha=&lt;tag_sha&gt; |


### x gh repo tag ref

Show the tag ref info


- **Usage**:

```sh
x gh repo tag ref <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | tag name e.g (v0.0.1) |


### x gh repo tag create

Create repo tag



::: tip
`--object` is usually created with the latest commit of the specified branch, and the branch &lt;commit_sha&gt; you can obtain through `x gh repo branch ...`
:::


- **Examples**:

Create a v0.0.1 tag base the &lt;commit_sha&gt; of the &lt;owner/repo&gt; remote repository

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

- **Usage**:

```sh
x gh repo tag create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | tag name e.g (v0.0.1) |


### x gh repo tag rm

Remove repo tag


- **Usage**:

```sh
x gh repo tag rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | tag name e.g (v0.0.1) |
