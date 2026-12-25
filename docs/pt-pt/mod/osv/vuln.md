---
url: /pt-pt/mod/osv/vuln.md
---
# x osv vuln

Obter informações de uma vulnerabilidade a partir do seu ID

## Exemplos

Obter as informações de vulnerabilidade do OSV-2020-111.

```sh
x osv vuln OSV-2020-111
```

Obter as informações de vulnerabilidade do OSV-2020-111 e mostrá-las em formato JSON.

```sh
x osv vuln --json OSV-2020-111
```

## Utilização

```sh
x osv vuln [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da vulnerabilidade |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--yml` | Saída em formato YAML |
| `--json` | Saída em formato JSON |
