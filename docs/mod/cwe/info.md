---
url: /mod/cwe/info.md
---
# x cwe info

Look up one or more CWE records by id (full description, related weaknesses, mitigations, consequences, etc.)

## Examples

Print the full record for CWE-79 (XSS) as a YAML block

```sh
x cwe info CWE-79
```

Bare-id form (the `CWE-` prefix is optional)

```sh
x cwe info 79
```

Look up several CWE ids in one call

```sh
x cwe info CWE-79 CWE-89 CWE-1004
```

Emit one JSON line per id

```sh
x cwe info CWE-79 --json
```

Emit just the canonical id (good for pipelines)

```sh
x cwe info CWE-79 --raw
```

## Usage

```sh
x cwe info
```