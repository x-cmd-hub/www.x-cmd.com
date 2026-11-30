---
url: /mod/hash/match.md
---
# x hash match

Match file hash against expected value silently (for scripts). Returns 0 if match, 1 if mismatch, 2 if algorithm unknown. No output.

## Usage

```sh
x hash match <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | file path |
| `#2` | Expected hash value (32/64/128 chars for MD5/SHA256/SHA512) |
