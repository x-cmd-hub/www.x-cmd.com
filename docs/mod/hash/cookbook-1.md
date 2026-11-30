---
url: /mod/hash/cookbook-1.md
---

# x hash - Calculate File Checksums

The `x hash` command is used to calculate MD5, SHA1, SHA256, SHA384, and SHA512 checksums for files. It supports multiple subcommands and parameters, allowing users to flexibly calculate checksums according to their needs.

## Quick Start

The simplest usage is to directly specify the file path:

```bash
x hash <file_path>
```

This calculates and outputs the SHA1 checksum of the file. If the system supports `shasum`, it uses `shasum`; otherwise, it uses `sha1sum`.

To calculate other types of checksums, you can use the following subcommands:

::::ul
:::li `md5`
Calculate MD5 checksum
:::

:::li `sha1`
Calculate SHA1 checksum
:::

:::li `sha256`
Calculate SHA256 checksum
:::

:::li `sha384`
Calculate SHA384 checksum
:::

:::li `sha512`
Calculate SHA512 checksum
:::
::::

For example, calculate the MD5 checksum of a file:

```bash
x hash md5 <file_path>
```

## Process Multiple Files

The `x hash` command can process multiple files simultaneously. Just pass file paths as parameters in sequence:

```bash
x hash <file1> <file2> <file3>
```

Output results will display each file's SHA1 checksum in order.

## Read Data from Standard Input

If you don't need to specify a file, you can directly read data from standard input for checksum calculation:

```bash
echo "Hello, world!" | x hash
```

This calculates the SHA1 checksum of the "Hello, world!" string. Similarly, you can combine pipes with other subcommands to process standard input.

## Checksum Verification

`x hash` provides `verify` and `assert` subcommands for checksum verification:

### `verify` Command

The `verify` command compares whether a file's checksum matches a known value. It automatically infers the algorithm based on checksum length.

```bash
x hash verify <file_path> <checksum>
```

For example:

```bash
x hash verify myfile.txt a1b2c3d4e5f678901234567890abcdef
```

This command outputs verification results to the log.

### `assert` Command

The `assert` command is similar to the `verify` command but returns an exit code:

- 0: Checksum matches
- 1: Checksum does not match
- 2: Unable to determine algorithm

::: tip
The `assert` command can be conveniently used in scripts for checksum verification.
:::

```bash
x hash assert <file_path> <checksum>
```

## Information Output (`info`)

The `info` subcommand outputs the MD5, SHA1, SHA256, SHA384, and SHA512 checksums of a file.

```bash
x hash info <file_path>
```

## Summary

The `x hash` command is a powerful tool for conveniently calculating and verifying file checksums, suitable for various scenarios such as software package integrity checks, data consistency verification, etc. Its concise command-line interface and flexible options make it easy to use and integrate into other scripts.
