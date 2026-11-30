---
url: /mod/hub/cc.md
---
# x hub cc

Cloud compile scripts into binaries (supports Go, Gop, Zig), downloads to current directory by default

## Examples

Cloud compile a script, binary downloaded to current directory

```sh
x hub cc <file>
```

Compile and output to a specified path

```sh
x hub cc -o <output_path> <file>
```

Compile and install to system path

```sh
x hub cc -o /usr/local/bin/<name> <file>
```

## Usage

```sh
x hub cc <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Script file path to compile |
