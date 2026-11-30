---
url: /mod/line/uni.md
---
# x line uni

Deduplicate lines from stdin, output only the first occurrence of each. Using a set for O(1) lookup, faster than `sort | uniq`.

## Examples

Deduplicate two number lists (1, 2, 3 and 3, 2, 1), output unique sequence 1, 2, 3.

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

Show all commands in /bin and /usr/bin, each command listed only once.

```sh
{ ls /bin /usr/bin; } | x line uni
```

## Usage

```sh
x line uni
```