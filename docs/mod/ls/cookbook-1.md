---
url: /mod/ls/cookbook-1.md
---

# x ls - View Directory or Archive Contents

## View Current Directory Contents

`x ls` provides an interactive app that helps users quickly view contents of the current directory or a specific path, especially suitable for scenarios where you need to frequently view directory contents during debugging.

```sh
x ls
x ls ~/.x-cmd.root
```

![x ls (1)](/image/mod/ls.1_1.webp)

![x ls (2)](/image/mod/ls.1_2.webp)

In the interactive app:
- Users can quickly switch between different directories using keyboard shortcuts and view files and their basic information.
- After selecting a file or directory and pressing Enter, a next-step quick operation menu will be provided, such as changing directories, deleting files, etc.

## View Contents of PATH Directories

In certain scenarios, you may need to view directories introduced by the PATH environment variable in your system to analyze environment variable configuration or troubleshoot whether commands are executing correctly.

Run the following command to provide an interactive app for viewing directories and their contents introduced by the PATH environment variable in your system.

```sh
x ls :path
```

![x ls :path](/image/mod/ls.1_3.webp)

## View Archive Contents

`x ls` also provides a function to quickly list archive file structures without extraction, for scenarios where you need to check archive contents or confirm whether compressed files are valid.

```sh
x ls :/path/<archive-name>.zip
x ls :/path/<archive-name>.tar.gz
x ls :/Users/xcmd/Download/x-cmd.zip
```

![x ls :tar](/image/mod/ls.1_4.webp)

::: tip
Supports viewing common archive formats such as .zip, .tar.gz
:::

---
[More] To learn more about the ls module, please visit x-cmd official website - x-cmd.com/mod/ls
