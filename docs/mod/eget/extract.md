---
url: /mod/eget/extract.md
---
# x eget extract

Extract binary from a local archive

## Examples

Extract to the current directory

```sh
x eget extract ./rg-14.1.0.tar.gz
```

Extract to a specific directory

```sh
x eget extract --to /usr/local/bin ./rg-14.1.0.tar.gz
```

Extract a specific file via name glob

```sh
x eget extract -f 'rg*' ./archive.tar.gz
```

Extract everything in the archive

```sh
x eget extract --all ./archive.tar.gz
```

## Usage

```sh
x eget extract
```