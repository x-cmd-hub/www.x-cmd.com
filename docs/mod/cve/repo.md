---
url: /mod/cve/repo.md
---
# x cve repo

Manage a full local clone of CVEProject/cvelistV5 (legacy)

## Examples

Clone or pull CVEProject/cvelistV5 to the local cache

```sh
x cve repo update
```

cd into the local cvelistV5 clone (creates it if missing)

```sh
x cve repo cd
```

Print the raw JSON for a single CVE id from the local clone

```sh
x cve repo info CVE-2024-0001
```

Print every CVE JSON file path under the local clone

```sh
x cve repo all
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cve repo update](#x-cve-repo-update) | Clone CVEProject/cvelistV5 to the local cache if missing, otherwise pull |
| [x cve repo cd](#x-cve-repo-cd) | Ensure the local clone exists, then cd into it |
| [x cve repo info](#x-cve-repo-info) | Print the raw JSON for a single CVE id from the local clone |
| [x cve repo all](#x-cve-repo-all) | List every CVE JSON file path under the local clone |


### x cve repo update

Clone CVEProject/cvelistV5 to the local cache if missing, otherwise pull


- **Usage**:

```sh
x cve repo update
```

### x cve repo cd

Ensure the local clone exists, then cd into it


- **Usage**:

```sh
x cve repo cd
```

### x cve repo info

Print the raw JSON for a single CVE id from the local clone


- **Usage**:

```sh
x cve repo info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | CVE id, e.g. CVE-2024-0001 |


### x cve repo all

List every CVE JSON file path under the local clone


- **Usage**:

```sh
x cve repo all
```