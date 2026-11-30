---
url: /mod/kev/cookbook-1.md
---

# x kev - Known Exploited Vulnerabilities (KEV) Query Tool

## Introduction

The `x kev` module is a command-line tool for querying the Known Exploited Vulnerabilities (KEV) catalog. This tool provides two main functions: listing all KEV vulnerabilities and listing the top N KEV vulnerabilities.

## Usage

The `x kev` module supports the following subcommands:

### `ls` Command

List all vulnerabilities in the KEV catalog.

```bash
x kev ls
```

This command will output all vulnerability information in the KEV catalog.

### `top` Command

List the top N vulnerabilities in the KEV catalog.

```bash
x kev top <number>
```

Where `<number>` is the number of vulnerabilities to list. For example, to list the top 100 vulnerabilities, use:

```bash
x kev top 100
```

This command will output information about the top N vulnerabilities in the KEV catalog.

## Usage Examples

Here are some usage examples of the `x kev` module:

::::ul
:::li List all KEV vulnerabilities
```bash
x kev ls
```
This command will list all vulnerabilities in the KEV catalog.
:::

:::li List the top 100 KEV vulnerabilities
```bash
x kev top 100
```
This command will list the top 100 most impactful vulnerabilities in the KEV catalog.
:::
::::

::: tip
The KEV catalog comes from CISA (Cybersecurity and Infrastructure Security Agency) and contains information about vulnerabilities that have been confirmed to be exploited in the wild.
:::

## More Information

Please visit our homepage [https://x-cmd.com](https://x-cmd.com) for more information.
