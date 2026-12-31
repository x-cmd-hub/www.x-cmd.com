---
url: /pt-br/mod/osv/vuln.md
---
# x osv vuln

Obter informações de uma vulnerabilidade a partir do seu ID

## Exemplo

Obter as informações de vulnerabilidade do OSV-2020-111.

```sh
x osv vuln OSV-2020-111
```

Obter as informações de vulnerabilidade do OSV-2020-111 e exibi-las em formato JSON.

```sh
x osv vuln --json OSV-2020-111
```

## Uso

```sh
x osv vuln [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da vulnerabilidade |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--yml` | Saída em formato YAML |
| `--json` | Saída em formato JSON |
