---
url: /mod/env/cookbook-1.md
---

# x env (1) - Interactive Search and Install Software Tools

## Interactive Search and Install Software Tools

The `x env` module is a development environment and dependency management tool built on the `x-cmd pkg` system, capable of installing and managing `500+` software tools without requiring `root` permissions.

Execute the following command to open the interactive APP and easily search for and install required tools and dependencies.

```sh
x env
```

<!-- [image] Show x env interactive APP -->
![x env --app 1](/image/mod/env.1_1.webp)
<!-- [image] Show x env next step quick action menu -->
![x env --app 2](/image/mod/env.1_2.webp)

- In the interactive APP:
    - **Left column**: Displays software tool categories and package names, such as `lang/python`, `lang-js-ts/node`, `data-line/fzf`, etc.
    - **Middle column**: Shows available versions of the selected software tool, helping users choose the appropriate version for installation.
    - **Right column**: Provides relevant information about the software, including brief introduction, official website link, open source license, etc., to help users quickly understand software details.
    - After selecting software and pressing Enter, a next-step quick action menu will be provided, such as install and use the software.


## Install and Use Specified Software Tools

Use the `x env use` command to install software to the global environment. Whether restarting the terminal or opening a new session, the software will remain activated for easy access anytime.

If you need to use a specific version of software, you can specify the version number in the command. Taking installing and using `python` as an example:

```sh
x env use python
x env use python=v3.11.0+23.11.0-1
```

<!-- [image] Show x env use python installation process -->
![x env use](/image/mod/env.1_3.webp)

## Remove Specified Software Tools from Global Environment

If you want to cancel the use of a certain software from the global environment, you can use the `x env unuse` command. For example, to remove `python` from the global environment:

```sh
x env unuse python
```

<!-- [image] Show x env unuse python command output -->
![x env unuse](/image/mod/env.1_4.webp)

## Install and Use Specified Software Tools Only in Current Environment

Sometimes you may want to try new software or new versions without affecting the global environment configuration.

For example, trying out `fzf` and version `v23.9.0` of `node`:

```sh
x env try fzf node=v23.9.0
```

<!-- [image] Show x env try command installation and usage process -->
![x env try](/image/mod/env.1_5.webp)

Software or versions installed through the above method will only be effective in the current session. After closing the terminal or exiting the current session, they will be automatically cleared—very suitable for development testing or temporary tasks.

---
[More] If you want to learn more about the env module, please visit x-cmd official website - x-cmd.com/mod/env
