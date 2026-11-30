---
url: /mod/gh/repo-file.md
---
# x gh repo file

repo collaborator management

## Examples

List repository root directory contents

```sh
x gh repo file ls --repo <owner/repo>
```

List repository specified directory &lt;dir&gt; contents

```sh
x gh repo file ls --repo <owner/repo> <dir>
```

Upload local &lt;base_file_path&gt; file &lt;owner/repo&gt; github repository default branch &lt;target_file_path&gt;

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo file ls](#x-gh-repo-file-ls) | List repository directory contents |
| [x gh repo file tree](#x-gh-repo-file-tree) | List repository directory contents tree |
| [x gh repo file upload](#x-gh-repo-file-upload) | Upload file to repository |
| [x gh repo file download](#x-gh-repo-file-download) | Download file from repo |


### x gh repo file ls

List repository directory contents



::: tip
If you want to list all files, you can use `x gh repo file tree` command
:::


- **Usage**:

```sh
x gh repo file ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | repo dirname path. Default is root path |


### x gh repo file tree

List repository directory contents tree



::: tip
The limit for the tree array is 100,000 entries with a maximum size of 7 MB when using the recursive parameter.
:::


- **Usage**:

```sh
x gh repo file tree <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | the target tree sha. Default is repo root path |


### x gh repo file upload

Upload file to repository


- **Examples**:

Upload local &lt;base_file_path&gt; file &lt;owner/repo&gt; github repository default branch &lt;target_file_path&gt;

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

- **Usage**:

```sh
x gh repo file upload <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Target upload repo path |


### x gh repo file download

Download file from repo


- **Usage**:

```sh
x gh repo file download <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Target repo file path |
| `#2` | Download to the specified local file path. (Optional current directory) |
