---
url: /mod/stat.md
---
# x stat

Display file or filesystem status information.

Shows detailed metadata including permissions, ownership, size, 

timestamps, and other file attributes.

## Examples

Example: View details of all files in current path using TUI

```sh
x stat
```

Example: View detailed status of file.txt

```sh
x stat file.txt
```

Example: Display filesystem status of root directory

```sh
x stat -f /
```

Example: Output file status in JSON format

```sh
x stat -j file.txt
```

Example: Launch interactive UI to browse file status

```sh
x stat --app
```

## Usage

```sh
x stat <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | file |
