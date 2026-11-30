---
url: /mod/line/uno.md
---
# x line uno

Find and print unique lines from stdin, preserving the order of their first appearance.

## Examples

Process two number lists and an extra line, output lines appearing only once.

```sh
{ seq 1 3; seq 1 3; echo 2; } | x line uno
```

Show commands found only once in either /bin or /usr/bin.

```sh
{ ls /bin /usr/bin; } | x line uno
```

## Usage

```sh
x line uno
```