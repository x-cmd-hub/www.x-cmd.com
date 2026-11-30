---
url: /mod/path.md
---
# x path

Command line tool for managing PATH variable

## Examples

Example: Use interactive app to view PATH directories

```sh
x path
```

Example: Add directory to the front of PATH

```sh
x path unshift /usr/bin
```

Example: Add directory to the end of PATH

```sh
x path push /usr/local/bin
```

Example: Remove duplicate directories from PATH

```sh
x path uniq
```

Example: Remove /bin directory from PATH

```sh
x path rm /bin
```

Example: Remove last directory from PATH

```sh
x path pop
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x path ls](/mod/path/ls.md) | List the file directories introduced by the PATH variable |
| [x path unshift](/mod/path/unshift.md) | Add a new directory to the beginning of the PATH variable |
| [x path push](/mod/path/push.md) | Add a new file directory at the end of the PATH variable |
| [x path uniq](/mod/path/uniq.md) | Remove duplicate file directories in the PATH variable |
| [x path pop](/mod/path/pop.md) | Remove the last directory in the PATH variable |
| [x path rm](/mod/path/rm.md) | Remove the file directory introduced by the PATH variable |
