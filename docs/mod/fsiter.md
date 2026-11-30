---
url: /mod/fsiter.md
---
# x fsiter

Iterate and search files/directories with flexible filtering options.

Supports depth-first search traversal, file/folder filtering, and hidden file handling.

Provides both interactive listing and script-friendly query functions.



Default behavior (no subcommand) lists non-hidden items in current directory.


::: tip Filter options for --ls:
--file: Show only files

--folder: Show only directories

--hidden: Include hidden files (starting with .)

--hidden-only: Show only hidden files



These options can be combined: --file --hidden shows all files including hidden.



For scripts, use internal functions like --file_, --dir1_, etc.
:::


## Examples

Example: List all non-hidden items in current directory

```sh
x fsiter
```

Example: List items in /tmp directory

```sh
x fsiter /tmp
```

Example: Explicitly list directory contents

```sh
x fsiter --ls /home
```

Example: List only files (excluding directories)

```sh
x fsiter --ls --file
```

Example: List only directories

```sh
x fsiter --ls --folder
```

Example: List all items including hidden files

```sh
x fsiter --ls --hidden
```

Example: List only hidden files and directories

```sh
x fsiter --ls --hidden-only
```

Example: List all files including hidden ones

```sh
x fsiter --ls --file --hidden
```

Example: List all directories including hidden ones in /var

```sh
x fsiter --ls --folder --hidden /var
```

Example: DFS traversal of /home/user, print each item (direct children only)

```sh
x fsiter --dfs /home/user 0 0 echo
```

Example: DFS with depth limit (maxdepth=2, current + 2 levels)

```sh
x fsiter --dfs /home/user 0 2 echo
```

Example: Count number of items in /var/log

```sh
x fsiter --filecount /var/log
```

Example: Check if directory is empty

```sh
x fsiter --dirempty /tmp/test && echo "Empty" || echo "Not empty"
```

Example: Check if file matching pattern exists in current directory

```sh
x fsiter --exist .bashrc && echo "Found"
```

Example: Count all files (including hidden) in /etc

```sh
x fsiter --ls --file --hidden /etc | wc -l
```

Example: DFS depth limit 1, output file contents (current dir + subdirs)

```sh
x fsiter --dfs . 0 1 cat
```

Example: List hidden config files with limit

```sh
x fsiter --ls --hidden ~/.config | head -20
```

Example: Count executables in /usr/bin

```sh
x fsiter --filecount /usr/bin
```

Example: Check and process files matching pattern

```sh
x fsiter --exist config && cat config*
```

Example: List log files with details

```sh
x fsiter --ls --file /var/log | xargs ls -lh
```

Example: Calculate MD5 for all source files

```sh
for f in $(x fsiter --ls --file src); do x hash md5 "$f"; done
```

Example: Get file info with depth limit (maxdepth=2)

```sh
x fsiter --dfs /home 0 2 stat
```

Example: Remove directory only if empty

```sh
x fsiter --dirempty ./temp && rmdir ./temp
```

Example: Count hidden directories

```sh
x fsiter --ls --folder --hidden | wc -l
```

Example: Save file count to file

```sh
x fsiter --filecount . > count.txt && cat count.txt
```

Example: List all .sh files in current directory

```sh
x fsiter --glob . "*.sh"
```

Example: List all .conf files in /etc

```sh
x fsiter --glob /etc "*.conf"
```

Example: List all .c and .h files

```sh
x fsiter --glob . "*.[ch]"
```

Example: List items starting with test_ in src directory

```sh
x fsiter --glob src "test_*"
```

Example: Delete all .log files using glob match

```sh
x fsiter --glob . "*.log" | xargs rm
```

Example: List contents under cron/default/ directory (trailing / matches dirs only)

```sh
x fsiter --glob . "cron/default/"
```

Example: Multi-level glob - find crontab.tsv in any job subdirectory

```sh
x fsiter --glob . "job/*/crontab.tsv"
```

Example: Multi-level glob - find crontab.tsv two levels deep in any path

```sh
x fsiter --glob . "*/*/crontab.tsv"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x fsiter --ls](/mod/fsiter/--ls.md) | List directory contents with filtering options (default if no subcommand) |
| [x fsiter --dfs](/mod/fsiter/--dfs.md) | Depth-first search traversal of directory tree |
| [x fsiter --filecount](/mod/fsiter/--filecount.md) | Count the number of items in directory |
| [x fsiter --dirempty](/mod/fsiter/--dirempty.md) | Check if directory is empty (returns 0 if empty, 1 if not) |
| [x fsiter --exist](/mod/fsiter/--exist.md) | Check if file/directory matching pattern exists in current directory |
| [x fsiter --count_](/mod/fsiter/--count_.md) | Return count of matching files via x_ variable (searches *pattern* in current dir) |
| [x fsiter --glob](/mod/fsiter/--glob.md) | List items matching a glob pattern in specified directory |
| [x fsiter --file_](/mod/fsiter/--file_.md) | [Script] Get all files (newline separated, via x_) |
| [x fsiter --file1_](/mod/fsiter/--file1_.md) | [Script] Get first file only (via x_) |
| [x fsiter --file01_](/mod/fsiter/--file01_.md) | [Script] Get file only if exactly one exists (via x_) |
| [x fsiter --dir_](/mod/fsiter/--dir_.md) | [Script] Get all directories (newline separated, via x_) |
| [x fsiter --dir1_](/mod/fsiter/--dir1_.md) | [Script] Get first directory only (via x_) |
| [x fsiter --dir01_](/mod/fsiter/--dir01_.md) | [Script] Get directory only if exactly one exists (via x_) |
