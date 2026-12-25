---
url: /mod/cd/cookbook-1.md
---

# x cd (1) - History Directory

## Interactive History Directory Search

Running the `x cd` command, **x-cmd** provides an interactive APP where users can search history directories and navigate to them.

```sh
x cd
```

Additionally, `x cd` provides the `c` command as a short name. For example, `c <dir>` is equivalent to `x cd <dir>`.

## Filter History Directories by Keyword

Running the `c ,[keyword]` command ensures that the interactive APP only displays history directories related to the keyword.

For example, to ensure the interactive APP only displays history directories whose paths contain the string "src":

```sh
c ,src           # Equivalent to `x cd ,src` command
```

::: tip Quick Jump
If only one directory matches the keyword filter, it switches directly to that directory instead of providing an interactive APP.
:::

## Preserve Original `cd` Command Usage Habits

The `c` command preserves the original usage habits of the `cd` command. Transitioning from `cd` to `c` won't add extra burden to users.

::::ul
:::li `c ..` - Jump to parent directory
:::
:::li `c -` - Switch to previous directory
:::
::::
