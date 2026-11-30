---
url: /mod/path/cookbook-1.md
---

<Terminal demo="/cookbook/mod/path.en.json" size="large" />

# x path - Handle PATH Variable

## Interactive View of PATH Directories

After executing the `x path` command, **x-cmd** will provide an interactive app where users can view directories introduced by PATH and more detailed information.

```sh
x path
```

![x path](/image/mod/path.1_1.webp)

In the interactive app, the left column shows directories introduced by PATH, and the right column shows executable files contained in those directories. The app supports further viewing of executable file information.

::: tip
After selecting an option and pressing Enter, x-cmd will provide a next-step operation menu, such as switching to the selected directory, removing the selected directory from PATH, etc.
:::

## Use rm Subcommand to Remove Directories from PATH

`x path` only affects the PATH variable in the current session environment; it will not affect the PATH variable in the global environment.

For example, to remove the `/opt/homebrew/bin` directory introduced by the PATH variable in the current session environment:

```sh
x path rm /opt/homebrew/bin
```

## Use uniq Subcommand to Remove Duplicate Directories from PATH

When multiple identical directories exist in PATH, using the `x path rm <dir>` command will remove all instances of that directory from PATH.

If you want to remove duplicate directories, executing the `x path uniq` command can quickly deduplicate.

```sh
x path uniq
```

::: info
x path uniq can quickly remove duplicate directories from PATH, keeping PATH clean
:::
