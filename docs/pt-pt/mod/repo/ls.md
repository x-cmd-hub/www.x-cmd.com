---
url: /pt-pt/mod/repo/ls.md
---
# x repo ls

Listar todos os repositórios de código clonados

## Utilização

```sh
x repo ls [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--raw` | Saída de caminhos brutos (provider/org/repo) |
| `--tsv` | Saída em formato de tabela TSV (provider, owner, name, filepath) |
| `--csv` | Saída em formato de tabela CSV |
| `--app` | Navegador interativo da aplicação csv |
| `--auto` | Modo automático (TTY→app, pipe→tsv) |
