---
url: /mod/osv/scanner.md
---
# x osv scanner

Scan for vulnerabilities using osv-scanner

## Examples

Use osv-scanner to scan Python, Node.js and other projects

```sh
x osv scanner project/dir/
```

Use osv-scanner to scan specific files to check for packages, such as requirements.txt, package-lock.json

```sh
x osv scanner --lockfile requirements.txt
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x osv scanner scan](#x-osv-scanner-scan) | scans various mediums for dependencies and matches it against the OSV database |
| [x osv scanner fix](#x-osv-scanner-fix) | [EXPERIMENTAL] scans a manifest and/or lockfile for vulnerabilities and suggests changes for remediating them |


### x osv scanner scan

scans various mediums for dependencies and matches it against the OSV database


- **Usage**:

```sh
x osv scanner scan
```

### x osv scanner fix

[EXPERIMENTAL] scans a manifest and/or lockfile for vulnerabilities and suggests changes for remediating them


- **Usage**:

```sh
x osv scanner fix
```