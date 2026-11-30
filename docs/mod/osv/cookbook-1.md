---
url: /mod/osv/cookbook-1.md
---

# x osv - Open Source Vulnerability Scanning and Query Tool

The `x osv` module is a command-line tool for interacting with the OSV (Open Source Vulnerabilities) project. The OSV project aims to provide a unified and easily accessible open source software vulnerability database, with its official website at [https://osv.dev](https://osv.dev). `x osv` helps developers and users easily obtain open source vulnerability information and integrates vulnerability scanning tools to better address software security issues.

::: tip
OSV is an open source vulnerability database supporting multiple ecosystems, including PyPI, npm, Go, etc.
:::

## Query Vulnerability Information

The `x osv q` command is used to query vulnerabilities for a given package and version. You can specify package name (`-p` or `--pkg`), version number (`-v` or `--version`), or commit hash (`-c` or `--commit`) to perform the query.

```bash
# Query vulnerabilities for jq version 1.7.1
x osv q -p jq -v 1.7.1

# Query vulnerabilities for OSS-Fuzz and jq
x osv q -p OSS-Fuzz,jq

# Query vulnerabilities for a specific commit
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## Get Vulnerability Details

The `x osv vuln` command is used to get detailed information about a specific vulnerability ID. You can directly input the vulnerability ID (e.g., `OSV-2020-111`, case-insensitive), and optionally use `--json` or `--yml` parameters to specify the output format.

```bash
# Get vulnerability information for OSV-2020-111
x osv vuln OSV-2020-111

# Get vulnerability information for OSV-2020-111 and output in JSON format
x osv vuln --json OSV-2020-111
```

## List Supported Ecosystems

The `x osv eco` command lists all ecosystems supported by OSV.

```bash
x osv eco
```

## Scan for Vulnerabilities with osv-scanner

The `x osv scanner` command uses the `osv-scanner` tool to scan various media (such as project directories, files, etc.) for dependencies and match results against the OSV database.

```bash
# Scan dependencies in project directory
x osv scanner project/dir/

# Scan specific files (e.g., requirements.txt, package-lock.json)
x osv scanner --lockfile requirements.txt
```

::: info
The `osv scanner fix` command (experimental feature) scans manifests and/or lockfiles for vulnerabilities and suggests fixes
:::

## Generate SARIF Reports

The `x osv sarif` command uses `osv-scanner` to scan system-installed packages or local project dependencies and generate unified SARIF (Static Analysis Results Interchange Format) reports. You can choose to scan different package managers (e.g., `dpkg`, `apk`, `pip`, `npm`, `docker`) and specify output formats (e.g., `--json`, `--yml`, `--csv`).

```bash
# Scan dpkg packages and generate SARIF report
x osv sarif dpkg

# Scan npm project dependencies in specified directory and generate JSON format SARIF report
x osv sarif npm project/dir/ --json

# Scan pip project dependencies in specified directory and generate SARIF report
x osv sarif pip project/dir/
```

::: tip
The `x osv sarif auto` command (experimental feature) automatically scans system and project vulnerabilities (currently only supports automatic scanning of pip and npm projects)
:::

## Search on osv.dev Website

The `x osv :` command (using `:` as prefix) searches for specified content on the osv.dev website. The `x osv ::` command (using `::` as prefix) searches for specified content on the osv.dev website and uses AI to summarize.

```bash
# Search for "git" related vulnerabilities on osv.dev website
x osv : git

# Search for "git" on osv.dev website and use AI to summarize
x osv :: git
```

## Summary

`x osv` provides a complete set of tools for querying, scanning, and analyzing open source software vulnerabilities. By combining different commands and parameters, you can efficiently manage and resolve security issues in your projects. Please visit [https://x-cmd.com](https://x-cmd.com) for more information.
