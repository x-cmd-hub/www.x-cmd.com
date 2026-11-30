---
url: /mod/osv/q.md
---
# x osv q

Query vulnerabilities for a given package and version

## Examples

Query the vulnerabilities of the specified version of software

```sh
x osv q -p jq -v 1.7.1
```

Query the vulnerabilities of the specified software

```sh
x osv q -p OSS-Fuzz,jq
```

Query the vulnerabilities related to the specified commit

```sh
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## Usage

```sh
x osv q|query [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-p`, `--pkg` |  | Specifying a package |
| `-c`, `--commit` |  | Specifying commit |
| `-v`, `-version` |  | Specifying a version |
