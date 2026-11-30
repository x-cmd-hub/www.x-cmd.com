---
url: /mod/gh/repo.md
---
# x gh repo

repository management

## Examples

Output as list current user repos

```sh
x gh repo ls
```

Interactive UI show current user repositories

```sh
x gh repo app
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo ls](#x-gh-repo-ls) | Interactive UI show repo by owner |
| [x gh repo ll](#x-gh-repo-ll) | List repo by owner |
| [x gh repo info](#x-gh-repo-info) | Show repo detailed information |
| [x gh repo create](#x-gh-repo-create) | Create repo |
| [x gh repo edit](#x-gh-repo-edit) | Edit repo configure |
| [x gh repo rename](#x-gh-repo-rename) | Rename repo |
| [x gh repo rm](#x-gh-repo-rm) | Remove repo |
| [x gh repo browse](#x-gh-repo-browse) | Open repo in the web browser |
| [x gh repo cl](#x-gh-repo-cl) | Clone repo from GitHub |
| [x gh repo fork](#x-gh-repo-fork) | Fork repo from GitHub |
| [x gh repo download](#x-gh-repo-download) | Download repo archive from GitHub |
| [x gh repo apply](#x-gh-repo-apply) | Manage repo by declare configure |
| [x gh repo team](#x-gh-repo-team) | List repository teams |
| [x gh repo collaborator](/mod/gh/repo-collaborator.md) | repo collaborator management |
| [x gh repo file](/mod/gh/repo-file.md) | repo collaborator management |
| [x gh repo pr](/mod/gh/repo-pr.md) | repo pull request management |
| [x gh repo hook](/mod/gh/repo-hook.md) | repo webhooks management |
| [x gh repo branch](/mod/gh/repo-branch.md) | repo branch management |
| [x gh repo tag](/mod/gh/repo-tag.md) | repo tag management |
| [x gh repo release](/mod/gh/repo-release.md) | repo release management |
| [x gh repo label](/mod/gh/repo-label.md) | repo issue labels management |
| [x gh repo topic](/mod/gh/repo-topic.md) | repo topics management |


### x gh repo ls

Interactive UI show repo by owner



`x gh repo ls` is multi-command merge sugar to conveniently use
* `x gh user repo ls`
* `x gh org repo ls`



If you need more control options, Please use them


- **Examples**:

Interactive UI show current user repositories

```sh
x gh repo ls
```

Interactive UI show &lt;org_path&gt; repositories

```sh
x gh repo ls <org_path>
```

List all current public repositories with Interactive UI

```sh
x gh repo ls --type public
```

List all currently public repositories ordered by creation date with Interactive UI

```sh
x gh repo ls --type public --sort created
```

- **Usage**:

```sh
x gh repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | owner path |


### x gh repo ll

List repo by owner



`x gh repo ll` is multi-command merge sugar to conveniently use
* `x gh user repo ll`
* `x gh org repo ll`

If you need more control options or using in script, Please use them


- **Examples**:

Output as list current user repos

```sh
x gh repo ll
```

Output as list &lt;org_path&gt; repos

```sh
x gh repo ll <org_path>
```

List all current public repositories with terminal table

```sh
x gh repo ll --type public
```

List all currently public repositories ordered by creation date with terminal table

```sh
x gh repo ll --type public --sort created
```

- **Usage**:

```sh
x gh repo ll <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | owner path |


### x gh repo info

Show repo detailed information


- **Examples**:

View the information about the x-cmd repo

```sh
x gh repo info x-cmd/x-cmd
```

- **Usage**:

```sh
x gh repo info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo create

Create repo



`x gh repo create` is multi-command merge sugar to conveniently use
* `x gh user repo create`
* `x gh org repo create`

If you need more control options or using in script, Please use them


- **Examples**:

Create a public repository called x-cmd

```sh
x gh repo create --access public x-cmd
```

Create a GitHub repository named "x-cmd" with BSD-2-Clause license and description "it is my repo"

```sh
x gh repo create --license_template BSD-2-Clause --description "it is my repo" x-cmd
```

- **Usage**:

```sh
x gh repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo edit

Edit repo configure


- **Examples**:

Change the x-cmd repository to a private repository

```sh
x gh repo edit --access private user/x-cmd
```

Rename the repository "x-cmd" to "myrepo"

```sh
x gh repo edit --name myrepo user/x-cmd
```

Change the default branch of the x-cmd repository to 'main' and disable issue creation

```sh
x gh repo edit --default_branch main --no_issues user/x-cmd
```

- **Usage**:

```sh
x gh repo edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo rename

Rename repo


- **Examples**:

repository rename &lt;owner&gt;/&lt;old_name&gt; =&gt; &lt;new_name&gt;

```sh
x gh repo rename -r <owner>/<old_name> <new_name>
```

- **Usage**:

```sh
x gh repo rename <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Repo Rename |


### x gh repo rm

Remove repo


- **Examples**:

Remove the &lt;owner&gt;/&lt;repo&gt; repo

```sh
x gh repo rm <owner>/<repo>
```

- **Usage**:

```sh
x gh repo rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo browse

Open repo in the web browser


- **Usage**:

```sh
x gh repo browse|b <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo cl

Clone repo from GitHub


- **Usage**:

```sh
x gh repo cl|clone <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `#2` | directory |


### x gh repo fork

Fork repo from GitHub


- **Examples**:

Fork &lt;owner/repo&gt; repo to current user repositories

```sh
x gh repo fork <owner/repo>
```

- **Usage**:

```sh
x gh repo fork <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Target repo &lt;ownerPath&gt;/&lt;RepoPath&gt; |


### x gh repo download

Download repo archive from GitHub


- **Examples**:

Download &lt;owner&gt;/&lt;repo&gt; repo default branch of the tarball archive on the current directory

```sh
x gh repo download <owner>/<repo>
```

Download &lt;owner&gt;/&lt;repo&gt; repo specified ref &lt;commit SHA&#124;branch&#124;tag&gt; of the zipball archive in the current directory

```sh
x gh repo download <owner>/<repo>@<git_ref> ./<repo>.zip
```

Download &lt;owner&gt;/&lt;repo&gt; repo and decompress archive repo files to &lt;dir&gt; directory path

```sh
x gh repo download <owner>/<repo> ./<dir>
```

- **Usage**:

```sh
x gh repo download <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;/&lt;RepoPath&gt; (default branch) or &lt;ownerPath&gt;/&lt;RepoPath&gt;@&lt;ref&gt; |
| `#2` | .tar.gz or .zip archive file path or decompress archive to directory path |


### x gh repo apply

Manage repo by declare configure


- **Examples**:

Use repo.yml declare configure manage repo

```sh
x gh repo apply ./repo.yml
```

Use repo.yml declare configure manage repo, And replace configure's user 'bot' alias name to 'x-cmd-bot'

```sh
x gh repo apply ./repo.yml bot=x-cmd-bot
```

Use stdin declare configure data manage repo

```sh
cat ./repo.yml | x gh repo apply -
```

- **Usage**:

```sh
x gh repo apply <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | declare file path(yml, json), stdin '-' |
| `#n` | alias replace list |


### x gh repo team

List repository teams


- **Usage**:

```sh
x gh repo team
```