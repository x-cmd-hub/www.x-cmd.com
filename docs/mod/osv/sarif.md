---
url: /mod/osv/sarif.md
---
# x osv sarif

Using osv-scanner to scan system installed packages or local project dependencies and generate a unified SARIF report

## Examples

Scan apt installed packages and generate a unified SARIF report

```sh
x osv sarif dpkg
```

Scan the npm projects in the specified directory for dependencies and generate a unified SARIF report.

```sh
x osv sarif npm project/dir/
```

Generate a unified SARIF report in JSON format by scanning the dependencies of pip projects in the specified directory.

```sh
x osv sarif pip project/dir/ --json
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x osv sarif auto](#x-osv-sarif-auto) | Automatically scan system and project vulnerabilities (currently only supports automatic scanning of pip and npm projects) |
| [x osv sarif dpkg](#x-osv-sarif-dpkg) | Scan dpkg packages |
| [x osv sarif apk](#x-osv-sarif-apk) | Scan apk packages |
| [x osv sarif docker](#x-osv-sarif-docker) | Scan docker images |
| [x osv sarif pip](#x-osv-sarif-pip) | Scan pip projects |
| [x osv sarif npm](#x-osv-sarif-npm) | Scan npm projects |


### x osv sarif auto

Automatically scan system and project vulnerabilities (currently only supports automatic scanning of pip and npm projects)


- **Usage**:

```sh
x osv sarif auto
```

### x osv sarif dpkg

Scan dpkg packages


- **Usage**:

```sh
x osv sarif dpkg
```

### x osv sarif apk

Scan apk packages


- **Usage**:

```sh
x osv sarif apk
```

### x osv sarif docker

Scan docker images


- **Usage**:

```sh
x osv sarif docker [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | docker image name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--all` | Scan all docker images |


### x osv sarif pip

Scan pip projects


- **Usage**:

```sh
x osv sarif pip [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Project Path |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | Output in YAML format |
| `--json` | Output in JSON format |
| `--csv` | Output in CSV format |


### x osv sarif npm

Scan npm projects


- **Usage**:

```sh
x osv sarif npm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Project Path |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | Output in YAML format |
| `--json` | Output in JSON format |
| `--csv` | Output in CSV format |
