---
url: /mod/sed.md
---
# x sed

sed (Stream Editor) is a powerful text processing tool that supports processing large amounts of text in a streaming manner. It is suitable for operations such as searching, replacing, inserting, and deleting file content.

This module primarily utilizes fzf to interactively preview changes in text content, enabling users to dynamically view the effects of expression changes and display contextual differences in the text content.

Within the fzf preview window, you can use the shortcut key `ctrl-s` to leverage diff and view contextual differences within the text content.

## Examples

Example: Interactively view the effects of expression search and replace text

```sh
x sed <test.txt
```

Example: Preview changes to test.txt file using fzf

```sh
x sed --fzfapp test.txt
```

Example: Replace 'world' with 'universe'

```sh
echo "hello world" | x sed 's/world/universe/'
```

Example: Globally replace all 'foo' with 'bar' in file

```sh
x sed 's/foo/bar/g' file.txt
```

Example: Print lines 2 to 5 of file

```sh
x sed -n '2,5p' file.txt
```

Example: Delete lines containing pattern

```sh
x sed '/pattern/d' file.txt
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x sed --fzfapp](/mod/sed/--fzfapp.md) | Using fzf to provide an interactive app for sed |
| [x sed --cmd](/mod/sed/--cmd.md) | Run the sed command directly |
