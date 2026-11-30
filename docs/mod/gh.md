---
url: /mod/gh.md
---
# x gh

Manage GitHub work from the command line


::: tip Get GitHub access token: https://github.com/settings/tokens
- Interactive env use `x gh init` to initialize configuration. The configure will be saved locally.
- Run command `x gh --cfg token=<token>` to add access token.
:::


## Examples

Get current user information

```sh
x gh user info
```

Interactive UI show current user repositories

```sh
x gh repo app
```
## Introduction



The gh module is a lightweight and efficient way to manage GitHub workflows, created by the x-cmd team by wrapping the GitHub CLI module using Shell and AWK and making use of the GitHub API.


- As one of the modules within x-cmd, the gh module offers out-of-the-box functionality and user-friendly command-line auto-completion.
- The design of gh module commands follows the principles of the x-cmd CLI, ensuring consistency with other x-cmd CLI tools.
- Utilizing the x-cmd TUI system, it provides a consistent and user-friendly command-line interactive interface.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo](/mod/gh/repo.md) | repository management |
| [x gh issue](/mod/gh/issue.md) | repo issue management |
| [x gh pr](/mod/gh/pr.md) | repo pull request management |
| [x gh action](/mod/gh/action.md) | GitHub action management |
| [x gh readme](/mod/gh/readme.md) | Download readme |
| [x gh codeurl](/mod/gh/codeurl.md) | Get GitHub source url |
| [x gh anyrun](/mod/gh/anyrun.md) | Serverless script runner via GitHub Actions |
| [x gh package](/mod/gh/package.md) | GitHub packages management |
| [x gh secret](/mod/gh/secret.md) | GitHub secret management |
| [x gh user](/mod/gh/user.md) | user management |
| [x gh org](/mod/gh/org.md) | organization management |
| [x gh team](/mod/gh/team.md) | team management |
| [x gh ddgo](/mod/gh/ddgo.md) | Search GitHub related information using DuckDuckGo |
| [x gh ddgoai](/mod/gh/ddgoai.md) | Search GitHub related information using DuckDuckGo and AI module |
| [x gh browse](/mod/gh/browse.md) | Open GitHub source in the web browser |
| [x gh avatar](/mod/gh/avatar.md) | user addressbook management |
| [x gh init](/mod/gh/init.md) | Initialize the configuration using interactive mode |
| [x gh wf](/mod/gh/wf.md) | shortcut for `x gh action workflow` |
| [x gh run](/mod/gh/run.md) | shortcut for `x gh action run` |
| [x gh art](/mod/gh/art.md) | shortcut for `x gh action artifact` |
| [x gh notification](/mod/gh/notification.md) | notification management |
| [x gh cl](/mod/gh/cl.md) | shortcut for `x gh repo clone` |
| [x gh search](/mod/gh/search.md) | search repository and topic |
