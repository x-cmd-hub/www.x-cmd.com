---
url: /mod/emoji.md
---
# x emoji

List emojis

## Examples

Example: View all emojis in interactive app

```sh
x emoji
```

Example: List all emojis

```sh
x emoji ls
```

Example: List emojis in smileys/face-smiling group

```sh
x emoji ls smileys face-smiling
```

Example: List smileys group emojis in CSV format

```sh
x emoji ls smileys --csv
```

Example: List emojis in table format

```sh
x emoji ls --table
```

Example: List all emoji groups

```sh
x emoji ls --group
```

Example: Update local emoji resource package

```sh
x emoji update
```

Example: View emoji resource cache path

```sh
x emoji which
```
## Introduction



The emoji module is used to display emoji expressions.


1. Display emojis in a TUI app:
  - Users can find corresponding emojis by searching for emoji keywords interactively in the terminal.
  - Or, filter by emoji type within categories using the shortcut key `f`.
2. Display emojis by category: users can use the `--group` parameter to view all emojis grouped.



## Using with theme feature



With the theme's emoji feature, users can add fun emojis to the theme prompt, such as
```
# For example, add football
x theme feature use emoji "⚽️ "
```

For more details, see [Theme's introduction to emoji](/theme/emoji.md).

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x emoji ls](/mod/emoji/ls.md) | Display emoji |
| [x emoji update](/mod/emoji/update.md) | Update the local emoji resource package |
| [x emoji which](/mod/emoji/which.md) | Check the cache path of the emoji resource pack |
