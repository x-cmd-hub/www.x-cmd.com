---
url: /mod/rm/cookbook-1.md
---

# x rm - Safer, More Flexible File Deletion Experience

The `rm` command is a fundamental tool in Linux/Unix systems for deleting files and directories. However, once executed, data recovery is often very difficult with the native `rm` command, making it necessary to operate with extra caution. The `rm` module from `x-cmd` enhances the native `rm` command, providing safer and more flexible file deletion capabilities, particularly suitable for scenarios with higher data security requirements.

## Core Features

::::ul
:::li Empty File Filtering (`x rm -e`)
The `x rm -e` or `x rm --empty` option allows you to delete only empty files (files with 0 bytes size). This is very useful in scenarios like cleaning up temporary files and log files, avoiding accidental deletion of important data. You can combine it with other `rm` options, for example, `x rm -e -r /tmp/logs` will recursively delete all empty files and empty directories under `/tmp/logs`.
:::

:::li Pipe Mode (`x rm -` or `x rm --pipe`)
`x rm -` or `x rm --pipe` enables pipe mode, allowing you to read file lists from standard input (stdin) for deletion. This enables `x rm` to combine with other commands for more complex batch deletion operations. For example, `find . -name "*.bak" | x rm -` will delete all files ending with `.bak` in the current directory. In pipe mode, `x rm` splits input by lines, treating each line as a file path.
:::

:::li Fully Compatible with Native `rm` Command
`x rm` is fully compatible with all commands and options of the native `rm`, so you can use `x rm` just like the native `rm`. For example, `x rm -r /path/to/directory` has the same effect as `rm -r /path/to/directory`.
:::
::::

## Detailed Usage Examples

1.  **Delete a single file**:

    ```bash
    x rm file.txt
    ```

    This will delete the file named `file.txt`.

2.  **Delete multiple files**:

    ```bash
    x rm file1.txt file2.txt file3.txt
    ```

    This will delete the three files `file1.txt`, `file2.txt`, and `file3.txt`.

3.  **Recursively delete directory and its contents**:

    ```bash
    x rm -r directory
    ```

    This will delete the directory named `directory` and all its subdirectories and files.

4.  **Force delete file without confirmation prompt**:

    ```bash
    x rm -f file.txt
    ```

    This will force delete `file.txt`, even if the file is read-only, without any prompts.

5.  **Delete only empty files**:

    ```bash
    x rm -e file1.txt file2.txt
    ```

    This will delete `file1.txt` and `file2.txt` if they are empty; if the files are not empty, they will not be deleted.
    If file1.txt does not exist, a warning will be issued: `rm:warn "File not found -> file1.txt`

6.  **Read file list from standard input and delete**:

    ```bash
    echo "file1.txt\nfile2.txt" | x rm -
    ```

    This will delete the two files `file1.txt` and `file2.txt`.

7.  **Combine with `find` command to delete specific files**:

    ```bash
    find . -name "*.log" -print0 | x args -0 x rm -f --
    ```
    Or more simply
    ```bash
    find . -name "*.log" | x rm --pipe
    ```

    This will delete all files ending with `.log` in the current directory.

8.  **Delete large numbers of files (optimized)**
    ```bash
    find . -name "*.log" | x rm -
    ```
    When deleting large numbers of files, using pipe mode can avoid the problem of command line arguments being too long. `x rm` is internally optimized to process input file lists in batches.

## FAQ

::::ul
:::li What is the difference between `x rm` and native `rm`?
`x rm` is an enhanced version of `rm`, mainly adding support for empty file filtering and pipe mode, while remaining fully compatible with all features of native `rm`.
:::

:::li Does `x rm` support recycle bin functionality?
`x rm` itself does not provide recycle bin functionality. If you need recycle bin functionality, consider using other tools like `trash-cli`.
:::

:::li How to avoid accidental file deletion?
- Use `x rm -e` to delete only empty files.
- Carefully check the file list before performing deletion operations.
- Regularly back up important data.
:::
::::

## Summary

The `rm` module from `x-cmd` enhances the safety and flexibility of the `rm` command by providing features like empty file filtering and pipe mode. Whether for daily file management or complex script writing, `x rm` can be your more reliable and efficient tool. We hope this guide helps you quickly get started with `x rm` and manage your files safely and efficiently!
