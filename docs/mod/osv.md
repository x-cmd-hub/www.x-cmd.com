---
url: /mod/osv.md
---
# x osv

The `osv` module is the CLI for the OSV (Open Source Vulnerabilities) project, mainly used for obtaining open source vulnerability information and integrating vulnerability scanning tools to help developers and users better address software security issues.

OSV is an open source project initiated by Google, aiming to provide a unified and easily accessible open source software vulnerability database. Its official website is https://osv.dev.

## Examples

Get vulnerability information for a given vulnerability ID ( osv-*, cve-*, etc. Case insensitive. )

```sh
x osv osv-2020-111
```

Scan system installed packages or local project dependencies and generate a unified SARIF report

```sh
x osv sarif
```

Generate a unified SARIF report in JSON format by scanning the dependencies of pip projects in the specified directory.

```sh
x osv sarif pip --json "<project dir>"
```

Query the vulnerabilities of the specified version of software

```sh
x osv q -p jq -v 1.7.1
```

Query the vulnerabilities of the specified software

```sh
x osv q -p OSS-Fuzz,jq
```

Retrieve vulnerability information for OSV-2020-111 and output it in JSON format.

```sh
x osv vuln --json OSV-2020-111
```

Search for git-related vulnerabilities on the osv.dev website.

```sh
x osv : git
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x osv ls](/mod/osv/ls.md) | List all Cloud Storage |
| [x osv q](/mod/osv/q.md) | Query vulnerabilities for a given package and version |
| [x osv eco](/mod/osv/eco.md) | List OSV-supported ecosystem |
| [x osv scanner](/mod/osv/scanner.md) | Scan for vulnerabilities using osv-scanner |
| [x osv sarif](/mod/osv/sarif.md) | Using osv-scanner to scan system installed packages or local project dependencies and generate a unified SARIF report |
| [x osv vuln](/mod/osv/vuln.md) | Get vulnerability information for a given vulnerability ID |
| [x osv ddgo](/mod/osv/ddgo.md) | Search the osv.dev website for the specified content |
| [x osv ddgoai](/mod/osv/ddgoai.md) | Search for specific content on the osv.dev website and use AI to summarize it |
