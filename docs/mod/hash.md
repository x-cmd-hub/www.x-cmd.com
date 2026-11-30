---
url: /mod/hash.md
---
# x hash

Compute cryptographic hash checksums for files or stdin input.

Supports MD5, SHA1, SHA256, SHA384, and SHA512 algorithms.

Automatically detects available system tools (md5sum, sha1sum, shasum, etc.)

and falls back to cosmo tools if needed.



Can verify file integrity using assert (with output) or match (silent, for scripts).


::: tip Supported algorithms:
- md5: 32 hex chars (128-bit)
- sha1: 40 hex chars (160-bit)
- sha256: 64 hex chars (256-bit)
- sha384: 96 hex chars (384-bit)
- sha512: 128 hex chars (512-bit)



Use "assert" for human-readable verification output.

Use "match" for scripts (returns 0/1/2, no output).

"verify" is an alias for "assert".
:::


## Examples

Example: Calculate SHA1 hash of file.txt

```sh
x hash file.txt
```

Example: Calculate MD5 hash of file

```sh
x hash md5 file.txt
```

Example: Calculate SHA1 hash of file

```sh
x hash sha1 file.txt
```

Example: Calculate SHA256 hash of file

```sh
x hash sha256 file.txt
```

Example: Calculate SHA384 hash of file

```sh
x hash sha384 file.txt
```

Example: Calculate SHA512 hash of file

```sh
x hash sha512 file.txt
```

Example: Print all hash types (MD5/SHA1/SHA256/SHA384/SHA512) for file

```sh
x hash info file.txt
```

Example: Calculate hash of piped text

```sh
echo "hello" | x hash
```

Example: Calculate SHA256 of string without newline

```sh
echo -n "password" | x hash sha256
```

Example: Calculate MD5 for multiple .txt files

```sh
x hash md5 *.txt
```

Example: Calculate SHA256 for multiple file types

```sh
x hash sha256 *.py *.sh
```

Example: Assert file MD5 hash (shows match/mismatch message)

```sh
x hash assert file.txt d41d8cd98f00b204e9800998ecf8427e
```

Example: Verify file hash (alias for assert)

```sh
x hash verify file.txt d41d8cd98f00b204e9800998ecf8427e
```

Example: Match file hash silently (returns 0 if match, 1 if mismatch, for scripts)

```sh
x hash match file.txt d41d8cd98f00b204e9800998ecf8427e && echo "OK"
```

Example: Check if file hash changed from expected

```sh
x hash match file.txt $EXPECTED_HASH || echo "File changed!"
```

Example: Verify downloaded ISO file integrity

```sh
x hash sha256 download.iso | grep -q $EXPECTED_SHA256 && echo "Verified"
```

Example: Install cosmo hash tools for faster performance

```sh
x hash speedup
```

Example: Calculate system file hash for audit

```sh
x hash md5 /etc/passwd
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hash md5](/mod/hash/md5.md) | Calculate the MD5 hashsum (128-bit, 32 hex chars) |
| [x hash sha1](/mod/hash/sha1.md) | Calculate the SHA1 hashsum (160-bit, 40 hex chars) |
| [x hash sha256](/mod/hash/sha256.md) | Calculate the SHA256 hashsum (256-bit, 64 hex chars) |
| [x hash sha384](/mod/hash/sha384.md) | Calculate the SHA384 hashsum (384-bit, 96 hex chars) |
| [x hash sha512](/mod/hash/sha512.md) | Calculate the SHA512 hashsum (512-bit, 128 hex chars) |
| [x hash info](/mod/hash/info.md) | Print all hash types (MD5, SHA1, SHA256, SHA384, SHA512) for the file |
| [x hash assert](/mod/hash/assert.md) | Verify file hash against expected value (auto-detect algorithm from length). Shows match/mismatch via log output. Returns 0 if match, 1 if mismatch. "verify" is an alias for "assert". |
| [x hash match](/mod/hash/match.md) | Match file hash against expected value silently (for scripts). Returns 0 if match, 1 if mismatch, 2 if algorithm unknown. No output. |
| [x hash speedup](/mod/hash/speedup.md) | Install cosmo hash tools for faster performance |
