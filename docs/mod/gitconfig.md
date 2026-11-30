---
url: /mod/gitconfig.md
---
# x gitconfig

Git config management
## Introduction



Manage project Git configuration using declarative YAML files, providing an out-of-the-box solution to manage the project's `.git/config` file.



## Usage


1. Create a declarative configuration file named `.x-cmd/git/config.yml` in the project's root directory.
2. Write Git configurations. We offer two methods for configuration writing, and here are code examples:
```yml
# 1. Use `.` for hierarchical relationships.
core.editor: vim
# 2. Use nested objects.
core:
  editor: vim
```
3. Run the command to apply changes: `x gitconfig apply`



## Combine with the Theme Module for Change Notifications



The [theme](/mod/theme.md) module compares modification times of configuration files in the project directory. It inserts change notifications in the command prompt, prompting users to apply the configurations when necessary.


```ansi
[90mGit configure modified. Run `x gitconfig apply`[0m
[35m~/project[0m [34m(main)[0m [32m$[0m
```



## Configure After Cloning the Repository



When using `x git clone`, `x gh cl`, `x gt cl`, and other x-cmd git series CLI commands to clone a project, it will trigger an `apply` to apply configurations.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gitconfig apply](/mod/gitconfig/apply.md) | apply a git config yml |
