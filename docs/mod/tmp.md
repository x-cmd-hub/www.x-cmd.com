---
url: /mod/tmp.md
---
# x tmp

Cross-platform temporary file and directory management tool.

Supports getting temp paths, creating temp files/directories, setting temp root.

Automatically recognizes system temp directory ($TMPDIR).


::: tip Uses system $TMPDIR environment variable as default temp directory.
Use `x tmp root set <path>` to set custom temp root.

Use `x tmp root` or `x tmp root get` to view current setting.



**For Developers**: Subcommands with `_` suffix (path_, mkdir_, mkfile_, root_) are internal 

high-performance versions that store results in `x_` variable instead of stdout,

suitable for reuse in scripts. No help or completion support to minimize overhead.
:::


## Examples

Example: get system temp directory path

```sh
x tmp path
```

Example: get full temp path for subpath

```sh
x tmp path myapp/logs
```

Example: view current temp root (default get)

```sh
x tmp root
```

Example: get current temp root directory

```sh
x tmp root get
```

Example: set custom temp root directory

```sh
x tmp root set /var/tmp
```

Example: create subdirectory in temp directory

```sh
x tmp mkdir mydir
```

Example: create temp directory with random suffix

```sh
x tmp mkdir --prefix myapp
```

Example: create empty file in temp directory

```sh
x tmp mkfile myfile.txt
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tmp path](/mod/tmp/path.md) | Get temp directory path, optionally with subpath |
| [x tmp mkfile](/mod/tmp/mkfile.md) | Create empty file in temp directory |
| [x tmp mkdir](/mod/tmp/mkdir.md) | Create temp subdirectory, use --prefix for random suffix |
| [x tmp root](/mod/tmp/root.md) | Temp root directory management (default: get) |
