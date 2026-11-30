---
url: /mod/nano.md
---
# x nano

Wraps the nano editor with automatic on-demand installation. On macOS, when detecting the system's pico (disguised as nano), it automatically switches to the more feature-complete GNU nano. Supports all native nano command-line arguments.


::: tip To place the cursor on a specific line of a file, put the line number with
a '+' before the filename.  The column number can be added after a comma.

When a filename is '-', nano reads data from standard input.
:::

::: tip On macOS, the system "nano" is actually pico which cannot load nanorc
configuration files. This command automatically detects pico and downloads

GNU nano for direct use without affecting the system.
:::


## Examples

Edit myfile.txt with nano

```sh
x nano myfile.txt
```

Open file and place cursor at line 10

```sh
x nano +10 myfile.txt
```

Open file and place cursor at line 10, column 5

```sh
x nano +10,5 myfile.txt
```

Open menu with nano documentation and resource links

```sh
x nano --open
```

## Usage

```sh
x nano <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | Extends `nano` command and options |
