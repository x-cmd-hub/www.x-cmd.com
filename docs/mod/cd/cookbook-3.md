---
url: /mod/cd/cookbook-3.md
---

# x cd (3) - Abbreviation Exploration and Forward Exploration

## Exploring Directories using Abbreviated Paths

The `c` command supports searching for directories using abbreviated paths and jumping to them.

For example, with the command `c /u/b`. First, it checks if the `/u/b` directory exists. If it exists, it immediately changes the directory; otherwise, the user can choose to create the `/u/b` directory or search for similar directories (e.g., `/usr/bin`, `/Users/bun`).

```sh
c /u/b
```

If multiple similar directories exist, **x-cmd** will provide an interactive app for the user to further search and jump to the desired directory.

## Forward Exploration of Subdirectories

After executing the `c -f` command, **x-cmd** will provide an interactive app allowing the user to search and jump to all subdirectories.

```sh
c -f
```

Executing the `c -f [keyword]` command ensures that the opened interactive app only displays subdirectories related to the keyword.

For example, to ensure that the opened interactive app only displays subdirectories whose path contains the string "theme":

```sh
c -f theme
```
