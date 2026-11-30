---
url: /mod/cb.md
---
# x cb

Your Command Line Companion for Codeberg.


::: tip Get Codeberg access token: https://codeberg.org/user/settings/applications
- Interactive env use `x cb init` to initialize configuration. The configure will be saved locally.
- Run command `x cb --cfg token=<token>` to add access token.
:::


## Usage

```sh
x cb [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | manage configuration for cb |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cb ddgo](/mod/cb/ddgo.md) | Search codeberg.org related information on Duckduckgo with keywords |
| [x cb repo](/mod/cb/repo.md) | repository management |
| [x cb issue](/mod/cb/issue.md) | repo issue management |
| [x cb user](/mod/cb/user.md) | user management |
| [x cb org](/mod/cb/org.md) | organization management |
| [x cb team](/mod/cb/team.md) | team management |
| [x cb notification](/mod/cb/notification.md) | notification management |
| [x cb codeurl](/mod/cb/codeurl.md) | Get Codeberg source url |
| [x cb avatar](/mod/cb/avatar.md) | user addressbook management |
| [x cb init](/mod/cb/init.md) | Initialize the configuration using interactive mode |
| [x cb cl](/mod/cb/cl.md) | shortcut for `x cb repo clone` |
| [x cb pr](/mod/cb/pr.md) | repo pull request management |
