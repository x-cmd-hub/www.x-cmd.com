---
url: /mod/git.md
---
# x git

Enhanced module for Git distributed version control system.

Provides enhanced features for branch management, configuration management,

partial repository management, sync operations, and integration with GitHub/GitLab platforms.



**Key Features:**
- Quick clone: Support :gh/:gt/:gl shortcuts and auto-complete owner
- Branch enhancement: Quickly create, copy, delete branches
- Partial repo: Sparse-checkout management for large repositories
- Batch operations: Execute push/pull/track across multiple repositories
- Service providers: Proxy configuration optimized for China network


::: tip **Clone shortcuts:**
- `x git clone :gh/user/repo` → Clone GitHub repository
- `x git clone :gt/user/repo` → Clone Gitee repository
- `x git clone repo` → Clone with default owner



**cl vs clone:**
- `cl`: Lightweight clone, skip LFS large files, good for quick browsing
- `clone`: Full clone with all options, auto-apply gitconfig after clone



**Common shortcuts:**
- `x git a` = `git add .`
- `x git ac "msg"` = `git add . && git commit -m`
- `x git ss` = `git status -s`
- `x git ci` = Enhanced commit command
- `x git pp` = `git pull && git push`
:::


## Examples

Example: Clone GitHub repository (using :gh shortcut)

```sh
x git clone :gh/x-cmd/x-cmd
```

Example: Clone Gitee repository (using :gt shortcut)

```sh
x git clone :gt/x-cmd/x-cmd
```

Example: Lightweight clone, skip LFS large files

```sh
x git cl :gh/x-cmd/x-cmd
```

Example: Show working tree status

```sh
x git status
```

Example: Add all files and commit

```sh
x git a && x git ac 'fix: bug'
```

Example: List all branches

```sh
x git branch ls
```

Example: Sparse clone, only download top-level directory

```sh
x git part clone :gh/x-cmd/x-cmd
```

Example: Setup proxy for China network optimization

```sh
x git sp setup localhost:9999
```
## Introduction



The git module is built on top of the git command, aiming to provide enhanced functionality to improve the user experience of using git in the command line.


- **Compatibility**: The git module inherits the usage of the git command to ensure compatibility with the native git command system.
- **Convenience**: It offers additional encapsulated commands designed for simplicity and readability, combined with the interactive terminal's auto-completion feature, allowing users to easily perform common complex operations and retrieve information.

## Usage

```sh
x git [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `git` command and options |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-C` &lt;path&gt; |  | run as if git was started in given path |
| `-c` &lt;name=value&gt; |  | pass configuration parameter to the command |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--paginate`, `-p` | pipe output into a pager |
| `--no-pager`, `-P` | do not pipe output into a pager |
| `--no-replace-objects` | do not use replacement refs to replace git objects |
| `--bare` | use $PWD as repository |
| `--version` | display version information |
| `--man-path` | print the manpath for the man pages for this version of Git and exit |
| `--info-path` | print the path where the info files are installed and exit |
| `--help`, `-h` | display help message |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x git sp](/mod/git/sp.md) | Mainly for optimizing access to Bitbucket, Codeberg, GitHub, and GitLab in China, including setting up short names and configuring proxies |
| [x git b](/mod/git/b.md) | enhance branch manager |
| [x git cfg](/mod/git/cfg.md) | git config manager |
| [x git part](/mod/git/part.md) | partial repository management |
| [x git si](/mod/git/si.md) | commit then push |
| [x git ci](/mod/git/ci.md) | Record changes to the repository with optional AI-generated commit message |
| [x git co](/mod/git/co.md) | Switch branches or restore working tree files |
| [x git cl](/mod/git/cl.md) | Lightweight clone, skip LFS large files (GIT_LFS_SKIP_SMUDGE=1) |
| [x git clone](/mod/git/clone.md) | Full clone with all options, auto-apply gitconfig after clone |
| [x git a](/mod/git/a.md) | shortcut for `git add`. Add file contents to the index |
| [x git ac](/mod/git/ac.md) | shortcut for `git add . && git commit -m` |
| [x git ss](/mod/git/ss.md) | shortcut for `git status -s`. Output short format working tree status |
| [x git s](/mod/git/s.md) | Show the working tree status (default subcommand) |
| [x git sm](/mod/git/sm.md) | shortcut for `git submodule`. Initialize, update or inspect submodules |
| [x git st](/mod/git/st.md) | shortcut for `git subtree`. Subtree reference manager |
| [x git pullr](/mod/git/pullr.md) | Update local repository to keep in sync with remote repository |
| [x git pushr](/mod/git/pushr.md) | Push local repository changes to specified remote repository |
| [x git sy](/mod/git/sy.md) | git command sync action |
| [x git last](/mod/git/last.md) | Output the latest log information |
| [x git unadd](/mod/git/unadd.md) | Reset current HEAD to the specified state |
| [x git is](/mod/git/is.md) | judging the git status |
| [x git meta](/mod/git/meta.md) | git meta info getter |
| [x git rootout](/mod/git/rootout.md) | Delete the specified file and all its git history |
| [x git track](/mod/git/track.md) | track and connect remote branch |
| [x git update](/mod/git/update.md) | fetch or clone remote repository |
| [x git backup](/mod/git/backup.md) | backup current repo to other repo |
| [x git all](/mod/git/all.md) | git batch operation |
| [x git pupu](/mod/git/pupu.md) | git pull and git push |
| [x git push](/mod/git/push.md) | git push |
| [x git pull](/mod/git/pull.md) | git pull |
| [x git c](/mod/git/c.md) | collaborator management in current repo |
| [x git i](/mod/git/i.md) | issue management in current repo |
| [x git pr](/mod/git/pr.md) | Pr management in current repo |
| [x git info](/mod/git/info.md) | View the current repository information |
| [x git lz](/mod/git/lz.md) | Use the lazygit GUI to commit, merge, push, view, or switch branches |
