---
url: /mod/rfc.md
---
# x rfc

RFC documents cover a wide range of Internet protocols, procedures, processes, and concepts, and are the primary set of documents for Internet standards and practices.

## Examples

Default piped output is TSV — pipe straight into grep/awk/etc

```sh
x rfc ls
```

Output CSV for Excel/pandas import

```sh
x rfc ls --csv
```

Browse RFC documents in an interactive TUI

```sh
x rfc ls --app
```

View RFC 1003 document content

```sh
x rfc txt 1003
```

Search csv on RFC website

```sh
x rfc : csv
```

AI-assisted search for HTTP protocol

```sh
x rfc :: http protocol
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x rfc ls](/mod/rfc/ls.md) | List all RFC documents |
| [x rfc txt](/mod/rfc/txt.md) | View RFC Documentation |
| [x rfc ddgo](/mod/rfc/ddgo.md) | Search the RFC website for the specified content |
| [x rfc ddgoai](/mod/rfc/ddgoai.md) | Search for specific content on the RFC website and use AI to summarize it |
