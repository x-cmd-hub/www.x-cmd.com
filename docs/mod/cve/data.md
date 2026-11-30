---
url: /mod/cve/data.md
---
# x cve data

Manage the local CVE cache; query its location, status, and base URL

## Examples

Show cache location, mirror, and per-year file age

```sh
x cve data status
```

Refresh the manifest and every year file in parallel

```sh
x cve data update
```

Print the cache root directory

```sh
x cve data root
```

Print the upstream base URL the fetcher talks to

```sh
x cve data base
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cve data status](#x-cve-data-status) | Show cache directory, mirror, and per-year file age (default subcommand) |
| [x cve data update](#x-cve-data-update) | Refresh the manifest + every year file (HTTP/2 parallel) |
| [x cve data root](#x-cve-data-root) | Print the on-disk cache root path |
| [x cve data index](#x-cve-data-index) | Print the on-disk path of index.tsv |
| [x cve data year](#x-cve-data-year) | Print the on-disk path of cve-YYYY.tsv for the given year |
| [x cve data base](#x-cve-data-base) | Print the upstream base URL (depends on --tag / --ghproxy) |
| [x cve data ensure-index](#x-cve-data-ensure-index) | Download index.tsv if missing or stale (1-day TTL) |
| [x cve data ensure-year](#x-cve-data-ensure-year) | Download cve-YYYY.tsv if missing or stale (1 day for current year, 30 days for older years) |
| [x cve data ensure-years](#x-cve-data-ensure-years) | Batch-download several years in one curl invocation (HTTP/2 multiplexing) |
| [x cve data fetch](#x-cve-data-fetch) | Fetch a single URL to a file (escape hatch) |
| [x cve data fetch-parallel](#x-cve-data-fetch-parallel) | Fetch multiple URLs in parallel (escape hatch) |


### x cve data status

Show cache directory, mirror, and per-year file age (default subcommand)


- **Usage**:

```sh
x cve data status
```

### x cve data update

Refresh the manifest + every year file (HTTP/2 parallel)


- **Usage**:

```sh
x cve data update|refresh
```

### x cve data root

Print the on-disk cache root path


- **Usage**:

```sh
x cve data root
```

### x cve data index

Print the on-disk path of index.tsv


- **Usage**:

```sh
x cve data index
```

### x cve data year

Print the on-disk path of cve-YYYY.tsv for the given year


- **Usage**:

```sh
x cve data year <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 4-digit year, e.g. 2024 |


### x cve data base

Print the upstream base URL (depends on --tag / --ghproxy)


- **Usage**:

```sh
x cve data base
```

### x cve data ensure-index

Download index.tsv if missing or stale (1-day TTL)


- **Usage**:

```sh
x cve data ensure-index
```

### x cve data ensure-year

Download cve-YYYY.tsv if missing or stale (1 day for current year, 30 days for older years)


- **Usage**:

```sh
x cve data ensure-year
```

### x cve data ensure-years

Batch-download several years in one curl invocation (HTTP/2 multiplexing)


- **Usage**:

```sh
x cve data ensure-years
```

### x cve data fetch

Fetch a single URL to a file (escape hatch)


- **Usage**:

```sh
x cve data fetch
```

### x cve data fetch-parallel

Fetch multiple URLs in parallel (escape hatch)


- **Usage**:

```sh
x cve data fetch-parallel
```