---
url: /mod/pkg/ls.md
---
# x pkg ls

List all downloaded software

## Examples

Lists installed packages and their version numbers

```sh
x pkg ls
```

List all downloadable versions of java

```sh
x pkg ls -a java
```

List downloaded node versions

```sh
x pkg ls -i node
```

## Usage

```sh
x pkg ls [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-a`, `--all` |  | List software or versions available for download |
| `-d`, `--downloaded` |  | List all downloaded candidates and versions |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-i`, `--installed` | List all downloaded candidates and versions |
