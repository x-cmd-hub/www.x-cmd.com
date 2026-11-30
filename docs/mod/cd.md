---
url: /mod/cd.md
---
# x cd

This module is an enhanced version of the `cd` command implemented using the Posix shell, awk, and find.


::: tip
The interactive environment has a default alias set as `alias c='x cd'`
:::


## Examples

Switch directories, which is equivalent to the `cd ~/.x-cmd.root` command

```sh
c ~/.x-cmd.root
```

Change directory to /bin, list directory contents, then return to the original directory.

```sh
c /bin ls
```

Switch back to the last directory, which is equivalent to the `cd -` command

```sh
c -
```

Open the interactive app to search for the historical path and jump to it, equivalent to the `c ,` command

```sh
c
```

Find matching paths from the history path based on keyword and jump to them

```sh
c ,[keyword]
```

Go back to the parent directory that matches the keyword

```sh
c -b [keyword]
```

Find and jump to the subdirectory that matches the keyword

```sh
c -f [keyword]
```

Using Path Aliases

```sh
c :<relm name>/src
```

List the configured path aliases

```sh
c -r ls
```

Run the `ls -lah` command within the specified directory (without changing the current directory).

```sh
c ~/.x-cmd.root ls -lah
```

Open the parent directory interactively and select to jump

```sh
c ...
```

The system supports path abbreviations. You can search for paths in the format `/u[word]/b[word]` and the system will redirect you accordingly.

```sh
c /u/b
```
## Introduction



The `x cd` is designed to enhance the `cd` command, making it an **upgraded version of the `cd` command**. Implemented using Posix shell and awk, it offers a more comfortable path-switching experience and powerful advanced features like quickly locating frequently used directories from history, setting path aliases for common directories, and more. It only depends on `grep` and `find`, allowing it to function fully even in minimal busybox environments.



:::info

Given the frequent use of `cd`, when x-cmd is loaded, an alias for `x cd` is set as `alias c='x cd'`, so users only need to type `c` instead of `x cd`.

:::



## Five Enhancements for Path Navigation



### 1. History Directories -- Frequently Used Directories


- In an interactive environment (not script execution), the `cd` module records your history directories and provides quick jump suggestions based on that.
- Simply running the `c` command opens an interactive history directory list, making it easy and convenient to select the directory to navigate to.
- The history directory list is stored locally, **only recording the last 500 unique directories** by default — in practice, 500 entries are more than sufficient for regular use (300 is actually enough for me). Having too many entries might negatively impact the interactive experience and speed.
- `c ,{keyword}` allows you to search for a directory containing `{keyword}` in your recent history. If only one directory is matched, it will jump to it immediately; if multiple directories are matched, the `cd` module will provide an interactive history directory list for you to choose from.



### 2. Relm -- Directory Aliases


- `c --relm set {alias} {directory}`: Allows users to set an alias for a specified directory for quick navigation.
- `c :{alias}`: Jumps to the directory associated with the alias. The `cd` module defines a directory with an alias as **relm**, allowing users to jump to the **relm** or subdirectories within it, e.g., `c :desk/src` jumps to the src directory within the current user's desktop.


- Based on system characteristics, the `cd` module already provides aliases for commonly used directories, such as:
  - `c :desk`: The current user's desktop directory;
  - `c :down`: The user's download directory;
  - `c :`: The directory where the shell loaded x-cmd — useful in terminal IDEs; for example, if you open a terminal in VS Code, it initializes at the project root directory, allowing you to quickly return to it with `c :`;
  - `c :git`: If the current directory is within a git-managed folder, it jumps to the root .git directory;
  - And many more, which users can view with the `c --relm` command.



### 3. Backward Navigation -- Backward


- `c -b [keyword]`: Used to navigate back to a parent directory. Similar to the `c ,{keyword}` command, but limits the jump range to all parent directories of the current directory, suitable for scenarios where the current directory path is long and hard to identify.
- `c ...`: A more interactive version of the `c -b` command, with the added feature of directory previews.
- `c .../{keyword}`: An alias for the `c -b [keyword]` command.



### 4. Experimental Features


1. **Forward Exploration**:
    - **Intended Scope**: All subdirectories within the current directory and its next two levels.
    - **Reason for Experimental Status**: This feature relies on `find`, which may cause lag in interactive use when dealing with many directory files. Therefore, the `maxdepth` for `find` is set to 3. Further optimizations will be made in future updates of the `cd` module.




2. **Abbreviation Exploration**:
    - **Concept**: You can use path abbreviations, such as `c /u/b`, `c /usr/b`, and `c /u/bin`, to jump to the `/usr/bin` directory.
    - **Process**: For the command `c /u/b`, if no `/u/b` path is found, the `cd` module will search for paths like `/u[word]/b[word]` (e.g., `/usr/bin`). If only one directory path is matched, it will jump to it immediately; if multiple paths are matched, the module will provide an interactive list for selection.


3. **Running Commands or Scripts in Specified Directories**:
    - **Concept**: Quickly run commands or scripts in a specified directory without changing the current directory.
    - Command format: `c {folder} [command]` or `c [option] [,|:][keyword] [command]`, for example:
      - `c ~/.x-cmd.root ls -lah`: Equivalent to the command `( cd "~/.x-cmd.root"; ls -lah)`.
      - `c :work vim .`: Conveniently helps you open a commonly used work directory with `vim`.



### 5. On Sorting History Directories: Using LRU Instead of LFU



In short, the `cd` module assumes history directories are frequently used and adopts the **LRU (Least Recently Used)** strategy, only recording when switching directories with `x cd` or `c` commands, and storing up to 500 records to generate directory suggestion lists.



Unlike `z` and `autojump`, the `cd` module does not use frequency (popularity) for sorting, relying only on recent usage for sorting. The main considerations are:
1. Design Philosophy:
    1. If multiple results are matched, users should refine the search criteria to filter the target result, rather than computing or guessing the final result.
    2. We believe presenting multiple results side by side, with order being unimportant, is not worse than sorting by "recency of use" instead of "frequency of use."
2. Performance Considerations:
    1. We **do not want to introduce too much computational complexity**; the `cd` module should **perform well in environments with limited computing power**.
    2. The current **LRU strategy requires very little computation**.
3. We are unsure whether to introduce more complex external file indexing (file dependencies) and design (additional bugs), and more importantly, this involves privacy concerns.
4. We are currently unable to clearly determine the final positioning of the `cd` module, nor whether introducing more advanced sorting strategies would be beneficial, so we prefer a simpler, more reliable implementation.



We believe that using history records, the LRU strategy, and interactive search should achieve satisfactory results. However, the x-cmd team will continue to carefully analyze actual usage scenarios and explore more user-friendly designs in the future.

## Usage

```sh
x cd [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Directory path |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cd -b](/mod/cd/-b.md) | Go back to the parent directory |
| [x cd -f](/mod/cd/-f.md) | Find and jump to a subdirectory |
| [x cd --history](/mod/cd/--history.md) | History management |
| [x cd --relm](/mod/cd/--relm.md) | relm management |
