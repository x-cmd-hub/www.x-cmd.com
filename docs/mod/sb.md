---
url: /mod/sb.md
---
# x sb

`x sb` is a cross-platform sandbox runner that executes commands with minimal privileges.

It supports Deno-style permission control, such as `--net` to enable network access, `--tty` to allow TTY access, `--pwd` to allow access to the current directory, etc.



On macOS, it uses `sandbox-exec` with dynamically generated profiles;

on Linux, it leverages pledge-style constraints;

on unsupported systems, execution can be forced using `___X_CMD_SB_RUN_ANYWAY=1`.



Ideal for securing scripts or tools in lightweight, permission-restricted environments without needing full containers.

## Examples

Block curl access

```sh
x sb airrun curl https://x-cmd.com || echo "Successfully stop curl from Internet"
```

Allow write access to the `./tmp` directory. The command `touch /tmp/test.txt` should succeed

```sh
x sb editrun --wd ./tmp touch ./tmp/test.txt
```

Access Home directory. The command `ls ~` should succeed

```sh
x sb --home ls ~
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x sb airrun](/mod/sb/airrun.md) | Provides broad local resource access (e.g., file system, TTY) while prohibiting network access |
| [x sb editrun](/mod/sb/editrun.md) | Provides operations to modify specified directories or files (e.g., creating, writing to, or deleting files) |
| [x sb stdiorun](/mod/sb/stdiorun.md) | Provides a highly restricted sandbox environment, prohibiting file system modifications and network access |
