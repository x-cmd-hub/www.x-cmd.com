---
url: /mod/fjo.md
---
# x fjo

Manage forgejo work from the command line


::: tip Interactive env use `x fjo init` to initialize configuration. The configure will be saved locally.
Run command `x fjo --cfg token=<token>` to add access token.
:::


## Usage

```sh
x fjo [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | manage configuration for fjo |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x fjo repo](/mod/fjo/repo.md) | repository management |
| [x fjo issue](/mod/fjo/issue.md) | repo issue management |
| [x fjo user](/mod/fjo/user.md) | user management |
| [x fjo org](/mod/fjo/org.md) | organization management |
| [x fjo team](/mod/fjo/team.md) | team management |
| [x fjo notification](/mod/fjo/notification.md) | notification management |
| [x fjo avatar](/mod/fjo/avatar.md) | user addressbook management |
| [x fjo init](/mod/fjo/init.md) | Initialize the configuration using interactive mode |
| [x fjo cl](/mod/fjo/cl.md) | shortcut for `x fjo repo clone` |
| [x fjo pr](/mod/fjo/pr.md) | repo pull request management |
