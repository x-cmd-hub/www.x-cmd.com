---
url: /mod/line/duo.md
---
# x line duo

Find and print duplicate lines from stdin, preserving the order of their second appearance. Supports `-f field` to check a specific field and `-s separator` for custom field separator.

## Examples

Process two lists (1,2,3 and 5,4,3), print duplicates (3) at 2nd occurrence.

```sh
{ seq 1 3; seq 5 -1 3; } | x line duo
```

Show commands appearing more than once in /bin and /usr/bin.

```sh
{ ls /bin /usr/bin; } | x line duo
```

## Usage

```sh
x line duo
```