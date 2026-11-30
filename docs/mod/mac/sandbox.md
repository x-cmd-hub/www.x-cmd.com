---
url: /mod/mac/sandbox.md
---
# x mac sandbox

Sandbox, a wrapper for macOS sandbox-exec; users can now use `-0|-1|-3|-5|-9` to set basic permissions and add/remove permissions.

## Examples

Open claudecode, deny access to: $HOME/.bitcoin, $HOME/.ssh, $HOME/Library

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library"  claude
```

Ruleset 9 allows all permissions by default. To stop curl from Internet you need to specify --no-net

```sh
x mac sb -9 --no-net curl --head https://x-cmd.com || echo "Successfully stop curl from Internet"
```

Ruleset 0 deny all permissions by default. To Run the command like /bin/echo, you need to specify --init and execute permission for file /bin/echo

```sh
x mac sb -0 --init -a x:/bin/echo /bin/echo hi
```

Ruleset 1 provides default permissions for to access system bin folders and run basic command like echo

```sh
x mac sb -1 /bin/echo hi
```

Ruleset 3 provides default permissions for running the non-interactive command line tool like ls

```sh
x mac sb -3 bash -c 'ls ~' || echo "Failed to run ls because premission of home directory is not granted"
```

Ruleset 3 provides default permissions for running the non-interactive command line tool like ls, but user still need to grant permission for the target directory

```sh
x mac sb -3 -a ~ bash -c 'ls ~'
```

Ruleset 5 provides default permissions for running the interactive CLI app like bash

```sh
x mac sb -5 bash
```

Ruleset 5 provides default permissions for running the terminal app like `x-cmd ls`

```sh
x mac sb -5 x-cmd ls
```

Deny write access to /tmp. The command `touch /tmp/test.txt` should fail.

```sh
x mac sb -0 -d w:/tmp touch /tmp/test.txt && echo "Failed to create file" || echo "Successfully denied write access"
```

Allow read access to a specific file `/etc/hosts`. The command `cat /etc/hosts` should succeed.

```sh
x mac sb -0 -a r:/etc/hosts cat /etc/hosts
```

Deny all filesystem access to `/tmp`. The command `ls /tmp` should fail.

```sh
x mac sb -0 -d /tmp ls /tmp
```

## Usage

```sh
x mac sandbox|sb [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--wd`, `--workdir` |  | Allow access to the specified working directory |
| `--wf`, `--workfile` |  | Allow access to the specified working file |
| `--trace` |  | Print debug information to the specified file |
| `-c`, `--code` |  | Add custom sandbox rule code |
| `-q` |  | Quick add sandbox rule code (short form) |
| `-a` |  | Allow operations on a file or path. Format: `[rwx]:path`. `r` read, `w` write, `x` execute. `p` file or subdirectory (default). For example: `r:/path/to/file` (read file), `w:/path/to/dir` (write directory), `x:/bin/bash` (execute), `d:/tmp` (directory and subdirectories), `f:/etc/hosts` (specific file) |
| `-d` |  | Deny operations on a file or path. Format same as -a |
| `-F` |  | Deny filesystem access to the specified path (x-denyfs) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--dryrun` | Only print the generated sandbox profile, do not execute the command |
| `--pp`, `--print-policy` | Print the generated sandbox policy |
| `-9` | Allow all operations by default (allow default), users can reduce permissions to prevent accidental mistakes or protect privacy information leakage; users can use this to build a security sandbox with a blacklist approach |
| `-1` | Use ruleset 1 (x-ruleset-1), provides permissions to access system bin folders and run basic commands |
| `-3` | Use ruleset 3 (x-ruleset-3), provides permissions for running non-interactive command line tools |
| `-5` | Use ruleset 5 (x-ruleset-5), provides permissions for running interactive CLI applications |
| `-8` | Use ruleset 8 (x-ruleset-8), provides permissions for pasteboard access |
| `--init` | Allow initialization operations (x-init) |
| `--all` | Allow all filesystem access (x-allow-rwx "/") |
| `--allrx` | Allow read and execute permissions (x-allow-allrx) |
| `--tty` | Allow TTY access (x-allow-tty) |
| `--no-tty` | Deny TTY access (x-deny-tty) |
| `--homebin` | Allow access to the user's home bin directory |
| `--sysbin` | Allow access to the system bin directory |
| `--home` | Allow access to the user's home directory |
| `--no-home` | Deny access to the user's home directory |
| `--pwd` | Allow access to the current working directory |
| `--no-pwd` | Deny access to the current working directory |
| `--ws` | Allow access to the workspace directory (the most recent directory with .x-cmd) |
| `--no-ws` | Deny access to the workspace directory (the most recent directory with .x-cmd) |
| `--fork` | Allow process forking (x-allow-fork) |
| `--no-fork` | Deny process forking (x-deny-fork) |
| `--net` | Allow network access (x-allow-net) |
| `--no-net` | Deny network access (x-deny-net) |
| `--e` | Allow file existence check (x-allow-file-existence-check) |
| `--no-e` | Deny file existence check (x-deny-file-existence-check) |
| `--ioctl` | Allow ioctl operations (x-allow-ioctl) |
| `--no-ioctl` | Deny ioctl operations (x-deny-ioctl) |
| `--pb` | Allow pasteboard access (x-allow-pb) |
| `--no-pb` | Deny pasteboard access (x-deny-pb) |
| `--root` | Allow root filesystem access (x-allow-rwx "/") |
| `--no-root` | Deny root filesystem access (x-denyfs "/") |
