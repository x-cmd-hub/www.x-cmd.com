---
url: /mod/retry/cookbook-2.md
---

# x retry – Supported Retry Targets

Because a binary retry command can only retry external commands and cannot retry shell functions defined in the current shell, the design goal of the `x retry` module is to provide support for shell functions.

However, with deeper usage, there are still some cases that require special handling. Here we cover:

## Retrying Commands Defined via Alias

Since an alias functions like a macro and needs to be expanded at definition time, executing it depends on the `eval` function.

For example, we define an alias:

```sh
alias watch-some-file='[ -f $HOME/somefile ] && echo "some file exists."'
```

If you directly use `x retry watch-some-file`, you will encounter `command not found`.

In this case, you can use `x retry eval 'watch-some-file'`

Generally, **alias behavior in some POSIX shells can be a bit complex, so we recommend using functions whenever possible**.

```sh
watch_some_file(){ [ -f $HOME/somefile ] && echo "some file exists."; }
x retry watch_some_file
```

## How to Pass Environment Variables

For example, when the command to be executed requires environment variables

```sh
JAVA_HOME='$HOME/jdk/home' java_run_app
```

**Method 1**: Prefix the environment variables before `retry`

```sh
JAVA_HOME="$HOME/jdk/home" x retry java_run_app
```

**Method 2**: Using `eval`

```sh
x retry 'eval JAVA_HOME="$HOME/jdk/home" java_run_app'
```

Actually, we are considering implementing Method 3:

```sh
x retry -e JAVA_HOME="$HOME/jdk/home" java_run_app
```

Currently, Method 3 is not implemented because we haven’t identified a necessary use case. If you encounter a scenario that doesn’t fit Method 1 or Method 2, please [let us know](https://x-cmd.com/start/community).

## Retrying Functions Defined in nushell (or fish, pwsh, elvish, etc.) Within the Same Shell

This is not currently supported because in non-POSIX shell environments, x-cmd runs as an external command, and functions defined in nushell cannot be passed in.

However, similar to `x cd`, we plan to provide a dedicated implementation in the future to enable this functionality.
