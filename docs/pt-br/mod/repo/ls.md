---
url: /pt-br/mod/repo/ls.md
---
# x repo ls

Listar todos os repositórios de código clonados

## Uso

```sh
x repo ls [FLAGS]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--raw` | Saída de caminhos brutos (provider/org/repo) |
| `--tsv` | Saída em formato de tabela TSV (provider, owner, name, filepath) |
| `--csv` | Saída em formato de tabela CSV |
| `--app` | Navegador interativo do aplicativo csv |
| `--auto` | Modo automático (TTY→app, pipe→tsv) |
