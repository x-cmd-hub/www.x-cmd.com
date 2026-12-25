---
url: /pt-pt/mod/eget/parse.md
---
# x eget parse

Lê o JSON em bruto do release a partir do stdin e emite uma linha por asset (operador apenas-stdin)


::: tip Operador de pipe puro: lê o JSON do release a partir do stdin (GitHub / GitLab / Codeberg), não faz nenhuma chamada de API.
A entrada pode vir de `x eget asset --json`, `x eget lsasset --json` ou `curl .../releases/<tag>`.

Três formas:
  - `--tsv`  →  linhas `name\turl\tsize\tdigest` (cabeçalho + uma linha por asset)
  - `--json` →  objeto release transmitido diretamente (envelope release-report removido), a alimentar `x eget classify` ou jq
  - `--yml`  →  envelope `{release-report: {collectedAt, release: ...}}`, para agregação por ferramentas de estatística

Predefinição `auto`: quando stdout é um tty usa `--tty` (tabela com cabeçalho), caso contrário `--tsv`.
:::

::: tip
Faz par com `x eget classify` como dois operadores básicos — `parse` extrai a estrutura e `classify` rotula cada asset; juntos cobrem tudo o que é preciso do JSON do release.
:::


## Exemplos

Extrair o JSON de assets para um TSV de 4 colunas

```sh
x eget asset BurntSushi/ripgrep --json | x eget parse --tsv
```

curl obtém o release em bruto e jq extrai os nomes (parse remove o envelope no meio)

```sh
curl -sL https://api.github.com/repos/jqlang/jq/releases/latest | x eget parse --json | jq '.assets[].name'
```

Saída com envelope yml (com collectedAt), para agregação de estatísticas

```sh
< release.json x eget parse --yml
```

## Utilização

```sh
x eget parse [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | Emitir o objeto release (sem envelope) como JSON de uma só linha |
| `--tsv` | Emitir TSV de 4 colunas: `name \t url \t size \t digest` (com cabeçalho) |
| `--yml` | Emitir o envelope `{release-report: {collectedAt, release}}` como yml |
| `--tty` | Predefinição quando stdout é um tty: tabela de 4 colunas com cabeçalho |
| `--auto` | Escolher automaticamente tty ou tsv conforme o stdout |
