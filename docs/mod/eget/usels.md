---
url: /mod/eget/usels.md
---
# x eget usels

List all use-installed records (owner/repo and binary name), TSV with header

## Examples

List all installation records

```sh
x eget usels
```

Count installations (skip header)

```sh
x eget usels | tail -n +2 | wc -l
```

Filter to a specific repo

```sh
x eget usels | grep ripgrep
```

## Usage

```sh
x eget usels
```