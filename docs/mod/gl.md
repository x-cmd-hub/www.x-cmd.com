---
url: /mod/gl.md
---
# x gl

Manage GitLab work from the command line


::: tip Get GitLab access token: https://gitlab.com/-/profile/personal_access_tokens
- Interactive env use `x gl --init` to initialize configuration. The configure will be saved locally.
- Run command `x gl --cfg token=<token>` to add access token.
:::


## Usage

```sh
x gl [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | The path of the configure file used by the current command |
| `--profile` &lt;name&gt; |  | The name of the configure profile used by the current command |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--cur` | current session default value management |
| `--cfg` | manage configuration for gl |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo](/mod/gl/repo.md) | repo management |
| [x gl issue](/mod/gl/issue.md) | issue management |
| [x gl user](/mod/gl/user.md) | user management |
| [x gl group](/mod/gl/group.md) | groups management |
| [x gl deploy](/mod/gl/deploy.md) | deploy management |
| [x gl snippet](/mod/gl/snippet.md) | snippet management |
| [x gl subgroup](/mod/gl/subgroup.md) | subgroups management |
| [x gl avatar](/mod/gl/avatar.md) | user addressbook management |
| [x gl codeurl](/mod/gl/codeurl.md) | Get GitLab source url |
| [x gl init](/mod/gl/init.md) | Initialize the configuration using interactive mode |
| [x gl cl](/mod/gl/cl.md) | shortcut for `x gl repo clone` |
| [x gl ddgo](/mod/gl/ddgo.md) | Search GitLab related information using DuckDuckGo |
| [x gl mr](/mod/gl/mr.md) | shortcut for `x gl repo mr` |
