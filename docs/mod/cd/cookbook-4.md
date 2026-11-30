---
url: /mod/cd/cookbook-4.md
---

# x cd (4) - Directory Alias

## Setting a Directory Alias

`c -r <...>` is a shorthand for the `x cd --relm <...>` command.

Use the following command to set the directory alias `xcbin` to point to the `~/.x-cmd.root/bin` directory.

```sh
c -r set xcbin ~/.x-cmd.root/bin
```

## Using a Directory Alias

Generally, if a path starts with a colon `:`, it indicates the use of a directory alias.

For example, using the **directory alias `xcbin`** set in Demo 1 to jump to the `~/.x-cmd.root/bin` directory.

```sh
c :xcbin
```

## Listing Existing Directory Aliases

In an interactive scenario, **x-cmd** provides an interactive APP that allows users to quickly search and view existing directory aliases.

```sh
c -r ls
```

After selecting an option in the interactive APP and pressing Enter, a further operation menu will be provided, such as switching to the corresponding folder, deleting the directory alias, etc.

## Deleting a Directory Alias

Delete the directory alias `xcbin` set in Demo 1.

```sh
c -r rm xcbin
```
