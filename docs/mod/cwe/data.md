---
url: /mod/cwe/data.md
---
# x cwe data

Manage the local CWE cache; query its location, status, and base URL

## Examples

Show cache location, mirror, and catalog age

```sh
x cwe data status
```

Re-download the catalog from MITRE

```sh
x cwe data update
```

Print the cache root directory

```sh
x cwe data root
```

Print the upstream base URL the fetcher talks to

```sh
x cwe data base
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cwe data status](#x-cwe-data-status) | Show cache directory, mirror, and catalog age (default subcommand) |
| [x cwe data update](#x-cwe-data-update) | Refresh the catalog from MITRE (forces re-download) |
| [x cwe data root](#x-cwe-data-root) | Print the on-disk cache root path |
| [x cwe data csv](#x-cwe-data-csv) | Print the on-disk path of the cached 2000.csv |
| [x cwe data zip](#x-cwe-data-zip) | Print the on-disk path of the cached 2000.csv.zip |
| [x cwe data base](#x-cwe-data-base) | Print the upstream base URL (depends on --tag) |
| [x cwe data ensure](#x-cwe-data-ensure) | Download the catalog if missing or stale (30-day TTL) |
| [x cwe data fetch](#x-cwe-data-fetch) | Fetch a single URL to a file (escape hatch) |


### x cwe data status

Show cache directory, mirror, and catalog age (default subcommand)


- **Usage**:

```sh
x cwe data status
```

### x cwe data update

Refresh the catalog from MITRE (forces re-download)


- **Usage**:

```sh
x cwe data update|refresh
```

### x cwe data root

Print the on-disk cache root path


- **Usage**:

```sh
x cwe data root
```

### x cwe data csv

Print the on-disk path of the cached 2000.csv


- **Usage**:

```sh
x cwe data csv
```

### x cwe data zip

Print the on-disk path of the cached 2000.csv.zip


- **Usage**:

```sh
x cwe data zip
```

### x cwe data base

Print the upstream base URL (depends on --tag)


- **Usage**:

```sh
x cwe data base
```

### x cwe data ensure

Download the catalog if missing or stale (30-day TTL)


- **Usage**:

```sh
x cwe data ensure
```

### x cwe data fetch

Fetch a single URL to a file (escape hatch)


- **Usage**:

```sh
x cwe data fetch
```