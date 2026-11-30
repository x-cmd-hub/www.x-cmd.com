---
url: /mod/hash/assert.md
---
# x hash assert

Verify file hash against expected value (auto-detect algorithm from length). Shows match/mismatch via log output. Returns 0 if match, 1 if mismatch. "verify" is an alias for "assert".

## Usage

```sh
x hash assert|verify <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | file path |
| `#2` | Expected hash value (32/64/128 chars for MD5/SHA256/SHA512) |
