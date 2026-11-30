---
url: /mod/cd/cookbook-2.md
---

# x cd (2) - Directory Backtracking

## Interactive Search for Parent Directories

The `c ...` command is an alias for the `c -b` command. After executing the `c ...` command, **x-cmd** will provide an interactive app allowing users to search and jump to all parent directories.

```sh
c ...
```

![c ...](/image/mod/cd.2_1.webp)

When using the `cd` command, `..` usually represents the parent directory. Therefore, **x-cmd** uses `...` to represent all parent directories.


## Backtracking to Parent Directories Matching a Keyword

Executing the `c .../[keyword]` command ensures that the opened interactive app only displays parent directories related to the keyword.

For example, to ensure that the opened interactive app only displays parent directories containing the string "src" in their path:

```sh
c .../src        # Equivalent to the `c -b src` command
```

![c .../src](/image/mod/cd.2_2.webp)

