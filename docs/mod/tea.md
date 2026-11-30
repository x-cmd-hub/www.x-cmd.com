---
url: /mod/tea.md
---
# x tea

Manage gitea work from the command line


::: tip Get gitea access token: https://gitea.com/user/settings/applications
- Interactive env use `x tea init` to initialize configuration. The configure will be saved locally.
- Run command `x tea --cfg token=<token>` to add access token.
:::


## Usage

```sh
x tea [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | manage configuration for tea |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tea ddgo](/mod/tea/ddgo.md) | Search gitea.com related information on Duckduckgo with keywords |
| [x tea repo](/mod/tea/repo.md) | repository management |
| [x tea issue](/mod/tea/issue.md) | repo issue management |
| [x tea user](/mod/tea/user.md) | user management |
| [x tea org](/mod/tea/org.md) | organization management |
| [x tea team](/mod/tea/team.md) | team management |
| [x tea notification](/mod/tea/notification.md) | notification management |
| [x tea avatar](/mod/tea/avatar.md) | user addressbook management |
| [x tea init](/mod/tea/init.md) | Initialize the configuration using interactive mode |
| [x tea cl](/mod/tea/cl.md) | shortcut for `x tea repo clone` |
